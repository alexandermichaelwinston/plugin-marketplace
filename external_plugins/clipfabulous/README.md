# ClipFabulous plugin for Grok Build

Connect Grok Build to [ClipFabulous](https://clipfabulous.com) to create viral
images, cinematic clips, and short-form creative with AI production tools,
transparent credits, and fast export.

## Installation

In Grok Build, open `/plugin`, search for **ClipFabulous**, and install.

On first connection, Grok opens ClipFabulous sign-in in the browser. Authorize
with the ClipFabulous account whose creations and credits you want Grok to use.
No API key is needed and nothing should be pasted into chat.

## What you get

- **MCP server** `clipfabulous` at `https://clipfabulous.com/mcp` (Streamable HTTP, OAuth 2.1).
- **Skill** `clipfabulous`: quote credit costs before generation, wait for explicit
  approval, confirm edit rights, and poll video jobs without inventing results.

### Tools

Public connector listings currently document these tools. Live schemas from the
MCP connection are the source of truth.

| Area | Tools |
|---|---|
| Account | `get_profile`, `check_credit_balance`, `get_connector_capabilities` |
| Images | `list_image_models`, `generate_image`, `edit_saved_image` |
| Video | `list_video_models`, `generate_video`, `get_video_status` |
| Library | `list_creations`, `get_creation_download` |
| Character swap / uploads | `list_character_swap_assets`, `begin_character_asset_upload`, `resume_character_asset_upload`, `finalize_character_asset_upload`, `get_character_asset`, `get_character_swap_status` |
| Property references | `get_roofcast_context`, `get_drafting_sample` |

Image generation and edits produce JPEGs. Managed video generation is silent
text-to-video; photo animation and motion cards stay in the ClipFabulous web
studio. Generation, edits, and video jobs consume ClipFabulous credits after
the user approves a quote. Grok usage and ClipFabulous credits are separate.

## Example prompts

- "Check my ClipFabulous credit balance."
- "Make a square product thumbnail for Texas Merch and quote the credit cost first."
- "Edit my saved ClipFabulous image to a neon night background."
- "Generate a silent vertical promo clip of a runway reveal and tell me when it is ready."
- "Download my latest completed ClipFabulous creation."

## Authentication and network

The plugin connects to `https://clipfabulous.com/mcp`. Authentication is OAuth 2.1
authorization code with PKCE (`S256`) and dynamic client registration; Grok
handles the flow.

Network endpoints:

- `https://clipfabulous.com/mcp`: hosted MCP (Streamable HTTP)
- `https://clipfabulous.com/oauth/authorize`, `/oauth/token`, `/oauth/register`: OAuth 2.1 + DCR
- `https://clipfabulous.com/.well-known/oauth-authorization-server`, `/.well-known/oauth-protected-resource`: discovery metadata
- Temporary media and upload URLs returned by tools: transfer only user-requested creations

Advertised scopes: `creations:read`, `images:generate`, `videos:generate`, `assets:write`.

Credentials: a ClipFabulous account. The MCP server exchanges the grant for
ClipFabulous OAuth tokens and sends them as `Authorization: Bearer` on `/mcp`.
The plugin stores no API key and requests no filesystem or shell access. Tools
act only on data the signed-in user can already see in ClipFabulous.

## Support and policies

- [Support](https://clipfabulous.com/support/)
- [Privacy policy](https://clipfabulous.com/privacy/)
- [Terms of service](https://clipfabulous.com/terms/)

## License

MIT for the files in this plugin. Use of the hosted MCP server is governed by the
[ClipFabulous terms](https://clipfabulous.com/terms/) and
[privacy policy](https://clipfabulous.com/privacy/). The MIT license does not
cover the hosted ClipFabulous service, generated media, logos, or trademarks.
