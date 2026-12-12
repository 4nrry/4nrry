# Anrry Petrin

AI & Product Engineer working in TypeScript and Rust — from ESP32 firmware and Linux hardware internals up to NestJS microservices, Cloudflare Workers, and MCP tooling for AI agents.

Most of my day-to-day work lives in private repositories. **[4nrry.dev/dev](https://4nrry.dev/dev)** replays the last two years of that activity from the GitHub API, synced every six hours through a sanitized Cloudflare Worker ([source](https://github.com/4nrry/4nrry.dev)).

## Work & Products

- **[Smart Compost](https://github.com/smart-compost)** — Environmental IoT platform in production. Joined as the sole developer and built the core stack end to end: C++/PlatformIO firmware across an ESP32 fleet (OTA with rollback, watchdog, NimBLE, calibrated gas sensors), a React Native app with custom BLE provisioning, RabbitMQ/Redis ingestion with outbox idempotency across NestJS microservices on PostgreSQL, three React web apps, Docker Swarm (Traefik, Grafana, Loki), and OAuth2/npm MCP interfaces.
- **[Kyplen](https://kyplen.com)** — Applied-AI product studio & software lab shipping web, 3D, and agentic products on Cloudflare Workers (Astro SSR, TanStack Start, Three.js dioramas, Neon PostgreSQL, multi-provider LLM orchestration, and a custom `d3-force` infinite-canvas UI). Active product under Kyplen: **[Ocean Words](https://github.com/ocean-words)** (EdTech platform in internal beta with an OAuth remote MCP server, real-time classroom games on Cloudflare Durable Objects with WebSocket Hibernation, FSRS spaced repetition, and a nightly CEFR news pipeline).
- **[LOTVS Finance](https://github.com/LOTVSFinance)** — Personal-finance platform in alpha: NestJS + PostgreSQL + TanStack Start on Cloudflare Workers (Hyperdrive, R2), Open Finance (Belvo), recurring payments/NFS-e, Better Auth MCP, cost/abuse-aware LLM routing, and E2E merge gates.

## Open Source

- **[ai-memory](https://github.com/akitaonrails/ai-memory)** (Rust, MCP) — Antigravity and Hermes Agent lifecycle integrations, Gemini Decisions (`gemini-decision-1`) reranker, reasoning-effort mapping, and Claude Code interrupt hooks ([merged PRs](https://github.com/akitaonrails/ai-memory/pulls?q=is%3Apr+author%3A4nrry+is%3Amerged)).
- **[samsung-galaxy-book-linux-fixes](https://github.com/Andycodeman/samsung-galaxy-book-linux-fixes)** (Linux hardware) — Book4 Ultra `MAX98390` speaker amp init, `OV02C10` factory color-matrix tuning, OLED ICC profile generator (`gen_icc.py`), and hybrid-GPU EGL / Chromium camera-relay fixes ([merged PRs](https://github.com/Andycodeman/samsung-galaxy-book-linux-fixes/pulls?q=is%3Apr+author%3A4nrry+is%3Amerged)).
- **[ai-usagebar](https://github.com/akitaonrails/ai-usagebar)** (Rust) — KDE Plasma 6 plasmoid, GNOME grouped dropdown, and Google Antigravity quota provider ([merged PRs](https://github.com/akitaonrails/ai-usagebar/pulls?q=is%3Apr+author%3A4nrry+is%3Amerged)).
- **[@smart-compost/mcp](https://www.npmjs.com/package/@smart-compost/mcp)** — Public MCP server exposing the Smart Compost telemetry and process API to AI assistants, on npm.

Reach out: [anrry.petrin@hotmail.com](mailto:anrry.petrin@hotmail.com) · [LinkedIn](https://www.linkedin.com/in/anrrypetrin)
