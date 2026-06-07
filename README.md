<div align="center">

# 🌱 Oursly.io

<a href="https://github.com/ourslyio">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=2200&pause=900&color=22C55E&center=true&vCenter=true&width=720&lines=Privacy-first.+Community-owned.+By+design.;Owners%2C+not+users.+Equity%2C+not+extraction.;An+open+harness+for+the+next+decade+of+software." alt="Typing SVG" />
</a>

<br/>

[![Status](https://img.shields.io/badge/status-active-22C55E?style=for-the-badge)](https://github.com/ourslyio)
[![License](https://img.shields.io/badge/license-mixed%20%2F%20OSS%20friendly-3B82F6?style=for-the-badge)](https://github.com/ourslyio)
[![Stack](https://img.shields.io/badge/stack-Workers%20%C2%B7%20D1%20%C2%B7%20R2%20%C2%B7%20Matrix%20%C2%B7%20Solid%20Pod-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com/ourslyio)

</div>

---

## 🎯 What we're building

**Oursly.io** is a community-owned, privacy-first platform stack where the people who use the product also *own* the product. We are not optimizing for the next quarter's CAC; we are optimizing for the next decade of cooperative software.

This profile collects the open pieces of that stack — the harnesses, the protocols, the tooling — alongside the projects we depend on.

```
                    ┌────────────────────────────────────────┐
                    │            OURSLY.IO STACK             │
                    └────────────────────┬───────────────────┘
                                         │
        ┌────────────────────────────────┼────────────────────────────────┐
        │                                │                                │
        ▼                                ▼                                ▼
┌───────────────┐               ┌───────────────┐               ┌───────────────┐
│   FRONT DOOR  │               │     CORE      │               │     IDENTITY  │
│  oursly.io    │               │  api.oursly   │               │  chat.oursly  │
│  Cloudflare   │  ◀── HTTPS ──▶│  Workers AI   │  ◀── M2M ──▶  │  Matrix       │
│  Pages        │   Tunnel      │  D1 + R2 + KV │   Bridge      │  Synapse      │
└───────────────┘               └───────┬───────┘               └───────────────┘
                                        │
                                        ▼
                                ┌───────────────┐
                                │  OWNER VAULT  │
                                │  Solid Pod    │
                                │  Cloudflare R2│
                                │  Owner-keyed  │
                                └───────────────┘
```

---

## 📊 Before / After

| Today's software | What we're building |
| --- | --- |
| Users rent. | Owners hold equity. |
| Data is the asset. | Owners are the asset. |
| Lock-in by integration. | Portability by Solid Pod. |
| Engagement-maximizing. | Outcome-maximizing. |
| Closed funnels. | Open ledgers. |
| One platform per vertical. | One protocol, many surfaces. |

---

## 📌 Pinned Work

| Repo | Role | Stack |
| --- | --- | --- |
| [**heretic**](https://github.com/ourslyio/heretic) | Fully automatic censorship removal for language models | Python |
| [**ECC**](https://github.com/ourslyio/ECC) | Agent-harness performance optimization system — skills, instincts, memory, security, research-first dev for Claude Code, Codex, Opencode, Cursor and beyond | JavaScript |
| [**playwright**](https://github.com/ourslyio/playwright) | Cross-browser web testing + automation framework, mirrored for upstream pinning | TypeScript |
| [**impeccable**](https://github.com/ourslyio/impeccable) | Design language that makes your AI harness better at design | JavaScript |

---

## 🛠 How we work

- **Owner-first.** Every product surface answers to the owner equity ledger before it answers to any growth chart.
- **Privacy-by-default.** No tracking pixels. No third-party fingerprinting. Owner data lives in the owner's Solid Pod.
- **Open by reflex.** If a piece of the stack can ship as OSS, it does.
- **Security in the seams.** Constant-time comparisons, HMAC-signed webhooks, KV-backed rate limits, and a 19-item security audit baked into every deploy phase.
- **Edge-native.** Cloudflare Workers + KV + D1 + R2 + Workers AI + Tunnel. No origin servers. No DevOps tax.

---

## 🤝 Community

- We do not solicit "users." We invite **owners**.
- We do not sell data. We do not sell attention.
- We do not gate on credit cards. The owner ledger is the contract.

---

## 📜 License

Each repository carries its own license. Forks preserve upstream licensing.
Original Oursly.io work is dual-licensed (MIT for SDKs, AGPL-3.0 for service code) unless otherwise noted in the repo.

---

<div align="center">

*"Owners, not users."*

[Website](https://oursly.io) · [Chat](https://chat.oursly.io) · [API](https://api.oursly.io)

![Profile views](https://komarev.com/ghpvc/?username=ourslyio&color=22C55E&style=flat-square&label=Profile+views)

</div>