# Aurora KSK Development Guide (Draft)

This guide translates the KSK spec into a buildable plan: components, configuration, integration hooks, and AI-execution guidance. Pair this with `docs/ksk_architecture.yaml` and the upstream spec pack for schemas and OpenAPI.

## 1) Scope and priorities (MVP first)
- Ship `/authorize`, `/execute`, `/revoke`, `/heartbeat` with signed receipts (no anchors yet).
- Provide a CLI that renders human-readable consent screens, signs budgets (CBOR + Ed25519), and issues revocations.
- Enforce red-lines (`no_minors`, `no_coercion`, `no_doxxing`, `no_weapons_control`) and refuse requests even if budgeted.
- Log every task with a Receipt (inputs/actions/outputs hashed with blake3) signed by agent + node.

## 2) Components to build
- **API Gateway**: mTLS termination, auth, rate limits; forwards to control service.
- **Control Service**: validates budgets, enforces traffic-light state, executes tasks, emits receipts.
- **Consent Service/UI**: human-readable approvals, collects N-of-M signatures, one-tap revoke.
- **Ledger Service**: append-only receipts, budget store, revocation index, anchor batching (later).
- **Telemetry Service**: ingest `/heartbeat`, maintain aggregates, expose health to ops.
- **Dispute Service** (phase 2): dispute intake, escrow accounting, verdict posting.
- **Anchor Worker** (phase 2): batches receipt hashes; submits OP_RETURN on regtest/signet.

## 3) Data contracts (reuse from spec pack)
- **OpenAPI**: `openapi/ksk_openapi_v1.yaml`.
- **Schemas**: `schemas/ksk_policy_schema_v1.json`, `schemas/node_health_probe_schema_v1.json`.
- **Budgets**: CBOR envelope with fields from spec (scope, limits, expiry, owners, revokers, n_of_m, duty_flags, signature).
- **Receipts**: include `receipt_id`, `task_ref`, `budget_id`, `inputs_hash`, `actions[]`, `outputs_hash`, `outcome`, `log_pointer`, `attestations`, optional anchor info.

## 4) Configuration points
- **Keys**: Ed25519 (principal_pub, agent_pub, node_pub); secp256k1 for `btc_spend_pub`. Support rotation + revocation list.
- **Storage**: receipts append-only log + indexed store; budgets + revocation list; telemetry retention (Window ≤30d, Porch aggregates).
- **Consent UI**: display scope/limits/expiry/revokers/logging on/off/N-of-M meter; one-tap revoke invalidates `budget_id`.
- **Traffic-light state**: green/yellow/red; triggers per spec (e.g., 3+ failures in 10m → yellow; red-line attempt → red).
- **Visibility lanes**: default Porch; Mirror/Window/Beacon only on explicit consent; enforce retention bounds.
- **Wallets**: hot wallet holds epoch budget; cold wallet holds reserves; PSBT/Taproot spends for k3 transfers.

## 5) Integration hooks
- **GitHub/GitLab**: k3 merge actions require budget + N-of-M; enforce via PR checks; post Receipts as comments.
- **Ticketing (Jira/helpdesk)**: use `task_ref`; post Receipt link/log_pointer back to ticket.
- **Storage**: `log_pointer` to s3:// or ipfs://; ensure redact/seal policies.
- **Anchoring**: batch receipts to OP_RETURN (regtest/signet first); store txid + merkle proof.
- **Escrow**: defense bond pre-funded; claimant bond on dispute; route payments on verdict.

## 6) Environments and infra
- **Local dev**: docker-compose with control_service (Node/Go), postgres/sqlite, consent UI, regtest bitcoind, mock mailbox for receipts.
- **Staging**: k8s/Nomad; Postgres; s3-compatible blob; signet for anchors; mTLS between services.
- **Prod**: HA Postgres; split hot/cold wallets; offline signing for anchor batches; backups and replay tests for receipts.
- **Observability**: metrics (latency, auth failures, revocations, red-line denials, anchor batch health), structured logs keyed by `receipt_id`, alerts on traffic-light shifts and revocation propagation lag.

## 7) AI prompt-style execution rules
- Classify request as k1/k2/k3; deny if no budget or violates `duty_flags`.
- For k3: require budget token + N-of-M signatures; show remaining signers in UI.
- Before execution: hash inputs (`inputs_hash`), record intended plan/actions; include in Receipt.
- After execution: hash outputs (`outputs_hash`), emit Receipt signed by agent + node; push `log_pointer`.
- On failure: auto-open repair issue with Receipt; notify revokers; consider raising to yellow/red.
- On red-line attempt: deny, log, set state red; require human review to reset.

## 8) Development milestones
- **MVP (Weeks 0–2)**: control_service + consent CLI; /authorize, /execute, /revoke, /heartbeat; receipts signed; red-line enforcement; table-top and red-line denial tests.
- **Phase 2 (Weeks 2–4)**: /dispute, /verdict, escrow plumbing; anchor worker on regtest; dispute lifecycle tests; anchor verification tests.
- **Phase 3 (Weeks 4–6)**: key rotation, HA storage, SLO dashboards, chaos day (OP_RETURN spam on regtest), failover drills, auditor replay of receipts.

## 9) Minimal task board to start
- Schema wiring: validate budgets/receipts/health probes against JSON Schemas.
- Consent CLI: render scope/limits/N-of-M; sign budgets; issue revokes.
- Control path: enforce surfaces, budgets, revocations; emit receipts.
- Traffic-light state machine: implement triggers + overrides.
- Integration stubs: GitHub merge check, Jira comment hook, S3/IPFS log pointer writer.
- Anchoring stub: merkle batching job with regtest submission (toggleable).

## 10) Testing approach
- Red-line denial tests (unit/integration).
- Budget scope/limit expiry tests; revocation propagation.
- Receipt integrity: deterministic hashing, signature verification, replay validation.
- Health probe ingestion: reject malformed; retention respect.
- Dispute flow (phase 2): dispute → verdict → payment routing happy/sad paths.
- Chaos drills: anchor worker under spam; traffic-light escalation under repeated failures.
