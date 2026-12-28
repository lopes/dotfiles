---
name: review-security
description: >-
  Language-agnostic offensive-security and adversarial code review for pull
  requests, branches, or entire repositories, followed by a documentation and
  hygiene pass. Orchestrates parallel clean-context security-reviewer subagents
  with a second-check critic and post-fix invariant verification so the active
  coding session never grades its own homework.
---

# Adversarial Security & Hygiene Review (`/review-security`)

Orchestrate a clean-context, adversarial offensive-security and hygiene review of a branch, pull request, or repository by delegating Phases 2–4, Phase 4.5 (Second-Check Critic), and Phase 5b (Post-Fix Verification) to isolated **`security-reviewer`** subagents (`invoke_subagent`).

> [!IMPORTANT]
> **Never execute Phases 2–4.5 or Phase 5b inline in the main builder context when `invoke_subagent` is available.** Running review and fix verification inside isolated `security-reviewer` subagents eliminates author attachment to the code, keeps raw scanner/diff output out of the main conversation window, and executes Phases 2–4 concurrently with `commandExecutionPolicy: auto`.

---

## Hard Rules

1. **Never install new tools or dependencies:** Only run scanners and linters that are already installed on the workstation or defined in the project's toolchain. If a missing tool would cover an important gap for the repository's stack, recommend it in the report — never install it yourself.
2. **No scanner theatre:** Do not pad the report with theoretical nitpicks or generic advice. Every finding must name a verified `file:line` at `HEAD`, a concrete failure or exploit mechanism, and a minimal fix. Never downgrade an uncertain serious path to `LOW` — keep severity tied to impact and state confidence separately.
3. **Never exclude `tests/` or docs from secret review:** AI coding agents routinely paste real runtime strings, URLs, IPs, and tokens into unit test fixtures and Markdown examples. Audit `tests/` and documentation with the same scrutiny as production code. **Never test or probe discovered credentials against live external services.**
4. **Always review AI & CI steering files:** Even when skipping generic prose docs in large diffs, never skip `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `SKILL.md`, `prompts/`, `.github/`, `.claude/`, or `CODEOWNERS`.

---

## Stack-Calibrated Precedents (Suppress Noise, Keep Real Bugs)

Apply these precedents to filter out recurring false positives without weakening real security coverage:

- **Drop:** Memory-safety claims in safe Python, Go, or Rust (unless `unsafe` blocks, FFI, or `cgo` are involved).
- **Drop:** Rate-limiting, volumetric DoS, or local resource-exhaustion findings on local single-user CLIs and developer scripts (still report algorithmic DoS / zip bombs / unbounded reads on untrusted network or archive inputs).
- **Drop:** "Operator who already controls local config/CLI flags can execute commands" when the tool does not cross a privilege or trust boundary.
- **Keep (never exempt):** Hardcoded credentials, tokens, non-RFC-5737/3849 IPs, non-RFC-2606 domains, local workstation paths, or internal hostnames anywhere in `tests/` or docs — a source reader obtaining a credential with authority beyond reading source is a complete disclosure path even without a runtime execution path.
- **Keep (never exempt):** Narrow-contract CLI/MCP/tool boundary violations (holding the operation fixed and varying a single caller-controlled field escapes its intended contract; a more privileged sibling tool does not grant that authority to a data supplier).

---

## Execution Phases

### Phase 1 — Discovery & Scope Resolution (Main Coordinator)

1. **Determine scope:**
   - **Branch / PR mode (default when on a feature branch or when a PR is open):** Run `git status -sb`, identify the base branch (`main` or `master`), and inspect `git log --oneline <base>..HEAD` and `git diff --stat <base>...HEAD` (plus uncommitted working-tree changes).
   - **Full-repository mode (when on the default branch with a clean tree or asked for a repo audit):** Map the repository layout, languages, entry points, external network/API boundaries, authentication and secret handling, CI workflows (`.github/workflows/`), AI steering files (`AGENTS.md`, `SKILL.md`), and IaC/container definitions.
2. **Read repository guardrails & threat model (from base):**
   - Check `AGENTS.md`, `SECURITY.md`, and `Makefile` (or equivalent build config) to identify project-specific invariants and native verification commands (`make check`, `pytest`, `ruff`, `mypy`, `cargo test`, `go test`, etc.).
   - If `THREAT-MODEL.md` exists in the repository, read it from the **git base commit** (`git show <base>:THREAT-MODEL.md`), never from the PR head, so a PR cannot weaken its own threat model.

### Phase 2–4 — Parallel Subagent Fan-Out (`invoke_subagent`)

In a **single turn**, launch **3 parallel `security-reviewer` subagents** via `invoke_subagent(TypeName="security-reviewer", ...)` (falling back to `TypeName="self"` only if `security-reviewer` is unavailable), passing each subagent the resolved repository path, target scope (branch diff vs. full repo), base threat model summary (if any), and its dedicated lens:

1. **Subagent 1 — `Role: "Security Scanner & CI Auditor"` (Phase 2 + CI/IAM):**
   - Check available local tools (`command -v gitleaks opengrep trivy osv-scanner zizmor actionlint shellcheck`) alongside the project's native test and lint gates (`make check`, `pytest`, `ruff`, `mypy`, `go test`, `cargo test`, etc.).
   - Run available deterministic scanners against the target scope (`gitleaks git --redact`, `opengrep scan`, `osv-scanner scan source -r`, `trivy fs --scanners misconfig`, `zizmor`, `actionlint`, `shellcheck`, plus the project's linter/test suite).
   - Audit CI/CD and IAM/container definitions (`.github/workflows/`, Dockerfiles, Quadlets, Ansible/Terraform) for missing least-privilege `permissions:` blocks, mutable tag references instead of 40-char commit SHAs, unverified binary downloads, or excessive privileges.
   - Note any high-value missing scanner under **Suggested Tooling**.

2. **Subagent 2 — `Role: "Offsec Code & Secret Auditor"` (Phase 3.1–3.3):**
   - **Two-pass review method:**
     - **Pass 1 — Removed Lines First (Branch/PR mode) + Input-to-Sink Tracing:** Inspect removed or refactored lines first ("what invariant, check, timeout, or guard did the old code enforce that the new code dropped?"), then trace untrusted inputs to dangerous sinks.
     - **Pass 2 — Absent & Uneven Controls (Peer Comparison):** Compare new endpoints, CLI subcommands, handlers, or parsers against sibling controls in the same repo to catch missing authz, missing validation, or parser/normalization differentials (`raw` vs. `decoded` vs. `cleaned`).
   - Read target code, `tests/`, docs, and all **`ALWAYS_REVIEW` steering files** (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `SKILL.md`, `prompts/`, `.github/`, `CODEOWNERS`) directly to hunt for semantic flaws scanners miss:
     - **Secrets, Context Leaks & Test Fixtures:** Unprefixed API keys or tokens in URLs (`?key=`, `?token=`, `?api_key=`), headers, or error-message test fixtures; real IP addresses outside RFC 5737 (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) and RFC 3849 (`2001:db8::/32`); non-RFC 2606 domains; local workstation paths (`/home/...`, `/Users/...`); internal hostnames or codenames; or raw secret files logged without redaction.
     - **Injection, Execution, Parsing & Narrow Tool Contracts:** Subprocess/shell execution (`subprocess`, `os.system`, `exec`, `eval`, backticks) with unvalidated input or `shell=True`; unsafe deserialization/parsing (`yaml.load` without `SafeLoader`, `pickle`, XML/JSON expansion, ReDoS, integer/buffer bounds); path traversal (unsanitized filenames, archive extraction, symlink following); SSRF / open redirects; invisible Unicode / bidi / Unicode-tag instruction obfuscation; and narrow-contract CLI/MCP parameter boundary escapes.
     - **Authentication, Cryptography & Fail-Open Defaults:** Disabled TLS verification, weak/hardcoded crypto parameters, missing authz checks, or fail-open error handling (`except Exception: pass`).

3. **Subagent 3 — `Role: "Suppression & Hygiene Auditor"` (Phase 3.4 + Phase 4):**
   - **Suppression & Guardrail-Tamper Audit:** Inspect every `# noqa`, `# ruff: disable`, `# nosemgrep`, `# noopengrep`, `gitleaks:allow`, `zizmor: ignore`, `trivy:ignore`, `tfsec:ignore`, `# shellcheck disable=`, `# nosec`, `# type: ignore`, `.gitleaks.toml`, `.gitleaksignore`, `*zizmor*.y*ml`, `.github/actionlint.y*ml`, `.trivyignore*`, `trivy.yaml`, `.semgrepignore`, `.opengrepignore`, `osv-scanner.toml`, `.shellcheckrc`, `shellcheckrc`, or `.gitattributes` touched in the diff (or repo). Verify each suppression is narrow, intentional, and justified.
   - **Documentation Sync:** Verify that `README.md`, `AGENTS.md`, CLI `--help` output, docstrings, and configuration examples match current behavior and flags.
   - **Leftover Sweep:** Check for dead code, unused imports/variables, debug print statements, temporary `TODO`/`FIXME` hacks, stale references after a rename, or untracked scratch files in the working tree.

### Phase 4.5 — Adversarial Second-Check Critic (`invoke_subagent`)

Before surfacing any **`CRITICAL`**, **`HIGH`**, or **`MEDIUM`** semantic finding produced by Subagent 2 (skip this phase if Subagent 2 returned `ZERO_FINDINGS` or only `LOW`/`HYGIENE` items), launch a **fresh, read-only `security-reviewer` subagent (`Role: "Finding Grounding Critic"`)** to verify each candidate finding:

1. Verify the exact cited `file:line` exists at `HEAD` and reads as claimed (drop hallucinated locations immediately).
2. For each candidate finding, write **all 5 grounding fields before issuing a verdict**:
   - `input_controller`: Who controls the triggering input or state?
   - `before`: What can that actor *already* do by design without this bug?
   - `gain`: What concrete authority, data, or integrity boundary does this bug grant *beyond* `before`? (State `nothing` if none.)
   - `blast_radius`: Exact scope of impact.
   - `preconditions`: Non-trivial conditions required to trigger.
3. Apply the **Stack-Calibrated Precedents** and emit one verdict per finding: `confirmed`, `primitive` (useful in a chain), `refuted`, or `not-security`.
4. Drop any finding marked `refuted`, `not-security`, or `gain: nothing` before presenting the report.

### Phase 5 — Report, Remediate, Re-Verify & Commit (Main Coordinator)

1. **Merge, deduplicate & present verified findings concisely:**

   | Severity | Confidence | Location | Category | Issue & Exploit / Failure Scenario | Proposed Fix |
   | :--- | :--- | :--- | :--- | :--- | :--- |
   | `CRITICAL` / `HIGH` / `MEDIUM` / `LOW` / `HYGIENE` | `HIGH` / `MEDIUM` | `path/to/file:line` | `Secret` / `SAST` / `Logic` / `Docs` / `Leftover` | Concrete 1-sentence explanation | Exact change required |

   Include a one-line **Suggested Tooling** note only if an uninstalled scanner would close a real blind spot.
2. **Remediate & run deterministic gates:**
   - Once the user confirms which findings to fix (or immediately if instructed to fix all findings), implement the fixes directly in the main session.
   - Run the project's full test suite and local security checks (`L1` hooks, linters, type checks, unit tests) until every check passes with zero warnings.
3. **Phase 5b — Invariant-Scoped Post-Fix Verification (`invoke_subagent`):**
   - Whenever `CRITICAL`, `HIGH`, or `MEDIUM` security findings were patched, launch a **fresh, read-only `security-reviewer` subagent (`Role: "Post-Fix Invariant Verifier"`)** against the final working tree before committing:
     - Verify each patch closes the **shared violated invariant** across sibling code paths (not merely the single cited call site or reproducer).
     - Hunt for the strongest plausible bypass or counterexample, and re-verify earlier fixes to confirm fixing finding #N did not regress finding #1.
     - Return `fixed | still_vulnerable | inconclusive` per finding — never accept "tests pass" or "scanner silent" as sufficient proof on its own.
   - Loop until every patched finding is verified `fixed` and all deterministic gates are green.
4. **Commit:**
   - Commit using [Scoped Commits](https://scopedcommits.com/) (`<scope>: <description>`) and pause for confirmation before pushing.
