# Changelog

This project follows semantic versioning. Versions come from immutable Git tags
([ADR 0019](adrs/0019-release-tags-are-immutable.md)); there is no version
string in the source.

## 0.6.0

- Count distinct subagents confirmed by Claude Code's parent transcript.
  Repeated results and resumes of the same agent count once.
- Distinguish unavailable counts from zero and label legacy sidechain messages
  separately. The existing `TOOLS.subagents` field remains selectable.

[PR #66](https://github.com/nachiketbhujbal/agent-statusline/pull/66) passed independent review and Linux/macOS CI.
The [GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.6.0),
[TestPyPI run 43542097638](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/43542097638), and
[production PyPI run 43636316029](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/43636316029)
verified the identical wheel and source archive. The public wheel passed
a clean installation and isolated self-test. Production completed on attempt
two after retrieving the release files again when the first attempt's
temporary promotion artifact had expired before upload.

## 0.5.14

- Show plain dollar amounts by default and document that they are estimates.
  Set `display.show_cost_estimate_marker = true` for per-amount tildes.
- Preserve the rolling lower-bound marker in both display modes.

[PR #64](https://github.com/nachiketbhujbal/agent-statusline/pull/64) passed independent review, the local gate, and
Linux/macOS CI. The [GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.14)
artifact pair and clean installed wheel passed verification.
[TestPyPI run 42393479848](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42393479848)
verified the exact pair and isolated installation after approval.
[Production run 42393883813](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42393883813)
passed after separate approval. Direct index verification matched both
hashes and the installer listing. The clean installation and self-test passed.

## 0.5.13

- Reduce redraw startup work by keeping heavyweight configuration imports off
  the renderer's path.
- Reuse sanitized text when measuring, wrapping and truncating rows.
- Add a paired installed benchmark for realistic synthetic sessions and
  concurrent event-driven or timed redraws.

[PR #62](https://github.com/nachiketbhujbal/agent-statusline/pull/62) passed independent review, the local gate, and
Linux/macOS CI. The [GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.13)
artifact pair and clean installed wheel passed verification.
[TestPyPI run 42391169563](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42391169563)
verified the artifact pair and clean installation after approval.
[Production run 42391457249](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42391457249)
passed after approval and verified the identical artifact hashes, installer
listing, clean installation and isolated self-test.

## 0.5.12

- Opt in to Claude Code timed redraws with `install --refresh-interval SECONDS`
  or restore event-only redraws with `install --event-only`.
- Preserve an existing interval during ordinary reinstall. Check Claude Code
  support before setting an interval and preview either change with `--dry-run`.

[PR #61](https://github.com/nachiketbhujbal/agent-statusline/pull/61) passed independent review, the local gate, and
Linux/macOS CI. The [GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.12)
artifact pair and clean installed wheel passed verification.
[TestPyPI run 42390195049](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42390195049)
verified the artifact pair and clean installation after approval.
[Production run 42391433494](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42391433494)
passed after approval and verified the identical artifact hashes, installer
listing, clean installation and isolated self-test.

## 0.5.11

- Calculate the relative cache input ratio using separate five-minute and
  one-hour writes and the supported transcript model's list-price read rate.
- Omit the ratio when model identity or the per-request write split is
  incomplete. Retain the hit rate and other cache fields.

[PR #60](https://github.com/nachiketbhujbal/agent-statusline/pull/60) passed independent review, the local gate, and
Linux/macOS CI. The [GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.11)
artifact pair and clean installed wheel passed verification.
[TestPyPI run 42389477232](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42389477232)
verified the artifact pair and clean installation after approval.
[Production run 42391426138](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42391426138)
passed after approval and verified the identical artifact hashes, installer
listing, clean installation and isolated self-test.

## 0.5.10

- Mark session, run, rolling and historical host cost estimates with `~$`.
  The `≥~$` prefix identifies a rolling lower bound on recorded estimates.
- Apply the same estimate notation to the human-readable ledger listing.

[PR #59](https://github.com/nachiketbhujbal/agent-statusline/pull/59) passed independent review, the local gate, and
Linux/macOS CI. The [GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.10)
artifact pair and clean installed wheel passed verification.
[TestPyPI run 42388413515](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42388413515) verified the exact pair
and clean installation after approval. [Production run 42388958597](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42388958597)
passed after approval and verified the identical artifact hashes, installer
listing, clean installation and isolated self-test.

## 0.5.9

- Wait for the exact non-yanked wheel and source hashes in the installer's
  Simple Index listing as well as release JSON before index installation.
  Keep bounded retries, exact artifacts and separate publication approvals.
- Document focused customization, refresh, performance, layout and host milestones;
  retain one config location, collect independently of visibility and place the
  interactive editor immediately after the richer configuration model.
- Runtime rendering, schema 1, the default view, ledger and Claude settings
  are unchanged. Future schema-2 examples are explicitly design-only.

[PR #57](https://github.com/nachiketbhujbal/agent-statusline/pull/57) passed
independent exact-SHA review and the full local gate (838 tests). Exact PR and
merged-main CI passed Linux Python 3.11–3.13, macOS and the required result.
The [GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.9)
pair and clean installed wheel/self-test were verified.
[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42338823484)
verified the exact pair, installer listing and clean installation on attempt one.
[Production](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42339018724)
passed after separate approval. It verified both hashes and the installer
listing and ran the clean installation and self-test on attempt one.

## 0.5.8

- Prefer Claude Code's native prompt-cache TTL, warmth and expiry over
  transcript inference; support native state even without a transcript.
- Label older-client cache expiry as estimated, treat five-minute TTL as a
  normal supported setting, and remove the categorical full-resend warning.
- Preserve existing cache field IDs, row order, configuration and accounting.

[PR #54](https://github.com/nachiketbhujbal/agent-statusline/pull/54) and exact
merged main passed Linux Python 3.11–3.13, macOS and the required result.
The [GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.8)
pair and isolated installed wheel were verified.
[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42333384663)
and [production PyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42334219594)
verified the identical pair and clean index installation/self-test after
separate maintainer approvals. Production's verification-only retry passed
after installer-listing propagation; the upload was not repeated.

## 0.5.7

- Document configuration feature availability by version, update the
  Python 3.11 upgrade guidance, and explain TOML and environment precedence
  for context warnings and session metrics.

[PR #51](https://github.com/nachiketbhujbal/agent-statusline/pull/51) and exact
merged main passed the required documentation-only checks. The
[GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.7)
artifacts and isolated Python 3.11 installation were verified.

[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42330932831) and
[production PyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42331071908) verified the
same artifact pair, clean installation, and isolated self-test.


## 0.5.6

- Add read-only `agent-statusline config preview [--width CELLS]` to render
  a synthetic session with the effective row, field and color settings.

[PR #49](https://github.com/nachiketbhujbal/agent-statusline/pull/49) and exact
merged main passed the required Linux/macOS checks. The
[GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.6)
artifacts and isolated Python 3.11 installation were verified.

[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42308556413) and
[production PyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42330263250) verified the
same artifact pair, clean installation, and isolated self-test.


## 0.5.5

- Add `agent-statusline config example` to print a commented TOML starter
  that validates and retains defaults as printed.

[PR #48](https://github.com/nachiketbhujbal/agent-statusline/pull/48) and exact
merged main passed the required Linux/macOS checks. The
[GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.5)
artifacts and isolated Python 3.11 installation were verified.

[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42307651660) and
[production PyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42329755636) verified the
same artifact pair, clean installation, and isolated self-test.


## 0.5.4

- Add read-only `agent-statusline config show` to inspect resolved settings
  and their sources. It reports invalid-file fallback and redacts warning text.

[PR #47](https://github.com/nachiketbhujbal/agent-statusline/pull/47) and exact
merged main passed the required Linux/macOS checks. The
[GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.4)
artifacts and isolated Python 3.11 installation were verified.

[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42306938542) and
[production PyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42328724606) verified the
same artifact pair, clean installation, and isolated self-test.


## 0.5.3

- Add read-only `agent-statusline config fields [ROW]` to list supported
  field IDs and their meanings for all rows or one row.

[PR #46](https://github.com/nachiketbhujbal/agent-statusline/pull/46) and exact
merged main passed the required Linux/macOS checks. The
[GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.3)
artifacts and isolated Python 3.11 installation were verified.

[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42306218265) and
[production PyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42327557266) verified the
same artifact pair, clean installation, and isolated self-test.


## 0.5.2

- Fit the malformed-input fallback to the terminal width in both styled and
  plain modes.

[PR #45](https://github.com/nachiketbhujbal/agent-statusline/pull/45) and exact
merged main passed the required Linux/macOS checks. The
[GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.2)
artifacts and isolated Python 3.11 installation were verified.

[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42305217679) and
[production PyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42325409610) verified the
same artifact pair, clean installation, and isolated self-test.


## 0.5.1

- Add `[display.fields]` allowlists for the existing field groups in each row.
  Field selection keeps the existing render order and affects display only.
  A hidden row stays hidden, and omitted rows keep all their existing fields.

[PR #44](https://github.com/nachiketbhujbal/agent-statusline/pull/44) and exact
merged main passed the required Linux/macOS checks. The
[GitHub Release](https://github.com/nachiketbhujbal/agent-statusline/releases/tag/v0.5.1)
artifacts and isolated Python 3.11 installation were verified.

[TestPyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42304308635) and
[production PyPI](https://github.com/nachiketbhujbal/agent-statusline/actions/runs/42324969960) verified the
same artifact pair, clean installation, and isolated self-test.


## 0.5.0

- Add an optional schema-versioned TOML file for context warnings, session
  metrics, plain output and display-only row visibility. Existing defaults
  and environment overrides are preserved. Field controls were deferred from
  this release.
- Add read-only `agent-statusline config check`. Normal rendering and hooks
  ignore an invalid file and keep existing environment behavior.
- Require Python 3.11+ for the standard-library TOML reader. Runtime
  dependencies remain empty. The 0.4.x line retains Python 3.9 support.

The independently reviewed [PR #42](https://github.com/nachiketbhujbal/agent-statusline/pull/42)
and exact merged main passed the required Linux/macOS checks. GitHub Releases,
TestPyPI and production PyPI published and verified the same artifacts,
including isolated Python 3.11 installation and self-test.

## 0.4.5

Context warnings no longer borrow another session's context-window size when
per-session metrics are absent or unusable. The last-payload fallback requires
matching session evidence; with no session ID, it requires the same transcript.
Unavailable or malformed window evidence suppresses the warning rather than
assuming a one-million-token window.

Compaction counting recognizes explicit boundary records and counts their linked
summary as the same event, including across incremental redraws. Summary-only
transcripts remain supported. Transcript cache schema 4 replays older caches so
existing compaction totals receive the correction. Six concurrent synthetic
sessions verify separate rendered counts and context warnings
([ADR 0051](adrs/0051-keep-context-fallback-and-compactions-session-scoped.md)).

The approved display, exact cost ledger, runtime dependencies, installer, and
live Claude settings are unchanged. General configuration-file customization
remains a separate slice.

Exact candidate `1f8605f400f0855423a5b8245d41ab65308917b2` passed
independent no-findings review and the complete local gate. PR #39 and
merged-main CI passed the Linux Python matrix and macOS lane before the
annotated tag and GitHub Release. The exact published wheel passed an isolated
Python 3.9 clean-install self-test. TestPyPI published and verified that same
pair after maintainer approval. Production PyPI then published and verified
the same exact wheel/source pair after its separate approval, including public
hashes, clean Python 3.9 installation, exact version and isolated self-test.

## 0.4.4

The `SYSTEM` row now reports whole-system RAM pressure on Linux and WSL using
the kernel's `/proc/meminfo` view. Used memory is `MemTotal - MemAvailable`, so
readily reclaimable caches are not treated as pressure; WSL reports against the
capacity assigned to its Linux environment. The existing macOS `sysctl` and
`vm_stat` calculation and the approved display remain unchanged.

Malformed or unavailable platform evidence still degrades by omitting the RAM
percentage instead of inventing one. Synthetic platform coverage and native
Linux/macOS CI assertions certify both paths without adding dependencies
([ADR 0050](adrs/0050-report-native-linux-memory-pressure.md)).

Exact candidate `79335ec1360808ff69b6c1292b52a3cae659a6ad` passed
independent no-findings review and the complete local gate. PR #37 and
merged-main CI passed the Linux Python matrix, native Linux memory assertion,
and representative macOS evidence before the annotated tag and GitHub Release.
TestPyPI and production PyPI published and clean-install verified the same
artifact pair. Production's initial clean-install attempt encountered brief
Simple Index propagation lag after exact JSON hash verification; its failed
verification rerun passed.

## 0.4.3

The context guard now defaults to warning on `Stop`, when its advice is usable,
and emits only a user-visible message there. Set
`AGENT_STATUSLINE_CONTEXT_WARN_EVENT` to `submit` or `both` to retain
model-directed prompt-submit advice. The guard prefers the documented current
session snapshot over the global last-payload cache and retains the transcript
fallback when no snapshot is available.

The warning threshold is configurable through
`AGENT_STATUSLINE_CONTEXT_WARN_PCT` (default `80`), and
`AGENT_STATUSLINE_CONTEXT_WARN_MESSAGE` accepts a non-empty message containing
`{pct}`. `agent-statusline selftest` reports invalid values before live use
([issues 31](https://github.com/nachiketbhujbal/agent-statusline/issues/31)
and [32](https://github.com/nachiketbhujbal/agent-statusline/issues/32),
[ADR 0049](adrs/0049-configure-context-warnings-at-stop-time.md)).

Exact candidate `e4a0d91762fbb1bc08bb891c07766bec0ea86cec` passed independent
no-findings review and the complete local gate. PR #35 closed both issues; PR
and merged-main CI passed before the annotated tag and GitHub Release.
TestPyPI and production PyPI then published and clean-install verified the same
artifact pair. TestPyPI's first clean-install attempt encountered brief Simple
Index propagation lag after exact JSON hash verification; its failed-job rerun
passed.

## 0.4.2

Each Claude render now atomically publishes a documented, versioned local
snapshot for its session. `agent-statusline metrics <session-id>` returns that
public JSON contract without requiring consumers to parse internal transcript
or ledger caches. The snapshot includes supported model, context, exact
lifetime session cost, turn, line, title, and timestamp facts; unknown optional
facts are omitted. Files are private, retained for 35 days and at most 512
sessions, and can be disabled with `AGENT_STATUSLINE_SESSION_METRICS=0`
([issue 30](https://github.com/nachiketbhujbal/agent-statusline/issues/30),
[ADR 0048](adrs/0048-publish-versioned-local-session-metrics.md)).

The installed self-test now proves the contract from synthetic data.
Independent review also ensured malformed/non-finite host cost remains absent
and that retention revalidates a selected snapshot under its per-file lock, so
a concurrent refresh cannot be deleted from stale pruning evidence. Cap
maintenance continues through other candidates when a selected snapshot is
refreshed, preserving the documented maximum without deleting the refresh.

Exact candidate `dd4b55d17faf5c7b9b86bf8283b2a1e7437ab62f` passed renewed
independent review and the complete local gate. PR #34 closed issue 30; PR and
merged-main CI passed before the annotated tag and GitHub Release. TestPyPI and
production PyPI then published and clean-install verified the same artifact
pair. Production's initial install check encountered brief Simple Index
propagation lag after exact JSON hash verification; its rerun passed.

## 0.4.1

Claude Code payload and transcript interpretation now passes through one
dependency-free normalized acquisition adapter. The adapter groups identity,
workspace, model, context, token, limit, activity, and exact-money evidence,
and omits optional facts the host did not supply. The existing renderer now
consumes that interface with unchanged rows, fields, ordering, ledger,
installer, hooks, and state files
([ADR 0047](adrs/0047-normalize-claude-acquisition-facts.md)).

Exact candidate `3193300a70dfc9d8f892cc330d694126c84e37af`
passed independent review and the complete local gate. PR #33 and merged-main
CI passed before the annotated tag and GitHub Release. TestPyPI and production
PyPI then published and clean-install verified the same exact artifact pair.

## 0.4.0

Host acquisition is now explicitly separate from host presentation. A current
Codex inspection confirms that stable lifecycle hooks can trigger future local
acquisition, while the footer remains limited to built-in widgets and cannot run
this renderer. A privacy-bounded rollout inventory found exact token and session
facts but no exact cost field; Codex evidence therefore cannot update the
currency ledger ([ADR 0046](adrs/0046-separate-host-acquisition-from-presentation.md)).

No adapter, hook, configuration change, display change, or runtime behavior was
implemented in this architecture release.

## 0.3.6

Package-index publication is now an explicit post-release promotion rather
than an automatic continuation of every tag build. Paired manual
`publish-testpypi.yml` and `publish-pypi.yml` workflows promote the existing
GitHub Release wheel and source archive without rebuilding them. Each binds an
annotated tag reachable from exact `main`, revalidates and hashes the two
release assets, grants OIDC authority only to a two-action environment-gated
publisher, and then requires exact public-index hashes plus an isolated Python
3.9 install and self-test. Production preparation also proves that TestPyPI
already reports those exact hashes. Stored credentials, cross-run artifacts, ambient
files, collision skipping, conditional evidence, and rebuilds fail closed
([ADR 0045](adrs/0045-promote-github-releases-through-separate-package-index-workflows.md)).

The production index verifier now supports PyPI's version-specific JSON
endpoint alongside TestPyPI. The existing v0.3.5 GitHub Release artifacts were
promoted unchanged to production PyPI after this workflow-only support landed
on `main`; its already successful TestPyPI upload was not repeated. Production
run 34797988834 passed exact public hashes and isolated Python 3.9 installation.

Independent review demonstrated that a workflow shell default could disable
implicit fail-fast behavior and that an extra preparation step could replace
files after their hashes were recorded. Every multi-command evidence script now
sets its own fail-fast options, canonical top-level structure rejects shell
defaults, and exact digests lock the ordered preparation and verification
blocks. Mutations and an executable bad-ref regression prove that shell
overrides and post-hash replacement fail before publication. Both GitHub
environments now permit only branch `main`, require maintainer approval, and
allow no bypass. TestPyPI's sole active publisher now names
`publish-testpypi.yml`; production PyPI remains bound to `publish-pypi.yml`.

Project instructions now default future work to the smallest proportionate
change and prohibit unsolicited hardening or expanded release ceremony while
preserving the existing mandatory safety and release checks.

The independently reviewed release passed protected PR and merged-main CI,
tag-triggered GitHub Release creation, the renamed TestPyPI publisher, and
production PyPI promotion. All three public locations report the same wheel and
source hashes. The local uv-managed installation was upgraded from production
PyPI to 0.3.6 with unchanged Claude Code settings and an isolated self-test.

## 0.3.5

The public README is now a focused product landing page and package-index
description rather than an inventory of internal project records. It leads with
the complete status-line output, the short installation and verification path,
the data shown, local privacy and exact-money guarantees, common commands, and
concise update, removal, and development guidance. Detailed handoff, release,
review, research, and architecture history remains tracked in the repository
without being promoted as the prospective user's primary journey
([ADR 0044](adrs/0044-keep-the-readme-as-a-product-landing-page.md)).

The release stages production package-name commands for `uv tool`, `pipx`, and
`pip`. Production PyPI publication remains a separate post-release promotion
of these exact artifacts.

Independent review corrected the retained output example so its process-memory
percentage, memory bar, and named tool counts agree with the renderer. It also
distinguishes atomically replaced state from the rate-limit log's locked,
durable append path rather than overstating one persistence mechanism for every
state file.

The CI documentation-only classifier now explicitly excludes root-level
Markdown as well as nested documentation. Executable regressions prove that
`README.md`, `HANDOFF.md`, and nested docs retain the ancestry-only lane while a
source change still selects the full Linux and macOS gate. Public-readiness
policy pins the exact reviewed path boundary so the mismatch cannot silently
return.

Independent review then demonstrated that checking only the diff line and the
presence of both output strings would still accept a changed base expression or
a trailing `full=false` override. The policy now exact-matches the complete
scope step, and mutation tests reject both bypasses before either could skip
required source or workflow evidence.

A renewed review found the next trust boundary: downstream jobs consumed the
`checks` job output without policy proof that it came from the reviewed scope
step. The policy now exact-maps that job and its sole output, rejecting false,
missing, duplicate, quoted, conditional, and nonblocking overrides.

## 0.3.4

The release pipeline now sends the exact build-once artifact pair to TestPyPI
through a dedicated manually approved environment and a short-lived trusted
publishing identity. The publication job waits for both the read-only build and
GitHub Release, receives only `id-token: write`, downloads the named artifact,
and invokes one immutable-pinned PyPA action. It cannot rebuild, execute a
script, read a stored package-index credential, skip an existing filename, or
target production PyPI.

A separate read-only job polls the version-specific TestPyPI JSON endpoint
within fixed attempt, delay, response-size, and request-timeout limits. It
requires the exact v0.3.4 project, wheel/source filenames, distribution types,
and build-job SHA-256 hashes. It then installs the exact wheel from TestPyPI in
a fresh Python 3.9 environment with no dependencies or source fallback,
verifies the command version, and runs the installed self-test against
disposable state. Deterministic policy and unit tests fail closed on privilege,
topology, endpoint, artifact, retry, credential, and isolated-install drift
([ADR 0043](adrs/0043-publish-exact-artifacts-to-testpypi-with-gated-oidc.md)).
Independent review additionally proved and corrected the installed command from
the invalid `--selftest` option to the real `selftest` subcommand, then required
exact input maps for both publisher actions so quoted credentials,
collision-skipping aliases, and cross-run or cross-repository artifact sources
fail closed.
The command-shape regression explicitly loads this checkout's source, so it
also passes in the Release job's deliberate `--no-install-project` environment
from an unrelated working directory.

Production PyPI, production package-name installation, runtime behavior,
runtime dependencies, display, accounting, live Claude Code, and Codex host
work remain outside this release.

## 0.3.3

The tag-triggered pipeline now builds and validates one exact wheel/source pair
inside a read-only job using the committed uv lock and exact uv version. It
records exact filenames and SHA-256 hashes, transports only one workflow
artifact named for the tagged commit, and rejects additional, symlinked,
renamed, version-disagreeing, or hash-disagreeing files.

Only the dependent GitHub Release job receives repository-content write
permission. That job downloads and verifies the named pair without rebuilding,
then publishes two explicit paths rather than ambient `dist` contents. The
public-readiness policy and synthetic mutations fail closed if future edits
weaken permissions, dependency order, build uniqueness, artifact identity, or
the exclusion of package-index authority. Release-only Twine 7 removes the
v0.3.2 local/hosted metadata-checker mismatch without changing the package's
empty runtime dependency set or Python 3.9 support
([ADR 0042](adrs/0042-build-once-and-promote-exact-release-artifacts.md)).

TestPyPI, production PyPI, OIDC, hosted environments, accounts, credentials,
package-name installation, runtime behavior, and live Claude Code remain
outside this release.

## 0.3.2

The public package surface now names standard source, issue, documentation, and
changelog URLs. README links are absolute so the same long description remains
usable when rendered outside the GitHub repository, including a future package
index page.

Installation guidance now distinguishes package format from package manager:
`uv tool` remains the recommended isolated command installation, `pipx` offers
the same isolation model, and `pip` is supported in the selected Python
environment. Until production PyPI publication lands in its own release, all
three continue to install from the immutable public Git tag. This release does
not change runtime code, dependencies, workflows, live configuration, or any
package index ([ADR 0041](adrs/0041-stage-pypi-distribution-as-independent-patches.md)).

## 0.3.1

A fresh renderer process no longer imports `argparse`, `subprocess`, or
`shutil`. Ledger argument parsing and probe subprocess support load only when
those colder paths execute; terminal-width detection keeps its environment,
positive terminal, and fallback behavior without `shutil`. An unusable
zero-column terminal result now consistently selects the existing fallback on
every supported Python version; Python 3.9 previously returned zero at that
edge. Atomic state publication now creates the same private, exclusive,
same-directory temporary directly, with a bounded collision retry and unchanged
lock, flush, replacement, cleanup, and permission guarantees
([ADR 0040](adrs/0040-remove-avoidable-hot-path-imports.md)).

The new isolated benchmark command reports interpreter, import-only, warm, and
cold timing distributions plus the warm/interpreter ratio. Results remain
informational rather than a wall-clock CI gate. Deterministic tests enforce the
import budget and terminal-width/storage behavior. Benchmark children load the
exact checkout source explicitly, so the command does not depend on an editable
or wheel installation. Apart from the unusable zero-width normalization, the
approved ten rows, fields, priorities, runtime dependencies, accounting, and
live configuration are unchanged.

## 0.3.0

The independently reviewed and released v0.2.1 through v0.2.14 hardening train
is now the explicit production-ready supported public baseline. The historical
integration branch remains superseded source material and is not merged into
this release.

The package maturity classifier now reports `Production/Stable`, and the normal
no-clone installation and upgrade commands point at the immutable v0.3.0 Git
tag. This milestone changes no runtime source, renderer output, approved row or
field, dependency, installer, workflow, state, or live configuration. PyPI
publication remains a separate future decision.

## 0.2.14

Full-scope pull requests, `main` pushes, and manual runs now add one automatic
macOS lane to the complete Linux Python matrix. The stable branch-protection
result requires both hosted test lanes to pass for full scope and both to be
deliberately skipped for documentation-only scope; missing, failed, cancelled,
or inconsistent results fail closed. The public-readiness verifier locks that
topology and the macOS test/probe evidence in place.

Current documentation now reflects the public repository and released v0.2.13
boundary. Normal users install the command-line tool directly from an immutable
public Git tag without manually cloning; a future package-name install still
requires a separate PyPI publication. Runtime behavior, the ten-row renderer,
dependencies, live state, and current installed wiring are unchanged.

## 0.2.13

Artifact and reachable-history privacy checks now fail closed on every regular
member or blob above the two-MiB audit boundary instead of silently skipping
it. Synthetic regressions cover both paths, and a renewed strict scan confirms
that the ordinary reachable graph contains no oversized blob.

The historical Actions exposure inventory downloaded and scanned all retained
run logs and artifacts. Sixteen unsafe CI source-distribution artifacts carrying
the superseded ADR 0018 billing phrase were deleted with explicit authorization.
The post-deletion snapshot verified all 41 then-retained logs and all ten
remaining artifacts in a complete second scan. Current tracked records now
reflect the released v0.2.12 boundary and the completed public baseline.

The repository is public. Active no-bypass ruleset `22966865` protects `main`
with mandatory pull requests and resolved review threads, a strict required
GitHub Actions result, and blocked deletion and force-push. CI exposes one
stable aggregate result that requires the always-on policy job and either the
complete Python matrix or its deliberate documentation-only skip. The
aggregate accepts only explicit full or documentation-only scope, fails closed
on missing or malformed scope, requires the exact unconditional job condition,
enables its own fail-fast shell behavior, and cannot be made conditional,
non-blocking, or shell-overridden without failing repository policy. Only the
reviewed canonical direct keys are accepted on the aggregate job and enforcement
step, so quoted, escaped, whitespace-varied, duplicate, or unexpected keys fail
closed. Runtime behavior, dependencies, Git history, release tags and assets,
and live state are unchanged.

## 0.2.12

Public documentation now matches the released package boundary, including the
installer's conditional timestamp hooks, isolated self-test, failure breadcrumb,
state guarantees, and current Codex footer limitations. A tracked public-
readiness record covers history and refs, artifacts, repository settings,
secrets and environments, hosted evidence, and the separately authorized
visibility/protection sequence.

Every third-party workflow action is pinned to a reviewed full commit SHA with
a readable release comment. A dependency-free policy check enforces immutable
action refs, the lean CI trigger/permission boundary, absence of the undefined
dependency prefix, root ignores for `/.claude/`, `/.pvt/`, and `/.worktrees/`,
and removal of exact private billing evidence from the current tree. ADR 0033
supersedes the earlier private-billing record while retaining conservative
private CI and explicit authorization for visibility or repository-setting
changes.

GitHub and repository-local no-reply controls now prevent another maintainer
merge from exposing a personal address. Automatic `main` CI validates the
generated merge identity, Release validates the annotated tagger and peeled
commit before publication, artifact policy scans archive contents, and a
deterministic audit covers ordinary reachable branches and tags. The ADR 0034
one-time rewrite and historical Release repair are complete. Twelve immutable
GitHub-managed historical pull heads remain as the explicitly accepted ADR 0035
residue.

CI now audits the complete ancestry of every pull request and `main` push,
including documentation-only refs, while skipping the expensive gate for
documentation-only changes. Release audits the tagged commit's complete
ancestry before publication. The policy verifier enforces both workflow steps,
full checkout history, and the absence of path filters that could bypass the
audit. Runtime behavior and dependencies are unchanged.

## 0.2.11

`agent-statusline selftest` now renders the v0.2.10 synthetic contract in a
fresh child process with isolated private home, configuration, state, and
working directories. It derives expected labels from authoritative `ORDER`,
verifies all ten rows and private regular state entries, suppresses child output,
and runs against the installed wheel in CI
([ADR 0029](adrs/0029-self-test-with-isolated-state-and-safe-failure-evidence.md)).

Unexpected renderer exceptions now leave a private atomic breadcrumb containing
only schema, UTC time, fixed phase, and exception type before the original error
continues. Messages, tracebacks, payloads, paths, commands, and filenames are
excluded; malformed input and routine closed pipes create no breadcrumb, and a
breadcrumb write failure cannot mask the renderer failure. Runtime dependencies
remain empty.

## 0.2.10

A committed privacy-neutral payload and transcript now drive the same exact
renderer contract in pytest and in CI's installed-wheel smoke. Runtime
materialization replaces template paths and assistant/reset clocks with current,
absolute values inside a disposable workspace. Both environments isolate
`HOME` and `AGENT_STATUSLINE_STATE`, render from an unrelated working directory,
and require all ten labels in `ORDER` plus transcript-derived cache, token, tool,
and timing evidence ([ADR 0028](adrs/0028-gate-the-installed-renderer-with-synthetic-evidence.md)).

CI now builds once and installs that wheel without dependencies before the
installed-shape smoke. Artifact policy requires the evidence in the source
distribution and excludes it from the runtime wheel. Runtime behavior and
dependencies are unchanged.

## 0.2.9

Rendering now measures printable terminal cells rather than code-point count,
so wide and combining Unicode remain within the physical width budget. Every
label, separator, and segment is sanitized before fitting: only the package's
exact SGR styles survive, while other escapes, line controls, format controls,
and bidirectional controls are removed. Clipping stays on complete code-point
boundaries, and continuation indentation is retained under the host's observed
leading-whitespace behavior ([ADR 0027](adrs/0027-measure-cells-and-sanitize-terminal-output.md)).

Nested Git branch discovery no longer changes the current-workspace path used
by the `SYSTEM` disk probe. The 5h/7d allowance value is now a floored integer,
preventing a fractional value below 100 from displaying early exhaustion; the
burn-rate decimal and numeric overage boundary are unchanged.

## 0.2.8

Project authority and continuation state are now recoverable from tracked,
public-safe files. `AGENTS.md` is the authoritative instruction record,
`HANDOFF.md` is the concise current-state record, and research is separated from
release commitments. [ADR 0026](adrs/0026-coordinate-one-owner-and-one-reviewer.md)
establishes one branch owner and one independent reviewer, serial review with at
most one reviewer active, owner-only corrections, and renewed exact-SHA review
after any correction.

A deterministic documentation check validates relative Markdown links, ADR
index/file agreement and intentional reservations, release-version agreement,
the ownership/review boundary, and public-safe governance text. Runtime,
rendering, installation, accounting, storage, live configuration, workflow
triggers, and repository visibility are unchanged.

## 0.2.7

Ephemeral observation state now has explicit lifecycle bounds
([ADR 0025](adrs/0025-bound-ephemeral-observation-state.md)). Probe rows expire
after seven days and the active row plus the 255 newest remaining observations
are retained. Transcript rows expire after 35 days, are capped at 512 while
preserving the active transcript, and update their access time no more than
hourly. Legacy transcript rows receive a safe first-access timestamp so they
can age out without being discarded during migration.

The diagnostic rate-limit history is compacted at one MiB under its existing
exclusive lock and atomic publication path. Compaction discards malformed rows
and retains the newest whole valid records that fit, always preserving the
newest observation. Unchanged histories below the boundary still inspect only
the tail. Private modes, final-entry refusal, failure cleanup, transcript
offset/totals coupling, all output rows, and accounting semantics are unchanged.

## 0.2.6

Process evidence on the `SYSTEM` row is now cached by the host's opaque session
identifier, with a separately namespaced parent-PID fallback when the identifier
is unavailable ([ADR 0024](adrs/0024-scope-process-probes-by-session.md)). Two
concurrent sessions can no longer display each other's PID, process count, or
resident memory during the probe TTL. Per-session and machine-wide values still
come from one process snapshot, the existing eight-second reuse remains intact,
and cache-retention limits remain the separate v0.2.7 boundary.

## 0.2.5

Rolling `24h`, `7d`, and `30d` costs now use timestamped positive lifetime
deltas instead of assigning an entire session lifetime to its latest update
([ADR 0022](adrs/0022-account-rolling-costs-with-timestamped-deltas.md)).
Existing lifetimes migrate as non-accrual seeds: provably in-window amounts are
included, ended-before amounts are excluded, and uncertain amounts produce an
exact `≥` lower bound. Assistant timestamps drive attribution when available,
with observation fallback and a future-time clamp. Each horizon decides
completeness independently, invalid or non-finite evidence cannot make an exact
claim, and valid journal evidence is retained for 35 days.
Schemaless partial journals are preserved as incomplete evidence rather than
silently replaced, and a storage failure before the ledger updater runs marks
current-payload-only rolling amounts as lower bounds.
String session identifiers remain opaque and backward compatible, including a
legacy empty-string key. A first-sighting seed receives a start time only from
a positive, representable host duration; missing or unusable duration remains
explicitly unattributed.
UTC assistant timestamps ending in `Z` are normalized for consistent
attribution on every supported Python version.
Journal clocks use their documented whole-second precision for inclusive
cutoffs, and an event observed before its journal start keeps every window
incomplete and cannot be pruned as valid history.

Lifetime session, resume/base/run, `last5`, `all`, row order, and every non-cost
field remain compatible. Ledger mutation and event publication stay inside the
v0.2.4 locked atomic transaction; no runtime dependency is added. Source-
distribution paths are now root-anchored, and both CI and Release reject
archives containing private Relay views, local worktrees, or repository state.

## 0.2.4

Package-owned runtime state is now private and serialized through one
dependency-free storage service
([ADR 0021](adrs/0021-lock-and-privatize-runtime-state.md)). Ledger, transcript,
probe, payload, context-hook, session-close, and rate-history updates use
per-file advisory locks; replacement writes use unique same-directory `0600`
temporary files, flush and sync before atomic publication, and leave prior bytes
intact on ordinary publication failure. New state roots are `0700`, state and
lock files are `0600`, and final symlink or non-regular state entries are
refused rather than followed.

Malformed nested package caches and decoder resource errors fall back safely
without losing valid siblings. State-root setup is deferred until storage is
actually used, so an unusable optional root or transcript-cache failure no
longer suppresses stateless rendering; unsafe entries and failed writes remain
refused. Transcript offsets are reused only with mapping-shaped totals, avoiding
silent zero totals when malformed cache state requires replay. Concurrent
ledger, transcript, probe, and rate-history writers preserve their accepted
per-file semantics, including exact computed results when publication fails
after an update has run. Atomicity is per file, not across files; deliberate
same-user pathname races and Windows support remain outside the practical
local-tool boundary. All ten output rows, valid display behavior, and existing
cost-accounting semantics are unchanged; no v0.2.5 accounting model is included.

## 0.2.3

Malformed but valid JSON from the host now degrades safely instead of removing
the status line ([ADR 0032](adrs/0032-normalize-malformed-host-input-at-the-boundary.md)).
Non-object payloads use the minimal fallback, non-object transcript rows are
ignored while later valid rows still count, and bounded finite coercion protects
payload, transcript, and formatter numeric paths. Invalid path, sequence,
permission-mode, and session-identifier shapes now fall back safely as well,
and transcript conversation identifiers and tool names can no longer poison
incremental or accounting state. Valid output is unchanged and an absent cost
is not converted into zero.

## 0.2.2

Establish the locked, reproducible local development and release gate
([ADR 0023](adrs/0023-use-a-locked-local-quality-gate.md)): a committed
`uv.lock`, pre-commit hooks running Ruff, Black, and mypy from the locked
environment, and subprocess-aware coverage measurement. Tooling only --
runtime behavior, dependencies, and the build backend are unchanged.
Formatting is no longer exempted for dense render code; source layout was
never part of the status-line output contract.

## 0.2.1

Installation and removal now mutate only configuration this package owns
([ADR 0020](adrs/0020-own-only-managed-configuration.md)). Also records the
practical local-tool threat model this and future installer hardening is
evaluated against ([ADR 0031](adrs/0031-practical-local-threat-model.md)).

- Preserve unrelated top-level settings, hook events, hook groups, matchers, and
  their order. Only the managed `statusLine` entry and the managed hook commands
  are added or removed.
- Fail closed on an unreadable, non-UTF-8, malformed, or non-object
  `settings.json`, and on a non-object `hooks` container. The existing file's
  bytes are left exactly as they were and no replacement is written.
- Preserve a `statusLine` entry or a `~/.claude/statusline` symlink whose
  ownership cannot be proven, rather than removing it on uninstall.
- Publish `settings.json` through a symlink instead of replacing it, and take
  the file mode from the resolved target, so a link inside the configuration
  directory keeps its indirection and settings are no longer widened to the
  symlink's own permissions. A link resolving outside the configuration
  directory is refused, with the resolved path named, rather than followed.
- Decide ownership by the exact commands this installer writes: the checkout
  form is anchored to the selected configuration directory *and* the exact
  interpreter this installation would use, and the installed form to the
  absolute path of this installation's console script. A third-party status
  line or hook is no longer claimed — neither one whose files live in a
  directory named `statusline`, nor one whose program is also named
  `agent-statusline`, nor a checkout-shape command naming some other Python
  interpreter paired with the expected script path — and so is no longer
  removed on uninstall.
- Recognize the `~/.claude/statusline/...` commands written by the released
  v0.2.0 installer, so upgrading from it replaces those entries instead of
  stacking a second set of hooks beside them, and uninstalling removes them.
  The tilde is expanded before an otherwise exact comparison, so a lookalike
  path elsewhere is still not claimed.
- Refuse to install over configuration this package does not own. A `statusLine`
  belonging to another tool, or a `~/.claude/statusline` symlink pointing at one,
  stops the install with an explanation instead of being overwritten; only one
  status line can be configured, so replacing yours would be unrecoverable.
  The refusal is keyed on the presence of a `statusLine` entry, not on being able
  to read a command out of it, so an entry in an unexpected shape — a bare
  string, a list, an object without a `command` — is protected rather than
  replaced. A `statusLine` of `null` counts as nothing configured.
  Reinstalling over this package's own entry and link stays idempotent.
- Validate every schema condition an operation depends on — the settings file's
  readability and top-level type, the `hooks` container's type, and each managed
  event's container type — before the first mutation on both the install and the
  uninstall path. A refusal now leaves no checkout symlink, no backup, no
  temporary file, and no replacement behind. A non-list event container such as
  `{"SessionEnd": "valuable"}` is refused rather than raising `AttributeError`
  partway through.
- Treat an uninstall that owns nothing as a true no-op: no `{}` is created, no
  backup is written, and unrelated settings are not rewritten. Empty hook groups
  and events belonging to other tools keep their shape rather than being
  normalized away.
- Report expected filesystem failures — a read-only or missing configuration
  directory, a failed backup, a failed publication or symlink — as a concise
  error instead of a traceback, preserving the original bytes and leaving no
  temporary file behind.
- Run installation verification against a uniquely created system temporary
  directory. It previously used a fixed `<config>/.verify-state` path and always
  removed it recursively, so an install deleted a pre-existing directory of that
  name and its contents. As a result `--dry-run` now genuinely writes nothing:
  it no longer creates the configuration directory.
- Bind settings publication to an opened directory descriptor, reached without
  following a symlink at any step from the filesystem root down to the
  configuration directory and beyond it — not only below the configuration
  directory — and create, permission, and rename the temporary file relative to
  it. Confining a path and then writing through that same path left a window in
  which swapping a checked directory for a symlink redirected publication onto
  an unrelated file outside the configuration directory; the same window existed
  at the configuration root itself, one level up from where the first fix for
  this reached.
- Bind that same descriptor once per install or uninstall and reuse it for
  every read, backup, link change, and write in the same run, rather than each
  one independently re-deriving the configuration directory's location from a
  path string. Binding correctly at one point did not protect a later point
  that re-derived the location itself: an *ordinary* directory placed at the
  configuration directory's location between two of those steps was followed,
  because refusing to follow a symlink does not refuse a plain rename.
- Decide confinement before reading, not only before writing, using that same
  binding: an out-of-tree `settings.json` symlink is refused before its
  content is read, rather than being read into memory ahead of the refusal
  that follows.
- Close the temporary settings file's descriptor on every path, including a
  permission failure between creating it and handing it to Python's file
  object. That descriptor previously leaked past the resulting error, even
  though the temporary file's directory entry was correctly removed.
- Back a valid existing settings file up before any applied mutation, publish
  atomically, and leave no temporary file behind if publication fails.
- Keep reinstallation idempotent: repeated installs never accumulate duplicate
  managed hooks.
- Make the checkout symlink and the settings rewrite recoverable as a pair: if
  an expected failure interrupts an install or uninstall after one has already
  been mutated, the other's failure rolls the link back to what it was before
  that operation began — restoring a pre-existing link to its original target,
  or removing one this run just created — instead of leaving a link and
  settings that disagree about what is installed. Restoration is itself a
  filesystem operation and can itself fail in the same rare conditions; when it
  does, that failure is now printed alongside the original error rather than
  discarded, so a link and settings left disagreeing are reported rather than
  mistaken for a clean recovery.
- Preserve fields other than `hooks` on a managed hook's containing group when
  its last managed hook is removed. Ownership covers the hook entry, not a
  user's `matcher` or other metadata beside it; a group carrying only `hooks`
  is still dropped once it is empty, and this is not the already-recorded
  choice to normalize away an empty *foreign* group, which was never claimed
  in the first place.

One deliberate exception to the ownership rule: `showMessageTimestamps` is set
to `true` when absent ([ADR 0015](adrs/0015-timestamp-hooks-are-a-stopgap.md))
and is **not** removed on uninstall, because a value already present cannot be
distinguished from one this installer added. It is stated here rather than
folded into the broader claim.

## 0.2.0

First tagged release. Ten-row width-aware Claude Code status line, cost ledger,
cached probes, incremental transcript reading, both install shapes, and no
runtime dependencies.
