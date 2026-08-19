# VoidWare v2 Complete + Discord Webhooker

Full-featured Roblox UI script (WindUI) with advanced movement tools, visuals, legacy systems, and a complete **Discord Webhooker** tab.

## Features
- Air Strafe, Pixel Surf, Virtual Strafe, Easy Bounce, Auto Trimp, Downed Dash, Easy Hop, Edge Boost
- Walk/Jump/Sprint modifiers, Full Bright, FOV lock, Player ESP, RGB Mode, Emote Swap
- Legacy speed/jump/noclip systems
- Config save/load
- **Discord Webhooker Tab**:
  - Textbox for Webhook URL (placeholder: "Put In Your Discord Webhook Url")
  - **Apply Discord Webhook** button
  - **Test** button
  - Detection System that logs feature toggles to Discord as embeds
  - "View General Chat Using Websocket/Webhook Url" section with message sending + local history (webhooks are outbound-only by design)

## Usage
1. Execute the script in a supported executor that supports `HttpGet`, `request`/`syn.request`, and file functions.
2. Press **T** or click the neon floating button to open the UI.
3. Go to the **Discord Webhooker** tab.
4. Paste your Discord Webhook URL into the textbox and click **Apply Discord Webhook**.
5. Click **Test** to verify.
6. Toggle **Enable Feature Detection Logging** so that feature toggles are posted to Discord.

## Notes on Chat Viewing
Discord Webhooks only support sending messages (outbound). True live viewing of a Discord #general channel requires a proper Discord Bot with Gateway WebSocket + Bot Token. That is intentionally not implemented here for security and ToS reasons. The section provides outbound messaging + local history of what you sent + detection logs.

## Repository
https://github.com/ideBob/VoidWare-Webhooker

The full production script is provided in the conversation / as `VoidWare_v2_Complete.lua`.
