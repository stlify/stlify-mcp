# Stlify AI — 3D Printing MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/stlify-ai-3d-printing-mcp-f793fb4a/badge.svg)](https://www.tensorblock.co/mcp/servers/stlify-ai-3d-printing-mcp-f793fb4a)

[![Stlify AI MCP connector](https://glama.ai/mcp/connectors/ai.stlify/stlify/badges/score.svg)](https://glama.ai/mcp/connectors/ai.stlify/stlify)

Turn a single photo or text description into a **watertight, 3D-printable STL, OBJ, or GLB model** directly inside **Claude** or **ChatGPT** using the official hosted Stlify AI [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server.

- **Remote MCP Endpoint:** `https://stlify.ai/api/mcp` (Streamable HTTP, OAuth 2.1 + PKCE, RFC 8707)
- **Official MCP Registry ID:** `ai.stlify/stlify`
- **Setup Guide & Docs:** [stlify.ai/3d-printing-mcp](https://stlify.ai/3d-printing-mcp?utm_source=github&utm_medium=referral&utm_campaign=stlify_mcp)
- **Glama Connector Listing:** [glama.ai/mcp/connectors/ai.stlify/stlify](https://glama.ai/mcp/connectors/ai.stlify/stlify)

> This repository holds documentation, server metadata, and setup examples for the hosted remote MCP server at `https://stlify.ai/api/mcp`. There is no local server to install or run.

---

## Connect in under a minute

### Claude (Web & Desktop)

1. Open **Customize → Connectors** in Claude.
2. Click **Add** → **Add custom connector**.
3. Name it **Stlify** and enter the remote server URL:
   ```text
   https://stlify.ai/api/mcp
   ```
4. Sign in to Stlify AI via OAuth, review the permissions (`account:read`, `models:read`, `models:create`), and click **Connect**.

### ChatGPT

1. Open **Settings → Apps & Connectors → Advanced settings** and enable **Developer mode**.
2. Return to **Apps & Connectors** and click **Create**.
3. Name it **Stlify**, keep **OAuth** sign-in selected, and paste:
   ```text
   https://stlify.ai/api/mcp
   ```
4. Sign in to Stlify AI and click **Connect**. Photos you attach in chat are passed directly to Stlify.

---

## Available MCP Tools

| Tool | Description | Credits |
|---|---|---|
| `create_3d_model` | Creates a 3D-printable model from one photo or a text prompt. Always returns the price first and waits for your confirmation before starting. | 10 credits (extras add more) |
| `get_model_status` | Checks build progress and returns the model page with interactive 3D preview, millimetre height sizing, and STL, OBJ, and GLB downloads. | Free |
| `get_upload_link` | Generates a 10-minute private upload link for sending a photo from chat to your Stlify account. | Free |
| `list_models` | Lists your recent models with direct download links. | Free |
| `get_account` | Returns your current credit balance and today's assistant spending. | Free |
| `get_prices` | Returns current credit costs for standard models, HD/Ultra detail, and colour exports. | Free |
| `search_free_stl` | Searches Stlify's free, print-ready STL library (pets, ornaments, home items). | Free |

---

## Example Prompts

- *"Make a 3D printable model of my dog from this photo. How much will it cost?"*
- *"Use Stlify to make an STL of a small chess knight on a round base."*
- *"Turn this product photo into a 3D model with colour, then give me the download link."*
- *"Find me a free Santa STL I can print as a tree ornament."*
- *"How many Stlify credits do I have left, and what are my latest models?"*

---

## Safety & Pricing Safeguards

- **Price confirmation before every build:** Calling `create_3d_model` reports the exact credit cost first. Nothing starts and no credits are spent until you confirm in chat.
- **No billing access:** There is no payment tool on the MCP server. Credits are managed on [stlify.ai/pricing](https://stlify.ai/pricing?utm_source=github&utm_medium=referral&utm_campaign=stlify_mcp), and assistants never see your card.
- **Fixed daily limit:** Assistants can spend at most **100 credits/day** (10 standard models) and make at most **40 calls/minute**.
- **Automatic refunds on failure:** If a model fails to generate, its credits are returned automatically.
- **Transparent AI output:** Every generated model is created by AI from one photo or description; the back and hidden sides are estimated, so preview the mesh before slicing.
- **Pricing:** First custom model **US$1.99** (10 credits), one-time credit packs from **US$5.49** (30 credits), no subscription on web, no free custom model; standard models cost 10 credits (HD +4, Ultra +6, colour +10, up to 4 photos +3; multi-colour 3MF export +3).

---

## Free Browser Tools & Resources

You can also use Stlify's free 3D-printing browser tools with no account required:

- **Online STL Viewer** (watertight & wall-thickness checks): [stlify.ai/stl-viewer](https://stlify.ai/stl-viewer?utm_source=github&utm_medium=referral&utm_campaign=stlify_mcp)
- **Browser STL Editor** (resize in mm, add round base, hanging loop, or text): [stlify.ai/stl-editor](https://stlify.ai/stl-editor?utm_source=github&utm_medium=referral&utm_campaign=stlify_mcp)
- **STL Splitter / Slicer** (split large models into parts with connector pins): [stlify.ai/stl-slicer](https://stlify.ai/stl-slicer?utm_source=github&utm_medium=referral&utm_campaign=stlify_mcp)
- **Free Lithophane Maker** (flat or curved 120° photo lithophanes): [stlify.ai/lithophane-maker](https://stlify.ai/lithophane-maker?utm_source=github&utm_medium=referral&utm_campaign=stlify_mcp)
- **Free STL Library** (18 ready-to-print files): [stlify.ai/free-stl](https://stlify.ai/free-stl?utm_source=github&utm_medium=referral&utm_campaign=stlify_mcp) · [stlify/free-stl-models](https://github.com/stlify/free-stl-models)
- **Photo to 3D Studio**: [stlify.ai/create](https://stlify.ai/create?utm_source=github&utm_medium=referral&utm_campaign=stlify_mcp)

---

## Support

- Documentation: [stlify.ai/3d-printing-mcp](https://stlify.ai/3d-printing-mcp)
- Email: support@stlify.ai
- Status & Metadata: `https://stlify.ai/.well-known/oauth-protected-resource/api/mcp`

## Print Scale & Multi-Color AMS Reference

See [`docs/bambu-ams-and-scale-guide.md`](docs/bambu-ams-and-scale-guide.md) for practical car/pet print scales (`1:64`, `1:43`, `80–120 mm` figurines), Bambu Studio / OrcaSlicer Colour OBJ vertex-color merge settings, and free browser STL inspection tools.

See [`docs/stl-prep-and-slicer-reference.md`](docs/stl-prep-and-slicer-reference.md) for binary STL byte math, GLB-to-STL unit scaling, OrcaSlicer miniature settings, organic tree supports, and backlit lithophane parameters.

- [2026 3D Printing Workflows, Resin Hollowing & Bambu AMS Reference](docs/2026-3d-printing-workflows-and-tools.md)
