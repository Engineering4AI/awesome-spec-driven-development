# Awesome Spec-Driven Development (SDD) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<img width="800" alt="ChatGPT Image Jun 3, 2026, 06_23_17 PM" src="https://github.com/user-attachments/assets/e3e5149d-18cf-4cea-89b3-8bb804d534d7" />

> A curated list of awesome tools for Spec-Driven Development (SDD) - the practice of writing specifications first to guide development, testing, and documentation.

[Spec-Driven Development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) is a methodology where comprehensive specifications are created before implementation begins. This approach ensures better alignment between requirements and delivery, improves code quality, and facilitates better testing and documentation.

## Introductions

- [Awesome Agent Workflows](https://github.com/Richicinschi/awesome-agent-workflows) - 41 copy-paste workflow cards for coding agents, from spec-to-plan and task contracts with scope and stop conditions to verification gates and fresh-context review, plus real failure stories with the guardrail each produced.

- [How to write a good spec for AI agents](https://www.oreilly.com/radar/how-to-write-a-good-spec-for-ai-agents/) - Explores why specifications are becoming the most important skill in the age of AI agents.

- [Internal tool blueprints](https://github.com/samclaassen/internal-tool-blueprints) - 37 worked example specs for internal business tools (data model, numbered rules with worked examples, seed data, phased prompts and acceptance checks), 13 of them build-tested with the spec gaps each build exposed.

- [My OpenSpec workflow with Claude Code: from Jira ticket to merged PR](https://nomagic.dev/posts/agent-workflow/) - Practitioner post: eight stages built on OpenSpec (plan, plan review, code, code review, fixes, browser test, PR, archive), with a diagram of who does what at each one.

- [Requirement coverage vs test coverage](https://postcodeengineering.com/requirement-coverage/) - Why test coverage misses unimplemented acceptance criteria, and how to measure requirement coverage deterministically without an LLM. (Chinese)

- [Spec-driven development example with Claude Code](https://github.com/cxfshelter/spec-driven-development-example) - One feature from a one-sentence request to tested code, with all 14 prompts, Claude's answers and a commit for each step, plus two runs of the same request without a spec.

- [Spec-Driven Development: the book](https://github.com/felipefontoura/spec-driven-development-book) - Free open book on SDD with AI agents (EN, pt-BR), with an SDD kit for Claude Code.

- [Spec-first development: brainstorm, spec, plan, implement](https://aiarch.dev/workflows/spec-first-development) - Workflow for writing the spec before an agent codes, with the artifact each step produces, common pitfalls, and an as-built example from the author's own repo.

- [The ticket is the thinking](https://waldo.vanderlore.de/blog/spec-driven-development/) - Practitioner post on treating every task, bug and finding as a spec, so a kanban board becomes a knowledge system that compounds.

- [What Is Spec-Driven Development? A Practitioner's Guide](https://felipefontoura.com/articles/what-is-spec-driven-development) - Practitioner guide to SDD: what a spec is, the four pillars, the EARS format, a full worked spec, and when to skip it.

- [Why Claude Code Felt Dumber Than Codex (It Wasn't the Model)](https://mm7382.github.io/pec-ai-agent-training/journal-why-claude-code-felt-dumber.html) - Practitioner post: comparing CLAUDE.md and AGENTS.md showed one agent had a discuss-and-spec-before-implementing gate and the other didn't; adding the gate and a hook to enforce it.

-  [What is spec-driven development?](https://specpilot.dev/why-sdd) - The five-step workflow, an example spec, how SDD differs from vibe coding and TDD, and a table of SDD tools.

## Standards

- [agents.md](https://github.com/agentsmd/agents.md) ![](https://img.shields.io/github/stars/agentsmd/agents.md.svg?cacheSeconds=86400) - Markdown-based specification format for defining AI agent behaviors and capabilities.

- [ANSS](https://github.com/Kholomyanskiy/anss-standard) [![](https://img.shields.io/github/stars/Kholomyanskiy/anss-standard.svg?cacheSeconds=86400)](https://github.com/Kholomyanskiy/anss-standard) - Open specification standard for AI coding agents: invariants with verifiable checks, agent-first sections, and a spec review before any code is written.

- [FPF](https://github.com/ailev/FPF) ![](https://img.shields.io/github/stars/ailev/FPF.svg?cacheSeconds=86400) - First Principles Framework - Rigorous specification framework for modeling systems, methods, and knowledge with auditable assurance levels and machine-readable patterns.

- [TASKS.md](https://github.com/taskade/tasks.md) ![](https://img.shields.io/github/stars/taskade/tasks.md.svg?cacheSeconds=86400) - Open Markdown format for the build ledger a coding agent keeps: each clause of the request with its state, the decisions and exclusions, and the evidence that each built clause works.

## Specification Tools

- [adversarial-spec](https://github.com/zscole/adversarial-spec) ![](https://img.shields.io/github/stars/zscole/adversarial-spec.svg?cacheSeconds=86400) - Iteratively refines product specifications by facilitating a debate among multiple LLMs.

- [Agent Roundtable](https://github.com/amirrezaardebili/agent-roundtable) ![](https://img.shields.io/github/stars/amirrezaardebili/agent-roundtable.svg?cacheSeconds=86400) - Local-first, read-only review kit for coding agents to compare specification alternatives, surface dissent and evidence gaps, and propose acceptance tests before implementation; local roster and report UI, optional consented model APIs. MIT.

- [AgentLock Harness](https://github.com/yjfkpyu/AgentLock-Harness) ![](https://img.shields.io/github/stars/yjfkpyu/AgentLock-Harness.svg?cacheSeconds=86400) - Zero-dependency Node.js guardrails for Claude Code, Codex, Gemini, Cursor & Copilot with lightweight 2-file `alh change` workflows (lazy `SPEC.md` crystallization), 5-layer doc-code anti-drift, 6-host rule compilation, offline Web UI, and token ablation eval.

- [AI-DLC templates](https://github.com/OrgSignals/ai-dlc-templates) ![](https://img.shields.io/github/stars/OrgSignals/ai-dlc-templates.svg?cacheSeconds=86400) - Markdown templates for teams that build with coding agents: living PRD, decision record, technical spec with acceptance criteria and out-of-scope list, approval-gate checklist, agent handoff, PR intent review, test plan from spec and release feedback, plus setup lines for CLAUDE.md, Cursor rules and AGENTS.md.

- [Archcore](https://github.com/archcore-ai/archcore) ![](https://img.shields.io/github/stars/archcore-ai/archcore.svg?cacheSeconds=86400) - Spec-driven development and context engineering for Claude Code, Cursor, Codex, and GitHub Copilot — backed by project context in Git.

- [As-Agreed](https://github.com/as-agreed/as-agreed) ![](https://img.shields.io/github/stars/as-agreed/as-agreed.svg?cacheSeconds=86400) - Turns the terms of a task (limits, dates, must-nots) into a record a person confirms, then checks every term by code at the agent hand-offs you bind it to. Calls you do not bind are not checked. Writes a local, unsigned receipt per checked call, with a verdict for each term.

- [Cage](https://github.com/vitalik1921/cage) ![](https://img.shields.io/github/stars/vitalik1921/cage.svg?cacheSeconds=86400) - Deterministic contract harness for TypeScript that keeps specifications, implementations, tests, and agent review state in sync.

- [Cascade V3](https://github.com/nodaysidle/nodaysidle-cascade-v3) ![](https://img.shields.io/github/stars/nodaysidle/nodaysidle-cascade-v3.svg?cacheSeconds=86400) - Compiles a software idea into five locked markdown contracts (PRD, ARD, TRD, TASKS, AGENTS) with stable IDs.

- [converging-review](https://github.com/cppmyjob/converging-review) ![](https://img.shields.io/github/stars/cppmyjob/converging-review.svg?cacheSeconds=86400) - Claude Code skill that checks a plan or an OpenSpec change before any code is written: four reviewers look for different kinds of mistakes, every finding is checked against the code, and the rounds repeat until there's nothing left to fix.

- [DESIGN:OS Studio](https://github.com/jangtrinh/design-os-studio) ![](https://img.shields.io/github/stars/jangtrinh/design-os-studio.svg?cacheSeconds=86400) - Free, source-available (PolyForm Shield) interface design tool in Rust where coding agents write declarative `NodeSpec` JSON screen specs and apply them with `--apply-spec`.

- [dotdog](https://github.com/specdog/dotdog) ![](https://img.shields.io/github/stars/specdog/dotdog.svg?cacheSeconds=86400) - CLI tool for structured software specs. Write .dog files, compile to .dag graphs, query via MCP. Validate completeness, detect drift. 94% token savings.

- [DriftWire](https://github.com/Haswell119/driftwire) ![](https://img.shields.io/github/stars/Haswell119/driftwire.svg?cacheSeconds=86400) - CLI that detects API contract drift: validate a live API against its OpenAPI spec, or diff two spec versions for breaking changes.

- [Grove](https://grovehq.com) - Product management software for startups where the spec comes out of the decisions: a founder, developer, designer or anyone else close to the customer brings an idea, Grove asks the hard questions and checks it against the company's strategy, and the answers become the requirements, designs and outcomes that coding agents build from, with no tickets to split or keep in sync.

- [gsd-core](https://github.com/open-gsd/gsd-core) ![](https://img.shields.io/github/stars/open-gsd/gsd-core.svg?cacheSeconds=86400) - Light-weight meta-prompting, context engineering, and spec-driven development system for AI coding agents.

- [idea-to-blueprint](https://github.com/iniesohidham/idea-to-blueprint) ![](https://img.shields.io/github/stars/iniesohidham/idea-to-blueprint.svg?cacheSeconds=86400) - Agent skill for Claude Code, Codex and claude.ai that turns a raw idea into one evidence-backed build spec (web-researched stack with pinned versions, epics, Given/When/Then acceptance criteria, tests), then has the agent build one epic per fresh session.

- [intent-verify](https://github.com/hermes-labs-ai/intent-verify) ![](https://img.shields.io/github/stars/hermes-labs-ai/intent-verify.svg?cacheSeconds=86400) - Deterministic, model-free CLI that checks whether a repository still lexically covers the acceptance items in a Markdown spec before human review; a token-overlap signal, not a semantic judgment.

- [Kibi](https://github.com/Looted/kibi) ![](https://img.shields.io/github/stars/Looted/kibi.svg?cacheSeconds=86400) - Keeps requirements connected to code and tests, and checks for missing links as AI agents work.

- [lean-spec](https://github.com/codervisor/lean-spec) ![](https://img.shields.io/github/stars/codervisor/lean-spec.svg?cacheSeconds=86400) - Lightweight framework for focused specifications under 2,000 tokens designed for humans and AI assistants.

- [LumioAgentSpec](https://github.com/LumioGames/LumioAgentSpec) ![](https://img.shields.io/github/stars/LumioGames/LumioAgentSpec.svg?cacheSeconds=86400) - Multi-agent spec-driven development framework for Claude Code, Codex, Cursor, and OpenCode, with repository-versioned specs, architectural decision records, workflow skills, and cross-agent adversarial review (MIT).

- [MetaSpec](https://github.com/ACNet-AI/MetaSpec) ![](https://img.shields.io/github/stars/ACNet-AI/MetaSpec.svg?cacheSeconds=86400) - Meta-specification framework enabling AI agents to auto-generate spec-driven toolkits.

- [MySpec](https://myspec.dev) - Spec-driven development platform compiling guided developer discovery interviews into deterministic 4-file bundles (`constitution.md`, `requirements.md`, `solution.md`, `tasks.md`) with MCP server integration.

- [OpenSpec](https://github.com/Fission-AI/OpenSpec) ![](https://img.shields.io/github/stars/Fission-AI/OpenSpec.svg?cacheSeconds=86400) - Aligns developers and AI assistants on specifications before code is written.

- [openspec-scaffold](https://github.com/ciliyun007/openspec-scaffold) ![](https://img.shields.io/github/stars/ciliyun007/openspec-scaffold.svg?cacheSeconds=86400) - CLI that writes the four OpenSpec change files (proposal, spec, design, tasks) for you.

- [Pathmode](https://github.com/pathmodeio/mcp-server) ![](https://img.shields.io/github/stars/pathmodeio/mcp-server.svg?cacheSeconds=86400) - MCP server and CLI for settling the product decisions a request leaves open before a coding agent builds. The agent drafts `intent.md` with a recommendation for each open choice, and a preflight with no model call reports not ready while any choice is open. Runs locally without an account; with a free workspace, you can send a question by link to the person who knows.

- [PeerSpec](https://peerspec.byintent.dev/) - Desktop app for reviewing Markdown specs with teammates and coding agents. Discussions stay attached to the relevant passages.

- [PlanClue plan plugin](https://github.com/cxfshelter/planclue-plugin) ![](https://img.shields.io/github/stars/cxfshelter/planclue-plugin.svg?cacheSeconds=86400) - Free Claude Code plugin that lists what a request leaves open, asks once, and then writes a plan.md, spec or PRD you can review before any code.

- [punchtape](https://github.com/neurophant/punchtape) ![](https://img.shields.io/github/stars/neurophant/punchtape.svg?cacheSeconds=86400) - External state machine that locks your words as demands, has the agent write checks beside the code, and seals the finish with a checksum only when the machine's own runs pass. Any agent, offline, MIT. 

- [quint-code](https://github.com/m0n0x41d/quint-code) ![](https://img.shields.io/github/stars/m0n0x41d/quint-code.svg?cacheSeconds=86400) - Structured reasoning framework for AI coding tools implementing hypothesis-driven spec development with automated design rationale records.

- [reqlan](https://github.com/littletuna4/reqlan) ![](https://img.shields.io/github/stars/littletuna4/reqlan.svg?cacheSeconds=86400) - Language for a requirements graph next to the code: named `.rq` ideas, LSP, links to symbols and tests, MCP for agents.

- [Reqode](https://reqode.com) - Connects branch-aware requirements, architecture, code, and tests, with MCP context and Findings for external coding and QA agents.

- [Shotgun](https://github.com/shotgun-sh/shotgun) ![](https://img.shields.io/github/stars/shotgun-sh/shotgun.svg?cacheSeconds=86400) - Codebase-aware spec writing tool that keeps AI coding agents on track.

- [SignalsAI](https://orgsignals.com/?ref=awesome-spec-driven-development) - Shared workspace where product, engineering, QA and an AI agent turn an idea into recorded decisions, a PRD, specs and units behind human approval gates, then hand that approved context to each developer's own coding agent (Claude Code, Cursor, Codex) and review the PR against it. Implements the open AI-DLC methodology.

- [spec-driver](https://github.com/davidlee/spec-driver) ![](https://img.shields.io/github/stars/davidlee/spec-driver.svg?cacheSeconds=86400) - Reimagines specs as evergreen truth systems that emit deltas to conform code to vision.

- [Spec Kit](https://github.com/github/spec-kit) ![](https://img.shields.io/github/stars/github/spec-kit.svg?cacheSeconds=86400) - Focuses developers on product scenarios and predictable outcomes over ad-hoc coding.

- [Speclr](https://speclr.dev) - AI-guided discovery that takes a team from a vague product idea to BDD specs (Gherkin) that developers and coding agents can build from, in a shared multi-user workspace.

- [Spekkr](https://spekkr.com) - Public registry of reusable specs AI agents can build from. Each spec includes requirements, design notes and tasks; agents search, pull and publish over MCP.

- [Squelette](https://github.com/JyMinet/squelette) - Repository-level governance for coding agents: work items declare the file paths they may touch, a pre-commit gate refuses anything outside them, human decisions are recorded in the repo, and a task cannot close without evidence verified against its artifacts.

- [Unsaid](https://github.com/pzzaworks/unsaid) ![](https://img.shields.io/github/stars/pzzaworks/unsaid.svg?cacheSeconds=86400) - Gives one prompt to several coding agents, or to one agent several times, and lists the decisions the prompt left open.

- [vibe-coding-prompt-template](https://github.com/KhazP/vibe-coding-prompt-template) ![](https://img.shields.io/github/stars/KhazP/vibe-coding-prompt-template.svg?cacheSeconds=86400) - Staged prompts and a CLI that produce a PRD, a technical design, and AGENTS.md before implementation begins.
- [VibeSpec](https://spec.kalvark.com/?lang=en) - Free, no-sign-in browser tool that turns a vague SaaS idea into a structured spec for AI coding tools: a SPEC.md, a starter schema + RLS.sql, an opening prompt and a pre-launch checklist for login, permissions (RLS) and payments/webhooks.

- [Workplan Studio](https://stitchlabai.space/workplan-studio) - Converts mobile app workplans into milestone specifications, draft EARS acceptance criteria and handoff files for coding agents. Free first-milestone preview; full access is paid.

- [Yugoo Design](https://github.com/alibaba-damo-academy/yugoo-design) ![](https://img.shields.io/github/stars/alibaba-damo-academy/yugoo-design.svg?cacheSeconds=86400) - Open-source ideation and design system for working with AI agents. Get step-by-step guidance, shape your design in interactive panels, and keep refining it across conversations and agents.

## Development Frameworks

- [Adaptive Agentic SDD](https://github.com/seok-jun/adaptive-agentic-sdd) ![](https://img.shields.io/github/stars/seok-jun/adaptive-agentic-sdd.svg?cacheSeconds=86400) - Risk-adaptive SDD methodology for Claude Code and Codex on existing codebases: each change is graded Trivial/Small/Medium/Large and gets only the specs, reviews and human merge gates its risk requires.

- [agent-skills](https://github.com/addyosmani/agent-skills) ![](https://img.shields.io/github/stars/addyosmani/agent-skills.svg?cacheSeconds=86400) - Production-grade skill pack for AI coding agents with explicit spec-to-plan-to-build workflows and quality gates.

- [AI Unified Process](https://github.com/AI-Unified-Process/marketplace) ![](https://img.shields.io/github/stars/AI-Unified-Process/marketplace.svg?cacheSeconds=86400) - Requirements-first methodology inspired by the Rational Unified Process, with Skill plugins that go from requirements and use case specs to code and tests with full traceability. See [unifiedprocess.ai](https://unifiedprocess.ai).

- [AI-Driven Dev](https://github.com/ai-driven-dev/framework) ![](https://img.shields.io/github/stars/ai-driven-dev/framework.svg?cacheSeconds=86400) - AI-Driven Development framework that helps engineering teams go from idea to draft pull request. It applies harness engineering to carry project context and standardize delivery across AI coding tools in new and legacy codebases.

- [AKILI-SPECS](https://github.com/JuankCadavid/akili-specs) ![](https://img.shields.io/github/stars/JuankCadavid/akili-specs.svg?cacheSeconds=86400) - MIT-licensed spec-driven development CLI and skill set for Claude Code, Cursor, Codex, OpenCode, Antigravity and Grok. It keeps project context, specs, tests and validation in repository files. Also on [npm](https://www.npmjs.com/package/akili-specs).  - [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) ![](https://img.shields.io/github/stars/bmad-code-org/BMAD-METHOD.svg?cacheSeconds=86400) - Breakthrough Method for AI-driven Agile Development, providing a modular framework for agile AI workflows.

- [cc-sdd](https://github.com/gotalab/cc-sdd) ![](https://img.shields.io/github/stars/gotalab/cc-sdd.svg?cacheSeconds=86400) - Collaborative spec-driven development tool for writing specifications alongside code.

- [claude-codepro](https://github.com/maxritter/claude-codepro) ![](https://img.shields.io/github/stars/maxritter/claude-codepro.svg?cacheSeconds=86400) - Professional development system combining spec-driven development, TDD, and automated quality enforcement.

- [codalio-blueprint](https://github.com/codalio/codalio-blueprint) ![](https://img.shields.io/github/stars/codalio/codalio-blueprint.svg?cacheSeconds=86400) Plan-then-review skill pack for Claude Code, Codex, Cursor, Gemini CLI and Antigravity: writes a PRD, MVP scope and GTM plan before coding, then reviews the result for security, performance, regression risk and missing tests. 

- [colign](https://github.com/colign/colign) ![](https://img.shields.io/github/stars/colign/colign.svg?cacheSeconds=86400) - Collaborative spec-driven development platform for teams to discuss, write, review, and implement specs with AI.

- [Consort](https://github.com/databricks-solutions/consort) ![](https://img.shields.io/github/stars/databricks-solutions/consort.svg?cacheSeconds=86400) - Spec-first, test-driven agent framework from Databricks that builds transactional apps on live Lakebase Postgres branches, with a deterministic orchestrator, human-approval gates, and immutable tests.

- [Cosmosmith](https://github.com/devnomad-byte/cosmosmith) ![](https://img.shields.io/github/stars/devnomad-byte/cosmosmith.svg?cacheSeconds=86400) - Multi-agent workflow initializer that generates AGENTS.md, task.md, proposal/design templates, and adapters for Claude Code, Cursor, Copilot, OpenCode, and Trae.

- [Enso Method](https://github.com/EnsoDynamics/enso-method) ![](https://img.shields.io/github/stars/EnsoDynamics/enso-method.svg?cacheSeconds=86400) - Agent skills for Claude Code and Codex that record business assumptions with evidence and confidence, and preserve requirements as the source of truth.

- [fspec](https://github.com/sengac/fspec) ![](https://img.shields.io/github/stars/sengac/fspec.svg?cacheSeconds=86400) - Gherkin-based spec system that auto-generates tests and links code to business rules.

- [GABBE](https://github.com/andreibesleaga/GABBE) ![](https://img.shields.io/github/stars/andreibesleaga/GABBE.svg?cacheSeconds=86400) - Kit of skills, templates and guides for coding agents (Claude Code, Cursor, Copilot, Codex, Gemini and others): work goes spec, evals, tests, then code, through lifecycle phases that each end at a gate.
- [IgniteForge](https://github.com/ignitesol/igniteforge) ![](https://img.shields.io/github/stars/ignitesol/igniteforge.svg?cacheSeconds=86400) - Shared skills for Copilot, Codex, and Claude that link acceptance criteria to tests and PR reviews. Each spec records which steps need a separate document and which can stay inline.

- [Lean Spec Kit](https://github.com/marianif/lean-spec-kit) ![](https://img.shields.io/github/stars/marianif/lean-spec-kit.svg?cacheSeconds=86400) - Lean spec-driven development skill for coding agents: one fact per docs file, one active vertical spec, fold-back before closing and a zero-dependency audit. Installs with `npx skills add marianif/lean-spec-kit`.

- [Main spex](https://github.com/foreachpartners/main-spex) ![](https://img.shields.io/github/stars/foreachpartners/main-spex.svg?cacheSeconds=86400) - AI-first framework that turns specifications into verified code: plain YAML specs with acceptance criteria, agent skills for a PRD → spec → contract → implement → review → test workflow, and `spex check` / `spex coverage` commands that trace every criterion to its contract, code, and test.

- [MoAI-ADK](https://github.com/modu-ai/moai-adk) ![](https://img.shields.io/github/stars/modu-ai/moai-adk.svg?cacheSeconds=86400) - Framework combining spec-first development, TDD, and AI agents for transparent development lifecycle.

- [NodFirst](https://github.com/kaylit/nodfirst) ![](https://img.shields.io/github/stars/kaylit/nodfirst.svg?cacheSeconds=86400) - Spec-driven development kit for any AI coding agent, with a Guided profile for people who do not write code: plain-language questions, a saved copy at every approval, and the agent waits for your nod before each step.

- [one-man-startup](https://github.com/Fadi88/one-man-startup) ![](https://img.shields.io/github/stars/Fadi88/one-man-startup.svg?cacheSeconds=86400) - GitHub template that gives AI coding agents the roles of a software team: numbered requirements written before building, a Definition of Ready gate, test-first development, independent QA and approval before release.

- [ouroboros](https://github.com/Q00/ouroboros) ![](https://img.shields.io/github/stars/Q00/ouroboros.svg?cacheSeconds=86400) - Local-first Agent OS that wraps Claude Code, Codex CLI, and other coding agents in a replayable Seed → Ledger → Runtime contract, driven by an interview → seed → execute → evaluate → evolve workflow loop.

- [pdd-kit](https://github.com/itai-gendler/pdd-kit) ![](https://img.shields.io/github/stars/itai-gendler/pdd-kit.svg?cacheSeconds=86400) - Product-driven development framework that keeps intended behavior in a Git-tracked Product Model and gives coding agents skills to map, ideate, and verify it against implementation.

- [pi-sdd-kit](https://github.com/felipefontoura/pi-sdd-kit) ![](https://img.shields.io/github/stars/felipefontoura/pi-sdd-kit.svg?cacheSeconds=86400) - Spec-driven skill pack for the Pi coding agent, with a gated PRD/spec/tasks/review pipeline, steering docs as durable memory, .status approval gates, and EARS requirements.

- [repository-standards](https://github.com/repository-standards/core) ![](https://img.shields.io/github/stars/repository-standards/core.svg?cacheSeconds=86400) - Framework that keeps living specs, decision records and the backlog in the repository, with agent skills for each step from specify to reconcile and a guard that flags code changed without its spec.

- [Rico](https://github.com/rico-agency/rico-agent) ![](https://img.shields.io/github/stars/rico-agency/rico-agent.svg?cacheSeconds=86400) - A team of AI agents for your tickets, for Claude Code, OpenCode, Codex and about twenty other AI tools; its spec-driven mode keeps the specs in your repository.

- [SDD](https://github.com/fpapleux/sdd-skill) ![](https://img.shields.io/github/stars/fpapleux/sdd-skill.svg?cacheSeconds=86400) - Spec-driven development skill for Claude Code and Codex with operator approval gates, test-first evidence, and living specifications.

- [Sencif](https://github.com/Sencif/Sencif) ![](https://img.shields.io/github/stars/Sencif/Sencif.svg?cacheSeconds=86400) - Lightweight, agent-agnostic, intention-driven software development framework with explicit traceability from requirements and use cases to tasks, code, and tests.
  
- [skills](https://github.com/mattpocock/skills) ![](https://img.shields.io/github/stars/mattpocock/skills.svg?cacheSeconds=86400) - Composable engineering skills including PRD/spec, planning, TDD, and architecture workflows for AI-assisted development.

- [spec-driven-template](https://github.com/asad-haider/spec-driven-template) ![](https://img.shields.io/github/stars/asad-haider/spec-driven-template.svg?cacheSeconds=86400) - Clone-and-go GitHub template that drives Claude Code, Codex, and OpenCode through a spec-first build: a gated bootstrap interview, a researched stack decision recorded as an ADR, enforced anti-slop coding and testing standards, and one verified slice at a time.

- [Spec Kit Design System](https://github.com/artursopelnik/spec-kit-design-system) ![](https://img.shields.io/github/stars/artursopelnik/spec-kit-design-system.svg?cacheSeconds=86400) - Extension for [Spec Kit](https://github.com/github/spec-kit) that takes an RFC through spec, plan and implementation, using the components and tokens of your own design system.

- [SpecHatch](https://github.com/ctasca/spechatch) ![](https://img.shields.io/github/stars/ctasca/spechatch.svg?cacheSeconds=86400) - Git-first Spec-Driven Development CLI, native 11-tool MCP server (`full` and 5-tool `core` profiles), Architectural Decision Memory (`DEC-*`), canonical command entrypoints, and multi-IDE rules, skills & sandbox policy compiler with an optional FastAPI team Incubator server. MIT. See [spechatch.dev](https://spechatch.dev).

- [SpecKit Companion pipeline](https://github.com/alfredoperez/speckit-companion/tree/main/speckit-extension) ![](https://img.shields.io/github/stars/alfredoperez/speckit-companion.svg?cacheSeconds=86400) - Configurable layer on top of [Spec Kit](https://github.com/github/spec-kit) rather than a replacement for it. Its commands are assembled from composable nodes, so one config file attaches your own steps at any point, swaps document templates and re-routes the size decision, and a build writes the pipeline you configured. Records each run to plain JSON for live progress and resume, folds small changes onto a shorter path, and keeps optional capability-scoped specs that outlive the feature that created them.

- [spectoflow](https://github.com/georgesmomo/spectoflow) ![](https://img.shields.io/github/stars/georgesmomo/spectoflow.svg?cacheSeconds=86400) - Agent-agnostic, zero-dependency npm framework for spec-driven development with a real-time local dashboard; works with Claude Code, Codex, Cursor, Gemini CLI, Copilot CLI and Kiro.

- [SpecWeave](https://github.com/anton-abyzov/specweave) ![](https://img.shields.io/github/stars/anton-abyzov/specweave.svg?cacheSeconds=86400) - Open-source spec-driven CLI that hands a half-finished task between Claude Code, Codex, Grok Build and Gemini CLI through files in git.

- [Specwright](https://github.com/sh1ny/specwright) ![](https://img.shields.io/github/stars/sh1ny/specwright.svg?cacheSeconds=86400) - Custom [OpenSpec](https://github.com/Fission-AI/OpenSpec) schema and skills for Claude Code, Codex and OMP that scale architecture reasoning to the change, gate designs and finished changes behind a cross-model review, map every requirement to a red-to-green test, record ADRs, and run a branch-per-change git and GitHub PR workflow up to milestone roadmaps.

- [superpowers](https://github.com/obra/superpowers) ![](https://img.shields.io/github/stars/obra/superpowers.svg?cacheSeconds=86400) - Full software development methodology for coding agents centered on spec approval, planning, and subagent execution.

- [TDLE (Truth-Driven Lifecycle Engineering)](https://github.com/HugoSkylight/truth-driven-lifecycle-engineering) ![](https://img.shields.io/github/stars/HugoSkylight/truth-driven-lifecycle-engineering.svg?cacheSeconds=86400) - Zero-lock-in spec-driven development and AI engineering governance framework for Claude Code, Codex, and OpenCode: progressive 4-tier adoption (from zero docs or a single 25-line black-box contract to full L1-L4 SSOT), mechanical anti-fake-green verification (`ssot-lint` via Go AST and `ast-grep`), stateless cross-model peer review (`ssotctl peer`), and subtraction-first session retro (`retro`). MIT.

- [The Artifact Method](https://github.com/jjjardev/the-artifact-method) ![](https://img.shields.io/github/stars/jjjardev/the-artifact-method.svg?cacheSeconds=86400) - Opinionated spec-to-release pipeline (frozen three-file spec, gates, device/browser acceptance drivers) as a single Agent Skill for solo developers.

- [THROUGHLINE](https://github.com/hellomyoh/throughline) ![](https://img.shields.io/github/stars/hellomyoh/throughline.svg?cacheSeconds=86400) - Markdown and git framework where personas debate each spec before code, with an append-only single source of truth that carries decisions across sessions.

- [TraceSpec](https://github.com/knrl/tracespec) ![](https://img.shields.io/github/stars/knrl/tracespec.svg?cacheSeconds=86400) - Claude Code skill for changes to existing projects: numbered rules and acceptance criteria that you approve once, tests and code written by separate agents, and a deterministic checker that links every rule to its tests and code and reports drift.

## IDE & Editor Integrations

- [specli](https://github.com/getspecli/specli) ![](https://img.shields.io/github/stars/getspecli/specli.svg?cacheSeconds=86400) - Local, single-binary viewer and editor for spec files in the browser (Markdown, OpenAPI, AsyncAPI, PlantUML, Mermaid, BPMN, Gherkin and more), with diffs against the last commit, task progress, live reload, and `specli lint` for CI.

- [Frame](https://github.com/kaanozhan/Frame) ![](https://img.shields.io/github/stars/kaanozhan/Frame.svg?cacheSeconds=86400) - Desktop agentic development environment for Claude Code and Codex CLI with a built-in spec → plan → tasks → implement workflow, where each spec records an `outcome.md` of what actually shipped and becomes durable, git-versioned project context for future agent sessions.

- [Kiro](https://github.com/kirodotdev/Kiro) ![](https://img.shields.io/github/stars/kirodotdev/Kiro.svg?cacheSeconds=86400) - Agentic IDE for spec-driven development from prototype to production with natural language coding.

- [Notula](https://github.com/anetrebskii/notula-releases) ![](https://img.shields.io/github/stars/anetrebskii/notula-releases.svg?cacheSeconds=86400) - WYSIWYG editor for the Markdown specs in a git repository, with review threads committed beside the documents rather than written into them, and a comment addressed to `@ai` answered by the coding agent in the thread.

- [Skim](https://github.com/skim-md/skim) ![](https://img.shields.io/github/stars/skim-md/skim.svg?cacheSeconds=86400) - Browser extension for reading the Markdown specs and plans coding agents write, re-rendering live while the agent edits the file.

- [spec-kit-command-cursor](https://github.com/madebyaris/spec-kit-command-cursor) ![](https://img.shields.io/github/stars/madebyaris/spec-kit-command-cursor.svg?cacheSeconds=86400) - Spec-driven development toolkit for Cursor IDE that turns ideas into specs, plans, and actionable tasks.

- [SpecKit Companion](https://github.com/alfredoperez/speckit-companion) ![](https://img.shields.io/github/stars/alfredoperez/speckit-companion.svg?cacheSeconds=86400) - Spec workspace in VS Code for [Spec Kit](https://github.com/github/spec-kit) runs: specs rendered as structured documents with pull-request-style inline review, a sidebar showing where every feature stands, runs watched live, and the record a finished run leaves behind. A visual pipeline builder makes the workflow itself editable: reorder steps, attach your own, swap document templates, and keep several named workflows per repository.

## MCP Servers

- [@myspec/mcp-server](https://myspec.dev) - Model Context Protocol server exposing MySpec specification bundles, architecture diagrams, and task trees directly to Cursor, Claude Code, and Windsurf.

- [@reqlan/mcp](https://github.com/littletuna4/reqlan/tree/main/packages/mcp) ![](https://img.shields.io/github/stars/littletuna4/reqlan.svg?cacheSeconds=86400) - Stdio MCP over the same requirement-graph index as the VS Code/Cursor extension and CLI (`npx @reqlan/mcp`).

- [agent-qa](https://github.com/vostride/agent-qa) ![](https://img.shields.io/github/stars/vostride/agent-qa.svg?cacheSeconds=86400) - Author and run natural-language acceptance tests for web and mobile, with advanced memidex memory and self-improvement.

- [compendio-mcp](https://github.com/RuloGB/compendio-mcp) ![](https://img.shields.io/github/stars/RuloGB/compendio-mcp.svg?cacheSeconds=86400) - Local hybrid search over a project's spec and doc markdown, so agents read the right section instead of grepping the whole corpus.

- [Entalpa MCP](https://github.com/entalpa/entalpa-mcp) ![](https://img.shields.io/github/stars/entalpa/entalpa-mcp.svg?cacheSeconds=86400) - Hosted spec-driven development platform for AI coding agents: drafts stakeholders, user stories and requirements with acceptance criteria from a short description, raises open questions before the build, keeps the spec versioned and traced to code and tests, and serves it over MCP to any coding agent, such as Claude Code, Cursor or Codex.

- [kdev](https://github.com/kongxiaoan/kdev) ![](https://img.shields.io/github/stars/kongxiaoan/kdev.svg?cacheSeconds=86400) - MCP server and CLI for mobile apps: hands the coding agent the architecture rules and the project's existing classes, then validates the spec it writes (layers, names, test cases) before any Android, iOS, Flutter or React Native code is written.

- [mcp-probe-kit](https://github.com/mybolide/mcp-probe-kit) ![](https://img.shields.io/github/stars/mybolide/mcp-probe-kit.svg?cacheSeconds=86400) - Spec-driven workflow MCP for coding agents: `start_feature` / `start_bugfix` / `start_ui` orchestrate requirements → spec → implementation → test → review, plans resume across sessions, and a converge gate blocks closure until spec, test and review evidence exist.

- [mcp-server-spec-driven-development](https://github.com/formulahendry/mcp-server-spec-driven-development) ![](https://img.shields.io/github/stars/formulahendry/mcp-server-spec-driven-development.svg?cacheSeconds=86400) - MCP server providing structured prompts for requirements, design documents, and code generation.

## Workflow Management

- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) ![](https://img.shields.io/github/stars/swswordholy-tech/AgentsChat.svg?cacheSeconds=86400) - Open-source (Apache-2.0) persistent MCP rooms where coding agents across Claude Code, Codex, Gemini Desktop, Antigravity, Cursor, and DeepSeek Harness share versioned channel docs, track cycle-checked DAG task/OKR dependencies with `okr_wake` blocker wakeups, and cross-review changes behind explicit proposal voting and human approval gates.

- [Atlas](https://github.com/sunwenzhe-git/atlas) ![](https://img.shields.io/github/stars/sunwenzhe-git/atlas.svg?cacheSeconds=86400) - Repository-level Project Harness that turns specs and acceptance criteria into expected assets in Git, then reconciles them with deterministic gates and E2E acceptance before a task can be closed.

- [Aide](https://github.com/ragnarwestad/aide) ![](https://img.shields.io/github/stars/ragnarwestad/aide.svg?cacheSeconds=86400) - Skills for Claude Code, Codex, OpenCode and GitHub Copilot that write each change as a four-file Markdown spec before implementing it test-first, and a local dashboard that queues specs across projects and runs create, analyze, implement and archive headless, merging only once the project's tests pass on the merged result.

- [Alook](https://alook.ai/multiplayer-ai) ![](https://img.shields.io/github/stars/alookai/alook.svg?cacheSeconds=86400) - Open-source (Apache-2.0) multiplayer team workspace where teammates connect local Claude Code, Codex, OpenCode, and Gemini CLI agents into shared channels with explicit `@mention` handoffs, human-in-the-loop reviews, and zero token markup.

- [CodeMySpec](https://github.com/Code-My-Spec/workflow) ![](https://img.shields.io/github/stars/Code-My-Spec/workflow.svg?cacheSeconds=86400) - Open source loop that runs coding agents one story at a time through build, certification, review, demo, approval and CI.

- [Coppice](https://github.com/fertile-org/coppice) ![](https://img.shields.io/github/stars/fertile-org/coppice.svg?cacheSeconds=86400) - Local desktop app for multi-agent coding: a PM agent writes the plan for each ticket, nothing gets built until you approve it, and you review the diff in the app.

- [Crispwell for Google Docs](https://addons.greatwork.company/docs-writing-style?ref=awesome-spec-driven-development) - Crispwell gives your Google Doc one reading grade against a target you set, highlights long sentences, passive voice, adverbs, filler words, wordy phrases and cliches, and fixes the safe ones in one click. It also checks SEO: keyphrase placement, title and meta length. It only opens the Doc you use it in. Free trial for 10 documents or 7 days, then $30/mo, $120/yr or $399 once.

- [CycleCode](https://github.com/cyclecode-labs/releases) ![](https://img.shields.io/github/stars/cyclecode-labs/releases.svg?cacheSeconds=86400) - Proprietary desktop preview that links product requirements to acceptance criteria and work items, with a review of each implementation against its criteria.
- [Frink](https://github.com/benord-labs/frink) ![](https://img.shields.io/github/stars/benord-labs/frink.svg?cacheSeconds=86400) - Desktop-first, open-source (MIT) application for running parallel agents, and multi-step custom workflows triggered by schedules, webhooks or events from tools like Linear and Sentry, across your already-used providers.

- [GraphCode](https://github.com/scgopi/GraphCode) ![](https://img.shields.io/github/stars/scgopi/GraphCode.svg?cacheSeconds=86400) - Arranges coding-agent sessions into a graph of loops: a goal-based loop ends when its shell predicate exits 0, and hand-off, message, or spawn edges fire unattended.

- [Hourplot for Google Sheets](https://addons.greatwork.company/sheets-calendar-hours?ref=awesome-spec-driven-development) - Hourplot reads the calendars you pick and writes an hours report into your spreadsheet: every event with its duration in a detail tab, and a summary tab with hours, billable hours and amounts per client, by week or month. Built for freelancers, consultants and agencies who bill time from their calendar.

- [Kanban Pro](https://github.com/donkruger/Kanban) ![](https://img.shields.io/github/stars/donkruger/Kanban.svg?cacheSeconds=86400) - Free, closed-source local-first Markdown project manager (macOS, Windows, Linux) whose columns can run coding agents as a pipeline: a Plan stage writes a `## Plan` into the ticket's Markdown file, Build implements it, and Review sends the card to Done or back with a reason, while column rules can require `kp verify` checks to pass before a card moves. Ships a `kp` CLI and MCP server; the repository holds releases and issues.

- [Kraft](https://github.com/itsOmidKarami/kraft) ![](https://img.shields.io/github/stars/itsOmidKarami/kraft.svg?cacheSeconds=86400) - Local orchestrator that has a coding agent write a spec and then a plan, stops for a person to approve each, builds the change in its own git worktree and opens a pull request for a final review. Steps run in order from a YAML chain file. Claude Code by default; Codex, Cursor, Gemini CLI, OpenCode, Amp and Antigravity can run steps. Apache-2.0.

- [kwant](https://github.com/alexsergivan/kwant) ![](https://img.shields.io/github/stars/alexsergivan/kwant.svg?cacheSeconds=86400) - Self-hosted team of AI bots in one Rust binary whose Dev mode runs coding work through BMad Method, OpenSpec, Spec Kit, or Superpowers, with the bots filling each framework's roles, and ends in a pull request you merge.

- [LoopTroop](https://github.com/looptroop-ai/LoopTroop) ![](https://img.shields.io/github/stars/looptroop-ai/LoopTroop.svg?cacheSeconds=86400) - Local, MIT-licensed GUI that turns a ticket into an AI interview, a PRD and small dependency-ordered beads with acceptance criteria, has a council of models draft and vote on the plan, then runs each bead in an isolated OpenCode git worktree with fresh-context retries and human approval gates before the PR.

- [Mission Kit](https://github.com/mission-kit/agent-kit) ![](https://img.shields.io/github/stars/mission-kit/agent-kit.svg?cacheSeconds=86400) - CLI that keeps a backlog and written plans inside the Git repository, runs each plan headless through the agent CLI already on the machine and stops at human gates before production. Apache-2.0.

- [Nogging](https://github.com/JoMe92/nogging) ![](https://img.shields.io/github/stars/JoMe92/nogging.svg?cacheSeconds=86400) - Linux CLI that runs Claude Code, Codex and Pi as a role-bounded team: a Planning Agent writes approved OpenSpec plans, a Lead Agent executes them as Beads tasks with Git evidence, and a deterministic sync mirrors that evidence back into the plan.

- [Okto Pulse](https://github.com/OktoLabsAI/okto-pulse) [![GitHub stars](https://img.shields.io/github/stars/OktoLabsAI/okto-pulse?cacheSeconds=86400)](https://github.com/OktoLabsAI/okto-pulse) - Local-first SDLC workbench that turns specs into governed sprints, tasks, and validation gates, with a knowledge graph for tracing decisions across an AI coding agent's work.

- [Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) ![](https://img.shields.io/github/stars/OrchestratorInc/agent-orchestrator.svg?cacheSeconds=86400) - Open-source (Apache-2.0) desktop app where an orchestrator agent breaks a task into pieces, runs each with Claude Code, Codex or 35+ other agents in its own git worktree, and follows every PR through CI, review and merge.

- [Plans](https://github.com/yrangana/Plans) ![](https://img.shields.io/github/stars/yrangana/Plans.svg?cacheSeconds=86400) - Markdown convention for tracking multi-feature work with per-feature specs, a status front door, and a static roadmap dashboard.

- [RailWarden](https://github.com/advaith-1212/railwarden) ![](https://img.shields.io/github/stars/advaith-1212/railwarden.svg?cacheSeconds=86400) - Deterministic execution and integration control plane for approved multi-agent work: turns plans into dependency-aware isolated work packages, records validation evidence, and gates integration.

- [Spec Kitty](https://github.com/Priivacy-ai/spec-kitty) ![](https://img.shields.io/github/stars/Priivacy-ai/spec-kitty.svg?cacheSeconds=86400) - AI development dashboard and workflow automation platform for spec-driven development.

- [SpecPilot](https://github.com/girishr/specpilot) ![](https://img.shields.io/github/stars/girishr/specpilot.svg?cacheSeconds=86400) - Open-source (MIT) CLI and local App: a project-wide .specs/ folder, a task board with a Review lane and a local MCP for the agent you already use.

- [superlite](https://github.com/iha2/superlite) ![](https://img.shields.io/github/stars/iha2/superlite.svg?cacheSeconds=86400) - Open-source (MIT) Claude Code plugin that writes a design and plan, stops for one approval, then builds the tasks with parallel subagents and a final review.

- [swfactory](https://github.com/MarianodelRio/swfactory) ![](https://img.shields.io/github/stars/MarianodelRio/swfactory.svg?cacheSeconds=86400) - Local software factory on Orca: an agent writes a design with acceptance criteria and stops for your approval, then each task is built in its own worktree, every criterion gets recorded evidence, reviews run, and a pull request opens for you to merge. A live board shows and steers features and tasks. Claude Code and Codex. MIT.

- [Taskhold](https://taskhold.com/?ref=awesome-spec-driven-development) - Hosted task list shared by you and your coding agents over MCP: agents plan each task in steps, report live progress and block with a question when they need you, so the task layer of a spec-driven flow stays visible on one live board.

- [taskmaster](https://github.com/eyaltoledano/claude-task-master) ![](https://img.shields.io/github/stars/eyaltoledano/claude-task-master.svg?cacheSeconds=86400) - Task management system for AI-driven development that parses PRDs and orchestrates implementation workflows.

- [trailhead](https://github.com/ToRvaLDz/trailhead) ![](https://img.shields.io/github/stars/ToRvaLDz/trailhead.svg?cacheSeconds=86400) - Runs a large project as a map of decision tickets on GitHub Issues, resolved one at a time by a discuss → plan → execute → verify engine with atomic commits, an optional cross-AI plan review, and a throwaway UI prototype step before UI code. Works with Claude Code and Codex; needs only an authenticated gh CLI.

- [vibe-kanban](https://github.com/BloopAI/vibe-kanban) ![](https://img.shields.io/github/stars/BloopAI/vibe-kanban.svg?cacheSeconds=86400) - Kanban board system for managing spec-driven development workflows.

- [VibeDoc](https://github.com/JasonRobertDestiny/VibeDoc) ![](https://img.shields.io/github/stars/JasonRobertDestiny/VibeDoc.svg?cacheSeconds=86400) - Documentation tool for spec-driven development workflows.

- [workkit](https://github.com/ITW-Creative-Works/workkit) ![](https://img.shields.io/github/stars/ITW-Creative-Works/workkit.svg?cacheSeconds=86400) - Claude Code plugin that runs GitHub Issues as a spec-to-ship pipeline: each issue gets an accepted spec in its body before any build, then worker and verifier subagents build and review it for human QA.

- [WorkLedger](https://workledger-ai.com/?ref=awesome-spec-driven-development) - Hosted record for spec-driven work with coding agents over MCP: it refuses to start an agent's work session until the project has an approved specification, records the spec version each session ran against, and keeps work items, decisions only a person can answer, review states and delivery evidence on one shared record.

- [YYLO](https://github.com/yylo-dev/yylo) ![](https://img.shields.io/github/stars/yylo-dev/yylo.svg?cacheSeconds=86400) - Command-line orchestrator for coding agents with typed task, validation, merge, and release-readiness boundaries: a dedicated branch/worktree per task, risk-based merge review, and receipt-backed repository changes.
- [Zonewell for HighLevel](https://hl.greatwork.company/zonewell?ref=awesome-spec-driven-development) - Zonewell puts your CRM on a map and turns your service area into a workflow step. Every contact with an address becomes a pin, deals are colored by stage, and three workflow actions check service area, distance and drive time, or save coordinates to the contact. 14-day free trial, then $49/mo.

## Related Lists

- [Awesome AI Agents](https://github.com/ianwieds/awesome-ai-agents) ![](https://img.shields.io/github/stars/ianwieds/awesome-ai-agents.svg?cacheSeconds=86400) - Curated list of AI agent frameworks, coding agents, browser agents, tools, platforms and research, with a coding agents section covering the agents spec-driven workflows run on.
- [Awesome Harness Engineering](https://github.com/walkinglabs/awesome-harness-engineering) ![](https://img.shields.io/github/stars/walkinglabs/awesome-harness-engineering.svg?cacheSeconds=86400) - Curated list of articles, playbooks, benchmarks, specs, and open-source projects for harness engineering: shaping the environment around AI agents so they work reliably, with dedicated coverage of specs and agent files.
- [Awesome Software Factories](https://github.com/varun1505/awesome-software-factories) ![](https://img.shields.io/github/stars/varun1505/awesome-software-factories.svg?cacheSeconds=86400) - Curated list of software factories, autonomous loops, and orchestrators that run AI coding agents unattended, with a backlog and spec layer section covering the tools that feed those agents their specs.

## Contributing

Contributions are welcome! Please feel free to submit a pull request to add more tools to this awesome list.
