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
claude mcp add --transport http --scope user mbestudio https://studio.vectorstreamsystems.com/mcp
```

Then run `/mcp` in Claude Code and sign in to `mbestudio`.

Codex:

```bash
codex mcp add mbestudio --url https://studio.vectorstreamsystems.com/mcp
codex mcp login mbestudio
```

VS Code (GitHub Copilot):

```bash
code --add-mcp '{"name":"mbestudio","type":"http","url":"https://studio.vectorstreamsystems.com/mcp"}'
```

Cursor and other clients that read an `mcpServers` file:

```json
{
  "mcpServers": {
    "mbestudio": { "url": "https://studio.vectorstreamsystems.com/mcp" }
  }
}
```

Listing the tools needs no key. Running them needs an MBEstudio account on a paid plan; you sign in through the client's OAuth flow. Setup for every client, including ChatGPT and Claude Desktop: [vectorstreamsystems.com/agents](https://vectorstreamsystems.com/agents).

## Tools

| Tool | What it does |
|---|---|
| `validate` | Checks SysML v2 or KerML text: syntax, names, types and units. Call it after every change. |
| `outline`, `query` | The declarations as a tree; one element with its size, position, values, ports and requirements. |
| `evaluate` | Every requirement's verdict (satisfied, violated or indeterminate) with its value, limit and margin, plus budget, interface, safety and layout findings. |
| `trace_gaps` | Requirements nothing satisfies, missing checks and verification cases. Read only. |
| `requirement_quality` | Each requirement statement against rules from the INCOSE Guide to Writing Requirements, without a language model. Read only. |
| `edit` | Structured edits patched into the text in place. |
| `simulate` | The model's state machines over time, with verdicts over the run. |
| `physics` | Joint loads under each load case, checked against stated capacities. |
| `trade` | Declared trade studies: every point, the Pareto front and the selected alternative. |
| `import` | QIF 3.0, STEP AP242 and Modelica into the model. |
| `export` | Scene JSON, STL, QIF, STEP AP242, OpenUSD, Modelica, Cameo XMI, or the whole technical data package as a zip. |
| `fit_mesh` | STL, OBJ, glTF or STEP bodies turned into MBEstudio geometry. |
| `ontology_discover`, `ontology_sync` | ReqIF, Cameo, astah or OMG XMI, STEP, FMU, Excel, CSV, JSON, MATLAB scripts and KiCad netlists read with no hand mapping; object types kept in step with datasets. |
| `examples` | The example models in full, as a starting point. |
| `odd_catalog`, `odd_prepare` | Scenario manifests, and geometry and sensors exported for an external simulator. |
| `pipeline_*` | Seven tools that run a data pipeline in your open studio tab: `pipeline_create`, `pipeline_status`, `pipeline_upload_url`, `pipeline_add_source`, `pipeline_new_version`, `pipeline_review`, `pipeline_lineage`. |

The server keeps no model state: pass the whole current text on every call, and after an `edit` use the text it returned. The `pipeline_*` tools are the exception; they act on your open studio tab.

The usual loop: get a model (`examples`, or your own text), `validate` and fix every error, then `evaluate` for requirement verdicts and margins, `query` one part, and change the model with `edit`, which patches the text in place and refuses a change that would add an error unless `force` is true. For a review, start read only with `trace_gaps` and `requirement_quality`.

## Pricing

Tool calls need a paid plan. Unlimited tool calls come with MBEstudio for your AI tool, $9 a month per engineer, subscribed with the same email as your MBEstudio account: [vectorstreamsystems.com/pricing](https://vectorstreamsystems.com/pricing).

## This repository

The server is hosted; this repository holds its documentation and the [`server.json`](server.json) published to the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.vectorstreamsystems/mbestudio). Issues and questions are welcome here.

Agent skills for systems engineering work: [radsilent/mbestudio-skills](https://github.com/radsilent/mbestudio-skills).

## Licence

The documentation and metadata in this repository are under the [MIT License](LICENSE). The hosted service is covered by the [terms](https://vectorstreamsystems.com/terms).
