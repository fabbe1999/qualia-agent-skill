# Changelog

## 3.0.2 (2026-12-04)

A shorter `SKILL.md` (about 11 KB, was 22 KB): ClawHub's security scanner did not finish on 3.0.0 or 3.0.1. Setup, the ask-first rules and the main command path stay; the long SDK reference, handheld setup, robots and drafts are now read from the live docs, which the skill links.

## 3.0.1 (2026-12-03)

The same skill as 3.0.0, published again: ClawHub's security scanner did not finish on 3.0.0.

## 3.0.0 (2026-12-03)

The new Qualia platform: robot-data curation before training.

- The skill drives the official `qualia` CLI (`qualia-cli`, with `qualia-sdk`) instead of its own script. `scripts/qualia.py` and `scripts/qualia.sh` are removed.
- `SKILL.md` keeps a short setup and ask-first part (before the paid check, before bulk rulings), then carries Qualia's own SDK and CLI skill as the platform ships it: upload, link Tasks, wait for the checks, read the verdicts, rule, pin a version, download; handheld (UMI) setup; robots and grippers; drafts.
- The paid VLM check starts by itself after preparation on the platform default: the skill asks the user before the first upload and shows how to switch it off for a dataset.
- Hosts are qualia.dev: the app at app.qualia.dev, the docs at docs.qualia.dev, and `QUALIA_BASE_URL=https://api.qualia.dev`, now required next to the key.
- Every command in the skill checked against `qualia-cli` 0.3.0, the current release on PyPI.
- Fine-tuning commands are removed: training isn't on plans yet.
- Requirements: the `qualia` binary instead of `python3`, with a uv install spec; `QUALIA_BASE_URL` required, `HF_TOKEN` optional.
- Exit codes are the CLI's own: 0 success, 1 failed or refused, 2 used wrongly, 3 (upload only) bytes kept but no episode derived.

## 2.1.1 (2026-06-29)

Install and setup documentation hardening.

- Documented the working OpenClaw install command: `openclaw skills install qualia-skill`
- Added warnings that owner-qualified slugs such as `@fabbe1999/qualia-skill` or `fabbe1999/qualia-skill` may fail on current installers
- Added explicit OpenClaw config example for `skills.entries.qualia.env.QUALIA_API_KEY`
- Clarified that the ClawHub slug is `qualia-skill` but the loaded skill name/config key is `qualia`
- Added post-install verification and troubleshooting steps so a silent inactive install is easier to diagnose

## 2.1.0 (2026-06-10)

Agent-native release. Built for AI agents driving the CLI programmatically.

- Global `--json` flag on all commands: exactly one JSON object/array on stdout, errors as `{"error": {"code", "message", "details"}}` with matching exit code
- Stable exit-code contract: 0 ok, 1 generic, 2 usage, 3 auth, 4 insufficient credits, 5 validation, 6 not found, 7 connection
- New `doctor` command: self-test for API key, auth/connectivity, and models endpoint
- Keyword-rich skill description for agent search (VLA, pi0, pi0.5, GR00T N1.5, ACT, SmolVLA, SARM, LeRobot)
- SKILL.md sections added: Verify your install, Machine-readable output, Exit codes
- Changelog introduced

## 1.x

Initial releases: pure-stdlib Python CLI wrapping the Qualia API (models, instances, credits, projects, dataset-keys, hyperparams, finetune, status, cancel), SKILL.md instructions for ClawHub/OpenClaw agents, human-readable output only.
