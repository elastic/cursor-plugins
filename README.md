# Elastic Cursor Plugins

[Cursor](https://cursor.com) plugins from Elastic.

> [!NOTE]
> **Technical Preview**
>
> These skills and tooling are in early release and under active development. Expect changes as skills are codified with robust
> evaluations and as the model landscape evolves. Check back frequently for updates.

## Plugin

### elastic

Elastic skills and MCP servers — Elasticsearch, Kibana, Observability, Security, Cloud, ES|QL, OpenTelemetry, documentation, and Serverless access.

**MCP servers:**

The plugin ships an `.mcp.json` that registers two remote MCP servers:

- **`elastic-docs`** (`https://www.elastic.co/docs/_mcp/`) — Public [Elastic Docs MCP server](https://www.elastic.co/docs/get-started/machine-readable-docs#docs-mcp-server) for semantic search and retrieval across published Elastic documentation. Requires no Elastic account.
- **`elastic`** (`https://mcp.elastic.co/mcp`) — Elastic Global MCP Service for working with Elastic Cloud and the Serverless projects you can access. Requires OAuth 2.1 sign-in from **Customize** in Grok Build / Cursor (or `/mcp` in `cursor-agent`). The connection acts with your Elastic Cloud roles, so its tools can create, modify, and delete resources you have permission to change. `.mcp.json` stores only the endpoint URL and Cursor's public OAuth Client ID Metadata Document URL, never credentials.

**Skills:**

| Namespace | Description |
| --- | --- |
| `cloud` | Elastic Cloud — project setup, access management, network security, and Serverless project lifecycle |
| `elasticsearch` | Elasticsearch — ES\|QL queries, data ingestion, security (authn, authz, audit), and troubleshooting |
| `kibana` | Kibana — dashboards, alerting rules, connectors, Vega visualizations, Agent Builder, streams, and audit logging |
| `observability` | Elastic Observability — OpenTelemetry instrumentation and migration (.NET, Java, Python), LLM observability, log search, SLOs, and service health |
| `security` | Elastic Security — alert triage, case management, detection rule management, and sample data generation |
