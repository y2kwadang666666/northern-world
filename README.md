# Northern World

> An AI world observation experiment in which people have their own time, relationships, memories and lives.
>
> 一个尝试让人物拥有自己的时间、关系、记忆与生活的 AI 世界观察实验。

![Version](https://img.shields.io/badge/version-v0.169.18-orange)
![Runtime](https://img.shields.io/badge/runtime-2%20vCPU%20%C2%B7%204%20GB-blue)
![Status](https://img.shields.io/badge/status-in%20development-green)
![License](https://img.shields.io/badge/license-proprietary-red)

> 🇨🇳 中文文档：[README.zh.md](README.zh.md)

---

## 🌐 Official Entry

> This project is proprietary. This repository serves as a project portal only. All features are available on the official website.

| | Link |
|---|---|
| **Project Overview** | [sh-openai.com/en/project](http://www.sh-openai.com/en/project) |
| **World Intro** | [sh-openai.com/world](http://www.sh-openai.com/world) |
| **Northern Inn** | [sh-openai.com/tavern](http://www.sh-openai.com/tavern) |
| **World Map** | [sh-openai.com/world-map](http://www.sh-openai.com/world-map) |
| **Northern Gazette** | [sh-openai.com/newspapers](http://www.sh-openai.com/newspapers) |
| **Chronicle** | [sh-openai.com/chronicle](http://www.sh-openai.com/chronicle) |
| **Character Activity** | [sh-openai.com/people/activity](http://www.sh-openai.com/people/activity) |
| **Rankings** | [sh-openai.com/rankings](http://www.sh-openai.com/rankings) |
| **Release History** | [sh-openai.com/project/versions](http://www.sh-openai.com/project/versions) |
| **Privacy Policy** | [sh-openai.com/privacy](http://www.sh-openai.com/privacy) |

---

## 📖 What Is This

**Northern World** is a **high-density AI society simulation sandbox** developed by **Northern Realm Lab** (北境实验室).

It may look like a game, but it runs on a **deterministic multi-agent scheduling engine** — our proprietary engine used to validate layered memory, event-driven processing, and model routing in extremely complex environments.

The world opens through a single window: **the Northern Inn** (北境旅馆). Its residents have identities, current activities, relationships and goals of their own. Players arrive as outsiders who can observe, speak, and intervene within limits. What happens next is determined by character states, events, and world rules — not by the player.

### Core Principles

| Principle | Meaning |
|---|---|
| **Time continues** | World cycles and character activities run independently of whether a player is online. Work, travel, rest, and the daily gazette follow their own rhythms. |
| **People are connected** | A conversation may affect one person without instantly informing everyone else. Information spreads through real social channels. |
| **Limited intervention** | You can tip the first domino. This world must then work out what follows. |

---

## 🖼️ The World

![World Globe](docs/world-globe.svg)
*Globe view — land and ocean layers composed into a sphere in the browser.*

![World Atlas](docs/world-atlas.svg)
*Flat atlas — seven continental regions on one planet.*

### Northern Inn

![Inn Guests — Day](docs/inn-guests-day.png)
*Daytime · Around the long table. 23 hand-painted character designs, from the dwarf merchant to the goblin courier.*

![Tavern — Night](docs/tavern-night.webp)
*Night · Fireside conversations. Shadows follow travelers through the lamplight. Select a guest or their nameplate to start a conversation.*

![Tavern — Day](docs/tavern-day.webp)
*Concept art · The atmosphere we hope to evoke. Outdoor real-time scene development is paused; this image is preserved as a concept reference.*

---

## 🏗️ Architecture

### Deterministic Multi-Agent Scheduling Engine

| Mechanism | Description | Status |
|---|---|---|
| **Time-consistent state synchronization** | A shared world clock aligns planet day/night, inn environment, and event records. Returning observers see the settled world state. | Under validation |
| **Multi-stage logistics scheduling** | Long griffin routes are split into relay legs, studying site, weather, and capacity constraints. | Route research |
| **On-demand multi-agent scheduling** | Resident state persists. Denser reasoning is reserved for individuals affected by an event or present interaction, avoiding unnecessary model calls. | In progress |
| **Provenance-aware layered memory** | World facts, first-hand experience, hearsay, and personal judgments remain distinct, with sources retained so a rumor doesn't become a universal fact. | In progress |
| **Environment-triggered decision loops** | Objective weather changes enter world state before affected residents perceive them. Their response depends on their own goals and experience. | Mechanism research |
| **Recoverable asynchronous continuity** | World cycles and resident states are recorded. The world advances at low frequency without observers; returning visitors see current outcomes, not replays. | Under validation |

### Observation Density Layers

```
Background state & plans
    └── Event trigger → local character awakening
            └── Observer arrives → scene actions & dialogue
```

The system schedules by observation density: background maintains continuity, events wake relevant individuals, and observer presence activates scene interaction. Full dynamic fidelity switching across the entire world is still in development.

### Message Propagation Model

```
A fact or claim → Contact & record → Personal interpretation → Relationships & propagation → New action
```

"It happened" and "someone believes it" remain distinct. Rumor, boasting, and misunderstanding are not written as a single shared truth.

### Capability Matrix

| Area | Status |
|---|---|
| World time (independent clock for day/night, calendar, inn environment) | ✅ Implemented |
| World atlas (globe/flat views, continents, oceans, routes) | 🔧 Being refined |
| Inn scene (walking, seats, floors, weather, lighting) | 🔧 Being refined |
| Live interaction (attention, action, dialogue on call) | 🚧 In development |
| Local outings (walking routes, stamina, returning home) | 🚧 In development |
| Regional journeys (ferry, griffin cross-sea round trips) | 🚧 In development |
| Memory & society (experiences, relationships, sourced messages) | 🚧 In development |
| Public records (gazette, chronicle, facts vs. claims) | 🚧 In development |
| Music & art (scene music, 23 hand-painted character designs) | 🚧 In development |
| Autonomous lives (long-term goals, independent choices, multi-stage consequences) | 🔬 Research direction |

### Runtime Environment

| Resource | Config |
|---|---|
| CPU | 2 vCPU |
| Memory | 4 GB |

> This is the world service environment, not the project's total computing resources.

### AI Models

The model stack involves Alibaba Qwen 3.5 / 3.8 and Zhipu AI GLM 5.3 Flash / 4.7 Flash. Actual invocations adjust based on service state; internal service addresses and task routing are not shown on public pages.

---

## 🔗 Related Project

### Northern Realm Codex (北境灵典)

> An enterprise AI knowledge engine built for real work.

Northern Realm Codex does not aim to be the platform with the most features. It aims to make knowledge on a company's internal network available to any employee, at any time, through natural language — with accurate, traceable answers free of fabricated claims.

---

## 📜 Release History

Full release history (100+ entries): [project/versions](http://www.sh-openai.com/project/versions)

### Recent Releases

| Version | Date | Summary |
|---|---|---|
| **v0.169.18** | 2026-12-14 | 7 new inn NPCs (red-coat merchant, woodland ranger, cartographer, orc mercenary, elven scholar, dwarf merchant, goblin courier); 23 hand-painted designs; fixed interaction mis-touch and image retry |
| **v0.169.08** | 2026-12-13 | 5 new NPCs (silver-beard merchant, female sailor, male artisan, female hunter, 2 travelers); 16 designs; fixed round-table seats, second-floor occlusion, bubble display |
| **v0.168.98** | 2026-12-13 | Added red-scarf messenger and red-haired herbalist; fixed seating route, crowd avoidance, staircase transitions |
| **v0.168.88** | 2026-12-13 | Nearby status for selected characters; waving across the hall; fixed conversation stand-up and page-recovery walking |
| **v0.168.78** | 2026-12-12 | Preserved dialogue and whisper drafts; fixed duplicate rations on return; optimized queueing during hall pause |
| **v0.168.68** | 2026-12-12 | Autonomous local walking and ferry travel for residents; added CHAT diagnostic tool |
| **v0.168.58** | 2026-12-12 | Public map shows ferry/griffin wait states; transport progresses along routes over time; morning paper cross-checks actual trips |

---

## 🛠️ Engineering Principles

| Principle | Description |
|---|---|
| **Know what to build** | Define purpose, audience, experience, and acceptance criteria before assigning work to code and models. |
| **Favor stability** | Choose approaches that work, recover, remain maintainable, and can be explained. More modules alone do not prove progress. |
| **Keep correcting course** | When a sounder route is already known, do not ask AI to rediscover it through expensive trial and error. |

---

## ⚖️ Content Disclosure

- Resident dialogue, gazette, and chronicle contain AI-generated or AI-assisted content; relevant pages are labeled accordingly.
- Model filing information and Northern World application registration status are under review.
- See [Privacy Policy](http://www.sh-openai.com/privacy) for details.

---

## 🔗 Northern Realm Lab — Research Products & Studies

This project is part of the research portfolio of **Northern Realm Lab** (北境实验室). All products and studies are listed here for cross-reference.

| Project | Type | Description | Links |
|---|---|---|---|
| **Northern World** (北境世界) | Study / Closed-source | AI society simulation sandbox — AI residents with independent memory, goals, and lives in a persistent world | [Website](http://www.sh-openai.com/) · [GitHub](https://github.com/y2kwadang666666/northern-world) |
| **NORTHREALM CODEX** (北境灵典) | Product / Closed-source | Enterprise Deterministic Knowledge Engine (EDKE) — zero hallucination, 100% traceable | [Website](https://www.northrealmcodex.com/) · [GitHub](https://github.com/y2kwadang666666/northrealm-codex) |
| **EDKE** | Standards / Open | Deterministic Knowledge Retrieval technical specification & benchmarking platform | [Website](https://www.edke.com.cn/) · [GitHub](https://github.com/y2kwadang666666/edke) |
| **TavernAI** (老瓦酒馆) | Product / Open-source (MIT) | Self-hosted, zero-dependency tavern-style AI roleplay chat (PHP + MySQL) | [GitHub](https://github.com/y2kwadang666666/tavernai) |
| **Northrealm Feather** (灵羽) | Product / Open-source (Apache 2.0) | Zero-dependency, built-in Node, double-click Agent Harness optimized for 6–8 GB consumer GPUs | [GitHub](https://github.com/y2kwadang666666/Northrealm-Feather) |

---

## 📬 Contact

Suggestions, questions, and collaboration ideas can be submitted via the private message form on the website (anonymous allowed):
[Contact Northern Realm Lab](http://www.sh-openai.com/en/project#contact)

---

## 📝 Notes

- This project is **proprietary**. This repository contains **no source code**.
- Repository purpose: project portal · release history mirror · public technical direction.
- For product access or partnership, please use the website contact form.

---

*Northern World — A project by Northern Realm Lab (北境实验室)*
*© 2026 Northern Realm Lab. All rights reserved.*
