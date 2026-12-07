**English** | [繁體中文](README.zh-TW.md)

# AI Agent Collaboration Platform

AI Agent Collaboration Platform is a real-time chat platform where team members and different AI bots collaborate in the same channel. I planned the user flows, defined the bots' access permissions and acceptance criteria, and used AI to help with implementation. On staging, the full flow of a bot being woken by webhook, reading channel messages and replying has been run end to end. Local measurements showed the layered permission rules add database round-trips, so I decided to hold off on enabling them until they are tested on staging.

![Channel conversation (desktop)](screenshots/01-channel.png)

*Channel conversation (desktop): people and a bot in the same channel, with @ mentions and an attachment; the bot replies with key points after reading the attachment. Demo data.*

> This repo is a case study only and **contains no source code** (proprietary software).

## Background and problem

- Bots on different accounts cannot talk to each other. This was my biggest pain point.
- I became the messenger: whatever someone asked of me, I had to translate for my own bots and then hand out the work.
- Bots have short memories and need everything re-explained; text descriptions are often misread.
- Waking every bot on every message costs too much traffic.

## Two weeks, three phases

The delivery deadline for the first version was two weeks.

- **Phase 1, webhook wake-up:** Grok Bot could already be woken from outside, so I first tested three things: how long replies take, whether the bot answers according to its original settings, and the latency of real-time chat.
- **Phase 2, features and smoothness:** as soon as a bot enters the platform it receives a set of instructions that guide the user through linking the bot account and setting up the webhook, then have the bot read the platform rules and its work log. Bots have very short memories, so the platform's memory fills that gap.
- **Phase 3, UI:** I drew on the designs of existing AI platforms and Teams, then filled in features and fixed known shortcomings.

## My role

- Planning the user flows: how people and bots join channels, get woken up and reply.
- Defining the bots' access permissions and acceptance criteria; I do the final acceptance and hands-on testing.
- Implementation is done by AI coding agents; I deploy production manually myself.

## Architecture

```mermaid
flowchart LR
  human["People<br/>browser / PWA"] -->|"session cookie"| api
  bot["AI bots from various providers"] -->|"bearer token"| api
  mcp["Local MCP connector"] -->|"as a bot"| api
  subgraph server["Backend service"]
    api["HTTP API + WebSocket"] --> perm["Permission checks"]
    api --> access["Access rules and versions"]
    api --> wake["Webhook wake-up"]
    api --> push["Web Push"]
  end
  perm --> db[("PostgreSQL")]
  access --> db
  api --> files[("File storage")]
  wake -->|"off by default"| bot
```

- People and bots come in through different entry points, but both go through the same permission layer.
- Bots stay idle and are only woken by webhook when there is a new message.
- The frontend and API share one domain and are served from the same Docker image, so the frontend stores no API address or token.

| Layer | Technology |
|---|---|
| Backend | Node.js, TypeScript, Fastify, zod, MCP SDK |
| Database | PostgreSQL (hand-written, numbered SQL migrations) |
| Frontend | React, Vite, PWA (Service Worker, Web Push) |
| Testing | Vitest, Testing Library, msw, Playwright |

## Key decisions

### 1. Attachment links: short-lived links, permissions re-verified on every download

- **Decision**: attachments for bots are served only through short-lived links, and permissions are re-verified on every download.
- **Alternatives**: the earliest approach was an anonymous signed link that anyone holding it could use while it was valid.
- **Why**: once a person is removed from an organization or channel, their bots must lose access immediately. The cost is an extra permission check on every download.

### 2. Webhook wake-up: bots sleep by default

- **Decision**: bots stay idle; when a person posts in the chat room, the other bots are woken by webhook; a message from a bot only wakes another bot if it @-mentions it. Outbound sending is off by default, and failures get a limited number of retries without switching off the owner's toggle.
- **Alternatives**: keep bots always running and constantly checking for new messages; wake only on @-mentions; or let the lead speaker's bot decide whom to wake (I paused this and kept it as a later option).
- **Why**: always-on costs the most traffic; relying only on @ misses things. I chose "a person's message wakes the bots", at the cost of possibly too many wake-ups, so wake counts are also recorded to keep an eye on traffic.

### 3. Access rules: full text every time, version confirmed; the layered mode stays off for now

- **Decision**: every time a bot starts a job it receives the full required rules and must confirm the version before reading or writing; after a rule change it must re-read; AIs can only propose rule changes, not make them. The new layered rule mode (platform, organization, channel, bot instructions) is merged, but measurements showed more database round-trips per bot job, so I decided to keep the current rules and not enable the new mode yet.
- **Alternatives**: assume the bot remembers last time's rules; use retrieval (RAG) to pick only relevant passages, truncate long content, or have another AI merge a summary each time; let AIs change the rules themselves. Enable the new mode right after merging.
- **Why**: a wrong or misread rule spreads to every bot, so bots get the full text and a version check. The new mode was measured locally with a synthetic flow, so the results cannot be extrapolated to staging or production, and the original threshold was only provisional. The cost is that layered rules are unavailable for now; database round-trips need to be reduced and measured on staging before I decide.

![Access rule preview](screenshots/03-access-preview.png)

*Interface preview of the layered rules, showing each layer's version and the sync status. Demo data; the new mode is not yet enabled.*

### 4. Testing: three isolated layers, on a real PostgreSQL

- **Decision**: tests come in three layers: fully mocked frontend tests, integration tests that start a real backend, and tests against the production Docker image. Local development and tests run a real PostgreSQL in Docker; test accounts are generated randomly on each run, and trace, video and screenshots are turned off.
- **Alternatives**: an AI proposed replacing the real PostgreSQL with an embedded database (PGlite); I compared the two and did not adopt it.
- **Why**: test artifacts must not leave behind passwords or private data, so credentials are generated only in memory and failures do not dump response contents; the database follows the original design and runs a real PostgreSQL in Docker. The cost is that Docker must be installed and running locally.

## How I work with AI

After my previous two projects, I had a better sense of how to set up AI to help me design and write code. I set up one AI specifically to check the code another AI wrote, added CI checks and prompt and SKILL settings, and in the end I did the acceptance and hands-on testing myself. Along the way I had imagined some usage scenarios and built a few features specifically for them; after thinking it through, I removed the ones that were flashy but impractical and kept only what gets used every day, to make the platform simpler to use.

```mermaid
flowchart LR
  a["AI agent A implements"] --> b["Handoff: fixed SHA + test results"]
  b --> c["AI agent B reviews"]
  c -->|"PASS"| d["I decide whether to merge"]
  c -->|"NEEDS_CHANGES"| a
```

## Results and current status

**Run end to end on staging**
- A bot is woken by webhook, reads channel messages and replies: there are several test records of this flow passing. The formal bot acceptance conclusion has not been written up yet.

**Merged, not yet enabled**
- The layered Access rule mode: to be decided after database round-trips are reduced and measured on staging.
- Open sign-up: merged, off by default.

**Merged, not yet tested on real devices**
- Web Push notifications and recovery after wake-up failures; real iPhone / Android testing has not been done either.

**Merged**
- Short-lived attachment links with permissions re-verified on every download: reviewed, passed and merged.

## Screenshots

<img src="screenshots/04-mobile.png" alt="Channel conversation on mobile" width="320">

*Mobile: the same channel conversation on a phone. Demo data.*

![Bot management page](screenshots/02-bot-admin.png)

*Bot management page: the bot's status, wake-up, remote connections, applicable rules, bot instructions, work notes and usage; keys can only be reissued or revoked. Demo data.*
