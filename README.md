# sql-index-prover

![logo](logo.png)

This repository is a **showcase**: it shows real output from real runs. The full skill (script + instructions) is available on Agensi.

## Real proof (real subjects, measured)

Your index might be slowing queries down — and the usual advice ("add an index on that column") never checks. SQL Index Prover measures before you ship: give it a SQLite database and a workload of SELECT queries, and it captures each query's plan and timed median, builds candidate indexes from your WHERE, JOIN, and ORDER BY columns, applies each one to a **copy** of the database, and re-measures plan, time, and storage bytes. Every candidate earns a SHIP or SKIP verdict with the exact reason. A plan that improves on paper but measures 20%+ slower is a SKIP — measured proof overrides plan shape. Finally it tests all SHIP indexes together and reports the total delta. The original file is never touched, proven by SHA-256 in every report.

Real runs shipped with the skill:

- **Generated 200,000-row benchmark (seeded, generator included — benchmark data, not production): SHIP 4, SKIP 5.** Composite `(customer_id, status, created_at)` turns `SCAN + sort` into a SEARCH: **11.772 → 0.016 ms (718.81×, 7,987,200 bytes)**. The boolean `(is_paid)` index is the honest catch: the planner adopts it and the median *worsens* 65.8% (19.899 → 32.983 ms) — **SKIP**, because 2 distinct keys with the top value covering 90.1% of the table means index lookups cost more than the scan. `(created_at)` for ORDER BY + LIMIT: **21.291 → 0.019 ms (1129.59×)**. Join `(total)`: **72.517 → 0.072 ms (1011.83×)**. Combination of the 3 non-redundant SHIP indexes (16,982,016 bytes): total **125.479 → 19.762 ms (6.35×)**, while the unhelpable boolean query is honestly left as a scan.
- **Author's real token-radar database (177 protocols, real queries): SHIP 7, SKIP 1** on plan evidence. `(token_status)` SKIPs with proof: 1 distinct value covering 100.0% of the table. The prover finds `(chain)` inside a `NOT IN` subquery and converts its SCAN to SEARCH (0.101 → 0.075 ms, 1.35×), and removes sort steps with `(implied_value_usd)`. At 177 rows every median is under 0.15 ms, so the listing says plainly: plan changes are the durable evidence at this size, timings are indicative.

Methodology, stated in every report: warm-cache medians of 7 samples (each sample spans ≥20 ms), ANALYZE on each new index, dbstat byte costs, row-fingerprint correctness checks, and a published SHIP rule. Honest limits: write cost not benchmarked, regex-based candidate parser with noted blind spots (expressions, leading-wildcard LIKE), heuristic composite ordering.

## Get the full skill

**→ [Mas Boy's creator profile on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)** — $9.99; the direct listing link replaces this line the moment it goes live.

## Pair it with

Pairs with **SQL Explainer** (read one query and understand what it does and where it hurts — then prove the fix here across the whole workload) and **Test Generator Pro** (generate the tests that lock query behaviour in after the SHIP set lands, while this prover's before/after evidence guards the performance). Run the trio in order: SQL Explainer (understand) → SQL Index Prover (prove) → Test Generator Pro (protect).

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
