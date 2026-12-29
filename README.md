# Ads by AdKit

Run your ad accounts from Claude. This plugin connects Claude to [AdKit](https://adkit.so) and adds four skills for the work you do most.

| Skill | What it does |
| --- | --- |
| `setup` | Connects your ad platforms and checks the connection |
| `launch` | Creates campaigns, ad sets and ads, and uploads media |
| `analyze` | Pulls campaign results and search terms |
| `spy` | Finds the ads your competitors run |

It works with Meta (Facebook and Instagram), Google, TikTok, LinkedIn, Reddit, Microsoft and X ads.

## Get started

1. Install the plugin and sign in to AdKit when Claude asks. You need an AdKit account.
2. Ask Claude to set up AdKit, then open the link it gives you to connect an ad account.
3. Ask for what you need, for example "Which Meta campaigns lost money last week?"

## What it connects to and sends

The plugin contains instructions and one remote MCP server, `https://mcp.adkit.so/api/mcp/core`. It runs no code on your computer and has no image or video generation: you upload your own media.

- Your requests go to AdKit, which calls the ad platforms you connected.
- Changes are saved as AdKit drafts unless you ask Claude to publish them. Publishing sends a change live and can start or change ad spend.
- Uploads, account connections and AdKit project settings change at once.
- In AdKit, an admin can limit an agent to read-only, or to drafts only.
- When something fails, Claude can send AdKit a short bug report, which may include the request that caused the problem.

See the [privacy policy](https://adkit.so/legal/privacy) and the [docs](https://adkit.so/docs). For help, write to contact@adkit.so.
