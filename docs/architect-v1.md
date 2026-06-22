# 增加规划agnent builder agent and reviewer agent


Current Architecture:
- CLI: yargs with 2 commands (run and serve)
- Bootstrapping: Effect Layer system
- run command has two modes: singleShot and interactive
- interactive uses LLM.generate with tools via maxSteps
- Tools are defined inline (not using the Effect-based tool registry)
- Session persists to SQLite
What the user wants:
A proper multi-agent build system where:
1. A Planner agent creates a structured plan
2. Build agents execute the plan in parallel
3. The system handles multi-file generation reliably
Let me design this:
Architecture Proposal
┌─────────────────────────────────────────────┐
│                 CLI (yargs)                  │
│  run  │  serve  │  plan  │  build [NEW]      │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│               Agent Runtime                  │
│  ┌────────────┐  ┌──────────┐  ┌──────────┐ │
│  │ Planner    │  │ Builder  │  │ Reviewer │ │
│  │ Agent      │  │ Agent(s) │  │ Agent    │ │
│  └────────────┘  └──────────┘  └──────────┘ │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│              Tool System                     │
│  ┌────────┐  ┌────────┐  ┌────────┐         │
│  │ Read   │  │ Write  │  │ Bash   │  ...    │
│  └────────┘  └────────┘  └────────┘         │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│           LLM Runtime (@minicode/llm)       │
└─────────────────────────────────────────────┘
Key Components to Build:
1. Plan System: A structured plan format (file list, dependencies, status)
2. Planner Agent: Takes user request → generates structured plan with file specs
3. Build Agent(s): Execute individual items from the plan
4. Plan/Build CLI commands: New CLI commands for the workflow
5. Parallel execution: Execute independent file writes concurrently
6. Review step: Optional review agent to validate output
Let me think about the implementation approach:
For minicode, I don't want to over-engineer this. The key insight is:
Problem: generateText with maxSteps can't handle creating 6+ files because:
- Each tool call = 1 round trip to the LLM
- Context grows with each tool result
- Models tend to stop after 3-5 steps
Solution: Decouple planning from execution.
1. First, a Planner LLM call generates a structured spec (list of files with content/dependencies)
2. Then, write all files using Bun.write directly (no LLM round trips)
This is similar to how AI coding tools work: the "architect" plans, then the "engineer" codes.