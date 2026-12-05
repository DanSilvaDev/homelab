# Troubleshooting: SSD do sistema do worker1 morreu — reinstalação em SSD novo e a rede depois dela / worker1 system SSD died — reinstall on a new SSD and the network after it

🇧🇷 [Português](#português) | 🇺🇸 [English](#english)

---

## Português

Documenta a falha do SSD do sistema do worker1 (HP EliteDesk 705 G3 Desktop Mini), a reinstalação em um SSD novo e os problemas de rede que apareceram depois: o adaptador USB RTL8153 (plano B do [`tg3`](worker1_tg3_bcm5762_highdma_udev_workaround.md)) parecia sem link, e no fim o node voltou para a placa onboard.

---

### 1. O Cenário Inicial e Sintomas

Em 2026-11-24, o worker1 já estava com `cordon` + `drain` para trocar a placa onboard (Broadcom `tg3`/BCM5762, instável) por um adaptador USB 3.0 → Gigabit Realtek RTL8153 com IP fixo `192.168.3.102` no netplan. O reboot para validar essa troca foi o boot em que o SSD sumiu.

#### Sintomas do Erro:
* O worker1 não iniciava: o SSD do sistema **não aparecia para a placa-mãe** (F10 → Storage). O SMART tinha sido verificado dias antes, sem nenhum problema.
* Depois da reinstalação: o adaptador USB **não aparecia no `lsusb` em alguns boots**. Quando aparecia, ficava com `Link detected: no`, e o `dmesg` mostrava `device not accepting address 3, error -71` / `Device not responding to setup address`.

---

### 2. Processo de Investigação & Descoberta

**SSD.** Antes da troca, o BIOS foi atualizado de `02.04` para `02.44` (`P26`), pelo próprio F10 via rede. O SSD novo (Adata 240 GB) **foi reconhecido no F10 de forma estável**, o que descarta o slot e a placa-mãe.

#### Causa Raiz (SSD): falha súbita do SSD antigo
O controlador do SSD antigo deixou de responder sem aviso prévio no SMART. O SSD antigo não foi testado num case USB (opcional, não fecharia nada novo).

**Rede depois da reinstalação.** Foram três problemas empilhados, um escondendo o outro:

1. **O instalador (subiquity) não gravou a configuração do adaptador USB.** O netplan gerado só tinha a placa onboard, sem nem DHCP. O `networkctl` mostrava `enx00e04c1a7e38 ... off unmanaged`, e a interface ficava administrativamente `DOWN` (flags `<BROADCAST,MULTICAST>`, sem `UP`). **Com a interface desligada, o driver deixa o PHY desligado, e `Link detected: no` é o esperado, com qualquer cabo.** Bastou `ip link set ... up` para aparecer `carrier on` a 1000 Mb/s. Isso consumiu boa parte da investigação, porque parecia falha de hardware.
2. **A porta USB 3.0 é marginal para esse adaptador.** Todas as portas USB 3 do mini passam por um hub interno VIA VL813. Nelas houve `error -71` (inclusive ao reconectar o cabo de rede), boots sem enumerar e o driver só carregando aos ~48 s. **Na porta USB 2.0 o adaptador passou em 3 reboots seguidos**: enumerou sempre, sem `-71`, com link em ~20 s. O custo é o limite de ~300 Mbps do USB 2.0.
3. **Sem Wake-on-LAN no S5 pelo adaptador USB.** O adaptador suporta (`Wake-on: g`) e a porta continua com energia desligada (LED aceso com o *S5 Maximum Power Savings* desativado), mas a placa-mãe não acorda por USB no S5. O BIOS não tem opção de "Wake on USB".

Também apareceu **ARP flux** ao ligar as duas placas na mesma rede ao mesmo tempo: o PC aprendeu o `.102` pelo MAC da onboard (`3c-52-82-99-00-5e` no `arp -a`), e o ping ao IP do adaptador entrava pela onboard.

Por fim, o kernel novo/BIOS `02.44` passou a nomear a onboard como **`enp1s0`** (antes `eno1`). A regra udev do `tg3` casa pelo driver e pelo PCI ID, então não foi afetada.

**Ponto-chave**: `Link detected: no` numa interface **sem a flag `UP`** não diz nada sobre cabo ou hardware. Confira `ip -br link` / `networkctl` antes de trocar cabo, porta ou adaptador.

---

### 3. Comandos Aplicados para o Diagnóstico

```bash
# Interface gerenciada? Administrativamente UP?
networkctl
ip -br link
sudo cat /etc/netplan/*.yaml

# Driver, firmware, porta USB (USB 3 = speed 5000, USB 2 = 480) e erros de enumeração
sudo ethtool -i enx00e04c1a7e38
for d in /sys/bus/usb/devices/*; do [ "$(cat $d/idVendor 2>/dev/null)" = 0bda ] && echo "$d id=$(cat $d/idProduct) speed=$(cat $d/speed) power=$(cat $d/power/control) maxpower=$(cat $d/bMaxPower)"; done
lsusb -t
sudo dmesg -T | grep -i -E "usb [0-9]+-[0-9.]+:|error -71|r8152|xhci|enx" | tail -50

# Teste de link com a interface ativada (sem IP)
sudo ip link set enx00e04c1a7e38 up
sudo ethtool enx00e04c1a7e38 | grep -i -E "speed|link detected"

# Estabilidade da porta: repetir após cada reboot
lsusb | grep 8153; ip -br a show enx00e04c1a7e38; sudo dmesg | grep -i -E "error -71|not accepting|carrier"

# WoL suportado e persistido
sudo ethtool enx00e04c1a7e38 | grep -i wake
sudo grep -i wake /run/systemd/network/10-netplan-enx00e04c1a7e38.link

# ARP flux: qual MAC respondeu pelo .102 (no PC Windows, Git Bash)
arp -a | grep "192.168.3.102 "
```

---

### 4. A Correção Definitiva (ou Workaround)

**SSD:** troca por um SSD Adata 240 GB, BIOS `02.44`, reinstalação do Ubuntu Server 26.04.1 (LVM com o `ubuntu-lv` ocupando o VG inteiro) e novo join no k3s (`kubectl delete node worker1` antes). Ver [`clusters/worker1/config.md`](../clusters/worker1/config.md).

**Rede:** por decisão do operador, o worker1 voltou **só para a placa onboard** (`enp1s0`), com IP fixo e o workaround do `highdma`, e o adaptador USB foi retirado. Motivos: a onboard acorda por WoL no S5 e roda a 1 Gbps; o adaptador exigiria uma segunda conexão só para o WoL (com tratamento de ARP flux) e ficaria limitado à USB 2.0. O risco conhecido do `tg3` sob carga continua em acompanhamento.

```bash
sudo tee /etc/udev/rules.d/80-tg3-fix.rules >/dev/null <<'EOF'
ACTION=="add", SUBSYSTEM=="net", DRIVERS=="tg3", ATTRS{vendor}=="0x14e4", ATTRS{device}=="0x1687", RUN+="/sbin/ethtool -K %k highdma off"
EOF
sudo udevadm control --reload-rules
sudo udevadm test /sys/class/net/enp1s0 2>&1 | grep -i highdma
sudo ethtool -K enp1s0 highdma off

sudo rm -f /etc/netplan/99-eno1-temp.yaml
sudo tee /etc/netplan/90-worker1.yaml >/dev/null <<'EOF'
network:
  version: 2
  ethernets:
    enp1s0:
      dhcp4: false
      accept-ra: false
      addresses: [192.168.3.102/24]
      routes:
        - to: default
          via: 192.168.3.1
      nameservers:
        addresses: [192.168.3.200]
      wakeonlan: true
EOF
sudo chmod 600 /etc/netplan/90-worker1.yaml
grep -rs "config: disabled" /etc/cloud/cloud.cfg.d/ || echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
sudo netplan generate && sudo netplan apply

# k3s: só o IPv4 fixo como node IP
sudo mkdir -p /etc/rancher/k3s
printf 'node-ip: 192.168.3.102\nnode-name: worker1\n' | sudo tee /etc/rancher/k3s/config.yaml
```

#### Validação final
```bash
ip -br a show enp1s0                                # só 192.168.3.102 (+ fe80::)
ethtool -k enp1s0 | grep highdma                    # highdma: off
sudo ethtool enp1s0 | grep -E "Wake-on|Link detected|Speed"
# [PC]
kubectl get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,IPS:.status.addresses[*].address,VER:.status.nodeInfo.kubeletVersion
kubectl get pods -A -o wide --field-selector spec.nodeName=worker1
```
Resultado em 2026-12-05: worker1 `Ready` com `192.168.3.102,worker1` (sem IPv6), `v1.36.5+k3s1`, e `alloy`, `node-exporter` e `loki-canary` `Running`.

---

### 5. Lições Aprendidas para o Homelab

1. **SMART limpo não garante nada para SSD** — falhas de controlador acontecem sem aviso. Disco de sistema de node precisa ser tratado como descartável: o que estiver só no disco tem que estar documentado no repositório para ser reaplicado.
2. **Antes de culpar o hardware de rede, confira se a interface está `UP` e gerenciada** — o instalador pode não gravar a configuração de uma interface extra, e `Link detected: no` numa interface desligada é esperado.
3. **Adaptador USB de rede precisa ser validado em boot, não só em hotplug** — no worker1 ele nunca tinha passado por um reboot. Testar porta USB 3 e USB 2, vários reboots seguidos, e procurar `error -71` no `dmesg`.
4. **WoL por USB no S5 depende da placa-mãe, não só do adaptador** — LED aceso só prova que a porta tem energia. Testar o WoL antes de adotar um adaptador USB num node que dorme à noite.
5. **Duas interfaces na mesma sub-rede causam ARP flux** — o Linux responde ARP por qualquer interface. Se for preciso, `net.ipv4.conf.all.arp_ignore = 1` e `arp_announce = 2`.
6. **Nomes de interface podem mudar com kernel ou BIOS novos** (`eno1` → `enp1s0`) — regras que casam por driver/PCI ID sobrevivem; as que casam por nome não.

---

## English

Documents the failure of worker1's system SSD (HP EliteDesk 705 G3 Desktop Mini), the reinstall on a new SSD, and the network problems that showed up afterwards: the RTL8153 USB adapter (plan B from the [`tg3`](worker1_tg3_bcm5762_highdma_udev_workaround.md) doc) seemed to have no link, and in the end the node went back to the onboard NIC.

---

### 1. Initial Scenario and Symptoms

On 2026-11-24, worker1 had already been `cordon`ed + `drain`ed to replace the onboard NIC (Broadcom `tg3`/BCM5762, unstable) with a USB 3.0 → Gigabit Realtek RTL8153 adapter with a static IP `192.168.3.102` in netplan. The reboot to validate that change was the boot in which the SSD disappeared.

#### Error Symptoms:
* worker1 didn't boot: the system SSD **was not visible to the motherboard** (F10 → Storage). SMART had been checked days earlier, with no problems.
* After the reinstall: the USB adapter **didn't show up in `lsusb` on some boots**. When it did, it reported `Link detected: no`, and `dmesg` showed `device not accepting address 3, error -71` / `Device not responding to setup address`.

---

### 2. Investigation & Discovery Process

**SSD.** Before the swap, the BIOS was updated from `02.04` to `02.44` (`P26`), through F10 itself over the network. The new SSD (Adata 240 GB) **was detected in F10 consistently**, which rules out the slot and the motherboard.

#### Root Cause (SSD): sudden failure of the old SSD
The old SSD's controller stopped responding with no prior SMART warning. The old SSD wasn't tested in a USB enclosure (optional, it wouldn't settle anything new).

**Network after the reinstall.** There were three stacked problems, each hiding the next:

1. **The installer (subiquity) didn't save the USB adapter's configuration.** The generated netplan only had the onboard NIC, not even with DHCP. `networkctl` showed `enx00e04c1a7e38 ... off unmanaged`, and the interface stayed administratively `DOWN` (flags `<BROADCAST,MULTICAST>`, no `UP`). **With the interface down, the driver keeps the PHY powered off, and `Link detected: no` is expected, with any cable.** A plain `ip link set ... up` was enough for `carrier on` at 1000 Mb/s. This took a good part of the investigation, because it looked like a hardware failure.
2. **The USB 3.0 port is marginal for this adapter.** All of the mini's USB 3 ports go through an internal VIA VL813 hub. On them there were `error -71` events (including when replugging the network cable), boots where it didn't enumerate, and the driver only loading at ~48 s. **On the USB 2.0 port, the adapter passed 3 consecutive reboots**: it always enumerated, no `-71`, link in ~20 s. The cost is the ~300 Mbps limit of USB 2.0.
3. **No Wake-on-LAN from S5 through the USB adapter.** The adapter supports it (`Wake-on: g`) and the port keeps power while off (LED lit with *S5 Maximum Power Savings* disabled), but the motherboard doesn't wake from S5 via USB. The BIOS has no "Wake on USB" option.

**ARP flux** also showed up with both NICs on the same network at the same time: the PC learned `.102` through the onboard NIC's MAC (`3c-52-82-99-00-5e` in `arp -a`), and pings to the adapter's IP came in through the onboard NIC.

Finally, the new kernel/BIOS `02.44` started naming the onboard NIC **`enp1s0`** (previously `eno1`). The `tg3` udev rule matches by driver and PCI ID, so it wasn't affected.

**Key point**: `Link detected: no` on an interface **without the `UP` flag** says nothing about the cable or hardware. Check `ip -br link` / `networkctl` before swapping a cable, port or adapter.

---

### 3. Commands Used for Diagnosis

```bash
# Interface gerenciada? Administrativamente UP?
networkctl
ip -br link
sudo cat /etc/netplan/*.yaml

# Driver, firmware, porta USB (USB 3 = speed 5000, USB 2 = 480) e erros de enumeração
sudo ethtool -i enx00e04c1a7e38
for d in /sys/bus/usb/devices/*; do [ "$(cat $d/idVendor 2>/dev/null)" = 0bda ] && echo "$d id=$(cat $d/idProduct) speed=$(cat $d/speed) power=$(cat $d/power/control) maxpower=$(cat $d/bMaxPower)"; done
lsusb -t
sudo dmesg -T | grep -i -E "usb [0-9]+-[0-9.]+:|error -71|r8152|xhci|enx" | tail -50

# Teste de link com a interface ativada (sem IP)
sudo ip link set enx00e04c1a7e38 up
sudo ethtool enx00e04c1a7e38 | grep -i -E "speed|link detected"

# Estabilidade da porta: repetir após cada reboot
lsusb | grep 8153; ip -br a show enx00e04c1a7e38; sudo dmesg | grep -i -E "error -71|not accepting|carrier"

# WoL suportado e persistido
sudo ethtool enx00e04c1a7e38 | grep -i wake
sudo grep -i wake /run/systemd/network/10-netplan-enx00e04c1a7e38.link

# ARP flux: qual MAC respondeu pelo .102 (no PC Windows, Git Bash)
arp -a | grep "192.168.3.102 "
```

---

### 4. The Definitive Fix (or Workaround)

**SSD:** replaced with an Adata 240 GB SSD, BIOS `02.44`, Ubuntu Server 26.04.1 reinstalled (LVM with `ubuntu-lv` taking the whole VG) and a fresh k3s join (`kubectl delete node worker1` beforehand). See [`clusters/worker1/config.md`](../clusters/worker1/config.md).

**Network:** by the operator's decision, worker1 went back to **the onboard NIC only** (`enp1s0`), with a static IP and the `highdma` workaround, and the USB adapter was removed. Reasons: the onboard NIC wakes via WoL from S5 and runs at 1 Gbps; the adapter would need a second connection just for WoL (with ARP flux handling) and would be limited to USB 2.0. The known `tg3` risk under load is still being monitored.

```bash
sudo tee /etc/udev/rules.d/80-tg3-fix.rules >/dev/null <<'EOF'
ACTION=="add", SUBSYSTEM=="net", DRIVERS=="tg3", ATTRS{vendor}=="0x14e4", ATTRS{device}=="0x1687", RUN+="/sbin/ethtool -K %k highdma off"
EOF
sudo udevadm control --reload-rules
sudo udevadm test /sys/class/net/enp1s0 2>&1 | grep -i highdma
sudo ethtool -K enp1s0 highdma off

sudo rm -f /etc/netplan/99-eno1-temp.yaml
sudo tee /etc/netplan/90-worker1.yaml >/dev/null <<'EOF'
network:
  version: 2
  ethernets:
    enp1s0:
      dhcp4: false
      accept-ra: false
      addresses: [192.168.3.102/24]
      routes:
        - to: default
          via: 192.168.3.1
      nameservers:
        addresses: [192.168.3.200]
      wakeonlan: true
EOF
sudo chmod 600 /etc/netplan/90-worker1.yaml
grep -rs "config: disabled" /etc/cloud/cloud.cfg.d/ || echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
sudo netplan generate && sudo netplan apply

# k3s: só o IPv4 fixo como node IP
sudo mkdir -p /etc/rancher/k3s
printf 'node-ip: 192.168.3.102\nnode-name: worker1\n' | sudo tee /etc/rancher/k3s/config.yaml
```

#### Final validation
```bash
ip -br a show enp1s0                                # só 192.168.3.102 (+ fe80::)
ethtool -k enp1s0 | grep highdma                    # highdma: off
sudo ethtool enp1s0 | grep -E "Wake-on|Link detected|Speed"
# [PC]
kubectl get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,IPS:.status.addresses[*].address,VER:.status.nodeInfo.kubeletVersion
kubectl get pods -A -o wide --field-selector spec.nodeName=worker1
```
Result on 2026-12-05: worker1 `Ready` with `192.168.3.102,worker1` (no IPv6), `v1.36.5+k3s1`, and `alloy`, `node-exporter` and `loki-canary` `Running`.

---

### 5. Lessons Learned for the Homelab

1. **A clean SMART check guarantees nothing for an SSD** — controller failures happen without warning. A node's system disk must be treated as disposable: anything that lives only on the disk must be documented in the repository so it can be reapplied.
2. **Before blaming network hardware, check that the interface is `UP` and managed** — the installer may not save the configuration of an extra interface, and `Link detected: no` on a down interface is expected.
3. **A USB network adapter must be validated across boots, not just hotplug** — on worker1 it had never gone through a reboot. Test USB 3 and USB 2 ports, several consecutive reboots, and look for `error -71` in `dmesg`.
4. **USB WoL from S5 depends on the motherboard, not just the adapter** — a lit LED only proves the port has power. Test WoL before adopting a USB adapter on a node that sleeps at night.
5. **Two interfaces on the same subnet cause ARP flux** — Linux answers ARP on any interface. If needed, `net.ipv4.conf.all.arp_ignore = 1` and `arp_announce = 2`.
6. **Interface names can change with a new kernel or BIOS** (`eno1` → `enp1s0`) — rules that match by driver/PCI ID survive; rules that match by name don't.
