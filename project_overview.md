In this capstone, you build, run, and verify the four systems from this course, then write a reflection brief that defends each system's design.

You receive complete reference implementations with full test suites. You do not write code. You:

Stand each system up
Run it against its fixtures
Run its tests
Capture what it produces
Explain why it is built that way
The reflection brief's questions require citing your own run output, so generic answers will not pass.

The Four Systems
Agentic loop — processes intake conversations, calls tools to gather and classify, routes or escalates each case. Control flow driven by stop_reason.

Context strategy — compresses a long, multi-issue conversation to under half its tokens while still answering evaluation questions.

Claude Code config — a CLAUDE.md hierarchy, path-scoped rules, a custom slash command, and a forked-context skill, checked by a validator.

Layer 3 orchestrator — runs as a fresh session per shift, keeps state tiny through tiered storage and SQL pre-filtering, recovers from crashes, supports forked investigations.

Learning Objectives
By the end of this project, you will be able to:

Operate a stop_reason-driven agentic loop and identify its termination logic and the anti-patterns it avoids
Engineer a position-aware context strategy that cuts token load while preserving answerability
Configure a Claude Code harness with a CLAUDE.md hierarchy, path-scoped rules, commands, and a forked-context skill
Implement Layer 3 orchestration with tiered state, crash recovery, and session forking
Verify each system against its test suite and explain what the tests guarantee
Defend architectural trade-offs in an evidence-grounded reflection brief
Deliverables
Evidence — passing test output for all four systems (30 + 30 + 35 + 33) and the key run artifact from each, one folder per system
Reflection brief — the reflection-brief-template.md, completed, every answer citing your own run artifacts
Resources
Capstone materials (Project-Harness Engineering with Claude and Claude Code/) — README.md and reflection-brief-template.md
The four systems — each is the final-exercise solution/ of its course project: Build a Claims Intake Agent with a stop_reason-Driven Loop/exercises/03-dynamic-decomposition/solution/, Engineer a Long-Conversation Context Strategy for a Retail Support Copilot/04-assemble-and-locate/solution/, Configure Claude Code for a Multi-Surface Monorepo Team/04-plan-mode-and-explore-decision-doc/solution/, and Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad/solution/. Each project has its own README.md.
Claude API key (ANTHROPIC_API_KEY) — required for three of the four systems. Setup is on the next page.

