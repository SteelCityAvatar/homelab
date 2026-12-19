# Handoff — session context

Last updated 2026-12-19. Detailed history: `docs/sessions/`.

**This file is transitional.** Everything durable belongs in `spec.md`, `bom.md`,
`ROADMAP.md` or an ADR. Fold items in as they close, and delete this file rather
than let it become a second source of truth.

## Starting a remote session (no repo checkout, e.g. a chat assistant)

Repo: https://github.com/SteelCityAvatar/homelab — read this file, then
`docs/runbooks/remote-access.md` (connect, safe vs on-site-only, recovery) and
`CLAUDE.md` (constraints and working style: one step at a time, confirm before
anything destructive, mark unverified items ⚠️).

- The operator connects over **Tailscale**; the server is `steel` on the tailnet.
  Web UI `https://steel:8006`; its **>_ Shell** gives a root shell from any browser,
  including a phone.
- An assistant without SSH can't run commands: give one command at a time, wait for
  the pasted output.
- **Keep a command log** in the reply (exact command, read-only vs destructive,
  outcome). It gets copied into `docs/sessions/<date>.md` when back at a repo checkout.
- **No host reboots and no load test remotely** (runbook table).

### Remote setup still to do (can be finished remotely)

1. **Laptop SSH key** (laptop on Tailscale):
   `ssh-keygen -t ed25519 -C "laptop-to-steel"` on the laptop, then add the
   `.pub` line on `steel` through the web UI shell, with the same limit as the
   desktop key:
   `echo 'from="192.168.1.0/24,100.64.0.0/10" <contents of id_ed25519.pub>' >> /root/.ssh/authorized_keys`
   (`>>`, never `>`). Test: `ssh -o BatchMode=yes root@steel hostname`.
2. **Claude Code on the laptop:** clone the repo; it can then run server commands
   over that key, same as the desktop.
3. **Ops container with Claude Code** (optional; container work is remote-safe):
   new unprivileged LXC (e.g. CT 202 `ops`) holding Claude Code, a repo clone and
   `tmux`. Its own SSH key to the host, `from=` its own address only; a GitHub
   **deploy key** scoped to this repo for commits. Not on the host itself: an agent
   there is root on the hypervisor, and Proxmox hosts stay minimal. Approval prompts
   stay on. Reach it by SSH over Tailscale + `tmux attach`.
4. **Unique Profile on `steel`** (optional, later): run the MCP server on the host
   over SSH so desktop and laptop share one profile.
5. Model serving: GPU passthrough into CT 200 is **done** (2026-12-19). Boot trigger
   proven the same day. The full PSU load test is on-site only.

## Server at a glance

Proxmox VE **9.2.24**, kernel **7.0.14-26-pve**, hostname `steel`.
Web UI `https://192.168.1.169:8006` · SSH `ssh root@192.168.1.169` (desktop key,
2026-11-24 — Claude Code can run commands with `ssh -o BatchMode=yes root@192.168.1.169
"<cmd>"`). Boot + VMs on the 970 EVO Plus (ext4 + LVM-thin). Kernel parameter
`nvme_core.default_ps_max_latency_us=0` (APST off, see incident below).
Last checked 2026-12-19 15:51: restarted 15:50 after an accidental power cut; root
filesystem `rw`, no failed units. **CT 200 is stopped and the GPU cap is off.**

## Remote access (ADR 0008) — working; laptop pending

Log: `docs/sessions/2026-11-24.md`. Runbook: `docs/runbooks/remote-access.md`.

- [x] SSH key pair on the desktop; public key in `authorized_keys` with
      `from="192.168.1.0/24,100.64.0.0/10"`; passwordless login verified
- [x] Tailscale 1.104.7 installed on `steel`; `tailscaled` enabled at boot
- [x] `steel` joined the tailnet (`tailscale up`, 2026-11-24); `tailscaled` enabled + active
- [x] Two-factor on the identity provider behind the Tailscale login (Tailscale has
      no password of its own), authenticator app with backup; recovery codes kept in a
      password manager and offline, never in the repo — 2026-11-24
- [ ] **Disable key expiry** for `steel` in the admin console — deferred. ⚠️ Without
      it `steel` drops off the tailnet ≈ **2027-05-23** (180 days after 2026-11-24;
      exact date on the admin console's Machines page)
- [x] Phone on the tailnet; `https://steel:8006` loaded and logged in over **mobile
      data** (Wi-Fi off), 2026-11-24 — remote path verified
- [ ] Tailscale on the laptop
- [ ] Laptop SSH key — steps above; can be done remotely via the web UI shell
- [ ] BIOS: restore power on AC loss ⚠️ current setting unknown — on site only
      (reboot into BIOS; the board has no remote management). Deferred: until then a
      power cut leaves `steel` off until someone is on site

Remote rules and recovery: `docs/runbooks/remote-access.md`.

## Current work — model serving, Phase 2 (the container)

Plan: `docs/plans/model-serving.md`. Logs: `docs/sessions/2026-11-14.md` (container),
`docs/sessions/2026-12-19.md` (GPU passthrough).

- [x] **Host driver done** (plan Phase 1): NVIDIA 595.104.02, open kernel modules,
      `.run` + DKMS, verified 2026-11-11 (`docs/sessions/2026-11-11.md`). The installer
      is kept at `/root/NVIDIA-Linux-x86_64-595.104.02.run` for the container
- [x] Container **200 `model-serving`** created and started 2026-11-14: Debian 13,
      unprivileged, nesting, 4 cores, 8 GB, 100 GB thin on `local-lvm`, DHCP.
      Enter with `pct enter 200` (no root password set)
- [x] Container on the LAN: `192.168.1.164/24` via DHCP (2026-11-22). ⚠️ Not
      reserved; reserve it on the router alongside `.169` before Ollama goes live
- [x] Host device files present (2026-11-22): `nvidia0`, `nvidiactl`, `nvidia-uvm`,
      `nvidia-uvm-tools`, mode 666 — but created by the first `nvidia-smi`, **not at
      boot**. Nothing NVIDIA in `/etc/modules-load.d/` or `/etc/udev/rules.d/`
- [x] Boot trigger written 2026-11-24: `/etc/modules-load.d/nvidia.conf` (`nvidia`,
      `nvidia_uvm`) + `/etc/udev/rules.d/70-nvidia.rules` (`udevadm verify` passed)
- [x] Boot trigger **proven 2026-12-19**: after a restart, `/dev/nvidia*` carried
      boot-time timestamps
- [x] **GPU passed into CT 200** (2026-12-19): snapshot `pre-gpu`, then `dev0`–`dev3`
      = `/dev/nvidia0`, `nvidiactl`, `nvidia-uvm`, `nvidia-uvm-tools` (by path); driver
      userspace 595.104.02 via `.run --no-kernel-module`; **`nvidia-smi` inside shows the
      2070 Super**, CUDA 13.2
- [ ] **CT 200 memory** ← next: `llama-server` was killed at the 8 GB limit after ~8 min
      of load (2026-12-19, step 14). Raise the limit or shrink the prompt cache, re-test
      **Resume here** (remote-safe, proposed, not run yet), on the host:
      ```bash
      pct set 200 --memory 12288 --onboot 1
      nvidia-smi -pm 1 && nvidia-smi -pl 150
      pct start 200
      pct exec 200 -- systemctl is-active ollama
      ```
      Then repeat the light-load test (`/root/loadtest.sh`; it overwrites the first
      run's CSV, so copy that first) and check `dmesg` for `oom|killed process`
- [ ] CT 200 `onboot` — unblocked now the boot trigger is proven; not set yet, so start
      it by hand after a host restart (`pct start 200`)
- [x] **Remote light-load test, 2026-12-19** — GPU capped at **150 W** on the host
      (`nvidia-smi -pl 150`, persistence mode on; both **reset at reboot**). Ollama
      0.40.24 installed in CT 200 (needed `curl` + `zstd`), `llama3.2:3b` pulled and
      looped for 10 min — power and heat OK: max 152 W, ~149 W sustained at 96 % util, max 48 °C;
      **one out-of-memory kill**.
      Log: `docs/sessions/2026-12-19.md` step 12. Short use is OK
      **under the cap**; fix memory before sustained use
- [ ] **Full PSU load test** (~30 min at the stock 215 W) — **on site only**.
      Until then keep the 150 W cap; after any host reboot re-apply
      `nvidia-smi -pm 1 && nvidia-smi -pl 150` before running models
- [ ] Ollama → desktop endpoint → gateway. Ollama listens on `127.0.0.1:11434` inside
      CT 200 only (not yet on the LAN)

DKMS built the module for 7.0.14-26 only; the 7.0.2-6 fallback kernel boots
without the NVIDIA module (recovery only). Run long installs over SSH inside `tmux`.
An idle tmux session `nvidia` (from 2026-11-11) is still running on the host
(confirmed 2026-12-19); harmless, close with `tmux kill-session -t nvidia`. The
installer copy also sits in CT 200's `/root` (404 MB); delete once settled.

## Storage — IronWolfs kept

- **The 2x 4TB IronWolfs are kept** (2026-11-22). The 2026-11-01 plan to return
  them lapsed with the return window. No pool exists on them yet.
- **Decided 2026-11-22:** they become the Vault mirror (~4TB usable). 2x 14TB recerts
  (Toshiba MG07 favored) are **not ordered**; a later purchase, in SATA3/4.
- ⚠️ The irreplaceable data has not been measured and may exceed 4TB. Rule: the
  mirror takes data in priority order (what can never be recreated first: personal
  photos and video, documents, code). Anything that doesn't fit remains a **single
  copy** on the desktop's 8TB until the larger pair exists.
- Before data: measure folder sizes on the desktop, burn in the IronWolfs (SMART
  long + full-surface pass), cap ARC.

## Incident — read-only root (2026-11-01): closed

Probable Samsung NVMe APST dropout; APST disabled. **Passed:** 2026-11-09 — up
5 days 23 h, no NVMe/ext4 errors. If it ever recurs: console first, `dmesg` before
rebooting, then reseat the 970, then suspect the PSU. Write-up:
`docs/sessions/2026-11-01.md`.

## Open items

| # | Item | Notes |
|---|---|---|
| 0 | Remote access | Working (phone verified); laptop Tailscale + key pending (ADR 0008) |
| 1 | CT 200 memory limit, then the full PSU load test | Current work. Memory fix can be done remotely; the PSU test needs someone on site |
| 2 | Storage | IronWolfs = Vault mirror (decided 2026-11-22); 14TB pair not ordered. Measure the irreplaceable data on the desktop, then burn in the IronWolfs |
| 3 | DHCP reservations for `.169` (host) and `.164` (CT 200) | On the router — prevents an address conflict; the model endpoint needs `.164` stable |
| 4 | Security basics | Before real data or Home Assistant: check no port forwards + UPnP off; **IPv6 inbound blocked on the router** (CT 200 has a global IPv6 address); strong root password in a manager; web UI 2FA; Proxmox firewall. SSH keys done 2026-11-24 |
| 5 | Home Assistant VM | `docs/plans/home-assistant.md`; no dependencies |
| 6 | Which room, and the cable route | ADR 0005 left both TBD |
| 7 | Physical bay recount | Spec says 4; confirm when installing the 14TB drives |
| 8 | Confirm RAM speed in BIOS | XMP off; default SPD |
| 9 | Characterize the PSU noise heard 2026-10-25 | `bom.md` #23 lists coil whine as a replace trigger |
| 10 | Fan curves in BIOS | `CPU_FAN` + front `SYS_FAN` PWM; rear DC if 3-pin |

## Known tension — the PSU

~13-year-old Corsair TX750M; replacement deferred, not cancelled (`bom.md` #23).
Light-load voltages passed. **Load-test before the GPU does sustained work.** Do not
delete the desktop copy of irreplaceable data until a Vault backup exists off the
server.

## Things not to re-derive

- **One server GPU: the RTX 2070 Super (8GB).** The GTX 1060 stays out (ADR 0007).
  ~7–8B at Q4 is the ceiling for the always-on model.
- NVIDIA driver from NVIDIA's `.run` with DKMS; host and containers run the **exact
  same version** (ADR 0007).
- The orchestrator belongs on the **server**, not the desktop's 4090 (ADR 0003).
- Do **not** move the 4090 to the server. Direct 4090-to-OLED at sub-1ms already
  beats any streaming or passthrough arrangement.
- Mirrors, not raidz (ADR 0002).
- **Never use the bagged modular SATA cables** — wired for a different PSU.
  Factory-attached SATA and PCIe cables only.
- Recertified enterprise drives, not old consumer drives (ADR 0004).
- The PCIe 5.0 drive stays in the desktop; the server's M.2 is PCIe 3.0 (ADR 0006).
- Use `apt full-upgrade`, never plain `apt upgrade`, on Proxmox.

## Unverified material

`infra/models/litellm-config.example.yaml` is a sketch, not checked against current
LiteLLM docs.

Prices stay out of the BOM — they go stale within weeks. Dated figures appear only
where a decision depended on them (ADR 0004; `docs/sessions/2026-10-31.md`).
