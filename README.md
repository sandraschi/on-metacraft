# On Hypercraft - the reimplementation cost collapse

Volume 1 of 2 (renamed from On MetaCraft, Sandra 2026-12-21). MetaCraft remains the name of the
foundry concept in chapter IX. Volume 2, On Hypermaking, carries the collapse into physical
making; this volume will close with a handover chapter. Slug, folder and repo stay
`on-metacraft` for now.

![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)
![Rust 1.90+](https://img.shields.io/badge/rust-1.90%2B-orange?logo=rust)
![MCP stdio](https://img.shields.io/badge/MCP-stdio-purple)
![ArtCraft harness](https://img.shields.io/badge/ArtCraft-harness-green)

**Status:** construction v0.1, ledger refresh 2026-10-18. Private. Audience: principals who
buy, sell, insure or regulate professional software - not hobbyists.
**Sister repos:** `on-hyperwar` (kinetic/strategic), `on-ai-takeover`
(systemic/economic), `on-hyperart` (aesthetic), `on-hypermind` (cognitive/epistemic).
Same ladder method, same tooling (`just lore`, declaim pipeline).

## Install

This repo has no app yet. There is nothing to install.

## Thesis (one sentence)

Proprietary desktop software was never defended by law or genius but by the
labor cost of reimplementation; agent harnesses on amortized compute
collapsed that cost in 2026, the law had always permitted clean-room
reimplementation, and what remains of the moat is physical, procedural and
liability-bound - not informational.

## Origin

First draft: Gemini, chat chain, 2026-10-13, preserved verbatim in
`docs/GEMINI_DRAFT_2026-10-13.md`. First review in `docs/ASSESSMENT.md`
(three cold-open facts corrected, legal frame rebuilt, Level 3 hazard-boxed).

## Chapters (I-X, draft v0.1 in `chapters/`)

I The breach (ArtCraft, 2026-09-30 to 2026-10-11) | II The mechanizers
(Jacquard to the agent harness) | III No moat equation (what the law
actually protected) | IV The stack (headless engine + MCP control plane) |
V Locating the present (living, revision-dated) | VI Thresholds as
attachment points (patents, formats, platforms, liability, certification)
| VII Dark megawatts (amortized silicon and where the analogy breaks) |
VIII The physical ladder (ordered by cost of a physical test: needlecraft
to chips) | IX MetaCraft (autonomy levels L0-L4, the incumbent as test
bench, attachment points) | X The physical firewall +
the book in the corpus. Side: `side-dark-mirror.md` (governance-only).

## Design constraints (normative, see CONTRIBUTING.md)

- Rule 1 Observability: every rung a dateable public fact (commit, release,
  court ruling, price list, datasheet, filing). Private pipelines excluded
  until publicly evidenced.
- Rule 2 Hazard (HARD): institutional facts + governance criteria ONLY for
  offensive-cyber, weapons and illicit-logistics domains. No mechanisms.
- Rule 3 Legal hygiene: never describe a named project's practice in terms
  it does not use about itself ("laundering"). Quote its own words.
- Style: plain declarative, dates first, Kahn-flat, ASCII prose. Treat
  software as a cost structure, not a craft mystique.

## Tooling (ported from on-hyperart at v0.1)

`tools/lorecheck.py` + `just lore`, `tools/declaim.py` + `just declaim`,
`tools/build_site.py` / `build_epub.py` + `just serve` (http://localhost:11026/).
