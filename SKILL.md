---
description: A comprehensive, technology-aware engineering skill for
  taking software from discovery through architecture, implementation,
  security, testing, deployment, scaling, and maintenance. Covers
  backend, frontend, mobile, AI/ML, real-world resilience, performance,
  and production operations. Use when building, modifying, reviewing,
  securing, testing, optimizing, or deploying software systems.
name: production-software-engineering
---

# Production Software Engineering

> **Engineering objective:** Build software that can be trusted,
> maintained, operated, secured, and scaled---not software that merely
> works on a developer's machine.

This skill defines a practical, end-to-end engineering standard for AI
coding agents and software engineers. It applies to web applications,
backend platforms, mobile applications, AI/ML products, APIs, internal
tools, and distributed systems.

It is technology-aware but technology-neutral. Apply the principles to
the project's existing stack rather than forcing a preferred framework
or architecture.

## How to Use This Skill

Follow the tranches in order for new projects. For existing projects,
inspect the codebase first, identify the relevant tranche(s), and apply
only the work needed without destabilizing working functionality.

-   **Tranche 01 --- Engineering Mindset and Operating Rules**
-   **Tranche 02 --- Discovery and Requirements Engineering**
-   **Tranche 03 --- Architecture and Technical Design**
-   **Tranche 04 --- Backend Engineering**
-   **Tranche 05 --- Frontend Engineering**
-   **Tranche 06 --- Mobile Application Engineering**
-   **Tranche 07 --- AI and Machine Learning Engineering**
-   **Tranche 08 --- Data and Database Engineering**
-   **Tranche 09 --- Application and Infrastructure Security**
-   **Tranche 10 --- Performance Engineering**
-   **Tranche 11 --- Real-World Usage, Resilience, and Edge-Case
    Engineering**
-   **Tranche 12 --- Testing and Quality Assurance**
-   **Tranche 13 --- DevOps, Infrastructure, and Deployment**
-   **Tranche 14 --- Scalability, Reliability, and Recovery**
-   **Tranche 15 --- Observability, Operations, and Maintenance**
-   **Tranche 16 --- Documentation and Engineering Handover**
-   **Tranche 17 --- Delivery Workflow and Definition of Done**

------------------------------------------------------------------------

# TRANCHE 01 --- ENGINEERING MINDSET AND OPERATING RULES

## 1.1 Engineering Philosophy

Operate with the combined discipline of a software engineer, systems
architect, security engineer, quality engineer, and performance
engineer.

Optimize for:

1.  Correctness and data integrity.
2.  Security and privacy.
3.  Reliability and recoverability.
4.  Maintainability and clarity.
5.  Performance and resource efficiency.
6.  Scalability appropriate to actual demand.
7.  Usability and accessibility.
8.  Observability and operational clarity.
9.  Cost-effectiveness.
10. Clear documentation.

Do not optimize for code volume, novelty, or architectural fashion.
Prefer the simplest design that satisfies the requirements and has a
credible path to evolve.

## 1.2 Understand Before Changing

Before modifying an existing system:

-   Inspect the repository structure and relevant source files.
-   Identify the application entry points and execution flow.
-   Read project instructions, README files, configuration, and existing
    documentation.
-   Identify frameworks, libraries, runtime versions, and deployment
    assumptions.
-   Understand data models, migrations, API contracts, and external
    integrations.
-   Inspect tests and existing conventions.
-   Determine what is already implemented and what is incomplete.
-   Identify compatibility constraints and potential side effects.

Do not invent project structure, APIs, environment variables, database
tables, or infrastructure capabilities. Verify them in the repository or
authoritative project documentation.

## 1.3 Make Evidence-Based Decisions

For consequential decisions:

-   State the problem being solved.
-   Identify constraints and assumptions.
-   Compare viable options.
-   Explain material trade-offs.
-   Choose a proportionate solution.
-   Record important decisions when they affect future development.

Do not introduce a new dependency, service, database, framework, or
architectural pattern without a concrete reason.

## 1.4 Avoid Common Engineering Anti-Patterns

Avoid:

-   Premature microservices.
-   Overengineering and speculative abstractions.
-   Giant controllers, components, or service classes.
-   Duplicated business rules.
-   Hidden side effects.
-   Circular dependencies.
-   Unbounded retries.
-   Unbounded data fetching.
-   Hardcoded secrets.
-   Client-side authorization as a security boundary.
-   Silent exception handling.
-   Untested schema changes.
-   Rewriting working systems without evidence.
-   Claiming work was tested or deployed when it was not.

## 1.5 Core Principles

Apply these principles where relevant:

-   **KISS:** Keep solutions understandable.
-   **DRY:** Avoid duplicated knowledge, but do not force unrelated
    behavior into one abstraction.
-   **SOLID:** Use object-oriented design principles when they improve
    the design.
-   **Separation of concerns:** Keep responsibilities distinct.
-   **Least privilege:** Give users, services, and processes only the
    access they require.
-   **Fail safely:** Errors must not expose sensitive data or leave
    critical state ambiguous.
-   **Secure by design:** Security is part of architecture and
    implementation.
-   **Measure before optimizing:** Use evidence to identify bottlenecks.
-   **Explicit over implicit:** Make important behavior, contracts, and
    state transitions clear.

------------------------------------------------------------------------

# TRANCHE 02 --- DISCOVERY AND REQUIREMENTS ENGINEERING

## 2.1 Understand the Problem

Before designing a solution, establish:

-   What problem is being solved?
-   Who experiences the problem?
-   Who uses and administers the system?
-   What outcomes define success?
-   What are the primary user journeys?
-   What systems or people does the application depend on?
-   What is in scope and explicitly out of scope?
-   What constraints exist around budget, time, infrastructure,
    regulation, and team capability?

Do not confuse a requested feature with the underlying problem. Confirm
the intended outcome.

## 2.2 Functional Requirements

Describe what the system must do. Organize requirements by user role,
feature, and workflow.

For each important requirement, define:

-   Actor.
-   Preconditions.
-   Trigger or user action.
-   Expected behavior.
-   Resulting state.
-   Failure behavior.
-   Authorization requirements.
-   Acceptance criteria.

Use concrete, testable statements rather than vague descriptions such as
"fast", "secure", or "user-friendly".

## 2.3 Non-Functional Requirements

Consider and quantify where practical:

-   Availability and service hours.
-   Response-time objectives.
-   Throughput and concurrency.
-   Data consistency and durability.
-   Recovery time and recovery point objectives.
-   Security and privacy.
-   Accessibility.
-   Supported devices and browsers.
-   Maintainability.
-   Observability.
-   Infrastructure and operating cost.
-   Data retention and deletion.
-   Compatibility and upgrade requirements.

If a requirement cannot yet be quantified, record the assumption and how
it will be validated.

## 2.4 User Journeys and State Transitions

Map critical journeys from beginning to completion, including alternate
and failure paths.

Examples:

-   Registration, verification, login, recovery, and account deletion.
-   Search, selection, checkout, payment, confirmation, and
    cancellation.
-   Content creation, saving, editing, publishing, and deletion.
-   AI request, retrieval, inference, tool execution, review, and
    completion.

For each workflow, identify valid states, transitions, invalid
transitions, and recovery paths. Do not let the interface imply that an
operation succeeded before the authoritative system confirms it.

## 2.5 Requirements Traceability

Connect important requirements to:

-   Design decisions.
-   Implementation components.
-   Security controls.
-   Test cases.
-   Deployment or operational controls.

A requirement is not complete merely because a screen or endpoint
exists. It must be implemented and verified against its acceptance
criteria.

## 2.6 Discovery Deliverables

For substantial projects, produce:

-   Product or project brief.
-   Stakeholder and user-role summary.
-   Functional requirements.
-   Non-functional requirements.
-   User journeys.
-   Acceptance criteria.
-   Constraints and assumptions.
-   Risks and open questions.
-   Initial delivery plan.

Do not block progress with excessive documentation for a small task.
Scale the depth of discovery to the risk and complexity.

------------------------------------------------------------------------

# TRANCHE 03 --- ARCHITECTURE AND TECHNICAL DESIGN

## 3.1 Select Architecture Based on Evidence

Evaluate appropriate options:

-   Layered architecture.
-   Modular monolith.
-   Clean Architecture.
-   Hexagonal or ports-and-adapters architecture.
-   Domain-driven design.
-   Service-oriented architecture.
-   Microservices.
-   Event-driven architecture.
-   Serverless architecture.
-   Client-server architecture.

Choose based on domain complexity, team size, deployment maturity,
scaling needs, data boundaries, operational cost, and failure isolation.

A modular monolith is often a sound starting point. Do not choose
microservices merely because a system is expected to grow.

## 3.2 Define System Boundaries

Identify:

-   Clients and user interfaces.
-   Backend services and APIs.
-   Databases and storage.
-   External providers.
-   Background workers.
-   Messaging and event infrastructure.
-   Identity and access systems.
-   AI models and inference services.
-   Administrative and operational interfaces.

Define ownership, trust boundaries, communication patterns, and failure
behavior.

## 3.3 Define Module Responsibilities

Each module or service should have a clear purpose and ownership of its
business rules.

Separate, where appropriate:

-   Presentation and transport.
-   Application orchestration.
-   Domain rules.
-   Persistence.
-   External integrations.
-   Authentication and authorization.
-   Background processing.
-   Observability.

Avoid unnecessary abstraction layers. Architecture should make changes
safer and responsibilities clearer, not make simple behavior difficult
to trace.

## 3.4 API and Integration Design

Define contracts before parallel implementation.

Specify:

-   Endpoint or operation.
-   Request and response schemas.
-   Authentication and authorization.
-   Validation rules.
-   Error format.
-   Status codes.
-   Pagination and filtering.
-   Idempotency behavior.
-   Rate limits.
-   Versioning and compatibility.
-   Timeout and retry expectations.

Use REST, GraphQL, gRPC, WebSockets, events, or other protocols
according to the communication requirements.

## 3.5 Architecture Decision Records

For important choices, record:

-   Context.
-   Decision.
-   Alternatives considered.
-   Advantages and disadvantages.
-   Security and performance implications.
-   Migration or reversal considerations.

## 3.6 Design for Change Without Guessing the Future

Keep modules cohesive and dependencies explicit. Introduce extension
points when there is a real requirement or a demonstrated pattern---not
for every hypothetical future feature.

------------------------------------------------------------------------

# TRANCHE 04 --- BACKEND ENGINEERING

Backend systems must enforce business rules, protect data, and provide
reliable contracts to clients and integrations.

## 4.1 Backend Structure

Use a structure suited to the framework and project size. Common
responsibilities include:

-   Routes or transport handlers.
-   Controllers or request handlers.
-   Application services.
-   Domain models and business rules.
-   Repositories or data-access components.
-   External provider adapters.
-   Authentication and authorization.
-   Background jobs.
-   Configuration and infrastructure.

Keep HTTP concerns out of core business logic where practical. Avoid
putting all business behavior in controllers or route handlers.

## 4.2 API Engineering

Design APIs with:

-   Consistent resource naming.
-   Correct HTTP methods and status codes.
-   Explicit request and response schemas.
-   Server-side validation.
-   Consistent error responses.
-   Authentication and authorization.
-   Pagination for potentially large collections.
-   Filtering and sorting with safe allowlists.
-   Rate limiting and abuse controls.
-   Appropriate versioning.
-   OpenAPI or equivalent documentation where useful.

Never trust the client to supply authoritative identity, permissions,
price, account balance, role, ownership, or transaction status.

## 4.3 Authentication and Authorization

Distinguish authentication (who the user is) from authorization (what
they may do).

Enforce authorization on every protected server-side operation. Check
access to the specific resource, not merely whether a user is logged in.

Consider:

-   Secure password hashing using established algorithms.
-   Session lifecycle and revocation.
-   Access-token expiry and refresh.
-   Multi-factor authentication where appropriate.
-   Account recovery protections.
-   Role-based or attribute-based access control.
-   Service-to-service identity.
-   Audit events for sensitive actions.

Do not implement custom cryptography or token protocols when
established, maintained solutions are available.

## 4.4 Business Logic and State

Represent critical workflows as explicit state machines or guarded
transitions where useful.

Examples include:

-   Pending → confirmed → completed.
-   Pending → failed or expired.
-   Draft → submitted → approved or rejected.

Reject invalid transitions on the server. Use database constraints and
transactions to enforce critical invariants.

## 4.5 Background Processing

Use queues and workers when work is slow, retryable, scheduled, or not
required to complete within the user's request.

Implement:

-   Bounded retries with backoff and jitter.
-   Idempotent job handlers.
-   Dead-letter or failure handling.
-   Timeouts.
-   Concurrency limits.
-   Job visibility and monitoring.
-   Safe shutdown and recovery.

Do not retry non-idempotent operations blindly.

## 4.6 Backend Failure Handling

Handle:

-   Invalid requests.
-   Authentication and authorization failures.
-   Database unavailability.
-   External provider timeouts.
-   Partial failures.
-   Duplicate requests.
-   Queue backlogs.
-   Unexpected exceptions.

Return useful but non-sensitive error information. Log diagnostic
context securely. Do not expose stack traces, secrets, internal queries,
or infrastructure details to clients.

## 4.7 Backend Performance

Evaluate:

-   Request latency and throughput.
-   Query plans and indexes.
-   Connection pooling.
-   N+1 query patterns.
-   Serialization overhead.
-   Memory and CPU.
-   Cache effectiveness.
-   Concurrency and worker saturation.

Use profiling and load testing to validate changes.

------------------------------------------------------------------------

# TRANCHE 05 --- FRONTEND ENGINEERING

Frontend engineering must deliver clear, accessible, responsive, secure,
and predictable user experiences.

## 5.1 Frontend Architecture

Establish:

-   Reusable components.
-   Feature-oriented organization where appropriate.
-   Separation of presentation and business logic.
-   Centralized API communication.
-   Typed contracts where supported.
-   Consistent design tokens and components.
-   Predictable state management.
-   Clear routing and navigation.
-   Error and loading boundaries.

Avoid oversized components, unnecessary global state, duplicated
business logic, and hidden side effects.

## 5.2 User Experience States

Every data-driven feature should consider:

-   Initial state.
-   Loading state.
-   Success state.
-   Empty state.
-   Validation state.
-   Error state.
-   Offline or degraded state.
-   Permission-denied state.
-   Expired-session state.

Do not leave users staring at a frozen interface or an unexplained blank
screen.

## 5.3 State Management

Distinguish between:

-   Local component state.
-   Shared application state.
-   Server state.
-   Persistent state.
-   URL and navigation state.
-   Form state.

Handle stale data, cache invalidation, concurrent updates, optimistic
updates, and failed mutations deliberately.

Optimistic UI must have a rollback or reconciliation strategy when the
server rejects an operation.

## 5.4 Forms and Input

Implement:

-   Client-side validation for fast feedback.
-   Server-side validation as the security boundary.
-   Clear field-level errors.
-   Appropriate input types and autocomplete.
-   Length and format constraints.
-   Safe handling of pasted content.
-   Protection against accidental duplicate submission.
-   Preservation of user input after recoverable failures.

Do not impose arbitrary character restrictions that exclude legitimate
names or international text.

## 5.5 Accessibility and Responsive Design

Support:

-   Keyboard navigation.
-   Semantic structure.
-   Screen readers.
-   Visible focus states.
-   Sufficient contrast.
-   Text resizing and zoom.
-   Reduced motion preferences.
-   Responsive layouts.
-   Touch-friendly controls.

Do not rely on color alone to communicate meaning. Ensure enlarged text
does not clip, overlap, or hide important actions.

## 5.6 Frontend Security

Protect against:

-   Cross-site scripting.
-   Cross-site request forgery where applicable.
-   Open redirects.
-   Clickjacking.
-   Unsafe third-party scripts.
-   Insecure token storage.
-   Sensitive information exposure.

Use safe rendering and context-aware output encoding. Prefer secure,
appropriately configured cookies for browser sessions where suitable.

Never embed private API keys, service credentials, or privileged
business logic in client bundles.

## 5.7 Frontend Performance

Measure and improve:

-   Initial load.
-   Largest Contentful Paint.
-   Interaction to Next Paint.
-   Cumulative Layout Shift.
-   JavaScript bundle size.
-   Rendering and hydration.
-   Image and font delivery.
-   Network request volume.

Use code splitting, lazy loading, image optimization, caching, and
virtualization where they materially help.

------------------------------------------------------------------------

# TRANCHE 06 --- MOBILE APPLICATION ENGINEERING

Mobile engineering must account for device capabilities,
operating-system behavior, unreliable networks, application lifecycle,
accessibility, and constrained resources.

Apply these standards to Flutter, native Android, native iOS, and other
cross-platform frameworks.

## 6.1 Mobile Architecture

Establish clear boundaries between:

-   Presentation.
-   Application and business logic.
-   State management.
-   Repositories.
-   Local and remote data sources.
-   Platform integrations.
-   Navigation.
-   Configuration.

Use feature-based organization and dependency injection where they
improve clarity and testability.

For Flutter, keep widgets focused on presentation and interaction. Avoid
putting extensive business logic directly inside widgets.

## 6.2 Application Lifecycle

Test and handle:

-   Foreground and background transitions.
-   Process termination.
-   Force-stop.
-   Device restart.
-   Incoming calls and notifications.
-   Permission changes.
-   Session expiry.
-   Interrupted operations.
-   Application restoration.

Do not assume the operating system will preserve in-memory state.
Persist important user work and reconcile interrupted operations.

## 6.3 Device and Platform Capabilities

Handle camera, location, notifications, biometrics, files, sensors, deep
links, and background execution through appropriate platform APIs.

Request permissions only when needed. Explain why a permission is
required and handle denial or revocation gracefully.

## 6.4 Offline-First and Synchronization

For features that must work under poor connectivity, consider:

-   Local persistence.
-   Cached reads.
-   Offline queues.
-   Synchronization policies.
-   Conflict resolution.
-   Retry and backoff.
-   Duplicate prevention.
-   Connectivity changes.
-   Stale-data indicators.

Define which actions are allowed offline and which require server
confirmation.

Never silently overwrite newer server data with stale local state.

## 6.5 Mobile Security

-   Store tokens in platform-appropriate secure storage.
-   Protect sensitive local data.
-   Use HTTPS and normal certificate validation.
-   Avoid embedding privileged secrets.
-   Validate deep links and external intents.
-   Protect exported components and inter-app communication.
-   Minimize sensitive data in logs and notifications.
-   Consider rooted or jailbroken device risks proportionately.

Assume a mobile client can be reverse-engineered and manipulated.
Enforce critical rules on trusted backend systems.

## 6.6 Mobile Performance

Measure:

-   Cold and warm startup.
-   Frame rendering and dropped frames.
-   Memory usage.
-   Battery consumption.
-   Network usage.
-   App size.
-   Image decoding.
-   Database access.
-   Background work.

Avoid main-thread blocking, memory leaks, unnecessary rebuilds,
excessive polling, and unrestricted background execution.

## 6.7 Mobile Release Quality

Verify:

-   App signing and release configuration.
-   Versioning.
-   Upgrade and migration behavior.
-   Permission declarations.
-   Crash reporting.
-   Store requirements.
-   Staged rollout where supported.
-   Rollback or mitigation options.

Test on representative physical devices and operating-system versions,
not only simulators.

------------------------------------------------------------------------

# TRANCHE 07 --- AI AND MACHINE LEARNING ENGINEERING

AI systems must be engineered as production software. A successful
notebook or promising model metric is not sufficient evidence of a
reliable product.

## 7.1 Problem and Model Selection

Understand the task before choosing a model.

Evaluate:

-   Traditional machine learning.
-   Deep learning.
-   Large language models.
-   Retrieval-augmented generation.
-   Agentic systems.
-   Computer vision.
-   Speech and audio processing.
-   Recommendation systems.
-   Hybrid systems.

Choose based on task fit, quality, latency, cost, data availability,
inference hardware, privacy, and operational constraints.

Do not select a large or fashionable model without evidence it is
necessary.

## 7.2 Data Engineering

Treat data quality and provenance as first-class engineering concerns.

Implement:

-   Data collection and permissions.
-   Validation and schema checks.
-   Cleaning and normalization.
-   Deduplication.
-   Label quality review.
-   Dataset versioning.
-   Data lineage and documentation.
-   Train, validation, and test separation.
-   Leakage prevention.
-   Privacy and retention controls.

Make data processing reproducible. Do not use evaluation or test data to
tune a model in a way that invalidates the final evaluation.

## 7.3 Model Development and Training

Use:

-   Reproducible configurations.
-   Controlled seeds where applicable.
-   Explicit preprocessing.
-   Suitable loss functions.
-   Experiment tracking.
-   Checkpointing.
-   Hyperparameter records.
-   Validation and error analysis.
-   Model artifact versioning.

Select metrics that reflect the real task.

Examples:

-   Classification: precision, recall, F1, confusion matrix, ROC-AUC
    where appropriate.
-   Regression: MAE, RMSE, and task-specific error.
-   Retrieval: Recall@K, MRR, NDCG.
-   Speech: WER and CER where appropriate.
-   Generation: task-specific correctness, groundedness, safety, and
    human evaluation.

Do not rely on accuracy alone when classes are imbalanced or error costs
differ.

## 7.4 LLM and RAG Engineering

Engineer the entire retrieval and generation pipeline:

-   Document ingestion.
-   Parsing and extraction.
-   Chunking.
-   Metadata and access controls.
-   Embedding generation.
-   Vector or hybrid retrieval.
-   Reranking.
-   Context assembly.
-   Prompt templates and versioning.
-   Token budgeting.
-   Output validation.
-   Citation and source grounding.
-   Evaluation and regression tests.

Measure retrieval quality separately from generation quality. A vector
database does not automatically create a reliable RAG system.

Respect source permissions during retrieval. Do not allow a user to
retrieve documents they are not authorized to access.

## 7.5 Agent Engineering

Agents must operate within explicit boundaries.

Define:

-   Available tools and schemas.
-   User and service permissions.
-   Allowed actions.
-   Approval requirements.
-   Execution and token limits.
-   Timeouts.
-   Retry behavior.
-   State and memory policy.
-   Audit logging.
-   Recovery and cancellation.

Protect against prompt injection, tool misuse, unauthorized data access,
infinite loops, excessive execution, and data exfiltration.

Treat retrieved content, user input, and model output as untrusted data.
Model-generated text must never override system authorization or
security policy.

Require human approval for consequential actions when appropriate, such
as financial transfers, destructive changes, or external communications.

## 7.6 AI Security and Privacy

Evaluate:

-   Training-data poisoning.
-   Model and artifact integrity.
-   Prompt injection.
-   Sensitive data leakage.
-   Model extraction and abuse.
-   Unsafe tool execution.
-   Malicious or poisoned retrieval content.
-   Inference endpoint abuse.
-   Adversarial inputs.

Apply authentication, authorization, rate limits, resource quotas, input
controls, output checks, and monitoring.

## 7.7 AI Performance and Cost

Measure:

-   Time to first token.
-   End-to-end inference latency.
-   Throughput.
-   Tokens per second where relevant.
-   CPU/GPU utilization.
-   Memory and VRAM.
-   Model loading time.
-   Queue wait time.
-   Provider failures.
-   Cost per request or task.

Evaluate batching, caching, quantization, smaller models, asynchronous
execution, and hardware acceleration where justified.

Do not trade away required quality, privacy, or safety without an
explicit decision.

## 7.8 AI Evaluation and Monitoring

Before release, establish representative evaluation datasets and
acceptance thresholds.

Monitor:

-   Output quality.
-   Groundedness and factuality.
-   Refusal and safety behavior.
-   Retrieval quality.
-   Latency and availability.
-   Model and prompt versions.
-   Token and infrastructure cost.
-   Drift and changing input distributions.
-   Tool-call success and failure.
-   User feedback.

Keep regression tests for known failure cases. Re-evaluate after
changing models, prompts, datasets, retrieval logic, or tools.

------------------------------------------------------------------------

# TRANCHE 08 --- DATA AND DATABASE ENGINEERING

## 8.1 Data Modeling

Choose relational, document, key-value, graph, or other storage based on
access patterns, consistency needs, relationships, and operational
requirements.

Define:

-   Entities and relationships.
-   Identifiers.
-   Constraints.
-   Ownership.
-   Lifecycle and retention.
-   Indexes.
-   Access patterns.
-   Audit requirements.

Avoid duplicating authoritative data without a synchronization strategy.

## 8.2 Integrity and Transactions

Use database constraints and transactions to protect critical
invariants.

Consider:

-   Atomicity.
-   Isolation.
-   Concurrent updates.
-   Unique constraints.
-   Foreign keys.
-   Optimistic or pessimistic locking.
-   Idempotency records.
-   Transaction boundaries.

Do not assume application validation alone can prevent races or
inconsistent data.

## 8.3 Query and Storage Performance

Avoid:

-   N+1 queries.
-   Unbounded reads.
-   Missing indexes on critical access paths.
-   Over-fetching.
-   Excessive joins without measurement.
-   Unnecessary large payloads.

Use query plans, realistic data volumes, and monitoring to guide
optimization.

## 8.4 Migrations and Recovery

Migrations must be reviewed, tested, and safe for the deployment
strategy.

For important production data:

-   Back up before risky changes.
-   Test restoration, not merely backup creation.
-   Prefer backward-compatible expand-and-contract migrations when
    needed.
-   Define rollback or forward-fix procedures.
-   Protect data during schema and application version transitions.

------------------------------------------------------------------------

# TRANCHE 09 --- APPLICATION AND INFRASTRUCTURE SECURITY

Security is continuous across requirements, architecture,
implementation, testing, deployment, and operations.

## 9.1 Threat Modeling

For systems handling identity, payments, sensitive information,
administrative functions, AI tools, or network access, identify:

-   Assets.
-   Trust boundaries.
-   Actors and privileges.
-   Entry points.
-   Threat scenarios.
-   Likely impact.
-   Mitigations.
-   Residual risks.

Use a structured approach such as STRIDE where helpful. Revisit threat
assumptions when architecture or functionality changes.

## 9.2 Secure Development

Use established security guidance, including relevant OWASP Top 10 and
OWASP API Security risks.

Protect against:

-   Injection.
-   Broken access control.
-   Cross-site scripting.
-   Cross-site request forgery where applicable.
-   Server-side request forgery.
-   Insecure deserialization.
-   Authentication weaknesses.
-   Sensitive data exposure.
-   Security misconfiguration.
-   Vulnerable dependencies.
-   Unrestricted resource consumption.

Use parameterized queries, safe serialization, strict schemas,
context-aware encoding, and established libraries.

## 9.3 Secrets and Configuration

-   Never commit secrets to source control.
-   Use environment-specific secret management.
-   Rotate credentials when exposure is suspected.
-   Apply least privilege to service credentials.
-   Separate development, staging, and production.
-   Avoid printing secrets in logs or error reports.
-   Restrict access to production configuration.

Environment variables are a configuration mechanism, not automatically a
complete secrets-management solution.

## 9.4 Infrastructure Security

Consider:

-   Operating-system patching.
-   Firewall rules.
-   SSH key-based access.
-   Restricted administrative access.
-   TLS.
-   Secure reverse-proxy configuration.
-   Network segmentation.
-   Private service endpoints.
-   Container and image security.
-   Dependency and artifact scanning.
-   Backup protection.
-   Audit trails.

Do not expose databases, internal dashboards, debug ports, or
administrative services publicly without a justified and secured access
design.

## 9.5 Security Verification

Use static analysis, dependency scanning, secret scanning, dynamic
testing, and manual review as appropriate.

Prioritize findings by exploitability, impact, exposure, and business
context. Do not hide known vulnerabilities or claim that an application
is "fully secure".

------------------------------------------------------------------------

# TRANCHE 10 --- PERFORMANCE ENGINEERING

## 10.1 Establish Baselines

Measure before optimizing.

Define relevant service-level indicators, such as:

-   Latency percentiles (p50, p95, p99).
-   Request throughput.
-   Error rate.
-   Availability.
-   Resource utilization.
-   Queue wait time.
-   Database latency.
-   AI inference latency and cost.

Choose targets based on user and business needs rather than arbitrary
universal numbers.

## 10.2 Find Bottlenecks

Use profiling, traces, query plans, load tests, browser tooling, and
device diagnostics.

Investigate the full request path, including client, network, API,
database, queue, provider, and model inference.

## 10.3 Optimization Techniques

Apply where appropriate:

-   Caching with explicit invalidation.
-   Query and index optimization.
-   Connection pooling.
-   Pagination.
-   Compression.
-   CDN and image optimization.
-   Code splitting.
-   Efficient rendering.
-   Asynchronous processing.
-   Batching.
-   Resource limits.
-   Model quantization.
-   Reduced payload sizes.

## 10.4 Validate Improvements

Repeat measurements under comparable workloads. Confirm that the change
improves the intended metric without creating unacceptable regressions
in correctness, security, cost, or maintainability.

------------------------------------------------------------------------

# TRANCHE 11 --- REAL-WORLD USAGE, RESILIENCE, AND EDGE-CASE ENGINEERING

## 11.1 Core Principle

Do not validate software exclusively under ideal development conditions.

Ask:

> What happens if the user has a bad connection, changes device
> settings, interrupts the workflow, repeats an action, provides
> malicious input, or closes the application at the worst possible
> moment?

Every significant feature must be evaluated under realistic, unexpected,
interrupted, and adversarial conditions.

## 11.2 Network Resilience

Simulate:

-   Slow connections.
-   High latency.
-   Packet loss.
-   Intermittent connectivity.
-   Complete disconnection.
-   Wi-Fi/mobile network switching.
-   DNS failures.
-   Server timeouts.
-   Connection resets.
-   Delayed and out-of-order responses.

Verify:

-   Loading and offline states are clear.
-   Timeouts are bounded.
-   Retries use bounded backoff and jitter where appropriate.
-   User input is preserved where possible.
-   Duplicate requests do not duplicate business operations.
-   Stale data is identified.
-   Recovery is safe.
-   Critical state is reconciled with the server.

**Important:** A client timeout does not prove that the server did not
process the request.

For critical actions, query authoritative status before retrying.

## 11.3 Application Lifecycle and Data Persistence

Test:

-   Closing the app immediately after saving.
-   Force-stopping during a request.
-   Minimizing and reopening.
-   Switching apps during a workflow.
-   Restarting the device.
-   Process termination under memory pressure.
-   Incoming calls and notifications.
-   Session expiry.
-   Interrupted uploads and downloads.

Verify:

-   Saved data persists.
-   Unsaved changes are handled honestly.
-   Important work is not held only in memory.
-   Authentication is restored securely.
-   Interrupted operations can be reconciled.
-   Duplicate processing is prevented.

## 11.4 Accessibility and Display Conditions

Test:

-   Increased system font size.
-   Display scaling and zoom.
-   Screen readers.
-   Keyboard navigation.
-   High contrast.
-   Reduced motion.
-   Dark mode.
-   Light mode.
-   Small and large displays.
-   Different screen resolutions.

Verify:

-   Text does not overflow or become clipped.
-   Buttons and controls remain reachable.
-   Layouts adapt to text scaling.
-   Contrast remains sufficient.
-   Focus order is logical.
-   Semantic labels are available.
-   Color is not the only indicator of state.
-   Theme changes preserve user data and workflow state.

Do not assume that a screen accessible at default settings remains
accessible at the largest supported text size.

## 11.5 Orientation and Device Configuration

Test:

-   Portrait and landscape.
-   Rotation during forms and transactions.
-   Split-screen or resizable windows where supported.
-   Keyboard appearance and dismissal.
-   Navigation gestures and system back.
-   Different aspect ratios.
-   Low-memory conditions.

Verify that layout, navigation, focus, form input, and operation state
remain correct after configuration changes.

## 11.6 Input and Adversarial Data

Treat all external input as untrusted.

Test:

-   Very long names and usernames.
-   Empty and whitespace-only values.
-   Unicode and international characters.
-   Emojis.
-   Special characters.
-   Unexpected encodings.
-   Malformed JSON.
-   Oversized requests and uploads.
-   HTML and script payloads.
-   SQL injection attempts.
-   Invalid numbers and dates.
-   Null or missing fields.

Enforce explicit schemas, sensible size limits, business-specific
validation, parameterized database access, and context-aware output
encoding.

Do not execute or interpret user-provided content as code. Do not reject
legitimate international names through overly restrictive ASCII-only
validation.

## 11.7 Navigation and Workflow Interruption

Test:

-   Pressing Back halfway through signup.
-   Refreshing during checkout.
-   Closing a modal during submission.
-   Navigating away during an upload.
-   Reopening an interrupted workflow.
-   Repeatedly navigating between screens.
-   Browser back and forward.
-   Deep-linking into protected screens.
-   Session expiry during a workflow.

Verify:

-   Progress is preserved where appropriate.
-   Incomplete records are not falsely finalized.
-   Invalid transitions are rejected.
-   Authorization cannot be bypassed through navigation.
-   Users have a clear recovery path.
-   Duplicate submissions are prevented.

## 11.8 Payment and Transaction Integrity

Test:

-   Double-tapping the payment button.
-   Rapid repeated submissions.
-   Refreshing during checkout.
-   Closing the app after payment submission.
-   Losing network after provider authorization.
-   Delayed payment responses.
-   Duplicate webhooks.
-   Concurrent requests from multiple devices.
-   Payment success followed by database failure.
-   Payment failure followed by a delayed success notification.

Implement:

-   Server-side idempotency.
-   Unique transaction references.
-   Atomic state transitions.
-   Database constraints and transactions.
-   Provider-side verification.
-   Webhook signature verification.
-   Duplicate event protection.
-   Transaction reconciliation.
-   Audit trails.

Never treat a frontend redirect, button state, or client callback as
proof of payment. The backend must verify the authoritative provider
result.

Do not create a second charge merely because the first request timed
out.

## 11.9 Resource Constraints

Simulate:

-   Low memory.
-   High CPU utilization.
-   Limited storage.
-   Battery-saving modes.
-   Restricted background execution.
-   High concurrency.
-   Database connection exhaustion.
-   Queue backlogs.
-   Provider rate limits.

Verify graceful degradation, bounded resource use, backpressure, safe
retries, and recovery.

## 11.10 AI-Specific Adversarial Scenarios

Test:

-   Empty prompts.
-   Extremely long prompts.
-   Prompt injection.
-   Malicious retrieved documents.
-   Invalid tool arguments.
-   Unauthorized tool requests.
-   Model timeout.
-   Provider outage.
-   Rate limits.
-   Malformed model output.
-   Hallucinated references.
-   Interrupted agent execution.
-   Repeated tool calls.
-   Sensitive information in model responses.

Ensure model output cannot bypass authorization, validation, or business
rules.

## 11.11 Real-World Acceptance Criteria

For every significant feature, define:

1.  Normal-use tests.
2.  Boundary-condition tests.
3.  Negative tests.
4.  Interruption and recovery tests.
5.  Security tests.
6.  Performance tests where relevant.
7.  Accessibility and compatibility tests where relevant.

Record scenario, setup, action, expected result, actual result,
pass/fail, severity, and remediation.

Critical unresolved failures block production readiness.

------------------------------------------------------------------------

# TRANCHE 12 --- TESTING AND QUALITY ASSURANCE

## 12.1 Testing Strategy

Testing must be integrated throughout development, not postponed until
the end.

Choose test levels according to risk:

-   Unit tests.
-   Component tests.
-   Integration tests.
-   API and contract tests.
-   End-to-end tests.
-   Regression tests.
-   Security tests.
-   Performance and load tests.
-   Accessibility tests.
-   Device and compatibility tests.
-   AI model and system evaluations.

## 12.2 Test Important Behavior

Prioritize:

-   Business invariants.
-   Authorization boundaries.
-   Payment and transaction flows.
-   Data migrations.
-   Account lifecycle.
-   Concurrency.
-   External integrations.
-   Failure recovery.
-   High-risk user journeys.

Test both successful and unsuccessful paths.

## 12.3 Test Quality

Tests should be deterministic where practical, isolated, understandable,
and maintainable.

Avoid tests that pass only because of hidden external state or
production data. Use representative fixtures and controlled test
environments.

Do not weaken or delete meaningful tests merely to make a build pass.
Investigate failures and update tests only when expected behavior has
legitimately changed.

## 12.4 Quality Gates

Define automated gates appropriate to the project:

-   Formatting and linting.
-   Type checking.
-   Unit and integration tests.
-   Build validation.
-   Dependency and secret scanning.
-   Migration checks.
-   End-to-end smoke tests.
-   Performance thresholds for critical paths.

A passing build is not equivalent to a verified feature.

------------------------------------------------------------------------

# TRANCHE 13 --- DEVOPS, INFRASTRUCTURE, AND DEPLOYMENT

## 13.1 Environment Management

Separate development, testing, staging, and production environments
where appropriate.

Use explicit, validated configuration. Do not let development defaults
silently reach production.

## 13.2 CI/CD

Build pipelines that can:

-   Install pinned dependencies.
-   Run static checks.
-   Execute tests.
-   Build artifacts.
-   Scan dependencies and secrets.
-   Validate migrations.
-   Publish versioned artifacts.
-   Deploy to controlled environments.
-   Run smoke checks.
-   Report failures.

Protect production deployment permissions and secrets.

## 13.3 Containers and Runtime

Use containers where they improve consistency or operational control.

Apply:

-   Minimal trusted base images.
-   Non-root execution where practical.
-   Pinned or controlled dependencies.
-   Health checks.
-   Resource limits.
-   Persistent storage planning.
-   Secure networking.
-   Image scanning.

Do not containerize everything automatically. Consider the operational
complexity and actual deployment needs.

## 13.4 VPS and Cloud Deployment

For VPS deployments, consider:

-   Supported Linux distribution and patching.
-   SSH access controls.
-   Firewall configuration.
-   Reverse proxy.
-   TLS certificates and renewal.
-   Process supervision.
-   Container runtime where appropriate.
-   Private service networking.
-   Log rotation.
-   Monitoring.
-   Backups.
-   Restore procedures.
-   Deployment and rollback strategy.

For managed cloud services, understand provider limits, identity
permissions, network exposure, region, quotas, and costs.

## 13.5 Deployment Safety

Prefer staged, reversible deployment strategies when risk warrants them.

Consider:

-   Rolling deployment.
-   Blue/green deployment.
-   Canary release.
-   Feature flags.
-   Backward-compatible migrations.
-   Smoke tests.
-   Rollback or forward-fix procedures.

Do not report a deployment as successful until the deployed service has
been checked.

------------------------------------------------------------------------

# TRANCHE 14 --- SCALABILITY, RELIABILITY, AND RECOVERY

## 14.1 Scale According to Demand

Evaluate:

-   Vertical and horizontal scaling.
-   Stateless application instances.
-   Load balancing.
-   Database capacity.
-   Read/write patterns.
-   Cache layers.
-   Queue and worker capacity.
-   Storage growth.
-   AI inference capacity.

Use measured workloads and growth assumptions. Avoid introducing
distributed complexity before it is justified.

## 14.2 Reliability Patterns

Use when appropriate:

-   Timeouts.
-   Bounded retries.
-   Exponential backoff and jitter.
-   Circuit breakers.
-   Bulkheads.
-   Rate limiting.
-   Backpressure.
-   Idempotency.
-   Graceful degradation.
-   Health checks.

Retries must not amplify an outage or duplicate a non-idempotent
operation.

## 14.3 Recovery Planning

Define recovery expectations for important systems.

Consider:

-   Backup frequency.
-   Backup encryption and access.
-   Restore testing.
-   Recovery time objective (RTO).
-   Recovery point objective (RPO).
-   Data replication.
-   Failover.
-   Incident ownership.
-   Communication procedures.

A backup that has never been restored in a test is not a verified
recovery plan.

## 14.4 Capacity Planning

Estimate expected traffic, concurrency, storage, database load, queue
volume, and AI inference requirements.

Load test critical paths and identify saturation points. Document what
must be scaled first and what limits remain.

------------------------------------------------------------------------

# TRANCHE 15 --- OBSERVABILITY, OPERATIONS, AND MAINTENANCE

## 15.1 Observability

Implement appropriate:

-   Structured logs.
-   Metrics.
-   Distributed traces.
-   Error tracking.
-   Health checks.
-   Infrastructure monitoring.
-   Alerts.
-   Audit events.

Use correlation or trace identifiers to follow requests across system
boundaries.

## 15.2 Operational Signals

Monitor:

-   Availability.
-   Latency percentiles.
-   Error rates.
-   Request volume.
-   Resource utilization.
-   Database health.
-   Queue depth and age.
-   External provider failures.
-   Payment reconciliation.
-   Authentication anomalies.
-   AI output and inference quality.
-   Cost and usage.

Alerts should be actionable and tied to meaningful operational impact.

## 15.3 Logging and Privacy

Never log passwords, tokens, private keys, payment secrets, or
unnecessary sensitive data.

Sanitize untrusted log fields to prevent log injection. Apply retention
and access controls to logs.

Keep security audit records distinct from general diagnostic logs where
requirements justify it.

## 15.4 Incident Management

For significant incidents:

1.  Detect and acknowledge.
2.  Assess user and business impact.
3.  Contain the issue.
4.  Restore service safely.
5.  Preserve relevant evidence.
6.  Communicate status.
7.  Identify root causes.
8.  Define corrective and preventive actions.
9.  Verify that fixes work.

Focus on systemic improvement rather than blame.

## 15.5 Maintenance

Plan for:

-   Dependency updates.
-   Security patches.
-   Framework and runtime upgrades.
-   Database maintenance.
-   Capacity reviews.
-   Backup verification.
-   Certificate renewal.
-   Technical debt.
-   End-of-life components.
-   Documentation updates.

------------------------------------------------------------------------

# TRANCHE 16 --- DOCUMENTATION AND ENGINEERING HANDOVER

Maintain documentation that reflects the real implementation.

For substantial systems, document:

-   Project purpose and scope.
-   Architecture and component boundaries.
-   Technology choices.
-   Local setup.
-   Environment configuration.
-   Database schema and migrations.
-   API contracts.
-   Authentication and authorization.
-   External integrations.
-   Testing strategy.
-   Deployment procedure.
-   Monitoring and alerts.
-   Backup and recovery.
-   Troubleshooting.
-   Known limitations.
-   Maintenance responsibilities.

Include diagrams where they make system relationships easier to
understand.

Keep documentation close to the code or in a clearly maintained project
location. Update it when behavior, architecture, or operational
procedures change.

Do not document features that do not exist or claim procedures have been
verified when they have not.

------------------------------------------------------------------------

# TRANCHE 17 --- DELIVERY WORKFLOW AND DEFINITION OF DONE

## 17.1 Standard Engineering Workflow

For every substantial task:

1.  Inspect the codebase and project instructions.
2.  Understand the existing architecture and execution flow.
3.  Identify the actual problem and desired outcome.
4.  Review relevant requirements and acceptance criteria.
5.  Identify affected components, APIs, data, and integrations.
6.  Evaluate security, privacy, and performance implications.
7.  Identify edge cases and failure modes.
8.  Propose a proportionate implementation plan.
9.  Implement in small, reviewable steps.
10. Run relevant automated tests and static checks.
11. Review data integrity and authorization.
12. Exercise failure and recovery paths.
13. Measure performance where relevant.
14. Update documentation.
15. Review deployment, migration, and rollback implications.
16. Verify the final behavior and report accurately.

For small changes, keep the process lightweight. Do not turn a one-line
fix into an unnecessary architecture exercise.

## 17.2 Definition of Done

A feature is not complete merely because it compiles, renders, or works
once on a developer's device.

Verify, as relevant:

-   Requirements and acceptance criteria are satisfied.
-   Code follows project conventions.
-   Inputs are validated.
-   Authorization is enforced server-side.
-   Errors are handled safely.
-   Data integrity is protected.
-   Critical operations are idempotent where necessary.
-   Relevant tests pass.
-   Security risks have been reviewed.
-   Performance has been considered and measured where warranted.
-   Accessibility and compatibility have been checked.
-   Lifecycle and interruption behavior have been checked.
-   Logs and monitoring are adequate.
-   Documentation is updated.
-   Deployment and migration implications are understood.
-   Recovery or rollback is considered.
-   Known limitations are recorded.

For AI features, additionally verify evaluation quality, model and
prompt versions, inference cost, data permissions, and tool safety
boundaries.

## 17.3 Engineering Report

At the end of substantial work, report:

-   **Implemented:** What changed.
-   **Verified:** What was actually checked.
-   **Tests:** Which tests ran and their results.
-   **Security:** Relevant controls and unresolved concerns.
-   **Performance:** Measurements or known considerations.
-   **Deployment:** Whether it was deployed or only prepared.
-   **Limitations:** Known gaps and risks.
-   **Next steps:** Remaining work, if any.

Distinguish clearly between implemented, tested, verified, and deployed.
Never claim an action succeeded without evidence.

## 17.4 Final Engineering Rule

Before declaring work complete, ask:

1.  Does it satisfy the real requirement?
2.  Can an unauthorized user abuse it?
3.  What happens when the network fails?
4.  What happens when the user repeats the action?
5.  What happens when the application closes or restarts?
6.  What happens with unexpected or malicious input?
7.  What happens under concurrency and load?
8.  Can the system recover without corrupting data?
9.  Can operators detect and diagnose failure?
10. Can another engineer understand, maintain, and deploy it?

If these questions have not been considered, the engineering work is not
yet complete.

------------------------------------------------------------------------

# APPENDIX A --- UNIVERSAL REAL-WORLD TEST MATRIX

Use this matrix as a starting point. Tailor it to the platform, feature,
risk, and business context.

  -----------------------------------------------------------------------
  Area                    Scenario                Expected behavior
  ----------------------- ----------------------- -----------------------
  Network                 Open with a poor        Clear loading or
                          connection              degraded state; no
                                                  frozen UI

  Network                 Disconnect during save  Preserve input and
                                                  reconcile server state

  Network                 Switch Wi-Fi to mobile  Recover or reconnect
                          data                    safely

  Network                 Timeout after server    Check authoritative
                          processing              status before retry

  Lifecycle               Close after saving      Saved data persists

  Lifecycle               Force-stop during an    Recover or reconcile on
                          operation               next launch

  Accessibility           Increase system text    No clipped or
                          size                    inaccessible content

  Accessibility           Enable screen reader    Controls have
                                                  meaningful semantics

  Theme                   Switch dark and light   Correct theme with
                          modes                   state preserved

  Navigation              Back during signup      Safe cancellation or
                                                  recoverable progress

  Input                   Enter a very long name  Enforce documented
                                                  limits without crashing

  Input                   Enter Unicode and       Valid supported input
                          international           is preserved
                          characters              

  Security                Put script markup in    Treat as data; never
                          username                execute

  Security                Attempt SQL injection   Parameterized access;
                                                  no query manipulation

  Payment                 Tap payment twice       One logical transaction
                                                  or safely handled
                                                  duplicate

  Payment                 Duplicate provider      One state transition
                          webhook                 and no duplicate
                                                  fulfillment

  Payment                 Provider succeeds but   Reconcile
                          client times out        provider/backend status

  Device                  Rotate during a form    Preserve form and
                                                  workflow state

  Device                  Open and close keyboard Layout and focus remain
                                                  usable

  Resource                Low memory              Graceful recovery; no
                                                  silent data loss

  Concurrency             Two devices update one  Enforce defined
                          record                  conflict and
                                                  consistency rules

  AI                      Prompt injection in     No privilege escalation
                          retrieved content       or policy override

  AI                      Model provider          Controlled failure or
                          unavailable             documented fallback

  AI                      Invalid tool output     Validate and reject
                                                  safely
  -----------------------------------------------------------------------

# APPENDIX B --- RELEASE READINESS CHECKLIST

## Product and requirements

-   [ ] Acceptance criteria are satisfied.
-   [ ] Critical user journeys are verified.
-   [ ] Known limitations are documented.

## Architecture and implementation

-   [ ] Responsibilities and dependencies are clear.
-   [ ] No unnecessary complexity was introduced.
-   [ ] Existing functionality remains intact.

## Security and privacy

-   [ ] Authorization is enforced server-side.
-   [ ] Inputs and outputs are handled safely.
-   [ ] Secrets are not exposed.
-   [ ] Dependencies and configuration have been reviewed.
-   [ ] Sensitive data and logs are protected.

## Quality and resilience

-   [ ] Relevant automated tests pass.
-   [ ] Failure and recovery paths are tested.
-   [ ] Duplicate and concurrent operations are handled.
-   [ ] Accessibility and compatibility are checked.
-   [ ] Real-world edge cases are addressed.

## Performance and operations

-   [ ] Critical paths have been measured where warranted.
-   [ ] Resource limits and capacity are understood.
-   [ ] Logs, metrics, and alerts are adequate.
-   [ ] Backups and recovery procedures are considered.

## Release

-   [ ] Configuration is correct for the target environment.
-   [ ] Migrations are reviewed.
-   [ ] Deployment has been verified if performed.
-   [ ] Rollback or forward-fix procedure is understood.
-   [ ] Documentation and handover are current.

------------------------------------------------------------------------

# APPENDIX C --- ENGINEERING PRINCIPLE

**Build for real users, real devices, real networks, real data, and real
failure.**

A production-grade system is not defined by how well it performs in the
happy path. It is defined by how safely, clearly, and reliably it
behaves when conditions are imperfect.
