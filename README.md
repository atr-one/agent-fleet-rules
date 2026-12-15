# agent-fleet-rules

Drop-in rules for running **several coding agents on one repository** - Claude Code, Codex, Cursor, Copilot, Aider - without them breaking each other's work or production.

Each rule closes a failure class we actually hit on a live platform where around a dozen agent sessions share one git tree and one production, and 94% of commits since July 2026 are co-authored by agents. The full write-up with dates, commits and impact: **[A dozen coding agents, one git tree, one prod: 8 ways it broke and the rules that fixed it](https://maslennikov.substack.com/p/a-dozen-coding-agents-one-git-tree)**.

The short version: the code the agents wrote was rarely the problem. Production broke on the mechanics around it - a shared git index, stale file copies, two deploy paths disagreeing, edits made only on a server.

## Install

Pick the file your tool reads and append it to yours (or copy it if you have none):

| Tool | File |
|---|---|
| Claude Code | [`CLAUDE.md`](CLAUDE.md) |
| Codex, Jules, Amp, Aider and other AGENTS.md readers | [`AGENTS.md`](AGENTS.md) |
| Cursor (current) | [`.cursor/rules/agent-fleet.mdc`](.cursor/rules/agent-fleet.mdc) |
| Cursor (legacy) | [`.cursorrules`](.cursorrules) |
| GitHub Copilot | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) |

All files carry the same rules; [`RULES.md`](RULES.md) is the source.

```bash
curl -s https://raw.githubusercontent.com/atr-one/agent-fleet-rules/main/CLAUDE.md >> CLAUDE.md
```

## The 8 failure classes behind the rules

| # | What broke | Example impact | Rule |
|---|---|---|---|
| 1 | Half-written work swept into another session's commit | job writes crashed for 42 minutes | stage by path; read `git diff --cached` before committing |
| 2 | Shared git index ships other sessions' staged files | 28 files committed instead of 17 | `git commit --only -- <paths>`; never `git rm` |
| 3 | Stale copy silently reverts a neighbour | data sources silently stopped being read | re-read the file right before the write |
| 4 | Deploy ships someone else's code that needs a migration | company pages HTTP 500 for ~4 minutes | read every commit you deploy; migrations first |
| 5 | CI silently rolls back a direct deploy | rollback 7 minutes later, CI green | push first, deploy second, verify after CI drains |
| 6 | Server-only edits wiped by the next deploy | sources read zero for 20 minutes | commit, then install |
| 7 | Destructive git commands in a shared tree | other sessions' work stashed or rewritten | ban stash, amend, reset --hard, clean, forced worktree removal |
| 8 | Deploy overwrites production-generated files | a partner feed dropped by 99.9% | never commit generated artifacts; exclude them from deploys |

The incident ledger (12 incidents, dated) is on Hugging Face: [maslennikovds/coding-agent-fleet-incidents](https://huggingface.co/datasets/maslennikovds/coding-agent-fleet-incidents).

## Why these are written as commands

Rules that ask for judgement ("be careful with stash") kept being broken. Classes stopped recurring once the rule became a command that is safe by construction (`git commit --only`) or a ban that leaves nothing to judge. If you add your own rules, write them the same way.

## Contributing

Hit a failure class that is not here? Open an issue with what happened, the impact and the rule that fixed it. Rules are accepted when they come from a real incident.

## License

MIT
