# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer; breaks the work into file-scoped phases and delegates tasks without implementing the dashboard itself.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and dashboard brief, then produces the implementation plan with ordered steps, dependencies, file ownership, edge cases, and validation expectations.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the dashboard's UI/UX, accessibility, responsive layout, information hierarchy, visual clarity, project cards, status badges, and priority treatment.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the static application and project data, and creates the VS Code launch configuration for running the dashboard from `app/`.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)
