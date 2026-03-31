<div align="center">

# ⛏️ GetSamu

### Human Intelligence Proof of Work

[![GETSAMU.FUN](https://img.shields.io/badge/▲_GETSAMU.FUN-000000?style=for-the-badge&logoColor=white)](https://getsamu.fun)
[![X](https://img.shields.io/badge/✕_@GETSAMU-000000?style=for-the-badge)](https://x.com/getsamu)
[![SOLANA](https://img.shields.io/badge/◎_SOLANA_MAINNET-1a8fff?style=for-the-badge)](https://solscan.io)
[![STATUS](https://img.shields.io/badge/⚡_MINING_LIVE-22a559?style=for-the-badge)](https://getsamu.fun/mine)

---

### 🔧 Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Claude AI](https://img.shields.io/badge/Claude_AI-d97706?style=flat-square&logoColor=white)

</div>

---

### 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    getsamu.fun                          │
│         Next.js · Vercel · Edge Runtime                 │
│                                                         │
│   /mine         /api/puzzle     /api/solve    /api/stats│
│   Phantom ←→    Generate   ←→  Verify    ←→  Live Feed │
│   Connect       Puzzle          Answer        Dashboard │
└────────┬────────────┬──────────────┬──────────────┬─────┘
         │            │              │              │
         ▼            ▼              ▼              ▼
┌─────────────────────────────────────────────────────────┐
│                Authentication Layer                      │
│   Ed25519 wallet signature · timestamp validation        │
│   message: SAMU:<unix_ts> · ±60s replay window          │
└────────────────────────┬────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
┌─────────────┐  ┌──────────────┐  ┌──────────────┐
│  Claude AI  │  │  Upstash     │  │  Solana      │
│             │  │  Redis       │  │  Mainnet     │
│  Real-time  │  │              │  │              │
│  puzzle     │  │  Sessions    │  │  Token-2022  │
│  generation │  │  Cooldowns   │  │  SPL mint    │
│             │  │  Rate limits │  │              │
│  unique per │  │  IP tracking │  │  On-chain    │
│  request    │  │  Sybil gate  │  │  balance     │
│  no answer  │  │  Blocklist   │  │  check       │
│  database   │  │              │  │              │
└─────────────┘  └──────────────┘  └──────┬───────┘
                                          │
                                          ▼
                                 ┌──────────────┐
                                 │  $SAMU Token  │
                                 │              │
                                 │  Supply: 1B  │
                                 │  LP:    800M │
                                 │  Mine:  200M │
                                 │              │
                                 │  Freeze: ✕   │
                                 │  Mint: ✓     │
                                 └──────────────┘
```

---

### ⛏ Mining Protocol

```
 ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
 │    01    │     │    02    │     │    03    │     │    04    │
 │          │────▶│          │────▶│          │────▶│          │
 │ Connect  │     │  Sign &  │     │  Solve   │     │  Earn    │
 │ Wallet   │     │  Verify  │     │  Puzzle  │     │  $SAMU   │
 │          │     │          │     │          │     │          │
 │ Phantom  │     │ Ed25519  │     │ Claude   │     │ 30-200   │
 │ Solflare │     │ sig auth │     │ AI gen   │     │ tokens   │
 └──────────┘     └──────────┘     └──────────┘     └──────────┘
                                        │
                                   Time limit
                                   shrinks as
                                   network grows
```

---

### 🛡 Anti-Bot Defenses

| Layer | Mechanism | Effect |
|:------|:----------|:-------|
| **Puzzle Engine** | Claude AI real-time generation | No answer database to scrape |
| **Rate Limiting** | 10 req/hr per IP | Blocks mass farming |
| **Cooldown** | 15 min per wallet | Max ~4 mines/hr |
| **Cognitive Halving** | Time limit shrinks globally | Floor: 4 seconds |
| **Sybil Gate** | Hold 2,500 $SAMU after 1K mined | Skin in the game |
| **Blocklist** | Permanent wallet bans | Zero tolerance |

---

<div align="center">

**Connect. Solve. Mint.**

The ultimate scarcity is human attention.

</div>
