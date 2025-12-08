# Migration Guide: Flask to FastMCP

This guide helps you migrate from the old Flask-based application to the new MCP server.

## Overview of Changes

### What Changed?

The application has been transformed from a Flask web application with custom intent parsing using Gemini LLM into a proper Model Context Protocol (MCP) server using FastMCP. This allows AI assistants like Claude to connect directly and use Salesforce tools natively.

### What Stayed the Same?

- Salesforce authentication (`salesforce_auth.py`) - unchanged
- Environment variable configuration (`.env` file) - similar structure
- Core Salesforce operations - same functionality, different interface

## Key Differences

### Old Architecture (Flask)
```
User → Web Browser → Flask Server → Gemini LLM (intent parsing) → Handlers → Salesforce
```

### New Architecture (MCP)
```
User → Claude Desktop → MCP Server → Tools → Salesforce
```

## Migration Steps

### 1. Update Dependencies

**Old requirements.txt:**
- Flask
- google-generativeai
- PyYAML
- simple-salesforce
- python-dotenv

**New requirements.txt:**
- fastmcp (NEW)
- simple-salesforce
- python-dotenv

**Action:** Run `pip install -r requirements.txt` to install new dependencies.

### 2. Update Environment Variables

**Old .env (not needed anymore):**
```properties
GOOGLE_API_KEY="..."  # No longer needed
```

**New .env (required):**
```properties
SALESFORCE_SESSION_ID="your_session_id"
SALESFORCE_DOMAIN_URL="https://your-instance.my.salesforce.com"
```

**Action:** Remove `GOOGLE_API_KEY` from your `.env` file. The Salesforce credentials remain the same.

### 3. Update How You Run the Application

**Old way (Flask):**
```bash
python app.py
# Then open web browser to http://localhost:5000
```

**New way (MCP):**
```bash
python server.py
# Or: fastmcp run server.py
# Configure Claude Desktop to connect (see README.md)
```

### 4. Update Client Integration

**Old way:** Web UI with JavaScript fetch calls to `/mcp_gateway` endpoint

**New way:** Configure Claude Desktop with MCP server:

```json
{
  "mcpServers": {
    "salesforce-revenue-cloud": {
      "command": "python",
      "args": ["/path/to/server.py"],
      "env": {
        "SALESFORCE_SESSION_ID": "...",
        "SALESFORCE_DOMAIN_URL": "..."
      }
    }
  }
}
```

## Available Tools

The new MCP server exposes 5 tools (compared to 1 in the old Flask app):

1. **get_products(product_family)** - Fetch products (same as old GetProducts intent)
2. **get_price_books()** - Fetch price books (NEW)
3. **get_quotes(limit)** - Fetch quotes (NEW)
4. **get_orders(limit)** - Fetch orders (NEW)
5. **query_salesforce(soql)** - Execute custom SOQL queries (NEW)

## Benefits of the New Architecture

1. **Native AI Integration**: Works directly with Claude Desktop and other MCP clients
2. **No LLM Required**: No need for Gemini API or intent parsing
3. **More Tools**: 5 tools instead of 1
4. **Better Security**: Improved SOQL injection protection
5. **Standard Protocol**: Uses industry-standard MCP protocol
6. **Easier to Extend**: Simply add new `@mcp.tool()` functions

## Legacy Files Preserved

The following files from the old Flask application are preserved for reference:

- `app.py` - Old Flask application
- `handlers.py` - Old handler functions
- `intents_config.yaml` - Old intent definitions
- `templates/` - Old HTML templates
- `test_app.py` - Old Flask tests
- `legacy-requirements.txt` - Old dependencies

These files are **not needed** for the MCP server but are kept for historical reference.

## Testing

### Test MCP Server Structure (no credentials needed):
```bash
python test_mcp_server.py
```

### Test Salesforce Connection (credentials needed):
```bash
python salesforce_auth.py
```

### Test with Claude Desktop:
1. Configure Claude Desktop (see README.md)
2. Restart Claude Desktop
3. Ask Claude: "Show me all products in Salesforce"

## Troubleshooting

### Issue: Server won't start
- Check that `fastmcp` is installed: `pip install fastmcp`
- Verify Python version is 3.8+

### Issue: Can't connect to Salesforce
- Verify `SALESFORCE_SESSION_ID` is valid and not expired
- Verify `SALESFORCE_DOMAIN_URL` is correct
- Test authentication: `python salesforce_auth.py`

### Issue: Claude Desktop can't find the server
- Check the absolute path to `server.py` in the config
- Verify environment variables are set in the config
- Restart Claude Desktop after config changes

## Getting Help

- Check the updated [README.md](README.md) for detailed setup instructions
- Review example configuration in [claude_desktop_config_example.json](claude_desktop_config_example.json)
- Copy `.env.example` to `.env` and fill in your credentials

## Summary

The migration transforms a web-based application into an MCP server that integrates natively with AI assistants. The core Salesforce functionality remains the same, but the interface and architecture are modernized to use the Model Context Protocol standard.
