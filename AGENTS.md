# LeadMagic OpenAI package

This repository owns the public plugin listing, assets, packaging scripts, and bundled LeadMagic Tables skill. Keep service code, customer records, credentials, and internal notes out of public files.

Keep `mcp.json` pointed at the hosted OAuth service using URL-only connection metadata. Set submission authentication in the OpenAI portal. Use the [public client setup](https://leadmagic.io/docs/mcp/setup) for customer-facing instructions.

Run `npm run validate` before release. The [build guide](README.md#build) covers optional tool catalog validation and creating the upload ZIP outside the checkout.
