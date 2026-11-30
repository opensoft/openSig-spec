# Feature 002 direct-intake acceptance receipt

- **Run date** 2026-11-25
- **Independent local result** Pass. All 10 direct-intake tests passed with zero failures, skips, cancellations, or todos.
- **T014 qualification** Open. This run used explicit test entry points on a local commit. The code origin advertised neither the exact candidate nor a Feature 002 branch when checked. The dedicated `authority-intake-local` mode still needs the governed A-007 registration described in the [baseline receipt](implementation-baseline.md).

## Exact candidate and environment

| Item | Observed value |
| --- | --- |
| Code commit | `e872a55fc1b76fb2533119d4968cb0008ec723fb` |
| Git tree | `f6ded8deb8eff7f6ceb325eb2cde7cb3f3748e73` |
| Spec reference used for the run | `6812a16923282ec86ce3b1a81b1f1dbfd9bc7508` |
| Native Linux bench | Docker context `eagle-native`, container `cloud-bench` |
| Independent test window | 15:50:36–15:50:46 UTC |
| Test tools | Node `24.22.2`, Playwright and Playwright Core `1.61.1`, Chromium revision `1228` (`149.0.7827.55`) |
| Isolation | Fresh detached checkout, exclusive native bench lock, synthetic tenants and human grants, loopback application, disposable database and blob store |
| Schema | The harness appended the staged authority registry and evidence migrations to the disposable databases. The numbered source migration chain was unchanged. |

The verified T013 index matched the entire committed Git tree. A separate verifier checked out that commit, checked the frozen runner files, and ran the three entry points serially with a clean tracked tree before and after.

```sh
tools/node/bin/node --test --test-concurrency=1 --test-reporter=tap \
  tests/acceptance/signing-authority/direct-intake.spec.mjs \
  tests/signing-authority/intake-contract.test.ts \
  tests/signing-authority/evidence-recovery.test.ts
```

## Exact Viktory evidence versions

The private content route uses the submitted SHA-256 digest as its version identifier. The verifier recomputed fixture digests and compared returned or downloaded bytes to their inputs.

| Synthetic file | Bytes | SHA-256 and content version |
| --- | ---: | --- |
| Standing operating agreement PDF | 798 | `a0068366a61dbf74051b88429396fdfad0112181e2eca6acd3ada9126d6aebcc` |
| Replacement operating agreement PDF with separate approval | 802 | `c21f0c52f0dc869027d2f2db3afe5751a22415384a86b46302da3b874b148b2c` |
| Direct-upload DOCX format control | 926 | `95bd749c2ec7af10d63713508b612cf4243b212658449332e09b467a9bb8198e` |

## Observed intake results

| Coverage | Result |
| --- | --- |
| [VIK-02](../spec.md), intake portion | The submitter selected the synthetic Viktory entity and uploaded the standing PDF. The Corporate records UI displayed **Awaiting review** and the expected digest. A scoped reviewer downloaded the original 798 bytes, requested more evidence, then verified the submission using the fixture corroboration source. **Needs evidence** and **Verified** appeared in order. The verified status and selected record survived a reload. This case covered the entity picker and evidence intake. Draft preparation, registry matching in the draft, and signing-time proof belong to the full VIK-02 run. |
| [VIK-06](../spec.md), intake portion | With no submissions, the scoped list was empty. The original moved from `awaiting_review` at revision 1 to `needs_evidence` at 2, `verified` at 3, and `superseded` at 4. The replacement moved from `awaiting_review` at revision 1 to `verified` at 2. Restart and authorized backup restore preserved both immutable receipts, both exact files, and their review histories. Restore recovered the exact exported audit head. The browser showed no certification badge during intake. |
| [VIK-12](../spec.md), intake QA portion | The run used synthetic Viktory records, local test operator identities and grants, and a fixture corroboration provider. Chromium made zero off-origin requests, called no invitation or recipient-session route, and generated zero signing mail. |

The contract cases `AI-01` through `AI-05` passed. Uploads returned `201` with the immutable receipt. Reviewer downloads and decisions returned `200`. Tenant and entity access tests passed, including generic denials for unauthorized callers and equivalent denial responses for absent and out-of-scope versions. Review notes stayed private to reviewers. The download required the exact version, returned an attachment with `no-store`, and rejected a wrong digest with `404`.

Bounded uploads covered an oversized body (`413`), an unsupported media type (`415`), and truncated PDF or DOCX payloads. Identical retries returned the original receipt. Changed bytes under the same operation key, stale review revisions, and verification without independent corroboration each returned `409`. Negative upload cases created no reviewable submission.

## Evidence records

Independent bench artifacts are under `/workspace/tmp/opensig-002-t014-independent-ao51ccy7`. The checksum readback verified all six artifacts.

| Artifact | SHA-256 |
| --- | --- |
| `SHA256SUMS` | `ee9d1087bd440650614daf8cbc57b5adbadcc2ec67f1c2c1aee959951bf68d27` |
| `summary.json` | `2e3f31606614a69071fc27e9eaf5ccf88ae849584fbd04ce0506d725a37e2297` |
| `t014-independent.tap` | `f4ed1be7644a541992054ae8ab2410c548151f4fc3211ff227c6c1255555a14b` |

## Frozen regression results on the same commit

The pinned TypeScript check and the isolated browser TypeScript check passed. The eight modes below ran serially on a second clean detached checkout. They passed 262 of 262 tests, with zero skips. Every result reported the runner tree digest `1c6e4ee5944173708e5b4e4cabab1a0af6e4e8de0d6c073a22307faa2085f869`.

| Runner mode | Passed |
| --- | ---: |
| `ui-build` | 17 |
| `server` | 54 |
| `auth` | 20 |
| `storage` | 29 |
| `audit-chain` | 26 |
| `parser-limits` | 46 |
| `outbox-restore` | 41 |
| `no-secrets` | 29 |

Regression results are under `/workspace/tmp/opensig-t014-regression-ZHgNIC0M`. Its checked eight-result `SHA256SUMS` has digest `59d89ee72d35d62c8e3d2d704f21a2e0f764b2f78dc1b3dcfb8cd5f9fe1b4372`.

## Feature 001 isolation

The separate T019 worktree returned fingerprint `725e15a6fc6f5119d8f2a60db34476a04dd0d7792d2e4555583b0fe16b073b7a` before and after the Feature 002 run.
