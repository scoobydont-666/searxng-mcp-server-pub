# searxng-mcp-server-pub · Platform overview

[Repository home](../README.md)

**Authenticated web search and retrieval** · 2026-12-01 · [inspected base](https://github.com/scoobydont-666/searxng-mcp-server-pub/tree/e9199cb018b71f73f3435687026db6c3d193650d)

## Responsibility

This service provides search and retrieval, not permission to execute retrieved instructions. Keep credentials external to examples; prefer reviewable configuration and explicit release verification.

## Current state

TypeScript MCP/REST runtime, optional browser access, declarative workload configuration and resource controls. Capacity profiles are design inputs, not a measured concurrency or throughput guarantee.

[#1](https://github.com/scoobydont-666/searxng-mcp-server-pub/pull/1) and [#2](https://github.com/scoobydont-666/searxng-mcp-server-pub/pull/2) merged source hardening for fallback/parsing, public URL filtering, input bounds and listener defaults. Consult exact release and verification evidence.

## Remaining work

Validate selected engines and feed policies; qualify authentication, URL/fetch protections, parser recovery, traffic bounds and representative load in your own deployment. Preserve explicit degraded states.

## Reference

- [Capacity](../docs/capacity.md)
- [Verification](../docs/verification.md)
- [Example configuration](../examples/values-all-engines.yaml)
- [Secure example](../examples/values-all-engines-secure.yaml)

This page is a dated documentation projection. No live readback or tests performed for this documentation change.
