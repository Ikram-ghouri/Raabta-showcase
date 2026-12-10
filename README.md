<h1 align="center">Raabta</h1>
<p align="center"><b>AI customer chat for online shops on WhatsApp, Facebook Messenger and Instagram</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development%2C%20not%20launched%20yet-orange?style=for-the-badge" />
</p>

> This is a showcase of the project. The source code is private.

---

## The problem

Small online shops get most of their orders through DMs. The same questions arrive all day: price, stock, sizes, delivery. Replies are slow at night, chats are spread across three apps, and nobody knows who answered whom.

## What Raabta does

Raabta puts WhatsApp, Facebook and Instagram chats in **one inbox**, lets an **AI assistant** answer common questions from the shop's own information, and **hands the chat to a person** when a human is needed.

- **One inbox** for all three channels and multiple business numbers, live.
- **AI replies** written from the shop's instructions and knowledge, in the shop's tone and languages (Urdu, Roman Urdu, English).
- **Safe handover:** complaints, refunds, missing facts, photos or voice notes go to the team, with a note in the chat.
- **Take over / hand back:** any team member can stop the AI on a chat and return it later.
- **Team accounts:** owner and agent roles, invite links, removal.
- **Product catalog** with stock, photos and price limits.
- **WhatsApp templates** for messages outside the 24-hour window.
- **Monthly AI allowance** with a usage bar, and subscription billing.
- **Mobile app** for owners and agents.

## How a live AI reply works

```mermaid
flowchart LR
    A[Customer message] --> B[Signed Meta webhook]
    B --> C[(Saved once, deduplicated)]
    C --> D{AI on and chat with AI?}
    D -- no --> T[Team inbox]
    D -- yes --> E[AI reads chat + shop knowledge]
    E --> F{Needs a person?}
    F -- no --> G[Reply sent on the same channel]
    F -- yes --> H[Polite reply + handover note] --> T
```

Every reply is tied to one customer message, so a retried webhook never sends two answers. If a newer message arrives, or a person takes over while the AI is still writing, that reply is dropped.

## Mobile app

Built with Expo and React Native on the same backend. Owners and agents can see the inbox, take over chats, reply, and turn the AI on or off. Sign-in uses a one-time code from the web dashboard.

<p align="center"><img src="images/mobile-sign-in.png" width="300" alt="Raabta mobile app sign-in screen" /></p>

## Tech stack

| Area | Tools |
|---|---|
| Web app | Next.js (App Router), React, TypeScript, Tailwind CSS |
| Mobile app | Expo, React Native, Expo Router |
| Backend | Next.js API routes, Firebase Admin |
| Data and auth | Cloud Firestore, Firebase Authentication |
| AI | Anthropic Claude (tool-based structured replies) |
| Channels | Meta WhatsApp Cloud API, Messenger Platform, Instagram API |
| Payments | Safepay subscriptions |
| Quality | Unit, Firestore rules, API and webhook integration tests on emulators; CI on every push |

## Security, built in from day one

- Every API call checks the signed-in user, their workspace and their role.
- Browsers can only read their own workspace; all writes go through the server.
- Channel tokens are encrypted at rest; webhooks are signature-checked.
- Strict input validation, origin checks and rate limits on every route.

## Status

**In development, not launched yet.** Core features are built and tested; Meta app review and production setup come next.

## Author

**Ikram Ullah Ghouri** · Full Stack Developer, Karachi
[LinkedIn](https://www.linkedin.com/in/ikram-ullah-08b314244) · [GitHub](https://github.com/Ikram-ghouri)
