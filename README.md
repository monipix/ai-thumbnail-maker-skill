# Monipix: YouTube Thumbnail (`monipix-thumbnail-maker`)

Create 16:9 widescreen and 9:16 vertical video thumbnails across 6 Monipix models with creator presets and bold title layouts.

Powered by **Monipix** Remote MCP (`https://thumbnail-maker.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-thumbnail-maker-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-thumbnail-maker-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-thumbnail-maker": {
      "url": "https://thumbnail-maker.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Quote 2 tech YouTube thumbnails for an OLED monitor review with headline 'WORTH IT?' using GPT Image 2`
- `Create a 16:9 gaming thumbnail on Seedream 5.5 with neon cyan lighting and bold text 'LEVEL 99'`
- `Open Monipix: YouTube Thumbnail Studio to browse all 6 models, niche presets, and my credits`

## Links
- Product page: https://monipix.com/tools/text-to-image
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
