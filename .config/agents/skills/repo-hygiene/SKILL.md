---
name: repo-hygiene
description: >-
  Cross-repository maintenance playbooks for personal GitHub portfolios:
  Dependabot and vulnerability sweeps, consolidated dependency upgrades with
  CI blind-spot detection and major-bump runtime audits, repository archival,
  and cross-repo brand, SVG diagram, and documentation alignment. Use when
  triaging Dependabot PRs/alerts across repos, auditing or aligning multiple
  repositories, or bootstrapping a new repository to match portfolio standards.
---

# Repository Hygiene & Portfolio Ops (`/repo-hygiene`)

Orchestrate repeatable cross-repository maintenance — Dependabot/vulnerability sweeps, brand/diagram/documentation alignment, and clean repository archival — across local clones and GitHub without falling into workstation-specific traps or blind merges.

---

## 1. Dynamic Discovery (Never Rely on a Hardcoded List)

Discover the live portfolio state at the start of every sweep instead of maintaining a static repo table that drifts:

- **GitHub repositories:** `gh repo list --limit 100 --json name,visibility,isArchived,isFork,defaultBranchRef`
- **Open PRs (non-archived):** `gh search prs --owner <owner> --state open --archived=false --limit 100 --json repository,number,title,author,isDraft,url`
- **Dependabot alerts:** `gh api /repos/<owner>/<repo>/dependabot/alerts?state=open`
- **Local clones:** Scan both `~/Projects/` and `~/Documents/` (personal repos may live under either directory). Always read each repo's own `AGENTS.md` and `.github/workflows/*.yml` as the source of truth for its local test, lint, and typecheck gates.

---

## 2. Workstation Traps & Non-Interactive Mechanics

Account for these recurring local quirks before editing lockfiles or talking to remotes:

1. **SSH remotes in non-interactive shells:** If `git remote get-url origin` uses `git@github.com:` (which may prompt for an interactive SSH key passphrase), pass `-c url."https://github.com/".insteadOf="git@github.com:"` to `git fetch`, `git pull`, and `git push` so Git authenticates via `gh auth git-credential` over HTTPS without modifying repository remote config.
2. **Global `uv` cooldown (`~/.config/uv/uv.toml`):** User-global `exclude-newer` settings cause `uv lock` to serialize `[options] exclude-newer-span` into `uv.lock`, which fails GitHub Actions CI checks (`uv sync --locked` / `uv lock --check`) where that global config does not exist.
   - Verify package PyPI upload dates against the cooldown window first.
   - Lock using `uv lock --no-config` (or `--config-file uv.toml` if the repository ships its own `uv.toml`).
   - Always validate CI parity locally with `uv sync --locked --no-config --dry-run` (or `uv lock --check --no-config`).
   - When running read-only checks against an existing lockfile, pass `--frozen` so local `uv` never rewrites `uv.lock`.
3. **Workflow file pushes:** Before pushing commits that modify `.github/workflows/*.yml`, verify `gh auth status` includes the `workflow` OAuth scope.
4. **Signed commits:** Always use standard `git commit` (SSH signing enabled globally) and verify with `git log --show-signature`. Never pass `--no-gpg-sign` or `-c commit.gpgsign=false`.

---

## 3. Playbook A — Dependabot & Vulnerability Sweep

### Phase 1: Read-Only Triage & Classification
Before modifying any branch or PR, inspect every open Dependabot PR's diff, touched files, `mergeable`/`mergeStateStatus`, and **exact** CI check names alongside the repo's `.github/workflows/`:

1. **Identify already-superseded PRs:** Compare PR targets against the current default branch (`Cargo.lock`, `uv.lock`, `go.mod`, `.github/workflows/*.yml`). Flag superseded PRs to close with the exact commit/version already on the default branch.
2. **Detect CI blind spots:** Never assume green checks mean runtime safety when a repo only runs static security workflows (`gitleaks`, `opengrep`, `trivy`, `zizmor`) without unit tests, linters, or compiler checks. Always execute the native build and test suite locally.
3. **Flag major / breaking bumps:** Treat semver major bumps (`0.x -> 2.x`, `2.x -> 3.x`) and Rust `0.x` minor bumps (e.g., RustCrypto crate upgrades) as breaking until proven otherwise.
4. **Check unpatched alerts:** Inspect `security_vulnerability.first_patched_version` and any `osv-scanner.toml` suppressions before chasing alerts with no upstream fix.
5. **Spot archival candidates:** If a repo is long unmaintained, lacks tests, and has cascading dependency breakages, recommend archiving it cleanly rather than papering over stale pins.

### Phase 2: Parallel Local Consolidation & Verification
When multiple PRs touch the same manifest/lockfile under strict branch rulesets (`strict_required_status_checks_policy`), consolidate them per repo into **one tested, signed branch** (`deps/<label>`) rather than burning cycles on sequential rebases:

1. Fan out **1 isolated subagent per repository** (`invoke_subagent`) working on a clean branch from the default branch.
2. Each worker must:
   - Apply all compatible bumps together so interactions (e.g., newer `mypy` + `ruff`, or coordinated RustCrypto `digest` crate upgrades) are validated as a unit.
   - **Deep-audit major bumps:** Inspect actual call sites, installed library signatures, and run real non-mocked or transport-level checks (and bidirectional roundtrips for crypto/serialization) — never rely solely on heavily mocked tests.
   - Skip genuinely breaking bumps rather than forcing hacks; report the exact compiler or runtime root cause.
   - Run every local CI gate to `0` errors, verify clean `git status` and valid commit signatures, and **stop before `git push` or any GitHub mutation**.

### Phase 3: Confirm, Ship, Clean Up
1. Present a concise per-repo table covering upgrades, major-bump verdicts, skipped/breaking bumps, unpatched alerts, and archival candidates. Wait for explicit confirmation before pushing, merging, closing, or archiving.
2. After confirmation:
   - Push branches and open consolidated PRs; close already-obsolete PRs with clear references.
   - Watch GitHub Actions checks (`gh pr checks --watch`) until all checks pass.
   - Once merge is confirmed: squash-merge green PRs (`gh pr merge --squash --delete-branch`), close any remaining superseded Dependabot PRs (`--delete-branch`), and for confirmed archival repos merge any README archival banner and close open PRs **before** running `gh repo archive <owner>/<repo> --yes`.
   - Fast-forward all local default branches (`git fetch --prune` + `git pull --ff-only`), delete temporary local branches, and verify `gh search prs --owner <owner> --state open --archived=false` returns zero open PRs.

---

## 4. Playbook B — Portfolio Brand, SVG & Documentation Alignment

Use when aligning existing repositories or bootstrapping a new repository to match portfolio conventions:

1. **Non-colliding brand accent:** Discover existing sibling accents dynamically from local clones (`assets/*-logo.svg`, `static/favicon.svg`) and pick a distinct accent hex meeting WCAG AA contrast on both light (`#f8f8f6`) and dark (`#0d1117` / `#151718`) surfaces.
2. **Unified visual grammar:**
   - **Logo (`assets/<repo>-logo.svg`):** Frameless geometric stroke-and-via SVG, metadata-clean (zero editor bloat, zero local paths or external URLs).
   - **Architecture diagram (`assets/architecture-overview.svg`):** `820x364` dark-card (`#0d1117` outer card, `#161b22` zone cards, `#30363d` strokes, 3 horizontal zones with brand-tinted center core, `>= 4.5:1` WCAG AA text contrast, dashed `#d29922` for opt-in/write paths, `role="img"` + `aria-labelledby` + `<title>`).
   - **README structure:** Centered `160x160` logo → `<h1 align="center">name</h1>` → centered bold tagline + italic subtitle → harmonized shields.io badges + live CI badge → **Architecture at a Glance** (`width="820"`) → **Governance & Development** linking `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, and `LICENSE`.
3. **Visual & integrity verification:**
   - Render every new or edited SVG via headless browser (`google-chrome --headless=new --force-device-scale-factor=2 --screenshot=...`) and visually inspect the rendered PNG before delivering — never ship unrendered SVGs.
   - Verify exact SHA-256 parity between staged and committed assets, zero broken relative Markdown links or `#fragment` anchors, and strict OPSEC invariants (e.g., never inject tool branding into deception/air-gapped outputs).
4. **Two-stage subagent execution:** Delegate per-repo edits to parallel implementer subagents (stopping before `git push`), then audit each branch with an **independent, strictly read-only verifier subagent** before presenting results.

---

## 5. Hard-Stop Boundaries

Always pause for explicit user confirmation before:
- Running `git push` or rewriting shared history.
- Merging or closing GitHub PRs (`gh pr merge`, `gh pr close`) or archiving repositories (`gh repo archive`).
- Adding or installing any new dependency or OS/CLI tool.
- Resolving genuine scope trade-offs (e.g., adapting breaking code vs. skipping a bump vs. archiving a repo).
