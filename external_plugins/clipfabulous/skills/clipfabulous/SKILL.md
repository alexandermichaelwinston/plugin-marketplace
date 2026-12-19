---
name: clipfabulous
description: >-
  Create and edit ClipFabulous images, generate silent short videos, check
  credits, and retrieve saved creations through the ClipFabulous MCP server.
  Use whenever ClipFabulous, clipfabulous.com, a ClipFabulous creation, or a
  request to make a ClipFabulous image, clip, or short-form creative comes up.
---

# ClipFabulous

ClipFabulous creates viral images, cinematic clips, and short-form creative.
The `clipfabulous` MCP server acts as the signed-in ClipFabulous user. Use it
for that user's credits, models, generations, edits, and saved creations.

## Before you act

1. **Resolve the connection first.** Call `get_profile` and
   `check_credit_balance` when identity or remaining credits matter. If
   authentication is required, ask the user to connect ClipFabulous through
   the host OAuth flow. Never ask them to paste a password, API key, or token.
2. **Read live capabilities.** Call `get_connector_capabilities` and the
   matching `list_image_models` or `list_video_models` tool before choosing
   settings. Prefer the current tool schemas over remembered parameter names.
3. **Quote before spending credits.** For `generate_image`, `edit_saved_image`,
   and `generate_video`, request a quote first (`confirm_cost=false` when that
   field is in the schema). Show the quoted credit cost and wait for the
   user's explicit approval before repeating the same settings with
   `confirm_cost=true`.
4. **Confirm rights for edits and uploads.** `edit_saved_image` needs a
   `source_id` from `list_creations` and the user's permission to edit that
   image. Source uploads need `assets:write` consent and a file-capable
   transfer to the returned upload URL; never put raw media bytes in chat.
5. **Do not invent results.** Keep returned job IDs. Poll `get_video_status`
   or `get_character_swap_status` no more often than every 10 seconds until a
   terminal state. Use `get_creation_download` for a completed owned creation.

## Choosing a tool

| You want to | Use |
|---|---|
| See who is connected | `get_profile` |
| Check remaining credits | `check_credit_balance` |
| Learn connector limits | `get_connector_capabilities` |
| Compare image options and prices | `list_image_models` |
| Create a JPEG from text | `generate_image` after a quote and approval |
| Edit a saved JPEG | `list_creations`, then `edit_saved_image` after quote, approval, and edit permission |
| Check whether text-to-video is available | `list_video_models` |
| Create a silent clip from text | `generate_video` after a quote and approval, then `get_video_status` |
| Find or reopen saved work | `list_creations`, `get_creation_download` |
| Character-swap source media | `list_character_swap_assets` and the begin/resume/finalize upload tools |
| Property reference imagery | `get_roofcast_context`, `get_drafting_sample` |

Managed `generate_video` is silent text-to-video. It does not animate uploaded
photos, add music, edit existing footage, or post to social networks. Photo
motion cards and image animation stay in the ClipFabulous web studio.

If a requested action is missing from the live tool list, say so plainly and
point the user to [ClipFabulous](https://clipfabulous.com) rather than guessing
another tool.

## Credits and failures

ClipFabulous credits are separate from Grok usage. If a model is unavailable
for the account, explain that limitation. Report generation failures from the
tool result; do not claim a download URL or completed file that the server did
not return.
