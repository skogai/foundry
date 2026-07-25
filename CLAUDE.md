# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`foundry` is a **Claude Code plugin marketplace** — a curated collection of plugins (currently `foreman`, `hush`, `razor`), not an application. There is no build step and no runtime; the deliverables are plugin manifests, skills, hooks, and their tests. End users install plugins with `/plugin marketplace add V-Songbird/foundry` then `/plugin install <name>@foundry`.

## Architecture: submodules + marketplace index

Each plugin lives in its **own git repository**, mounted here as a git submodule (see `.gitmodules`). This is the defining structural fact of the repo and the source of most of its rules.

- `.claude-plugin/marketplace.json` is the **single source of truth** for what's published and at what version. Claude Code resolves a plugin's version from `plugin.json` first, the marketplace entry second, the commit SHA last — so no `plugin.json` in a submodule ever sets `version` (it would silently mask the marketplace entry and installers would never see the bump).
- Each marketplace entry has two fields that **must move together in the same commit**: `version` (the semver users see) and `source.sha` (the exact submodule commit that version maps to). Bump one without the other and installers either see no update or silently serve stale code.
- Plugins are independent: no shared runtime, no cross-plugin effects. A change to one plugin cannot affect another.

Root community files (`CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `LICENSE`) govern *this marketplace repo*. Each plugin carries its **own** copies, generated verbatim from the `.github/PLUGIN_*_TEMPLATE.md` files — don't hand-drift a plugin's copy away from the template.

## Cutting a release (the critical workflow)

A release is not a single-repo change. In order:

1. Commit and push the change **inside the plugin's own submodule repo** first (including its `CHANGELOG.md` entry).
2. In this repo, in **one commit**: update that plugin's `version` **and** `source.sha` in `marketplace.json`, and bump the submodule pointer (`git add <plugin>`).

The `pre-commit` hook enforces the `source.sha`/submodule-pointer half mechanically, but **nothing enforces the `version` bump** — verify it by hand before committing.

## Commands

```bash
# One-time setup after cloning — enables the commit gates:
git config core.hooksPath scripts/git-hooks

# Run one plugin's test suite (submodules must be initialized):
node --test <plugin>/tests/*.test.js

# Run the git-hook tooling's own tests (what CI runs):
node --test scripts/git-hooks/*.test.js

# Verify every source.sha matches its submodule's checked-out commit:
node scripts/git-hooks/verify-marketplace-pins.js
```

Tests are Node's built-in `node:test` (Node 22 in CI). There is no lint or build. CI (`.github/workflows/validate-marketplace.yml`) validates `marketplace.json` is parseable, runs `verify-marketplace-pins.js`, and runs the git-hook tests — with `submodules: true` so plugin code is present.

## Reference-name policy (enforced, easy to trip)

**Never name another real project** — no competitors, tools, or repos used as references/benchmarks — anywhere in a public record: READMEs, CHANGELOGs, manifests, code comments, test names/fixtures, branch names, PR text, **and git commit messages** (across the root repo and every submodule). Use generic framing ("a rival tool", "a public reference") instead. The `pre-commit` and `commit-msg` hooks (`scripts/git-hooks/check-reference-names.js`) enforce this against a gitignored blocklist and fail *open* when the blocklist is absent — so a green local commit is not proof you're clear. If a hook blocks, reword generically; never bypass with `--no-verify`. Full rule: `.claude/rules/public-docs.md`.

## Public docs style

READMEs and CHANGELOGs are user-facing. Describe **current behavior and user-visible effects only** — no benchmark methodology, run tags, sample sizes, A/B setups, or history narration ("used to X, now Y"). Delete a caveat when its issue is fixed rather than softening it. Plugin READMEs are plain-language intro first, technical depth below the "How it works" divider. See `.claude/rules/public-docs.md`.

## Repo-wide dev hooks

`.claude/settings.json` registers two `PostToolUse` hooks (dev-only; they never fire for someone who merely installed a plugin):

- `run-tests-on-edit.js` — reruns a plugin's suite after an Edit/Write in its `scripts/` or `hooks/`, finding the suite by walking up to the nearest `.claude-plugin/plugin.json`. Silent when green.
- `nudge-manifest-curator.js` — nudges a manifest-curator audit after edits to `marketplace.json` or any `plugin.json`.
