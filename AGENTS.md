# Dream Job Blueprint Repository Instructions

## Repository Purpose

This repository is the canonical product repository for The Dream Job Blueprint.

It is product-first, not technology-first.

The repository exists to help define, package, deliver, market, and ship a product that customers will happily purchase and use.

## Product Authority

The approved Version 1 source documents are located under:

`docs/source/approved-v1/`

They contain:

- member-facing curriculum
- internal curriculum design notes
- technology-agnostic product requirements

The approved member content and Product Requirements are the current product authority.

Do not silently rewrite, reinterpret, shorten, or expand approved curriculum.

When documents conflict:

1. Approved Product Requirements govern product behavior.
2. Approved member content governs the learning experience and member-facing voice.
3. Design notes explain rationale but are not member-facing requirements.
4. Legacy documents are historical references and are not authoritative.

Report unresolved authority conflicts rather than guessing.

## Current Product Direction

The completed product contains:

- Start Here
- Part 1 — Direction
- Part 2 — Positioning
- Part 3 — Professional Presence
- Part 4 — Opportunity Intelligence
- Part 5 — Professional Conversations
- Part 6 — The Offer & The Decision
- Part 7 — The Career System

The product is no longer bound to the former “Mission Control” concept.

Treat “Mission Control” as a provisional legacy term unless a future approved decision restores it.

Do not assume the companion experience must be:

- a dashboard
- a SaaS application
- an LMS
- an AI-first product
- a subscription

The finished product and customer transformation must determine delivery.

## Core Principles

- Sell the customer transformation, not the feature set.
- Preserve member ownership and portability.
- AI prepares; the member performs; the member decides.
- Prefer simplicity.
- Complexity requires explicit customer value.
- Avoid recurring operating costs unless they create recurring customer value.
- Version 1 must be commercially viable and practical to launch.
- Do not introduce scope that delays revenue without a compelling reason.

## Working Rules

- Work only in the active branch and worktree.
- Do not inspect or copy from other branches unless explicitly instructed.
- Preserve source documents before restructuring them.
- Do not delete historical material; archive it with an explanation.
- Keep product, marketing, experience design, and implementation artifacts distinct.
- Make repository navigation understandable to a new contributor.
- Before large changes, state the proposed plan and affected files.
- Commit and push completed assignments when explicitly instructed.

## Repository Guidelines

## Project Structure & Module Organization

This repository is the product-first source of truth for the Dream Job Blueprint curriculum, product architecture, and companion experience. The root currently contains `README.md`, which defines the project purpose. Keep foundational product documentation near the root. As content grows, group related material in clearly named directories such as `curriculum/`, `architecture/`, or `docs/`; avoid creating technology-specific structure before the product requires it.

## Build, Test, and Development Commands

There is currently no build system, application runtime, dependency manifest, or automated test suite. Most contributions are Markdown changes. Before submitting work, use:

- `git diff --check` — detects trailing whitespace and malformed patch spacing.
- `git diff -- README.md AGENTS.md` — reviews documentation changes in context.
- `git status --short` — confirms that only intended files changed.

If executable code is introduced, add its setup, run, lint, and test commands to this guide in the same pull request.

## Coding Style & Naming Conventions

Write concise Markdown with descriptive ATX headings (`#`, `##`) and short paragraphs. Use sentence case for headings and backticks for commands, filenames, and directory names. Prefer plain language centered on learner outcomes and product intent. Name new files and directories with lowercase kebab-case, for example `learner-journey.md`. Preserve the repository's product-first principle: software should implement the product definition, not replace it.

## Testing Guidelines

No test framework or coverage threshold is configured. For documentation changes, verify links, heading hierarchy, spelling, and rendered Markdown. Any future code should include tests alongside the relevant feature and document the framework and test naming convention here.

## Commit & Pull Request Guidelines

The existing history uses a short, imperative, sentence-case commit subject, such as `Add purpose section to README`. Follow that pattern and keep each commit focused. Pull requests should explain the product or learner-facing reason for the change, summarize affected documents, and link relevant issues. Include screenshots only when visual presentation changes. Call out unresolved decisions, assumptions, and any follow-up implementation work.

## Security & Configuration

Do not commit credentials, private learner data, or environment-specific secrets. Use redacted examples and document any future configuration through checked-in example files rather than real values.
