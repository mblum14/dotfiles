# Pi upgrades through chezmoi Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make `chezmoi update` install or upgrade Pi and its user-level resources to the revisions recorded in the dotfiles.

**Architecture:** Chezmoi deploys Pi's settings and skills before an after-apply script installs the mise-managed binary and reconciles the pinned Pi packages. Track public loose skills as vendored dotfiles and reference the private skill only through machine-local configuration.

**Tech Stack:** Chezmoi, mise, Node 24, npm, Git, Bash.

**Spec:** `docs/superpowers/specs/2026-12-24-chezmoi-pi-design.md`

## Global Constraints

- The starting Pi version is `1.11.0`.
- `chezmoi update` pulls pinned Pi versions from the dotfiles, applies user-level Pi configuration and skills, and installs the selected Pi and extensions after the files are in place.
- Project settings, credentials, trust decisions, sessions, memories, and caches stay local.
- Applying the settings must not reset Pi's changelog history.
- Do not run the migration against the live home as a test.

## Review Focus

| Failure or edge case | Test |
| --- | --- |
| A previously installed Node-global Pi shadows the new binary | T1: simulate a stale Node-global `pi`; check resolution selects the configured Pi. |
| Updating a pinned npm extension leaves the old copy installed | T1: change a fixture npm pin, apply again, and assert the version on disk, not only `pi list`. |
| A failed extension install is treated as an applied revision | T1: force a package install to fail, reapply the same source and assert it succeeds and runs again. |
| Pi force-resets a Git package with local edits | T1: dirty a tracked file, attempt a ref change, and assert the hook fails with that file unmodified. |
| The private skill is absent or already installed on the target | T2: cover both with the setting unset, then opt in using a harmless local fixture. |

---

### Task 1: Reconcile the Pi binary, packages, and settings

**Files:**
- Modify `private_dot_config/mise/config.toml`; replace the old Pi hook with `.chezmoiscripts/run_onchange_after_001_install-pi.sh.tmpl`.
- Add `.chezmoidata/pi.yaml`; replace `private_dot_pi/agent/settings.json` with `private_dot_pi/agent/modify_settings.json`.
- Add `private_dot_pi/agent/pi-slate.json` and `bin/test-pi-bootstrap`.

**Interfaces:**
- `aqua:earendil-works/pi` is the mise tool key; `pi.packages` in chezmoi data is the sole ordered list of pinned Pi package sources.
- The after script consumes the applied mise config and `${chezmoi.destDir}/.pi/agent/settings.json`; it does not consult project `.pi` packages. The hook changes when the tool config contents or package manifest changes.

- [x] **Write the isolated bootstrap check.** `bin/test-pi-bootstrap` builds a temporary chezmoi source and destination using only the Pi and mise files under test, plus temporary chezmoi cache/config/state paths and `HOME`/XDG paths. Use command fixtures to assert the after script sees an applied config and settings, uses the intended Pi and agent directory, propagates failures, and is skipped on an unchanged apply. Seed the target settings with changelog keys and put sentinels in `auth.json`, `trust.json`, sessions, and a project `.pi`; assert those are unchanged. Exercise the dirty Git package and unchanged-source retry cases from Review Focus.
- [x] **Run `bash bin/test-pi-bootstrap`.** Expect it to fail against the old install flow because it has no pinned tool or extensions.
- [x] **Implement the version sources and hook.** Add `"aqua:earendil-works/pi" = "1.11.0"` to `[tools]`; remove only Pi from the Node postinstall. Replace the curl fallback with `mise install` for the explicit Aqua tool, then invoke that installation's `pi` under mise to reconcile the pinned sources using `pi install` and `--agent-dir`. `pi update --extensions` skips exact npm pins. Stop on a failed command. Before changing a Git ref, refuse to overwrite tracked changes in its existing managed checkout. Ensure ordinary mise command resolution selects the pinned binary even when the Node-global copy remains; don't remove the old copy unless necessary to correct resolution and only after the new binary has been verified.
- [x] **Use these entries in `pi.packages`, in order.** `npm:@ogulcancelik/pi-ghostty-theme-sync@0.1.2`, `git:github.com/obra/superpowers@522986dabe61efd8bee711a6ffe30df679cf6195`, `git:github.com/DietrichGebert/ponytail@c01848810e995f356b91dfcf5d1d24fa8c5dda67`, `git:github.com/theclaymethod/unslop@0f4a07f5ca8bb400b4d4450b00d67c6e4a30b85a`, `npm:pi-subagents@0.91.0`, `npm:pi-lens@4.8.0`, `npm:pi-slate@0.4.5`, `npm:modern-web-guidance@1.0.5`, `npm:pi-hermes-memory@0.14.2`, `npm:@juicesharp/rpiv-todo@2.16.0`, `npm:@nicknisi/pi-session-name@0.5.5`.
- [x] **Render settings and capture Slate.** Read only existing settings, use strict JSON decoding, and preserve `lastChangelogVersion` and `extensionChangelogVersions` when present. Set `defaultProvider` to `bedrock`, `defaultModel` to `us.anthropic.claude-opus-5-5`, `defaultThinkingLevel` to `high`, `theme` to `system`, `hideThinkingBlock` to `true`, and `packages` to `pi.packages`. Copy `~/.pi/agent/pi-slate.json` as preferences, not other extension state.
- [x] **Verify and commit.** Run `bash bin/test-pi-bootstrap`, render the hook and check it with `bash -n`, and run a real isolated install with the pinned set. Assert `pi --version` is `1.11.0`, verify each npm manifest version and each Git HEAD, and exercise an npm pin change with an isolated fixture package. Run `git diff --check` and commit only Task 1 files. Report any install that cannot be verified.

### Task 2: Restore standalone skills and document upgrades

**Files:**
- Add public skill trees and the optional private skill link under `private_dot_agents/skills/`. Preserve the Pi aliases under `private_dot_pi/agent/skills/` and fetch standalone `unslop` at a pinned ref and checksum through `.chezmoiexternal.toml`.
- Modify `.chezmoiignore`, `README.md`, and `bin/test-pi-bootstrap`. Record upstream sources and licenses in `docs/pi-skills/`.

**Interfaces:**
- Optional `piHorizonSkillPath` in local chezmoi `[data]` points to the installed or checked-out `publishing-horizon-metrics` skill directory. Its absence leaves the existing target alone. The dotfiles never contain the private URL or skill material.
- Task 1's bootstrap check is the isolated end-to-end entry point.

- [x] **Extend the check and run it red.** Assert the public skills named below and their existing supporting files are available after apply. Assert the existing `find-skills` and `jira-integration` aliases resolve and the standalone `unslop` contents match the local copy. With no `piHorizonSkillPath`, check an existing private skill directory survives and that a fresh target skips it with guidance. Then configure a fixture checkout and assert the link resolves. Reject source content that contains private paths, credentials, or an internal skill copy.
- [x] **Add current public skills with provenance.** Snapshot `api-security-best-practices`, `clean-code`, `cloud-design-patterns`, `docker-expert`, `find-skills`, `golang-code-style`, `golang-design-patterns`, `jira-integration`, and `python-design-patterns` from `~/.agents/skills/`. Fetch the distinct `~/.pi/agent/skills/unslop` from its matching upstream commit. Retain supporting files and license notices where required. Use the skills lock only to identify public origins; do not copy the whole lock. Recreate the two existing symlink aliases to the shared skills, rather than duplicating their content. Leave the nine already tracked skill trees unchanged.
- [x] **Add private opt-in and explain updates.** Use a conditional chezmoi target for `publishing-horizon-metrics` so an unset path leaves the target unmanaged; do not copy the private checkout. Document editing the Pi tool pin and `pi.packages`, refreshing vendored skills explicitly, running `chezmoi apply` for local changes or `chezmoi update` after a pushed change, and authorising Pi separately on a fresh machine.
- [x] **Verify and commit.** Run `bash bin/test-pi-bootstrap`, verify chezmoi does not manage the planning docs, and run `git diff --check`. Commit only Task 2 files after the checks pass.
