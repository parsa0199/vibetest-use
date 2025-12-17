# Vibetest Use

Automated QA testing using Browser-Use agents. 


https://github.com/user-attachments/assets/9558d051-78bc-45fd-8694-9ac80eaf9494


An MCP server that launches multiple Browser-Use agents to test a vibe-coded website for UI bugs, broken links, accessibility issues, and other technical problems.

Perfect for testing both live websites and localhost development sites. 

Vibecode and vibetest until your website works.

## Quick Start

```bash
# Install dependencies
uv venv
source .venv/bin/activate
uv pip install -e .

# Install the browser
playwright install chromium --with-deps --no-shell
```

### 1) Claude Code

**Using Google API:**
```bash
# Add MCP server via CLI
claude mcp add vibetest /full/path/to/vibetest-use/.venv/bin/vibetest-mcp -e GOOGLE_API_KEY="your_api_key"
```

**Using OpenRouter:**
```bash
# Add MCP server via CLI
claude mcp add vibetest /full/path/to/vibetest-use/.venv/bin/vibetest-mcp -e OPENROUTER_API_KEY="your_api_key"
```

**Test in Claude Code:**
```
> claude

> /mcp 
  ⎿  MCP Server Status

     • vibetest: connected
```

### 2) Cursor (manually)

1. **Install via MCP Settings UI:**
   - Open Cursor Settings
   - Click on "MCP" in the left sidebar  
   - Click "Add Server" or the "+" button
   - Manually edit config:

**Using Google API:**
```json
{
  "mcpServers": {
    "vibetest": {
      "command": "/full/path/to/vibetest-use/.venv/bin/vibetest-mcp",
      "env": {
        "GOOGLE_API_KEY": "your_api_key"
      }
    }
  }
}
```

**Using OpenRouter:**
```json
{
  "mcpServers": {
    "vibetest": {
      "command": "/full/path/to/vibetest-use/.venv/bin/vibetest-mcp",
      "env": {
        "OPENROUTER_API_KEY": "your_api_key",
        "OPENROUTER_MODEL": "google/gemini-2.0-flash-exp:free"
      }
    }
  }
}
```

### Basic Prompts
```
> Vibetest my website with 5 agents: browser-use.com
> Run vibetest on localhost:3000
> Run a headless vibetest on localhost:8080 with 10 agents
```

### Parameters You Can Specify
- **URL**: Any website (`https://example.com`, `localhost:3000`, `http://dev.mysite.com`)
- **Number of agents**: `3` (default), `5 agents`, `2 agents` - more agents = more thorough testing
- **Headless mode**: `non-headless` (default) or `headless`

## LLM Provider Configuration

Vibetest supports two LLM providers:

### Google API (Gemini)
- Set `GOOGLE_API_KEY` environment variable
- Default model: `gemini-2.0-flash-exp`
- Get your API key: [Google AI Studio](https://makersuite.google.com/app/apikey)

### OpenRouter
- Set `OPENROUTER_API_KEY` environment variable
- Default model: `google/gemini-2.0-flash-exp:free`
- Optional: Set `OPENROUTER_MODEL` to use a different model (e.g., `openai/gpt-4o`, `anthropic/claude-3.5-sonnet`)
- Optional: Set `OPENROUTER_ANALYSIS_MODEL` for analysis (default: `google/gemini-1.5-flash:free`)
- Get your API key: [OpenRouter](https://openrouter.ai/keys)

**Provider Selection:** If both `OPENROUTER_API_KEY` and `GOOGLE_API_KEY` are set, OpenRouter takes precedence.

## Requirements

- Python 3.11+
- One of the following:
  - Google API key ([get one](https://makersuite.google.com/app/apikey)) - supports gemini-2.0-flash
  - OpenRouter API key ([get one](https://openrouter.ai/keys)) - supports 300+ models
- Cursor/Claude with MCP support

## Full Demo


https://github.com/user-attachments/assets/6450b5b7-10e5-4019-82a4-6d726dbfbe1f



## License

MIT

---

Powered by [Browser Use](https://github.com/browser-use/browser-use) 
