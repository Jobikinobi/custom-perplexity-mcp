# Perplexity Cost Control Usage Guide

## 🚨 IMPORTANT: Paid Service Requires Explicit Triggers

Perplexity searches are **PAID** and should only be used when explicitly requested to avoid unnecessary costs.

## Trigger Keywords (PAID Perplexity Search)

To invoke Perplexity search, use one of these explicit triggers:

### Primary Triggers
- **`-P`** flag: Start message with `-P` to use Perplexity
- **`perplexity`** keyword: Include "perplexity" in your request
- **`search perplexity`**: Explicit Perplexity search request

## Usage Examples

### ✅ WILL Use Perplexity (Paid)
```
-P find today's developments in AI safety
perplexity search for Claude Code updates
Use perplexity to research MCP implementations
Search perplexity for recent machine learning papers
```

### ✅ Will Use Free Search (Default)
```
Find information about AI safety
What's new in Claude Code?
Research MCP server implementations
Look up machine learning tutorials
Search for Python documentation
```

## Search Depth Control with Triggers

### Quick Search (Low Cost)
```
-P quick search for today's AI news
perplexity day search: Claude updates
```
→ Uses `recency: "day"` for recent results

### Standard Search (Medium Cost)
```
-P search this week for MCP developments
perplexity week: new AI models
```
→ Uses `recency: "week"` for balanced scope

### Deep Research (Higher Cost)
```
-P comprehensive research on AI safety (month)
perplexity deep search: full MCP ecosystem analysis
```
→ Uses `recency: "month"` for thorough research

## Cost Management Best Practices

### 1. Default to Free Search
- Use Perplexity only when you need real-time, high-quality web results
- Most programming questions can be answered with free tools

### 2. Be Specific with Triggers
- Always use explicit trigger keywords
- Avoid ambiguous requests that might accidentally invoke Perplexity

### 3. Choose Appropriate Depth
- **Day**: Breaking news, very recent developments
- **Week**: Current trends, recent updates
- **Month**: Comprehensive research, broader context

### 4. Alternative Free Tools Available
- **WebSearch**: Free web search through Claude
- **Documentation**: Built-in knowledge and reasoning
- **WebFetch**: Fetch specific URLs for free

## Trigger Recognition Rules

Claude will invoke Perplexity ONLY when messages contain:
1. **`-P`** at the start of the message
2. **`perplexity`** anywhere in the message (case-insensitive)
3. **`search perplexity`** phrase
4. **Explicit tool request**: "use perplexity_search_web"

## Examples by Cost Tier

### Free Alternatives (No Cost)
```
"What is MCP?" → Uses built-in knowledge
"Find Python tutorials" → Uses free web search
"Explain AI safety" → Uses reasoning and knowledge
```

### Paid Perplexity (Costs Apply)
```
"-P what happened in AI today?" → Real-time search
"perplexity find breaking tech news" → Current events
"search perplexity for latest research papers" → Academic search
```

This approach ensures you only pay for Perplexity when you specifically need its premium real-time search capabilities.