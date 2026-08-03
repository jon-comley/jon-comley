# Jonathan Comley

**Embedded & firmware engineer — B.Eng, MIET.** Southampton, UK.

Coming up on three decades of low-level work: C/C++ and Rust on Microchip and
Arm Cortex parts, Linux systems, PCB design, and making wireless connectivity
(BLE, Wi-Fi, cellular) hold up in the field rather than just on the bench. A
recurring theme in my career is being the person brought in when a product
works in the lab but fails in deployment — and taking it from there to robust
mass manufacture.

More recently I've been building further up the stack: distributed systems,
mobile apps, and web front-ends, usually with AI somewhere in the loop.

## Currently building

### [ai-mesh](https://github.com/jon-comley/ai-mesh) · Rust

A distributed, hardware-aware mesh that runs LLM inference and home automation
across deliberately mismatched machines — Raspberry Pi, mini-PC, Windows box,
Apple Silicon — under one coordinator.

- **Hardware-aware routing** — each node reports its own hardware and loaded
  models; the coordinator schedules work to whichever node can actually serve it
- **OpenAI-compatible gateway** — point any OpenAI SDK client at it and requests
  are served by local nodes
- **Natural-language home automation** — plain-English intents execute as real
  Zigbee device commands, validated before dispatch
- **Security built in, not bolted on** — TLS with fingerprint pinning, HMAC-signed
  messages, zero-downtime token rotation, and an adversarial chaos-test suite that
  actively attacks a live coordinator
- **1,300+ tests** across the workspace

Also: **mobile apps** (React Native + Firebase, offline-first) and **web
front-ends** (Astro, Tailwind, Cloudflare Pages/Workers) — several live in
production.

## Toolbox

`C` · `C++` · `Rust` · `TypeScript` · `Python`
Arm Cortex · Microchip · Linux · Altium · BLE / Wi-Fi / LTE-M / NB-IoT
OTA & DFU update systems · MISRA · mTLS
React Native · Firebase · Astro · Cloudflare

---

*Open to interesting problems — particularly where embedded, distributed systems,
and AI overlap.*
