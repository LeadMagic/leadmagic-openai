# LeadMagic for ChatGPT

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-leadmagic-leadmagic-openai-087f3246/badge.svg)](https://www.tensorblock.co/mcp/servers/github-leadmagic-leadmagic-openai-087f3246)

The public LeadMagic package for ChatGPT and Codex, published by **LeadMagic Corporation**. It contains directory metadata, the hosted MCP connection at `https://mcp.leadmagic.io/mcp`, declared listing images, and the LeadMagic Tables skill.

LeadMagic supports B2B account research, contact enrichment, table inspection and scoped cleanup, and connected CRM inspection. Available tools depend on the connected workspace's permissions. Paid table runs require a scope and credit quote followed by human approval. Outbound CRM and sequencer delivery is handled in the LeadMagic app.

## Connect your account

In ChatGPT, install LeadMagic from the plugin directory and sign in with LeadMagic, and choose the workspace you want to use. In Codex, add the hosted MCP server and authenticate from your client. After connecting, ask for your LeadMagic credit balance to verify access without using credits. [ChatGPT setup](https://leadmagic.io/docs/mcp/setup#chatgpt) · [Codex setup](https://leadmagic.io/docs/mcp/setup#codex-openai)

## Build

Requires Node.js 24.18 or newer in the 24.x line and `zip`. Authored tooling uses TypeScript with Node's native type stripping; validation also runs the strict TypeScript compiler and package boundary tests.

```sh
npm ci
npm run validate
npm run package -- --out=/tmp/leadmagic-openai-plugin.zip
```

The validator requires the public author name and developer name to be exactly **LeadMagic Corporation**. It checks the stable plugin identity, listing limits, review tool names, and one hosted HTTPS MCP with the regular ChatGPT public OAuth client, LeadMagic’s Clerk endpoints, and the required `mcp_all` and `user:org:read` base scopes. It rejects embedded credentials and custom headers. It rejects app references, lifecycle hooks, unsafe paths, symlinked package files, and obsolete paid-run instructions. This package uses noninterlaced PNG images, decoded with pinned `pngjs` after checking file size and dimensions. Declared screenshots must be distinct PNG assets, one per starter prompt, each 706 pixels wide and 400–860 pixels tall, at most 5 MiB.

The upload ZIP contains only the plugin manifest, MCP connection metadata, declared images, and the Tables skill. Packaging creates a fresh archive, so previous ZIP contents cannot survive. Registry metadata, build tools, repository files, and undeclared assets are excluded. Write the ZIP outside this repository. Upload an update to the existing plugin and verify the saved OAuth client and both base scopes under **MCPs**. Before publication, confirm that connecting from ChatGPT offers workspace selection and that the free credit balance check succeeds.

To check review tool names against a saved MCP `tools/list` response or catalog:

```sh
npm run validate -- --tools=/absolute/path/tools-list.json
```

A local catalog verifies tool names only. It is not a fresh authenticated production scan.

## Directory package references

[OpenAI submission guide](https://developers.openai.com/apps-sdk/deploy/submission) · [Submission errors](https://developers.openai.com/apps-sdk/deploy/submission-errors) · [Plugin guidelines](https://developers.openai.com/apps-sdk/plugin-guidelines).

## Official MCP Registry

`server.json` publishes LeadMagic's hosted MCP endpoint to the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=leadmagic). It uses the `io.leadmagic` domain namespace and a Streamable HTTP connection; clients authenticate through the service's OAuth flow. This repository contains public connection and listing metadata only, not the hosted server implementation.

Validate the listing before publishing with `mcp-publisher validate server.json`.

## Help

[MCP troubleshooting](https://leadmagic.io/docs/mcp/troubleshooting) · [LeadMagic Support](https://leadmagic.io/docs/v1/support) · [Privacy](https://leadmagic.io/legal/privacy) · [Terms](https://leadmagic.io/legal/terms)
