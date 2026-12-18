# Project Profile

**Generated**: 2026-12-17
**Repository**: genai-curriculum

## Domains

- Documentation / Curriculum Design — Markdown-only repository; root `README.md` and faculty-facing `PRIMER.md`, plus brainstorm folder `docs/brainstorm/cs-curriculum-genai-era/` with a README roster index, `overview.md`, `risks.md`, 18 expectation deep dives, and 13 local decision records
- Decision Records — `decisions/college-NNNN-*.md` (Context, Decision, Consequences, Session); local series with the `college-` prefix, not ADRs (college-0001)

No code domains detected (no manifests, source directories, infrastructure, or data layer).

## Tech Stack

- **Language**: Markdown (prose only)
- **Runtime**: N/A
- **Framework**: DevArch workflow (`.devarch/descriptor.json`, version 9.8.1, capability: base)
- **Data layer**: N/A
- **Messaging**: N/A
- **Test framework**: None
- **Test command**: NONE — docs-only repository: Markdown curriculum content with no code, manifest, or test suite
- **Build tool**: None
- **Package manager**: None
- **CI/CD**: None
- **Monorepo**: No

## Conventions

- **Test location**: N/A
- **Test naming**: N/A
- **Source structure**: root `README.md` (repository map) and `PRIMER.md` (five-minute faculty introduction); `docs/brainstorm/<topic>/` with `expectations/<slug>.md` (one per candidate expectation, fixed deep-dive template) and `decisions/college-NNNN-<title>.md`
- **TypeScript strict mode**: N/A
- **Import style**: N/A
- **Documentation standard**: `always` (descriptor `documentationStandard`)

## Mutation Signatures

No code domains were detected, so there are no mutation patterns to verify.

### Documentation / Curriculum Design
- **Mutation calls**: N/A (file edits to Markdown only)
- **Reporting without mutation**: N/A
- **Test assertions — verify**: N/A; consistency checks instead: the brainstorm README roster matches `expectations/` files, decision records are numbered sequentially, and links in `README.md` and `PRIMER.md` resolve
- **Test assertions — insufficient**: N/A

## Notes

- Extracted on 2026-10-28 from the DevArch repository; earlier history lives there.
- Decision records here are local (prefix `college-`) and do not govern DevArch (college-0001).
- `PRIMER.md` (added in commit 01cf784) is written for faculty in general; the root `README.md` points new readers to it first. It was first addressed to DePaul University, but that inquiry had drawn no reply by 2026-12-17 and the owner chose to assume no interest, so the DePaul framing was removed.
- The root `README.md` describes the roster as "nineteen candidate expectations" while `expectations/` holds 18 deep dives. This is not a defect: Security and Authorization are two candidates that share one file, `security-and-authorization.md`.
- `docs/context/archive/` exists locally and is untracked; it holds only one archived events log (`.devarch-events-2c8a12.jsonl`).
