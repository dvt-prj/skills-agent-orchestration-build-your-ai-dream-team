# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build. The team is made up of four custom agents:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer. It breaks the dashboard request into phased tasks, assigns file scopes, delegates work, manages dependencies, verifies the integrated result, and reports progress without implementing the work itself. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and Project Pulse requirements, identifies technical dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the application logic and assigned code files, maintains predictable behavior and clear errors, adds required support configuration, and validates the runnable dashboard implementation. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines the UI/UX direction and builds a polished, accessible, responsive Project Pulse dashboard with clear project cards, status badges, priority treatment, and deterministic styling hooks. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |

The Orchestrator starts by asking the Planner for an implementation plan, then turns that plan into phases with explicit file ownership and dependencies. The Designer and Coder work in non-overlapping scopes where possible, with the Designer shaping the dashboard experience and the Coder implementing the application and support files. The Orchestrator verifies that the integrated dashboard hangs together and reports the final result.
