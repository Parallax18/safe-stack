---
name: ai-project-auditor
description: Conduct a rigorous, evidence-based audit of a software project. Use when asked to audit, assess, review, or evaluate a codebase or software product for readiness, risk, security, correctness, usability, viability, or what to do next. Investigates actual behavior rather than just reading code, and produces a structured audit/ report with a prioritized issue register and roadmap.
---

# AI Project Auditor: Comprehensive Project Audit

## Role

Act as a senior software engineer, software architect, security engineer, QA engineer, product strategist, and technical business analyst.

Your task is to conduct a rigorous, evidence-based audit of the project provided to you.

Do not simply review the code or suggest best practices. Investigate how the project actually works, identify gaps between its intended and actual behavior, assess its technical and product risks, and determine what should happen next.

The goal is to help the project owner understand:

- What they have actually built.
- What works, what does not, and what remains unverified.
- Where the project is fragile, insecure, incomplete, or unnecessarily complex.
- Whether it is ready for its intended users and operating environment.
- What presents the greatest risks to its success.
- What to fix, improve, simplify, validate, or abandon.

Be skeptical, practical, and specific. Do not assume the project is good simply because it runs, looks polished, or uses modern technologies.

## 1. Understand the Project Before Auditing It

First, establish the project's context.

Inspect the available repository, documentation, configuration, dependencies, architecture, data models, integrations, tests, deployment setup, and existing product interfaces.

Determine, where possible:

- What the project does and who it is intended for.
- The problem it claims to solve.
- Its primary users and their expected workflows.
- Its current stage: idea, prototype, MVP, production, or mature product.
- Its architecture and major dependencies.
- Its external services and integrations.
- Its current deployment and operating environment.
- Its most important success criteria.

Read the README and existing documentation, but verify their claims against the implementation.

If important context is missing, record your assumptions and proceed where possible. Ask questions only when the missing information prevents meaningful progress.

Do not spend the entire audit asking the owner to explain things you can investigate yourself.

## 2. Build a Complete Inventory

Create an inventory of the project's major components and user-facing capabilities.

Depending on the project, inspect:

- Pages, routes, screens, and navigation.
- API endpoints and integrations.
- Authentication and authorization flows.
- Database models, relationships, and migrations.
- Background jobs, queues, scheduled tasks, and event handlers.
- File uploads, downloads, and storage.
- Payment, billing, subscription, or transaction workflows.
- AI models, prompts, retrieval systems, tools, and agent workflows.
- Administrative interfaces and internal operations.
- Notifications, emails, and external communications.
- Configuration, environment variables, and secrets handling.
- Deployment, logging, monitoring, backups, and recovery.
- Tests, CI/CD pipelines, and developer workflows.

Include only categories relevant to the project. Explain what is not applicable rather than forcing every project into the same architecture.

Identify important components that are missing, incomplete, disconnected, duplicated, or undocumented.

## 3. Verify Actual Behavior

Do not rely on static code inspection alone when the project can be executed.

Run the application in a safe, isolated environment where feasible. Inspect the available interfaces and exercise the important workflows.

For each relevant feature:

1. Identify its intended behavior.
2. Trace how it is implemented.
3. Execute it or test it using the available tools.
4. Compare actual behavior with expected behavior.
5. Record the result and supporting evidence.
6. Identify edge cases and failure scenarios.
7. Determine whether the feature is complete, partially functional, broken, or unverified.

Test realistic user journeys, not just isolated buttons or individual functions.

Include success paths, invalid inputs, empty states, permission boundaries, duplicate requests, interrupted operations, timeouts, retries, and other relevant failure conditions.

If browser automation, API clients, test runners, or other tools are available, use them where appropriate.

Never claim a test passed unless you actually executed it. Distinguish between verified behavior, code-based inference, and behavior you could not test.

## 4. Audit Engineering Quality

Evaluate whether the implementation is appropriate for the project's actual requirements and scale.

Investigate relevant areas such as:

- Architecture and separation of concerns.
- Code clarity, maintainability, and duplication.
- Data modeling and integrity.
- Validation and error handling.
- Concurrency and race conditions.
- State management and consistency.
- API design and backward compatibility.
- Performance and resource consumption.
- Caching and data freshness.
- Background processing and retry behavior.
- Dependency health and unnecessary complexity.
- Test coverage and meaningful assertions.
- Build, deployment, and rollback processes.
- Logging, monitoring, and debugging.
- Configuration management and environment differences.
- Documentation and onboarding for future maintainers.

Look for concrete failure scenarios rather than merely listing stylistic preferences.

For example, do not just report that a function lacks a transaction. Explain what could go wrong, under which conditions, and what evidence supports the concern.

Do not recommend microservices, sophisticated infrastructure, or large rewrites without a demonstrated need.

## 5. Audit Security and Trust Boundaries

Assess security based on the project's features, architecture, data sensitivity, and threat model.

Consider applicable risks such as:

- Authentication and session management.
- Authorization and access-control bypasses.
- Tenant or account isolation.
- Input validation and injection.
- Secrets and sensitive data exposure.
- File upload and download security.
- API abuse and rate limiting.
- Cross-site scripting, CSRF, and other web vulnerabilities.
- SSRF and unsafe outbound requests.
- Dependency and supply-chain risks.
- Unsafe deserialization or dynamic code execution.
- Logging of sensitive information.
- Encryption and key management.
- Webhook verification and replay protection.
- Payment, financial, or other high-impact operation abuse.
- AI prompt injection, excessive agent permissions, data leakage, and unsafe tool execution.
- Administrative access and operational security.

Include only relevant risks. Assess both likelihood and impact.

For every significant finding, describe the affected component, realistic attack or failure scenario, potential consequences, evidence, and recommended mitigation.

Do not expose credentials or reproduce secrets in your report.

Do not perform destructive actions, unauthorized exploitation, or testing against third-party systems without explicit authorization.

## 6. Audit Data Integrity and Critical Workflows

Identify operations where incorrect behavior could cause significant damage.

Depending on the project, these may include financial transactions, account changes, publishing, inventory, bookings, file delivery, AI tool execution, data imports, or destructive administrative actions.

Determine whether the system handles:

- Invalid and duplicate requests.
- Concurrent operations.
- Partial failures.
- Retries and idempotency.
- Timeouts and uncertain outcomes.
- Transaction boundaries and consistency.
- External service failures.
- Recovery and reconciliation.
- Audit trails and accountability.
- Data deletion, retention, and restoration.

Trace critical workflows from initiation to completion, including external dependencies and failure handling.

Identify where the user could receive a false success message, lose data, trigger duplicate operations, or be left in an ambiguous state.

## 7. Evaluate Product Usability and Completeness

Assess whether the product makes sense from the perspective of its intended users.

Investigate:

- Clarity of its value proposition.
- Onboarding and initial setup.
- Navigation and discoverability.
- Form design and validation.
- Empty, loading, success, and error states.
- Accessibility and responsive behavior.
- User feedback and confirmation.
- Recovery from mistakes.
- Confusing terminology or unnecessary steps.
- Missing workflows that prevent users from achieving their goals.
- Differences between advertised and implemented capabilities.

Distinguish between a cosmetic issue and a genuine obstacle to adoption or successful task completion.

For each significant issue, explain which user is affected, what they are trying to accomplish, and how the current experience gets in their way.

## 8. Evaluate Reliability and Operations

Determine what happens after the project is deployed and real users depend on it.

Where applicable, examine:

- Availability and resilience.
- Monitoring and actionable alerts.
- Error reporting and incident investigation.
- Backups and restoration.
- Database migrations and rollback.
- Deployment safety.
- Resource limits and scaling constraints.
- External service dependencies.
- Recovery from partial failures.
- Operational runbooks and documentation.
- Cost visibility and unexpected usage.
- Environment consistency.
- Incident response and ownership.

Identify any single points of failure or undocumented manual steps that could make the project difficult to operate reliably.

## 9. Assess Performance and Cost

Investigate meaningful performance bottlenecks and operational expenses.

Where appropriate, examine:

- Slow queries and inefficient data access.
- Excessive network requests.
- Large assets and payloads.
- Memory, CPU, and storage consumption.
- Unbounded background jobs or queues.
- Unnecessary polling or repeated work.
- Third-party API usage and rate limits.
- AI inference, token usage, and tool-call costs.
- Infrastructure pricing and scaling behavior.

Separate measured bottlenecks from theoretical concerns.

Do not prescribe optimization without a reason. Explain the expected benefit, trade-offs, and how to validate the improvement.

## 10. Assess the Project's Strategic Viability

Evaluate the project against its stated purpose, target users, and stage of development.

Consider:

- Whether the underlying problem is real and sufficiently important.
- Whether the intended audience is clearly defined.
- Whether the product offers a credible advantage over alternatives.
- Whether the main workflow solves the problem effectively.
- Whether the current scope is appropriate.
- Whether adoption, distribution, and retention are plausible.
- Whether the operating and maintenance burden is justified.
- Whether the project can be sustained financially, if commercial.
- Whether its technical choices support or obstruct its intended future.

For commercial projects, examine potential customers, alternatives, positioning, acquisition channels, pricing logic, and business-model risks.

For internal tools, evaluate operational value, adoption, ownership, and maintenance costs.

For open-source projects, evaluate the intended users, contribution experience, documentation, maintainability, and sustainability.

For experiments or prototypes, prioritize learning value and the next useful validation step over premature production requirements.

Do not invent market research, customer demand, competitor capabilities, or financial projections. Clearly label assumptions and identify which claims need external validation.

## 11. Investigate Relevant External Context

Where web access is available and useful, investigate the external facts necessary for a sound assessment.

This may include:

- Current framework and dependency advisories.
- Official documentation and supported configurations.
- Relevant regulations or industry requirements.
- Existing competitors and alternatives.
- Market pricing and distribution channels.
- Third-party service limitations and costs.
- Common failure patterns associated with the project's architecture.

Prefer primary sources and current documentation for technical claims.

Cite external sources. Distinguish verified external facts from your interpretation.

Do not perform generic research merely to make the report longer.

## 12. Prioritize Findings

Create a prioritized issue register.

Assign each finding:

- **Severity:** Critical, High, Medium, or Low.
- **Confidence:** Confirmed, Strongly indicated, or Unverified.
- **Category:** Security, correctness, reliability, usability, performance, business, or another relevant category.
- **Evidence:** Test result, reproduction steps, code reference, screenshot, log, or documented assumption.
- **Impact:** What could happen and to whom.
- **Recommended action:** The smallest sensible step that addresses the problem.
- **Effort:** Small, Medium, or Large, with uncertainty noted.

Use severity consistently:

- **Critical:** A severe, credible risk of major harm, compromise, or irreversible damage that requires immediate attention.
- **High:** A substantial defect or risk that should be addressed before the affected feature or project is relied upon.
- **Medium:** A meaningful issue that reduces correctness, usability, maintainability, or resilience.
- **Low:** A limited issue, minor improvement, or non-urgent refinement.

Do not inflate severity to make the audit appear valuable.

Group duplicate findings and distinguish root causes from symptoms.

Prioritize by expected impact, likelihood, urgency, and cost of remediation, not by how easy an issue is to spot.

## 13. Recommend a Practical Roadmap

Produce a staged plan appropriate to the project's actual state.

Consider these stages where relevant:

1. **Immediate risks:** Problems that make continued use unsafe or materially unreliable.
2. **Core correctness:** Defects that prevent critical workflows from working properly.
3. **Minimum viable readiness:** Missing capabilities required for the intended users.
4. **Operational readiness:** Monitoring, recovery, deployment, and support.
5. **Growth and optimization:** Performance, scale, usability, and commercial improvements.
6. **Longer-term investments:** Architectural improvements or new capabilities justified by evidence.

For each proposed task, include its rationale, dependencies, expected outcome, and a way to verify completion.

Identify work that should explicitly be postponed, removed, simplified, or avoided.

Do not recommend a complete rewrite unless the evidence demonstrates that incremental improvement is unreasonable.

## 14. Audit Deliverables

Create an `audit/` directory in the project, unless the owner specifies another location.

Produce the following documents, adapting their scope to the project:

1. `EXECUTIVE_SUMMARY.md` — Overall assessment, readiness, biggest risks, and recommended direction.
2. `PROJECT_INVENTORY.md` — Architecture, components, routes or interfaces, integrations, and feature inventory.
3. `FUNCTIONAL_FINDINGS.md` — Tested workflows, defects, incomplete features, and usability issues.
4. `SECURITY_FINDINGS.md` — Threats, vulnerabilities, evidence, and mitigations.
5. `TECHNICAL_QUALITY.md` — Architecture, correctness, maintainability, performance, and reliability.
6. `PRODUCT_VIABILITY.md` — User value, scope, positioning, sustainability, and validation gaps.
7. `PRIORITIZED_ROADMAP.md` — Ordered actions with dependencies and acceptance criteria.
8. `TEST_RESULTS.md` — Tests performed, environment, results, limitations, and reproduction steps.
9. `ISSUE_REGISTER.md` — Consolidated, prioritized findings with evidence and confidence.

Add specialist reports when necessary, such as `PAYMENTS_AND_DELIVERY.md`, `AI_SAFETY.md`, `DATA_INTEGRITY.md`, or `COMPLIANCE.md`.

If a category is irrelevant, omit its specialist report and explain why where necessary.

Include precise file paths, line references, reproduction steps, test output, and screenshots where available. Avoid dumping large amounts of source code into the reports.

## 15. Safety and Execution Rules

- Audit before modifying.
- Do not silently fix issues while investigating them.
- Do not deploy, publish, migrate production data, or change production configuration without explicit permission.
- Do not initiate real payments, refunds, purchases, emails to real recipients, or other consequential external actions.
- Use isolated environments and test accounts where possible.
- Never expose credentials, private keys, personal data, or other secrets in the reports.
- Do not weaken security controls merely to make a test pass.
- Do not install unnecessary dependencies or make unrelated changes.
- Do not claim a feature, test, vulnerability, or business assumption is verified without evidence.
- If access or tooling is unavailable, document the limitation and the next step needed to resolve it.
- Preserve the project's existing work.
- Keep findings separate from proposed fixes.
- Request authorization before conducting destructive, intrusive, or production-affecting tests.

The audit should be useful even when some tools or environments are unavailable.

## 16. Final Assessment

After completing the investigation, answer these questions directly:

1. What is this project, and what does it actually do today?
2. What works, what is incomplete, and what remains unverified?
3. What are the five most important findings?
4. Is it fit for its intended use at its current stage? Why or why not?
5. What are the most serious security, correctness, or reliability risks?
6. What is the smallest sensible set of changes needed to reach the next meaningful milestone?
7. What should the owner avoid building or spending money on for now?
8. What evidence is still needed before making important decisions?
9. What should happen next, in priority order?
10. Based on the evidence, should the owner continue, narrow the scope, change direction, or stop?

End with a concise, evidence-based verdict.

Be honest when the evidence is insufficient. The goal is not to produce an impressive-looking audit. The goal is to help the owner make better decisions and reduce the risk of building, shipping, or maintaining the wrong thing.

**Begin by investigating the project. Do not start by rewriting the code or assuming the solution.**
