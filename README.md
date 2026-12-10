# Osty agent skills

Osty (osty.dev) is a pre-install supply-chain firewall, runtime lineage, upgrade intelligence, and policy-governed fleet remediation platform for cloud-native software fleets.

This repository publishes the `osty-security` [Agent Skill](https://agentskills.io).
It teaches coding agents such as Claude Code, Codex, Grok Build and Copilot to drive the Apache 2.0 `osty` CLI correctly instead of guessing flags.

## Quick start

Install the skill with [skills.sh](https://skills.sh):

```bash
npx skills add osty-dev/agent-skills
```

Install the `osty` CLI and wire it into your agent:

```bash
brew install osty-dev/tap/osty && osty init --agent
```

The skill guides the agent, and the deterministic `osty hook pre-install` hook blocks risky installs before they run with zero exceptions, whatever the model decides.
Pair both with the public read-only MCP server at `https://mcp.osty.dev/mcp` for signed Plane 1 package, CVE backport and upgrade lookups.

## Why coding agents need a supply-chain guardrail

AI coding assistants routinely add new npm, PyPI and Go packages, bump lockfiles and configure MCP servers.
That workflow creates three concrete supply-chain risks:

- **Slopsquatting and hallucinated packages**: Attackers register package names that LLMs frequently invent so an autonomous `npm install` or `pip install` executes malicious code on the developer machine.
- **Malicious install scripts and MCP servers**: Unvetted dependencies and third-party MCP servers can exfiltrate `.env` secrets, SSH keys or cloud credentials during install or startup.
- **Policy drift**: Without explicit ground rules, an agent asked to fix a failing security check may weaken `.osty/policy.yaml` or add broad ignores instead of replacing the risky package.

The `osty-security` skill trains Claude Code, Cursor, Codex and Antigravity to verify lockfiles and AI artifacts before install, explain blocks offline, and treat exit codes and signed verdicts as hard boundaries that must never be bypassed.

## What the skill does

| Task | Command the agent runs |
| --- | --- |
| Run the zero-auth local stdio MCP server (`xray_repo`, `verify_lockfile`, `verify_ai_artifact`, `validate_policy`) | `osty mcp --root . --offline` |
| Gate a lockfile before install | `osty verify --lockfile <path> --json` |
| Write and check `.osty/policy.yaml` | `osty policy validate <path>` |
| Explain offline why a package or CVE is allowed, held or blocked | `osty explain --package\|--lockfile\|--cve ... --cache <path>` |
| Export OpenVEX v0.2.0 or signed JSON remediation evidence | `osty compliance openvex`, `osty compliance export` |
| Sign and check CI provenance | `osty stamp`, `osty stamp verify`, `osty stamp keygen` |
| Move signed intelligence into an air gap | `osty airgap export`, `osty airgap import` |

The agent loads the skill when a task adds, upgrades or audits dependencies, touches a lockfile, asks whether a package or CVE is safe, sets up CI supply-chain gates or provenance, or edits `.osty/policy.yaml`.
It also learns the ground rules: exit codes are the contract, verdicts come only from the signed local cache, and a failing gate is reported, never bypassed by weakening the policy.

## Install

With the [skills CLI](https://skills.sh), which detects the agents you use, including Claude Code, Codex, Grok Build and Copilot:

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

To expose `xray_repo`, `verify_lockfile`, `verify_ai_artifact`, and `validate_policy` directly as native zero-auth local MCP tools in Claude Code (with zero OAuth login, zero source upload, and zero workspace writes):

```bash
claude mcp add osty-local -- osty mcp --root . --offline
```

Pair `osty mcp` with the public remote MCP server at `https://mcp.osty.dev/mcp` for signed Plane 1 verdicts and distro backport lookups.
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
