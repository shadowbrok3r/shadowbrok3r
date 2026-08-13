# Hi 👋

Known as **Shadowbrok3r**, a handle chosen for a man of mystery and currently attached to a guy whose smart home tells him when the dog walks past the window.

I write **Rust**. Not "Rust for the API layer." Rust at *every* layer — from code that executes before your operating system has finished waking up, all the way to a WebAssembly frontend running in your browser tab, with firmware, desktop apps, mobile, and a couple of custom wire protocols stacked in between. If there's a rung on the abstraction ladder I haven't put Rust on, I haven't found it yet and I'm mildly annoyed about it.

My actual specialty is **refusing to accept that a system is a black box**. Locked-down device? Undocumented protocol? Proprietary cloud API that exists solely to make a $200 appliance dependent on a server in another state? I will packet-capture it, pull it apart, and reimplement it until it answers to my LAN instead. This has happened to a smart lock. It has happened to a pottery kiln. Nothing is safe. Not even the kiln.

## 💫 About Me

- 🦀 Rust everywhere: **UEFI/bare-metal**, ESP32 firmware, native desktop, WASM/web, and a **native iOS runtime** — same language, same UI framework, wildly different silicon.
- 🔓 Reverse engineered a smart lock's **RSA-1024 signing scheme** straight out of HAR captures because I wanted my own door to talk to my own software.
- 🏺 Did the same to a **kiln controller** — DNS trace, JS bundle teardown, full Home Assistant integration. The kiln now reports to Grafana. The kiln did not consent.
- 🧠 Built a **native iOS egui runtime** with sandboxed WASM plugins and dual **Cranelift/Pulley** compilation, i.e. I wrote a JIT pipeline for an iPhone rather than open Xcode once.
- 🕸️ I write my own **binary wire protocols**. Yes, on top of MessagePack. Yes, I know. It's framed, it's compressed, it's mine.
- 🏠 Self-host the entire stack: **Proxmox, K3s, OPNsense, Tailscale, Loki + Grafana** — plus a **T-Pot honeypot** running LLM-powered decoys, because passive defense is boring and I'd rather read the transcripts.
- 🎛️ Tuned **Corosync failover timing** for a two-node HA cluster whose backhaul runs over **the coax already in my walls**. Enterprise high availability. Userbase: one. Worth it.
- 🤖 Deeply **MCP-pilled** — not "chatbot calls a function," but real tool access wired into **CAD, circuit simulation, and production apps** so an agent can actually go do the thing instead of describing it.
- 🔬 Comfortable on both sides of the fence: **Wasmtime sandboxes and process injection**, containment and escape. You can't build one credibly without understanding the other.
- 💍 Also a **jewelry artist** — lost-wax casting, silversmithing, and a home-built **vacuum casting unit**. Currently plotting acoustic microcrack detection, because a hobby that doesn't emit telemetry feels unfinished.

## 🔋 Tech Stack

### 🦀 Primary Language (and Emotional Support Compiler)

[![Rust](https://img.shields.io/badge/Rust-%23000000.svg?logo=rust&logoColor=white)](#)
[![Edition 2024](https://img.shields.io/badge/Edition-2024-000000?logoColor=white)](#)
[![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?logo=webassembly&logoColor=fff)](#)
[![Tokio](https://img.shields.io/badge/Tokio-000000?logo=rust&logoColor=white)](#)
[![no_std](https://img.shields.io/badge/no__std-000000?logoColor=white)](#)
[![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=fff)](#)
[![Bash](https://img.shields.io/badge/Bash-%23121011.svg?logo=gnu-bash&logoColor=white)](#)

### ⚡ Bare Metal, Firmware & Embedded

[![UEFI](https://img.shields.io/badge/UEFI-1C1C1C?logoColor=white)](#)
[![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)](#)
[![Embedded Rust](https://img.shields.io/badge/Embedded%20Rust-CE422B?logo=rust&logoColor=white)](#)
[![BLE](https://img.shields.io/badge/Bluetooth%20LE-0082FC?logo=bluetooth&logoColor=fff)](#)
[![UART](https://img.shields.io/badge/UART-1C1C1C?logoColor=white)](#)
[![I2C](https://img.shields.io/badge/I2C-1C1C1C?logoColor=white)](#)
[![PCB Design](https://img.shields.io/badge/PCB%20Design-1C1C1C?logoColor=white)](#)
[![Circuit Simulation](https://img.shields.io/badge/Circuit%20Simulation-1C1C1C?logoColor=white)](#)

### 🖥️ Interfaces (One Framework, All Platforms, No Regrets)

[![egui](https://img.shields.io/badge/egui-2C2C2C?logoColor=white)](#)
[![egui_dock](https://img.shields.io/badge/egui__dock-2C2C2C?logoColor=white)](#)
[![Immediate Mode GUI](https://img.shields.io/badge/Immediate%20Mode%20GUI-2C2C2C?logoColor=white)](#)
[![wgpu](https://img.shields.io/badge/wgpu-2C2C2C?logoColor=white)](#)
[![WASM Frontend](https://img.shields.io/badge/WASM%20Frontend-654FF0?logo=webassembly&logoColor=fff)](#)
[![iOS](https://img.shields.io/badge/iOS-000000?logo=apple&logoColor=white)](#)
[![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)](#)

### 🧬 Systems, Protocols & Runtimes

[![Wasmtime](https://img.shields.io/badge/Wasmtime-4D4D4D?logoColor=white)](#)
[![Cranelift](https://img.shields.io/badge/Cranelift-4D4D4D?logoColor=white)](#)
[![Custom Binary Protocols](https://img.shields.io/badge/Custom%20Binary%20Protocols-4D4D4D?logoColor=white)](#)
[![MessagePack](https://img.shields.io/badge/MessagePack-4D4D4D?logoColor=white)](#)
[![TLS](https://img.shields.io/badge/TLS-4D4D4D?logoColor=white)](#)
[![WebSockets](https://img.shields.io/badge/WebSockets-4D4D4D?logoColor=white)](#)
[![Async Runtimes](https://img.shields.io/badge/Async%20Runtimes-4D4D4D?logoColor=white)](#)
[![Plugin Sandboxing](https://img.shields.io/badge/Plugin%20Sandboxing-4D4D4D?logoColor=white)](#)
[![Emulation](https://img.shields.io/badge/Emulation-4D4D4D?logoColor=white)](#)

### 🔐 Security & Reverse Engineering

[![Reverse Engineering](https://img.shields.io/badge/Reverse%20Engineering-8B0000?logoColor=white)](#)
[![Protocol Analysis](https://img.shields.io/badge/Protocol%20Analysis-8B0000?logoColor=white)](#)
[![Traffic Interception](https://img.shields.io/badge/Traffic%20Interception-8B0000?logoColor=white)](#)
[![Binary Analysis](https://img.shields.io/badge/Binary%20Analysis-8B0000?logoColor=white)](#)
[![Windows Internals](https://img.shields.io/badge/Windows%20Internals-8B0000?logoColor=white)](#)
[![Honeypots](https://img.shields.io/badge/Honeypots-8B0000?logoColor=white)](#)
[![Threat Intel](https://img.shields.io/badge/Threat%20Intel-8B0000?logoColor=white)](#)
[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-8B0000?logoColor=white)](#)

### 🤖 AI, Agents & Tooling

[![MCP](https://img.shields.io/badge/MCP-412991?logoColor=white)](#)
[![Tool Calling](https://img.shields.io/badge/Tool%20Calling-412991?logoColor=white)](#)
[![Agentic Workflows](https://img.shields.io/badge/Agentic%20Workflows-412991?logoColor=white)](#)
[![Local LLMs](https://img.shields.io/badge/Local%20LLMs-412991?logoColor=white)](#)
[![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white)](#)
[![ComfyUI](https://img.shields.io/badge/ComfyUI-412991?logoColor=white)](#)
[![Computer Vision](https://img.shields.io/badge/Computer%20Vision-412991?logoColor=white)](#)
[![Embeddings](https://img.shields.io/badge/Embeddings-412991?logoColor=white)](#)

### 🗄️ Data & Storage

[![SurrealDB](https://img.shields.io/badge/SurrealDB-FF00A0?logo=surrealdb&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=fff)](#)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=fff)](#)
[![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=fff)](#)
[![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?logo=elasticsearch&logoColor=fff)](#)
[![Live Queries](https://img.shields.io/badge/Live%20Queries-4169E1?logoColor=white)](#)

### ☁️ Infrastructure (Self-Hosted, Obviously)

[![Proxmox](https://img.shields.io/badge/Proxmox-E57000?logo=proxmox&logoColor=white)](#)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=fff)](#)
[![K3s](https://img.shields.io/badge/K3s-FFC61C?logo=k3s&logoColor=000)](#)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](#)
[![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?logo=opnsense&logoColor=white)](#)
[![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)](#)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)](#)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=fff)](#)
[![Loki](https://img.shields.io/badge/Loki-F46800?logo=grafana&logoColor=fff)](#)
[![High Availability](https://img.shields.io/badge/High%20Availability-E57000?logoColor=white)](#)

### 🏠 Smart Home & Physical World

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-41BDF5?logo=home-assistant&logoColor=white)](#)
[![MQTT](https://img.shields.io/badge/MQTT-660066?logo=mqtt&logoColor=white)](#)
[![Zigbee](https://img.shields.io/badge/Zigbee-EB0443?logo=zigbee&logoColor=white)](#)
[![ESPHome](https://img.shields.io/badge/ESPHome-000000?logo=esphome&logoColor=white)](#)
[![Fusion 360](https://img.shields.io/badge/Fusion%20360-F87A0E?logo=autodesk&logoColor=white)](#)
[![CAD/CAM](https://img.shields.io/badge/CAD%2FCAM-F87A0E?logoColor=white)](#)
[![Lost-Wax Casting](https://img.shields.io/badge/Lost--Wax%20Casting-C0C0C0?logoColor=000)](#)

### 🖥️ Environment

[![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)](#)
[![Windows](https://custom-icon-badges.demolab.com/badge/Windows-0078D6?logo=windows11&logoColor=white)](#)
[![Neovim](https://img.shields.io/badge/Neovim-57A143?logo=neovim&logoColor=fff)](#)
[![VS Code](https://custom-icon-badges.demolab.com/badge/Visual%20Studio%20Code-0078d7.svg?logo=vsc&logoColor=white)](#)
[![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=fff)](#)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white)](#)

## 🧪 Selected Crimes Against Abstraction Layers

| The Thing | The Problem | What I Actually Did |
| --- | --- | --- |
| **Smart lock** | Wouldn't talk to my house | Intercepted its traffic, extracted the signing scheme, built my own integration |
| **Kiln controller** | Cloud-locked, no API | DNS trace + JS teardown, shipped a full Home Assistant component |
| **iOS** | Wanted my Rust UI on it | Built a native egui runtime with a sandboxed WASM plugin system and its own JIT |
| **Two-node cluster** | Split-brain over consumer coax | Hand-tuned Corosync token timing until failover stopped lying to me |
| **Attackers** | Kept knocking | Gave them a whole fake building with AI-powered staff, then read the logs |
| **A Game Boy** | Existed | Wrote an emulator for it. On Android. With a Bluetooth controller. |
| **Silver jewelry** | Might have invisible cracks | Currently designing an acoustic sensor rig, because of course I am |

## 📐 Engineering Philosophy

**No layer gets to keep secrets from me.** That's genuinely the whole thing. It's why I use an immediate-mode GUI where the interface is a pure function of visible state instead of a retained widget tree quietly desyncing behind my back. It's why I self-host instead of renting opacity by the month. It's why I'd rather spend a weekend inside a protocol than an hour reading marketing copy about it.

Everything else — the firmware, the honeypots, the CAD bridges, the kiln — is just that one principle wearing different hats.

## 📫 Reach Out

Happy to talk Rust, reverse engineering, homelab architecture, agent tooling, or why your smart device is probably phoning home more than you think.

---

<sub>Currently accepting bets on which household appliance falls next.</sub>
