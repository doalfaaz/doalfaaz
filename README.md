# Tushar Mehrotra

I build multi-agent AI systems. I also teach psychology and Vedanta online.

## What I'm building: crew (private beta)

**crew** is a native macOS and iOS app with a Rust engine. It runs a team of AI coding agents in parallel, across the AI accounts you already pay for. You describe the work once. A lead agent splits it, writes the briefs and hands each piece to a "mate" in its own git worktree. You review each diff and land the merged result.

- **Engine:** a Rust daemon built from 45 crates. Event journal on SQLite (WAL) with content-addressed blobs, a versioned JSON Schema wire protocol over a Unix socket, and output capture that survives crashes and power loss.
- **Agents:** adapters for Claude Code, Codex, OpenCode, Pi and ACP agents, plus an MCP bridge. Read-only auditor and scoped fixer roles. Live quota readings per account, with work sent to the account that has the most room left.
- **Squads:** one tap fills a crew by coding tool or by model. Strong models take the crucial pieces, fast or free ones take bounded slices.
- **Apps:** SwiftUI on macOS, and an iPhone companion that pairs over TLS with single-use device tokens and can approve or deny requests on your local network.
- **Security:** capability tokens scoped to role, run and task. A sandboxed home for every run. No telemetry.
- **Pace:** 2,300+ commits since late November 2026, with thousands of automated tests across Rust and Swift.

How it's built: [crew case study](https://github.com/doalfaaz/crew-case-study).

## Other tools I've built for my own work

- **Video Editor:** a native macOS app (SwiftUI, with a Python engine) that turns long recordings into edit-ready reels in 9:16, 4:5, 1:1 and 16:9.
- **Content Engine Studio:** a macOS app for drafting Hindi and Urdu poetry into Instagram carousels and posts, with a SQLite store and a release gate suite. Nothing publishes without a confirm.
- **ROI Command Center:** a Chrome extension (Manifest V3) that shows every AI provider's balance, quota window and reset on one dashboard.
- **Small Mac apps:** Note (a menu-bar thought catcher), Launch OS (a fullscreen launcher) and Tracky (an AI token-usage tracker).

These repos are private. I'm happy to walk through any of them.

## How I work

I write the plan, split the work across AI coding agents, and audit every change before it lands. crew is that loop, turned into a product.

## Before this

- **Deloitte:** Business Technology Analyst, 2019.
- **NIT Raipur:** B.Tech, 2019.

## My courses, at [doalfaaz.com](https://doalfaaz.com)

Two courses for the space between knowing and changing.

- **Aham Brahmasmi:** self-inquiry through Vedanta and modern psychology. 10+ hours in 47 chapters, with a 91-page course book.
- **The Psychology of Healing:** why the old reaction still wins after you've named the pattern. 6+ hours, with *My Real Notes*, a 79-page handwritten notes book.
- **Talk to Tushar:** one private hour, one to one, on Google Meet.

I taught Aham Brahmasmi live to 1,000+ students across five batches (2020 to 2023); the first batch of 50 seats sold out in about an hour. Both courses rest on six years of research and 500+ books, from van der Kolk, Maté and Jung to the Gita and the Upanishads.

I also write poetry as Do Alfaaz: 245K followers on Instagram and close to a million on Facebook.

## Stack

Rust · Swift and SwiftUI · SQLite · Python · TypeScript · Shell · LLM agents (Claude Code, Codex, ACP, MCP)

## Find me

[doalfaaz.com](https://doalfaaz.com) · Instagram [@doalfaaz](https://instagram.com/doalfaaz)
