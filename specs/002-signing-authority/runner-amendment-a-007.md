# A-007 amendment for authority intake

- **Status** Approved by Brett on 2026-11-30
- **Owner** Feature 002 T038 [O], runner registration
- **Acceptance consumer** Feature 002 T014, direct upload and review

This amendment authorizes one standalone runner mode, `authority-intake-local`, for the synthetic direct-intake checks. T038 registers and re-freezes the runner. T014 independently qualifies the published implementation that contains the registration.

## Recorded basis

- The published intake code is `e872a55fc1b76fb2533119d4968cb0008ec723fb`, with Git tree `f6ded8deb8eff7f6ceb325eb2cde7cb3f3748e73`.
- The [direct-intake receipt](receipts/direct-intake.md) records 10 passing tests from the independent local run. The [published spec head](https://github.com/opensoft/openSig-spec/commit/862fc4572b2ffe1193fb918c8fda1d09c8f50300) received a [completed Codex review with no findings](https://github.com/opensoft/openSig-spec/pull/6#issuecomment-7288687802).
- The frozen runner baseline is `ce36f6e69f0fd9f9a5e1f64ebfb9f35bd4310a69` from Feature 001 A-007 and its N4 follow-up. The Feature 002 baseline receipt in local spec commit `6812a16` defines the additive registration process and the existing 32-mode regression set.

## Task T038 [O]

Register and verify exactly one standalone acceptance leaf. T038 is recorded in the Feature 002 task ledger as a prerequisite for T014. Keep T014 open for the separate independent run.

**Frozen code files authorized for T038**

- `scripts/verify.mjs` for the ordered mode-name addition.
- `scripts/verify-modes.mjs` for the matching registry entry.
- `tests/tooling/verification-runner.test.mjs` for registry, ownership, aggregate, and nonpass checks.

**Additional code files for this task**

- `tests/acceptance/signing-authority/authority-intake-local.test.mjs` as the exact runner entry point.
- `tests/acceptance/signing-authority/authority-intake-evidence.mjs` as the shared evidence writer.
- `tests/acceptance/signing-authority/direct-intake.spec.mjs`, `tests/signing-authority/intake-contract.test.ts`, and `tests/signing-authority/evidence-recovery.test.ts` for leading case IDs and observed evidence emission.

The wrapper imports each existing test module once in a single file run. Preserve their assertions, including exact bytes, access isolation, and absence of signing activity. Exercise the local application, its disposable database and blob store, and the pinned browser. Use the synthetic corroboration provider and staged authority schema. Feature 001 T019, its migrations, and its worktree are outside the task scope.

## Mode contract

| Field | Required value |
| --- | --- |
| Command | `npm run verify -- authority-intake-local` |
| Registry task | `002/T038` |
| Kind | `acceptance` |
| File | `tests/acceptance/signing-authority/authority-intake-local.test.mjs` |
| Minimum executed tests | 10 |
| Required passing IDs | `AI-01` through `AI-07`, `VIK-02-INTAKE`, `VIK-06-RECOVERY`, `VIK-06-RESTORE` |
| Capability | Existing `chromium` probe with the Playwright-locked executable. Require an actual browser launch. |
| Typecheck | Enabled through the normal runner. Run the authority browser typecheck during qualification as well. |
| Evidence | Three fresh JSON files under `.verify-out/authority-intake-local/` with credential scanning enabled |
| Aggregate membership | Standalone. Preserve the exact membership and order of `all-unit`, `acceptance-local`, and `acceptance`. |

Assign `AI-06` to the existing exact-version private attachment test and `AI-07` to the existing active-grant and review-note visibility test. Record the VIK-12 intake checks in the browser evidence after the assertions for off-origin requests, signing requests, mail, and certification UI pass.

Append this leaf after the existing 40 leaves and before the aggregate entries in both the registry and the frozen ordered name list. The registry grows from 43 modes to 44 and from 40 leaves to 41. Update `RT-20` to assert the original aggregate order and the deliberate standalone exclusion for this mode. Preserve the original aggregate case requirements, thresholds, and external gates. Verify that the exact wrapper is claimed once and that the same three test modules are loaded once per run.

## Evidence contract

Require each JSON object's top-level `tree_digest` to match `OPENSIG_VERIFY_TREE_DIGEST`. Require the exact labels `feature` with value `002-signing-authority` and `scope` with value `synthetic-direct-intake`. Require the `case_id` values below and SHA-256 labels matching `^[0-9a-f]{64}$`. Write under `OPENSIG_VERIFY_OUT` only in the governed mode and after the corresponding assertions pass. Emit observed values from that run.

| File | Required `case_id` | Observations |
| --- | --- | --- |
| `browser.json` | `VIK-02-INTAKE` | Browser family, version and revision. Observed review progression and reload state. Downloaded byte count and required `download_sha256` from the downloaded bytes. Off-origin request, signing request, mail, and certification badge counts for the VIK-12 intake controls. |
| `contract.json` | `AI-06` | Exact-version read and wrong-version rejection. Attachment and caching results. Required `private_download_sha256` from the returned bytes. |
| `recovery.json` | `VIK-06-RESTORE` | Original and replacement byte counts. Review status and revision sequences. Required `restored_original_sha256` and `restored_replacement_sha256` from restored bytes, and required `restored_audit_head` from the restored database. Restart has its own required passing ID. |

Keep artifacts limited to synthetic fixture digests, counts, statuses, versions, and the audit-head digest. Exclude credentials, file contents, identities, and absolute local paths. This mode covers the intake portions of VIK-02, VIK-06 and VIK-12. Signing-time authority, live SharePoint and Teams, and production qualification have their own gates.

## Approval and qualification

1. Before implementation, verify the three frozen files against `ce36f6e` on the Feature 002 branch. Resolve any unexplained drift before implementing the amendment.
2. Add self-tests for the additive ordered registry, exactly one wrapper claim, unchanged aggregate membership, and nonpassing controls. Missing Chromium returns `CAPABILITY_ABSENT` (3). Missing or stale evidence returns `EVIDENCE_MISSING` (5). A missing passing case, failed assertion, or vacuous run must not pass. Keep all existing CLI status meanings.
3. On a clean native Linux checkout, run `npm run typecheck`, `tools/node/bin/node node_modules/typescript/bin/tsc --noEmit -p tsconfig.authority-browser.json`, all 32 existing Feature 002 baseline modes including `tooling`, and the new standalone mode. Run the modes serially under the existing exclusive bench lock. Require 10 passing intake tests, all ten case IDs, zero skips, cancellations, and todos, and checksummed evidence and result files with matching runner tree digests. Record the exact commit, Git tree, runner tree digest, Node and Chromium versions, and any unavailable capability.
4. After the amendment tests pass, record the new freeze SHA and publish that commit. Have a verifier who did not implement T038 run `authority-intake-local` from a clean detached checkout of the exact published SHA. Verify the fresh evidence manifest and record the result in the T014 receipt. Close T014 only after that independent run passes.

**Architect decision** Approved by Brett on 2026-11-30 for the scope in this amendment.
