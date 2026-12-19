# homelab

A dedicated, always-on home server, built from scratch, for **storage, local AI
inference, and home automation**. This repo documents the build: hardware,
architecture, decisions, and runbooks.

It's a new machine with its own job. My gaming/home-theater desktop used to
pull double duty as "the server". That works until you reboot for a game and
everything that depended on it goes down. This build splits the roles:
the server stays up and holds state, and the desktop goes back to being a
desktop that occasionally lends its GPU.

| | Node A — Desktop | Node B — Server (this build) |
|---|---|---|
| Role | Gaming, home theater, burst GPU compute | Always-on storage, AI inference, automation |
| Hardware | i7-13700K · RTX 4090 24GB · 32GB DDR5 | i7-8700K · RTX 2070 Super 8GB · 32GB DDR4 |
| OS | Windows 11 | Proxmox VE 9.2 |
| Availability | Low (gaming, reboots) | High (always on) |
| Status | Existing, unchanged | **Building — Phase 1 (storage) and Phase 2 (model serving) in progress** |

## What it's for

**1. AI utility: local model serving with tiered fallback**
- An always-on 7-8B model on the 2070 Super handles routing, tool selection,
  classification, and Home Assistant calls
- A second GPU lane for specialized work (Whisper transcription, embeddings for
  RAG) is optional later; the GTX 1060 stays out for now ([ADR 0007](docs/decisions/0007-nvidia-driver-run-installer.md))
- A LiteLLM gateway escalates hard requests to a 27-32B model on the desktop's
  4090 when it's free, and to a frontier API when it isn't
- Launching a game makes the desktop's health check fail, so the system stops
  escalating instead of hanging. It degrades; it doesn't break.

**2. Storage: tiered by how replaceable the data is**
- ZFS mirror for irreplaceable data (photos, documents, code)
- Unmirrored bulk tier for re-acquirable media
- Off-server backup before anything leaves the desktop

**3. Home automation that never goes down**
- Home Assistant OS in an isolated VM. Breaking an ML container can't take
  down the house.

**4. Sandbox and services**
- Snapshot-before-every-experiment LXC sandbox
- Media server (Jellyfin or Plex, TBD)

## Architecture at a glance

```
Proxmox VE (bare metal, Node B)
├── ZFS pools (Vault mirror + Bulk)
├── VM:  Home Assistant OS        ← isolated, must never break
├── LXC: model-serving            ← GPU passthrough, Ollama / llama.cpp
├── LXC: gateway                  ← LiteLLM routing + fallback chain
├── LXC: media                    ← Jellyfin / Plex
└── LXC: sandbox                  ← snapshot before every experiment

request → LiteLLM (server) ─┬─ simple → 7-8B on 2070 Super
                            └─ hard   → 4090 on desktop if alive
                                        └─ else queue / frontier API
```

Full detail in [`docs/architecture.md`](docs/architecture.md).

## Design principles

- **The always-on node holds coordination and state.** The high-power node is
  an opportunistic worker, never the reverse ([ADR 0003](docs/decisions/0003-orchestrator-on-server.md)).
- **Work within real constraints.** 4 drive bays, 32GB RAM, 8GB VRAM, and a
  750W PSU are the ceilings, and the design is sized to them.
- **One GPU on a current driver.** A Turing + Pascal pair wouldn't pool VRAM, and
  the Pascal card would pin the driver to a legacy branch, so the server runs the
  2070 Super alone ([ADR 0007](docs/decisions/0007-nvidia-driver-run-installer.md)).
- **Nothing exposed to the internet.** No port forwards; remote administration goes
  over a Tailscale VPN, with SSH keys limited to the LAN and the tailnet
  ([ADR 0008](docs/decisions/0008-remote-access-tailscale.md)).
- **Decisions are written down.** Every significant choice has an ADR in
  [`docs/decisions/`](docs/decisions/). Anything unverified is marked `TBD` / ⚠️.

## Roadmap

| Phase | Goal | Status |
|---|---|---|
| 0 | Verify hardware (POST, RAM, PSU, bays, placement) | **Done** |
| 1 | Storage foundation: Proxmox, ZFS mirror, data migration, backup | **In progress** — Proxmox installed and updated; ZFS mirror on 2× 4TB next |
| 2 | Model serving: NVIDIA driver, GPU LXCs, Ollama, LiteLLM fallback chain | **In progress** — NVIDIA driver on the host; GPU passed into the model-serving container and verified there; PSU load test next |
| 3 | Home automation: Home Assistant VM + gateway integration | Planned |
| 4 | Polish: UPS, 2.5GbE node-to-node link, media server | Planned |

Details and checklists in [`ROADMAP.md`](ROADMAP.md).

## Build log

Dated logs of what was done, what broke, and how it was fixed are in
[`docs/sessions/`](docs/sessions/). Notable:

- **PSU cable verification** — two modular SATA cables tested with a multimeter
  turned out to be wired for a different PSU, caught before they reached a drive
  ([runbook](docs/runbooks/verify-modular-psu-cables.md)).
- **Read-only root filesystem** — the boot NVMe likely dropped off the bus after
  ~25 h idle; diagnosed from the network layer down to the console, mitigated by
  disabling NVMe APST ([write-up](docs/sessions/2026-11-01.md)).
- **NVIDIA driver on a 7.0 kernel** — NVIDIA's installer with DKMS, open kernel
  modules. The first attempt died with a dropped SSH session and left a half-written
  install record; redone inside `tmux` ([log](docs/sessions/2026-11-11.md)).

## Repo map

```
ROADMAP.md             Phased build plan
bom.md                 Bill of materials / purchase tracker
docs/
  spec.md              Hardware spec sheet
  architecture.md      System + model topology
  decisions/           ADRs: why things are the way they are
  plans/               Per-service build plans
  runbooks/            Step-by-step operational procedures
  sessions/            Dated build logs
  images/              Screenshots
infra/
  proxmox/             Host config
  lxc/                 Container definitions (ML/model serving)
  models/              Inference + routing config
  homeassistant/       HA VM config
CLAUDE.md, HANDOFF.md  Working context for AI-assisted build sessions
```
