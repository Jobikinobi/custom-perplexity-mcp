# Perplexity Claude Code Integration Project

## Project Overview

This project aims to create a highly customized Perplexity API integration for Claude Code, enabling advanced search capabilities with configurable search depths (low, medium, deep) through simple commands like `search-p for x,y,z on low`.

## Research Findings: Existing Solutions

### Available MCP Servers (Recommended Path)

After research, **multiple excellent MCP servers already exist** that provide exactly the functionality we're seeking:

#### 1. **jsonallen/perplexity-mcp** (Python-based)
- **Installation**: `uvx perplexity-mcp`
- **Features**: Web search with optional recency filtering
- **Integration**: Works natively with Claude Code
- **Command**: `claude mcp add-json "perplexity-mcp" '{"env":{"PERPLEXITY_API_KEY":"[your-api-key]","PERPLEXITY_MODEL":"sonar"},"command":"uvx","args":["perplexity-mcp"]}'`

#### 2. **Alcova-AI/perplexity-mcp** (Go-based)
- **Installation**: Homebrew, Go, or pre-built binaries
- **Features**: Enhanced search and reasoning capabilities
- **Integration**: Works with Claude Code, Claude Desktop, and Cursor
- **Command**: `claude mcp add-json --scope user perplexity-mcp '{"type":"stdio","command":"perplexity-mcp","env":{"PERPLEXITY_API_KEY":"[your-api-key]"}}'`

#### 3. **Official Perplexity Ask MCP Server**
- **Installation**: Docker or NPX
- **Features**: Real-time web-wide research
- **Integration**: Native MCP support

### Perplexity API Models Available

Based on documentation analysis:

1. **sonar** - Lightweight, cost-effective search model with grounding
2. **sonar-reasoning** - Fast reasoning model for quick problem-solving 
3. **sonar-deep-research** - Expert-level research with comprehensive reports

## Project Requirements Analysis

### Original Goals
- Custom setup for Perplexity API integration with Claude Code
- Configurable search parameters (low, medium, deep)
- Simple command interface (`search-p for x,y,z on low`)
- High-quality search results

### Current Assessment
The existing MCP servers already provide:
- ✅ Native Claude Code integration
- ✅ Perplexity API access with authentication
- ✅ Multiple model options (including deep research)
- ✅ Simple command interface through MCP tools
- ✅ No custom development required

## Cost Control & Security

### Paid Service - Explicit Triggers Required
⚠️ **Perplexity is a PAID service** - use explicit triggers to avoid unnecessary costs:
- **`-P`** flag: `-P search for AI news`
- **`perplexity`** keyword: `perplexity find tech updates`
- **`search perplexity`**: `search perplexity for research papers`

Without triggers, Claude uses free search tools by default.

### API Key Configuration
- See `.env.example` for configuration template
- Configure using environment variables
- Set in Claude Code MCP settings as `PERPLEXITY_API_KEY`
- Never commit actual API keys to version control

## Recommendation

**Use existing MCP servers instead of building custom solution** - they provide all required functionality with professional maintenance, security, and compatibility.

## Next Steps

1. ✅ MCP server installed (jsonallen/perplexity-mcp)
2. ✅ API key configured with security measures
3. ✅ Cost control triggers documented
4. 📖 See `COST_CONTROL_USAGE.md` for detailed usage guide
5. 🧪 Test trigger-based usage to control costs

## Project Documentation Status
- [x] Requirements analysis completed
- [x] Existing solutions researched
- [x] API key secured
- [ ] Implementation plan created
- [ ] Solution deployed and tested