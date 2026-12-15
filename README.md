OpenSpec & Custom Spec-Driven Development (SDD) Framework Guide
A complete compilation of prompts, architectural guidance, and implementation strategies for adopting and extending OpenSpec in an enterprise React + Spring Boot environment.
Table of Contents
1. What OpenSpec Does in a Software Engineering Project
2. Building Your Own Version of OpenSpec
3. Integrating SDD into React + Spring Boot + Jira/Confluence MCP + GitHub Copilot
4. Ensuring Zero Drift Across Code, Contracts, and Docs
5. Additional Enterprise Value-Add Features Beyond OpenSpec
1. What OpenSpec Does in a Software Engineering Project
OpenSpec is a lightweight Spec-Driven Development (SDD) framework designed to keep AI coding agents (such as Claude Code, Cursor, GitHub Copilot, and Gemini CLI) aligned with your project's requirements. Instead of letting architectural decisions and requirements disappear into ephemeral chat histories, OpenSpec stores them as structured, version-controlled Markdown files directly inside your repository.
The Problem It Solves
When engineers build software with AI agents across multiple sessions, context windows fill up and earlier decisions get forgotten. OpenSpec solves this by creating a persistent "Source of Truth" specification (⁠openspec/specs/⁠) that lives alongside your code. Both humans and AI agents reference and update this spec, ensuring the implementation matches what was actually intended.
How the Workflow Operates
OpenSpec pairs a CLI tool (⁠openspec⁠) with agent slash commands to break feature development into distinct, reviewable stages:
1. Explore (⁠/openspec-explore⁠): Map out the problem space and inspect the existing codebase before committing to a plan.
2. Propose (⁠/openspec-propose⁠): Draft a ⁠proposal.md⁠, ⁠design.md⁠, ⁠tasks.md⁠, and delta specs. Delta specs explicitly mark requirements as ⁠ADDED⁠, ⁠MODIFIED⁠, or ⁠REMOVED⁠, making changes easy to review.
3. Apply (⁠/openspec-apply-change⁠): The AI coding agent implements the code step-by-step based on the generated tasks and specification.
4. Verify (⁠/openspec-verify-change⁠): Validate that the finished code actually satisfies the requirements defined in the spec.
5. Archive (⁠/openspec-archive-change⁠): Merge the delta specs into the main Source of Truth specification and move the completed change folder into an archive for an audit trail.
Key Benefits in a Software Project
￼ Built for existing (brownfield) codebases: You do not have to document your entire legacy system upfront; you only write specs for the features or changes you are actively working on.
￼ Prevents feature drift: Because all completed deltas merge into a single Source of Truth, the documentation evolves with the code rather than going stale. It also helps catch unintended interactions between new and existing features.
￼ Agent-agnostic and Git-native: Everything is stored as plain Markdown under an ⁠openspec/⁠ directory, meaning teams can review specs in standard Git pull requests and switch between different AI coding tools without losing project context.
2. Building Your Own Version of OpenSpec
Yes. Because OpenSpec is MIT-licensed and fundamentally built on plain Markdown files, a CLI, and AI agent prompt templates (skills), you have two realistic paths:
￼ Fork or extend OpenSpec: If you only need extra artifacts (like Architectural Decision Records or security checklists) or custom lifecycle hooks, OpenSpec already supports custom schemas and hooks out of the box, or you can fork the MIT-licensed repo directly.
￼ Build your own from scratch: If you want full control over the workflow, CLI UX, or deep integration with your company's internal tools, building a custom version is very achievable—the core engine is lightweight.
The 4 Building Blocks of an OpenSpec-Like Framework
1. The File System & Artifact Schema
Define a strict, Git-native directory structure that separates the current truth from in-flight changes:
￼ ⁠myspec/config.yaml⁠: Project settings, active schema, and enabled AI tools.
￼ ⁠myspec/specs/⁠: The Source of Truth—Markdown files describing how the system currently behaves.
￼ ⁠myspec/changes/<change-id>/⁠: Active feature folders containing ⁠proposal.md⁠, ⁠design.md⁠, ⁠tasks.md⁠, and delta specs (marking requirements as ⁠ADDED⁠, ⁠MODIFIED⁠, or ⁠REMOVED⁠).
￼ ⁠myspec/archive/⁠: Completed changes moved here after merging for an audit trail.
2. The Agent Integration Layer (Skills / Slash Commands)
OpenSpec does not run its own LLM; it tells your AI coding agent how to behave. You achieve this by writing structured Markdown prompt templates for each stage (⁠explore⁠, ⁠propose⁠, ⁠apply⁠, ⁠verify⁠, ⁠archive⁠) and having your CLI install them where each AI tool looks for instructions (e.g., ⁠.agents/skills/⁠, ⁠.claude/commands/⁠, ⁠.cursor/rules/⁠, or ⁠.github/copilot-instructions.md⁠).
Each skill file instructs the agent on:
￼ Which files to read first (to keep context clean).
￼ The exact Markdown structure it must output.
￼ Which CLI commands to run to validate its own work.
3. The CLI Engine
Build a CLI (TypeScript/Node.js, Go, or Python) that handles the deterministic plumbing so the AI doesn't have to:
￼ ⁠myspec init⁠: Scaffolds the directory, creates ⁠config.yaml⁠, and writes the agent skill files.
￼ ⁠myspec validate⁠: Parses Markdown/YAML frontmatter to ensure required sections exist, delta tags are valid, and tasks are properly formatted.
￼ ⁠myspec status⁠ / ⁠view⁠: Renders a terminal dashboard showing active changes, task completion percentages, and drift.
￼ ⁠myspec archive <change-id>⁠: Merges delta specs into ⁠specs/⁠ and moves the folder to ⁠archive/⁠.
4. Delta Merging Logic
Merging ⁠ADDED⁠, ⁠MODIFIED⁠, and ⁠REMOVED⁠ delta specs into the Source of Truth can be handled in two ways:
￼ Deterministic (AST-based): Parse Markdown into an Abstract Syntax Tree (e.g., using ⁠remark⁠ in Node.js) and require unique requirement IDs (like ⁠REQ-042⁠) so your CLI can programmatically insert, replace, or delete blocks.
￼ Agent-Assisted: Have the ⁠/archive⁠ skill instruct the AI agent to apply the delta to the main spec, then run ⁠myspec validate⁠ to verify no broken references or structural errors remain.
High-Value Additional Features You Can Build
Feature
How It Works
CI/CD Spec Gates
A GitHub Action / GitLab CI job that fails a PR if code is modified without a linked changes/ folder or if tasks.md has unchecked items.
Issue Tracker Sync
Connect via API or MCP (e.g., Linear, Jira, GitHub Issues) so creating a proposal.md automatically opens a ticket, and archive closes it.
Custom Mandatory Artifacts
Enforce org-specific files in every change folder—such as adr.md (Architecture Decision Records), security.md (threat models), or rollout.md.
Automated Verification Hooks
Extend the verify phase to automatically execute unit tests, linters, or API contract tests before allowing a change to be archived.
Parallel Worktree Support
Add a CLI command that spins up isolated git worktree directories per change so multiple AI sub-agents can implement features in parallel without merge conflicts.

Recommended Build Order
1. Start with manual Markdown + Skills (Day 1): Create the folder structure and write 3–4 slash-command Markdown files for your primary AI tool. Test the workflow manually on a real feature before writing any CLI code.
2. Add the CLI for scaffolding and validation (Week 1): Automate ⁠init⁠, ⁠validate⁠, and ⁠status⁠ so the structure stays consistent.
3. Automate archiving and custom features (Week 2+): Add delta merging, CI/CD checks, and external integrations (Jira/Linear/test hooks).
3. Integrating SDD into React + Spring Boot + Jira/Confluence MCP + GitHub Copilot
Because OpenSpec is intentionally lightweight—living purely in Git Markdown with no built-in backlog, no rigid phase gates, and no language-specific contract enforcement—your existing stack lets you build enterprise-grade capabilities that OpenSpec does not offer out of the box.
1. Bi-Directional Jira & Confluence Sync (via Your MCP)
￼ Ticket-to-Proposal Ingestion: Create a ⁠/propose JIRA-123⁠ skill that pulls acceptance criteria from Jira and existing architectural constraints from Confluence via MCP to auto-generate ⁠proposal.md⁠ and delta specs.
￼ Confluence Living-Docs Sync: When a change is archived and merged into ⁠specs/⁠, trigger a hook to publish the updated Source of Truth to Confluence. Product managers and QA get up-to-date documentation without reading Git Markdown.
￼ Automated Jira Subtask Tracking: Parse ⁠tasks.md⁠ to create or update Jira subtasks during ⁠/propose⁠, and transition the parent ticket to Ready for QA only after ⁠/verify⁠ succeeds.
2. Multi-Model Routing & Adversarial Review (via Org Copilot)
￼ Stage-Specific Model Routing: Define rules in your workflow so high-reasoning models handle ⁠/explore⁠ and ⁠/propose⁠ (architecture and edge cases), fast coding models handle ⁠/apply⁠, and a different model family runs ⁠/verify⁠ to eliminate single-model blind spots.
￼ Automated "Red Team" Spec Gate: Before ⁠/apply⁠ can run, invoke a second model to critique the delta spec against your existing ⁠specs/⁠ and Confluence docs—flagging security gaps, missing edge cases, or breaking changes.
3. Full-Stack Contract Locking (Spring Boot ↔ React)
￼ OpenAPI-Anchored Delta Specs: Require ⁠design.md⁠ to include an OpenAPI/Swagger schema diff for any endpoint change.
￼ Automated Cross-Stack Verification: Extend ⁠/verify⁠ to export your Spring Boot OpenAPI spec, validate it against the delta spec, and check that your React TypeScript interfaces/API clients compile cleanly against the updated Java DTOs before allowing an archive.
4. Hard Phase Gates & Executable Verification
￼ Spec-to-Test Traceability: Automatically map ⁠WHEN/THEN⁠ scenarios from your specs to JUnit 5 / MockMvc tests (Spring Boot) and Vitest / Playwright tests (React). Block ⁠/archive⁠ until those mapped tests pass.
￼ CI/CD Spec-Drift Gate: Add a GitHub Action that fails a PR if Java controllers or React components are modified without a corresponding update in ⁠changes/⁠ (unless explicitly labeled ⁠trivial/no-spec⁠).
5. Visual SDD Review Portal (Leveraging Your React + Spring Boot Stack)
Since you already have a React frontend and Spring Boot backend, you can embed an internal/admin SDD view (or lightweight companion portal) that:
￼ Renders ⁠specs/⁠, active ⁠changes/⁠, and ⁠tasks.md⁠ completion status visually for leads and architects.
￼ Provides a Human-in-the-Loop Approval Button that records sign-off (in Git or Jira) and unlocks the ⁠/apply⁠ phase.
Comparison: OpenSpec vs. Your Custom Stack
Capability
Standard OpenSpec
Your Custom SDD Layer
Backlog & Wiki
Git Markdown only
Bi-directional Jira & Confluence sync via MCP
Review Discipline
Advisory / manual
Hard CI gates + UI/Jira approval before /apply
AI Model Usage
Single active agent model
Multi-model routing + cross-model adversarial review
Full-Stack Safety
Prose scenarios only
Spring Boot OpenAPI ↔ React TypeScript contract checks
Verification
Agent self-check
Executable JUnit/Playwright test mapping

4. Ensuring Zero Drift Across Code, Contracts, and Docs
To eliminate drift, stop treating specifications as passive documentation and make them executable, build-breaking artifacts. When a spec breaks, the CI/CD build must fail—just like a broken unit test.
1. Contract Drift (Spring Boot ↔ React)
￼ Lint and validate the spec: Run Spectral in pre-commit hooks and GitHub Actions to enforce OpenAPI formatting and naming standards.
￼ Fail CI on uncommitted contract diffs: In your pipeline, generate the OpenAPI JSON from Spring Boot (⁠springdoc-openapi⁠) and regenerate the React TypeScript client/types. Run ⁠git diff --exit-code⁠—if a developer changed a Java controller without updating the spec and frontend types, the build fails immediately.
￼ Run automated contract tests: Use tools like Specmatic, Pact, or Schemathesis in CI to verify that your Spring Boot endpoints actually conform to the OpenAPI spec at runtime.
2. Code-to-Spec Drift (GitHub Actions PR Gates)
￼ Mandatory Spec-Change Gate: Add a GitHub Action that checks the PR file list. If files under ⁠src/main/java/.../controller⁠ or ⁠src/features/⁠ are modified without a matching update in ⁠myspec/changes/⁠, block the merge (allow an explicit ⁠no-spec/hotfix⁠ label for trivial bug fixes).
￼ AI Semantic Diff Check: Run an automated Copilot/LLM review step in CI that reads the PR's ⁠git diff⁠ alongside the ⁠delta spec⁠. Have it fail the check if the code introduces undocumented endpoints, alters business rules not mentioned in the spec, or skips a required edge case.
￼ Enforce ⁠CODEOWNERS⁠ on ⁠specs/⁠: Require an architect or tech lead to approve any pull request that modifies the Source of Truth ⁠specs/⁠ directory, applying the same review rigor to specs as to production code.
3. Behavioral Drift (Spec-to-Test Traceability)
￼ Tie requirements to executable tests: Require every ⁠WHEN/THEN⁠ scenario in your spec to map to a JUnit 5 / MockMvc test (Spring Boot) or Vitest / Playwright test (React).
￼ Block ⁠/archive⁠ on failing tests: Your custom ⁠/verify⁠ step should parse requirement IDs (e.g., ⁠REQ-104⁠) from the delta spec, confirm matching test tags exist, and execute those tests. If a test fails or a requirement has no test coverage, block archiving.
4. Wiki & Backlog Drift (Git ↔ Jira / Confluence MCP)
￼ Make Confluence one-way (read-only): Treat Git (⁠myspec/specs/⁠) as the single Source of Truth. Trigger your Confluence MCP (or a CI webhook) to overwrite the corresponding Confluence page automatically whenever a change is archived and merged to ⁠main⁠. Disable manual edits on those synced pages.
￼ Flag out-of-scope Jira work: When a PR is opened, have your workflow compare the modified ⁠changes/⁠ folder against the linked Jira ticket's acceptance criteria via MCP and post a warning comment if scope has crept.
5. Over-Specification Drift (Process Discipline)
￼ Specify contracts, not code: Keep specs focused on API contracts, domain invariants, security rules, and failure scenarios—never internal helper methods, UI styling, or framework boilerplate.
￼ Make spec updates part of "Done": A feature or hotfix is not complete until its delta spec is archived into ⁠specs/⁠.
Drift Prevention Matrix
Drift Type
Where It Happens
Automated Enforcement
Contract Drift
Spring Boot DTOs vs. React UI
springdoc-openapi + TS codegen diff check + Spectral / Specmatic
Code-to-Spec Drift
Unplanned code edits in PRs
GitHub Action path gate + CI AI semantic diff check
Behavioral Drift
Code stops matching business rules
Spec ID traceability mapped to JUnit 5 & Playwright tests
Documentation Drift
Stale Confluence pages
One-way Git-to-Confluence publish on /archive merge
Scope Drift
Undocumented hotfixes
CODEOWNERS on specs/ + strict PR merge gates

5. Additional Enterprise Value-Add Features Beyond OpenSpec
Beyond Jira/Confluence sync, OpenAPI contract locking, and multi-model review, you can turn your SDD framework into an enterprise delivery engine with these capabilities:
1. Spec-to-Mock Generation (Unblock React & Spring Boot in Parallel)
Turn the ⁠design.md⁠ API delta into a live mock server (using Prism or WireMock) as soon as ⁠/propose⁠ is approved.
￼ Value Add: React developers immediately build and test UI flows against realistic, spec-compliant endpoints while the Spring Boot backend is still in development—cutting feature lead time in half.
2. Automated Blast-Radius & Dependency Analysis
During ⁠/explore⁠ and ⁠/propose⁠, have your framework scan the delta spec against your service registry, shared database schemas, Kafka topics, or shared React component libraries.
￼ Value Add: Automatically outputs an Impact Matrix listing downstream consumers and tags the owning teams on the PR before a single line of code is written.
3. Security, Compliance & NFRs as First-Class Gates
Enforce mandatory spec blocks for Non-Functional Requirements (NFRs):
￼ Authorization: Required Spring Security roles/scopes per endpoint.
￼ Data Privacy: PII fields that must be masked in logs or encrypted at rest.
￼ Performance & Resilience: Latency budgets, rate limits, and circuit-breaker/fallback behavior.
￼ Value Add: ⁠/verify⁠ checks that ⁠@PreAuthorize⁠ annotations, validation rules, and rate-limiting configs actually exist in the generated code.
4. Database Migration & Zero-Downtime Guardrails
Require any data-model change in ⁠design.md⁠ to declare its Flyway/Liquibase migration strategy (e.g., expand-and-contract for zero-downtime deployments).
￼ Value Add: Flags destructive changes—like dropping a column or renaming a field still used by the current production React build—before ⁠/apply⁠ runs.
5. Spec-Driven Observability & Auditability
Add an ⁠Observability⁠ section to your spec schema where engineers define required business metrics (e.g., Micrometer counters), audit-log events, and error codes.
￼ Value Add: During ⁠/apply⁠, Copilot automatically instruments those exact metrics and logs, ensuring every new feature ships production-ready.
6. Automated Audience-Specific Artifacts (QA, PM, & Support)
On ⁠/archive⁠, run a post-merge pipeline that transforms the merged delta spec into:
￼ QA Regression Matrices: Structured edge-case checklists for manual/exploratory testing.
￼ Release Notes: Plain-English summaries for product managers and stakeholders.
￼ API Changelogs: Breaking-change and deprecation notices for internal or external API consumers.
7. Spec-Debt & Hotfix Reconciliation
Allow an emergency ⁠hotfix/no-spec⁠ PR label so you never block an outage fix, but automatically log Spec Debt.
￼ Value Add: Creates a follow-up Jira ticket (via MCP) and surfaces a "Spec Debt" counter in your React portal until the spec is retroactively updated and archived.
Prioritization by Impact & Effort
Feature
Primary Pain Solved
Effort to Build
Spec-to-Mock (Prism/WireMock)
Frontend blocked waiting on backend
Low
NFR & Security Spec Blocks
Security/auth gaps caught too late in review
Low
Stakeholder Artifacts (QA / Release Notes)
Manual handoffs to QA & Product
Low
Spec-Debt Tracking
Hotfixes silently eroding Source of Truth
Medium
DB Migration Guardrails
Breaking production during deployments
Medium
Blast-Radius Impact Analysis
Unintended regressions in downstream services
High


Spec-driven agentic development framework: execution plan

Dec 15, 2026 @Don

## Summary and verdict

Build **Keel** (working name): a spec platform where every requirement is executable, traced to code, and enforced at merge and in production. It can be built on your React, Spring Boot, VS Code and Atlassian setup in about 26 weeks with 2–3 engineers (my estimate).

- **Where to win:** proof that code matches the spec. OpenSpec manages change proposals well, but its checks are mainly structural.
- **What not to claim:** OpenSpec is MIT-licensed, so anyone can add features to it. Your advantage is a server, a traceability graph and independent verification, which its file-and-prompt design does not provide.
- **Fix first:** move server-side model calls from the VS Code bridge to the GitHub Copilot SDK.
- **How to prove it:** a head-to-head benchmark on your own Jira history, with pass marks set before you run it.

Assumptions: 2–3 engineers, a Copilot Business or Enterprise organization, GitHub for source control and CI, and PostgreSQL available.

## Competitive baseline

The open gap in the market is enforcement: most tools ask an agent to follow the spec, and few fail a build when it does not.

| Tool | What it does well | Gap Keel targets |
| --- | --- | --- |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Change folders with requirement deltas; 30+ coding tools; cross-repo Stores in beta | Validation is structural and verify only reports |
| [Spec Kit](https://codemyspec.com/blog/best-spec-driven-development-tools) | Constitution-to-tasks flow; a converge step compares code with spec | Convergence is an agent's reading, not a failing test |
| [Kiro](https://codemyspec.com/blog/best-spec-driven-development-tools) | EARS requirements; property-based tests derived from them | Tied to its own credits; review gates are not enforcement |
| [Tessl](https://codemyspec.com/blog/best-spec-driven-development-tools) | Moved to a skills registry and software factory platform | Its spec-to-code compiler never reached general availability |

OpenSpec moves fast: [v2.0 to v2.2](https://github.com/Fission-AI/OpenSpec/releases) shipped in November 2026, and a [December comparison](https://codemyspec.com/blog/best-spec-driven-development-tools) reports v2.4.0 on 11 December. That comparison's author sells a competing tool, so test its claims yourself. Re-check this baseline every month.

Kiro already generates property tests, and Spec Kit already checks convergence. Neither counts as a unique selling point on its own.

## Fix first: the Copilot bridge

Do not build the platform on an extension that serves REST requests by calling Copilot models inside one developer's VS Code.

- The [VS Code Language Model API](https://code.visualstudio.com/api/extension-guides/ai/language-model) needs user consent and expects model selection from a user action.
- A server that depends on an open editor has one user's quota, identity and uptime.
- I found no GitHub statement that clearly allows or forbids this pattern for a web app. Ask your GitHub account team in writing.

The supported route is the [Copilot SDK](https://blog.github.com/changelog/2026-06-02-copilot-sdk-is-now-generally-available/), generally available since June 2026 with a [Java library](https://github.com/github/copilot-sdk). It provides sessions, tool calls, streaming and MCP, so Spring Boot can call it directly.

| Use | Authentication | Note |
| --- | --- | --- |
| Interactive work in the web console | GitHub OAuth, per user | Usage is attributed to the person |
| Background jobs and CI | [GitHub App, server-to-server](https://www.parasmadan.in/blog/github-copilot-server-to-server-authentication) | Public preview since 27 October 2026; Business and Enterprise only |
| Fallback if policy blocks either | Your own OpenAI or Anthropic API keys | Billed outside Copilot |

Copilot is [billed by usage](https://docs.github.com/en/billing/concepts/product-billing/github-copilot-billing) in AI credits worth $0.01 each. Set a stop-usage budget, since an alert alone does not stop spending.

**Keep the extension** for what needs the editor: showing specs, launching tasks, and local checks. Put model access behind a `ModelGateway` interface in Java, so the provider can change without touching agents.

## Differentiators

One principle drives all of them: **no requirement is done without evidence that an agent cannot write for itself**.

| # | Feature | How it works | Priority |
| --- | --- | --- | --- |
| 1 | Proof-carrying requirements | Each requirement compiles to tests; the merge is blocked without passing evidence | Must |
| 2 | Hollow-test detector | Mutation testing on code linked to a requirement; surviving mutants mean weak proof | Must |
| 3 | Separation of duties | The agent writing code cannot edit the spec or acceptance tests; a different vendor's model reviews | Must |
| 4 | Living traceability graph | Jira story, requirement, API, class, test, commit and runtime span are linked and queryable | Must |
| 5 | Ambiguity probe | Three independent agents derive examples from one requirement; disagreement blocks approval | Must |
| 6 | Risk-adaptive ceremony | A typo gets a one-line spec; a payment or security change gets full gates | Must |
| 7 | Spec recovery for existing code | Drafts specs from code and tests, each marked with confidence until a person confirms it | Should |
| 8 | Semantic conflict detection | Flags two open changes that alter the same behaviour, even in different files | Should |
| 9 | Jira and Confluence drift | An edited ticket or page marks dependent requirements stale | Should |
| 10 | Production drift sentinel | Telemetry is checked against latency, error and invariant clauses; a breach opens a change | Could |
| 11 | Evidence and cost ledger | Model, prompt hash, credits, approver and test results stored for every requirement | Should |

Together, 1 to 3 are the headline: the platform can show **why** a change can be trusted.

## Target architecture

*Diagram: One server owns the specs and every surface calls it (target architecture)*

Your current backend keeps serving the product; Keel is a separate set of modules beside it. Specs live in Git next to the code, while the database holds run state and a rebuildable index.

| Module | Technology | Reuses |
| --- | --- | --- |
| `keel-core` | Java library: schemas, deltas, graph rules | New |
| `keel-server` | Spring Boot, SSE, PostgreSQL with pgvector | Your Spring Boot skills and request flow |
| `keel-console` | React and TypeScript | Your front end |
| `keel-vscode` | Extension | Your event-bridge folder |
| `keel-mcp` | MCP server exposing specs, impact and verify to Copilot agent mode | New |
| `keel-cli` and CI action | Java CLI sharing `keel-core` | New |

A graph database is unnecessary at first: recursive SQL queries over a link table are enough.

## Spec model and repository layout

A spec is structured YAML with readable prose inside, so both people and compilers can use it.

```text
keel/
  constitution.yaml          # non-negotiable rules
  policy.yaml                # risk tiers, gates, model routing, budgets
  capabilities/orders/
    spec.yaml                # current truth
    contracts/openapi.yaml
  changes/PROJ-142-cancel-order/
    intent.md                # why, scope, non-goals
    delta.yaml               # added, modified, removed requirements
    design.md
    tasks.yaml               # dependency graph of tasks
    evidence/                # test, mutation and review results
```

```yaml
id: ORD-007
version: 2
risk: high
ears: WHEN a customer cancels an order that has not shipped,
      THE SYSTEM SHALL set it to CANCELLED and release stock.
sources: [jira:PROJ-142, confluence:884213@v6]
examples:
  - given: {status: PAID}
    when: POST /orders/{id}/cancel
    then: {code: 200, status: CANCELLED}
  - given: {status: SHIPPED}
    when: POST /orders/{id}/cancel
    then: {code: 409, status: SHIPPED}
invariants:
  - releasedStock == orderedQuantity exactly once
nonFunctional: {p95LatencyMs: 300}
verify: [acceptance, property, contract, mutation]
```

**Traceability** uses `@Implements("ORD-007")` on Java code, `@Tag("ORD-007")` on JUnit tests, and a comment tag in React files. CI writes the links and file hashes to `trace.lock`. A changed hash without fresh evidence marks the requirement stale.

A tag only claims a link. Coverage and mutation results confirm that the test exercises the tagged code.

## Workflow and agents

A change moves through eight stages, and the server, not the agent, decides when it advances.

| Stage | Agent and model class | Output | Gate to pass |
| --- | --- | --- | --- |
| 1. Intake | Triage, small model | Intent, risk tier, impacted nodes | Risk tier confirmed |
| 2. Specify | Analyst, strong reasoning | Delta requirements and examples | Schema valid, sources cited |
| 3. Challenge | Three probes plus a critic | Ambiguities, conflicts, missing cases | Person approves the spec |
| 4. Design | Architect, strong reasoning | Design, API contract, task graph | Person approves for medium and high risk |
| 5. Prove first | Test author, separate session | Failing acceptance and property tests | Tests fail for the right reason |
| 6. Implement | Coder, one task per session | Code on a branch | Build and tests pass |
| 7. Verify | Reviewer from another vendor | Evidence bundle and findings | All checks in the next section |
| 8. Archive | Librarian, small model | Updated specs, graph, Jira and Confluence | Person merges |

**Loop rules**

- A failed check returns to stage 6 with only the failing evidence, at most three times, then goes to a person.
- A wrong spec returns to stage 2. The coder can raise a dispute but cannot edit the spec or tests.
- Every run has a credit cap, a time limit and an allowed list of tools and paths.
- Every stage is resumable: state is in the database, and artifacts are in Git.

| Risk tier | Example | Stages run |
| --- | --- | --- |
| Low | Copy or styling | 1, 6, 7, 8 |
| Medium | New field or endpoint | All; one approval covers spec and design |
| High | Money, authentication, data migration | All; two approvals |

Rules decide the minimum tier from the paths and data touched. A model can raise it, never lower it.

## Verification engine

Deterministic tools decide pass or fail; model review only adds findings.

| Check | Java backend | React frontend | Blocks merge |
| --- | --- | --- | --- |
| Acceptance examples | JUnit 5, REST Assured, Testcontainers | Playwright | Yes |
| Properties and invariants | jqwik | fast-check | Yes |
| API contract and breaking changes | Schemathesis, openapi-diff | Generated TypeScript client | Yes |
| Architecture rules | ArchUnit | dependency-cruiser | Yes |
| Test strength | PIT on changed code | StrykerJS on changed code | Medium and high risk |
| Security | CodeQL, dependency scan | CodeQL, dependency scan | Yes, high severity |
| Trace completeness | Every changed requirement has code and evidence | Same | Yes |
| Independent review | Second-vendor model | Same | Only with a reproducible finding |

**Rules that keep it honest**

- Acceptance tests are read-only to the coder, enforced by file permissions and a CI diff check.
- Deleted, skipped or weakened tests fail the gate.
- Start with a mutation score threshold of 70% on changed lines, then tune it from pilot data.
- Flaky tests are quarantined with an owner and cannot count as evidence.
- Waivers need a named approver, a reason and an expiry date.

Passing checks is strong evidence, not proof. For the few truly critical invariants, add formal modelling later.

## APIs, data, integrations and security

**Core APIs**

| Endpoint | Purpose |
| --- | --- |
| `POST /api/changes` | Create a change from a Jira key or free text |
| `POST /api/changes/{id}/stages/{stage}/runs` | Start a stage; returns a run id |
| `GET /api/runs/{id}/events` | Stream progress to React (SSE) |
| `POST /api/changes/{id}/approvals` | Approve or reject against a content hash |
| `POST /api/verifications` | Submit CI results as evidence |
| `GET /api/graph/impact?node=` | What depends on this item |
| `GET /api/drift` | Stale requirements and open breaches |

**Data model**

| Table | Key fields |
| --- | --- |
| `requirement_version` | id, version, capability, risk, content hash, status |
| `change` | jira key, tier, stage, branch, base commit |
| `task` | change, depends on, allowed paths, state |
| `trace_link` | from, to, type, commit, confirmed by |
| `agent_run` | role, model, prompt hash, tokens, credits, outcome |
| `evidence` | requirement version, check, result, artifact location |
| `approval` | person, role, content hash, time |
| `drift_finding` | source, requirement, severity, state |

**Jira and Confluence:** read through your existing MCP connection. Write back only after approval: a status, a comment and a Confluence summary page. Store page versions and ticket update times to detect drift.

**Security**

- Treat ticket, page and repository text as data, never as instructions. An agent reading them gets no write tools for external systems.
- Run agents in disposable containers with an outbound network allowlist and no production secrets.
- Use single sign-on and roles: author, approver, administrator.
- Keep an append-only audit log. Branch protection requires the Keel gate and a human review.
- Limit who can change `constitution.yaml` and `policy.yaml` with code owners.

## Phased execution plan

Release a usable gate by week 10, then add automation; each phase ends with a demonstrable exit test.

| Phase and weeks | Work | Exit test |
| --- | --- | --- |
| **0. Foundations** (1–2) | GitHub confirmation; multi-module build (`keel-core`, `keel-server`, `keel-cli`); `ModelGateway` over the Java SDK; PostgreSQL and Flyway; login; run logging; budgets | A React request streams a model reply through the SDK, with tokens recorded |
| **1. Spec core** (3–6) | JSON Schema for specs and deltas; parser and validator; EARS linting; delta merge with conflict checks; CLI `init`, `new`, `validate`, `archive`; React spec editor; Jira and Confluence import; constitution | One real story goes from Jira to an approved, valid delta and archives cleanly |
| **2. Proof gate** (7–10) | Example-to-JUnit generator; jqwik and contract checks; trace annotations; `trace.lock`; PIT and StrykerJS on changed code; evidence store; `keel verify`; GitHub Action | CI blocks a seeded violation, a removed test and a stale trace |
| **3. Agent workflow** (11–16) | Stage state machine; role prompts; disposable workspaces; path permissions; test author and coder separation; second-vendor review; approvals; retry limits; `keel-mcp` server; VS Code task view | A medium-risk story reaches a reviewable pull request with full evidence |
| **4. Intelligence** (17–22) | Code graph from Java and TypeScript; impact queries; spec recovery; ambiguity probe; semantic conflict detection; Jira and Confluence drift; graph view in React | Recovery covers one module; seeded conflicts and drifts are flagged |
| **5. Production and proof** (23–26) | OpenTelemetry tagging and drift sentinel; cost dashboard; security test including prompt injection; documentation; benchmark | Benchmark report with pass or fail on every mark |

**Ownership with three people**

- Engineer 1: spec engine, graph and verification.
- Engineer 2: orchestrator, model gateway, integrations and security.
- Engineer 3: React console, VS Code extension and CI.

With two people, merge the third role into the other two and drop production drift from the first release.

**Definition of done for every work item:** its own Keel spec, tests, trace links and a short decision record. Use Keel on itself from week 7.

## Proving it beats OpenSpec

Run both on the same 20 stories, models, starting commits and credit limits. Score with hidden tests written by people who did not build Keel.

| Measure | Proposed pass mark for Keel |
| --- | --- |
| Hidden acceptance tests passed | At least 15 points higher |
| Planted spec-code drifts detected (30 cases) | At least 90% |
| False merge blocks | Under 5% of correct changes |
| Human review time per change | At least 20% lower |
| Credits and elapsed time, low-risk change | No more than 1.2 times OpenSpec |
| Credits and elapsed time, high-risk change | No more than 2.5 times OpenSpec |

Run each story three times per tool, because model output varies. Publish losses as well as wins.

If the drift or acceptance marks fail, do not market Keel as better. Consider shipping the proof gate as an add-on to OpenSpec, which would still be useful.

## Risks, decisions and first two weeks

| Risk | Response |
| --- | --- |
| Copilot policy or preview feature changes | Model gateway with a direct API key fallback |
| Process feels too heavy | Risk tiers; measure time on small changes from phase 1 |
| Generated tests share the spec's mistake | Human-approved examples, ambiguity probe, mutation checks |
| Spec recovery records bugs as intended behaviour | Keep drafts unconfirmed until a person approves |
| Credit overruns | Per-run caps and an organization stop-usage budget |
| Scope is too large for the team | Release after phase 2; cut 10, then 7 |

**Decisions to make**

- [ ] Internal tool or commercial product? A product also needs multi-tenancy, licensing review and a different model billing design.
- [ ] Team size and start date.
- [ ] Where agents and tests are allowed to run.
- [ ] Who may approve high-risk specs.

**First two weeks**

- [ ] Day 1: ask GitHub about your bridge, SDK use and server-to-server preview.
- [ ] Days 2–4: Java SDK spike with streaming and one tool call.
- [ ] Day 5: write the constitution, with at most 15 rules.
- [ ] Week 2: hand-write specs for one real story and turn them into tests.
- [ ] Week 2: run the same story through OpenSpec and record the baseline.


