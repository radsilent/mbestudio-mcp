# MBEstudio MCP server

Hosted Model Context Protocol server for [MBEstudio](https://vectorstreamsystems.com/agents), by Vector Stream Systems LLC.

MBEstudio models systems in SysML v2 text. The text is the single source of truth; geometry, requirement verdicts and simulations are derived from it. This server gives an AI agent the same engineering checks the studio runs.

Registry name: `com.vectorstreamsystems/mbestudio`

## Connect

Endpoint (streamable HTTP):

```
https://studio.vectorstreamsystems.com/mcp
```

Claude Code:

```bash
claude mcp add --transport http mbestudio https://studio.vectorstreamsystems.com/mcp
```

Cursor, VS Code or any MCP client:

```json
{
  "mcpServers": {
    "mbestudio": { "url": "https://studio.vectorstreamsystems.com/mcp" }
  }
}
```

Listing the tools needs no key. Running them signs you in to an MBEstudio account through the client's OAuth flow.

## Tools

| Area | Tools |
|---|---|
| Check a model | `validate`, `outline`, `evaluate`, `query` |
| Review | `trace_gaps`, `requirement_quality` |
| Change a model | `edit` |
| Simulate and trade | `simulate`, `physics`, `trade` |
| CAD and model exchange | `import`, `export`, `fit_mesh` |
| Ontology | `ontology_discover`, `ontology_sync` |
| Examples and scenarios | `examples`, `odd_catalog`, `odd_prepare` |
| Data pipelines | `pipeline_status`, `pipeline_create`, `pipeline_upload_url`, `pipeline_add_source`, `pipeline_new_version`, `pipeline_review`, `pipeline_lineage` |

The usual loop: get a model (`examples`, or your own text), `validate` and fix every error, then `evaluate` for requirement verdicts and margins, `query` one part, and change the model with `edit`, which patches the text in place and refuses a change that would add an error. For a review, start read only with `trace_gaps` and `requirement_quality`.

## Pricing

A free account includes 25 tool calls a day. Unlimited tool calls come with MBEstudio for your AI tool, $9 a month per engineer: [vectorstreamsystems.com/pricing](https://vectorstreamsystems.com/pricing).

## This repository

The server is hosted; this repository holds its documentation and the [`server.json`](server.json) published to the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.vectorstreamsystems/mbestudio). Issues and questions are welcome here.

Agent skills for systems engineering work: [radsilent/mbestudio-skills](https://github.com/radsilent/mbestudio-skills).

## Licence

The documentation and metadata in this repository are under the [MIT License](LICENSE). The hosted service is covered by the [terms](https://vectorstreamsystems.com/terms).
