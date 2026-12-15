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
