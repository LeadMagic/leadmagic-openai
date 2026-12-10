# LeadMagic OpenAI package

This repository owns the public plugin listing, assets, packaging scripts, and bundled LeadMagic Tables skill. Keep service code, customer records, credentials, and internal notes out of public files.

Keep `mcp.json` pointed at the hosted OAuth service. Preserve the regular ChatGPT public OAuth client, Clerk endpoints and both base scopes. Verify the saved authentication settings on the same plugin in the OpenAI portal after uploading an update. Use the [public client setup](https://leadmagic.io/docs/mcp/setup) for customer-facing instructions.

Use the Node 24.x range declared in `package.json` and install dependencies with `npm ci`. Run `npm run validate` for typechecking, package boundary tests and plugin metadata validation. The plugin version in `plugin.json` must match `package.json`. The build guide covers optional tool catalog validation and writing the upload ZIP outside the checkout. [Build guide](README.md#build)

The Official MCP Registry listing in `server.json` has its own version. Validate registry changes with `mcp-publisher validate server.json`. [Registry instructions](README.md#official-mcp-registry)
