# Security Audit — agent-browser-clawdbot (matrixy)

Date: 2026-03-26
Audited source: ClawHub `agent-browser-clawdbot@0.1.0`

## Scope

- `SKILL.md`
- skill metadata files (`_meta.json`, `.clawhub/origin.json`)

No executable scripts were present in this package.

## Findings

### 1) Over-broad operational guidance (Medium)
The skill includes many high-impact browser/network/storage operations (`network route`, cookie/storage manipulation, state load/save) without explicit trust boundaries.

**Risk:** users may apply it against untrusted sites/targets and unintentionally perform risky automation patterns.

### 2) Insufficient safety guardrails for data handling (Medium)
Examples encourage extracting page text/attrs broadly, but do not set rules for handling secrets/PII/session data.

**Risk:** accidental collection/logging of sensitive data in workflow outputs.

### 3) Ambiguous command assumptions (Low)
The skill assumes command availability and successful installation flows without fallback checks.

**Risk:** reliability issues and inconsistent behavior across environments.

### 4) Frontmatter spec mismatch (Low)
Frontmatter includes `metadata` in addition to required `name` + `description`. Some skill ecosystems tolerate this, but stricter validators may reject.

**Risk:** portability and validation failures.

## Verdict

- No obvious malicious behavior found.
- Main risk is **operational safety posture**, not code execution.
- Safe to use with stronger constraints and explicit do/don't rules.

## Rewrite Goals

1. Keep full feature coverage (navigation, snapshot, interaction, sessions, state, network, tabs/frames).
2. Add explicit security constraints and trust-boundary checks.
3. Prioritize reference-based interactions and bounded extraction.
4. Add preflight checks and safer defaults.
