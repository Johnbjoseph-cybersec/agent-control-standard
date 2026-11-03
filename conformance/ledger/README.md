# ACS v0.1.0 normative-requirement ledger (draft)

Working draft for [#33](https://github.com/GenAI-Security-Project/agent-control-standard/issues/33). Location and format are open questions on that issue; this branch exists so reviewers can read the rows.

`requirement-ledger.csv` has one row per normative sentence (MUST, MUST NOT, REQUIRED) in `docs/spec/` at integration `bba1b84`.

| Column | Meaning |
|---|---|
| `req_id` | `ACS-<DOC>-NNN`, document and sequence. May move to section anchors (see #33). |
| `keyword`, `text` | The normative keyword and the exact sentence. |
| `file`, `line`, `section` | Where the sentence lives. |
| `role` | Who must satisfy it: guardian, client (Observed Agent / framework), adapter, deployment, emitter, approver, audit consumer, both parties, or spec-level. |
| `profile` | ACS profile the row belongs to when the text names one (Core, Trace, Inspect, Inspect-Dynamic, Provenance, Crypto, Audit). |
| `condition` | Applicability condition. Blank means the row always applies to the role. |
| `impl_location`, `tests_positive`, `tests_negative` | Not yet filled. |
| `status` | `unassessed` for every row in this draft. |

## Counts

- 105 rows; 45 conditional; 29 name a profile.
- Roles: guardian 45, client 18, deployment 15, emitter 8, both parties 8, adapter 3, audit consumer 2, spec-level 2, approver 1, guardian+approver 1, guardian+client 1, summary 1.

## Findings while building it

1. **SPECIFICATIO-054** ("ACS MUST be deployable across IDE, SaaS, on-prem ...") is a design goal with no testable target for an implementation. It should be non-normative, or name what a test would check.
2. **Section 12.2 (agent layer)**: four MUSTs sit in a section marked OPTIONAL for v0.1.0. The ledger records them as conditional on an agent layer being present; the spec could say so in the sentences themselves.
3. **SPECIFICATIO-052/053** are one requirement split across a sentence boundary (replay window and duplicate `request_id`); a test should treat them as one.
4. **CONFORMANCE-008** describes what Core conformance guarantees rather than a behaviour, and **CONFORMANCE-016** restates 002 to 004. Both are kept for traceability and marked as not separately testable.
5. Conditional rows (MODIFY, ASK routing, archival, hybrid signatures, MCP) need the applicability column resolved before a CI guard can tell "no test" from "not applicable".
