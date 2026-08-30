# GH600 Agentic AI Preparation Wiki

Welcome to the GH-600 preparation workspace. This wiki is the orientation
point for the Northstar enterprise scenario, the agent harness, governance
controls, and the original practice bank.

## Start here

- [Open the live study portal](https://srinivasan-govindaraj.github.io/gh600-agentic-ai-demo/index.html)
- [Read the agent harness](../docs/agent-harness.md)
- [Read the GH-600 playbook](../docs/gh600-playbook.md)
- [Open the 1,000-question study guide](https://srinivasan-govindaraj.github.io/gh600-agentic-ai-demo/study-guide.html)

## Northstar scenario

Northstar is a regulated customer portal supported by frontend, API, billing,
and infrastructure repositories. Copilot agents plan and implement changes on
isolated branches. MCP provides bounded documentation context. GitHub Actions
validates tests and security checks. Pull requests, CODEOWNERS, branch rules,
and environment approvals keep humans in control of high-impact changes.

## Study method

For every scenario, identify the intent, actor, authority, evidence, and
boundary. Then choose the smallest GitHub, Copilot, MCP, workflow, hook, or
security control that satisfies the requirement. Finish by naming the test,
artifact, log, or approval that proves the outcome.

## Repository control map

| Area | Location | Purpose |
| --- | --- | --- |
| Repository policy | `.github/copilot-instructions.md` | Always-on agent rules |
| Custom agents | `.github/copilot/agents/` | Role and tool boundaries |
| Skills | `.github/skills/` | Reusable reasoning workflows |
| File instructions | `.github/instructions/` | Path-specific constraints |
| MCP | `.github/mcp/servers.json` | Approved context and tools |
| Hooks | `.github/hooks/` | Local deterministic gates |
| Actions | `.github/workflows/` | CI, refresh, and publication |
| Ownership | `.github/CODEOWNERS` | Required human review |
| Practice bank | `docs/questions.js` | Original scenario questions |

## Content integrity

The practice material is independently authored for learning. The external
sample page is not used as a question or answer source. The weekly workflow
uses its configured URL only for public metadata and change detection, then
opens a review pull request for any generated change.

## Operations checklist

1. Keep `main` protected and require pull-request review.
2. Keep workflow defaults read-only and scope writes to the required job.
3. Store `GH600_SOURCE_URL` as an encrypted repository secret.
4. Enable GitHub Pages with GitHub Actions as its source.
5. Review generated question-bank changes before merging.
6. Run tests and governance hooks before reporting completion.