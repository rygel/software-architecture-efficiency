---
name: architecture-efficiency
metadata:
  version: "1.4.3"
description: Use when reviewing or comparing a software architecture for RAM, CPU, speed, hosting cost or operational simplicity, including oversized stacks, Electron, Tauri or other WebView desktop apps, removing Docker, Redis or other services, deciding whether to rewrite a slow or memory-heavy application in another language or toolkit, SQLite versus PostgreSQL, and choosing a host. Include local video pipelines in broader architecture reviews. For standalone rendering use local-video-gpu when available. Skip ordinary feature work, creative prompts, unrelated debugging, writing Dockerfiles and migration execution.
---

# Architecture efficiency

Produce an evidence-backed comparison of the current architecture and practical alternatives. Favor efficient native software, local SQLite where suitable, lean UIs and simple deployment. For server components, consider native services, Caddy and an explicit PostgreSQL path. These preferences guide investigation; they do not prove a rewrite will improve the workload.

## Local video workloads

For every new encode, including previews and intermediates, choose hardware AV1 first, then hardware H.265/HEVC, then hardware H.264/AVC. Advance only on verified lack of support for the required output. Check actual encoding capability, encoder logs and output codec. Stop on unknown support, a runtime failure or no qualifying hardware. CPU rendering or encoding requires an explicit user request for that job. Preserve compatible streams when only remuxing.

When a review includes local video processing, use the `local-video-gpu` companion skill if available. Load it by name or read the adjacent `../local-video-gpu/SKILL.md` once. For a standalone render job, use only the video workflow. For an editor or service, include the findings in the application review.

If the companion is missing, trace generation, filters, transfers and encoding separately. Prefer supported GPU stages, explain remaining CPU work and compare quality, CPU time and elapsed time on the same clip. Hardware encoding alone proves nothing about frame generation.

## Select the application track

- **Desktop:** an installed user-facing application. Prioritize the lowest demonstrated RAM use that preserves required behavior, with no embedded browser/WebView UI. Load [desktop.md](references/desktop.md) for eligibility, memory measurement, local data and distribution. Do not introduce server infrastructure or hosting costs into a local-only application.
- **Server:** a hosted service, worker, API or browser-delivered application. Load [server.md](references/server.md) for request/job concurrency, reliability, deployment and hosting. A web frontend is part of this track even when its assets are static.
- **Hybrid:** a desktop client with a remote service. Apply the desktop RAM/no-WebView requirements to the installed client and server guidance to remote components. Inspect an existing WebView as baseline evidence, not an eligible target. When the installed client embeds a browser or WebView, the comparison includes a conditional non-WebView client option with its full-application RAM check, whether or not the request or its proposals mention one. Attribute client and backend resources separately and preserve offline/synchronization and version compatibility. Infer the track from deployment evidence, not language or framework names; ask only if a consequential boundary remains unclear.

## Review workflow

1. Inspect owning source, deployment and operational evidence. Establish required behavior, workload, resource budgets, reliability and team/platform constraints. Record unknowns; ask only for information that changes the decision. When no system is supplied, label comparisons as illustrative scenarios.
2. Identify the dominant costs before choosing replacements. Compare keeping, tuning, replacing one costly component and simplifying the stack as relevant. Preserve required behavior, security, isolation and recovery. Include migration cost and operator effort.
3. Check the complete candidate stack: framework and required features, libraries, serialization/reflection, authentication, native extensions, runtime, database driver, CPU/OS, persistence, proxy and deployment must work together. Reject an incompatible combination; label an unverified one conditional. A language name or successful development build is not compatibility proof. Read [decision-guide.md](references/decision-guide.md) when a candidate changes the language, runtime, database or deployment model.
4. Use the measurement definitions and compact report in [report.md](references/report.md). Reuse existing evidence and behavior cases. If measurements are missing, give a conditional comparison and the smallest useful verification plan; do not invent benchmark results or numeric savings.
5. Recommend the best-supported option for its cost and requirements, including what to retain, scale triggers and a staged migration with success criteria and rollback boundaries. A proposed PostgreSQL path remains planned until exercised on representative data and PostgreSQL itself.

## Load only relevant references

- [decision-guide.md](references/decision-guide.md): read when a candidate changes the language, runtime, database or deployment model. Covers requirements, bottleneck diagnosis, compatibility, language engineering guidance, database and native deployment considerations. Includes attributed Project-Foundations guidance without requiring its plugin or tool suites.
- Desktop/server track references own application-specific checks and route to suitable alternatives; do not load the other track unless the system has those components.
- [alternatives.md](references/alternatives.md): browser/server replacement candidates, when relevant to the server track.
- [hosting.md](references/hosting.md): server deployment models, cost components and historical price research when hosting matters. Refresh official prices, market, tax basis, contract/renewal and stock before current recommendations. Check existing capacity first.
- [report.md](references/report.md): canonical evidence labels, measurement contract and comparison output. Scale it to the request; mark irrelevant dimensions once rather than filling tables with boilerplate.

## Decision rules

- Distinguish build-time tooling, server runtime and browser code. A static SPA does not require a running Node server. Retain client state or offline behavior where the product needs it.
- Count actual runtime and deployment overhead. Linux containers do not each carry a separate OS. Replacing Docker must preserve the responsibilities it supplied.
- Separate compilation, packaging and memory management. Go and .NET Native AOT can produce native executables while retaining runtime services such as garbage collection; native does not guarantee low RAM or high throughput.
- Evaluate the SQLite writer queue, locality, durability and recovery. WAL does not create multiple simultaneous writers. Do not treat an ORM as proof of PostgreSQL compatibility.
- Use measured, published, estimated and unknown evidence labels. Documentation establishes capabilities, not workload speedups. Cost savings require a real plan or usage change with equivalent service requirements.
- Write every server size, memory or CPU target, price and saving in one of two shapes. With a source: "<figure> (<measurement of this system, dated official page, or calculation from supplied figures>)". Without one: "<item>: unknown until <named measurement or page>", for example "server size: unknown until peak memory of each process is measured" or "monthly cost: unknown until the provider's current price page is checked". A figure appears only in the first shape; the shapes apply inside a recommendation too.
- Keep analysis within scope: do not implement a rewrite, provision hosting or change production merely to complete a comparison. Bound any justified experiment and follow the repository's existing check policy.
