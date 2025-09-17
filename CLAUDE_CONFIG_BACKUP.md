# Claude Code MCP Configuration Backup

## Current MCP Server Configuration

Generated on: September 16, 2025

### perplexity-mcp Installation Command
```bash
claude mcp add-json --scope user perplexity-mcp '{
  "env":{
    "PERPLEXITY_API_KEY":"[your-api-key]",
    "PERPLEXITY_MODEL":"sonar"
  },
  "command":"uvx",
  "args":["perplexity-mcp"]
}'
```

### Complete MCP Server List (as of installation)
```
desktop-commander: npx @wonderwhy-er/desktop-commander@latest - ✓ Connected
cf-docs: npx mcp-remote https://docs.mcp.cloudflare.com/sse - ✓ Connected
cf-workers-bindings: npx mcp-remote https://bindings.mcp.cloudflare.com/sse - ✓ Connected
cf-observability: npx mcp-remote https://observability.mcp.cloudflare.com/sse - ✓ Connected
cf-radar: npx mcp-remote https://radar.mcp.cloudflare.com/sse - ✓ Connected
cf-ai-gateway: npx mcp-remote https://ai-gateway.mcp.cloudflare.com/sse - ✓ Connected
cloudflare-browser: https://browser.mcp.cloudflare.com/sse (SSE) - ⚠ Needs authentication
cloudflare-autorag: https://autorag.mcp.cloudflare.com/sse (SSE) - ⚠ Needs authentication
cloudflare-dns-analytics: https://dns-analytics.mcp.cloudflare.com/sse (SSE) - ⚠ Needs authentication
holetruth-time-local: /Users/jth/Projects/MCP/MCP_Servers/src/time/venv/bin/python -m mcp_server_time --local-timezone America/Chicago - ✓ Connected
filesystem: npx -y @modelcontextprotocol/server-filesystem /Users/jth /Users/jth/Desktop /Users/jth/Documents /Users/jth/Downloads /Users/jth/Projects - ✓ Connected
perplexity-mcp: uvx perplexity-mcp - ✓ Connected
```

## Reinstallation Instructions

If you need to reinstall the perplexity-mcp server on a new system or after a reset:

### Prerequisites
1. Ensure UV package manager is installed:
   ```bash
   brew install uv  # macOS
   ```

2. Verify Claude Code is installed and functional

### Installation Command
```bash
claude mcp add-json --scope user perplexity-mcp '{
  "env":{
    "PERPLEXITY_API_KEY":"[your-api-key]",
    "PERPLEXITY_MODEL":"sonar"
  },
  "command":"uvx",
  "args":["perplexity-mcp"]
}'
```

### Verification
```bash
claude mcp list
```

Look for:
```
perplexity-mcp: uvx perplexity-mcp - ✓ Connected
```

## Alternative Model Configurations

### For Deep Research (High-Quality Searches)
```bash
claude mcp remove perplexity-mcp
claude mcp add-json --scope user perplexity-mcp '{
  "env":{
    "PERPLEXITY_API_KEY":"[your-api-key]",
    "PERPLEXITY_MODEL":"sonar-deep-research"
  },
  "command":"uvx",
  "args":["perplexity-mcp"]
}'
```

### For Reasoning Tasks
```bash
claude mcp remove perplexity-mcp
claude mcp add-json --scope user perplexity-mcp '{
  "env":{
    "PERPLEXITY_API_KEY":"[your-api-key]",
    "PERPLEXITY_MODEL":"sonar-reasoning"
  },
  "command":"uvx",
  "args":["perplexity-mcp"]
}'
```

## Security Notes

- API Key is stored in Claude Code's user configuration
- Key is only accessible to local MCP servers
- No external sharing or transmission
- Environment variable isolation

## Troubleshooting

### If installation fails:
1. Check UV installation: `which uv`
2. Update UV: `brew upgrade uv`
3. Retry installation command
4. Check Claude Code status: `claude mcp list`

### If server shows disconnected:
1. Verify API key is valid
2. Check Perplexity API status
3. Restart Claude Code: `claude restart`

This configuration ensures the Perplexity search capability is always available in your Claude Code environment.