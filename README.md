# demo-agent-pr-gate

Demo repository for the ControlOps **AGENT_PR_GATE** control.

This repo is configured to pass all 3 facets of the agent-pr-gate control evaluator:

1. **Workflow exists** — `.github/workflows/agent-pr-gate.yml` is present
2. **Required status check** — `agent-gate` job is a required status check on `main`
3. **Dismiss stale reviews** — branch protection dismisses stale PR reviews

## How it works

The `agent-pr-gate.yml` workflow:
- Detects agent-authored PRs (bot accounts, ControlOps markers)
- Blocks high/critical risk agent PRs from auto-merging
- Human PRs pass through unaffected
