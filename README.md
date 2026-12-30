# Upserve

## 1. What this is

Upserve is an MCP server for a gadget shop in Uyo, Nigeria focused on after-sales service, serving a business user (specific role not yet confirmed pending the owner interview), that solves the bounded-agency engineering problem of operating a real backend with scoped tools, an audit trail, and a server-enforced human approval gate for irreversible actions.

## 2. Status

- **Repository setup (Stage 2):** Exists (branch `setup/project-foundation`, not yet merged to `main`).
- **Business owner interview and `docs/business-notes.md` (Stage 1):** Not started.
- **Data layer, schema, and migrations (Stage 3):** Not started.
- **Knowledge base, chunker, and ingestion (Stage 4):** Not started.
- **Brief Three core MCP server, scoped tools, approval gate, audit log, and threat model (Stage 5):** Not started.
- **Measurements and evidence (Stage 6):** Not started.
- **Deployment (Stage 7):** Not started.
- **Hardening (Stage 8):** Not started.
- **Final README rewrite and testing (Stage 9):** Not started.
- **Written and recorded deliverables (Stage 10):** Not started.

## 3. The stack, with reasons

- **Node and TypeScript — Planned:** Specified in the brief (pages 2, 15) to run on existing free-tier tools taught in the bootcamp.
- **Official MCP TypeScript SDK (over stdio) — Planned:** Specified in Brief Three (page 15) to build the MCP server over standard input and output without requiring HTTP hosting.
- **PostgreSQL with pgvector — Planned:** Specified in the brief (pages 2, 4) for relational business storage and vector embeddings on a free tier.
- **Prisma — Planned:** Specified in Stage 3 (page 4) for defining the database schema and managing migrations.
- **Gemini through Google AI Studio (free tier) — Planned:** Specified in the brief (page 2) for embedding and generation without paid services.
- **Claude Desktop and Anthropic MCPB CLI — Planned:** Specified in Brief Three (page 16) to package the server as a desktop extension and run it in Claude Desktop.
- **Vercel or a similar managed platform — Planned:** Specified in the brief (pages 2, 5) for free-tier managed deployment.
- **All other libraries, hosting providers, and tooling:** Not yet decided.

## 4. Getting started

Not available yet. There is no application to run.

## 5. The numbers

No measurements yet.

## 6. What this deliberately does not do

Scope to be confirmed after the owner interview.

## 7. Known defects

No application code exists yet, so none have been recorded.
