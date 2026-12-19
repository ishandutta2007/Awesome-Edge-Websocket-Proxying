![Awesome Edge WebSocket Proxying](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Websocket-Proxying/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Edge-Websocket-Proxying?style=flat-square&color=gold" alt="Repo Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Websocket-Proxying/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Edge WebSocket Proxying

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects for Edge WebSocket Proxying, Real-Time Pub/Sub Messaging, Stateful Edge Rooms & Multiplayer Sync**  
*High-Concurrency WebSocket Gateways • SSE & WebTransport Proxies • Edge Connection Hibernation • CRDT & Presence Sync*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge WebSocket Proxying**. These servers, edge runtimes, and pub/sub brokers offload millions of persistent bidirectional WebSocket, Server-Sent Events (SSE), and WebTransport connections at the network edge—managing connection hibernation, presence channels, room state synchronization, automatic reconnection, and HTTP webhook/gRPC translation for stateless backend APIs.

**Examples** include AWS API Gateway WebSockets, Cloudflare WebSockets & Durable Objects, Supabase Realtime, Ably, PubNub, Pusher, PartyKit, Liveblocks, Centrifugo, and Socket.IO—alongside high-concurrency open-source engines like Caddy, Traefik, NGINX, Envoy, Pingora, uWebSockets, and NATS.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global real-time messaging, edge WebSocket proxying, and pub/sub infrastructure market is estimated at **$5B–$8B+ annually** (growing at ~20%+ CAGR), propelled by AI agent streaming, collaborative SaaS, multiplayer gaming, and IoT telemetry. The sector is **moderately fragmented** rather than winner-take-all: hyperscalers (AWS, Cloudflare) dominate raw edge transport and serverless connection hibernation, while specialized pub/sub SaaS vendors (Ably, PubNub, Pusher) and open-source engines (Centrifugo, Socket.IO, NATS, Caddy) capture high-value developer workflows, presence, and self-hosted enterprise deployments.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Paid Tier) | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS API Gateway WebSockets & AWS AppSync Events](https://amazon.com)** | Fully managed serverless WebSocket API gateway maintaining persistent client connections at the edge and routing `$connect`, `$disconnect`, and message frames to AWS Lambda or HTTP backends. | **$1.00 / million messages** + **$0.25 / million connection minutes** (pay-as-you-go after free tier) | **12-month Free Tier:** 1M messages/month and 750,000 connection minutes/month | **~$2T+ market cap** (Amazon; AWS ~$100B+ annual revenue) |
| **[Cloudflare WebSockets & Durable Objects](https://cloudflare.com)** | Global Anycast WebSocket proxy and stateful edge runtime featuring WebSocket Hibernation APIs that keep millions of idle connections open at the edge while billing only when messages arrive. | **$5/month** (Workers Paid plan base; includes 10M requests/mo + 30M CPU ms) | **Free Forever:** 100,000 requests/day, 13,000 GB-s/day compute, 5 GB SQLite storage | **~$110B–$125B market cap** (~$2.73B TTM revenue) |
| **[PartyKit (by Cloudflare)](https://partykit.io)** | Developer-first edge platform for building stateful multiplayer applications, collaborative cursors, and AI agent rooms running on Cloudflare Durable Objects. | **$5/month** (via Cloudflare Workers Paid plan; no extra PartyKit platform fee) | **Free Forever:** 100,000 requests/day, 10 ms CPU/invocation (Cloudflare Workers Free) | **~$110B–$125B market cap** (Acquired by Cloudflare) |
| **[Supabase Realtime](https://supabase.com)** | Globally distributed Elixir-powered WebSocket cluster supporting Broadcast ephemeral messaging, Presence state sync, and PostgreSQL Change Data Capture (CDC) streaming. | **$25/month** per project (Pro plan; includes 5M messages/mo, 10,000 concurrent connections) | **Free Forever:** 200 concurrent connections, 2M messages/month, 100 msgs/sec (pauses after 7 days inactivity) | **~$10.5B–$11B valuation** (~$170M+ est. ARR) |
| **[Ably](https://ably.com)** | Enterprise real-time experience infrastructure providing globally distributed WebSocket/SSE pub/sub, guaranteed message ordering, presence, and high-throughput edge fan-out. | **$29/month** (Pro plan base + usage; scales by messages & connections) | **Free Forever:** 500 MAUs, 6M messages/month, 200–500 concurrent connections, 500 channels | **~$2.1B peak valuation** (~$13.9M revenue; $78M raised) |
| **[PubNub](https://pubnub.com)** | Global real-time communication API and edge messaging network delivering sub-100ms pub/sub, mobile push notifications, access manager permissions, and serverless functions. | **$25/month** (Intro plan for 500 MAUs) / **$98/month** (Starter plan for 1,000 MAUs & 3M tx/mo) | **Free Forever:** 200 MAUs or 1M transactions/month (whichever comes first), 1 GB storage | **~$220M–$450M est. valuation** (~$27M–$46M est. ARR) |
| **[Pusher Channels](https://pusher.com)** | Managed real-time messaging SaaS offering pub/sub channels, presence tracking, client events, and webhooks for live dashboards, notifications, and chat applications. | **$49/month** (Startup plan: 1M messages/day, 500 concurrent connections) | **Free Forever (Sandbox):** 200,000 messages/day, 100 concurrent connections | **$35M acquisition** (by MessageBird/Bird, valued at ~$3B) |
| **[Liveblocks](https://liveblocks.io)** | Ready-made real-time collaboration infrastructure offering hosted WebSocket rooms, conflict-free storage (CRDTs), live cursors, comments, and notifications SDKs. | **$30/month** billed monthly ($25/mo annually; Pro plan with usage credits) | **Free Forever:** Unlimited MAUs, 500 monthly active rooms, 10 connections/room, 3,000 collab mins/mo | **~$1.7M est. ARR** ($5M–$6.4M seed funding) |
| **[Centrifugo Pro (Hosted / Enterprise)](https://centrifugal.dev)** | Commercial edition of the high-performance real-time messaging server adding ClickHouse analytics, single-node tracing, push notifications, and enterprise support. | **Flat-rate company-wide license** (per-company quote; no per-message or per-connection fees) | **Free Sandbox Mode:** Unlimited time with all Pro features, capped at 20 concurrent connections, 2 nodes, 5 req/sec | **Private / Bootstrapped** (<$5M est. revenue) |
| **[Socket.IO (Enterprise / Managed Integrations)](https://socket.io)** | Ubiquitous bidirectional event-based real-time communication framework with automatic HTTP long-polling fallback, room broadcasting, and multi-node Redis/Postgres adapters. | **$0** (MIT open-source; managed hosting via Azure Web PubSub starting at ~$49/mo per unit) | **Free Forever:** Unlimited connections & messages when self-hosted (MIT license) | **Open-Source Project** ($0 / community-funded) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[Caddy (`caddyserver/caddy`)](https://github.com/caddyserver/caddy)** [![GitHub_Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers)  
  Modern, memory-safe open-source edge web server written in Go providing zero-configuration WebSocket reverse proxying, automatic Let's Encrypt TLS, and HTTP/3.

- **[Traefik Proxy (`traefik/traefik`)](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native open-source edge router that automatically detects Kubernetes/Docker services and proxies WebSocket and gRPC streams with dynamic load balancing.

- **[Socket.IO (`socketio/socket.io`)](https://github.com/socketio/socket.io)** [![GitHub_Stars](https://img.shields.io/github/stars/socketio/socket.io?style=social&color=white)](https://github.com/socketio/socket.io/stargazers)  
  Industry-standard open-source bidirectional real-time engine featuring rooms, namespaces, acknowledgments, and horizontal scaling via Redis, NATS, or Kafka adapters.

- **[NGINX (`nginx/nginx`)](https://github.com/nginx/nginx)** [![GitHub_Stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers)  
  Ubiquitous open-source edge reverse proxy supporting high-concurrency WebSocket proxying, TLS termination, IP-hash/consistent-hash sticky routing, and connection timeouts.

- **[Envoy Proxy (`envoyproxy/envoy`)](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  CNCF graduated cloud-native edge proxy offering full HTTP/1.1 `Upgrade: websocket` and HTTP/2 extended `CONNECT` tunneling, per-connection rate limiting, and draining.

- **[Pingora (`cloudflare/pingora`)](https://github.com/cloudflare/pingora)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/pingora?style=social&color=white)](https://github.com/cloudflare/pingora/stargazers)  
  Memory-safe open-source programmable Rust proxy framework engineered by Cloudflare to handle massive edge connection concurrency and WebSocket upgrades.

- **[Gorilla WebSocket (`gorilla/websocket`)](https://github.com/gorilla/websocket)** [![GitHub_Stars](https://img.shields.io/github/stars/gorilla/websocket?style=social&color=white)](https://github.com/gorilla/websocket/stargazers)  
  Battle-tested, fast, and widely adopted open-source WebSocket implementation for Go powering high-concurrency edge gateways and real-time backends.

- **[`ws` (`websockets/ws`)](https://github.com/websockets/ws)** [![GitHub_Stars](https://img.shields.io/github/stars/websockets/ws?style=social&color=white)](https://github.com/websockets/ws/stargazers)  
  Simple to use, blazing fast, and thoroughly tested WebSocket client and server implementation for Node.js.

- **[LiveKit (`livekit/livekit`)](https://github.com/livekit/livekit)** [![GitHub_Stars](https://img.shields.io/github/stars/livekit/livekit?style=social&color=white)](https://github.com/livekit/livekit/stargazers)  
  Scalable open-source WebRTC and WebSocket real-time signaling/media platform written in Go supporting low-latency data channels, rooms, and multi-region edge routing.

- **[NATS Server (`nats-io/nats-server`)](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  Ultra-fast open-source distributed messaging system supporting native browser WebSocket connections, leaf-node edge clustering, and JetStream replayable pub/sub subjects.

- **[uWebSockets (`uNetworking/uWebSockets`)](https://github.com/uNetworking/uWebSockets)** [![GitHub_Stars](https://img.shields.io/github/stars/uNetworking/uWebSockets?style=social&color=white)](https://github.com/uNetworking/uWebSockets/stargazers)  
  Ultra-high-performance, standards-compliant C++ and Node.js WebSocket/HTTP server library engineered for minimal memory footprint and massive single-node connection density.

- **[EMQX (`emqx/emqx`)](https://github.com/emqx/emqx)** [![GitHub_Stars](https://img.shields.io/github/stars/emqx/emqx?style=social&color=white)](https://github.com/emqx/emqx/stargazers)  
  Massively scalable open-source distributed broker written in Erlang/OTP supporting MQTT over WebSockets for millions of concurrent IoT, mobile, and edge clients.

- **[Nakama (`heroiclabs/nakama`)](https://github.com/heroiclabs/nakama)** [![GitHub_Stars](https://img.shields.io/github/stars/heroiclabs/nakama?style=social&color=white)](https://github.com/heroiclabs/nakama/stargazers)  
  Distributed open-source real-time social and multiplayer server written in Go supporting high-concurrency WebSocket/rUDP sockets, authoritative rooms, chat, and leaderboards.

- **[Centrifugo (`centrifugal/centrifugo`)](https://github.com/centrifugal/centrifugo)** [![GitHub_Stars](https://img.shields.io/github/stars/centrifugal/centrifugo?style=social&color=white)](https://github.com/centrifugal/centrifugo/stargazers)  
  Flagship, language-agnostic open-source real-time messaging server written in Go capable of scaling to millions of simultaneous WebSocket, SSE, HTTP-streaming, and WebTransport connections alongside any backend.

- **[websocat (`vi/websocat`)](https://github.com/vi/websocat)** [![GitHub_Stars](https://img.shields.io/github/stars/vi/websocat?style=social&color=white)](https://github.com/vi/websocat/stargazers)  
  Indispensable open-source command-line WebSocket client, proxy, and `socat`-style debugging utility written in Rust for testing edge WebSocket endpoints.

- **[Supabase Realtime (`supabase/realtime`)](https://github.com/supabase/realtime)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/realtime?style=social&color=white)](https://github.com/supabase/realtime/stargazers)  
  Distributed, multi-tenant open-source WebSocket server written in Elixir and Phoenix Channels handling real-time broadcasts, shared user presence, and database change streams.

- **[Colyseus (`colyseus/colyseus`)](https://github.com/colyseus/colyseus)** [![GitHub_Stars](https://img.shields.io/github/stars/colyseus/colyseus?style=social&color=white)](https://github.com/colyseus/colyseus/stargazers)  
  Authoritative open-source multiplayer game and real-time room server for Node.js featuring automatic binary delta state synchronization, matchmaking, and horizontal scaling.

- **[PartyKit (`partykit/partykit`)](https://github.com/partykit/partykit)** [![GitHub_Stars](https://img.shields.io/github/stars/partykit/partykit?style=social&color=white)](https://github.com/partykit/partykit/stargazers)  
  Open-source edge runtime and developer toolkit for creating on-demand, stateful WebSocket rooms and multiplayer backends powered by `workerd` and Durable Objects.

- **[Soketi (`soketi/soketi`)](https://github.com/soketi/soketi)** [![GitHub_Stars](https://img.shields.io/github/stars/soketi/soketi?style=social&color=white)](https://github.com/soketi/soketi/stargazers)  
  Fast, resilient, open-source Pusher-protocol-compatible WebSocket server built on `uWebSockets.js`—serving as a drop-in self-hosted replacement for Pusher Channels.

- **[Mercure (`dunglas/mercure`)](https://github.com/dunglas/mercure)** [![GitHub_Stars](https://img.shields.io/github/stars/dunglas/mercure?style=social&color=white)](https://github.com/dunglas/mercure/stargazers)  
  Modern, open-source real-time push protocol and hub written in Go built on top of Server-Sent Events (SSE) and HTTP/2+ with built-in JWT authorization and automatic reconnection.

- **[Pushpin (`fanout/pushpin`)](https://github.com/fanout/pushpin)** [![GitHub_Stars](https://img.shields.io/github/stars/fanout/pushpin?style=social&color=white)](https://github.com/fanout/pushpin/stargazers)  
  Open-source reverse proxy written in C++/Rust that translates long-lived WebSocket, SSE, and HTTP streaming connections into stateless HTTP requests to your backend.

- **[VerneMQ (`vernemq/vernemq`)](https://github.com/vernemq/vernemq)** [![GitHub_Stars](https://img.shields.io/github/stars/vernemq/vernemq?style=social&color=white)](https://github.com/vernemq/vernemq/stargazers)  
  High-performance, distributed Erlang/OTP MQTT & WebSocket message broker built for horizontal scalability and fault tolerance.

- **[Hocuspocus (`ueberdosis/hocuspocus`)](https://github.com/ueberdosis/hocuspocus)** [![GitHub_Stars](https://img.shields.io/github/stars/ueberdosis/hocuspocus?style=social&color=white)](https://github.com/ueberdosis/hocuspocus/stargazers)  
  Extensible open-source WebSocket backend written in TypeScript specifically designed for real-time collaborative rich-text editing and Yjs CRDT state synchronization.

- **[Tokio-Tungstenite (`snapview/tokio-tungstenite`)](https://github.com/snapview/tokio-tungstenite)** [![GitHub_Stars](https://img.shields.io/github/stars/snapview/tokio-tungstenite?style=social&color=white)](https://github.com/snapview/tokio-tungstenite/stargazers)  
  Asynchronous WebSocket library for Rust built on Tokio, widely used for high-throughput edge proxies and custom WebSocket gateways.

- **[AnyCable (`anycable/anycable`)](https://github.com/anycable/anycable)** [![GitHub_Stars](https://img.shields.io/github/stars/anycable/anycable?style=social&color=white)](https://github.com/anycable/anycable/stargazers)  
  High-performance open-source real-time server written in Go and Rust that offloads WebSocket connections from Ruby on Rails, Laravel, or Node.js backends via gRPC/HTTP RPC.

- **[Y-Sweet (`jamsocket/y-sweet`)](https://github.com/jamsocket/y-sweet)** [![GitHub_Stars](https://img.shields.io/github/stars/jamsocket/y-sweet?style=social&color=white)](https://github.com/jamsocket/y-sweet/stargazers)  
  Open-source, high-performance Yjs CRDT WebSocket sync server written in Rust persisting document state directly to S3-compatible object storage.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add your entry under the appropriate section (`SaaS/Hosted Platforms` or `Open-Source GitHub Projects`), keeping descriptions factual and concise.
3. Open a Pull Request!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Websocket-Proxying&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Websocket-Proxying&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge WebSocket Proxying**! If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize for your team
- 📣 **Share** it with fellow real-time & edge architects
- ☕ **[Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚖️ Disclaimer

Pricing, free tier limits, company valuations, and Stars_Counts are accurate as of December 2026 and are subject to change. Always verify official documentation before making architectural or purchasing decisions.
