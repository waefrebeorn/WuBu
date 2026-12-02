# ~ WuBu ~

**An AGI built from scratch in C11 — an operating system for its body, an inference engine for its brain, a compiler of its own, and the apps around them.**

This repository is the landing page for the whole space: the card, the index, and the front door. Everything else hangs off this page.

---

## At a glance

```
~ WuBu ~
  Body      WuBuOS        the operating system
  Brain     wubuwizard    inference + training engine
  Compiler  WuBuNOS       HolyC JIT, MIR, many ISA backends
  Rule      C11, from scratch, zero third-party
  Family    40+ own repositories, indexed in WuBuFederation/REPOS.md
```

Nothing here is a fork with a fresh coat of paint. Own work is written ground-up — "slermed" — and forks are labelled as forks.

---

## The three doors

| | Repo | What it is |
|---|---|---|
| **BODY** | [**WuBuOS**](https://github.com/waefrebeorn/WuBuOS) | A hybrid TempleOS/ZealOS C-port with a Win98/XP-era GUI, its own Wayland compositor, a Win32-lite WM, an NT bridge and `.WET` applets. A bootable OS, not a Linux skin. |
| **BRAIN** | [**wubuwizard**](https://github.com/waefrebeorn/wubuwizard) | The inference and training engine: fractal/amoeba model body, KV-as-filesystem, quantised C11 kernels, from-scratch training. |
| **COMPILER** | [**WuBuNOS**](https://github.com/waefrebeorn/WuBuNOS) | The WuBuOS compiler: HolyC JIT, MIR with optimisers, many ISA backends, integer and float cell models. |

Everything else is a limb — an app, a codec, a tool, an organ of the federation.

---

## Kernel & system

| Repo | What it is |
|---|---|
| [WuBuKernel](https://github.com/waefrebeorn/WuBuKernel) | The C11 kernel core: WuBuDriver model, boot pieces |
| [wubucompositor](https://github.com/waefrebeorn/wubucompositor) | WuBuOS's own Wayland compositor, no wlroots |
| [WuBuWeb](https://github.com/waefrebeorn/WuBuWeb) | URL, HTTP/1.1, HTML-to-text — imported into WuBuOS at `src/web` |
| [WuBuHIVE](https://github.com/waefrebeorn/WuBuHIVE) | Stable-address storage with O(1) erase: linked blocks + skipfields |
| [WuBuContainer](https://github.com/waefrebeorn/WuBuContainer) | The universal-container idea core — convert anything to anything |
| [wemu](https://github.com/waefrebeorn/wemu) | Clean-room C11 x86-64 interpreter and machine |
| [wubufw-tools](https://github.com/waefrebeorn/wubufw-tools) | Writes PE32+/FAT32 for the WuBuFW UEFI firmware, by hand |

## Brain, models & numerics

| Repo | What it is |
|---|---|
| [WuBu](https://github.com/waefrebeorn/WuBu) | **This repo** — the landing page, and the P2P distributed-inference design |
| [WuBuMM](https://github.com/waefrebeorn/WuBuMM) | Media engine: omni-modal models via C11 + Vulkan |
| [WuBuMath](https://github.com/waefrebeorn/WuBuMath) | C11 math and the WUBQ codec |
| [wubusearch](https://github.com/waefrebeorn/wubusearch) | Universal embedding search engine |
| [wuburvc](https://github.com/waefrebeorn/wuburvc) | Voice engine — C11 RVC |
| [whisper_engine](https://github.com/waefrebeorn/whisper_engine) | C11 ASR slot for the captions pipeline |

## Apps & UI

| Repo | What it is |
|---|---|
| [WET](https://github.com/waefrebeorn/WET) | The `.WET` framework — WuBu's `.NET`: declarative applets, markup + widget tree |
| [VWS](https://github.com/waefrebeorn/VWS) | Visual WuBu System — a Visual-Basic-style form designer |
| [W-Code](https://github.com/waefrebeorn/W-Code) | The WuBuOS agentic IDE, C11 and HolyC |
| [WuBuPad](https://github.com/waefrebeorn/WuBuPad) | Ground-up C11 editor aimed at Notepad++ parity |
| [WuBuOffice](https://github.com/waefrebeorn/WuBuOffice) | OOXML/OpenDocument from spec, dependency-free |
| [Wua](https://github.com/waefrebeorn/Wua) | slerm-Lua: a ground-up Lua 5.4 in C11 |
| [slermes](https://github.com/waefrebeorn/slermes) | Hermes Agent reimplemented as one C11 binary |
| [mindpalace](https://github.com/waefrebeorn/mindpalace) | Durable skill palace for agents: aggregated skills, prestige handoff |

## Media

| Repo | What it is |
|---|---|
| [wubucodec](https://github.com/waefrebeorn/wubucodec) | Video codec — a 24-category SOTA campaign vs AV1 |
| [wubuedit](https://github.com/waefrebeorn/wubuedit) | Ground-up C11 video editor |
| [wuBu3D](https://github.com/waefrebeorn/wuBu3D) | 3D engine that renders video on the CPU — any length |
| [WWW](https://github.com/waefrebeorn/WWW) | World Wide WorldSpace — the world-space engine |
| [WuBuMedia](https://github.com/waefrebeorn/WuBuMedia) | Stream-native representation layer |
| [wubutv-network](https://github.com/waefrebeorn/wubutv-network) | WuBuTV — the media network |
| [WUBUMV](https://github.com/waefrebeorn/WUBUMV) | The music room |

## Tools & research

| Repo | What it is |
|---|---|
| [wubugrep](https://github.com/waefrebeorn/wubugrep) | From-scratch grep in strict C11, byte-exact vs GNU |
| [wubulens](https://github.com/waefrebeorn/wubulens) | What is using my GPU right now, and why — NVIDIA lens |
| [BearRL](https://github.com/waefrebeorn/BearRL) | C11 math RL environment and proof engine |
| [distiller-c11](https://github.com/waefrebeorn/distiller-c11) | Distiller One device path, from scratch |
| [quantum_rng_audit](https://github.com/waefrebeorn/quantum_rng_audit) | Semi-classical quantum RNG in C |
| [c11-reference-porting](https://github.com/waefrebeorn/c11-reference-porting) | Agent skill: port PyTorch models to C11 under an oracle parity gate |

## Federation & governance

| Repo | What it is |
|---|---|
| [WuBuFederation](https://github.com/waefrebeorn/WuBuFederation) | **The registry** — every repo, what it is for, and its provenance |
| [WuBuGov](https://github.com/waefrebeorn/WuBuGov) | Digital governance and public infrastructure |
| [WuBuCitizen](https://github.com/waefrebeorn/WuBuCitizen) | The Registry — citizens, WID identifiers |
| [WuBuCore](https://github.com/waefrebeorn/WuBuCore) | Operations core — WID, Penny Score, PennyChain |
| [WuBuEconomics](https://github.com/waefrebeorn/WuBuEconomics) | The Economics Division |
| [WuBuIntel](https://github.com/waefrebeorn/WuBuIntel) | The Bureau — vigilance |
| [WuBuResearch](https://github.com/waefrebeorn/WuBuResearch) | The R&D Department |

---

## How to read the space

1. **[WuBuFederation/REPOS.md](https://github.com/waefrebeorn/WuBuFederation/blob/main/REPOS.md)** — the complete index of every repository, own work and imports, with provenance. If a repo of mine is missing there, the index is the bug.
2. **[WuBuOS `docs/ECOSYSTEM.md`](https://github.com/waefrebeorn/WuBuOS/blob/main/docs/ECOSYSTEM.md)** — how one identity holds across the family.
3. **[WuBuOS `docs/MIND_PALACE.md`](https://github.com/waefrebeorn/WuBuOS/blob/main/docs/MIND_PALACE.md)** — how the work is organised and handed forward.

## What this repository carries

The P2P distributed-inference design: model shards seeded bittorrent-style, RTC token incentives for seeding and inference, MTP speculative decoding for small-batch speed. The documents:

- [ARCHITECTURE.md](ARCHITECTURE.md) — the network design
- [ROADMAP.md](ROADMAP.md) — phases
- [docs/walkway](docs/walkway) — the walkway
- [docs/mind-palace](docs/mind-palace) — the palace

The implementations it describes live in the kernel, brain, token and app repos above — not here.

## License

[Waefrebeorn Umbrella License v3.0](LICENSE) — custom source-available, not OSI-approved. Plain-language summary: [LICENSE.waefrebeorn](LICENSE.waefrebeorn).
