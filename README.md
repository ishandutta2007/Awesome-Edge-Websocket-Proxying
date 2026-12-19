# Awesome-Edge-Websocket-Proxying

## Top Edge WebSocket Proxying Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Real-Time Pub/Sub Messaging, Stateful Edge Rooms & Multiplayer Sync, High-Concurrency WebSocket Gateways, SSE/WebTransport Proxies & Edge Connection Hibernation*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge WebSocket Proxying**. These servers, edge runtimes, and pub/sub brokers offload millions of persistent bidirectional WebSocket, Server-Sent Events (SSE), and WebTransport connections at the network edge—managing connection hibernation, presence channels, room state synchronization, automatic reconnection, and HTTP webhook/gRPC translation for stateless backend APIs.



**Examples** include Cloudflare WebSockets & Durable Objects, Pusher, Ably, PubNub, Socket.IO, Supabase Realtime, PartyKit, Liveblocks, Centrifugo, and AWS API Gateway WebSockets (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-concurrency real-time messaging servers (Centrifugo, Soketi, AnyCable, Mercure), multiplayer edge state runtimes (PartyKit, Colyseus, Y-Sweet, Hocuspocus), ultra-fast C++/Rust/Go WebSocket engines (uWebSockets, Gorilla, Tokio-Tungstenite), and edge reverse proxies (Envoy, NGINX, Caddy, Pingora) — ideal for real-time app developers, multiplayer game engineers, edge architects, and SREs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Centrifugo (`centrifugal/centrifugo`)](https://github.com)**  

  Flagship, language-agnostic open-source real-time messaging server written in Go capable of scaling to millions of simultaneous WebSocket, SSE, HTTP-streaming, and WebTransport connections alongside any backend.



- **[Soketi (`soketi/soketi`)](https://github.com)**  

  Fast, resilient, open-source Pusher-protocol-compatible WebSocket server built on `uWebSockets.js`—serving as a drop-in self-hosted replacement for Pusher Channels.



- **[Supabase Realtime (`supabase/realtime`)](https://github.com)**  

  Distributed, multi-tenant open-source WebSocket server written in Elixir and Phoenix Channels handling real-time broadcasts, shared user presence, and database change streams.



- **[PartyKit (`partykit/partykit`)](https://github.com)**  

  Open-source edge runtime and developer toolkit for creating on-demand, stateful WebSocket rooms and multiplayer backends powered by `workerd` and Durable Objects.



- **[AnyCable](https://github.com)**  

  High-performance open-source real-time server written in Go and Rust that offloads WebSocket connections from Ruby on Rails, Laravel, or Node.js backends via gRPC/HTTP RPC.



- **[Mercure (`dunglas/mercure`)](https://github.com)**  

  Modern, open-source real-time push protocol and hub written in Go built on top of Server-Sent Events (SSE) and HTTP/2+ with built-in JWT authorization and automatic reconnection.



- **[Socket.IO (`socketio/socket.io`)](https://github.com)**  

  Industry-standard open-source bidirectional real-time engine featuring rooms, namespaces, acknowledgments, and horizontal scaling via Redis, NATS, or Kafka adapters.



- **[uWebSockets & uWebSockets.js (`uNetworking/uWebSockets`)](https://github.com)**  

  Ultra-high-performance, standards-compliant C++ and Node.js WebSocket/HTTP server library engineered for minimal memory footprint and massive single-node connection density.



- **[Gorilla WebSocket & `gobwas/ws`](https://github.com)**  

  Zero-copy, low-overhead open-source WebSocket libraries in Go engineered to handle millions of concurrent persistent connections with minimal garbage collection pressure.



- **[Hocuspocus](https://github.com)**  

  Extensible open-source WebSocket backend written in TypeScript specifically designed for real-time collaborative rich-text editing and Yjs CRDT state synchronization.



- **[Y-Sweet (Jamsocket)](https://github.com)**  

  Open-source, high-performance Yjs CRDT WebSocket sync server written in Rust persisting document state directly to S3-compatible object storage.



- **[Colyseus](https://github.com)**  

  Authoritative open-source multiplayer game and real-time room server for Node.js featuring automatic binary delta state synchronization, matchmaking, and horizontal scaling.



- **[Nakama (Heroic Labs)](https://github.com)**  

  Distributed open-source real-time social and multiplayer server written in Go supporting high-concurrency WebSocket/rUDP sockets, authoritative rooms, chat, and leaderboards.



- **[NATS Server (with Native WebSocket Support)](https://github.com)**  

  Ultra-fast open-source distributed messaging system supporting native browser WebSocket connections, leaf-node edge clustering, and JetStream replayable pub/sub subjects.



- **[EMQX](https://github.com)**  

  Massively scalable open-source distributed broker written in Erlang/OTP supporting MQTT over WebSockets for millions of concurrent IoT, mobile, and edge clients.



- **[Envoy Proxy](https://github.com)**  

  CNCF graduated cloud-native edge proxy offering full HTTP/1.1 `Upgrade: websocket` and HTTP/2 extended `CONNECT` tunneling, per-connection rate limiting, and draining.



- **[NGINX (`nginx/nginx`)](https://github.com)**  

  Ubiquitous open-source edge reverse proxy supporting high-concurrency WebSocket proxying, TLS termination, IP-hash/consistent-hash sticky routing, and connection timeouts.



- **[Caddy (`caddyserver/caddy`)](https://github.com)**  

  Modern, memory-safe open-source edge web server written in Go providing zero-configuration WebSocket reverse proxying, automatic Let's Encrypt TLS, and HTTP/3.



- **[Traefik Proxy](https://github.com)**  

  Cloud-native open-source edge router that automatically detects Kubernetes/Docker services and proxies WebSocket and gRPC streams with dynamic load balancing.



- **[LiveKit](https://github.com)**  

  Scalable open-source WebRTC and WebSocket real-time signaling/media platform written in Go supporting low-latency data channels, rooms, and multi-region edge routing.



### Additional Strong Open-Source Options



- **[Pingora (Cloudflare)](https://github.com)** — Memory-safe open-source programmable Rust proxy framework engineered by Cloudflare to handle massive edge connection concurrency and WebSocket upgrades.

- **[Pushpin (Fastly / Fanout)](https://github.com)** — Open-source reverse proxy written in C++/Rust that translates long-lived WebSocket, SSE, and HTTP streaming connections into stateless HTTP requests to your backend.

- **[websocat](https://github.com)** — Indispensable open-source command-line WebSocket client, proxy, and `socat`-style debugging utility written in Rust for testing edge WebSocket endpoints.
