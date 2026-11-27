---
name: refactor-code-en
description: Refactor and clean up existing code while preserving expected behavior, improving reliability, high cohesion and low coupling, extensibility, structural clarity, maintainability, performance, and interaction smoothness. Use when the user asks to clean up code, improve code quality, reduce complexity, or refactor a specific module; do not automatically expand normal feature work into a full-project rewrite.
---

# Code Refactoring & Quality Improvement

Turn "reliable, high-cohesion, low-coupling, extensible, structurally clear, maintainable, performant, and smooth" into evidence-backed, verifiable improvements. By default, directly implement code changes within the authorized scope; when the user asks only for a review or plan, output findings and recommendations without modifying code.

## Scope & Baseline

- Read project conventions, relevant entry points, call chains, dependencies, and existing verification methods first. Inspect current workspace changes and preserve the user's uncommitted work.
- Focus on the module or problem specified by the user. When the scope is broad, identify critical paths and high-impact issues first and choose well-bounded changes rather than automatically rewriting the entire project.
- Clarify behaviors that must be preserved: public interfaces, data formats, error semantics, persisted outputs, and key interactions. Refactoring preserves these contracts by default; when fixing bugs, explicitly state the expected behavior change.
- Prioritize based on concrete evidence: incorrect results, data risks, and crashes first; critical-path stalls and maintenance bottlenecks next; local phrasing and formatting last. Do not assume these issues exist without evidence.

## Design & Implementation Guidelines

### Reliability

Check boundary inputs, error propagation, async race conditions, duplicate execution, and resource cleanup along affected paths. Make failures observable and recoverable while following the project's existing error-handling conventions. Do not swallow exceptions, mask failures with default values, or blindly retry non-idempotent operations. Validate at real boundaries instead of layering redundant defensive checks.

### High Cohesion, Low Coupling

Group logic that shares a single responsibility and changes together, with clear ownership of state and resources. Reduce implicit global state, circular dependencies, and cross-module internal access; collaborate through small, explicit interfaces. Do not split modules solely to shorten files, and do not mix business rules into generic utility collections.

### Extensibility & Structural Clarity

Prefer clear naming, straightforward control flow, and existing project patterns to reduce duplicate branching and unnecessary indirection. Introduce abstractions only at proven variation points or recurring evolution seams; do not build frameworks, plugin systems, or extra dependencies for hypothetical future features. Before merging duplicated logic, verify that semantics and reasons to change truly align—allow small accidental similarities to remain independent.

### Maintainability

Keep terminology consistent and module boundaries crisp so core logic can be understood and verified independently. Write comments to explain constraints, rationale, and non-obvious trade-offs rather than restating code. Before removing dead code, verify dynamic calls, configuration references, and external usage. Keep affected docs, types, and configs in sync, and avoid unrelated formatting diffs.

### Performance

Locate bottlenecks using profiling, logs, benchmarks, or reproducible symptoms before optimizing redundant computation, queries, network requests, rendering, or resource usage. Account for real data sizes and trade-offs across latency, throughput, and memory. Caches must have explicit invalidation and capacity policies, and concurrency must be bounded. Do not claim performance gains without measurements, and do not sacrifice readability for speculative speedups.

### Smooth User Experience

Only when UI or interaction flows are affected, check loading, empty, success, error, cancel, and duplicate-action feedback, preserving focus, scroll position, and state consistency. Avoid blocking the main thread, duplicate submissions, stale responses overwriting newer state, and noticeable layout shifts. Verify affected flows on the project's supported devices or viewports; do not introduce UI work for non-UI projects.

## Changes & Verification

- Use small, independently verifiable steps: fix confirmed issues first, then adjust structure. Avoid changing frameworks, dependency stacks, and business behavior simultaneously.
- For paths with uncertain behavior or higher risk, add tests that constrain external behavior before refactoring. Do not lock down internal implementation details with tests, and do not write mechanical tests for pure renames or formatting.
- Run the project's relevant tests, linters, type checks, or builds proportional to change risk. Verify key user flows for UI changes, and compare before/after measurements under identical conditions for performance changes.
- Review the final diff to confirm there are no unintended interface changes, missed callers, or out-of-scope edits. When checks fail, separate pre-existing failures from regressions and fix regressions introduced by your changes.
- When quality goals conflict, prioritize correctness and behavioral compatibility first, then simplicity and maintainability. When explicit performance or product constraints apply, make the trade-off accordingly and explain the rationale.

## Definition of Done & Delivery

The task is done when the concrete issues within the authorized scope are resolved, structural improvements serve a clear purpose, and affected behaviors are appropriately verified. Do not manufacture changes just to touch every quality dimension.

When delivering, concisely summarize: what changed, what problems were solved, how it was verified, and any remaining risks or limitations. Provide measurement conditions and results for performance claims; explicitly note any checks that could not be run, and never present unverified assumptions as confirmed results.

---

## Attribution

- **Source Repository**: [ClapClip/agent-skills](https://github.com/ClapClip/agent-skills)
- **Maintained by**: [ClapClip AI](https://www.clapclip.net)
- **License**: MIT License
