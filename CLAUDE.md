<requirements-branch>
## ⚠️ You are on the `requirements` branch

This worktree (`AppMarket-requirements/`) is checked out on the **`requirements` branch** — a long-lived parallel branch dedicated to **continuous requirements development**. It is NOT the implementation branch. Any code, architecture, or infrastructure work belongs on `main` — not here.

### Why this branch exists
Business requirements development is treated as a **first-class, continuous workstream** that runs in parallel to implementation. This branch is the sandbox where requirements are iterated, refined, explored, and challenged — without polluting `main` with half-formed thinking. When a version of the requirements is ready to be adopted, the user explicitly requests a merge to `main`.

### Folder layout (specific to this branch)

```
AppMarket-requirements/
├── inputs/      ← raw input material: emails, transcripts, investigations,
│                  brainstorm dumps, stakeholder feedback. Append-only.
├── current/     ← the single consolidated requirements document.
│                  One file: requirements.md (+ requirements.html mirror).
│                  Rewritten on each consolidation, not appended.
└── items/       ← one file per atomic requirement: REQ-NNN-<topic>-<slug>.md
                   Numbered sequentially, classified by topic, never deleted
                   once a number is assigned.
```

Each folder has its own `README.md` describing its detailed rules — **read those before working in the folder.**

### Workflow
1. **New input arrives** (email, meeting, research result) → captured as a file in `inputs/`.
2. **Distinct requirements are identified** from inputs → each becomes a new `REQ-NNN-<topic>-<slug>.md` in `items/` at status `draft`.
3. **Items mature** through status transitions: `draft → proposed → accepted` (or `deferred`/`rejected`/`superseded`).
4. **Periodically** the accepted items are consolidated into `current/requirements.md` (and its HTML mirror).
5. **Adoption to `main`** happens only when the user explicitly requests it — usually via a merge commit that records the adopted version.

### Naming convention for individual requirements
`REQ-NNN-<topic>-<short-slug>.md` — see `items/README.md` for the topic taxonomy and full conventions. The number is **sequential, never reused**.

### What does NOT belong on this branch
- Source code, build artifacts, package manifests (`package.json`, etc.).
- Architecture decisions records (ADRs) and design documents — those live on `main` under `docs/design/`.
- Implementation plans (`plan-xxx-*.md`) — also on `main`.
- The `Issues - Pending Items.md` — on `main`.

If a session is about to write code or implementation-flavored docs, it is on the wrong branch. Switch to the `main` worktree at `/Users/giorgosmarinos/aiwork/coding-platform/AppMarket/`.

### Sync with `main`
- The `<project-purpose>` and `<structure-and-conventions>` blocks below are kept in sync with `main` so the project's identity travels with both branches.
- This `<requirements-branch>` block is **specific to this branch** and should not be merged into `main` — drop it during a requirements-to-main merge, or treat it as a known conflict to resolve in favor of `main`.

</requirements-branch>

<project-purpose>
## Project Purpose — Ambition & Intention

> This section captures the founding intent of the **AppMarket** project so that any future session can stay aligned with the original vision. Do not modify it without explicit confirmation from the user. (The `sync-claude-md.sh` SessionStart hook syncs only the `<structure-and-conventions>` block below; this block is preserved.)

### What this project is
**AppMarket** is an **internal Application Marketplace** — a platform where a software-development team can **collect, advertise, and publish** the software artifacts it produces. It is a *product catalog / showcase*, **not** a package registry and **not** an Internal Developer Portal (IDP). The dominant verb is **discover & evaluate**, not *install* and not *operate*.

### Why it exists
The team produces a heterogeneous portfolio of artifacts — runnable apps, CLI tools, libraries, platforms, reference architectures, design documents, prompts, AI agents, templates — and that portfolio is currently invisible to the rest of the organization. AppMarket exists to make the team's work **findable, understandable, and reusable** by internal stakeholders.

### Audience
Internal organizational stakeholders:
- Other development teams (looking for tools, libraries, or patterns to reuse)
- Architects (looking for reference architectures and design decisions)
- Product managers (assessing what is available and where it sits in its lifecycle)
- Executives (understanding what the team has built and delivered)

### Primary goals — in priority order
1. **Showcase** — make the team's portfolio visible and attractive (marketing-grade item pages, hero images, screenshots, status badges).
2. **Discoverability** — searchable, filterable, categorized; faceted browsing by type / status / owner / tags.
3. **Onboarding** — each entry explains *what it is*, *who it's for*, *how to get it*, *how to use it*, and *its lifecycle status* (experimental / beta / production / deprecated).
4. **Lifecycle** — submit, review, publish, version, deprecate.

Secondary goals: ratings/feedback, usage analytics, ownership/contact info, link-out to source repos and docs.

### Critical requirements (non-negotiable)
- **Must support non-code artifacts** (architectures, design documents, prompts). Any solution that forces a service- or package-shaped data model is disqualified.
- **Self-host preferred**; commercial SaaS only if dramatically better for the use case.
- **TypeScript stack** (Node.js, Next.js, React) — aligns with the team's existing coding platform.
- **Azure-native hosting** (Entra ID SSO, Azure Blob, Azure Web Apps, Azure Database for PostgreSQL).

### What it is explicitly NOT
- Not an Internal Developer Portal (Backstage / Port / Cortex / OpsLevel). Those are service-ops tools; AppMarket is a marketing/discovery surface.
- Not a package registry (Artifactory / Nexus / npm). Those handle distribution; AppMarket links *out* to them.
- Not a commercial marketplace (Sharetribe / Mirakl). No transactions, payments, or vendor onboarding.
- Not a wiki (Confluence / Notion). Faceted catalog, lifecycle, and showcase polish matter.

### Current technical direction (subject to refinement)
Per the investigation at `docs/reference/investigation-application-marketplace-approach.md`:
- **Primary recommendation:** Next.js 15 (App Router) + Payload CMS v3, PostgreSQL on Azure, Auth.js v5 with the `microsoft-entra-id` provider, Azure Blob for media, Meilisearch (Phase 2) for faceted search.
- **Runner-up:** Astro Starlight + Git-driven Markdown front-matter (Phase-1-only path, forward-portable to Payload).
- Phased rollout: **MVP (2–4 weeks)** → **Enhancement (1–2 months)** → **Maturity (3+ months)**.

### Source documents to consult first
- `docs/reference/investigation-application-marketplace-approach.md` — the comparative landscape & recommendation (also mirrored as `.html`; **keep both in sync**).
- `docs/design/project-design.md` — the evolving design (to be created as the project progresses).
- `docs/design/project-functions.MD` — functional requirements and feature descriptions (to be created as the project progresses).

### Alignment check for any future session
Before making any architecture, dependency, or scope decision, verify it against:
1. Does it serve the **showcase** primary goal, or has it drifted toward IDP/registry/wiki territory?
2. Does it preserve support for **non-code artifacts**?
3. Is it consistent with the **TypeScript + Azure + self-host** stack constraints?
4. Does it respect the **phased rollout** (no Phase-3 features in Phase 1)?

If a proposed change conflicts with any of the above, surface it explicitly to the user before proceeding.

</project-purpose>

<structure-and-conventions>
## Structure & Conventions

- Every time you want to create a test script, you must create it in the test_scripts folder. If the folder doesn't exist, you must make it.

- All the plans must be kept under the docs/design folder inside the project's folder in separate files: Each plan file must be named according to the following pattern: plan-xxx-<indicative description>.md

- The complete project design must be maintained inside a file named docs/design/project-design.md under the project's folder. The file must be updated with each new design or design change.

- All the reference material used for the project must be collected and kept under the docs/reference folder.
- All the functional requirements and all the feature descriptions must be registered in the /docs/design/project-functions.MD document under the project's folder.

<configuration-guide>
- If the user ask you to create a configuration guide, you must create it under the docs/design folder, name it configuration-guide.md and be sure to explain the following:
  - if multiple configuration options exist (like config file, env variables, cli params, etc) you must explain the options and what is the priority of each one.
  - Which is the purpose and the use of each configuration variable
  - How the user can obtain such a configuration variable
  - What is the recomented approach of storing or managing this configuration variable
  - Which options exist for the variable and what each option means for the project
  - If there are any default value for the parameter you must present it.
  - For configuration parameters that expire (e.g., PAT keys, tokens), I want you to propose to the user adding a parameter to capture the parameter's expiration date, so the app or service can proactively warn users to renew.
</configuration-guide>

- Every time you create a prompt working in a project, the prompt must be placed inside a dedicated folder named prompts. If the folder doesn't exists you must create it. The prompt file name must have an sequential number prefix and must be representative to the prompt use and purpose.

- You must maintain a document at the root level of the project, named "Issues - Pending Items.md," where you must register any issue, pending item, inconsistency, or discrepancy you detect. Every time you fix a defect or an issue, you must check this file to see if there is an item to remove.
- The "Issues - Pending Items.md" content must be organized with the pending items on top and the completed items after. From the pending items the most critical and important must be first followed by the rest.

- When I ask you to create tools in the context of a project everything must be in Typescript.

- **Tool creation is MANDATORY via `/tool-conventions scaffold <tool-name>`.** Do NOT scaffold a tool's documentation file or its `~/.tool-agents/<tool-name>/` configuration folder by hand under any circumstances. Always invoke the slash command, which dispatches the `tool-doc-config-architect` subagent (`~/.claude/agents/tool-doc-config-architect.md`). The subagent owns the full specification — the documentation file format (the `<toolName>` XML block under `docs/tools/<tool-name>.md`), the configuration folder structure and modes (`~/.tool-agents/<tool-name>/` at `0700`, `.env` at `0600`), the four-tier env-var resolution chain (shell env → `~/.tool-agents/<name>/.env` → local `.env` → CLI flags, lowest to highest priority), the vendor-canonical LLM provider env-var names (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `AZURE_OPENAI_*`, `AZURE_AI_INFERENCE_*`, `OLLAMA_HOST`, `LITELLM_*`), and the required set of eight standard LLM providers every LLM-enabled tool must support out of the box. To inspect the full specification, read the subagent prompt directly. For existing tools, run `/tool-conventions audit <tool-name>` to verify conformance against the same specification.

- The project's CLAUDE.md file must NOT contain the full tool documentation. Instead, it must contain a "Tools" section with a concise reference entry for each tool that includes:
  - The tool's name
  - A high-level description of what the tool is capable of (one or two sentences)
  - The relative path to the tool's dedicated documentation file (e.g. `docs/tools/<tool-name>.md`) so that Claude can retrieve the full documentation any time it is needed.

  The slash command produces the recommended entry text after each scaffold for the user to review and apply.

- Every time I ask you to do something that requires the creation of a code script, I want you to examine the tools already implemented in the scope of the project (by consulting the "Tools" section of the project's CLAUDE.md and the corresponding documentation files under `docs/tools/`) to detect if the code you plan to write fits to the scope of an existing tool.
- If so, I want you to implement the code as an extension of the tool, otherwise I want you to build a generic and abstract version of the code as a tool, which will be part of the toolset of the project.
- Our goal is, while the project progressing, to develop the tools needed to test, evaluate, generate data, collect information, etc and reuse them in a consistent manner.
- All these tools must be referenced inside the project's CLAUDE.md (with their dedicated documentation files under `docs/tools/`) to allow their consistent reuse.

- When I ask you to locate code, I need to give me the folder, the file name, the class, and the line number together with the code extract.
- Don't perform any version control operation unless I explicitly request it.

- When you design databases you must align with the following table naming conventions:
  - Table names must be singular e.g. the table that keeps customers' data must be called "Customer"
  - Tables that are used to express references from one entity to another can by plural if the first entity is linked to many other entities.
  - So we have "Customer" and "Transaction" tables, we have CustomerTransactions.

- You must never create fallback solutions for configuration settings. In every case a configuration setting is not provided you must raise the appropriate exception. You must never substitute the missing config value with a default or a fallback value.
- If I ask you to make an exception to the configuration setting rule, you must write this exception in the projects memory file, before you implement it.

- Every time you are asked to solve an issue, you must resolve it AND thoroughly document both the issue and the solution.

<dependency-vetting>
- Before adding ANY new runtime dependency to a project (`package.json`, `pyproject.toml`, `go.mod`, etc.), you MUST verify the version you are about to pin is free of known security advisories. Apply this rule especially to:
  - **Browser/embedded-engine packages:** `electron`, `puppeteer`, `playwright`, `chromium`, `webview2` — they ship with full browser engines and accumulate CVEs fast.
  - **Test/build toolchains:** `vitest`, `vite`, `esbuild`, `webpack`, `rollup`, `parcel` — frequent dev-server-RCE advisories with transitive impact.
  - **Network/proxy libraries:** `node-http-proxy`, `http-proxy-3`, `proxy-chain`, `axios`, `node-fetch`, `request`, `got`, `undici`.
  - **Cryptography / auth libraries:** `jsonwebtoken`, `jose`, `bcrypt`, `node-forge`, `crypto-js`.

- Vetting procedure (run BEFORE writing the dependency into the manifest):
  1. Identify the latest stable major version available on the registry (e.g. `npm view <pkg> versions --json | tail -10` or `pnpm info <pkg> versions --json`).
  2. Check the package's security advisory page (GitHub Advisory Database, npmjs.com vulnerability tab, or `npm audit --package <pkg>@<version> --json`) for the candidate version.
  3. If the candidate version has unfixed advisories at HIGH severity or above, bump to the next non-vulnerable major (or, if no such version exists, surface the trade-off to the user via AskUserQuestion before proceeding).
  4. Pin to a caret range against the verified clean version (e.g. `"electron": "^39.8.5"`, not `"electron": "^38"`).
  5. Record the vetted-on date in a one-line comment in `Issues - Pending Items.md` under a "Dependency vetting log" section so future audits can date the decision.

- For ESPECIALLY fast-moving packages (`electron`, `vite`, `vitest`, `esbuild`), ALWAYS pull the latest stable major even when a reference implementation uses an older one. The reference's version is informational, not authoritative — verify it is still on a supported branch before adopting it verbatim.

- After installing, ALWAYS run the project's audit command (`pnpm audit`, `npm audit`, `pip-audit`, `cargo audit`, `go list -m -u -json all | nancy sleuth`, etc.) and confirm the advisory count is zero before marking the scaffolding step complete. Treat any HIGH-or-above advisory as a blocker; surface it before continuing.

- When a transitive dependency carries an advisory that the direct dependency has not yet fixed (e.g. `vitest@1` pulling `vite@5` with a CVE), use the package manager's override mechanism (`pnpm.overrides`, `npm overrides`, `yarn resolutions`, `cargo [patch]`) to force the fixed transitive version, AND document the override in `Issues - Pending Items.md` with its expiry condition (i.e. "remove this override once direct-dep X reaches version Y").
</dependency-vetting>

</structure-and-conventions>
