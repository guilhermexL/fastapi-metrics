# Runbooks — fastapi-metrics

## FastAPICPUSaturationHigh
Uso de CPU > 80% do limite por 10 min.
1. `kubectl -n fastapi-metrics top pods`
2. Verifique se o tráfego subiu (painel "Requisições/s") ou se é regressão de código (rollout recente: `kubectl -n fastapi-metrics rollout history deploy/fastapi-metrics`).
3. Mitigação: `kubectl -n fastapi-metrics scale deploy/fastapi-metrics --replicas=<n>` ou aumente `limits.cpu`.

## FastAPICPUSaturationCritical
CPU > 95% do limite por 5 min. Mesmos passos acima, com urgência; probes podem falhar e causar restarts (`kubectl -n fastapi-metrics get pods`).

## FastAPICPUThrottlingHigh
> 25% dos períodos CFS limitados. O limite de CPU está apertado para os picos, mesmo que a média pareça ok. Aumente `limits.cpu` ou o número de réplicas.

## FastAPIHighLatencyP95
p95 > 1s por 10 min (com tráfego > 0.1 req/s).
1. Correlacione com os alertas de CPU (saturação/throttling).
2. Veja qual rota/job está lento no Grafana (painéis de latência por rota e por tipo de job).
3. Verifique dependências externas e rollouts recentes; considere `kubectl rollout undo`.

## FastAPISlowRequestsRatioHigh
> 10% das requisições acima de 1s por 5 min. Impacto direto no usuário — siga os passos do p95 e priorize mitigação (escalar/rollback).

## FastAPIMetricsAbsent
Nenhum target UP para `job="fastapi-metrics"`.
1. `kubectl -n fastapi-metrics get pods,svc,servicemonitor`
2. Confira se o label `release` do ServiceMonitor casa com o `serviceMonitorSelector` do Prometheus.
3. Prometheus UI → Status → Targets: procure erros de scrape.
