# Known Issue: worker3 fica NotReady e trava após perder o endereço IPv4 / worker3 goes NotReady and hangs after losing its IPv4 address

🇧🇷 [Português](#português) | 🇺🇸 [English](#english)

---

## Português

**Status**: 🔴 Causa provável identificada (não comprovada) — mitigação (IP fixo nos nodes) pendente
**Componente(s)**: worker3 (`enp6s0`, Realtek RTL8125, `systemd-networkd`), roteador Huawei WiFi BE3 (DHCP), k3s-agent, mounts NFS do TrueNAS
**Identificado em**: 2026-11-24
**Relacionado**: [worker1_system_ssd_failure_and_reinstall.md](../troubleshooting/worker1_system_ssd_failure_and_reinstall.md) (o roteador também ignorou a reserva DHCP do worker1 no mesmo dia)

O worker3 ficou `NotReady` com o servidor ligado. Monitor e teclado conectados nele não respondiam. Ao tirar e recolocar o cabo de rede, tudo voltou, inclusive vídeo e teclado, sem reboot.

#### Linha do tempo (2026-11-24, horário local)

| Hora | Evento |
|---|---|
| ~01:00 | Durante o trabalho no worker1, o lease DHCP do roteador foi alterado de 1 dia para **1 hora** |
| ~08:50 | Reconexão com o ISP (IP público e prefixo IPv6 mudaram: `2804:1b3:aa42:f952` → `aa43:8e4b`). Sem queda percebida na LAN |
| ~09:00 | Última sessão Moonlight encerrada. Os logs do worker3 no Loki param aqui e só voltam às 10:32 |
| ≤09:35:25 | O IPv4 `.106` some da `enp6s0`: kubelet falha ao discar o próprio IP com `network is unreachable`. O `systemd-networkd` **não logou nada** |
| 09:36:20 | Túnel do agent para `192.168.3.100:6443` dá timeout → `NotReady` |
| 09:38:23 | `nfs: server 192.168.3.103 not responding` |
| 09:40–09:44 | `hung task` (`.NET TP Worker` preso em `nfs_file_fsync`). Mounts NFS `hard` + dirty pages travam o sistema todo (sem vídeo/teclado) |
| 10:32:29 | Cabo recolocado → networkd: `DHCP lease lost`, depois readquire `.106` → recuperação completa |

### Hipóteses descartadas

- **Hardware/driver da NIC**: sem erros no `ethtool -S` e sem link-down no kernel antes da intervenção. EEE `enabled - inactive`.
- **Suspend**: sem `systemd-sleep`. As mensagens `SMU resumed` do amdgpu são runtime PM da GPU.
- **Wolf/Steam (NetworkManager do container mexendo na rede)**: sem sessão ativa desde 09:00. O restart do Wolf (10:20–10:30) só concluiu às 10:32:40, depois da rede voltar.
- **TrueNAS/NFS como causa**: worker2 e control-plane não perderam NFS. O travamento foi consequência da perda de rede.
- Erros de `secondaryNodeIP` do k3s (IPv6 SLAAC registrado como node IP, invalidado pela troca de prefixo), CrashLoop do node-exporter, `iptables-restore KUBE-NWPLCY-DEFAULT`, DHCPv6 `No prefix available` e `DENIED` do AppArmor são ruído ou consequência, não causa.

### Causa provável

Com lease de 1 h (T1 30 min, T2 52,5 min), as renovações por volta de 09:05 e 09:27 provavelmente falharam depois da reconexão do ISP (o roteador não tem logs para confirmar). Quando o `valid_lft` do endereço expirou (~09:35), o **kernel removeu o IPv4 sozinho**. O networkd não recuperou até um evento de carrier (o cabo). Depois do incidente, com o roteador estável e log debug no networkd, as renovações funcionaram normalmente (ACKs às 11:02 e 11:32). Por isso a causa é provável, mas não comprovada.

**Ponto-chave**: um endereço DHCP tem `valid_lft` finito. Se a renovação falhar, o kernel remove o IP silenciosamente. Com NFS `hard`, isso não derruba só a rede: trava o node inteiro.

### Ação sugerida (ainda não aplicada)

O lease do roteador já voltou para 1 dia. Falta aplicar **IP fixo no netplan em todos os nodes**, mantendo a reserva DHCP no roteador como guarda contra conflito, e fixar o `node-ip` IPv4 do k3s.

1. **worker3** (`.106`): ✅ feito em 2026-12-05 — `/etc/netplan/90-worker3.yaml` (complementa o arquivo do subiquity) com IP fixo, `dhcp6: false` e `accept-ra: false`, e `node-ip` no `/etc/rancher/k3s/config.yaml` (o diretório não existe num agent: `mkdir -p` antes). Node registrado só com `192.168.3.106,worker3`, validado após reboot. Procedimento original: Manter `match`/`set-name: enp6s0`/`wakeonlan: true` do arquivo do subiquity. Gateway `192.168.3.1`, DNS `192.168.3.200`. Confirmar o DNS a partir do lease antes de aplicar.
   ```bash
   ls /etc/netplan/ && sudo cat /etc/netplan/*.yaml
   grep -rs "config: disabled" /etc/cloud/cloud.cfg.d/ || echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
   F=/etc/netplan/<arquivo>.yaml
   sudo cp "$F" ~/netplan-backup-dhcp.yaml
   DNS=$(sudo cat /run/systemd/netif/leases/* | sed -n 's/^DNS=//p' | tr ' ' ',')
   sudo tee "$F" >/dev/null <<EOF
   network:
     version: 2
     ethernets:
       enp6s0:
         match:
           macaddress: "b0:82:e2:4c:5a:d2"
         set-name: enp6s0
         wakeonlan: true
         dhcp4: false
         addresses: [192.168.3.106/24]
         routes:
           - to: default
             via: 192.168.3.1
         nameservers:
           addresses: [$DNS]
   EOF
   sudo chmod 600 "$F" && sudo netplan generate && sudo netplan try
   ip -4 addr show enp6s0        # sem "dynamic", valid_lft forever
   echo 'node-ip: 192.168.3.106' | sudo tee /etc/rancher/k3s/config.yaml   # só se não existir config.yaml
   sudo systemctl restart k3s-agent
   ```
   No PC: `kubectl get nodes -o custom-columns=NAME:.metadata.name,IPS:.status.addresses[*].address` deve mostrar só `192.168.3.106,worker3`. Depois, `sudo reboot` para validar.
2. **worker2** (`.105`, VM no TrueNAS): mesmo procedimento. Conferir antes o nome da interface e o netplan atual.
3. **control-plane** (`.100`) por último, com cuidado: é o servidor da API e o host do Kube-VIP (VIPs `.101` e `.200`–`.214`). Usar `node-ip` no `config.yaml` do **server** e testar com console local disponível.
4. **worker1** (`.102`): ✅ feito em 2026-12-05 na reinstalação — IP fixo na `enp1s0` (onboard), `accept-ra: false` e `node-ip: 192.168.3.102`. Serve de referência para os outros nodes.
5. Se ainda estiver em debug, voltar o log do networkd: `sudo systemctl service-log-level systemd-networkd info`.
6. Opcional: `accept-ra: false` / sem DHCPv6 nos nodes, para o k3s não depender do prefixo IPv6 do ISP.
7. Depois de aplicado: transformar este registro em troubleshooting doc e registrar o padrão "IP fixo + reserva no roteador como guarda" no `ia/CLAUDE.md` e nos `clusters/*/config.md`.

---

## English

**Status**: 🔴 Probable cause identified (not proven) — mitigation (static IPs on the nodes) pending
**Component(s)**: worker3 (`enp6s0`, Realtek RTL8125, `systemd-networkd`), Huawei WiFi BE3 router (DHCP), k3s-agent, TrueNAS NFS mounts
**Identified on**: 2026-11-24
**Related**: [worker1_system_ssd_failure_and_reinstall.md](../troubleshooting/worker1_system_ssd_failure_and_reinstall.md) (the router also ignored worker1's DHCP reservation the same day)

worker3 went `NotReady` while the server was still powered on. A monitor and keyboard plugged into it didn't respond. Unplugging and replugging the network cable brought everything back, including video and keyboard, with no reboot.

#### Timeline (2026-11-24, local time)

| Time | Event |
|---|---|
| ~01:00 | While working on worker1, the router's DHCP lease was changed from 1 day to **1 hour** |
| ~08:50 | ISP reconnect (public IP and IPv6 prefix changed: `2804:1b3:aa42:f952` → `aa43:8e4b`). No LAN outage noticed |
| ~09:00 | Last Moonlight session ended. worker3's logs in Loki stop here and only resume at 10:32 |
| ≤09:35:25 | The `.106` IPv4 disappears from `enp6s0`: kubelet fails to dial its own IP with `network is unreachable`. `systemd-networkd` **logged nothing** |
| 09:36:20 | Agent tunnel to `192.168.3.100:6443` times out → `NotReady` |
| 09:38:23 | `nfs: server 192.168.3.103 not responding` |
| 09:40–09:44 | `hung task` (`.NET TP Worker` stuck in `nfs_file_fsync`). `hard` NFS mounts + dirty pages stall the whole system (no video/keyboard) |
| 10:32:29 | Cable replugged → networkd: `DHCP lease lost`, then reacquires `.106` → full recovery |

### Ruled-out hypotheses

- **NIC hardware/driver**: no errors in `ethtool -S` and no kernel link-down before the intervention. EEE `enabled - inactive`.
- **Suspend**: no `systemd-sleep`. The amdgpu `SMU resumed` messages are GPU runtime PM.
- **Wolf/Steam (the container's NetworkManager touching the network)**: no active session since 09:00. The Wolf restart (10:20–10:30) only finished at 10:32:40, after the network was back.
- **TrueNAS/NFS as the cause**: worker2 and control-plane didn't lose NFS. The hang was a consequence of the network loss.
- k3s `secondaryNodeIP` errors (SLAAC IPv6 registered as a node IP, invalidated by the prefix change), the node-exporter CrashLoop, `iptables-restore KUBE-NWPLCY-DEFAULT`, DHCPv6 `No prefix available` and AppArmor `DENIED` are noise or consequences, not the cause.

### Probable cause

With a 1 h lease (T1 30 min, T2 52.5 min), the renewals around 09:05 and 09:27 probably failed after the ISP reconnect (the router has no logs to confirm). When the address's `valid_lft` expired (~09:35), **the kernel removed the IPv4 on its own**. networkd didn't recover until a carrier event (the cable). After the incident, with the router stable and networkd in debug, renewals worked normally (ACKs at 11:02 and 11:32). That's why the cause is probable but not proven.

**Key point**: a DHCP address has a finite `valid_lft`. If renewal fails, the kernel silently removes the IP. With `hard` NFS mounts, this doesn't just take the network down: it hangs the whole node.

### Suggested action (not yet applied)

The router lease is already back to 1 day. What remains is **a static IP in netplan on every node**, keeping the router's DHCP reservation as a guard against conflicts, and pinning the k3s IPv4 `node-ip`.

1. **worker3** (`.106`): ✅ done on 2026-12-05 — `/etc/netplan/90-worker3.yaml` (complements the subiquity file) with a static IP, `dhcp6: false` and `accept-ra: false`, plus `node-ip` in `/etc/rancher/k3s/config.yaml` (the directory doesn't exist on an agent: `mkdir -p` first). Node registered only with `192.168.3.106,worker3`, validated after a reboot. Original procedure: Keep `match`/`set-name: enp6s0`/`wakeonlan: true` from the subiquity file. Gateway `192.168.3.1`, DNS `192.168.3.200`. Confirm the DNS from the lease before applying.
   ```bash
   ls /etc/netplan/ && sudo cat /etc/netplan/*.yaml
   grep -rs "config: disabled" /etc/cloud/cloud.cfg.d/ || echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
   F=/etc/netplan/<arquivo>.yaml
   sudo cp "$F" ~/netplan-backup-dhcp.yaml
   DNS=$(sudo cat /run/systemd/netif/leases/* | sed -n 's/^DNS=//p' | tr ' ' ',')
   sudo tee "$F" >/dev/null <<EOF
   network:
     version: 2
     ethernets:
       enp6s0:
         match:
           macaddress: "b0:82:e2:4c:5a:d2"
         set-name: enp6s0
         wakeonlan: true
         dhcp4: false
         addresses: [192.168.3.106/24]
         routes:
           - to: default
             via: 192.168.3.1
         nameservers:
           addresses: [$DNS]
   EOF
   sudo chmod 600 "$F" && sudo netplan generate && sudo netplan try
   ip -4 addr show enp6s0        # sem "dynamic", valid_lft forever
   echo 'node-ip: 192.168.3.106' | sudo tee /etc/rancher/k3s/config.yaml   # só se não existir config.yaml
   sudo systemctl restart k3s-agent
   ```
   On the PC: `kubectl get nodes -o custom-columns=NAME:.metadata.name,IPS:.status.addresses[*].address` should show only `192.168.3.106,worker3`. Then `sudo reboot` to validate.
2. **worker2** (`.105`, VM on TrueNAS): same procedure. Check the interface name and current netplan first.
3. **control-plane** (`.100`) last, carefully: it's the API server and the Kube-VIP host (VIPs `.101` and `.200`–`.214`). Use `node-ip` in the **server's** `config.yaml` and test with local console access available.
4. **worker1** (`.102`): ✅ done on 2026-12-05 during the reinstall — static IP on `enp1s0` (onboard), `accept-ra: false` and `node-ip: 192.168.3.102`. It serves as the reference for the other nodes.
5. If it's still in debug, set networkd logging back: `sudo systemctl service-log-level systemd-networkd info`.
6. Optional: `accept-ra: false` / no DHCPv6 on the nodes, so k3s doesn't depend on the ISP's IPv6 prefix.
7. Once applied: turn this record into a troubleshooting doc and record the "static IP + router reservation as a guard" pattern in `ia/CLAUDE.md` and in `clusters/*/config.md`.
