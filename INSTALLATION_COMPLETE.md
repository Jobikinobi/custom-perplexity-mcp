# Perplexity MCP Server Installation Complete

## ✅ Successfully Installed: jsonallen/perplexity-mcp

**Installation Date:** September 16, 2025  
**Server Status:** ✓ Connected  
**Community Rating:** ⭐ 251 stars (most popular Perplexity MCP server)

## Installation Details

### Chosen Implementation
- **Repository:** [jsonallen/perplexity-mcp](https://github.com/jsonallen/perplexity-mcp)
- **Language:** Python (91%)
- **Installation Method:** uvx (UV package manager)
- **Scope:** User-wide (available in all Claude Code sessions)

### Configuration Applied
```json
{
  "env": {
    "PERPLEXITY_API_KEY": "[your-api-key]",
    "PERPLEXITY_MODEL": "sonar"
  },
  "command": "uvx",
  "args": ["perplexity-mcp"]
}
```

### Available Search Tool (PAID - USE EXPLICIT TRIGGERS ONLY)
- **Tool Name:** `perplexity_search_web`
- **Cost Control:** Requires explicit user triggers to invoke
- **Parameters:**
  - `query` (required): The search query
  - `recency` (optional): Time filter - "day", "week", "month", "year"

## Custom Search Levels Implementation

### Quick Search (Low)
```
Tool: perplexity_search_web
Parameters:
- query: [your search query]
- recency: "day"
Model: sonar (lightweight, fast)
```

### Standard Search (Medium)
```
Tool: perplexity_search_web
Parameters:
- query: [your search query]  
- recency: "week"
Model: sonar (balanced)
```

### Deep Search (High)
```
Tool: perplexity_search_web
Parameters:
- query: [your search query]
- recency: "month"
Model: sonar (comprehensive)
```

## Usage Examples (EXPLICIT TRIGGERS REQUIRED)

### Trigger Keywords for Paid Search
To invoke Perplexity (paid), use these explicit triggers:
- **"-P"** flag: "-P search for AI safety developments"
- **"perplexity"** keyword: "Use perplexity to find today's news"
- **"search perplexity"**: "Search perplexity for MCP implementations"

### Examples with Triggers
- **Quick Search**: "-P find today's AI news" (uses recency: "day")
- **Standard Search**: "perplexity search for this week's Claude updates" (uses recency: "week")
- **Deep Search**: "Use perplexity to research MCP servers from past month" (uses recency: "month")

### Default Behavior (Free)
Without triggers, Claude uses free search tools:
- **"Find information about AI safety"** → Uses free web search
- **"What's new in Claude Code?"** → Uses free tools
- **"Research MCP servers"** → Uses free search methods

## Available Models

### Current Default: sonar
- Lightweight, cost-effective search model with grounding
- Best for: Quick factual queries and general web search
- Context: Real-time web information with citations

### Alternative Models (configurable)
- `sonar-reasoning`: Enhanced reasoning capabilities
- `sonar-deep-research`: Expert-level research model

## Next Steps Completed

✅ **Global Installation:** Server available in all Claude Code sessions  
✅ **API Key Configuration:** Securely configured with your Perplexity API key  
✅ **Health Check:** Server status verified as "Connected"  
✅ **Documentation:** Complete usage guide created

## Integration with Claude Code

The perplexity-mcp server is now available as a tool in every Claude Code session. You can:

1. **Direct Tool Calls:** Ask Claude to use `perplexity_search_web` 
2. **Natural Language:** Simply ask for web searches and Claude will use Perplexity automatically
3. **Time Filtering:** Specify recency requirements in your requests

## Verification

Server successfully installed and verified via `claude mcp list`:
```
perplexity-mcp: uvx perplexity-mcp - ✓ Connected
```

**Your custom Perplexity search system is now live and ready to use!**