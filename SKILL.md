---
name: qualia
description: "Curate robot datasets before training with Qualia. Upload LeRobot v2.1/v3 folders or ROS 2 MCAP sessions, or import a Hugging Face dataset at an exact commit. Qualia sorts the episodes into tasks and runs free automatic checks on every one (NaN values, stuck joints, jerk, noise, idle, joint limits, black frames, dropped frames); a paid VLM check reads each episode against its task. Keep or reject episodes, trim and split them, pin a version and download it as LeRobot v3, LeRobot v2.1 or MCAP, or as files for Physical Intelligence and Dream Labs. Drives the official qualia CLI and Python SDK with --json output."
version: 3.0.2
metadata:
  openclaw:
    emoji: "🤖"
    homepage: https://docs.qualia.dev
    requires:
      env:
        - QUALIA_API_KEY
        - QUALIA_BASE_URL
      bins:
        - qualia
    primaryEnv: QUALIA_API_KEY
    envVars:
      - name: QUALIA_API_KEY
        required: true
        description: Qualia API key from app.qualia.dev (Settings -> Account -> API keys). It acts as the person who made it. The free checks cost nothing; the VLM check is paid.
      - name: QUALIA_BASE_URL
        required: true
        description: "The API your account lives on: https://api.qualia.dev. The CLI's built-in default is a different host, so set it next to the key."
      - name: HF_TOKEN
        required: false
        description: Only for importing a private or gated Hugging Face dataset. Read from the environment, never passed on the command line.
    install:
      - id: uv
        kind: uv
        package: qualia-cli
        bins:
          - qualia
        label: Install the Qualia CLI (uv)
---

# Qualia

Curate robot data before training: upload it, let Qualia check every episode, rule on the episodes, pin a version, download it.

Training isn't available on plans yet. To request access, write to [support@qualia.dev](mailto:support@qualia.dev).

## Setup

### Install the skill

```bash
openclaw skills install qualia-skill
```

If `@fabbe1999/qualia-skill` or `fabbe1999/qualia-skill` fails, retry with the short slug `qualia-skill`. The skill loads as `qualia`, so its config key is `skills.entries.qualia`. Start a fresh agent turn after installing.

### Install the CLI

The skill drives the official `qualia` CLI (package `qualia-cli`, which installs the Python SDK `qualia-sdk` with it):

```bash
uv tool install qualia-cli
# or
pip install qualia-cli
```

The client and the platform negotiate the upload protocol exactly. If the platform turns the client away as the wrong version, install the version the docs name under [Installation](https://docs.qualia.dev/cli/overview.md) and keep that pin.

### Configure the key and the API

1. Sign in at [app.qualia.dev](https://app.qualia.dev).
2. Open **Settings**, then **Account** > **API keys**, click **New key**, then **Create key**. Copy it: it is shown once. Keys expire after 90 days by default.
3. Give the agent both variables:

```bash
export QUALIA_API_KEY="your-api-key"
export QUALIA_BASE_URL="https://api.qualia.dev"
```

Accounts live on `https://api.qualia.dev`, and the CLI's built-in default is another host, so always set `QUALIA_BASE_URL` with the key. Once `QUALIA_API_KEY` is set, the CLI ignores its config file, including a base URL stored there.

For OpenClaw, put both in `~/.openclaw/openclaw.json`:

```json5
{
  skills: {
    entries: {
      qualia: {
        enabled: true,
        env: {
          QUALIA_API_KEY: "your-api-key",
          QUALIA_BASE_URL: "https://api.qualia.dev"
        }
      }
    }
  }
}
```

A key acts as the person who made it, with their role, in their organization (or in some workspaces only, if it was made that way). No command needs an account id. Never print, log or echo the key.

## Verify your install

```bash
qualia version              # the CLI and SDK versions
qualia auth status          # the base URL and the key's scope; never prints the key
qualia auth whoami          # the account, workspace, person, role and scope the key acts as
```

## Machine-readable output

Pass `--json` to any command that shows data: stdout then carries JSON only. Parse stdout and branch on the exit code.

| Exit code | Meaning |
|---|---|
| 0 | Success |
| 1 | The command failed or was refused; the reason is on stderr |
| 2 | The command was used wrongly (bad arguments or options) |
| 3 | `dataset upload` only: the bytes are kept, but no episode could be derived |

## When someone asks you to clean up a dataset

Ask for what you need:

- **Where the data is:** a local folder (LeRobot v2.1, LeRobot v3, or ROS 2 MCAP sessions), or a Hugging Face dataset and its exact commit. Import one with `qualia dataset import-hf your-org/your-dataset <COMMIT_SHA> my-dataset --source-format lerobot_v3 --yes --json` (the 40-character commit, never a branch name).
- **What the robot should be doing**, if the dataset's task strings don't already say it. Qualia drafts a Task for each task it finds; a person can improve it.
- **What they want out:** which format to download, and whether to keep only the clean episodes.

Ask before spending or changing much:

- **The paid VLM check starts by itself.** On the platform default (`graph: on`) it follows preparation on every upload and reserves its whole estimate. Before the first upload, ask whether it may. If not, switch it off for the dataset right after the upload returns, before preparation ends: `qualia check policy-set <dataset> --graph off`.
- **A run you start is paid too.** Run `qualia check estimate` first, tell the user the number, and start the run only after they agree, capped with `--max-cost`.
- **Bulk rulings:** before a `keep` or `reject` with `--filter`, say how many episodes it matches and why. A keep closes the episode's open issues.
- **Never delete datasets** unless the user asks for exactly that.

## The path: upload to download

Each step and its traps, in full: the [agent guide](https://docs.qualia.dev/global/guides/agents.md). Every command takes `--help`.

```sh
qualia dataset list --kind all --json    # your datasets: uploads, merged datasets and mixtures
qualia dataset upload ./data my-data --standalone --json > receipt.json   # .dataset_id
qualia task create pour.yaml --name "Pour coffee" --json     # a file with promptTemplate: and success:
qualia task publish <task>
qualia dataset assign-task -d <dataset> --task <task> --label "<task string>" --filter 'task = "<task string>"'
qualia dataset preparation <dataset>     # starts by itself after an upload; takes minutes
qualia check policy <dataset>            # is the paid check (graph) on? free checks run on every upload
qualia check runs --dataset <dataset> --json   # the runs that follow; whole names
qualia check estimate <dataset> --json | jq -r .credits   # the most a run may spend: a ceiling, not the price
qualia check run <dataset> --max-cost <credits> --wait       # your own run; cap it at the estimate
qualia dataset checks findings <dataset> --check graph.evaluate -n 1000 --json   # verdicts, passes too
qualia check findings <dataset> -n 1000 --json               # failures, with their moments
qualia dataset keep <dataset> <episode>... --reason "passed, nothing open"
qualia dataset reject <dataset> --filter 'open_issue_codes:"graph_outcome"' --reason "failed the check"
qualia dataset version-preview <dataset> --json > preview.json   # .preview.name
qualia dataset pin <dataset> 1.0 --preview <preview-name>
qualia dataset download <dataset>:1.0 ./out
```

- The free checks (`heuristic`) run on every upload, and nothing switches them off. `heuristic.nan`, and `heuristic.frozen` on a stuck joint, block a take; the others are notes. A new take is not kept while they run (`checks_pending`).
- Where uploads are prepared, preparation starts by itself (3 to 8 minutes, sometimes far more) and the paid check (`graph`) follows it unless someone switched it off; `qualia check policy` says which applies. Link your Tasks while preparation runs. Give every wait a limit.
- `qualia dataset checks list` prints `Free checks: done` once the free checks and their re-checks are finished. Then wait for every run to end.
- An episode with no `graph.evaluate` finding was never read by the VLM check, and `state = KEPT` is not a verdict: `--filter 'judged = false'` lists what nothing judged. A keep closes the episode's open issues, so keep by name only what passed. List episodes with `--filter 'child_count = 0'`: a take that was split is otherwise listed beside its pieces.
- A version takes the episodes kept by a person or a key (`--include kept` adds automatic keeps); until anyone has kept or rejected an episode, it takes every kept one.
- The same steps in Python: `from qualia import Qualia; client = Qualia()` reads `QUALIA_API_KEY` and `QUALIA_BASE_URL`. Handheld (UMI) setup, robots and grippers, trims and splits: see the [CLI commands](https://docs.qualia.dev/cli/commands.md) and the [SDK docs](https://docs.qualia.dev/sdk/overview.md).

## When things go wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Every call is refused as unauthenticated | The key is missing, expired or revoked, or `QUALIA_BASE_URL` is not `https://api.qualia.dev` | `qualia auth whoami`; set `QUALIA_BASE_URL` next to the key |
| The platform turns the client away as the wrong version | The CLI is a different generation than the platform | Install the version named under Installation in the docs |
| `check estimate` says no episode is linked | Preparation has not linked the episodes yet | `qualia dataset preparation <dataset> --wait` |
| A VLM run is refused for what it would spend | The account cannot cover the run's ceiling | Select fewer episodes with `--filter`, or ask the user to raise the plan or spend cap in the dashboard |
| Steps are refused on an upload | The upload was added to a merged dataset | Run the steps on the merged dataset, or upload with `--standalone` |

## What stays in the dashboard

Signing in and making keys, the plan, card and spend cap, buying credits (a key can only redeem a voucher), and creating or deleting an organization.

## Live docs

The commands above are the main path. For every command and option, and for the SDK and REST API:

- Agent guide: [docs.qualia.dev/global/guides/agents.md](https://docs.qualia.dev/global/guides/agents.md)
- Every CLI command: [docs.qualia.dev/cli/commands.md](https://docs.qualia.dev/cli/commands.md)
- Everything in one file: [docs.qualia.dev/llms-full.txt](https://docs.qualia.dev/llms-full.txt)
- Dashboard: [app.qualia.dev](https://app.qualia.dev)
