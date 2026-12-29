<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="CUBRID page-buffer seminar: bilingual lectures, Session 3 speaker script, and source-backed Maintainer Guide">
  </picture>
</p>

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

This repository holds the bilingual audience-facing CUBRID page-buffer seminar, the English Maintainer Guide, and the evidence and authoring records behind them. Technical claims stay pinned to CUBRID `f799e05d77d5300c6ea5753b4a6cc7caee6d8912` (and PostgreSQL `fd2b89854d93d70fe8c9a69d5b8fafd5b9302cfc` for comparison) unless labeled otherwise.

- Open [the seminar](index.html), or go directly to [Korean](ko/index.html) or [English](en/index.html).
- Read the [Maintainer Guide](page-buffer-teaching-material.md) for source-oriented maintenance work.
- Check the [source inventory](source-inventory.md), [uncertainty registry](unresolved-or-version-sensitive-findings.md), and [migration record](docs/migration/README.md) for evidence boundaries.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="Architecture of my-cubrid-page-buffer-seminar linking evidence snapshots, manifests, bilingual pages, Copyparty serving, and validators">
  </picture>
</p>

Pinned evidence snapshots in `evidence/my-cubrid-docs/` (318 files) and the mutable uncertainty registry anchor every technical claim in the seminar and Maintainer Guide. Route manifests (`teaching-pages.json` with 78 paired pages and `session-3-route.json` with 12 chapters) drive the bilingual `ko/` and `en/` site plus the Session 3 speaker script. Copyparty serves the repository locally on port 3935 so the Markdown, link, and Playwright browser validators can inspect the exact served output.

## Quickstart

Serve the repository with `just` (requires `copyparty` on `PATH`), or browse recipes interactively with `just --choose`.

```sh
just serve-3935
just --choose
```

`just serve-3935` binds `0.0.0.0:3935` and prints the Korean and English entry URLs (`http://<host>:3935/ko/index.html` and `http://<host>:3935/en/index.html`). Use `just serve` to pick the first free port at or above `3935`.

## Seminar delivery

The live seminar runs in three sessions: **3 hours + 4 hours + n hours**, with a flexible third session.

| Session | Duration | Status |
| --- | --- | --- |
| 1 | 3 hours | Completed |
| 2 | 4 hours | Completed |
| 3 (final) | n hours (flexible) | Remaining |

The first two sessions covered page-buffer basics, Buffer Control Blocks (BCBs), and private/shared LRU organization. The remaining session covers page-buffer daemon details. PostgreSQL buffer-management and replacement strategies stay in the broader preparation material.

For the current delivery, the presenter selected **Session 3 chapters 03-07 only**, in that order. Use the [five-chapter Korean speaker script](my-presentation-script-session-3-03-07.html), which includes all 126 current screens, prerequisite explanations, four daemon data-structure diagrams, and a closing recap after chapter 07.

The full 12-chapter presentation stays available at [Session 3 contents](toc.html), with [Korean detailed contents](ko/seminar-3/toc.html) and [English contents](en/seminar-3/toc.html). The [Session 3 plan](docs/final-session-preparation.md) and [full Korean spoken script](my-presentation-script-session-3.html) remain preparation references. The earlier seven defense pages keep their stable URLs as supporting inputs; the [application record](docs/session-3-live-application.md) maps their provenance and new anchors, including 24 retained questions, nine added defense questions, 25 independent state traces, experiment proposals, and a staged final diagnosis.

## Repository layout

Page buffer is independently versioned and intended to be mounted later as the `page-buffer` submodule of `my-cubrid-seminar`.

- `index.html`, `ko/`, `en/`: language selector and 78 paired English/Korean HTML pages tracked by `teaching-pages.json`.
- `toc.html`, `session-3-route.json`, `my-presentation-script-session-3-03-07.html`: Session 3 chapter ordering and presenter script.
- `page-buffer-teaching-material.md`, `learning/`, `playbooks/`, `advanced/`, `reference/`, `questions/`: English Maintainer Guide routes.
- `source-inventory.md`, `unresolved-or-version-sensitive-findings.md`, `evidence/my-cubrid-docs/`: provenance, mutable claim status, and 318 digest-tracked snapshots extracted from `vimkim/my-cubrid-docs`.
- `scripts/`: bilingual site checker, Maintainer Guide checker, and 35 `*.test.mjs` suites.
- `assets/readme/`: hero banners, code-backed Archify diagram SVGs, and `source/how-it-works.json`.

## Live LRU demos

The `justfile` includes optional bash recipes for walking through private LRU reuse and cross-session sharing against a local CUBRID database and Volmap instance (`LRU_DEMO_ENV` and `LRU_DEMO_VOLMAP_BIN` override the default Linux paths):

- `just demo-lru`: interactive step-by-step walkthrough via `./demos/lru-topology.sh`.
- `just demo-lru-check`: non-interactive rehearsal with `--auto`.
- `just demo-restart-db`: restart the demo database (`CBRD_27398_pgbuf_` by default) to reset buffer and LRU state.
- `just demo-csql`: open `csql` against the demo database.
- `just demo-serve-volmap`: start Volmap on `192.168.4.2:7777` with runtime page-buffer observations.

## Development and license

Read [AGENTS.md](AGENTS.md), [seminar authoring notes](NOTES.md), and [guide authoring notes](maintainer-guide-notes.md) before editing. Validation uses Node.js, Python, Copyparty, the configured Copyparty Markdown checker (`COPYPARTY_MARKDOWN_CHECKER`), and Playwright with Chromium (`PLAYWRIGHT_MODULE`).

Serve the repository at a Copyparty URL root with the configured Markdown renderer. Browser tests default to `http://127.0.0.1:3935`; override with `SEMINAR_URL`.

```sh
node scripts/check-maintainer-guide.mjs --copyparty-url http://127.0.0.1:3935
node scripts/check-bilingual-teaching-site.mjs --copyparty-url http://127.0.0.1:3935
SEMINAR_URL=http://127.0.0.1:3935 node --test scripts/*.test.mjs
```

The bilingual aggregate includes a human-review gate. Entries in `teaching-pages.json` stay at `review.state: "pending"` until Korean-naturalness and semantic-parity receipts are supplied; automated checks and migration do not close that gate.

To regenerate `assets/readme/how-it-works-{light,dark}.svg` after editing `assets/readme/source/how-it-works.json`, run Archify `finalize architecture` with `--repo-root . --quality showcase --json` into a temporary HTML file and export both `light` and `dark` SVGs with `export-svg.mjs`.

This repository does not currently include a `LICENSE` file.
