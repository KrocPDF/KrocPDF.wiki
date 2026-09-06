
Welcome to the central technical knowledge base and architecture documentation for the **JPG to PDF Platform** — an open-source, high-throughput, privacy-first document processing ecosystem.

---

## 🧭 Navigation & Knowledge Index

### 🏗️ Architecture & Core Design
- **[System Architecture & Workflow](https://github.com/alokprashar864/jpg_to_pdf/blob/main/README.md#-architecture-overview)**: Deep dive into our dual-engine architecture (Client-Side WASM + Distributed Go Daemon).
- **[Zero-Egress Storage Model](https://github.com/alokprashar864/jpg_to_pdf/blob/main/README.md#️-production-deployment-cloudflare-r2)**: How we utilize Cloudflare R2 S3 APIs with presigned PUT URLs to eliminate bandwidth egress fees.
- **[State Machine & Queues](https://github.com/alokprashar864/jpg_to_pdf/blob/main/.planning/)**: Redis Streams event choreography between NestJS and the Go worker.

### 🚀 Getting Started & Operations
- **[Local Development Setup](https://github.com/alokprashar864/jpg_to_pdf/blob/main/CONTRIBUTING.md#🛠-local-development-setup)**: 5-minute bootstrap using Docker Compose, MinIO, PostgreSQL, and Redis.
- **[Configuration & Environment Variables](https://github.com/alokprashar864/jpg_to_pdf/blob/main/README.md#️-configuration-reference)**: Reference for `.env` secrets, ports, and bucket endpoints.
- **[Troubleshooting & FAQ](https://github.com/alokprashar864/jpg_to_pdf/blob/main/README.md#-troubleshooting--faq)**: Resolving CORS issues, memory bottlenecks, and connection resets.

### 🗺️ Roadmaps & Governance
- **[Release Notes v1.0](https://github.com/alokprashar864/jpg_to_pdf/blob/main/RELEASE_v1.0.md)**: Features, benchmarks, and production launch details.
- **[Project Milestones (v1.1 – v1.5)](https://github.com/alokprashar864/jpg_to_pdf/blob/main/MILESTONE.md)**: The battle-tested roadmap covering economic defense, the 200KB compression wedge, and SEO pivots.
- **[Open-Source Transformation](https://github.com/alokprashar864/jpg_to_pdf/blob/main/OPEN_SOURCE.md)**: Contributor onboarding, CI/CD guardrails, and public GTM launch playbooks.

---

## ⚡ High-Level System Architecture

Our platform decouples stateful API orchestration from heavy CPU-bound image rasterization:

```
[ User Browser ]
       │
       ├── (Local Mode: Confidential Files) ──> [ Client-Side WebAssembly (pdf-lib) ] ──> [ Instant PDF ]
       │
       └── (Batch Mode: Heavy Files < 100MB) ──> [ Next.js Frontend ]
                                                        │
                                                        ├── (Presigned PUT Upload) ──> [ Cloudflare R2 ]
                                                        │
                                                        └── (Enqueue Job) ──> [ NestJS API Gateway ]
                                                                                   │
                                                                                   ├── [ Neon PostgreSQL ] (Metadata)
                                                                                   └── [ Upstash Redis Streams ] (Queue)
                                                                                              │
                                                                                              ▼
                                                                                   [ Go Worker Daemon ]
                                                                                   (pdfcpu + govips)
                                                                                              │
                                                                                              ├── Output Stream ──> Cloudflare R2
                                                                                              └── SSE Events    ──> Next.js UI
```

---

## 🛡️ Core Architectural Principles

1. **Client-First Privacy by Default (WASM)**  
   For standard jobs ($\le 20$ files, $< 50\text{ MB}$), files are compiled directly within the browser's sandbox memory. Zero bytes leave the client machine.

2. **Zero-Egress Ephemeral Cloud Processing**  
   Large batches leverage high-concurrency Go goroutines. Output files are stored in Cloudflare R2 with automated 24-hour lifecycle deletion rules.

3. **Decoupled Asynchronous Streaming**  
   The API gateway never blocks waiting for PDF compilation. Real-time conversion updates are piped back to the user via Server-Sent Events (SSE).

---

## 🤝 How to Contribute

We welcome contributors across all parts of the stack:
- **Frontend / UX:** Next.js 14, Tailwind CSS, TypeScript, Canvas APIs.
- **API & Orchestration:** NestJS, Prisma ORM, PostgreSQL, Redis Streams.
- **High-Performance Worker:** Go, `pdfcpu`, `govips` (Cgo image bindings).

Check out our **[Issues Board](https://github.com/alokprashar864/jpg_to_pdf/issues)** tagged with `good first issue` or `help wanted` to pick up an active task!

---

<div align="center">
  <sub>Maintained by the open-source community. Star the <a href="https://github.com/alokprashar864/jpg_to_pdf">repository</a> if you find this project helpful!</sub>
</div>