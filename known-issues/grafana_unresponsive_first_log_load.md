# Known Issue: Grafana fica sem resposta ao carregar logs pela primeira vez / Grafana becomes unresponsive when loading logs for the first time

🇧🇷 [Português](#português) | 🇺🇸 [English](#english)

---

## Português

**Status**: 🔴 Em investigação — nenhum diagnóstico executado ainda
**Componente(s)**: Grafana (`kube-prometheus-stack`, namespace `monitoring`), Loki (modo Monolithic)
**Identificado em**: 2026-11-25
**Relacionado**: [grafana_oomkilled_memory_limit.md](../troubleshooting/grafana_oomkilled_memory_limit.md) (OOMKilled do Grafana em 2026-10-27, resolvido subindo o limite de memória)

Na primeira consulta de logs (Explore/dashboards com datasource Loki), o Grafana parece morrer: fica um tempo sem responder e a consulta termina com erro de que não conseguiu buscar os dados. Consultas seguintes podem funcionar normalmente.

### Hipóteses / o que já foi tentado

Nada foi investigado ainda. As hipóteses vêm só do sintoma e da configuração atual do repositório:

- **OOMKilled do Grafana (suspeita principal)**: o container pode estar batendo no teto de memória ao processar o resultado da primeira consulta. Os limites atuais em `infrastructure/monitoring/values.yaml` são `requests: 100m/192Mi`, `limits: 500m/512Mi`. Esse mesmo componente já teve OOMKilled antes, com um limite menor.
- **Throttling de CPU do Grafana**: o limite de `500m` pode deixar a primeira consulta lenta a ponto de as probes falharem, mesmo sem OOM.
- **O lado do Loki, não do Grafana**: o pod `singleBinary` do Loki (limite `512Mi` em `infrastructure/logging/loki-values.yaml`) pode estar sendo morto ou demorando na primeira consulta (cache frio). O Grafana então só repassa o timeout/erro.

### Diagnóstico sugerido (ainda não executado)

Logo depois de reproduzir o problema:

```bash
# Grafana: reinícios e motivo da última terminação (OOMKilled / exitCode 137?)
kubectl -n monitoring get pod -l app.kubernetes.io/name=grafana
kubectl -n monitoring get pod -l app.kubernetes.io/name=grafana \
  -o jsonpath='{.items[0].status.containerStatuses[?(@.name=="grafana")].lastState}'

# Loki: mesma checagem (o namespace pode variar, ver infrastructure/logging/)
kubectl get pod -A -l app.kubernetes.io/name=loki
kubectl get pod -A -l app.kubernetes.io/name=loki \
  -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.containerStatuses[*].lastState}{"\n"}{end}'

# Eventos (probes falhando, OOM, BackOff)
kubectl -n monitoring get events --sort-by=.lastTimestamp | grep -i -E "grafana|oom|unhealthy|backoff"

# Uso atual vs. limites, rodando durante a consulta
kubectl -n monitoring top pod -l app.kubernetes.io/name=grafana --containers
kubectl top pod -A -l app.kubernetes.io/name=loki --containers

# Logs do Grafana durante a consulta (timeout do datasource, erro de proxy)
kubectl -n monitoring logs deploy/kube-prometheus-stack-grafana -c grafana --since=10m | grep -i -E "loki|timeout|error"
```

No Prometheus, as métricas `container_memory_working_set_bytes` e `container_cpu_cfs_throttled_periods_total` dos pods do Grafana e do Loki mostram se algum deles chegou no limite no momento do erro. O nome do deployment do Grafana acima é uma suposição; confirme com `kubectl -n monitoring get deploy`.

---

## English

**Status**: 🔴 Under investigation — no diagnostics run yet
**Component(s)**: Grafana (`kube-prometheus-stack`, namespace `monitoring`), Loki (Monolithic mode)
**Identified on**: 2026-11-25
**Related**: [grafana_oomkilled_memory_limit.md](../troubleshooting/grafana_oomkilled_memory_limit.md) (Grafana OOMKilled on 2026-10-27, fixed by raising the memory limit)

On the first log query (Explore/dashboards with the Loki datasource), Grafana seems to die: it stops responding for a while and the query ends with an error saying it couldn't fetch the data. Later queries may work normally.

### Hypotheses / what's already been tried

Nothing has been investigated yet. The hypotheses come only from the symptom and the repository's current configuration:

- **Grafana OOMKilled (main suspect)**: the container may be hitting its memory ceiling while processing the result of the first query. Current limits in `infrastructure/monitoring/values.yaml` are `requests: 100m/192Mi`, `limits: 500m/512Mi`. This same component was OOMKilled before, with a lower limit.
- **Grafana CPU throttling**: the `500m` limit may make the first query slow enough for the probes to fail, even without an OOM.
- **The Loki side, not Grafana**: the Loki `singleBinary` pod (limit `512Mi` in `infrastructure/logging/loki-values.yaml`) may be getting killed or be slow on the first query (cold cache). Grafana then just passes the timeout/error through.

### Suggested diagnostics (not yet run)

Right after reproducing the problem:

```bash
# Grafana: reinícios e motivo da última terminação (OOMKilled / exitCode 137?)
kubectl -n monitoring get pod -l app.kubernetes.io/name=grafana
kubectl -n monitoring get pod -l app.kubernetes.io/name=grafana \
  -o jsonpath='{.items[0].status.containerStatuses[?(@.name=="grafana")].lastState}'

# Loki: mesma checagem (o namespace pode variar, ver infrastructure/logging/)
kubectl get pod -A -l app.kubernetes.io/name=loki
kubectl get pod -A -l app.kubernetes.io/name=loki \
  -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.containerStatuses[*].lastState}{"\n"}{end}'

# Eventos (probes falhando, OOM, BackOff)
kubectl -n monitoring get events --sort-by=.lastTimestamp | grep -i -E "grafana|oom|unhealthy|backoff"

# Uso atual vs. limites, rodando durante a consulta
kubectl -n monitoring top pod -l app.kubernetes.io/name=grafana --containers
kubectl top pod -A -l app.kubernetes.io/name=loki --containers

# Logs do Grafana durante a consulta (timeout do datasource, erro de proxy)
kubectl -n monitoring logs deploy/kube-prometheus-stack-grafana -c grafana --since=10m | grep -i -E "loki|timeout|error"
```

In Prometheus, the `container_memory_working_set_bytes` and `container_cpu_cfs_throttled_periods_total` metrics for the Grafana and Loki pods show whether either one hit its limit when the error happened. The Grafana deployment name above is an assumption; confirm it with `kubectl -n monitoring get deploy`.
