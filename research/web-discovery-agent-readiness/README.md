# Web discovery and agent-ready engineering

Research initiative started on 2026-12-07.

## Motivation

Software documentation and observability must account for a third consumer: AI agents, alongside humans and conventional API clients.

This research has two complementary tracks:
- Discovery: how public technical projects are discovered, crawled, indexed, retrieved and cited by search and AI systems.
- Agent readiness: how versioned procedural knowledge, documentation and structured tool interfaces can help compatible agents understand, configure and validate software safely.

## Method

Evidence before intervention. Establish a baseline, distinguish technical accessibility from indexation and ranking, record source, time and coverage, and compare measured outcomes before and after explicitly authorized changes. Treat crawler User-Agent strings as declarations, not authenticated identity. Preserve security boundaries and avoid manufactured engagement.

For agent readiness, evaluate portable procedures (Agent Skills), documentation conventions, and MCP tool contracts in isolated environments with repeatable acceptance tests. Publishing instructions does not imply universal agent discovery, adoption or execution.

## Current scope

A local observatory has been established for initial measurements across selected portfolio projects. The research is ongoing; no claim of improved ranking or universal agent interoperability has been demonstrated. Operational evidence, credentials and internal infrastructure details are intentionally excluded from this public note.

## Primary references

- [Robots Exclusion Protocol (RFC 9309)](https://www.rfc-editor.org/rfc/rfc9309)
- [OpenAI crawlers](https://developers.openai.com/api/docs/bots)
- [Google Search Console API](https://developers.google.com/webmaster-tools)
- [Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/)
- [Agent Skills specification](https://agentskills.io/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

Related engineering: [Attention Router](https://github.com/escossio/attention-router), [RouteBrain](https://github.com/escossio/routebrain), [TCP Brain](https://github.com/escossio/tcp-brain), and [Observabilidade](https://github.com/escossio/observabilidade).

## Field reports and incident knowledge

- [Google Search Console: service account email not found (2026-12-08)](incidents/2026-12-08-search-console-service-account-email-not-found.md) — three unsuccessful attempts, approximately 11 hours apart from initial account observation; service-account failure unresolved, read-only OAuth Personal mode workaround validated, with reproduction steps and limitations (English / português).

- [robots.txt: origin update hidden by an edge cache (2026-12-08)](incidents/2026-12-08-robots-origin-edge-cache.md) — reproduced cache discrepancy, targeted invalidation, confirmed normal-URL delivery and policy preservation (English / português).
- [CodeQL passed, but the PR was still blocked (2026-12-08)](incidents/2026-12-08-codeql-required-check-event.md) — inactive workflow restored, manual-event limitation identified, required PR checks validated and normal merge completed (English / português).
