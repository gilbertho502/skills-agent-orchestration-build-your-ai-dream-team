# Agent team

We are using GitHub Copilot CLI in this Codespace to orchestrate the custom agents that build Mona's Project Pulse dashboard.

## Orchestrator

- **Model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the specialist agents, divides the implementation into phases, delegates work by file scope, and verifies the integrated result.
- **Definition:** [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

## Planner

- **Model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan with file assignments and validation expectations.
- **Definition:** [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

## Designer

- **Model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the dashboard's usability, accessibility, information hierarchy, responsive layout, visual clarity, and Project Pulse styling.
- **Definition:** [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)

## Coder

- **Model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the assigned Project Pulse code and support files, including the static app and the VS Code launch configuration.
- **Definition:** [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)

## How the team builds Project Pulse

The Orchestrator will ask the Planner to create an implementation plan, then coordinate the Designer and Coder in phases with non-overlapping file scopes. The Designer will shape the dashboard experience, the Coder will implement `app/index.html`, `app/styles.css`, `app/project-data.json`, and the `.vscode/launch.json` configuration when assigned, and the Orchestrator will verify the integrated result and hand off the runnable dashboard.
