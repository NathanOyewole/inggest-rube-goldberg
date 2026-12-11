# Inggest "12 Days of [weird] Workflows" Submission

## Workflow: Toast Bread Rube Goldberg

This workflow toasts bread using all 12 Inngest primitives, each serving a
specific reliability/orchestration purpose.

## Primitives Covered

1. **Durable steps** (Day 1) — Automatic retry with exactly-once semantics
2. **Fail fast** (Day 2) — `NonRetriableError` for permanent failures, `RetryAfterError` for temporary
3. **Invoke** (Day 3) — Decouple with custom retry configs per invocation
4. **Wait for event** (Day 4) — Human-in-the-loop with timeout, zero cost while waiting
5. **Sleep and cancel** (Day 5) — Auto-expiry without polling
6. **Concurrency keys** (Day 6) — Per-key throttling, same key serial, different keys parallel
7. **Throttling** (Day 7) — Pace rate of tool calls/API requests
8. **Debounce** (Day 8) — Debounce rapid event firings
9. **Fan-out** (Day 9) — One trigger → many parallel workers
10. **Priority** (Day 10) — Priority queue for job ordering
11. **Batching** (Day 11) — Group multiple events into one processed batch
12. **Agent Evals** (Day 12) — Built-in test/eval framework for agents

## Submission Details

- **Deployed URL**: To be deployed on Vercel/Netlify/Render
- **GitHub Repo**: `NathanOyewole/inggest-rube-goldberg`
- **Deadline**: December 23, 2026
- **Prizes**: 1st: $3K USD, 2nd/3rd: $2K USD (split), Honorable mentions: CodeTV showcase + Inggest swag

## Pitch

*My workflow toasts bread using all 12 Inngest primitives, each serving a specific reliability/orchestration purpose.*

---

## Local Development

See `skills/inngest-primitives-foundation/` for complete reference on all 12 primitives with code examples, use cases, and integration patterns.

---

## How to Run

1. Clone the repo: `git clone git@github.com:NathanOyewole/inggest-rube-goldberg.git`
2. Install Inggest: `npm i inngest` or use the Inggest platform
3. Create the workflow function using the primitive patterns documented in this repo
4. Deploy to Vercel/Netlify/Render
5. Submit via the Inggest challenge form

---

Generated for the Inggest "12 Days of [weird] Workflows" build-a-thon challenge.
