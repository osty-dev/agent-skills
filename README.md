# Osty agent skills

Osty (osty.dev) is a pre-install supply-chain firewall, runtime lineage, upgrade intelligence, and policy-governed fleet remediation platform for cloud-native software fleets.

This repository publishes the `osty-security` [Agent Skill](https://agentskills.io).
It teaches coding agents such as Claude Code, Cursor, Codex and Antigravity to drive the Apache 2.0 `osty` CLI correctly instead of guessing flags.

## What the skill does

| Task | Command the agent runs |
| --- | --- |
| Gate a lockfile before install | `osty verify --lockfile <path> --json` |
| Write and check `.osty/policy.yaml` | `osty policy validate <path>` |
| Explain offline why a package or CVE is allowed, held or blocked | `osty explain --package\|--lockfile\|--cve ... --cache <path>` |
| Sign and check CI provenance | `osty stamp`, `osty stamp verify`, `osty stamp keygen` |
| Move signed intelligence into an air gap | `osty airgap export`, `osty airgap import` |

The agent loads the skill when a task adds, upgrades or audits dependencies, touches a lockfile, asks whether a package or CVE is safe, sets up CI supply-chain gates or provenance, or edits `.osty/policy.yaml`.
It also learns the ground rules: exit codes are the contract, verdicts come only from the signed local cache, and a failing gate is reported, never bypassed by weakening the policy.

## Install

With the [skills CLI](https://skills.sh), which detects the agents you use:

```bash
npx skills add osty-dev/agent-skills
```

Or copy the skill folder by hand:

```bash
git clone --depth 1 https://github.com/osty-dev/agent-skills.git
mkdir -p .claude/skills && cp -R agent-skills/skills/osty-security .claude/skills/
```

| Agent | Project directory | User directory |
| --- | --- | --- |
| Claude Code | `.claude/skills/osty-security/` | `~/.claude/skills/osty-security/` |
| Cursor | `.cursor/skills/osty-security/` (also reads `.claude/skills/`) | `~/.cursor/skills/osty-security/` |
| Codex | `.agents/skills/osty-security/` | `~/.codex/skills/osty-security/` |
| Antigravity | `.agents/skills/osty-security/` | `~/.gemini/config/skills/osty-security/` |

The skill calls the `osty` binary, so install it too:

```bash
brew install osty-dev/tap/osty
osty version
```

Other install paths are in [`osty-dev/osty`](https://github.com/osty-dev/osty).

## Layout

```text
skills/osty-security/
  SKILL.md                         workflows and ground rules
  references/commands.md           commands, flags, environment variables, exit codes and JSON fields
  references/policy-example.yaml   a complete policy that passes osty policy validate
```

Every command, flag and environment variable in the skill is checked against the real `osty` binary before each release, and `policy-example.yaml` is checked with `osty policy validate`.

## Links

- CLI reference: <https://osty.dev/docs/cli>
- Policy reference: <https://osty.dev/docs/policy>
- Documentation index for agents: <https://osty.dev/llms.txt>
- GitHub Action: [`osty-dev/osty-action`](https://github.com/osty-dev/osty-action)

## License

Apache-2.0.
See [LICENSE](LICENSE).
