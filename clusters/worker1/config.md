# Worker1 (k3s) - Resumo de Configuração

Host físico: HP EliteDesk 705 G3 Desktop Mini (bare metal, sem virtualização)
Status: **No cluster como `agent`** (`v1.36.5+k3s1`). Reinstalado do zero em 2026-12-05 após a falha do SSD do sistema — ver [worker1_system_ssd_failure_and_reinstall.md](../../troubleshooting/worker1_system_ssd_failure_and_reinstall.md). Antes disso, o worker1 não tinha `config.md` próprio; o histórico dele está nos troubleshooting docs listados no fim.

## Hardware

- **Modelo**: HP EliteDesk 705 G3 Desktop Mini
- **CPU**: AMD PRO A10-9700E R7 (4C + 6G, vídeo integrado)
- **Memória RAM**: 14 GiB visíveis ao Linux (`free -h`; o restante fica reservado para o vídeo integrado)
- **Storage**: SSD Adata 240 GB (trocado em 2026-12-05; o anterior morreu sem aviso no SMART)
- **NIC**: onboard Broadcom BCM5762 (`tg3`, PCI `14e4:1687`), interface **`enp1s0`** (era `eno1` antes da reinstalação), MAC `3c:52:82:99:00:5e`. Bug conhecido sob carga neste chip/hardware, mitigado com `highdma off` — ver [worker1_tg3_bcm5762_highdma_udev_workaround.md](../../troubleshooting/worker1_tg3_bcm5762_highdma_udev_workaround.md)
- **Adaptador USB RTL8153** (`00:e0:4c:1a:7e:38`): testado e **retirado** em 2026-12-05 — sem WoL no S5 por USB, instável na USB 3.0. Ver o troubleshooting da reinstalação

### BIOS

- Versão **`P26 Ver. 02.44`** (atualizada de `02.04` em 2026-12-05, pelo F10 via rede)
- Ajustes recomendados na reinstalação (conferir se ficaram aplicados após a atualização): SATA em AHCI, boot UEFI, *S5 Maximum Power Savings* desativado, *S5 Wake on LAN* ativado. O BIOS **não tem** opção de wake por USB

## Sistema operacional

- Distro: Ubuntu Server 26.04.1 LTS (mesma dos outros nodes), reinstalado em 2026-12-05
- Kernel: `7.0.0-30-generic`
- Hostname: `worker1`
- Usuário: `kubecluster`
- Método de reboot do kernel: `acpi` / `cold` (padrão) — reboot às vezes trava no fim, ver [known-issue](../../known-issues/worker1_reboot_hangs_after_shutdown.md)
- Swap: `/swap.img` de 4 GB (padrão do instalador; o worker3 tem 8 GB, também padrão)
- Journal persistente (`/var/log/journal`)

### Storage (LVM)

| Item | Tamanho | Uso |
|---|---|---|
| `sda1` | 1 GB | `/boot/efi` |
| `sda2` | 2 GB | `/boot` |
| `ubuntu-vg/ubuntu-lv` | 216 GB (VG inteiro) | `/` — sistema, k3s, imagens de container |

### Rede

- IP **fixo** `192.168.3.102/24` na `enp1s0`, gateway `192.168.3.1`, DNS `192.168.3.200` — `/etc/netplan/90-worker1.yaml` (o `50-cloud-init.yaml` do subiquity só faz `match`/`set-name: enp1s0`)
- `accept-ra: false`: sem IPv6 global (evita o `secondaryNodeIP` do k3s quando o ISP troca o prefixo — ver [known-issue do worker3](../../known-issues/worker3_notready_hang_ipv4_address_lost.md))
- `wakeonlan: true` no netplan
- Rede do cloud-init desativada: `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`
- `/etc/udev/rules.d/80-tg3-fix.rules`: `highdma off` na placa `tg3` (casa por driver/PCI ID)

### Exceções no host (convenção 5)

- `nfs-common` (o mesmo dos outros nodes, para os PVs NFS do TrueNAS)
- Regra udev do `tg3` (acima)
- `HandlePowerKey=ignore` via drop-in `/etc/systemd/logind.conf.d/10-ignore-power-key.conf` — motivo em [worker1_unexpected_poweroff_investigation.md](../../troubleshooting/worker1_unexpected_poweroff_investigation.md)

## Contexto do cluster k3s

- Join como `agent` apontando para o VIP `https://192.168.3.101:6443`, binário copiado do control-plane via `scp -3` (o ISP bloqueia `*.githubusercontent.com`)
- `/etc/rancher/k3s/config.yaml`: `node-ip: 192.168.3.102`, `node-name: worker1`
- Node registrado só com `192.168.3.102,worker1` (sem IPv6) — primeiro node no padrão "IP fixo + `node-ip`"
- DaemonSets no node: `alloy`, `node-exporter`, `loki-canary`
- Desligamento noturno: mesma janela dos outros workers e do TrueNAS — ver "Gerenciamento de energia" em [`ia/CLAUDE.md`](../../ia/CLAUDE.md). Religar por WoL na `enp1s0`

### Próximos passos
- [x] SSD novo, BIOS `02.44`, Ubuntu Server 26.04.1 (2026-12-05)
- [x] Rede: IP fixo na `enp1s0`, `accept-ra: false`, cloud-init desativado, regra udev do `tg3`
- [x] Join no k3s com `node-ip`; `Ready` e DaemonSets `Running` (2026-12-05)
- [x] SSH só por chave: chave pública via `ssh-copy-id`, senha desabilitada no drop-in `/etc/ssh/sshd_config.d/00-disable-password.conf` (2026-12-05)
- [x] `HandlePowerKey=ignore` ativo, `nfs-common` instalado + mount de teste `OK` nos 3 exports, label `node-role.kubernetes.io/worker` (ROLES `worker`) (2026-12-05)
- [x] `highdma: off` e `Wake-on: g` na `enp1s0` antes do reboot de validação (2026-12-05)
- [x] Reboot de validação: `highdma: off`, `Wake-on: g`, só `192.168.3.102` + `fe80::` na `enp1s0`, `k3s-agent` `active` (2026-12-05)
- [x] WoL pela `enp1s0`: `poweroff`, magic packet do control-plane para `3c:52:82:99:00:5e` → node ligou e voltou a `Ready` (2026-12-05)
- [x] Reserva DHCP do `.102` no roteador trocada para o MAC da onboard `3c:52:82:99:00:5e` (guarda contra conflito; o IP em si é fixo no netplan) (2026-12-05)
- [ ] Investigar o reboot que trava ([known-issue](../../known-issues/worker1_reboot_hangs_after_shutdown.md)) — teste com `reboot/type = efi` iniciado
- [ ] Acompanhar a `enp1s0` sob carga (restarts do `node-exporter`, `NotReady`, `journalctl -k | grep -i tg3`)

## Log de comandos executados

```bash
# [PC] antes da reinstalação (2026-12-05)
kubectl get pods -A -o wide --field-selector spec.nodeName=worker1   # só DaemonSets
kubectl delete node worker1
ssh-keygen -R 192.168.3.102

# [worker1] rede: ver troubleshooting/worker1_system_ssd_failure_and_reinstall.md (seção 4)

# [worker1] botão de energia
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandlePowerKey=ignore\n' | sudo tee /etc/systemd/logind.conf.d/10-ignore-power-key.conf
sudo systemctl kill -s HUP systemd-logind

# [worker1] NFS
sudo apt update && sudo apt install -y nfs-common
for p in /mnt/ssd-apps/k8s /mnt/data/k8s /mnt/data/midias; do
  sudo mount -t nfs 192.168.3.103:$p /mnt && echo "OK $p" && sudo umount /mnt || echo "FAIL $p"
done

# Join no k3s
# [PC, Git Bash]
scp -3 kubecluster@192.168.3.100:/usr/local/bin/k3s kubecluster@192.168.3.102:~/
# [worker1]
sudo install -m 755 ~/k3s /usr/local/bin/k3s && rm ~/k3s && k3s --version
sudo mkdir -p /etc/rancher/k3s
printf 'node-ip: 192.168.3.102\nnode-name: worker1\n' | sudo tee /etc/rancher/k3s/config.yaml
sudo -v
read -rs K3S_TOKEN && export K3S_TOKEN        # token de /var/lib/rancher/k3s/server/node-token no control-plane
curl -sfL https://get.k3s.io | INSTALL_K3S_SKIP_DOWNLOAD=true INSTALL_K3S_VERSION="v1.36.5+k3s1" K3S_URL=https://192.168.3.101:6443 sh -s - agent
unset K3S_TOKEN
# [PC]
kubectl label node worker1 node-role.kubernetes.io/worker=
kubectl get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,IPS:.status.addresses[*].address,VER:.status.nodeInfo.kubeletVersion
kubectl get pods -A -o wide --field-selector spec.nodeName=worker1

# Wake-on-LAN (2026-12-05)
# [worker1]
sudo poweroff
# [control-plane] magic packet para o MAC da enp1s0 (python3 do sistema, sem instalar nada)
python3 -c 'import socket;p=b"\xff"*6+bytes.fromhex("3c528299005e")*16;s=socket.socket(socket.AF_INET,socket.SOCK_DGRAM);s.setsockopt(socket.SOL_SOCKET,socket.SO_BROADCAST,1);s.sendto(p,("192.168.3.255",9))'
# [PC]
kubectl get nodes -w                                                     # worker1 NotReady -> Ready
```

## Histórico (troubleshooting)

- [worker1_eno1_nic_link_down.md](../../troubleshooting/worker1_eno1_nic_link_down.md)
- [worker1_unexpected_poweroff_investigation.md](../../troubleshooting/worker1_unexpected_poweroff_investigation.md)
- [worker1_tg3_bcm5762_highdma_udev_workaround.md](../../troubleshooting/worker1_tg3_bcm5762_highdma_udev_workaround.md)
- [worker1_system_ssd_failure_and_reinstall.md](../../troubleshooting/worker1_system_ssd_failure_and_reinstall.md)
