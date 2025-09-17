# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a documentation and configuration repository for the Perplexity Claude Code Integration Project. The project successfully implements a custom Perplexity API integration using the jsonallen/perplexity-mcp server, enabling advanced search capabilities through Claude Code's MCP (Model Context Protocol) interface.

## Architecture

### Project Structure
- **Documentation Layer**: Comprehensive project documentation including requirements analysis, implementation plans, and installation guides
- **Configuration Layer**: MCP server configuration and API key management
- **Reference Materials**: Perplexity API documentation and usage guides stored in `LLM-Readable/` and `Perplexity-Docs-WebArchive/`

### Installed MCP Integration
The repository contains configuration for the **jsonallen/perplexity-mcp** server, which is installed globally for Claude Code and provides web search capabilities through the Perplexity API.

## Key Commands

### MCP Server Management
```bash
# Check MCP server status
claude mcp list

# Install perplexity-mcp server (already completed)
claude mcp add-json --scope user perplexity-mcp '{"env":{"PERPLEXITY_API_KEY":"[key]","PERPLEXITY_MODEL":"sonar"},"command":"uvx","args":["perplexity-mcp"]}'

# Remove and reinstall if needed
claude mcp remove perplexity-mcp
```

### Perplexity Search Usage
The `perplexity_search_web` tool is available with these parameters:
- `query` (required): Search terms
- `recency` (optional): "day", "week", "month", "year"

## Search Depth Configurations

### Quick Search (Low Depth)
- Model: `sonar` 
- Recency: "day"
- Use case: Fast, recent information

### Standard Search (Medium Depth)  
- Model: `sonar`
- Recency: "week"
- Use case: Balanced search scope

### Deep Search (High Depth)
- Model: `sonar` 
- Recency: "month"
- Use case: Comprehensive research

## Configuration Files

### Essential Documentation
- `README.md`: Project overview and research findings
- `INSTALLATION_COMPLETE.md`: Current installation status and usage guide
- `CLAUDE_CONFIG_BACKUP.md`: MCP server configuration backup for reinstalls
- `IMPLEMENTATION_PLAN.md`: Analysis of implementation options and recommendations

### API Configuration
- `.env.example`: Template for Perplexity API configuration
- Contains available model options and configuration patterns

## Working with This Repository

### When Making Changes
1. Update relevant documentation files to reflect any configuration changes
2. Test MCP server connectivity with `claude mcp list` 
3. Validate Perplexity search functionality through Claude Code

### Troubleshooting MCP Issues
1. Check server status: `claude mcp list`
2. Verify API key configuration in environment
3. Reinstall using commands in `CLAUDE_CONFIG_BACKUP.md`

### Model Configuration Changes
To switch Perplexity models, update the MCP server configuration:
- `sonar`: Default lightweight model
- `sonar-reasoning`: Enhanced reasoning capabilities  
- `sonar-deep-research`: Comprehensive research model

## Reference Materials

The `LLM-Readable/` directory contains processed Perplexity API documentation including:
- API overview and capabilities
- Prompt engineering guidelines
- Search parameter specifications
- Model comparison information