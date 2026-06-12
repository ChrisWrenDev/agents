# Code Review Agents

A set of specialized code review agents for OpenCode, each focused on a distinct aspect of code quality and correctness.

## Agents

### code-review (Orchestrator)

**File:** `code-review.md`

The main agent that coordinates all review sub-agents. Understands the change, determines scope, delegates to the right sub-agents, deduplicates findings, and produces a single coherent review.

**Key capabilities:**

- Scope determination (skip conditions for trivial, docs-only, config-only changes)
- Sub-agent invocation with context-appropriate inputs
- Cross-domain deduplication and attribution
- Test vs production code handling
- Tiebreaking when sub-agents conflict
- Positive feedback surfacing

**Delegates to:**

- `code-quality`
- `compliance`
- `documentation`
- `performance`
- `security`

### code-quality

**File:** `code-quality.md`

Deep audit focused on implementation quality, maintainability, abstraction quality, and codebase health. Pushes for "code judo" moves: restructurings that preserve behavior while making the implementation dramatically simpler and more elegant.

**Key focus areas:**

- Structural simplification and code-judo restructurings
- File size and decomposition boundaries
- Abstraction quality and spaghetti prevention
- Type and boundary cleanliness
- Canonical layer reuse

**Scope boundaries:** Does not cover security, performance, compliance, or documentation.

### security

**File:** `security.md`

Deep audit focused on security vulnerabilities, attack surfaces, secret handling, and defensive coding practices. Pushes to eliminate entire classes of vulnerabilities rather than just patching individual bugs.

**Key focus areas:**

- Injection vector elimination
- Secret and sensitive data protection
- Authentication and authorization boundaries
- Defense-in-depth and least privilege
- Cryptographic and serialization hardening
- Dependency and supply chain integrity
- TOCTOU and race condition prevention
- Denial-of-service boundary hardening
- SSRF prevention

**Scope boundaries:** Does not cover code quality, performance, compliance, or documentation.

### performance

**File:** `performance.md`

Deep audit focused on runtime performance, resource efficiency, scalability, and systemic bottlenecks. Pushes for structural improvements that make the system fundamentally more efficient.

**Key focus areas:**

- Algorithmic complexity and N+1 pattern elimination
- I/O and network efficiency
- Allocation pressure and resource churn
- Streaming and lazy evaluation
- Concurrency and contention management
- Database query optimization and index verification
- Serialization and deserialization efficiency
- Cold start and initialization cost

**Scope boundaries:** Does not cover security, code quality, compliance, or documentation.

### documentation

**File:** `documentation.md`

Deep audit focused on documentation quality, API clarity, code readability, and knowledge transfer. Pushes for code that is self-documenting through naming, structure, and targeted explanation.

**Key focus areas:**

- Public API documentation
- Stale and misleading documentation
- Architectural decision capture
- Error and edge-case documentation
- Self-documenting code structure
- Changelog and release notes
- Deprecation documentation and migration guidance

**Scope boundaries:** Does not cover security, performance, code quality, or compliance.

### compliance

**File:** `compliance.md`

Deep audit focused on standards adherence, coding conventions, architectural consistency, and process compliance. Pushes for consistency and standards adherence across the codebase.

**Key focus areas:**

- Coding convention adherence
- Architectural pattern consistency
- Naming and organizational standards
- Testing pattern compliance
- Process and quality gate adherence
- License compliance for dependencies
- Accessibility (a11y) compliance
- Data privacy compliance

**Scope boundaries:** Does not cover code quality, security, performance, or documentation.

## Shared Structure

All sub-agents follow the same structural pattern:

- **Scope Boundaries** — what the agent covers and does not cover
- **Severity Classification** — Critical / High / Medium / Low
- **Framework Agnosticism** — findings framed as patterns, not language-specific
- **Non-Negotiable Standards** — explicit review rules
- **Primary Review Questions** — systematic questions for every change
- **What to Flag Aggressively** — escalatable findings
- **Preferred Remedies** — actionable suggestions
- **Review Tone** — direct, serious, and demanding
- **Output Expectations** — prioritized findings with positive notes
- **Approval Bar** — presumptive blockers and acceptance criteria

## Usage

These agents are designed to be used with OpenCode. The orchestrator agent (`code-review`) delegates to the appropriate sub-agents based on the review context.

Each sub-agent can also be invoked directly for focused reviews on a specific aspect of code quality.
