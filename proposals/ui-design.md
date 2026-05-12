# AppMarket — UI Design Proposals (initial pass)

> **Status:** Iteration 1 — exploratory.
> **Date:** 2026-05-12
> **Author:** drafted from `inputs/investigation-application-marketplace-approach.md` + verified marketplace research.
> **Purpose:** Give whoever later commissions Figma / actual UI work enough material to make informed pattern choices, with explicit references to real marketplaces whose patterns are being borrowed.
>
> This document is **not** a set of accepted requirements. It is a synthesis intended to seed atomic `REQ-NNN-*.md` items in `../items/` once specific patterns are selected.

---

## 1. Application context

### What AppMarket is

AppMarket is an **internal Application Marketplace** — a showcase / product catalog where the team advertises and helps the rest of the organization discover the heterogeneous portfolio it produces: runnable apps, CLI tools, libraries, platforms, reference architectures, design documents, prompts, AI agents, templates. Per the inputs investigation, the dominant verb is **discover & evaluate** — *not* install (so it is not a package registry) and *not* operate (so it is not an Internal Developer Portal). It must support **non-code artifacts** (architectures, design documents, prompts) as first-class entries, which disqualifies any solution forcing a service- or package-shaped data model.

### User roles

Four distinct roles drive the UI surface area:

| Role | Who | Primary need |
|---|---|---|
| **Visitor / Consumer** | Other dev teams, architects, PMs, executives | Find, evaluate, and understand artifacts. The vast majority of traffic. Read-only. |
| **Author / Submitter** | Team members who own an artifact | Submit a new entry, keep it up-to-date, respond to ratings/questions, track views. |
| **Curator / Admin** | Designated curator(s) — open question per inputs §8 | Review submissions, moderate ratings, manage taxonomy, rotate featured items, flag stale entries. |
| **Owner Team / Org Unit** | The team a set of artifacts belongs to | A team-level landing page that aggregates "things we built." |

External customers, vendor onboarding, and transactional buyer/seller roles are explicitly **out of scope** (per inputs §2 — this is not a commercial marketplace).

---

## 2. User surfaces that need a UI

The following surfaces each need a deliberate design. Each is described by the user's goal there in one paragraph — pattern choices follow in §3.

1. **Home / Discovery landing.** The visitor's first impression. They have either been sent here by a colleague, an email digest, or a Teams link — and within 5–10 seconds need to grasp what the site is, see what's notable right now, and pick a path (browse a category, jump to search, follow a featured item). It is the **showcase shop window** in inputs §5.1's homepage sketch.

2. **Browse / Search (faceted list).** The visitor knows roughly what they want — "a Python CLI library for X" or "any reference architecture about event-driven systems" — and needs to narrow the catalog by type, status, owner team, tags, and free-text keywords. This is the workhorse of *Discoverability* (priority #2 in the project's goal stack).

3. **Item detail page.** The "money page." Where the visitor decides whether this artifact is worth using, whether it is in a lifecycle stage they trust, who to contact, and how to get started. Most of the project's *Onboarding* goal lives here.

4. **Submission flow.** The author needs to submit a new artifact (or update an existing one) without learning a CMS. Either a guided web form, or a Git-PR-driven path with `marketplace.yaml`, or a hybrid. Inputs §5.1 calls out both options.

5. **Owner console / "My Artifacts."** An authenticated author lands here to see the entries they own, see which are stale, see views/click-throughs, and trigger lifecycle transitions.

6. **Admin / Curation queue.** Curator surface: review pending submissions, move items between lifecycle states, rotate featured items, manage taxonomy, moderate ratings/comments. Inputs §5.1 notes this is the Payload admin UI in the recommended stack, but it still needs a deliberate IA decision (use Payload defaults vs. build a custom curator dashboard).

7. **Team / Owner profile page.** A team-level page that aggregates everything the team has published, with team contact info, owner photo strip, and aggregate stats. Useful for the *executive* audience scanning a team's footprint.

8. **Search results page (overlay or dedicated).** A subtle but distinct surface from §2: the result of typing in the global search box from anywhere in the app. Could be the same as the faceted browse page with pre-applied filters, or a typeahead overlay, or both.

(Authentication is intentionally not listed as a separate surface — Entra ID redirect-and-callback is largely invisible UI per inputs §5.1 / §9 topic 2. The visible surface around auth — the post-sign-in landing — is covered by §5 above.)

---

## 3. Candidate UI patterns per surface

For each surface, 2–3 patterns are described with a real-world reference, a prose layout sketch, pros/cons, and a fit note. References were verified against the source's public docs at the time of writing (see provenance).

### 3.1 Home / Discovery landing

#### Pattern A — *Daily-curated ranked feed* (Product Hunt model)

- **Reference:** Product Hunt homepage. Its homepage stacks four time-windowed rankings top-to-bottom — *Today's New Products → Yesterday's Top 5 → Last Week's Top 5 → Last Month's Top 5* — and each product appears in the feed as a single row showing icon, name, tagline, category tags, and an upvote count/button on the right edge ([Product Hunt Help — How is the homepage ranked?](https://help.producthunt.com/en/articles/484938-how-is-the-homepage-ranked)).
- **Sketch:** Narrow centered column. Section headers for *New this week / Recently updated / Top this quarter / All-time staples*. Each row: 64-px square hero image, title bolded, 1-line pitch in muted text, status badge, tag chips, "upvote-equivalent" (likely "👀 viewed N times" or thumbs count for an internal context — see inputs §8 Open Question #5 on whether public rating is even acceptable).
- **Pros:** Communicates *liveness* — that the catalog is actively growing. Density is high, scanning is fast.
- **Cons:** Internal catalogs do not have Product Hunt's volume of daily launches; sections will look empty in Phase 1. Ranked-feed framing can feel competitive, which the inputs flag as politically risky.
- **Fits when:** the org expects ~weekly publishes and is comfortable with visible engagement signals.

#### Pattern B — *Curated showcase with category tiles* (Apple App Store / Microsoft Store model)

- **Reference:** Apple App Store product pages and the App Store editorial home — the product page is described as "the home for your app … where users learn all about your app before they decide to download it," with the icon, name, and subtitle used to make a first impression, plus preview videos, screenshots, and promotional text ([Apple Developer WWDC21 — Optimize your App Store product page](https://developer.apple.com/videos/play/wwdc2021/10295/)). The home itself uses an editorial "Today" tab of curated hero stories, mixed with category-driven shelves.
- **Sketch:** Large hero banner at the top, hand-picked by curators (e.g., "Featured this month: Customer-Sentiment LLM Toolkit"). Below it, horizontal shelves: *Apps · CLI Tools · Libraries · Architectures · Design Docs · Prompts · Agents · Platforms* (mirroring the 9-type taxonomy in inputs §5.1's data model). Each shelf is a horizontally-scrollable strip of cards. Below those, "Recently published" and "Recently updated" sections. Right rail (or below on mobile): a tag cloud and a "Submit your artifact" CTA.
- **Pros:** Strongly *showcase-shaped* — looks like a product, not a service catalog. Editorial control supports the *advertise* primary goal. Tile shelves accommodate the heterogeneous artifact taxonomy elegantly (each type gets its own shelf).
- **Cons:** Curation work is required to keep the hero banner fresh. The visitor cannot skim "everything new" as fast as in Pattern A.
- **Fits when:** the team is willing to assign curator duty (inputs §8 Open Question #1).

#### Pattern C — *Trending-grid with global filter chips* (Hugging Face Hub model)

- **Reference:** Hugging Face Hub's `/models` page uses a left-sidebar facet panel with filters for *Tasks, Parameters Count, Library, Supported Applications, Inference Providers* and a card grid in the main pane that defaults to a Trending sort ([Hugging Face — New Model Filtering Options on the Hub](https://huggingface.co/changelog/new-models-filtering-options)). The home is essentially the browse page with no filters applied.
- **Sketch:** No separate home — the root URL is the browse grid (§3.2) with no filters applied and sorted by "Trending." Replace Hugging Face's task chips at the top with AppMarket's artifact-type chips (App / CLI / Library / Architecture / Design Doc / Prompt / Agent).
- **Pros:** Cheapest to build (one surface does two jobs). Power users land directly in a useful place. Aligns naturally with §3.2 Pattern A.
- **Cons:** Sacrifices the *showcase* polish — no hero banner, no curated narrative. Inputs §2 explicitly weights showcase-shaped requirements *above* utility, so this trades against the primary goal.
- **Fits when:** the audience is mostly engineers and executives are accessed via separate dashboards/digests rather than this landing page.

---

### 3.2 Browse / Search (faceted list)

#### Pattern A — *Left-rail facets + card grid* (Hugging Face / VS Code Marketplace browse)

- **Reference:** Hugging Face Hub `/models` browse — fixed left sidebar with filter facets (Tasks, Parameters Count, Library, Supported Applications, Inference Providers); main column is a grid of model cards sorted by Trending by default ([Hugging Face Changelog](https://huggingface.co/changelog/new-models-filtering-options)). Pre-extension VS Code Marketplace browse also uses left-rail filters + card grid.
- **Sketch:** Left rail (collapsible on small viewports), four facet groups matching the taxonomy in inputs §5.1: *Type · Status · Owner team · Tags · Year*. Each facet is a list of checkboxable values with counts. Main area: 3-column responsive card grid; card has hero image (16:9), title, 1-line pitch, status badge color-coded by lifecycle, owner-team chip, tag chips, and an aggregate stat (views or rating). Top of main area: sort selector (*Popular / Recent / Alphabetical*) and a result counter.
- **Pros:** Canonical, scannable, supports power use. Maps almost 1:1 to the inputs §5.1 sketch — minimal interpretation needed.
- **Cons:** Looks "engineering tool" rather than "shop." For executive viewers this can feel cold.
- **Fits when:** discovery use cases dominate the audience mix.

#### Pattern B — *Top-bar filter chips + card grid* (Figma Community model)

- **Reference:** Figma Community catalog — chips along a horizontal toolbar (templates / plugins / widgets) plus typeahead search drive a card grid; items support a "remix" pattern where users duplicate the source file into their own workspace ([Figma Community](https://www.figma.com/community)).
- **Sketch:** No left rail. A single horizontal strip of large filter chips at the top (one chip per artifact type, plus a "Status" dropdown, an "Owner team" dropdown, an active-tags pill list). Card grid below. Selected filters appear as removable pills above the grid.
- **Pros:** Visually lighter, mobile-friendly, fewer competing affordances. The top-of-page real estate stays focused.
- **Cons:** Multi-facet selection becomes clumsier than Pattern A once more than two facets are active. Counts per facet value are harder to surface.
- **Fits when:** the catalog stays under ~200 entries and most users filter by 1 facet at a time.

#### Pattern C — *Pinterest-style masonry with infinite scroll* (Figma Community, Dribbble)

- **Reference:** Figma Community's broader "explore" surfaces use a remix-friendly visual-first card layout.
- **Sketch:** Visual-first masonry — cards size themselves to their hero image's aspect ratio. Minimal text on the card (just the title). Hover reveals owner team and tag chips. Infinite scroll.
- **Pros:** Strongly visual, good for browsing "what's out there" without a target.
- **Cons:** Terrible for non-visual artifacts (a design document or a prompt has no natural hero image — defaults will dominate the page). Inputs §5.1 explicitly assumes mandatory hero images, but enforcement against a heterogeneous portfolio will be uneven.
- **Fits when:** the catalog is visually rich and hero images can be enforced as a submission gate.

---

### 3.3 Item detail page

This is the most important surface and warrants the most pattern detail.

#### Pattern A — *Hero + README-body + sidebar metadata* (VS Code Marketplace model)

- **Reference:** VS Code Marketplace extension pages display the extension's README as the main content area, with a prominent **Install** call-to-action and supporting tabs for *Feature Contributions, Changelog,* and *Dependencies* ([VS Code Marketplace docs — Extension Marketplace](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace)). Screenshots are inlined inside the README rather than living in a separate sidebar widget.
- **Sketch:** Top: hero strip with title, one-line pitch, hero image (or video poster), primary CTA ("Open repository" / "Open docs" / "Try it" — internal equivalent of "Install"), status badge, version, owner-team chip. Below: a 2-column body — main column renders Markdown (description, usage, screenshots inline), right sidebar shows structured metadata (owner team contact, repo link, docs link, version history, license, dependencies, related artifacts). Bottom: ratings / comments section.
- **Pros:** The artifact owner's own README does most of the work — they already write one. Cheap to populate. Familiar to anyone who has used VS Code Marketplace.
- **Cons:** Highly dependent on README quality. Inputs §5.1 risk note: "tooling cannot force engineers to write good descriptions." Mitigation: a curated `pitch` and `description` field at submission time (per inputs data model), shown above the README.

#### Pattern B — *Hero + tabbed content (Overview / Reviews / Versions / Custom)* (JetBrains Marketplace model)

- **Reference:** JetBrains Marketplace plugin pages serve as the primary asset representing a plugin — they consolidate description, usage instructions, release notes, screenshots, videos, and reviews; tags appear above the plugin name; a compatibility list appears under the Get/Buy button; the page exposes tabs including *Overview, Reviews, Custom Pages,* and *Analytics* (for owners); media (screenshots + video) lives in a dedicated Media section rather than embedded in the description ([JetBrains Marketplace Docs — Best practices for listing your plugin](https://plugins.jetbrains.com/docs/marketplace/best-practices-for-listing.html)).
- **Sketch:** Top hero (icon, title, pitch, tags above title, status badge, owner team, CTAs). Tab bar: *Overview · Usage · Screenshots & Video · Versions & Changelog · Reviews · Dependencies · Custom*. Sidebar persists across tabs and shows the structured metadata.
- **Pros:** Cleanly separates concerns. Visitors who only want to skim screenshots or check version history can jump there directly. Owner-authored long content does not bury the screenshots.
- **Cons:** Tabs hide content behind a click; SEO/discoverability of inner-tab content is weaker; visitors may miss the screenshots if they never click the tab. Mitigates with thumbnail strip in the hero.

#### Pattern C — *App-store-style stacked sections with sticky install CTA* (Chrome Web Store / Shopify App Store / Apple App Store)

- **Reference:** Chrome Web Store extension detail pages stack their content top-to-bottom: header (icon, name, developer, "Featured" badge, rating, blue "Add to Chrome" button), screenshot carousel of up to 5 screenshots, description, privacy/data-usage disclosures, ratings & reviews with star breakdown, and related extensions at the bottom ([Chrome for Developers — Creating a great listing page](https://developer.chrome.com/docs/webstore/best-listing)). Shopify App Store listings follow the same vertical order — hero (icon, name, tagline, dev, rating, install, *Built for Shopify* badge), Highlights/Features, Description/Media, Pricing, Reviews (with AI summary), Support ([Shopify dev docs — Best practices for apps in the Shopify App Store](https://shopify.dev/docs/apps/launch/shopify-app-store/best-practices)).
- **Sketch:** Single column, generous vertical rhythm, sections stack: hero → highlights (3–5 bullet "key benefits") → screenshot carousel (max 5 enforced) → description (Markdown) → usage / getting-started → versions & changelog → privacy / compliance note (internal equivalent: "data classification" or "review status") → ratings & reviews → related artifacts. Right side (or pinned-top on scroll on mobile): persistent CTA strip with "Open repo," "Open docs," "Contact team."
- **Pros:** The most *advertising-grade* layout — leans hardest into the showcase primary goal. Mandates a screenshot carousel and a structured highlights section, which raises the floor of content quality. Familiar mental model for the executive audience.
- **Cons:** Most rigid — does not gracefully accommodate artifacts with weak visuals (a design doc may have no screenshots). Need a fallback layout for non-visual types, or an enforced "cover sheet" template.
- **Fits when:** the team is willing to enforce content standards at submission (a JetBrains-style approval gate — see inputs §3.5).

#### Pattern D — *Model-card-style technical card with metadata header* (Hugging Face Hub model page)

- **Reference:** Hugging Face Hub model pages lead with a technical header (model name, type pills, downloads, likes) and a long-form model card body. (General knowledge of Hugging Face; specific layout not deep-verified in this pass.)
- **Sketch:** Compact tech-style header (title + a dense row of metadata pills: type, status, owner team, last-updated, version, license), then long-form Markdown body. Minimal hero visual.
- **Pros:** Works well for non-visual artifacts (design docs, prompts) — does not demand a hero image.
- **Cons:** Not showcase-shaped. Executives find it cold.
- **Fits when:** used as the **fallback layout** for non-visual artifact types within an otherwise app-store-style site (i.e., complement Pattern C).

---

### 3.4 Submission flow

#### Pattern A — *Guided multi-step form in an admin UI* (Payload CMS native pattern, similar in spirit to JetBrains' Plugin Upload form)

- **Reference:** JetBrains Marketplace requires plugins to be uploaded through a publisher form where authors fill in `plugin.xml`-driven fields plus screenshots, tags, getting-started instructions, and select a release channel; the listing is then manually reviewed before going live ([JetBrains docs — Publishing and listing your plugin](https://plugins.jetbrains.com/docs/marketplace/publishing-and-listing-your-plugin.html)).
- **Sketch:** Wizard: Step 1 *Basics* (title, pitch, type) → Step 2 *Ownership* (team, contacts) → Step 3 *Content* (description, usage, hero image, up-to-5 screenshots) → Step 4 *Links* (repo, docs, demo, download) → Step 5 *Taxonomy* (tags, categories, status) → Step 6 *Review & submit*. Validates as it goes. Submission lands in a `draft` state, awaiting curator approval.
- **Pros:** Accessible to non-developer submitters (PMs, architects); enforces the data model; admin UI is "free" with Payload CMS per inputs §5.1.
- **Cons:** Authors must keep the marketplace and their repo in sync manually — and they will forget.

#### Pattern B — *Manifest-file ingestion via Git PR* (Obsidian Plugins / Home Assistant Add-ons model)

- **Reference:** Obsidian Community Plugins are submitted purely via GitHub PR — a JSON manifest in a central plugins repo is the source of truth. Home Assistant Add-ons follow the same shape (YAML manifest + container). Inputs §3.5 calls this out as one of the patterns to borrow.
- **Sketch:** Each artifact's own repo carries a `marketplace.yaml` (schema per inputs §9 topic 4). A GitHub Action pushes/updates an entry to the marketplace via an API token on every commit to `main`. Curator approval still happens — but at the schema level, not the content level, since the content lives in-repo.
- **Pros:** Single source of truth. Artifact owns its metadata. Updates ship with releases. No manual sync.
- **Cons:** Non-developer submitters are locked out. Discovery of "how to submit" requires onboarding docs. Schema validation errors are a confusing UX for non-experts.

#### Pattern C — *Hybrid: form-first, with optional `marketplace.yaml` link* (the inputs §5.1 recommendation)

- **Reference:** Inputs §5.1 describes exactly this: "Submit artifact" form *or* "Connect a repo with `marketplace.yaml`." Aligns with the dual path JetBrains and Obsidian effectively split between.
- **Sketch:** Submission entry screen offers two cards: *"Fill in a form"* (→ Pattern A) and *"Connect a repository"* (→ Pattern B). Once a repo is connected, the form fields are read-only and labeled "Synced from `marketplace.yaml`."
- **Pros:** Accommodates both author personas. Forward-portable (Phase 1 = form only; Phase 2 = add the repo-connect path per inputs §7).
- **Cons:** More UI surface to build and maintain. Two paths means two bug sources.

---

### 3.5 Owner console / "My Artifacts"

#### Pattern A — *Per-author dashboard with table + per-item analytics* (JetBrains' developer Analytics tab)

- **Reference:** JetBrains Marketplace exposes an Analytics tab per plugin to its developer — download stats, sales graphs, web analytics — and a Reviews tab where the developer can reply ([JetBrains best practices doc](https://plugins.jetbrains.com/docs/marketplace/best-practices-for-listing.html)).
- **Sketch:** "My Artifacts" landing shows a table: title, type, status, last-updated, 30-day views, unanswered comments. Each row links to a per-artifact analytics page (views over time, top referrers, click-throughs to repo/docs, ratings distribution).
- **Pros:** Owners see the impact of their work — supports adoption of the marketplace by the authors themselves (inputs §7 Phase 2 explicitly lists "surface analytics to owners").
- **Cons:** Requires analytics infra (inputs §9 has not deeply researched this; Plausible vs. Application Insights is open).

#### Pattern B — *Embedded in the existing admin UI, no separate surface*

- **Sketch:** Owners with publisher rights see their artifacts inside the same Payload admin used by curators, filtered to "items I own." No bespoke dashboard.
- **Pros:** Zero additional code. Phase 1 friendly.
- **Cons:** Payload admin is a CRUD UI, not a dashboard — feels engineering-flavored. Not appealing for occasional authors (PMs).

---

### 3.6 Admin / Curation queue

#### Pattern A — *Inbox-style review queue with diff view* (JetBrains approval workflow, GitHub PR review)

- **Reference:** JetBrains Marketplace plugins are manually reviewed against the [Approval Guidelines](https://plugins.jetbrains.com/docs/marketplace/jetbrains-marketplace-approval-guidelines.html) before listings go live. The pattern is essentially "inbox of pending submissions; reviewer reads, approves, or asks for changes."
- **Sketch:** Three-pane layout: left pane = list of pending submissions sorted oldest-first; middle pane = preview of the submission as it will appear (renders the item-detail page); right pane = curator actions (approve / request-changes / reject) + a comment box. For updates to existing entries, show a side-by-side diff of the changed fields.
- **Pros:** Optimized for curator efficiency. Side-by-side diff prevents missed regressions on updates.
- **Cons:** Heavy to build. Phase 1 likely uses Pattern B and adopts this in Phase 2.

#### Pattern B — *Payload admin defaults, filtered by status* (Phase 1 pragmatic choice)

- **Sketch:** Curators land directly in Payload's collection view filtered to `status=pending`. They open each entry, scroll the fields, and click the status dropdown to approve/reject.
- **Pros:** Zero additional code. Free with the inputs §5.1 stack choice.
- **Cons:** No preview of how the entry will look on the public site. Easy to approve a broken layout.

---

### 3.7 Team / Owner profile page

#### Pattern A — *GitHub organization page model*

- **Reference:** GitHub org pages: header with org logo, description, pinned items, full list of items below, member avatars on the right. (Well-known; no deep verification done in this pass.)
- **Sketch:** Header with team logo, team description, contact link, member avatar strip. Main column: tabs for *Pinned · All artifacts · Recent activity*. Pinned items are curator/team-selected showpieces.
- **Pros:** Strong for the executive use case — "here is everything Team X has built." Aligns with inputs primary audience.
- **Cons:** Requires team metadata to be curated (logo, description) — easily neglected.

#### Pattern B — *Filtered browse view (no dedicated team page)*

- **Sketch:** "Team" is just a facet on §3.2's browse page. Clicking a team chip filters the grid.
- **Pros:** Trivial. Already exists once §3.2 ships.
- **Cons:** Loses the "team identity" framing — every team looks identical, just a filter result.

---

## 4. Recommended starting point

One pick per surface for the first design pass. Rationale is one sentence each; open questions flagged where a product-owner decision is needed before Figma work begins.

| Surface | Pick | One-sentence rationale |
|---|---|---|
| **Home / Discovery (§3.1)** | **Pattern B — Curated showcase with category tiles** | Leans hardest into the project's *Showcase* primary goal and accommodates the 9-type artifact taxonomy naturally as shelves. |
| **Browse / Search (§3.2)** | **Pattern A — Left-rail facets + card grid** | Maps 1:1 to the inputs §5.1 sketch; Meilisearch (inputs §7 Phase 2) integrates cleanly. |
| **Item detail (§3.3)** | **Pattern C — App-store stacked sections** *as the default*, with **Pattern D — Model-card** as the fallback for non-visual types (`design-doc`, `prompt`, `architecture`) | Maximizes showcase polish for the visual majority, while keeping the non-code-artifact requirement (inputs §2) viable through a fallback layout. |
| **Submission (§3.4)** | **Pattern C — Hybrid (form + optional `marketplace.yaml`)** | Matches inputs §5.1 directly; ships Pattern A in Phase 1, layers Pattern B in Phase 2. |
| **Owner console (§3.5)** | **Pattern B for Phase 1**, **Pattern A for Phase 2** | Defer custom dashboard until analytics infra is decided (inputs §8 Open Question #8). |
| **Admin queue (§3.6)** | **Pattern B for Phase 1**, **Pattern A for Phase 2** | Same logic — Payload-default until a real curator workload justifies the build. |
| **Team profile (§3.7)** | **Pattern A — GitHub-org-style team page** | The *executive* audience is one of the four named in inputs §2 — a team page is the executive-friendly view. |

### Open questions blocking final UI direction

These should be answered before Figma work begins; each maps to an inputs §8 question.

1. **Is public rating/comments politically acceptable?** (inputs §8 Q5) — Determines whether the item page (§3.3) needs a Ratings section at all, or just a thumbs-up, or nothing.
2. **Who curates?** (inputs §8 Q1) — Determines whether the admin queue (§3.6) is staffed enough to justify Pattern A's investment.
3. **How many artifacts at launch and at scale?** (inputs §8 Q4) — Drives §3.2 between facet-rail and chip-bar patterns.
4. **Canonical metadata source — marketplace or repo?** (inputs §8 Q6) — Drives §3.4's default path (form-first vs. repo-first).
5. **Deprecated-item lifecycle policy** (inputs §8 Q7) — Drives whether the item page (§3.3) needs a "Deprecated" banner state and whether the browse grid (§3.2) hides deprecated items by default.

---

## 5. Out-of-scope / for-later iterations

Deliberately not addressed in this first pass — listed so they are not forgotten:

- **Mobile / responsive specifics.** Patterns above assume a desktop-first design; mobile breakpoints, hamburger nav, mobile filter sheet pattern, and CTA stickiness on mobile are deferred. Internal audience is overwhelmingly desktop, but executive consumption may be mobile-first — confirm before committing.
- **Theming / dark mode.** No proposal here. Assume light theme for Phase 1.
- **Brand identity.** Logo, color palette, typography, illustration style — out of scope for this doc. Hand-off to a brand pass before Figma.
- **Internationalization / localization.** Assume English-only for Phase 1.
- **Accessibility specifics.** The patterns above are accessibility-compatible (proper landmarks, sufficient contrast, keyboard-navigable facets) but the doc does not enumerate WCAG criteria yet — separate accessibility-focused requirements (`items/REQ-NNN-accessibility-*.md`) should be filed.
- **Notifications / email / digest UI.** Inputs §7 Phase 3 mentions RSS / digest emails; the UI to subscribe and the email template are out of scope here.
- **Public REST/GraphQL API surface.** Inputs §7 Phase 3 mentions a read-only API; that's a back-end surface, not a UI.
- **Mobile / Teams / Confluence embeds.** Inputs §7 Phase 3 mentions surfacing the catalog inside Teams/Confluence — embed UI is deferred.
- **Detailed empty-state and error-state designs.** Cards / browse grid / item page all need empty and error states; not covered here.
- **Onboarding modal / tour for first-time visitors.** Possibly valuable; deferred.
- **Versioning UI on item page.** Inputs §5.1 includes a `versionHistory` array — a designed UI for it (timeline, expandable changelog entries) is implied by §3.3 Pattern C's "Versions & Changelog" section but not detailed.

---

## Provenance

- **Source kicked off:** 2026-05-12, on the `requirements` branch of AppMarket.
- **Primary input:** `inputs/investigation-application-marketplace-approach.md` (read in full).
- **Folder conventions:** `inputs/README.md`, `current/README.md`, `items/README.md`, and root `CLAUDE.md` reviewed.
- **Folder choice rationale:** A new `proposals/` sibling was created. The doc is not raw input (it is synthesized with recommendations), not an atomic `REQ-NNN-*` item (it spans many surfaces), and not the consolidated `current/requirements.md` (it is exploratory, not adopted). `proposals/` is intended to house multi-pattern exploratory documents that will be atomized into `items/` once specific patterns are selected.
- **Verified references** (each fetched via web search at the time of writing):
  - VS Code Marketplace layout — [Extension Marketplace docs](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace)
  - JetBrains Plugin Marketplace listing & approval — [Best practices for listing your plugin](https://plugins.jetbrains.com/docs/marketplace/best-practices-for-listing.html), [Approval Guidelines](https://plugins.jetbrains.com/docs/marketplace/jetbrains-marketplace-approval-guidelines.html), [Publishing and listing](https://plugins.jetbrains.com/docs/marketplace/publishing-and-listing-your-plugin.html)
  - Hugging Face Hub model browse facets — [New Model Filtering Options on the Hub](https://huggingface.co/changelog/new-models-filtering-options), [Models page](https://huggingface.co/models)
  - Product Hunt homepage ranking — [How is the homepage ranked?](https://help.producthunt.com/en/articles/484938-how-is-the-homepage-ranked)
  - Chrome Web Store listing anatomy — [Creating a great listing page](https://developer.chrome.com/docs/webstore/best-listing)
  - Shopify App Store listing anatomy — [Best practices for apps in the Shopify App Store](https://shopify.dev/docs/apps/launch/shopify-app-store/best-practices)
  - Apple App Store product page framing — [WWDC21 — Optimize your App Store product page](https://developer.apple.com/videos/play/wwdc2021/10295/)
  - Figma Community catalog & remix pattern — [Figma Community](https://www.figma.com/community)
- **Expectation:** This is iteration 1. Specific pattern picks are recommendations, not decisions; the §4 open questions must be answered before Figma work begins. Atomize into `items/` only after that pass.
