# agent-debate

<p align="center">
  <img src="assets/banner.png" alt="agent-debate banner" width="700">
</p>

AI agents debate your technical decisions — then you make the call.

Two to four agents (Claude, Codex, Gemini, Copilot) edit a shared markdown file in-place. They strikethrough to disagree, cite `file:line` as evidence, track disputes in a log, and must converge or escalate. It's adversarial code review, not a chatbot.

## What a debate looks like

Here's a real excerpt from a [3-agent debate on adding OpenRouter support](debates/1-2026-03-07-add-openrouter-support.md) (Claude vs Codex vs Gemini):

```markdown
~~Why a wrapper: Dependencies are just `curl` + `jq`, both standard
on macOS/Linux. [A1-R1]~~
Wrapper is correct, but `jq` is unnecessary dependency surface for v1.
Evidence: repo currently has no `jq` dependency, while `python3` is already
required by orchestrator (`orchestrate.sh:139,445,492,753`). Minimum viable
should be a Python wrapper using stdlib `json` + `urllib.request`. [A2-R1]

### Claude accepts Codex's corrections [A1-R2]

**Python wrapper over bash+jq:** Codex is right. Verified: `orchestrate.sh`
already requires `python3` at 4+ callsites. Adding `jq` as a new dependency
when Python stdlib can do the same job is unnecessary. Conceding. [A1-R2]
```

Agents propose, disagree with evidence, and concede when wrong. Every claim is grounded in actual code. The [full debate](debates/1-2026-03-07-add-openrouter-support.md) converged in 1 round with all disputes closed.

## Why not just ask one AI?

- **One agent has blind spots.** A second agent catches what the first missed — wrong assumptions, unnecessary dependencies, missing code paths.
- **Evidence, not vibes.** The protocol forces agents to cite `file:line`, paste log output, and verify each other's claims before agreeing.
- **Scope creep dies here.** Agents must justify every addition. "Easy to add" is not a reason. Unrelated ideas go to a parking lot.
- **You decide, they inform.** Agents converge on a recommendation. You pick what ships.

*10 debates. 12 points to Codex. 9 concessions from Claude. Gemini turned accepted fixes into production-ready plans.*

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/gumbel-ai/agent-debate/main/install.sh | bash
```

Works with [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [Codex](https://github.com/openai/codex), [Gemini CLI](https://github.com/google-gemini/gemini-cli), and [GitHub Copilot CLI](https://github.com/github/copilot-cli). Install for one agent only with `--agent claude`, `--agent codex`, `--agent gemini`, or `--agent copilot`.
Install Copilot CLI with Homebrew: `brew install copilot-cli`.

## Usage

Just tell any agent what you want:

```
"Start a debate on whether to use WebSockets or polling. Add Codex too."
```

```
"Continue debate 3 — I disagree with Codex's approach, argue for the simpler solution."
```

```
"Auto debate this auth refactor with Codex and Gemini, max 3 rounds."
```

Two modes:
- **Manual** — you switch between agent terminals, each takes a turn editing the shared file
- **Auto** — orchestrator runs agents round-robin until they converge or hit max rounds. By default it then runs a Plan phase; pass `--no-plan` to skip. Use `--skip-provider` if you want to participate as one of the agents yourself
  Plan controls: `--no-plan` (disable) and `--plan-rounds N` (default: 2).
  A reply that fails the orchestrator's checks (not a debate file, no change, missing turn tag, dropped earlier content) is sent back to the same agent with the reason, up to `--turn-retries N` times (default: 2), before the debate fails.

## Loop Review

One agent codes, the other model reviews it in the background, and the coder cannot claim "done" while review feedback sits unread. Works both ways: Claude Code codes while Codex reviews, or the reverse. Say "Loop Review on" to start, "Loop Review off" to stop — from any project, the system installs globally.

See [How Loop Review Works](docs/how-loop-review-works.md) for the 2-minute explanation, and the [Loop Review reference](docs/loop-review.md) for commands, timing, runtime files, and configuration.

## How it works

All agents follow the same [guardrails](agent-guardrails.md):

| Rule | What it means |
|------|---------------|
| **Living document** | Agents edit in-place with ~~strikethrough~~ + counter, not append-only chat |
| **Evidence required** | Every claim must cite file:line, log data, or runtime output inline |
| **Disputes tracked** | Tabular log with OPEN/CLOSED/PARKED statuses |
| **Convergence** | Every substantive change needs another agent's review; a completed round can then converge, including Round 1 |
| **Scope creep blocked** | New ideas go to Parking Lot unless required for the fix |

## Configuration

Default agents: `opus` (Claude Opus) + `codex` (OpenAI Codex). Built-in aliases:

| Alias | Agent | Effort support |
|-------|-------|----------------|
| `opus` | Claude Opus | low/medium/high |
| `sonnet` | Claude Sonnet | low/medium/high |
| `codex` | Codex | low/medium/high |
| `gemini` | Gemini (auto) | — |
| `copilot` | Copilot CLI | — |

3-agent debates: `--agents opus,codex,gemini`. 4-agent debates: `--agents opus,codex,gemini,copilot`.  
Agent count limits come from `debate.max_agents` in config (default in this repo: 4). Override per-project with a `debate.config.json` in your project root. Edit `~/.agent-debate/config.json` to add custom aliases or adjust min/max agent limits.

Every alias must declare `metering`: paid Claude calls use provider-reported cost, Codex uses configured token pricing, and intentionally unmetered adapters use `{"mode": "none"}`. Debate state records accepted and rejected calls; missing required accounting fails visibly.

## Uninstall

```bash
curl -fsSL https://raw.githubusercontent.com/gumbel-ai/agent-debate/main/install.sh | bash -s -- --uninstall
```

## Known limitations

- When running inside a host CLI session (Claude/Codex/Gemini), include `--skip-provider <host>` and take that provider's turns directly in the debate file.
- For Copilot host sessions, set `AGENT_DEBATE_HOST_PROVIDER=copilot` and use `--skip-provider copilot`.
- This project orchestrates CLIs; reliability depends on local provider CLI behavior, auth state, and model availability.
- Copilot CLI auth env precedence: `COPILOT_GITHUB_TOKEN`, then `GH_TOKEN`, then `GITHUB_TOKEN` (with Copilot Requests permission).
- Copilot Free tier is 50 premium requests/month; each Copilot turn consumes one request.
- Host-direct turns run outside the orchestrator process, so their usage is not included in orchestrator cost totals.
- Auto mode validates structure and tags, but final judgment is still human.

## License

MIT
