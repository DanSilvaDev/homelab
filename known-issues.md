# Problemas Conhecidos / Known Issues

🇧🇷 [Português](#português) | 🇺🇸 [English](#english)

---

## Português

Problemas já identificados e **ainda não resolvidos** neste homelab. Diferente de [`troubleshooting/`](troubleshooting/) (problemas já resolvidos, com causa raiz e correção documentadas), tudo listado aqui está em aberto. Dois status possíveis: 🔴 **em investigação** (causa raiz ainda não confirmada, ou já confirmada mas corrigível por nós) ou 🔵 **bloqueado por upstream** (causa raiz confirmada, mas a correção depende de um projeto de terceiros — ver skill `track-upstream-blocker`).

Quando um problema daqui for resolvido: escreva o post-mortem em `troubleshooting/` (ver skill `create-troubleshooting-doc`), adicione a linha correspondente em [`troubleshooting.md`](troubleshooting.md), e remova a entrada e o arquivo daqui.

| Problema | Componente | Tags | Data | Link |
|---|---|---|---|---|
| Após reboot do worker3, os pods antigos do Wolf e do Jellyfin ficam `Failed` (`UnexpectedAdmissionError`) e acumulam no cluster; as réplicas novas sobem normalmente | worker3, generic-device-plugin, Wolf, Jellyfin | Node, GPU, Device Plugin, Kubelet | 2026-12-05 | [worker3_gpu_pods_failed_unexpectedadmissionerror_after_reboot.md](known-issues/worker3_gpu_pods_failed_unexpectedadmissionerror_after_reboot.md) |
| `reboot` no worker1 às vezes desliga tudo (inclusive o vídeo) mas a máquina não reinicia; precisa do botão físico | worker1 (firmware/kernel) | Hardware, Node, Boot | 2026-12-05 | [worker1_reboot_hangs_after_shutdown.md](known-issues/worker1_reboot_hangs_after_shutdown.md) |
| Grafana fica sem resposta ao carregar logs pela primeira vez e a consulta termina com erro de busca de dados | Grafana, Loki | Observability, Grafana, Loki, Resources | 2026-11-25 | [grafana_unresponsive_first_log_load.md](known-issues/grafana_unresponsive_first_log_load.md) |
| worker3 fica `NotReady` e trava (sem vídeo/teclado) após perder o IPv4 da `enp6s0`; NFS `hard` trava o node; volta ao recolocar o cabo | worker3, roteador (DHCP), k3s-agent, NFS | Network, Node, DHCP, NFS | 2026-11-24 | [worker3_notready_hang_ipv4_address_lost.md](known-issues/worker3_notready_hang_ipv4_address_lost.md) |
| 🔵 CronJob do Recyclarr trava e dispara `KubeJobNotCompleted` (branch `v8` inexistente, loop de retry infinito) | Recyclarr, CronJob, Alertmanager | Media Stack, CronJob, Alertmanager | 2026-11-08 | [recyclarr_cronjob_hangs_kubejobnotcompleted.md](known-issues/recyclarr_cronjob_hangs_kubejobnotcompleted.md) |
| qBittorrent trava com frequência em "Downloading metadata" | qBittorrent, Gluetun | Media Stack, VPN, Network | 2026-11-08 | [qbittorrent_stuck_downloading_metadata.md](known-issues/qbittorrent_stuck_downloading_metadata.md) |

---

## English

Problems already identified and **not yet resolved** in this homelab. Unlike [`troubleshooting/`](troubleshooting/) (already-resolved problems, with root cause and fix documented), everything listed here is open. Two possible statuses: 🔴 **under investigation** (root cause not yet confirmed, or confirmed but fixable by us) or 🔵 **blocked on upstream** (root cause confirmed, but the fix depends on a third-party project — see the `track-upstream-blocker` skill).

When a problem here gets resolved: write the post-mortem in `troubleshooting/` (see the `create-troubleshooting-doc` skill), add the corresponding row to [`troubleshooting.md`](troubleshooting.md), and remove the entry and the file from here.

| Problem | Component | Tags | Date | Link |
|---|---|---|---|---|
| After a worker3 reboot, the old Wolf and Jellyfin pods end up `Failed` (`UnexpectedAdmissionError`) and pile up in the cluster; the new replicas start normally | worker3, generic-device-plugin, Wolf, Jellyfin | Node, GPU, Device Plugin, Kubelet | 2026-12-05 | [worker3_gpu_pods_failed_unexpectedadmissionerror_after_reboot.md](known-issues/worker3_gpu_pods_failed_unexpectedadmissionerror_after_reboot.md) |
| `reboot` on worker1 sometimes shuts everything down (video included) but the machine never restarts; needs the physical button | worker1 (firmware/kernel) | Hardware, Node, Boot | 2026-12-05 | [worker1_reboot_hangs_after_shutdown.md](known-issues/worker1_reboot_hangs_after_shutdown.md) |
| Grafana becomes unresponsive when loading logs for the first time and the query ends with a data-fetch error | Grafana, Loki | Observability, Grafana, Loki, Resources | 2026-11-25 | [grafana_unresponsive_first_log_load.md](known-issues/grafana_unresponsive_first_log_load.md) |
| worker3 goes `NotReady` and hangs (no video/keyboard) after losing the `enp6s0` IPv4; `hard` NFS hangs the node; recovers when the cable is replugged | worker3, router (DHCP), k3s-agent, NFS | Network, Node, DHCP, NFS | 2026-11-24 | [worker3_notready_hang_ipv4_address_lost.md](known-issues/worker3_notready_hang_ipv4_address_lost.md) |
| 🔵 Recyclarr CronJob hangs and fires `KubeJobNotCompleted` (nonexistent `v8` branch, infinite retry loop) | Recyclarr, CronJob, Alertmanager | Media Stack, CronJob, Alertmanager | 2026-11-08 | [recyclarr_cronjob_hangs_kubejobnotcompleted.md](known-issues/recyclarr_cronjob_hangs_kubejobnotcompleted.md) |
| qBittorrent frequently gets stuck on "Downloading metadata" | qBittorrent, Gluetun | Media Stack, VPN, Network | 2026-11-08 | [qbittorrent_stuck_downloading_metadata.md](known-issues/qbittorrent_stuck_downloading_metadata.md) |
