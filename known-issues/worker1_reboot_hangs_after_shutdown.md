# Known Issue: `reboot` no worker1 às vezes desliga tudo mas a máquina não reinicia / `reboot` on worker1 sometimes shuts everything down but the machine never restarts

🇧🇷 [Português](#português) | 🇺🇸 [English](#english)

---

## Português

**Status**: 🔴 Em investigação — nenhum diagnóstico executado ainda
**Componente(s)**: worker1 (HP EliteDesk 705 G3 Desktop Mini, BIOS `P26 Ver. 02.44`, Ubuntu Server 26.04.1, kernel `7.0.0-30-generic`)
**Identificado em**: 2026-12-05
**Relacionado**: [worker1_system_ssd_failure_and_reinstall.md](../troubleshooting/worker1_system_ssd_failure_and_reinstall.md) (reinstalação e atualização do BIOS que antecederam o sintoma) | [worker1_unexpected_poweroff_investigation.md](../troubleshooting/worker1_unexpected_poweroff_investigation.md) (`HandlePowerKey=ignore`)

Algumas vezes, depois de `sudo reboot`, o desligamento parece completo (serviços param, o vídeo apaga), mas a máquina não volta a ligar. É preciso apertar o botão físico. Não acontece sempre: nos testes de reboot feitos na reinstalação, a maioria reiniciou normalmente.

Contexto: o sintoma foi notado logo depois da reinstalação em SSD novo e da atualização do BIOS de `02.04` para `02.44` (pelo próprio F10, via rede). Não se sabe se acontecia antes. Para um node sem monitor que depende de reboot remoto, isso significa ficar fora do ar até alguém ir até a máquina.

### Hipóteses / o que já foi tentado

Nada foi testado ainda.

- **Método de reboot do kernel incompatível com o firmware**: o kernel tenta reiniciar por um método (ACPI, EFI, porta do teclado, PCI) que este BIOS às vezes ignora, e a máquina fica parada no fim do shutdown. Em mini PCs HP/AMD, trocar o método (`reboot=efi`, `reboot=pci`, `reboot=acpi`) costuma resolver. Esta é a suspeita principal, sem confirmação.
- **Driver travando no fim do shutdown**: por exemplo o `tg3` ao armar o Wake-on-LAN, ou um dispositivo USB que estava conectado durante os testes (adaptador RTL8153). O vídeo apagar não exclui travamento em fase tardia.
- **Regressão do BIOS `02.44`**: possível, mas sem dado que diferencie de antes da atualização.
- **Observado em 2026-12-05**: no estado travado, os LEDs de energia e as ventoinhas continuam **ligados**. A máquina não desligou: travou depois de apagar o vídeo e antes do reset efetivo. Isso descarta "o reboot virou desligamento" e reforça as duas primeiras hipóteses.

- **Dados de 2026-12-05**: método padrão do kernel `reboot/type = acpi`, `reboot/mode = cold`. O journal do boot que travou (`journalctl -b -1`) termina normalmente em `systemd-shutdown: Sending SIGTERM to remaining processes...` / `Journal stopped`. O journald para antes da fase final, então o journal **não mostra** se o travamento foi antes ou depois do pedido de reset. Inconclusivo. Teste com `reboot/type = efi` iniciado.

### Diagnóstico sugerido (ainda não executado)

```bash
# Método de reboot atual (o kernel 7.x expõe e permite trocar sem editar o GRUB)
cat /sys/kernel/reboot/type /sys/kernel/reboot/mode

# Journal persistente, para ler o fim do boot que travou
ls -d /var/log/journal && journalctl --list-boots | tail -3

# Depois de um reboot que travou: últimas linhas do boot anterior
journalctl -b -1 -n 80 --no-pager

# Teste de outro método, sem reboot do GRUB (vale até o próximo boot)
echo efi | sudo tee /sys/kernel/reboot/type && sudo reboot
# se resolver de forma consistente, tornar permanente com reboot=efi em GRUB_CMDLINE_LINUX_DEFAULT
```

Anotar, a cada ocorrência: data, uptime, se havia dispositivo USB conectado, e o estado dos LEDs e ventoinhas.

---

## English

**Status**: 🔴 Under investigation — no diagnostics run yet
**Component(s)**: worker1 (HP EliteDesk 705 G3 Desktop Mini, BIOS `P26 Ver. 02.44`, Ubuntu Server 26.04.1, kernel `7.0.0-30-generic`)
**Identified on**: 2026-12-05
**Related**: [worker1_system_ssd_failure_and_reinstall.md](../troubleshooting/worker1_system_ssd_failure_and_reinstall.md) (reinstall and BIOS update that preceded the symptom) | [worker1_unexpected_poweroff_investigation.md](../troubleshooting/worker1_unexpected_poweroff_investigation.md) (`HandlePowerKey=ignore`)

Sometimes, after `sudo reboot`, the shutdown looks complete (services stop, the video goes dark), but the machine never comes back up. The physical power button has to be pressed. It doesn't happen every time: in the reboot tests run during the reinstall, most reboots completed normally.

Context: the symptom was noticed right after the reinstall on a new SSD and the BIOS update from `02.04` to `02.44` (through F10 itself, over the network). It's unknown whether it happened before. For a headless node that relies on remote reboots, this means staying down until someone walks to the machine.

### Hypotheses / what's already been tried

Nothing has been tested yet.

- **Kernel reboot method incompatible with the firmware**: the kernel tries to restart through a method (ACPI, EFI, keyboard controller, PCI) that this BIOS sometimes ignores, and the machine sits at the end of the shutdown. On HP/AMD mini PCs, switching the method (`reboot=efi`, `reboot=pci`, `reboot=acpi`) often fixes it. This is the main suspect, unconfirmed.
- **A driver hanging at the end of shutdown**: e.g. `tg3` while arming Wake-on-LAN, or a USB device that was plugged in during the tests (RTL8153 adapter). The video going dark doesn't rule out a late-stage hang.
- **A regression in BIOS `02.44`**: possible, but there's no data to compare with before the update.
- **Observed on 2026-12-05**: in the hung state, the power LEDs and fans stay **on**. The machine didn't power off: it hung after the video went dark and before the actual reset. That rules out "the reboot turned into a poweroff" and strengthens the first two hypotheses.

- **Data from 2026-12-05**: the kernel's default method is `reboot/type = acpi`, `reboot/mode = cold`. The journal of the boot that hung (`journalctl -b -1`) ends normally at `systemd-shutdown: Sending SIGTERM to remaining processes...` / `Journal stopped`. journald stops before the final phase, so the journal **doesn't show** whether the hang came before or after the reset request. Inconclusive. Test with `reboot/type = efi` started.

### Suggested diagnostics (not yet run)

```bash
# Método de reboot atual (o kernel 7.x expõe e permite trocar sem editar o GRUB)
cat /sys/kernel/reboot/type /sys/kernel/reboot/mode

# Journal persistente, para ler o fim do boot que travou
ls -d /var/log/journal && journalctl --list-boots | tail -3

# Depois de um reboot que travou: últimas linhas do boot anterior
journalctl -b -1 -n 80 --no-pager

# Teste de outro método, sem reboot do GRUB (vale até o próximo boot)
echo efi | sudo tee /sys/kernel/reboot/type && sudo reboot
# se resolver de forma consistente, tornar permanente com reboot=efi em GRUB_CMDLINE_LINUX_DEFAULT
```

At each occurrence, note: date, uptime, whether a USB device was plugged in, and the state of the LEDs and fans.
