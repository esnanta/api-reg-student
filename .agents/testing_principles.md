# Testing Principles

This reference explains the reasoning behind test design in Yii2 projects. It complements [software engineering principles](se_principle.md). Agent-specific requirements belong in [tests/AGENTS.md](../tests/AGENTS.md); operational commands belong in [tests/README.md](../tests/README.md).

## Confidence over test volume

Tests provide evidence that behavior remains correct as software changes. Valuable coverage focuses on observable contracts, meaningful failure modes, and business or security risk rather than arbitrary test counts or coverage percentages. A regression test captures a previously failing behavior so future changes can be checked against it.

## Choosing a test boundary

| Type | Purpose | Typical Yii2 subject |
| --- | --- | --- |
| Unit | Verify focused logic with minimal dependencies | Helpers, validators, calculations, isolated domain methods |
| Integration | Verify collaboration and persistence | ActiveRecord lifecycle, query scopes, transactions, RBAC persistence |
| Functional | Verify application request behavior | Routing, forms, permissions, redirects, responses |
| Acceptance | Verify end-to-end behavior through a running application | Critical user journeys and browser-dependent interactions |

Test type describes what is exercised, not merely the directory name. An existing Codeception unit suite may host database-backed integration tests without requiring a dedicated integration directory.

## Risk-based priorities

Shared domain invariants and authorization often deserve the strongest coverage because errors can affect several applications or corrupt data. Functional tests complement model tests by proving the request boundary enforces the same contracts. Console and API tests concentrate on implemented project behavior; end-to-end tests are most valuable for critical interactions that smaller tests cannot establish reliably.

## Isolation and determinism

Independent tests produce trustworthy evidence because outcomes do not depend on execution order or unrelated state. Controlled data, clocks, identities, and dependencies make failures reproducible. A disposable database allows real persistence behavior to be exercised without exposing operational data. Transactions can provide efficient isolation, while operations involving commits, DDL, or multiple connections may require other cleanup strategies.

## Real dependencies and test doubles

Real isolated persistence is particularly valuable for constraints, foreign keys, locks, audit hooks, and rollback semantics. Test doubles are useful when an external dependency is slow, unavailable, nondeterministic, or outside the behavior being verified. Excessive mocking can conceal integration defects. The simplest reliable test boundary is preferable to introducing a generic abstraction merely for testing.

## Behavior and failure modes

A successful return value alone may not prove a correct state transition. Persistence assertions reveal whether related records, audit data, and historical intervals remain consistent. Rejection and partial-failure scenarios demonstrate that invalid operations do not leave unintended changes. Authorization tests distinguish permitted and prohibited behavior without weakening the security configuration. Concurrency guarantees require evidence from relevant interleavings, not just sequential success.

## Maintenance and verification

Tests evolve with actual requirements. Stable framework conventions reduce maintenance costs; duplication and excessive infrastructure make failures harder to diagnose. Syntax checks, configuration checks, and runtime assertions provide different kinds of evidence. A blocked test is not a passing test, and an assertion failure merits diagnosis before expectations are changed.
