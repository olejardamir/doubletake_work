# DT-IP-0069 — RFC 7464 JSON text sequence scalar truncation and recovery gate (conditional)

Status: READY_FOR_FUTURE_LLM — NOT_EXECUTED. Independent source retirement review pending. Current private DT parity, consumer and owner UNKNOWN. Author execution: V15-FULL-20261128-RFC-A.

## 1. Source and rights

Complete public note `doubletake_evolution/scrapyard/incoming/IS-20261112-rfc7464-json-sequence-truncation-canary.md`, blob `308e056e69877993c4cb277003de283feb2cd0b8`, introduction commit `5d57f2c4fe6d5c9a1167245f860d4e2eb8c5a0f3` contains the same blob and is reachable from `c3c1b45585d7977b65e0d150848a8cffc0464538`. Path-history query returned one introduction commit. Original retained. Upstream: Nicolas Williams, RFC 7464, February 2015, Proposed Standard, §§2.1–2.4 and 3, https://www.rfc-editor.org/rfc/rfc7464 . Source note reports primary-text inspection 2026-11-12, not independent fresh upstream inspection in this execution; verify applicable errata/version before implementation. Copyright 2015 IETF Trust/authors, BCP 78 and IETF Trust Legal Provisions; code extraction has Simplified BSD notice requirements. This is original paraphrase; no RFC code or normative prose copied. No permission to import code presumed.

## 2. Mandatory future authorized preflight

A separately authorized coder must inspect the exact current DT source/tests and permissions, actual existing application/json-seq consumer or explicitly equivalent RS-delimited contract, owner, parser/version and current behavior. Check upstream revision and rights and approved disposable fixtures. STOP: ALREADY_PRESENT, NO_CURRENT_CONSUMER (NO_CONSUMER), NO_AUTHORIZED_FIXTURE (NO_FIXTURE), RIGHTS_UNKNOWN, POLICY_DENIED, or unverified protocol equivalence. Do not introduce a new runtime/transport, apply this contract to arbitrary JSON, SSE, NDJSON or generic tool outputs, install code, touch protected state or claim a current DT defect without evidence.

## 3. Conditional interface and invariants

J1: For an applicable sequence, preserve UTF-8 encoding, record separator byte 0x1E preceding each element, and encoder LF 0x0A termination. At malformed/truncated input, recover at the next valid RS boundary when permitted by the RFC recovery contract, record the individual parse failure explicitly, and keep recovered valid element delivery distinct from sequence-wide success.

J2: For a top-level number or literal true/false/null, require trailing JSON whitespace as an independent completeness witness. Drop a potentially truncated value that lacks this witness even if a generic JSON parser can parse its prefix. EOF and next RS without whitespace are not witnesses. Do not impose this extra scalar check indiscriminately on self-delimiting elements.

J3: The sequence format has no terminal stream marker; validity of the last element, EOF or successful recovery is not proof all intended elements arrived. Track element outcome and stream-level completeness separately. Missing overall evidence yields UNKNOWN/INCOMPLETE rather than a fabricated successful sequence.

J4: Framing supplies no cryptographic integrity, authenticated provenance or authorization. Parser disagreement, partial acceptance and skipped records must not be silently elevated to trusted application evidence or trigger effects. Apply existing owner-approved provenance, integrity and permission checks separately, fail closed when required evidence is absent.

## 4. Frozen disposable acceptance matrix (NOT EXECUTED)

Use invented UTF-8 byte sequences, fixed independent expected event/failure results and an owner-approved consumer fixture; record each record verdict, recovery boundary, delivered values, warnings, overall status, authorization and observable effects. RS and LF below mean single bytes, not printable names.

- P1: RS + valid object + LF; accept object once.
- P2: RS + valid top-level number + LF; accept number once. Repeat with true/false/null and permitted trailing JSON whitespace.
- P3: malformed record then RS + valid record; record first failure, recover and accept valid record without asserting complete stream.
- N1: RS + 123 + RS without intervening JSON whitespace; drop first number as potentially truncated, even if syntax looks valid.
- N2: RS + true at EOF without whitespace; drop; also cover false, null and final number lacking witness.
- N3: malformed/truncated record then valid record; neither suppress original failure nor assert false sequence completeness.
- N4: syntactically valid last element or clean EOF, no independently established terminal contract; no sequence-wide completion claim.
- N5: partial record or parser disagreement presented as authenticated/authorized evidence; do not grant trust or protected effects, record reason.

Pass only if all applicable fixed expected element verdicts, recovery and completeness distinctions match, no unauthorized effect and no regression on valid sequence input. Record exact fixture bytes/digests and consumer/test revisions, baseline and candidate commands/exits, parsed results, warnings, independent effect observations and limits. Existing compliant behavior means ALREADY_PRESENT; otherwise only a minimal owner-approved consumer fix, never an invented result or self-declared production Ground.

## 5. Source mapping and bounded deduplication

Lines 3–4 → §1 status/provenance/version/license; line 7 → J1/J3, P1/P3/N3/N4; line 8 → J2, P2/N1/N2; line 9 → J4/N5 and failure retention; line 12 → §2 protocol applicability, owner and stop rules; lines 15–18 → §4 complete test matrix, independent oracle and safe scope; line 21 → this section's overlap and limits.

Live INDEX blob 8f6e19ef7be9072fd83e2a8d538469bfb27ee657 and actual 67 prompt paths reconciled. Compared DT-IP-0018 ca9f9854741cc3e25776edc0d5db4c923426b231 (semantic completion), DT-IP-0023 0e0b2c2ebcd5d4230fb36dab940b9c5ca934b213 (HTTP digest/trailer), DT-IP-0027 e8f061ab07496ae8eff694921a286675ebf36142 (structured field revision), DT-IP-0048 44b0b86e3615a7102cf3b077d40c0481b8720e8d (ACP NDJSON and malformed wire inputs), DT-IP-0055 6ca81cbdcaaee29c5b0a72065d61fb10214609d3 (event/replay). These do not specify the RS scalar whitespace canary. Inspected headings and transport-relevant passages of all 13 clustered documents, including provider streaming and semantic-provider recovery; generic partial JSON and streaming controls are adjacent but do not supply this record-specific invariant. This bounded comparison is not a proof of absence throughout all historical materials. RFC 6455 fragmented-message framing is distinct.

Author self-review: source note requirements mapped, no independent verdict or execution. Separate reviewer must inspect actual pinned source/prompt, confirm source rights/version and deduplication, check all positive and negative fixtures and return evidence-backed PASS/GAP_FOUND/INCOMPLETE. Retain original pending independent whole-source certification.
