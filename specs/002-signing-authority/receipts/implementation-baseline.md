# Feature 002 T001 Baseline for Direct Upload and Review

**Recorded** 2026-11-23

**Governing spec** [openSig-spec PR #6](https://github.com/opensoft/openSig-spec/pull/6)
at `daa829cf1ce11ff593f4c5b2b2df9e6123e782c0`.
[Codex exact-head receipt](https://github.com/opensoft/openSig-spec/pull/6#issuecomment-7121323145)

## Code baseline

| Item | Verified value |
| --- | --- |
| Repository and published base | `opensoft/openSig-code`, `refs/heads/001-corporate-signing-mvp` |
| Selected commit | `97a687eace0a766ff6cc33215a2f54d2b4f52903` |
| Git tree | `dc528d04d739af256abd762deec26985f808dc30` |
| Feature 002 checkout | The clean local `002-signing-authority` code branch was fast-forwarded from `5c83be75e02c4f75b0171739f4f0fb9809b1af2f` to the selected commit. Its checkout and index match the selected tree. |
| Published schema | 19 consecutive migrations, `0001-tenants-consent.sql` through `0019-finalization-attempts.sql`, under `src/storage/schema/migrations/` |
| Runtime and tooling pins | Node.js `24.22.2`, TypeScript `6.0.3`, Playwright `1.61.1`, verified from the selected commit's `package.json` |

This is the published development base for Feature 002. It includes the
accepted US2 head `ccd6ff10a32f173272826b47c5b06611ad97df73` and the T018 Hermes
adapter. Feature 001 remains an open draft in [openSig-code PR #2](https://github.com/opensoft/openSig-code/pull/2).
The T018 acceptance entry records its own contract and serial regression.
These are prior Feature 001 results. Feature 002's baseline test run is T002.
[Feature 001 acceptance ledger](https://github.com/opensoft/openSig-spec/blob/283d00a74fbd3ee001c6eaeea40e7bd6dfa51a4c/specs/001-corporate-signing-mvp/tasks.md) ·
[Phase 4 checkpoint](https://github.com/opensoft/openSig-spec/blob/283d00a74fbd3ee001c6eaeea40e7bd6dfa51a4c/specs/001-corporate-signing-mvp/receipts/phase-4-checkpoint.md)

The exact-code-head Codex receipt reports no major issues for `97a687e`.
The same PR retains unresolved threads originating on earlier commits,
including the scanner, outbox and certificate-trust threads. The local
development base does not close those Feature 001 review items or establish
release qualification. [Exact-code-head receipt](https://github.com/opensoft/openSig-code/pull/2#issuecomment-7095798944) ·
[Code PR review summary](https://github.com/opensoft/openSig-code/pull/2#issuecomment-6724959533)

## Integration boundary with Feature 001 US3

- **T019 webhook work** is unpublished in the Feature 001 worktree. It
  occupies the proposed `0020-webhook-deliveries.sql` filename and changes
  `src/api/routes.ts`, `src/server/main.ts` and
  `src/storage/schema/entities.ts`. Feature 002 also plans changes to the
  route composition and storage schema. Keep those worktrees distinct.
- **Migration allocation** for Feature 002 T007 and T009 must use the
  contiguous sequence from the actual integrated code head. The local
  development baseline ends at `0019`. Leave the proposed `0020` to T019 and
  reconcile actual migration ownership before assigning Feature 002 numbers.
- **Direct intake and review** use human submitter and reviewer permissions,
  private evidence storage and review records. They have no dependency on
  delivering webhooks or using Hermes service credentials.
- **Integration readback** before combining the features must recheck the
  reviewed Feature 001 SHA, migration sequence, and shared route and storage
  seams. A later T019 publication or Feature 001 landing can change the
  intended integration base and requires a fresh baseline comparison.

## Verification runner and next gate

The selected files match the frozen runner hashes recorded at the Feature 001
Phase 4 checkpoint.

| File | SHA-256 |
| --- | --- |
| `scripts/verify.mjs` | `2f2bbe009e69b3aca00b349c2d21f9951233b9c07931719b82027c42c5ee873a` |
| `scripts/verify-modes.mjs` | `67b2ca1d53c5faa95adaedda2393f9e0d517b6f6825394cdfef2186a7ce19cc3` |
| `tests/tooling/verification-runner.test.mjs` | `7e921b862b2a6bb1d67a99e05b016f4f49441366917b8d8d0b75801e4cac891d` |

T001 establishes the source baseline. T002 records fresh typecheck and
regression results, Feature 002 test entry points and the runner registration
approach before the direct upload and review slice.

## T002 Baseline Execution

**Result** Typecheck passed. The full serial baseline completed with 31 of
32 modes passing, 1,079 of 1,080 tests passing, one failure and zero skips.
A separate repeat of `server` also passed 53 of 54 tests. The published
baseline regression remains **FAIL**.

The run used a clean detached native Linux checkout of
`97a687eace0a766ff6cc33215a2f54d2b4f52903` on the pinned Node.js 24.22.2
runtime. The runner source digest was
`ed40895806679216767d82a1400afb9cc9b1a42014fcf41340a6e371d2d5884d`, independently
computed from 503 Git paths. The run held the bench's exclusive regression
lock and used its existing Chromium and OpenSSL capabilities. It began
2026-11-23 at 23:48 in America/La_Paz. Typecheck used
`npm run --silent typecheck` and exited 0. Each mode used
`npm run --silent verify -- <mode>`, whose pinned script invokes
`scripts/verify.mjs`. The checkout matched the selected commit again after
the full run and after the repeat.

### Regression scope

The published registry contains 43 entries. All 32 leaf modes with test
files ran serially. Eight leaves have no tracked test files at this commit.
They are `webhooks`, `healthcare-contracts`, `anchoring-disabled`,
`hermes-runtime`, `us3`, `us3-real-model`, `release-gates` and
`operations`. The three aggregate or release entries are `all-unit`,
`acceptance-local` and `acceptance`. The leaf run establishes the baseline
coverage for the published tree. Qualification for the unimplemented leaves
and the release aggregate remains separate.

| Mode | Executed | Passed | Result |
| --- | ---: | ---: | --- |
| `hermes-contract` | 12 | 12 | PASS |
| `us2-local` | 16 | 16 | PASS |
| `tooling` | 38 | 38 | PASS |
| `no-secrets` | 29 | 29 | PASS |
| `license-inventory` | 23 | 23 | PASS |
| `qualification` | 10 | 10 | PASS |
| `storage` | 29 | 29 | PASS |
| `blobs` | 12 | 12 | PASS |
| `audit-chain` | 26 | 26 | PASS |
| `outbox-restore` | 41 | 41 | PASS |
| `dev` | 18 | 18 | PASS |
| `auth` | 20 | 20 | PASS |
| `server` | 54 | 53 | FAIL |
| `notifications` | 14 | 14 | PASS |
| `parser-limits` | 46 | 46 | PASS |
| `envelope-contract` | 93 | 93 | PASS |
| `envelopes` | 48 | 48 | PASS |
| `envelope-api` | 42 | 42 | PASS |
| `recipients` | 44 | 44 | PASS |
| `approval` | 25 | 25 | PASS |
| `ui-build` | 17 | 17 | PASS |
| `autograph` | 21 | 21 | PASS |
| `us1` | 9 | 9 | PASS |
| `integrity-contract` | 50 | 50 | PASS |
| `cms` | 18 | 18 | PASS |
| `compose` | 38 | 38 | PASS |
| `cryptograph` | 19 | 19 | PASS |
| `verification` | 163 | 163 | PASS |
| `completion` | 44 | 44 | PASS |
| `recovery` | 23 | 23 | PASS |
| `zip` | 19 | 19 | PASS |
| `artifacts` | 19 | 19 | PASS |

### Server failure and repeat

The first run failed the `SEC-11` control in
`tests/server/pipelining.test.mjs`. The overlong chunk extension assertion
expected HTTP 413 and the server returned HTTP 500. An earlier readback of
the identical published tree had the same failure, while the accepted T018
full regression had passed this mode. The T002 repeat used the same clean
tree and runtime, preserved the original result, and failed the `server`
mode again. No test was skipped or removed to obtain these results.

| Evidence | Location or SHA-256 |
| --- | --- |
| Full batch evidence directory on the bench | `/workspace/tmp/opensig-002-t002-regression-lj3na2yq/evidence` |
| Full `batch-summary.json` | `28c334489b3b0e3ced3a88eb320268fb6bc59448cb37b41a8188c0271932651a` |
| Full batch `SHA256SUMS` | `458549ed6caac0530e4a3c770a45e01877eecd0fe6ff75e6e779989814e6b1ed` |
| First `server-result.json` | `87010a93b6e3b7b7b26665bd43ee4b69022af543d61687a1bc17fa7a245536c2` |
| Separate repeat evidence directory on the bench | `/workspace/tmp/opensig-002-t002-repeat-642xsz1_` |
| `repeat-summary.json` | `b86e4b15f558d585890dae41521244ae4ca90c701f9af2af1726d4a2a73e5ec9` |

T002 records the baseline execution and runner design. The upstream server
failure remains open on this exact baseline. A fix would require a different
published commit and fresh regression evidence.

### SEC-11 follow-up on the published fix

**Recorded** 2026-11-24

GitHub reports the fix at
[3f178cf7553d7d6de896951544e15e6ca0df8190](https://github.com/opensoft/openSig-code/commit/3f178cf7553d7d6de896951544e15e6ca0df8190)
on **fix/sec-11-parser-control**, with Git tree
aa3f0f11e7c93019025d9d45dd7fa6e04900d482 and parent
97a687eace0a766ff6cc33215a2f54d2b4f52903. The only change is
tests/server/pipelining.test.mjs. The fixture used the real upload handler
without its application dependencies. If that handler ran before the parser
read the invalid body, the handler could answer 500 first. The fixture now
holds its upload handler while the parser reads the body in a separate write,
then drains the handlers before taking the following log baseline. The exact
raw HTTP responses, log assertions and guard checks are preserved. The three
frozen runner files match the original baseline. The published fix excludes
Feature 001 T019.

#### Native Linux rerun

The full serial batch ran on 2026-11-24 14:45:37 through 2026-11-24 15:08:33
in America/La_Paz. The bench was reachable through authenticated IPv4
loopback with the existing host key. The checkout was clean and detached
at `3f178cf7553d7d6de896951544e15e6ca0df8190` before and after verification.
The independent source digest was `ba3194da5335c0ce935bec46e85137c5041c6b3952c21fe1a6115d631816bbd0`
over 503 Git paths. Both runs used pinned Node.js 24.22.2 and the existing
exclusive regression lock.

| Check on the published fix | Result |
| --- | --- |
| Windows fixture diagnostic before publication, Node.js 24.11.1 | 8 of 8 compatible SEC-11 cases passed in each of five runs. |
| Native Linux typecheck | **PASS**, exit 0. |
| All 32 native Linux modes | **FAIL**. 30 of 32 modes passed. There were 1,073 passing test results among 1,074 counted tests, with zero skips. |
| SEC-11 on native Linux | **PASS**, 9 of 9 in `tests/server/pipelining.test.mjs`, including the exact HTTP 413 control. |
| `server` in the full run | **FAIL**, 53 of 54. SEC-13(c) did not release the body-read permit within the assertion's five-second wait. |
| `us2-local` in the full run | **FAIL**. The runner terminated `flows.test.mjs` at its ten-minute file timeout. The mode reported ten passing results, 8 of 12 required case IDs and seven retained signing-flow records. |
| Fresh `server` repeat | **PASS**. 54 of 54 tests passed. |
| Fresh `us2-local` repeat | **PASS**. 16 of 16 tests passed. |

The full batch recorded one assertion failure and one file-level timeout.
Both modes passed on the fresh checkout. The full batch retains its
original verdict and the repeat has its own evidence.

| Bench evidence | Location or SHA-256 |
| --- | --- |
| Full evidence directory | `/workspace/tmp/opensig-sec11-published-zbhy7gy_/evidence` |
| Full `batch-summary.json` | `adaff80f5ea709ecec562b5354cd7092efb9c9819a2fa0176c2d0b40b3553331` |
| Full `SHA256SUMS` | `583179ef1dedda2f00c9dd8cb7766c141db83b2224eeb1a5d3788ece50d77fd7` |
| Repeat evidence directory | `/workspace/tmp/opensig-sec11-repeat-jej7gbq1/evidence` |
| Repeat `batch-summary.json` | `0eb9db3b152cff670482dd9eb9f10734bb7082898bd3a99c5d19fb80d30b3ea0` |
| Repeat `SHA256SUMS` | `18996672b1fdd1e6d7cf557ec974572b119e0867b7987d700dfd6203831dd1e8` |

#### Fresh full-batch rerun

On the same published `3f178cf7553d7d6de896951544e15e6ca0df8190` tree, this run
started 2026-11-24 20:07:15 -04 and ended 2026-11-24 20:22:24 -04.
It used a new detached checkout, the same pinned Node.js 24.22.2 runtime
and frozen runner, and the exclusive native Linux bench lock. The Git
tree and independently computed source digest matched the previous run.

| Check | Result |
| --- | --- |
| Typecheck | **PASS**, exit 0. |
| All 32 modes in one serial batch | **FAIL**, 31 of 32 modes passed. 1,078 of 1,080 counted tests passed, with 0 skips. |
| `server` | **PASS**, 54 of 54 passed. SEC-11 passed 9 of 9 in the parser control file. |
| `us2-local` | **FAIL**, 14 of 16 passed. Required cases present 10 of 12. |

The T002 full-batch regression gate remains open.

- `us2-local` reported `testCodeFailure` in `tests/acceptance/us2/flows.test.mjs`.
- `us2-local` reported `testCodeFailure` in `tests/acceptance/us2/flows.test.mjs`.

In SC001-06, Chromium could not return the intercepted PDF body for
recipient 1. SC005-01 then lacked one of its ten required completed
flows. The underlying Chromium error was not retained.

| Bench evidence | Location or SHA-256 |
| --- | --- |
| Full rerun evidence directory | `/workspace/tmp/opensig-sec11-published-6fov9c2e/evidence` |
| `batch-summary.json` | `de3a182af355acf9b232b9cd8864a26cd0207fabeb27808911c01850f319a71c` |
| `SHA256SUMS` | `0a015314ec0ec754f81f09d2c829258846c80fca7a7f5db5446fe0b189964e8c` |

#### US2 Chromium PDF capture fix and published rerun

The follow-up is [7986601](https://github.com/opensoft/openSig-code/commit/7986601523c25df01296d24c8a187b764a924769)
on `fix/us2-chromium-pdf-capture`, based on `3f178cf`. The
code change is limited to `tests/acceptance/us2/browser.mjs`.
The review's checked-PDF notice can appear while its viewer iframe is
still loading. A reload at that point can cancel the iframe's paused
response before Chromium's `Fetch.getResponseBody` reads it.
Delaying that read by 175 ms in a scratch run of the original harness
reproduced 19 viewer responses with `Invalid InterceptionId`.
The fix waits for the exact review iframe before reloading and before
signing, including typed signatures. It preserves the timing interval,
capture roles, PDF length, digest, and security assertions.

The same delayed-read probe and the uninstrumented US2 verifier each
passed all 16 tests, with 60 complete PDF bodies in each capture record.
The diagnostic delay was confined to the scratch checkout.

The native Linux batch ran from 2026-11-24 20:48:24 -04 to
2026-11-24 21:05:44 -04 on the clean, detached published fix.
The Git tree was `dfa5243ba57bdb80b0d6a7f7e8fefcdef4579b01` and the independent
source digest was `55b1109177c0192bfd1cf88ad7794913f1246df62f096708a756a8d98061da73` over 503 Git paths.
The batch used the frozen runner, pinned Node.js 24.22.2, and the
existing exclusive bench lock. The batch excluded T019.

| Check on the published fix | Result |
| --- | --- |
| Typecheck | **PASS**, exit 0. |
| Full serial regression | **FAIL**. 31 of 32 modes and 1,077 of 1,080 counted tests passed, with 0 skips. |
| `us2-local` | **FAIL**, 13 of 16 passed with 10 of 12 required cases. The capture record contains 60 complete PDF bodies across ten signing flows. |
| `server` | **PASS**, 54 of 54 passed. The SEC-11 parser file passed 9 of 9. |

The full batch recorded a separate consent-checkbox failure. In
SC001-02 the click did not change the checkbox state. All 60 PDF
body reads succeeded. The failed consent action left the timing
and flow-record checks one completed flow short.

The T002 full-batch regression gate remains open for this run.

- `us2-local` reported `testCodeFailure` in `tests/acceptance/us2/flows.test.mjs`. locator.check: Clicking the checkbox did not change its state
- `us2-local` reported `testCodeFailure` in `tests/acceptance/us2/flows.test.mjs`. all ten flows completed before the navigation figures are taken (completed: SC001-01, SC001-03, SC001-04, SC001-05, SC001-06, SC001-07, SC001-08, SC001-09, SC001-10)
- `us2-local` reported `testCodeFailure` in `tests/acceptance/us2/flows.test.mjs`. flows.json holds the ten flows (found SC001-01, SC001-03, SC001-04, SC001-05, SC001-06, SC001-07, SC001-08, SC001-09, SC001-10)

| Bench evidence | Location or SHA-256 |
| --- | --- |
| Published batch evidence directory | `/workspace/tmp/opensig-us2-pdf-published-avbkf7at/evidence` |
| `batch-summary.json` | `e75f31e02bc8832dc22677a4abbc7d8fe92937ca3896fcf34dfbcf8723e5f282` |
| `SHA256SUMS` | `f591578cfdc3d15790dfe19bffd6e68ac8fb9e62e24381248871e0dea2bc7eb1` |
| Scratch before and after probes | `/workspace/tmp/opensig-us2-pdf-_1flu1e_` |
| `before-browser-captures.json` | `0222c4780862efb0a0feb02c5c00a2ac96ed292f2a11b602099fa3edda901941` |
| `forced-after-browser-captures.json` | `849a2bf03d25776e94d44f2f3b4e377af97e9427ca8b8dedcc282d80281c8297` |
| `normal-after-browser-captures.json` | `849a2bf03d25776e94d44f2f3b4e377af97e9427ca8b8dedcc282d80281c8297` |

##### Full-batch confirmation on the same published commit

A second detached native Linux checkout of `7986601523c25df01296d24c8a187b764a924769` ran
from 2026-11-24 21:05:48 -04 to 2026-11-24 21:21:45 -04.
The published SHA, Git tree, independent source digest, pinned runtime,
and frozen runner matched the first batch.

| Check | Result |
| --- | --- |
| Typecheck | **PASS**, exit 0. |
| All 32 modes in one serial batch | **FAIL**, 31 of 32 modes and 1,079 of 1,080 tests passed, with 0 skips. |
| `us2-local` | **PASS**, 16 of 16 tests and 12 of 12 required cases passed. Chromium captured all 60 expected PDF bodies. |
| `server` | **FAIL**, 53 of 54 tests passed. The SEC-11 parser file passed 9 of 9. |

The consent-checkbox failure did not recur and all capture checks
passed. The SEC-13 failure leaves the T002 full-batch gate open.

- `server` reported `testCodeFailure` in `tests/server/pending-responses.test.mjs`. B was answered at once

| Bench evidence | Location or SHA-256 |
| --- | --- |
| Confirmation batch evidence | `/workspace/tmp/opensig-us2-pdf-published-evyglgir/evidence` |
| `batch-summary.json` | `f380a9effd1608b943973dbbfb883a43e0b38168a753a8497a2ca5cc204b5ce8` |
| `SHA256SUMS` | `5b125ad3a9a3e9d4637e6214b4ed4f4beaa06646216d577e8461a0c548706ac0` |

#### SEC-13 and US2 consent fixes with published baseline

The two test changes are in [ae7d36a](https://github.com/opensoft/openSig-code/commit/ae7d36a8980456939bf44c82d95926e8f6c8615f)
on `fix/t002-sec13-consent`, directly after `7986601`.

- **SEC-13.** The old fixture could queue the first large response before
  Node parsed the upload headers. In the split-write probe, Node had paused
  parser input, read zero bytes from the later chunk, and both timing
  assertions failed. The fixtures now admit the upload headers before
  queuing the large response and assert backpressure before sending the
  malformed chunk. The immediate-400, permit-release and full-response
  checks remain in place.
- **US2 consent.** A scratch probe of the same signing flow moved the
  viewport between pointer-down and pointer-up. It produced the original
  checkbox error and showed the release landing on a paragraph. The
  earlier natural failure did not retain pointer events. The fixture
  now uses native Space activation and asserts the unchecked-to-checked
  transition before approval. The probe confirmed trusted input and change
  events for both recipients. The PDF and approval assertions still run.

The serial batch ran from 2026-11-24 23:00:06 -04 to
2026-11-24 23:19:28 -04 on a fresh detached checkout. The Git tree was
`16182f4aaae2ee75779e370d309953ea507a05ef` and the independent SHA-256 was `58747329f6e50de8e2e53c759c2a46d500ffabecce1e0022d5887d8a5e80fb0d`
across 503 source paths. It used pinned Node.js 24.22.2, the frozen runner,
and the exclusive native Linux bench lock. T019 was outside the checkout.

| Check on the published fix | Result |
| --- | --- |
| Typecheck | **PASS**, exit 0. |
| All 32 baseline modes | **PASS**. 32 of 32 modes, 1,080 of 1,080 tests, 0 skips. |
| `server` | **PASS**. 54 of 54 tests, with 4 of 4 in the SEC-13/14 file and 9 of 9 in the SEC-11 file. |
| `us2-local` | **PASS**. 16 of 16 tests, 12 of 12 required cases, and 60 captured PDF bodies. |

The published full-batch pass closes the T002 regression gate
on this commit. Earlier verdicts remain in the record.

| Bench evidence | Location or SHA-256 |
| --- | --- |
| Full native evidence | `/workspace/tmp/opensig-t002-sec13-published-aqvdeatg/evidence` |
| `batch-summary.json` | `e1a45bab76df7572c40206463e69a150eef229ddd05c88f01a4c6eed2678dcab` |
| `SHA256SUMS` | `5cdbb1d43021afcabc90d644d35a39f3c5bca8708f6dcb4cd17de3efb36e52fe` |
| Split-write and consent probe evidence | `/workspace/tmp/opensig-t002-sec13-consent-U7Ud5YPw` |

## Feature 002 test entry points

These are implementation paths from the reviewed task list. The wrappers are
the proposed registry entry points. Each wrapper imports only the files for
its mode and uses the existing Node test protocol. Browser tests use the
pinned Playwright library inside Node tests.

| Proposed local mode and owner | Task-level test files | Exact runner entry point |
| --- | --- | --- |
| `authority-intake-local` (Feature 002 T014) | `tests/signing-authority/intake-contract.test.ts`, `tests/signing-authority/evidence-recovery.test.ts`, `tests/acceptance/signing-authority/direct-intake.spec.mjs` | `tests/acceptance/signing-authority/authority-intake-local.test.mjs` |
| `authority-sharepoint-local` (Feature 002 T022) | `tests/signing-authority/sharepoint-contract.test.ts`, `tests/acceptance/signing-authority/sharepoint-intake.spec.mjs` | `tests/acceptance/signing-authority/authority-sharepoint-local.test.mjs` |
| `authority-autograph-local` (Feature 002 T027) | `tests/signing-authority/legacy-package.test.ts`, `tests/acceptance/signing-authority/autograph-only.spec.mjs` | `tests/acceptance/signing-authority/authority-autograph-local.test.mjs` |
| `authority-certification-local` (Feature 002 T037) | `tests/signing-authority/certification-contract.test.ts`, `tests/acceptance/signing-authority/certified-signing.spec.mjs` | `tests/acceptance/signing-authority/authority-certification-local.test.mjs` |

T003 provides shared fixtures in `tests/signing-authority/fixtures/viktory.ts`.
Before mode registration, once the test files exist, use the pinned Node binary
with explicit file paths. For example, the direct intake service tests use:

```sh
tools/node/bin/node --test --test-concurrency=1 \
  tests/signing-authority/intake-contract.test.ts \
  tests/signing-authority/evidence-recovery.test.ts
```

The baseline runner's leaf-file validation accepts only `tests/**/*.test.mjs`.
A scratch check with Node 24.22.2 confirmed that a `.test.mjs` wrapper can load
both an erasable TypeScript test and a `.spec.mjs` Node test, with both case
names counted. Register explicit wrapper paths so the underlying tests run once
per mode. Use the local development commands for iteration and the governed
runner for qualification.

## Governed runner registration

- Request the recorded architect amendment required by Feature 001 plan
  A-007. It must add a separate owner-scoped task for
  `scripts/verify.mjs`, `scripts/verify-modes.mjs` and
  `tests/tooling/verification-runner.test.mjs`. Update the canonical mode
  table and ordered name list together. Preserve every existing mode and the
  existing aggregate membership and order.
- Add explicit local acceptance leaves. For each, fix the feature and task
  owner, exact entry point, minimum executed count, required leading bracketed
  case IDs, capability probes, and sanitized evidence labels. Determine the
  minimum counts from the implemented suites. Require a matching tree digest
  and treat missing files, cases, evidence or capabilities as nonpassing.
- Use scoped labels for partial or synthetic scenarios. Use the full
  `VIK-02` result only when its signing-time portion passes, and distinguish
  synthetic SharePoint behavior from the controlled-tenant VIK-03 result.
  Keep T023's approved-tenant qualification and scope evidence separate.
  Synthetic results never authorize live connector enablement.
- Re-run the tooling self-tests, the original baseline modes and the new modes
  on the amended tree. Record the approved change and re-freeze the three
  runner files at the amendment commit. T002 records the approach while the
  published runner remains at its existing freeze.
