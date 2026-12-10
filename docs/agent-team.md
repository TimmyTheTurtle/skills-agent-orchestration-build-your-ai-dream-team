# Agent team

I'm using GitHub Copilot CLI in a GitHub Codespace to orchestrate the team building Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Gets the plan from the Planner, assigns files to specialists, runs independent tasks in parallel, and verifies the integrated dashboard. It coordinates without writing code. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and relevant docs, then defines implementation steps, file ownership, dependencies, edge cases, and validation checks. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements and tests dashboard behavior within assigned files, fixes bugs, and sets up the Codespace preview to open the dashboard when assigned. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Designs and styles the accessible, responsive dashboard, with clear project cards, status badges, and priority indicators. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
