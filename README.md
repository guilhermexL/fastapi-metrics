# FastAPI Metrics — Observabilidade de ponta a ponta

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-v3.1-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-11.4-F46800?logo=grafana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-multi--stage-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Kustomize-326CE5?logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

Uma API em **FastAPI** que simula o processamento de jobs e expõe métricas no formato **Prometheus**. Em volta dela montei uma stack de observabilidade completa: coleta com Prometheus, dashboards no Grafana, imagem Docker reforçada, pipeline de CI que publica no GHCR e manifestos **Kubernetes** com `ServiceMonitor`, *recording rules*, alertas e runbooks.

O objetivo é **estudar observabilidade e práticas de DevOps/SRE** na prática. A regra de negócio é simulada de propósito, para que a atenção fique em *como* instrumentar, empacotar, implantar e monitorar um serviço.

---

## Sumário

- [Arquitetura](#arquitetura)
- [Estrutura do projeto](#estrutura-do-projeto)
- [A aplicação](#a-aplicação)
- [Métricas expostas](#métricas-expostas)
- [Executando localmente](#executando-localmente)
- [Dashboard no Grafana](#dashboard-no-grafana)
- [Imagem Docker](#imagem-docker)
- [CI/CD com GitHub Actions](#cicd-com-github-actions)
- [Deploy no Kubernetes](#deploy-no-kubernetes)
- [Alertas e runbooks](#alertas-e-runbooks)
- [O que estou aprendendo](#o-que-estou-aprendendo)
- [Próximos passos](#próximos-passos)

---

## Arquitetura

### Ambiente local (Docker Compose)

```mermaid
flowchart LR
    LG["loadgen (curl)<br/>profile: load"] -->|POST /process/*| API
    U["Usuário"] -->|:8000| API["FastAPI<br/>/health /process /metrics"]
    P["Prometheus<br/>:9090"] -->|scrape a cada 5s<br/>GET /metrics| API
    G["Grafana<br/>:3000"] -->|PromQL| P
    U -->|:3000| G
```

### Kubernetes (kube-prometheus-stack)

```mermaid
flowchart LR
    GH["GitHub Actions"] -->|build & push| GHCR["ghcr.io"]
    GHCR -->|pull| D
    subgraph ns["namespace: fastapi-metrics"]
        D["Deployment<br/>2 réplicas"] --- S["Service :8000"]
        SM["ServiceMonitor"] -.seleciona.-> S
        PR["PrometheusRule<br/>recording + alertas"]
    end
    PROM["Prometheus Operator"] -->|lê| SM
    PROM -->|carrega| PR
    PROM -->|scrape 15s| S
    PROM --> AM["Alertmanager"]
```

---

## Estrutura do projeto

```text
fastapi-metrics/
├── app/
│   └── main.py                  # API FastAPI + middleware de métricas
├── monitoring/
│   ├── prometheus/
│   │   └── prometheus.yml       # Configuração de scrape (ambiente local)
│   └── grafana/
│       ├── provisioning/        # Datasource e provider de dashboards (as code)
│       └── dashboards/
│           └── fastapi-metrics.json
├── k8s/
│   ├── kustomization.yaml       # Ponto de entrada do Kustomize
│   ├── namespace.yaml           # Namespace com Pod Security "restricted"
│   ├── deployment.yaml          # Deployment reforçado (probes, limits, securityContext)
│   ├── service.yaml             # Service ClusterIP
│   ├── servicemonitor.yaml      # Descoberta de alvos pelo Prometheus Operator
│   └── prometheusrule.yaml      # Recording rules + alertas
├── docs/
│   └── runbooks.md              # O que fazer quando cada alerta disparar
├── .github/workflows/
│   └── deploy.yml               # Lint → Build → Push para o GHCR
├── Dockerfile                   # Build multi-stage, usuário sem privilégios
├── compose.yaml                 # API + Prometheus + Grafana + gerador de carga
├── requirements.txt
└── .env.example                 # Credenciais do Grafana
```

---

## A aplicação

A API está em [`app/main.py`](app/main.py) e tem três endpoints:

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET`  | `/health` | Verificação de saúde, usada pelo `HEALTHCHECK` do Docker e pelas probes do Kubernetes. |
| `POST` | `/process/{job_type}` | Simula um job (`report`, `billing` ou `email`) com latência aleatória entre 20 ms e 1 s e **10% de falhas** (HTTP 500). Um tipo inválido retorna 404. |
| `GET`  | `/metrics` | Expõe as métricas no formato de texto do Prometheus. |

### Middleware de instrumentação

Todas as requisições passam por um middleware HTTP que:

1. **Ignora o próprio `/metrics`**, para que o scrape não contamine as métricas.
2. Incrementa o gauge de requisições **em andamento**.
3. Mede a latência com `time.perf_counter()` (relógio monotônico).
4. Registra o status em um bloco `finally`. Assim, até exceções não tratadas são contadas como `500`.
5. Usa o **template da rota** (`/process/{job_type}`) como label em vez da URL real. Isso evita **explosão de cardinalidade**, já que cada URL diferente criaria uma nova série temporal. Requisições sem rota correspondente recebem o label `unmatched`.

```python
route = request.scope.get("route")
path = getattr(route, "path", "unmatched")
HTTP_LATENCY.labels(request.method, path).observe(time.perf_counter() - start)
HTTP_REQUESTS.labels(request.method, path, str(status)).inc()
```

---

## Métricas expostas

### Métricas HTTP (genéricas)

| Métrica | Tipo | Labels | Descrição |
|---------|------|--------|-----------|
| `http_requests_total` | Counter | `method`, `path`, `status` | Total de requisições |
| `http_request_duration_seconds` | Histogram | `method`, `path` | Latência das requisições |
| `http_requests_in_progress` | Gauge | — | Requisições em andamento |

### Métricas de negócio (simuladas)

| Métrica | Tipo | Labels | Descrição |
|---------|------|--------|-----------|
| `jobs_processed_total` | Counter | `job_type`, `result` | Jobs processados (`success` / `error`) |
| `job_processing_seconds` | Histogram | `job_type` | Duração dos jobs (buckets: 0.05, 0.1, 0.25, 0.5, 1, 2 s) |
| `job_queue_size` | Gauge | — | Tamanho simulado da fila |

> Os três tipos de métrica do Prometheus aparecem aqui: **Counter** (só cresce e é usado com `rate()`), **Gauge** (sobe e desce) e **Histogram** (distribuição em buckets, que permite calcular percentis com `histogram_quantile()`).

---

## Executando localmente

### Pré-requisitos

- Docker e Docker Compose v2

### 1. Configure as credenciais do Grafana

```bash
cp .env.example .env
# edite GRAFANA_ADMIN_USER e GRAFANA_ADMIN_PASSWORD
```

### 2. Suba a stack

```bash
docker compose up -d --build
```

O Prometheus só sobe quando a API está **healthy**, graças a `depends_on.condition: service_healthy`.

### 3. (Opcional) Gere carga

O serviço `loadgen` fica atrás de um *profile* e só sobe quando pedido. Ele envia requisições válidas e inválidas em loop, o que deixa o dashboard com dados:

```bash
docker compose --profile load up -d
```

### 4. Acesse

| Serviço | URL |
|---------|-----|
| API (Swagger UI) | http://localhost:8000/docs |
| Métricas brutas | http://localhost:8000/metrics |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

> Todas as portas estão publicadas apenas em `127.0.0.1`, então os serviços não ficam expostos na rede local.

### Testando manualmente

```bash
curl -X POST http://localhost:8000/process/report    # sucesso (ou 500 simulado)
curl -X POST http://localhost:8000/process/invalido  # 404
curl http://localhost:8000/metrics | grep http_requests_total
```

### Encerrando

```bash
docker compose --profile load down        # mantém os volumes
docker compose --profile load down -v     # remove também os dados do Prometheus/Grafana
```

### Executando sem Docker

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

---

## Dashboard no Grafana

O Grafana é configurado **inteiramente como código**:

- [`datasource.yml`](monitoring/grafana/provisioning/datasources/datasource.yml) cadastra o Prometheus com um **UID fixo** (`prometheus`), que é referenciado pelo dashboard.
- [`dashboards.yml`](monitoring/grafana/provisioning/dashboards/dashboards.yml) carrega os dashboards da pasta com `allowUiUpdates: false`, então o JSON versionado é a fonte da verdade.
- O dashboard **FastAPI Metrics** é definido como página inicial.

| Painel | Consulta PromQL |
|--------|-----------------|
| Requisições/s | `sum(rate(http_requests_total[1m]))` |
| Taxa de erro 5xx | `100 * sum(rate(http_requests_total{status=~"5.."}[1m])) / clamp_min(sum(rate(http_requests_total[1m])), 1e-9)` |
| Latência p95 | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[1m])))` |
| Fila de jobs | `job_queue_size` |
| Req/s por rota e status | `sum by (method, path, status) (rate(http_requests_total[1m]))` |
| Latência p50/p95/p99 por rota | `histogram_quantile(0.xx, sum by (le, path) (...))` |
| Jobs/s por tipo e resultado | `sum by (job_type, result) (rate(jobs_processed_total[1m]))` |
| p95 por tipo de job | `histogram_quantile(0.95, sum by (le, job_type) (...))` |
| Requisições em andamento | `http_requests_in_progress` |

> O `clamp_min(..., 1e-9)` no painel de erro evita divisão por zero quando não há tráfego.

---

## Imagem Docker

O [`Dockerfile`](Dockerfile) segue boas práticas de segurança e tamanho:

| Prática | Por quê |
|---------|---------|
| **Build multi-stage** (`builder` → `runtime`) | A imagem final leva só o virtualenv pronto, sem cache do pip nem ferramentas de build. |
| **Virtualenv em `/opt/venv`** | Isola as dependências e facilita copiá-las entre estágios. |
| **Usuário sem privilégios** (UID/GID `10001`, sem shell nem home) | Reduz o impacto caso o container seja comprometido. O mesmo UID é exigido no Kubernetes. |
| **Código pertence ao root** | O processo da aplicação não consegue alterar o próprio código. |
| `PYTHONDONTWRITEBYTECODE` / `PYTHONUNBUFFERED` | Nenhum `.pyc` é gravado (compatível com FS somente leitura) e os logs saem na hora. |
| **`HEALTHCHECK` com `urllib`** | A imagem `slim` não tem `curl`, então a stdlib faz o papel. |
| **`CMD` na forma exec** | O Uvicorn roda como PID 1 e recebe o `SIGTERM` corretamente, o que permite um *graceful shutdown*. |
| **`.dockerignore` restritivo** | Deixa `.env`, `.git` e arquivos de monitoramento fora do contexto de build. |

No `compose.yaml` o container da API ainda roda com `read_only: true`, `cap_drop: [ALL]` e `no-new-privileges`.

---

## CI/CD com GitHub Actions

O workflow [`deploy.yml`](.github/workflows/deploy.yml) roda a cada push na `main`:

```mermaid
flowchart LR
    A["push na main"] --> B["Lint<br/>ruff check"]
    B -->|sucesso| C["Build com Buildx<br/>cache GHA"]
    C --> D["Push para GHCR<br/>:latest e :sha-xxxxxxx"]
```

Destaques:

- **`concurrency` com `cancel-in-progress`**: um push novo cancela o build anterior do mesmo branch.
- **Permissões mínimas**: o padrão é `contents: read`, e só o job de build recebe `packages: write`.
- **Autenticação com `GITHUB_TOKEN`**, sem segredos manuais.
- **`docker/metadata-action`** gera as tags `latest` e `sha-<commit>`, que é uma tag **imutável** e ideal para deploy, além dos labels OCI.
- **Cache de camadas (`type=gha`)** acelera os builds seguintes.
- O output do ruff usa o formato `github`, então os erros aparecem como anotações direto no PR.

---

## Deploy no Kubernetes

### Pré-requisitos

- Um cluster Kubernetes (kind, minikube, k3d ou gerenciado)
- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) instalado com o release name `kube-prometheus-stack`, que fornece os CRDs `ServiceMonitor` e `PrometheusRule`

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
```

### Aplicando os manifestos

```bash
# (opcional) fixe uma tag imutável gerada pelo CI
cd k8s && kustomize edit set image ghcr.io/guilhermexl/fastapi-metrics:sha-1a2b3c4 && cd ..

kubectl apply -k k8s/
kubectl -n fastapi-metrics get pods,svc,servicemonitor,prometheusrule
```

### Imagem privada no GHCR

Se o pacote for privado, crie o secret e descomente `imagePullSecrets` no `deployment.yaml`:

```bash
kubectl -n fastapi-metrics create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=<seu-usuario> \
  --docker-password=<PAT com read:packages>
```

### Testando

```bash
kubectl -n fastapi-metrics port-forward svc/fastapi-metrics 8000:8000
```

### Decisões de design nos manifestos

| Recurso | Decisão | Motivo |
|---------|---------|--------|
| Namespace | `pod-security.kubernetes.io/enforce: restricted` | O cluster rejeita pods que não seguem o perfil mais rígido de segurança. |
| Deployment | `replicas: 2` + 1 worker Uvicorn por pod | O `prometheus_client` mantém as métricas **por processo**. Para escalar, aumento réplicas em vez de workers. |
| Deployment | `maxSurge: 1`, `maxUnavailable: 0` | O rollout nunca reduz a capacidade disponível. |
| Deployment | `topologySpreadConstraints` | Distribui as réplicas entre nós diferentes. |
| Pod | `runAsNonRoot`, UID 10001, `seccompProfile: RuntimeDefault` | Combina com o usuário criado no Dockerfile. |
| Container | `readOnlyRootFilesystem`, `drop: [ALL]`, sem privilege escalation | Superfície de ataque mínima. `/tmp` é um `emptyDir` limitado a 16 Mi. |
| Pod | `automountServiceAccountToken: false` | A API não conversa com o kube-apiserver. |
| Probes | readiness + liveness em `/health` | O tráfego só chega a pods prontos, e pods travados são reiniciados. |
| Lifecycle | `preStop: sleep 5` | Dá tempo para o pod sair dos Endpoints antes de receber o `SIGTERM`, evitando erros durante o rollout. |
| Resources | requests `100m/128Mi`, limits `500m/256Mi` | O limite de CPU é a base do alerta de saturação. |
| Service | porta nomeada `http` | O `ServiceMonitor` referencia a porta pelo nome. |
| ServiceMonitor | label `release: kube-prometheus-stack` | Precisa casar com o `serviceMonitorSelector` do Prometheus. |

---

## Alertas e runbooks

O [`prometheusrule.yaml`](k8s/prometheusrule.yaml) tem dois grupos.

### Recording rules

Elas pré-calculam expressões caras ou reutilizadas, seguindo a convenção `nível:métrica:operações`:

| Regra | O que calcula |
|-------|---------------|
| `pod:fastapi_cpu_usage_cores:rate5m` | Uso de CPU por pod (cAdvisor) |
| `pod:fastapi_cpu_limit_cores:sum` | Limite de CPU por pod (kube-state-metrics) |
| `pod:fastapi_cpu_saturation:ratio` | Uso ÷ limite |
| `pod:fastapi_cpu_throttled_periods:ratio_rate5m` | Fração de períodos CFS com throttling |
| `service:fastapi_http_requests:rate5m` | Req/s (sem `/health`) |
| `service:fastapi_http_request_duration_seconds:p95_5m` | Latência p95 (soma os buckets **antes** do `histogram_quantile`, mantendo `le`) |
| `service:fastapi_http_requests_slower_than_1s:ratio_rate5m` | Fração de requisições acima de 1s, usando o bucket `le="1.0"` (valor exato e agregável) |

### Alertas

| Alerta | Condição | Severidade |
|--------|----------|------------|
| `FastAPICPUSaturationHigh` | CPU > 80% do limite por 10 min | warning |
| `FastAPICPUSaturationCritical` | CPU > 95% do limite por 5 min | critical |
| `FastAPICPUThrottlingHigh` | > 25% dos períodos CFS com throttling por 15 min | warning |
| `FastAPIHighLatencyP95` | p95 > 1s por 10 min **e** tráfego > 0.1 req/s | warning |
| `FastAPISlowRequestsRatioHigh` | > 10% das requisições acima de 1s por 5 min **e** tráfego > 0.1 req/s | critical |
| `FastAPIMetricsAbsent` | Nenhum target UP por 5 min (**meta-alerta**) | critical |

Algumas escolhas importantes:

- **`for:`** evita alertas por picos momentâneos.
- **Guarda de tráfego mínimo**: com pouco volume, o p95 é só ruído estatístico.
- **`/health` fica de fora** das métricas de latência, para que as probes rápidas não "diluam" a latência real.
- **Meta-alerta com `absent()`**: se o scrape parar, todos os outros alertas ficam silenciosos, então esse caso também precisa ser detectado.
- Cada alerta tem um **`runbook_url`** que aponta para [`docs/runbooks.md`](docs/runbooks.md), com os passos de diagnóstico e mitigação.

---

## O que estou aprendendo

Este projeto é o meu laboratório para sair do "funciona na minha máquina" e chegar a um serviço **observável, seguro e pronto para produção**.

### Observabilidade e instrumentação
- Os três tipos de métrica do Prometheus (Counter, Gauge e Histogram) e quando usar cada um.
- Instrumentar uma aplicação com **middleware** em vez de espalhar código de métrica pelos handlers.
- **Cardinalidade de labels**: usar o template da rota em vez da URL e por que isso importa para a memória do Prometheus.
- Diferenciar **métricas técnicas** (HTTP) de **métricas de negócio** (jobs, fila).
- Escolher **buckets de histograma** e entender que o percentil calculado é uma aproximação.

### PromQL e SRE
- `rate()`, `sum by`, `histogram_quantile()`, `clamp_min()`, `absent()` e *vector matching* com `on (...)`.
- Por que **quantis não são agregáveis**, mas razões de contadores (buckets) são.
- **Recording rules** e convenções de nomenclatura.
- Escrever **alertas acionáveis**: duração mínima, guarda de tráfego, severidade, meta-alertas e runbooks.
- Os sinais de **saturação** (CPU, throttling CFS) e **latência**, dois dos *Golden Signals*.

### Containers e segurança
- **Builds multi-stage** e imagens enxutas.
- Rodar como **usuário não-root**, com filesystem somente leitura e sem capabilities.
- O papel do **PID 1** e do tratamento de sinais para um *graceful shutdown*.
- Healthchecks sem depender de binários externos.

### Infraestrutura como código
- Provisionar **Grafana como código** (datasources e dashboards versionados).
- Orquestrar serviços com **Docker Compose** (healthchecks, `depends_on`, profiles, volumes).
- **Kubernetes**: Deployment, Service, probes, estratégias de rollout, `securityContext`, Pod Security Admission e topology spread.
- **Kustomize** para compor manifestos e gerenciar tags de imagem.
- O **Prometheus Operator** e seus CRDs (`ServiceMonitor`, `PrometheusRule`).

### CI/CD
- Pipelines no **GitHub Actions** com dependência entre jobs, concorrência e **princípio do menor privilégio**.
- Publicar imagens no **GHCR** com tags imutáveis (`sha-xxxxxxx`) e cache de camadas.
- Lint automatizado com **ruff**.

---

## Próximos passos

- [ ] Testes automatizados com `pytest` + `httpx` e uma etapa de testes no CI
- [ ] Scan de vulnerabilidades da imagem (Trivy) no pipeline
- [ ] `HorizontalPodAutoscaler` baseado em CPU ou métricas customizadas
- [ ] Dashboard do Grafana provisionado no cluster via ConfigMap
- [ ] Tracing distribuído com OpenTelemetry e logs estruturados
- [ ] SLOs com alertas de *burn rate*
- [ ] Deploy contínuo via GitOps (Argo CD / Flux)

---

## Autor

**Guilherme** — [@guilhermexl](https://github.com/guilhermexl)
