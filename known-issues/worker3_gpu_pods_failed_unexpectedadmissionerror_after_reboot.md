# Known Issue: pods com GPU ficam `Failed` (`UnexpectedAdmissionError`) após reboot do worker3 / GPU pods end up `Failed` (`UnexpectedAdmissionError`) after a worker3 reboot

🇧🇷 [Português](#português) | 🇺🇸 [English](#english)

---

## Português

**Status**: 🔴 Causa identificada — ação pendente (por enquanto, limpeza manual)
**Componente(s)**: worker3, generic-device-plugin (`devic.es/amdgpu`), Wolf (`gaming`), Jellyfin (`media`)
**Identificado em**: 2026-12-05

Depois de um reboot do worker3, os pods do Wolf e do Jellyfin que existiam antes ficam no cluster com status `Unknown`/`Failed` e `reason: UnexpectedAdmissionError`, sem `deletionTimestamp`. O ReplicaSet cria pods novos, que sobem normalmente em cerca de 1 minuto, então o serviço se recupera sozinho. Os pods antigos, porém, **ficam no cluster indefinidamente**.

Observado em 2026-12-05: `wolf-6c57547b97-ns7jx` (10 dias) e `jellyfin-deployment-6844f66657-2s2zm` (11 dias), num reboot de ~30 s (sem relação com eviction por `NotReady`, que exigiria 5 min).

### Causa identificada

Os dois Deployments pedem o recurso estendido `devic.es/amdgpu`. No boot, o kubelet tenta readmitir os pods que já estavam atribuídos ao node antes de o generic-device-plugin (DaemonSet, também reiniciado no boot) se registrar de novo. Nesse instante o node tem 0 `devic.es/amdgpu` alocável, a admissão falha e o pod vai para `Failed`, que não é reiniciado. O ReplicaSet cria a réplica substituta, que entra quando o plugin já registrou.

É um comportamento conhecido do kubelet com device plugins após reboot. Pods terminados só são removidos pelo garbage collector acima de um limite de 12.500 por padrão, na prática nunca num homelab.

Ainda não conferido: o texto exato de `.status.message` dos pods (`kubectl -n gaming get pod <pod> -o jsonpath='{.status.message}'`).

### Ação sugerida (ainda não aplicada)

Impacto atual: só acúmulo de objetos `Failed` (o desligamento noturno pode gerar um par por dia). Limpeza manual:

```bash
kubectl delete pods -n gaming --field-selector status.phase=Failed
kubectl delete pods -n media  --field-selector status.phase=Failed
```

Opções para resolver de vez, a avaliar:
- **CronJob de limpeza** dos pods `Failed` nesses namespaces (precisa de ServiceAccount + Role com `delete` em `pods`).
- Conferir se versões novas do k3s/Kubernetes já tratam a readmissão (o kubelet pode esperar o device plugin antes de rejeitar).
- Não usar `-A` na limpeza: apagaria pods `Failed` de Jobs que podem ser úteis para diagnóstico.

---

## English

**Status**: 🔴 Cause identified — action pending (manual cleanup for now)
**Component(s)**: worker3, generic-device-plugin (`devic.es/amdgpu`), Wolf (`gaming`), Jellyfin (`media`)
**Identified on**: 2026-12-05

After a worker3 reboot, the Wolf and Jellyfin pods that existed before stay in the cluster with status `Unknown`/`Failed` and `reason: UnexpectedAdmissionError`, with no `deletionTimestamp`. The ReplicaSet creates new pods, which come up normally in about 1 minute, so the service recovers on its own. The old pods, however, **stay in the cluster indefinitely**.

Observed on 2026-12-05: `wolf-6c57547b97-ns7jx` (10 days old) and `jellyfin-deployment-6844f66657-2s2zm` (11 days old), on a ~30 s reboot (unrelated to `NotReady` eviction, which would take 5 min).

### Identified cause

Both Deployments request the extended resource `devic.es/amdgpu`. At boot, the kubelet tries to readmit the pods that were already assigned to the node before the generic-device-plugin (a DaemonSet, also restarted at boot) registers again. At that moment the node has 0 allocatable `devic.es/amdgpu`, admission fails and the pod goes to `Failed`, which isn't restarted. The ReplicaSet creates the replacement replica, which gets in once the plugin has registered.

This is known kubelet behavior with device plugins after a reboot. Terminated pods are only removed by the garbage collector above a threshold of 12,500 by default, which in practice never happens in a homelab.

Not checked yet: the exact `.status.message` text of the pods (`kubectl -n gaming get pod <pod> -o jsonpath='{.status.message}'`).

### Suggested action (not yet applied)

Current impact: only accumulating `Failed` objects (the nightly shutdown can produce a pair per day). Manual cleanup:

```bash
kubectl delete pods -n gaming --field-selector status.phase=Failed
kubectl delete pods -n media  --field-selector status.phase=Failed
```

Options for a permanent fix, to be evaluated:
- **A cleanup CronJob** for `Failed` pods in these namespaces (needs a ServiceAccount + Role with `delete` on `pods`).
- Check whether newer k3s/Kubernetes versions already handle readmission (the kubelet could wait for the device plugin before rejecting).
- Don't use `-A` for the cleanup: it would delete `Failed` pods from Jobs that may be useful for diagnosis.
