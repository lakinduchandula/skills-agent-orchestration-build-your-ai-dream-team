# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

- **Orchestrator** - **Claude Opus 5.5 (copilot)**. Coordinates the Planner, Coder, and Designer, assigns explicit file scopes, sequences dependencies, runs independent work in parallel, and verifies the integrated result. Defined in [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md).
- **Planner** - **Claude Opus 5.5 (copilot)**. Researches the repository and requirements, identifies edge cases and risks, and produces a phased implementation plan with file assignments and dependencies. Defined in [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md).
- **Coder** - **GPT-5.5 (copilot)**. Implements the dashboard code and required runnable-app support using clear, deterministic, testable patterns. Defined in [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md).
- **Designer** - **Gemini 3.7 Flash (copilot)**. Shapes the dashboard's UI/UX, accessibility, visual hierarchy, responsive behavior, and polished Project Pulse presentation. Defined in [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md).
