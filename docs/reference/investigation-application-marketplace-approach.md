# Investigation: Internal Application Marketplace — Approach & Landscape

> **📌 Sync Notice — Companion HTML file**
> This document is mirrored as `investigation-application-marketplace-approach.html` in the same folder.
> **Whenever this Markdown file is updated, the HTML companion MUST be regenerated to stay in sync.**

## 1. Executive Summary

The team needs an **internal Application Marketplace** that *advertises and helps colleagues discover* a heterogeneous portfolio of artifacts — runnable apps, CLI tools, libraries, reference architectures, design documents, prompts, AI agents, etc. The dominant tone is **product catalog / showcase**, not package registry, and not service-ops portal.

We surveyed seven solution archetypes against ten weighted criteria. The two categories that genuinely fit a *showcase* use case for *heterogeneous, partly non-code* artifacts are:

1. **A custom Next.js + Headless-CMS build (Payload CMS)** — full-stack TypeScript, native to the team's tooling, can model any artifact type, hosts naturally on Azure with Entra ID SSO, and gives you the polished marketing-style item pages that IDPs sacrifice for ops density.
2. **A static showcase site driven by Markdown front-matter (Astro Starlight or Docusaurus)** — extremely cheap to bootstrap, content lives in Git next to the artifacts themselves, but plateaus quickly on submission workflow, ratings, and analytics.

**Primary recommendation: a Next.js + Payload CMS application**, deployed to Azure Web Apps, authenticated through Entra ID, with Meilisearch for faceted search and Azure Blob for media. **Runner-up: Astro Starlight + Git-based submissions** as a credible Phase-1-only path for teams that want to defer all backend work.

We explicitly recommend **against** adopting Backstage / Port / Cortex / OpsLevel for this purpose — they are excellent IDPs but they optimize for service health and ownership, not for the marketing-grade "look at what we built" portal the request describes, and they impose a service-shaped data model that fights non-code artifacts.

---

## 2. Use-Case Framing — What "Marketplace" Means Here

The word *marketplace* is overloaded. Three distinct flavors exist, and conflating them is the most common reason internal portals fail:

| Flavor | Core verb | Examples | What it optimizes |
|---|---|---|---|
| **Package registry** | *Install* | npm, Artifactory, GitHub Packages | Distribution, versioning, dependency resolution |
| **Internal Developer Portal (IDP) / Service catalog** | *Operate* | Backstage, Port, Cortex, OpsLevel | Ownership, on-call, scorecards, golden paths |
| **Product showcase / catalog** | *Discover & evaluate* | VS Code Marketplace, JetBrains Plugin Repo, Obsidian Plugins, app stores | Browsing, evaluation, marketing, lifecycle status |

The requested system is a **showcase**: the audience (other dev teams, architects, PMs, executives) needs to *find* and *understand*, not to *install programmatically* or *page the on-call engineer*. That framing matters because:

- IDPs assume every entity has an owner, runtime, repo, and SLA. A reference architecture PDF has none of those.
- Package registries assume the artifact is downloadable, versioned, and dependency-resolvable. A design doc is none of those.
- Showcases assume rich hero pages, screenshots/video, status badges, faceted browsing, and a curation workflow. Neither IDPs nor registries do this well out of the box.

This investigation therefore weights *showcase-shaped* requirements above ops-shaped ones.

---

## 3. Landscape Survey

### 3.1 Internal Developer Portals (IDPs)

| Tool | Type | Notes |
|---|---|---|
| **Backstage** (CNCF, open source) | Self-hosted framework | Dominant OSS IDP, ~89% market share among IDP frameworks, used by 3,400+ orgs. Software Catalog, Software Templates, TechDocs, Search. Highly extensible plugin system. |
| **Spotify Portal for Backstage** | Commercial managed Backstage | No-code plugin installer, premium plugins (Soundcheck, AI Knowledge Assistant). Sales-quoted pricing. |
| **Port** | SaaS | ~$30+/user/month. Less opinionated data model than Cortex. Implementation typically 3–6 months. |
| **Cortex** | SaaS | $65–$69/user/month. Scorecards, Bronze/Silver/Gold maturity gamification. Semi-rigid data model. |
| **OpsLevel** | SaaS | From $39/user/month. Heritage in service maturity. Check system gates CI/CD. Per-service pricing can balloon. |
| **Roadie** | SaaS-managed Backstage | Hosted Backstage with curated plugin set. Cheaper than direct competitors at small scale. |
| **Configure8** | SaaS | Smaller player, similar shape. |

**Fit verdict.** Strong for service ownership; **weak for showcase**. The Backstage `Component` / `API` / `Resource` / `System` / `Domain` kinds force you to either shoehorn a "design document" into a fake `Component` (with ugly empty tabs for CI, deployments, on-call, etc.) or extend the catalog with custom kinds — which according to Roadie ([Roadie blog: Kinds and Types](https://roadie.io/blog/kinds-and-types-in-backstage/)) "can lead to its own set of problems" (duplicate types breaking search, cognitive load, governance overhead).

Spotify's own VP of Engineering has publicly acknowledged that Backstage adoption stalls below 10% in many organizations because the catalog provides limited value to non-developer stakeholders ([Port: ROI of Backstage](https://www.port.io/blog/roi-spotify-backstage-internal-developer-portal)) — exactly the executive / PM audience this request highlights.

The Backstage **build cost** is also a serious factor: industry analysis estimates **~$1.05M first-year investment and $950K/year ongoing** for a 300-developer org running a self-hosted Backstage with 4 FTE engineers ([Roadie: Backstage Ultimate Guide](https://roadie.io/backstage-spotify/)).

### 3.2 Package / Artifact Registries

| Tool | Notes |
|---|---|
| **JFrog Artifactory** | Universal binary repo; supports many package formats. Premium. |
| **GitHub Packages** | Tight GitHub integration; limited to standard package types. |
| **Sonatype Nexus** | Mature, free OSS edition. |
| **Verdaccio** | Lightweight private npm registry. |
| **Azure Artifacts** | Native Azure DevOps, integrates with Entra ID. |

**Fit verdict.** Solves *distribution*, **not advertising**. They have no concept of screenshots, descriptions for non-developer readers, status badges, or curation. They are complements to a marketplace, not substitutes — i.e., a marketplace entry might *link out* to Artifactory for the binary, but Artifactory cannot be the marketplace.

### 3.3 API Catalogs / Dev Portals

| Tool | Notes |
|---|---|
| **Postman Private Workspaces** | Strong API documentation and try-it-now playgrounds. |
| **RapidAPI Hub** | Public API marketplace; private deployments exist. |
| **Apigee Dev Portal** | GCP-aligned; heavy. |
| **Kong Dev Portal** | Tied to Kong gateway. |
| **Readme.com / Stoplight** | API docs + interactive consoles. |

**Fit verdict.** Excellent for the subset of artifacts that are APIs; **useless** for CLI tools, libraries, design docs, or architectures. A marketplace can *embed* a Stoplight or Readme page for API-typed entries, but cannot rest on one.

### 3.4 App Store / Marketplace SaaS / Templates

| Tool | Notes |
|---|---|
| **Sharetribe** | Source-available (Community Public License). Ruby on Rails + React. $79–$239/mo SaaS tier. Built for e-commerce P2P/B2C marketplaces with payments, listings, transactions, reviews. |
| **CS-Cart Multi-Vendor** | Commercial PHP marketplace platform. |
| **Yclas** | Classified-ads SaaS. |
| **Magento / Mirakl** | Heavy commerce-grade. |

**Fit verdict.** These platforms are built for **commercial transactions** (cart, payments, escrow, taxes, vendor onboarding agreements). For an internal non-commercial showcase, ~80% of their surface area is dead weight, and the catalog/profile pages are not as flexible as a custom CMS. Sharetribe's self-hosted path also requires Ruby on Rails — incompatible with the team's TypeScript preference. ([Sharetribe alternatives & path comparison](https://www.sharetribe.com/alternatives/))

### 3.5 Plugin / Extension Marketplaces (as design patterns)

| Marketplace | Patterns worth borrowing |
|---|---|
| **VS Code Marketplace** | Permissive submission; rich hero pages with hero image, screenshots, embedded README, version history, install counts, ratings |
| **JetBrains Plugin Repo** | **Curated, manually-reviewed model.** Strict approval guidelines (naming, screenshot quality, logos, descriptions). Plugin signing. Release channels (stable/EAP/beta). Gradle-based CI/CD publish workflow. ([JetBrains Approval Guidelines](https://plugins.jetbrains.com/docs/marketplace/jetbrains-marketplace-approval-guidelines.html)) |
| **Obsidian Community Plugins** | Pure GitHub-PR-driven submission; community manifest in a Git repo |
| **Home Assistant Add-ons** | YAML manifest + container; curated official vs. community channels |
| **Chrome Web Store** | Heavy review, screenshots/promo images mandatory, category taxonomy |

**Common patterns to adopt:**
1. **Manifest file** in the artifact's own repo (`marketplace.yaml` or front-matter) describing the item — the artifact stays the source of truth, the marketplace pulls.
2. **Release channels** (e.g., `experimental` / `beta` / `production` / `deprecated`) mapped to lifecycle status badges.
3. **Mandatory screenshots/hero image** before approval — visual marketing matters.
4. **Light curation gate** (PR review or admin approval) to keep quality up without blocking authors.
5. **Versioning displayed prominently** with full changelog.
6. **Category taxonomy** with required category + free-form tags.

### 3.6 Showcase / Portfolio CMS

#### 3.6.1 Static-site generators with Markdown front-matter

| Tool | Stack | Notes |
|---|---|---|
| **Docusaurus** | React (Meta) | Mature, versioning by folder, huge plugin ecosystem. Tied to Infima CSS — hard to integrate Tailwind. ([Distr: switched from Docusaurus to Starlight](https://distr.sh/blog/distr-docs/)) |
| **Astro Starlight** | Astro | 25% of JS devs use Astro per State of JS. Perfect Lighthouse scores, minimal JS, Tailwind via one-line CLI. No built-in versioning. Used by docs.astro.build, Cloudflare, Arcjet, Tinybird. |
| **Nextra** | Next.js | Tight Next.js integration, fully customizable as a Next app. Arcjet called it "too inflexible to customize" but that's relative — its strength is being a Next.js app. |
| **MkDocs Material** | Python | Excellent for pure docs; weaker for catalog-shaped pages. |
| **Fumadocs** | Next.js | Newer, modern, less mature than Nextra. |

**Fit verdict.** Excellent for **Phase 1**. Each marketplace entry becomes a Markdown file with rich front-matter (title, type, status, owner, tags, screenshots, links). Faceted browsing requires custom React/Astro components but is straightforward (~1 week of work). Limitations appear at Phase 2: ratings, submission workflows, and analytics require a separate backend; you essentially evolve into option 3.6.2.

#### 3.6.2 Headless CMS + custom frontend

| CMS | Self-hostable? | Stack | Notes |
|---|---|---|---|
| **Strapi v5** | Yes | Node.js / TS | ~70K stars, biggest community, largest plugin marketplace. Advanced workflow/RBAC features are **paid**. Per-seat licensing for essential plugins is a hidden cost. ([Strapi vs alternatives 2026](https://elmapicms.com/blog/payload-strapi-directus-which-one-2026)) |
| **Payload CMS v3** | Yes | TypeScript / Next.js | TypeScript-first, code-defined schemas, "app + CMS in one repo." MIT license. Granular field-level permissions. Tight Next.js native integration (literally runs *inside* a Next.js app). Best fit for the team's stack. |
| **Directus** | Yes | Node.js (DB-first) | Wraps an existing SQL DB. Best when SQL is already source of truth. 500+ extensions. Editorial polish weaker than Payload/Sanity. |
| **Sanity** | **No** (cloud-only backend) | TS Studio + GROQ | Studio is OSS but the database/API is SaaS. **Disqualifies for self-host requirement.** $15/seat/mo Growth tier. |
| **Contentful** | No | SaaS | Commercial, expensive at scale. |

**Fit verdict.** Headless CMS gives you the *non-code-artifact friendly* schema (anything you can model as a content type works) plus a built-in admin UI for editorial review, while the frontend stays bespoke for marketing-grade item pages. **Payload CMS is the natural choice for a TypeScript / Next.js team.**

### 3.7 Wiki / Knowledge-Base Hybrids

| Tool | Notes |
|---|---|
| **Confluence** | Ubiquitous in enterprises, but search is poor and structured catalog is weak. |
| **Notion** | Excellent UX, weak self-host, exfiltration concerns for some orgs. |
| **Outline** | OSS, MIT, Slack-friendly. Wiki-shaped, not catalog-shaped. |
| **BookStack** | OSS, simple wiki. |

**Fit verdict.** Acceptable as a *zero-effort* fallback (just make a Confluence space). Fails on faceted search, structured catalog, ratings, lifecycle states, and any "advertising" polish. Use only if the appetite for a real build is zero.

### 3.8 DIY Custom Build (Next.js / Remix / Nuxt + DB + Search)

| Component | Candidate |
|---|---|
| **Framework** | Next.js 15 (App Router) — team stack, deploys natively on Azure Web Apps |
| **DB** | PostgreSQL (Azure Database for PostgreSQL Flexible Server) |
| **Auth** | Auth.js v5 with `microsoft-entra-id` provider ([Auth.js Entra docs](https://authjs.dev/getting-started/providers/microsoft-entra-id)) |
| **Search** | Meilisearch (MIT, simpler ergonomics, ~512MB RAM) or Typesense (GPLv3, in-memory, faster) ([Meilisearch vs Typesense 2026](https://ossalt.com/blog/meilisearch-vs-typesense-vs-elasticsearch-search-2026)) |
| **Storage** | Azure Blob Storage for screenshots / videos / PDFs |
| **CMS layer** | Payload CMS embedded in the same Next.js app (or omitted, with hand-rolled forms) |

This is essentially a controlled superset of options 3.6.1 and 3.6.2.

---

## 4. Comparison Matrix

Legend: **++** strong fit · **+** acceptable · **~** neutral / partial · **-** weak · **--** poor fit · **n/a** not applicable

| Criterion | Backstage (OSS) | Cortex / Port / OpsLevel | Artifactory / Nexus | Postman / Stoplight | Sharetribe (OSS) | VS-Code-style custom | Astro Starlight (Git-driven) | Docusaurus | **Payload + Next.js** | Notion / Confluence |
|---|---|---|---|---|---|---|---|---|---|---|
| Heterogeneous artifact types | - | - | -- | -- | + | ++ | ++ | ++ | **++** | + |
| Showcase / advertising quality | - | ~ | -- | + | + | ++ | + | + | **++** | -- |
| Faceted search & filters | + | ++ | ~ | + | + | requires build | requires build | + | **++ (via Meilisearch)** | - |
| Submission / curation workflow | ++ (PR-driven YAML) | ++ | + (uploads) | + | + | requires build | ++ (Git PR) | + (Git PR) | **++ (admin UI + Git option)** | ~ |
| Self-host / on-prem | ++ | -- (SaaS only) | ++ | mixed | ++ | ++ | ++ | ++ | **++** | mixed |
| Open source / cost <200 users | Free (heavy ops cost) | $30–$69/user/mo = $6K–$14K/mo | Free OSS / paid | Mixed | Free OSS | Free OSS | Free OSS | Free OSS | **Free OSS (MIT)** | Free–paid |
| Extensibility (custom fields, plugins) | ++ | + | - | + | + | ++ | + | + | **++** | - |
| Deploy & maintain effort | High | Low (SaaS) | Medium | Low | Medium | Medium | **Very low** | Low | **Medium** | Very low |
| GitHub / Azure DevOps / Entra ID integration | ++ | ++ | + | + | ~ | as-built | as-built | as-built | **++ (Auth.js Entra provider)** | + |
| Suitability for non-code artifacts | -- | -- | -- | -- | + | ++ | ++ | ++ | **++** | + |
| TypeScript-stack alignment | + (TS but heavy) | n/a | n/a | n/a | - (Ruby) | ++ | + (Astro) | + (React) | **++** | n/a |
| Long-term viability | ++ | ++ | ++ | ++ | + | depends on team | ++ | ++ | **++** | ++ |

The matrix shows **Payload + Next.js** leading on showcase-shaped criteria and tying on operational criteria. **Astro Starlight** is the lightest credible alternative and the strongest *Phase-1-only* option. Backstage/IDPs lead on ops criteria the request *did not ask for*.

---

## 5. Finalists Deep-Dive

### 5.1 Finalist A — Custom Next.js + Payload CMS (recommended)

#### User-facing experience sketch

- **Homepage**: Hero banner ("What our team has built"); curated "Featured this month"; "Recently published"; category tiles (Apps, CLI Tools, Libraries, Architectures, Design Docs, Prompts, Agents); top-tags cloud; search box.
- **Browse / search page**: Faceted left rail (Type, Status, Owner team, Tags, Year). Card grid: hero image, title, one-line pitch, status badge, owner team. Sort by Popular / Recent / Alphabetical.
- **Item page**: Hero image or embedded video. Title + one-line pitch. Status badge (Experimental / Beta / Production / Deprecated). Sidebar: Owner team, Contact, Repository link, Docs link, Version, License. Main body: long-form Markdown (rendered from artifact's own README or curated). "How to use" code blocks. Screenshots gallery. Related items. Ratings (thumbs up + comment thread). "Edit on GitHub" link.
- **Submit flow**: SSO sign-in → "Submit artifact" form (or "Connect a repo with `marketplace.yaml`") → admin review queue → published. Self-service edits to your own team's entries.
- **Admin**: Payload admin UI for editorial review, status changes, featured items, taxonomy management.

#### Data model sketch

A single `Artifact` collection with a discriminator field. Suggested fields:

| Field | Type | Notes |
|---|---|---|
| `slug` | string (unique) | URL identifier |
| `title` | string | |
| `pitch` | string (≤140 chars) | One-line elevator pitch |
| `type` | enum | `app` / `cli-tool` / `library` / `template` / `architecture` / `design-doc` / `prompt` / `agent` / `platform` |
| `status` | enum | `experimental` / `beta` / `production` / `deprecated` |
| `ownerTeam` | relation → `Team` | |
| `contacts` | array of `User` refs | |
| `tags` | array of strings | Free-form, faceted |
| `categories` | array of relation → `Category` | Curated taxonomy |
| `description` | rich text / Markdown | |
| `usageInstructions` | rich text / Markdown | |
| `heroImage` | media (Azure Blob) | |
| `screenshots` | array of media | |
| `video` | media or URL | Optional |
| `repositoryUrl` | URL | |
| `documentationUrl` | URL | |
| `liveDemoUrl` | URL | Optional |
| `downloadUrl` | URL or media | Optional (registry link or attached doc) |
| `version` | string | Latest version |
| `versionHistory` | array of `{version, date, changeNotes}` | |
| `license` | string | |
| `dependencies` | array of relation → `Artifact` | Cross-link related items |
| `ratings` | virtual / aggregate | |
| `analytics` | virtual / aggregate | Views, link clicks |
| `publishedAt` | date | |
| `deprecatedAt` | date (nullable) | |

Auxiliary collections: `Team`, `User`, `Category`, `Rating`, `Comment`, `SubmissionRequest` (review queue).

#### Effort & cost

- **Phase 1 setup**: ~2–4 weeks for one engineer (scaffold Next.js + Payload, Entra ID auth, basic schema, browse + item pages, admin UI, seed ~10 items).
- **Phase 2 enhancements**: ~4–8 weeks (Meilisearch integration, ratings, analytics dashboard, GitHub-driven `marketplace.yaml` sync, lifecycle transitions).
- **Ongoing**: ~0.25 FTE for content curation + minor feature work.
- **Hosting cost (Azure, ~200 users)**: Web App B2/S1 (~$55/mo) + PostgreSQL Flexible Server B1ms (~$30/mo) + Blob Storage (~$5/mo) + Meilisearch on App Service B1 (~$55/mo) ≈ **$150/mo**. Materially lower than any commercial IDP at this seat count.

#### Risks / gotchas

- **Payload v3 is Next.js-native but young.** Major versions still moving fast. Pin carefully and read release notes before upgrades.
- **Content quality is the real bottleneck.** Tooling cannot force engineers to write good descriptions or take good screenshots. A clear submission template + curation gate is mandatory.
- **Faceted search at scale**: Meilisearch is single-node only — fine for <1M docs, watch if you ingest external feeds.
- **Lock-in to a custom build** — bus factor. Mitigate with thorough README, ADRs, and conventional Next.js patterns rather than exotic ones.

### 5.2 Finalist B — Astro Starlight + Git-driven submissions (runner-up)

#### User-facing experience sketch

- Each artifact is a Markdown file in a Git repo, with rich front-matter (`type`, `status`, `tags`, `ownerTeam`, screenshots paths, links).
- A custom Astro `/browse` page renders a faceted grid using client-side filtering (Pagefind for search, or build-time JSON index).
- Item pages render the Markdown plus a sidebar built from front-matter.
- Submissions are PRs to the marketplace repo. CI validates front-matter against a JSON schema.
- Status transitions (Experimental → Beta → Production) are PR edits.

#### Data model

Front-matter schema mirrors §5.1 but lives as YAML at the top of each `.mdx`. Validated by a `zod` schema in build pipeline.

#### Effort & cost

- **Phase 1**: ~1–2 weeks (Starlight scaffold, custom browse page, schema validation, Azure Static Web Apps deploy).
- **Phase 2**: Ratings / analytics / submission UI require building or wiring third-party widgets (e.g., Giscus for comments, Plausible for analytics, Algolia for search). At that point you're well on the way to reinventing 5.1.
- **Hosting cost**: Azure Static Web Apps Free tier likely sufficient. ~$0–$10/mo.

#### Risks / gotchas

- **Submission friction**: Non-developers (PMs, executives) cannot easily submit or edit an entry — PR is the only way.
- **No admin UI** for moderation or featured-content rotation without rebuilds.
- **Plateau**: Ratings, analytics, dynamic submission forms force a backend eventually.
- **Versioning**: Not built-in to Starlight; tractable but requires manual structure.

### 5.3 Finalist C — Self-hosted Backstage with custom kinds

#### Sketch

Extend the Backstage software catalog with custom kinds (`Architecture`, `DesignDoc`, `Prompt`, `Agent`) and use TechDocs for long-form. Build a custom marketplace landing-page plugin on top. Authenticate via Entra ID provider.

#### Effort

- **Phase 1**: 4–8 weeks to stand up Backstage, custom auth, custom kinds, custom landing page. Substantially more than 5.1.
- **Ongoing**: Backstage release cadence is fast; expect ~1 day/week to keep up.

#### Risks

- **Wrong tool for the job**: Backstage's UI ergonomics are service-catalog-shaped (tabs for CI, deployments, on-call) and look empty/confusing on design docs. Customizing them away erases most of what Backstage gives you for free.
- **High maintenance** ([Roadie estimates ~$300K–$1M/yr for an internal team](https://roadie.io/backstage-spotify/)). Outsized cost for showcase-shaped value.
- **Adoption risk**: Spotify itself reports <10% adoption stalls externally — exactly because non-engineers find it inscrutable.

Included as a finalist only because it is the most-cited "default" answer and we want to explicitly call out why we *don't* recommend it.

---

## 6. Recommendation

### Primary: Next.js + Payload CMS, Azure-native (Finalist A)

**Why this over the alternatives**

1. **It is the only candidate that is showcase-shaped first.** Every IDP and registry forces a service- or package-shaped data model that wars against design docs, prompts, and architectures.
2. **It is native to the team's stack.** TypeScript end-to-end, Next.js as the runtime, Payload as the headless CMS — same tooling the team already uses on the coding platform.
3. **It is genuinely self-hostable on Azure** with first-class Entra ID SSO via Auth.js, Azure Blob for media, Azure Database for PostgreSQL, and Azure Web Apps for runtime — all infrastructure the team is already operating.
4. **The Phase-1 cost is bounded** (2–4 weeks, ~$150/mo hosting) and the ceiling is high (you can absorb ratings, analytics, search, lifecycle without re-platforming).
5. **It does not lock you into a vendor's data model.** Payload's schema is yours; the artifact taxonomy is yours; the UI is yours.
6. **It does not pay for capabilities you don't need.** Cortex at $65–$69/user/month for 200 users is ~$13K/month — for ops features that aren't the goal.

**Conditions under which this recommendation would change**

- If the team has zero appetite for owning a custom Next.js app → drop to Finalist B (Astro Starlight, Git-driven). Defer ratings/analytics indefinitely.
- If the *primary* goal silently shifts from "advertise" to "track service ownership, SLOs, and golden paths" → reconsider Backstage or a managed IDP. The two goals are different enough that one app cannot do both well.
- If the org standardizes on Confluence and adoption inertia is overwhelming → use a Confluence space with a structured template as Phase 0, then plan a migration.

### Runner-up: Astro Starlight with Git-driven submissions (Finalist B)

Choose this if the team wants a **fast win in <2 weeks** and is comfortable accepting that ratings, analytics, and self-service editing for non-developers will need a separate backend later. It's an excellent Phase-1-only deployment and the content is forward-portable (Markdown front-matter trivially imports into Payload later).

### Explicitly not recommended

- **Backstage / Port / Cortex / OpsLevel** — wrong shape for the use case; the catalog model fights non-code artifacts; the cost/effort ratio is poor for a showcase.
- **Sharetribe / CS-Cart / Mirakl** — built for commercial transactions; ~80% of surface area is dead weight; Sharetribe is also Ruby on Rails which fights the TypeScript preference.
- **Sanity** — fails the self-host requirement (cloud-only backend).
- **Confluence / Notion as the primary surface** — fails on faceted search, structured catalog, and showcase polish.

---

## 7. Phased Rollout Sketch

### Phase 1 — MVP (2–4 weeks)

**Goal:** A working marketplace with ~10–20 seeded artifacts that the team can demo to stakeholders.

- Scaffold Next.js 15 (App Router) + Payload v3 in one repo
- Entra ID SSO via Auth.js v5 (`microsoft-entra-id` provider)
- PostgreSQL on Azure (Payload data store)
- Azure Blob for media uploads
- Schema: `Artifact`, `Team`, `Category`, `User` (per §5.1 data model)
- Browse page with basic filters (type, status, tag) and full-text search via Postgres `tsvector` (defer Meilisearch)
- Item page with hero/screenshots/Markdown body/sidebar
- Submission via Payload admin UI for trusted authors
- Deploy to Azure Web Apps (App Service B2 + Postgres Flexible B1ms)
- Seed with 10–20 real artifacts from the team's portfolio

**Exit criteria:** Stakeholders can browse, search, and read 10+ entries; authors can submit via the admin UI; SSO works.

### Phase 2 — Enhancement (1–2 months)

**Goal:** A real showcase, not just a demo.

- Swap full-text search for **Meilisearch** (faceted, typo-tolerant, fast). Deploy as a second App Service container.
- **Ratings** (thumbs-up + optional comment), comment moderation queue
- **Analytics** (views per artifact, link clicks; surface to owners)
- **`marketplace.yaml` ingestion**: a GitHub Action in each artifact's repo pushes/updates an entry via a Payload API token, so the artifact owns its metadata.
- **Lifecycle workflow**: status transitions (Experimental → Beta → Production → Deprecated) require a comment; deprecated items get a banner and move to a separate "Archive" section.
- **Submission self-service**: non-Payload-admin authors get a curated form (Next.js page) that creates a draft `Artifact` for admin approval.
- **Featured / Editor's Pick** rotation, manually curated.

**Exit criteria:** Authors can self-publish from their repos; visitors get a polished, search-driven experience; deprecations are visible.

### Phase 3 — Maturity (3+ months, opportunistic)

- **Governance**: scheduled reviews of stale entries (>12 months without an update), auto-flag for owner attention
- **Automation**: badges (status, last-updated, license) auto-rendered from `marketplace.yaml`; broken-link checker
- **Cross-linking**: dependency graph between artifacts; "what uses this library"
- **RSS / digest emails**: weekly digest of new/updated artifacts to subscribers
- **API**: read-only public REST/GraphQL feed so other internal tools can consume the catalog
- **Multi-channel publishing**: optionally surface the catalog inside the company's existing Confluence/Teams via embeds
- **Advanced metrics**: time-to-first-use, repeat-visit rate, executive dashboard

---

## 8. Open Questions / Decisions Required Before Committing

1. **Who curates?** Is there a dedicated curator role (or rotating duty), or does each team self-publish with minimal gate? — Drives whether the submission workflow needs heavy admin tooling or stays light.
2. **What's the relationship to existing systems?** Are there already a Confluence space, a Backstage instance, or an Azure DevOps wiki holding this content? — Drives whether Phase 1 needs an import pipeline.
3. **Single-tenant or multi-tenant Entra ID?** A purely-internal portal is single-tenant; if external partners ever need access, plan for multi-tenant up front.
4. **How many artifacts do we expect?** 50? 500? 5,000? — Drives whether Meilisearch is needed in Phase 1 vs. deferred.
5. **Is ratings/comments politically acceptable?** Some orgs prefer thumbs-up-only or no public ratings on internal tools to avoid blame culture. Confirm before building.
6. **What's the canonical source of metadata** — the marketplace itself, or each artifact's own repo (`marketplace.yaml`)? — Recommendation: the repo, with the marketplace mirroring. Confirm.
7. **What lifecycle policy applies to deprecated items?** Keep visible forever, hide after 90 days, archive to a separate URL? — Drives schema and UI.
8. **What analytics depth is acceptable per privacy/compliance policies?** — Drives whether to use Plausible (privacy-first), Application Insights, or something else.
9. **Bus-factor mitigation**: who owns the marketplace itself after the original author moves on? — Worth answering before building, not after.

---

## 9. Technical Research Guidance

Before moving from this investigation into a concrete implementation plan, deeper research is warranted on the following topics — each is either new to the project, fast-moving, or has implementation details that materially affect Phase 1 scope.

**Research needed: Yes.**

### Topic 1: Payload CMS v3 + Next.js 15 App Router integration

- **Why:** Payload v3 changed substantially from v2 (now runs *inside* the Next.js app rather than as a separate Express server). The recommendation's effort estimate depends on Payload v3's specific patterns for collections, access control, and admin customization.
- **Focus:** v3 install pattern in an existing Next.js 15 app; collections schema in TypeScript; field-level access control mapped to Entra ID groups; admin UI extensibility for custom artifact dashboards; PostgreSQL adapter configuration on Azure.
- **Depth:** Intermediate
- **Relevance:** Directly drives the Phase-1 backend scaffold.

### Topic 2: Auth.js v5 with Microsoft Entra ID in App Router

- **Why:** Auth.js v5 is recent and the v4 → v5 migration changed import paths and the session model. Multi-tenant vs. single-tenant config also has gotchas.
- **Focus:** App Router server-actions auth pattern; the `microsoft-entra-id` provider config; JWT vs. database sessions trade-off for a low-traffic internal app; carrying the Entra access token to call Microsoft Graph for profile/photo enrichment; middleware-based route protection.
- **Depth:** Intermediate
- **Relevance:** Required for Phase 1 SSO.

### Topic 3: Meilisearch deployment & schema design on Azure

- **Why:** Meilisearch is recommended for Phase 2; faceted search schema design (filterable vs. searchable vs. sortable attributes) and Azure deployment patterns (container on App Service vs. Container Apps vs. AKS) need concrete answers before committing.
- **Focus:** Index schema for `Artifact` with `type`, `status`, `tags`, `ownerTeam` as filterable facets; deployment as a container on Azure App Service for Containers; persistent volume for the LMDB store; auth (master key vs. tenant tokens); Postgres → Meilisearch sync pattern (LISTEN/NOTIFY vs. polling).
- **Depth:** Intermediate
- **Relevance:** Drives Phase 2.

### Topic 4: Manifest-file ingestion pattern (`marketplace.yaml`)

- **Why:** The recommendation assumes each artifact's repo owns its metadata via a manifest; Phase 2 ingests it. The exact pattern (GitHub Action push vs. marketplace pull via Azure DevOps API) affects scope.
- **Focus:** YAML schema design; GitHub Action that POSTs to a Payload API endpoint on push; idempotency (treat as upsert by `slug`); secret management for the push token; failure UX when validation fails; Azure DevOps equivalent if those repos live there.
- **Depth:** Overview
- **Relevance:** Phase 2 feature; defers but informs Phase 1 schema decisions.

### Topic 5: Azure Blob Storage as Payload's media adapter

- **Why:** Default Payload media handling writes to local disk, which doesn't survive App Service restarts. Need to confirm the recommended Azure Blob adapter, signed URLs for private media, and image-resize pipeline.
- **Focus:** `@payloadcms/storage-azure` (or community adapter) config; container vs. account-level keys; signed-URL TTL; resize via Sharp at upload-time vs. via Azure Front Door image rules.
- **Depth:** Overview
- **Relevance:** Phase 1 — needed before first screenshot upload works in production.

Topics **not requiring** further research (already well-understood by the team or sufficiently covered above): Next.js basics, PostgreSQL on Azure, Entra ID app registration mechanics, general TypeScript patterns, Markdown rendering.

---

## 10. References

| # | Source | URL | What was learned |
|---|---|---|---|
| 1 | Backstage official | https://backstage.io/ | OSS framework; catalog/templates/TechDocs/search pillars |
| 2 | Roadie — Backstage Ultimate Guide 2026 | https://roadie.io/backstage-spotify/ | 3,400+ orgs use it; 89% IDP-framework market share; self-host build cost ~$1.05M first year for 300-dev org |
| 3 | Port — ROI of Backstage | https://www.port.io/blog/roi-spotify-backstage-internal-developer-portal | Adoption stalls <10% in many orgs; service-catalog focus misses non-eng stakeholders |
| 4 | OpsLevel — Port vs. Cortex | https://www.opslevel.com/resources/port-vs-cortex-whats-the-best-internal-developer-portal | OpsLevel $39/user/mo, Port $30+/user/mo, Cortex $65–69/user/mo |
| 5 | Encore — Platform Engineering Tools Compared | https://encore.cloud/resources/platform-engineering-tools | Comparative summary of Backstage/Port/Cortex/OpsLevel |
| 6 | Tasrie IT — Port vs Backstage vs Cortex 2026 | https://tasrieit.com/blog/port-vs-backstage-vs-cortex-developer-portal-comparison-2026 | Implementation timelines: Port 3–6 months; volume discount norms |
| 7 | Roadie — Kinds and Types in Backstage | https://roadie.io/blog/kinds-and-types-in-backstage/ | Custom Backstage kinds create governance/search problems |
| 8 | Backstage plugin directory | https://backstage.io/plugins/ | Plugin ecosystem; entity-switch pattern for plugin/kind binding |
| 9 | LogRocket — Starlight vs Docusaurus | https://blog.logrocket.com/starlight-vs-docusaurus-building-documentation/ | Starlight perf advantages; Docusaurus versioning maturity |
| 10 | Distr — switched from Docusaurus to Starlight | https://distr.sh/blog/distr-docs/ | Docusaurus/Infima/React update friction; Starlight Tailwind-friendly |
| 11 | Astro Starlight versioning discussion | https://github.com/withastro/starlight/discussions/957 | Starlight has no built-in versioning |
| 12 | ElmapiCMS — Payload vs Strapi vs Directus 2026 | https://elmapicms.com/blog/payload-strapi-directus-which-one-2026 | Self-hosting comparison; Strapi advanced-feature paywall; Payload TS-first |
| 13 | FocusReactive — Open-Source CMS 2026 | https://focusreactive.com/blog/compare-open-source-cms-in-2026/ | Sanity is cloud-only (DB) so fails self-host requirement |
| 14 | DasRoot — Headless CMS Comparison 2026 | https://dasroot.net/posts/2026/01/headless-cms-comparison-strapi-directus-payload/ | Strapi 70K+ stars; Payload MIT; Directus DB-first |
| 15 | JetBrains Marketplace Approval Guidelines | https://plugins.jetbrains.com/docs/marketplace/jetbrains-marketplace-approval-guidelines.html | Curated submission patterns: naming, screenshots, logos, descriptions |
| 16 | JetBrains Custom Release Channels | https://plugins.jetbrains.com/docs/marketplace/custom-release-channels.html | Release-channel pattern (stable / EAP / beta) |
| 17 | JetBrains intellij-platform-plugin-template | https://github.com/JetBrains/intellij-platform-plugin-template | CI/CD release automation; signing; auto changelog |
| 18 | VS Code Marketplace | https://marketplace.visualstudio.com/ | Hero pages, screenshots, install counts, ratings as showcase pattern |
| 19 | Meilisearch vs Typesense (OSSAlt 2026) | https://ossalt.com/blog/meilisearch-vs-typesense-vs-elasticsearch-search-2026 | RAM requirements, language coverage, MIT vs GPLv3 |
| 20 | Typesense vs Meilisearch comparison | https://www.meilisearch.com/blog/meilisearch-vs-typesense | Faceting strategies, vector search support |
| 21 | Sharetribe alternatives | https://www.sharetribe.com/alternatives/ | Sharetribe pricing $79–$239/mo; Ruby on Rails stack |
| 22 | Sharetribe Go source-available | https://www.sharetribe.com/balanced/sharetribe-go-becomes-source-available/ | License nuances |
| 23 | Auth.js — Microsoft Entra ID | https://authjs.dev/getting-started/providers/microsoft-entra-id | Provider config; multi-tenant vs single-tenant issuer URLs |
| 24 | NextAuth Azure AD provider (v4) | https://next-auth.js.org/providers/azure-ad | Legacy v4 patterns for reference |
| 25 | Next.js 14 + Entra ID starter | https://github.com/matt-wigg/next-14-azure-auth | Entra ID + Microsoft Graph integration template |
| 26 | DEV — Integrating Azure AD with NextAuth | https://dev.to/sruthi_13/integrating-azure-ad-as-an-identity-provider-in-nextjs-with-nextauth-4e5b | JWT/session callback pattern for downstream API calls |
| 27 | Port — Software Catalog guide | https://www.port.io/guide/software-catalog | Catalog can hold ML models, K8s clusters, infra, vendors — but service-catalog framing |
| 28 | TOGAF Architecture Content Framework | https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap31.html | Architecture-artifact taxonomy reference |
| 29 | Cortex — What is an IDP | https://www.cortex.io/post/what-is-an-internal-developer-portal | IDP definition and scope |
| 30 | Digital API — 8 Backstage Alternatives 2026 | https://www.digitalapi.ai/blogs/top-backstage-alternatives-for-building-developer-portals | Backstage alternatives landscape |

---

## 11. Original Request (preserved for traceability)

The user requested a research-and-proposal document for an **internal Application Marketplace** to *collect, advertise, and publish* heterogeneous software artifacts (apps, CLI tools, platforms, reference architectures, design docs, libraries, templates, prompts, AI agents) to an internal audience (other dev teams, architects, PMs, executives).

Primary goals (in order): Showcase → Discoverability → Onboarding → Lifecycle. Secondary: ratings, analytics, ownership, link-out to source.

Constraints: TypeScript / Node / Next.js / React stack preferred; Azure hosting (Entra ID, Blob, Web Apps); strong preference for open source / self-hostable; **must support non-code artifacts** (architectures, designs, prompts).

Required deliverable: comparative landscape of seven solution archetypes (IDPs, registries, API catalogs, app-store SaaS, plugin marketplaces as patterns, showcase CMS, wikis, DIY) → evaluate against ten criteria → identify 2–3 finalists with UX/data-model/effort/risk sketches → recommend one with runner-up → phased rollout (Phase 1 MVP 2–4 weeks, Phase 2 enhancement 1–2 months, Phase 3 maturity) → cite sources for major claims.

This document is the response. No implementation work was performed.
