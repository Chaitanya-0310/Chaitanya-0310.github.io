---
title: "Why Every Big Tech Company Is Moving to Rust"
date: 2026-11-22s 12:00:00 -0500
categories: [Systems, Rust]
tags: [rust, performance, memory-safety, migration, ai]
description: "Anthropic, Bun, Cloudflare, Discord, Google, AWS, and GitHub are rewriting core systems in Rust. Here's why — with the numbers."
image:
  path: /assets/img/rust-hero.png
  alt: "Pixel art CRT terminal showing PY → RS with a crab on the monitor"
---

![Pixel art of a CRT terminal showing "PY → RS" with a crab on the monitor and PY/RS floppy disks](/assets/img/rust-hero.png)

In November 2026, Anthropic published a post-mortem that would have sounded absurd two years ago: they rewrote their Messages API — the front door to Claude, handling traffic that grew ~1,800x since early 2024 — from Python to Rust, with AI agents doing most of the coding, and shipped it with zero downtime. The result: **~70% less CPU per request** and **~20% faster median time to first token**.

A few months earlier, Bun's creator Jarred Sumner ported all **535,496 lines of Zig** to Rust in **11 days**, again leaning on Claude.

These aren't isolated stunts. They're the latest entries in a decade-long pattern: when a company hits the wall on performance or memory safety, Rust is increasingly where they land. This post walks through what Rust actually gives you, and the biggest production migrations that prove it — with the published numbers.

## What Rust actually offers

Strip away the hype and Rust makes two promises at once, and this combination is the whole story:

**1. C-level performance without a garbage collector.** Rust compiles to native code, has no GC pauses, and gives you precise control over memory layout. For services handling millions of requests, that translates directly into smaller cloud bills and lower latency.

**2. Memory safety enforced by the compiler, not by discipline.** Use-after-free, double-free, data races, buffer overflows — in safe Rust these are compile errors, not production incidents. Microsoft and Google have both reported that roughly **70% of their serious vulnerabilities** are memory-safety bugs. Rust deletes that entire category at build time.

Every other language makes you pick one of these. C/C++ give you speed and a CVE feed. Python/Java/Go give you safety at the cost of a garbage collector or interpreter overhead. Rust is the first mainstream language that refuses the tradeoff.

![Retro GUI dashboard pixel art showing CPU usage dropping 70% after optimization](/assets/img/rust-performance.png)

## Anthropic: Python to Rust, ~70% less CPU

**The system:** The Messages API — every Claude request from customers, Claude Code, and Cowork flows through it.

**Why migrate:** Built in Python in 2023 as "basically a request forwarder," it accumulated real machinery by late 2025: validation, prompt building, tokenization, safety classifiers, token sorting, streaming, billing. Python added overhead at every step, on every token, at 1,800x the original traffic.

**The failed experiment first:** They tried the standard advice — rewrite only the hot path (model-output parsing) in Rust and call it from Python. It saved 8–10% CPU, but each token now crossed the Python↔Rust boundary three times. The incremental win didn't justify the complexity, which made the case for going all the way.

**The hard part wasn't code, it was trust.** Claude wrote the first Rust version in about a week. The real problem: the Python API kept changing, Claude's replies are nondeterministic, and privacy rules meant they couldn't read customer requests. Their solution was to turn production into the verifier — shadowing live traffic through both versions, comparing "fingerprints" of differences (byte positions and lengths, never content), and dispatching agents to fix each distinct bug. Human review stayed the final gate.

**Result:** ~70% less CPU per request, ~20% faster median time to first token, no downtime, no feature freeze.

Source: [Anthropic — Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)

![Pixel art knight with a gear-and-crab shield deflecting crash bugs away from a server fortress](/assets/img/rust-memory-safety.png)

## Bun: Zig to Rust, 535K lines in 11 days

**The system:** Bun, the all-in-one JavaScript runtime/toolkit (runtime, bundler, package manager, test runner) with 22M+ monthly downloads. Anthropic acquired it in December 2025.

**Why migrate — stability, not speed:** Zig gives you manual memory management. JavaScript (which Bun hosts) is garbage-collected. Constantly passing objects between those two worlds produced a relentless stream of use-after-free crashes, double-frees, and leaks — Jarred lists over a dozen from a single release, across `node:zlib`, `node:http2`, `Buffer`, and TLS. ASAN, 24/7 fuzzing, and leak tests caught bugs only *after* they were written.

**Why Rust:** In safe Rust, that entire bug class is a compiler error. "Compiler errors are a better feedback loop than a style guide."

**How:** A manual rewrite would've frozen development for a year. Instead: a `PORTING.md` mapping Zig→Rust patterns, a `LIFETIMES.tsv` analyzing struct ownership, then ~50 parallel Claude workflows — one implementer, two adversarial reviewers per file (the reviewers only see the diff and are told to find what's wrong), a fixer applying feedback. Bun's test suite is written in TypeScript, so the same million-assertion suite judged both versions unchanged.

**Result:** The full port in 11 days, 6,502 commits, peak throughput ~1,300 lines/minute — with every line double-reviewed.

Source: [Bun — Rewriting Bun in Rust](https://bun.com/blog/bun-in-rust)

## Cloudflare: replacing NGINX with Pingora

Cloudflare built **Pingora**, an in-house Rust HTTP proxy, to replace its NGINX-based infrastructure. It now serves **over 1 trillion requests per day** using roughly **a third of the CPU and memory** of the previous stack. Cloudflare later open-sourced Pingora as a general framework for building network services, and in 2025–2026 kept going — rewriting its FL2 proxy and porting the TypeScript compiler itself to Rust.

Source: [Cloudflare — How we built Pingora](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)

## Discord: killing GC latency spikes

Discord's **Read States service** — tracking which messages you've read across every channel, for 11M+ concurrent users — was written in Go. Under load, Go's garbage collector produced latency spikes severe enough to force restarts. The 2020 Rust rewrite eliminated the spikes entirely and improved latency, CPU, and memory. Discord has since gone much further: in November 2026 its CTO announced a full desktop client rewrite in Rust (codename Phoenix), dropping Electron.

Sources: [Discord — Why Discord is switching from Go to Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust), [halyph — Big Rust Rewrites](https://halyph.github.io/blog/2026/2026-11-28-big-rust-rewrites/)

## Google Android: memory bugs fall off a cliff

Google took the opposite approach to rewriting: no rewrites at all. Since 2019, **new** Android code goes into memory-safe languages — largely Rust (~5 million lines so far) — while old C/C++ code is left alone. The result is the cleanest data in the industry:

- Memory-safety vulnerabilities fell from **76% of all Android vulnerabilities in 2019 to under 20% in 2025**
- Absolute count: **223 bugs in 2019 → under 50 in 2024**
- Across ~5M lines of Rust: an estimated **0.2 vulnerabilities per million lines** — a **~1000x lower density** than Android's C/C++ code

Google has since shipped Rust in the Linux kernel's Binder driver (headed to billions of devices), Chrome's font engine (replacing FreeType), and the PNG decoder.

Source: [Google Security Blog — Rust in Android: move fast and fix things](https://blog.google/security/rust-in-android-move-fast-fix-things/)

## AWS: Rust underneath the cloud

AWS built **Firecracker** — the microVM technology that runs every Lambda invocation and Fargate container — in Rust, and open-sourced it in 2018. Rust also powers **Bottlerocket**, AWS's container-host OS, and performance-sensitive components of S3 and EC2. When the company renting you compute chooses a language for the layer under everything it sells, that's a signal.

Source: [AWS — Firecracker](https://firecracker-microvm.github.io/)

## GitHub: Copilot's agent runtime

In 2026, GitHub migrated the **Copilot agent runtime** from TypeScript/Node.js to **~832,000 lines of Rust** across 128 PRs in about 14.5 weeks — also AI-agent-assisted. Reported result: session lifecycle operations dropping from **5.25 seconds to ~55 milliseconds**.

Source: [halyph — Big Rust Rewrites, 2025–2026](https://halyph.github.io/blog/2026/2026-11-28-big-rust-rewrites/)

## The pattern behind the moves

| Company | Moved | From | Why | Headline result |
|---|---|---|---|---|
| Anthropic | Messages API | Python | CPU cost at 1,800x traffic | ~70% less CPU/request |
| Bun | Entire runtime | Zig | Memory-safety bug stream | 535K lines, 11 days |
| Cloudflare | Edge proxy | NGINX (C/Lua) | Performance + safety | 1T req/day, ⅓ resources |
| Discord | Read States | Go | GC latency spikes | Spikes eliminated |
| Google | New Android code | C/C++ | Vulnerability reduction | 76% → <20% memory bugs |
| AWS | Lambda infra | — | Isolation + efficiency | Firecracker microVMs |
| GitHub | Copilot runtime | TypeScript | Latency | 5.25s → 55ms |

Three trends tie these together:

1. **The migrations are about different pain, same cure.** Anthropic and Cloudflare moved for CPU/efficiency. Bun, Google, and Microsoft moved for memory safety. Discord moved for latency predictability. Rust is the rare answer to all three.

2. **New code is the default on-ramp.** Google's data shows you don't need a rewrite: just stop writing new C/C++/Python for hot paths and the vulnerability and cost curves bend on their own.

![Retro desktop pixel art of an AI code assistant reviewing diffs across overlapping GUI windows](/assets/img/rust-ai-agents.png)

3. **AI agents killed the rewrite objection.** The classic argument against Rust was that big rewrites take years of frozen development. Anthropic, Bun, and GitHub all shipped in weeks-to-months in 2026 because generation is no longer the bottleneck — **verification is**. Each team's real engineering effort went into tests, shadowing, and adversarial review loops that could prove the new system behaved like the old one.

## Should you care?

If you write Python services that are starting to hurt at scale (Anthropic's situation), or you maintain anything in C/C++ where a memory bug is a security incident (Bun's and Google's situation), the industry has now run the experiment for you — repeatedly, in production, at trillion-request scale. Rust isn't the future anymore. As of 2026, it's the incumbent at the bottom of the stack, and the tools to get there are better than they've ever been.

---

*Further reading: [Anthropic's migration post](https://www.anthropic.com/research/migrating-api-to-rust) · [Bun's rewrite post](https://bun.com/blog/bun-in-rust) · [Cloudflare Pingora](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/) · [Google Android data](https://blog.google/security/rust-in-android-move-fast-fix-things/)*
