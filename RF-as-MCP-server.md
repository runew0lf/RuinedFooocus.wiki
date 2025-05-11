MCP - Model Context Protocol

RuinedFooocus can act as a MCP server and serve as an image generator.

```
{
  "mcpServers": {
    "RuinedFooocus": {
      "type": "sse",
      "command": "http://localhost:7860/gradio_api/mcp/sse"
    }
  }
}
```

This is still a bit experimental.
