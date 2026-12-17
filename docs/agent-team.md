# Agent team

This project uses a team of four custom agents to build Mona's Project Pulse dashboard. GitHub Copilot CLI running in a Codespace orchestrates the work.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks requests into tasks, assigns file scopes, runs phases, verifies the integrated result, and reports outcomes. It does not implement code. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repository and docs, then produces implementation plans with file assignments, dependencies, edge cases, and open questions. It does not write code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Implements code and logic, fixes bugs within its assigned files, and creates runnable-app support files such as `.vscode/launch.json` when assigned. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Handles UI/UX, accessibility, layout, and visual design, including the `.dashboard` and `.project-card` styling for Project Pulse. | `.github/agents/designer.agent.md` |

All agents follow the same git rule: none stage, commit, or push. The learner controls git operations through Copilot CLI prompts.
