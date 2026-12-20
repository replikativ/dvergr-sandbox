# AGENTS.md — navigating this workspace

Check the host's workspace instructions before editing. In Simmis, open the
Memory marked project under `/memories/<id>/` for shared code. Paths below are
relative to that directory. Files outside Memory mounts are private scratch.
Work in your assignment fork, test the change and submit it for review.
Report the proposed path and test result. Only adoption changes the shared
revision. Other assignments may still be working from an earlier revision.

The host controls activation. Reading source, importing a project or adopting
a proposal does not authorize running code. Use only the tools offered by
the host. In a standalone Dvergr checkout with Git and namespace loading
enabled, use the checkout root and its normal commit and require workflow.

## Layout

- **`dvergr/intake/`** — a library of read-only data sources (Hacker News, arXiv,
  SEC, GitHub, Wikidata, RSS, …). Each is plain Clojure over the sandbox primitives.
  **Read them to learn the pattern; copy one to make your own.** Catalog:
  [`doc/INTAKES.md`](doc/INTAKES.md).
- **`dvergr/mail/`** — read your room's attached mailbox (if one is attached).
- **`sources/`** — a place for your own code.
- **`user.clj`** — optional entry point. Simmis imports it as data.
- **`README.md`** — the capability primitives + how to extend.

## The primitives are the REAL libraries

The host provides familiar libraries under their real names (sandboxed
underneath): `babashka.fs`, `slurp`/`spit`, `babashka.http-client`, `cheshire.core`,
`clojure.data.xml`, `babashka.process`, `datahike.api`, plus dvergr's own
(`dvergr.room`, `dvergr.mail`, `dvergr.codec`). The installed set and permissions
depend on the host and Run. Discover them with `sandbox/doc`; require and alias
installed libraries as in babashka — `(require '[babashka.fs :as fs])`.
Full table in `README.md`.

## Writing a data source

A source is just a fn that fetches + shapes. Start from `dvergr/intake/hn.clj`
(simplest) or `dvergr/intake/arxiv.clj` (parses XML). `(require '[dvergr.intake.core
:as intake])` gives you `fetch-json` / `fetch-text`.

For cited research, retain full search/fetch responses and their acquisition
receipts. `dvergr.intake.evidence/quote-span` selects exact text without IO;
see [`doc/EVIDENCE.md`](doc/EVIDENCE.md) for a search → fetch → evidence example.
It constructs evidence claims, not trusted verification.

## Workflows and benchmarks

For reusable tasks, fixtures, checkers, calibrated benchmarks and recursive
agent work, read [`doc/WORKFLOWS.md`](doc/WORKFLOWS.md). Start with ordinary code;
evaluation is optional. Discover the host's actual APIs before guessing calls.
Simmis's `workflow/*` helpers inspect/prepare source; they do not grant scorer
execution authority. Preserve source evidence and keep gold out of candidate
inputs, including inherited room history.

## Types

Every public fn here carries a malli function schema as `:malli/schema`
metadata, and each intake names the shapes it returns (e.g.
`dvergr.intake.hn/Story`). `(sandbox/doc 'dvergr.intake.hn)` shows them, and
`malli.core` is loaded, so you can check data: `(m/validate hn/Story x)`,
`(malli.error/humanize (m/explain hn/Story x))`. Annotate your own fns the
same way (or with `(m/=> f [:=> ...])`); helpers are in `dvergr.intake.schema`. Prefer keyword types (`:int`, `:string`); quote predicate schemas such as `'inst?` and `'ifn?`, whose sandbox versions malli does not recognize.

## Getting more code when enabled by the host

- **Source you'll read/edit** — `git clone` a repo into the workspace and require it
  (its `src/` goes on the load path).
- **A library you just want to use** — request it through the gated deps mechanism
  (`babashka.deps/add-deps` with a maven `[org/lib "1.2.3"]` or a `:git/url` coord).
  New platform affordances are **approved by the room's manager**, so a request may
  pause for review.

## Conventions

This repo is the open dvergr sandbox stdlib (`replikativ/dvergr-sandbox`). Edits you
make in your room are **yours** (fork-isolated, shown in the merge diff). Genuinely
useful intakes/helpers are worth sending upstream.
