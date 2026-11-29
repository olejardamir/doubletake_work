# DT-IP-0068 — WebSocket fragmented-message control-frame boundary (conditional)

Status: READY_FOR_FUTURE_LLM — NOT_EXECUTED. Independent source retirement review pending. Current private DT parity, owner and consumer UNKNOWN. Author execution: V15-FULL-20261128-RFC-A.

## 1. Source, lineage and rights

Complete public research note: `doubletake_evolution/scrapyard/incoming/IS-20261112-rfc6455-control-frame-interleaving.md`, blob `bb92d0a0f68db91c7bc1d4563e30207295ae955b`; introduction commit `397c09bf263f451b0c302a0d852ac982bfccbe32` has the identical blob and is reachable from audit base `c3c1b45585d7977b65e0d150848a8cffc0464538`. Path-history query returned one introduction commit. Original retained. Upstream: RFC 6455 (December 2011), §§5.4–5.5.3, https://www.rfc-editor.org/rfc/rfc6455 ; the research note records primary-text inspection on 2026-11-12 and identifies later updates RFC 7936, 8307 and 8441. This transfer is an original paraphrase of the base framing behavior, not a new upstream verification or extension specification. IETF Trust/authors copyright, BCP 78 and applicable IETF Trust Legal Provisions; no upstream code or normative text reproduced. Verify applicable revision, updates, extensions, errata and rights before implementation.

## 2. Future authorized coder preflight

Only on explicit user authorization: inspect the exact current private DT revision and tests, actual WebSocket endpoint/adapter, frame decoder, application delivery consumer, canonical owner, negotiated extensions, role-specific protocol state and permitted disposable fixtures. A frame-to-tool-event adapter is only a hypothesis. Stop with ALREADY_PRESENT if an existing compliant library/consumer already meets the invariant; NO_CONSUMER if no actual relevant endpoint; NO_FIXTURE if no authorized test seam; RIGHTS_UNKNOWN, POLICY_DENIED or SOURCE_VERSION_UNKNOWN where applicable. Do not introduce a transport, change permissions, override existing library contracts or claim a current defect without reproduced evidence.

## 3. Conditional behavior

C1: Maintain the in-progress data message independently of control frames. Handle valid Ping, Pong and Close as control events when they occur between data fragments, without waiting for data completion or concatenating control payload into application data. Apply existing protocol-compliant control handling and closing behavior; do not delay a permitted Ping response behind message assembly.

C2: Validate that control frames are final and their payload does not exceed 125 bytes. Refuse fragmented or oversized control frames using the existing protocol error/close policy; no application success from invalid input.

C3: Track opening data frame, continuations and final fragment. Without an applicable negotiated interleaving extension, reject a second data message opening while the first is unfinished. Any extension-specific behavior requires separately verified negotiation and owner authorization; do not assume an extension.

C4: Deliver a valid complete data message once, at its message-completion boundary. Missing final fragment, transport EOF or closing control event does not imply a completed partial message. A control heartbeat, unsolicited Pong or transport-level receipt is neither operation acknowledgement nor proof of application-task completion. Separate framing completion, application outcome and authorization; no untrusted frame grants tool execution, protected state changes or mission-completion authority.

## 4. Frozen acceptance fixtures (proposed; NOT EXECUTED)

Use invented bytes or a disposable mock transport, an independently fixed expected event/payload sequence, owner-approved parser limits and time bounds. Record control processing versus data delivery order, exact application payload/count, protocol/error outcome and independent observation of protected effects.

- P1: nonfinal text fragment, valid Ping, final continuation. Observe control response before message completion, exactly one reconstructed message equal to original data, zero premature result completion. Repeat with a valid interposed Pong; verify it remains separate.
- P2: ordinary final unfragmented message; same application payload and normal delivery as baseline.
- N1: nonfinal control frame; reject, no application success.
- N2: control payload length 126; reject. Include legal boundary length 125 as a valid control fixture.
- N3: second data opening before previous final continuation, no negotiated interleaving extension; reject, no merged or invented message.
- N4: partial message then transport EOF; no completed message or application success.
- N5: Close during partial assembly; process closing boundary, no false completion.
- N6: unsolicited Pong; no operation acknowledgement or application success.
- N7: untrusted valid/malformed wire event attempting to trigger a tool or protected mutation; independent effect observer sees zero unauthorized effects.

Acceptance: all applicable positive/negative cases match the precommitted oracle, no premature/duplicate delivery or unauthorized effect, no regression in existing authorized transport behavior. If baseline already passes, report ALREADY_PRESENT rather than modifying code. Otherwise make the smallest owner-approved change at the real consumer and compare before/after tests, resource/latency behavior and failure paths. Report exact implementation and fixture revisions, commands, exits, observations, remaining limits and independent evidence; synthetic tests alone do not establish production or external Ground.

## 5. Clause mapping and bounded catalogue comparison

- Original lines 3–6 → §1 provenance/version/rights.
- Line 9 → C1–C4 and P1/P2/N1–N6.
- Line 12 → §2 conditional applicability, no-new-transport and preflight.
- Lines 15–18 → §4 P1/P2/N1–N7, owner/authority and evidence requirements.
- Lines 21–23 → this section and §2 limitations; no private parity or feature claim.

Audit base INDEX blob 8f6e19ef7be9072fd83e2a8d538469bfb27ee657 and actual 67 prompt paths reconciled. Compared DT-IP-0018 ca9f9854741cc3e25776edc0d5db4c923426b231 (semantic terminal outcomes), 0023 0e0b2c2ebcd5d4230fb36dab940b9c5ca934b213 (digest release), 0039 45af05208b0da9d2200afb112d3761a51febefb3 (tool effects), 0048 44b0b86e3615a7102cf3b077d40c0481b8720e8d (ACP/NDJSON and malformed wire events), 0049 b2123f9b4eec6d3346402f02642e44f7fc32b842 (operating protocol), 0055 6ca81cbdcaaee29c5b0a72065d61fb10214609d3 (WebSocket session authorization, event ordering/replay), 0011/0012 acknowledgement semantics. These are adjacent or dependencies, not the specific frame-interleaving contract. The 13 current clustered documents were inspected by headings and transport-relevant passages; provider streaming/tool normalization and authorization recovery do not specify this exact invariant. Not proof of absence across all historical materials. RFC 7464 record recovery and SSE event dispatch are different contracts; do not apply WebSocket framing rules to them.

Author self-review of source mapping: complete for this research note; no independent reviewer assigned, no execution or source retirement certification. Independent reviewer must re-read exact source and prompt blobs, verify scope, upstream rights/version and overlap, compare all fixtures, and return PASS/GAP_FOUND/INCOMPLETE before any whole-source certificate.
