# Qualia Agent Skill 🤖🦾

Give your AI agent a robot-data curation skill. With [Qualia](https://qualia.dev), an agent uploads robot recordings, lets Qualia check every episode, keeps the good ones, and downloads a clean version ready for training.

## What can your agent do with this?

- Upload LeRobot v2.1 / v3 folders or ROS 2 MCAP sessions, or import a Hugging Face dataset at an exact commit
- Let Qualia sort the episodes into tasks and link each one to a Task
- Read the free automatic checks on every episode: NaN values, stuck joints, jerk, noise, speed, idle, joint limits, takes that are too short, black frames, dropped frames and missing camera streams
- Run the VLM check, where a model reads each episode against its task (paid: the agent asks you first)
- Keep or reject episodes, trim and split them, and dismiss issues that don't matter for the task
- Pin a version and download it as LeRobot v3, LeRobot v2.1, MCAP, or as files for Physical Intelligence and Dream Labs

## Built for agents

The skill drives the official [`qualia` CLI](https://docs.qualia.dev/cli/overview.md) and Python SDK. Every command that shows data takes `--json`, so stdout carries JSON only. A failed command exits 1 with the reason on stderr, and a command used wrongly exits 2. `SKILL.md` says when to ask the user first (before the paid check, before bulk rulings), walks the main path with the platform's own commands, and links the live docs for everything else.

## Setup

### 1. Install the skill

```bash
openclaw skills install qualia-skill
```

Current OpenClaw installers may **not** accept owner-qualified slugs such as `@fabbe1999/qualia-skill` or `fabbe1999/qualia-skill`. If either fails, use the short slug above.

Manual install is also fine:

```bash
mkdir -p ~/.openclaw/workspace/skills
git clone https://github.com/fabbe1999/qualia-agent-skill ~/.openclaw/workspace/skills/qualia-skill
```

### 2. Install the Qualia CLI

```bash
uv tool install qualia-cli
# or
pip install qualia-cli
```

The CLI and the platform must be the same generation. If the platform turns the client away as the wrong version, install the version named under [Installation](https://docs.qualia.dev/cli/overview.md).

### 3. Configure the key and the API

Make a key in the [Qualia app](https://app.qualia.dev): **Settings** > **Account** > **API keys** > **New key**, then **Create key**.

For a shell session:

```bash
export QUALIA_API_KEY="your-api-key"
export QUALIA_BASE_URL="https://api.qualia.dev"
```

Accounts live on `https://api.qualia.dev`, and the CLI's built-in default is another host, so set `QUALIA_BASE_URL` with the key.

For OpenClaw, add both under `skills.entries.qualia.env` in `~/.openclaw/openclaw.json`:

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

Keep the key out of prompts, screenshots and git.

### 4. Verify

Start a new agent turn so OpenClaw reloads its skills, then:

```bash
qualia version        # CLI and SDK versions
qualia auth status    # the base URL and the key's scope; never prints the key
qualia auth whoami    # the account, workspace, person, role and scope the key acts as
```

If the install says it completed but the agent doesn't mention the Qualia skill on the next turn, check that:

1. `~/.openclaw/workspace/skills/qualia-skill/SKILL.md` exists;
2. the skill isn't disabled under `skills.entries.qualia.enabled`;
3. `QUALIA_API_KEY` and `QUALIA_BASE_URL` are set for the agent's environment, and `qualia` is on its `PATH`;
4. you started a fresh agent turn after installing.

### Claude Code and other agents

`SKILL.md` is a self-contained instruction set. Drop it into any agent that has shell access and the `qualia` CLI installed.

## What it costs

Uploading, preparation and the free checks cost nothing. The VLM check is paid, and by default it starts by itself after preparation. The agent asks you before your first upload whether it may, and can switch it off for a dataset. A run the agent starts is estimated first, and capped at the estimate once you agree.

## Training

Training isn't available on plans yet. To request access, write to [support@qualia.dev](mailto:support@qualia.dev).

## Links

- [Qualia](https://qualia.dev)
- [Qualia docs](https://docs.qualia.dev)
- [OpenClaw](https://github.com/openclaw/openclaw)
- [ClawHub](https://clawhub.ai)

## License

MIT
