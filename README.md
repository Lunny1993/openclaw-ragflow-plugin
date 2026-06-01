# openclaw-ragflow-plugin

Connect OpenClaw to [RAGFlow](https://ragflow.io) knowledge bases for intelligent document retrieval and Q&A.

> Forked from [redredrrred/openclaw-ragflow](https://github.com/redredrrred/openclaw-ragflow) with bug fixes and improvements.

## Features

- 🔍 **Search Knowledge Bases** - Query your RAGFlow knowledge bases directly from OpenClaw
- 🤖 **Auto-Context Injection** - Automatically injects relevant knowledge into AI conversations
- 📚 **Multiple Knowledge Bases** - Support for searching across multiple datasets
- 🎯 **Smart Retrieval** - Hybrid search with vector similarity + keyword matching
- 🛠️ **CLI Tools** - Command-line interface for quick searches
- 📊 **Source Citations** - See which documents the information came from

## Installation

### 1. Get RAGFlow API Credentials

1. Go to your RAGFlow console
2. Navigate to **Profile → API**
3. Copy your API Key
4. Note your RAGFlow server URL (e.g., `http://localhost:80`)

### 2. Install the Plugin

```bash
npm install -g openclaw-ragflow-plugin
```

Or download from GitHub and install locally.

### 3. Configure the Plugin

Add to your `~/.openclaw/openclaw.json`:

```json
{
  "plugins": {
    "allow": ["openclaw-ragflow-plugin"],
    "entries": {
      "openclaw-ragflow-plugin": {
        "enabled": true,
        "config": {
          "apiUrl": "http://localhost:80",
          "apiKey": "${RAGFLOW_API_KEY}",
          "datasetIds": [],
          "autoInject": true,
          "similarityThreshold": 0.1,
          "topK": 5,
          "maxInjectChars": 2000
        }
      }
    }
  }
}
```

**Configuration Options:**

| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `apiUrl` | string | ✅ Yes | - | RAGFlow server URL |
| `apiKey` | string | ✅ Yes | - | RAGFlow API key |
| `datasetIds` | array | No | `[]` (search all) | Specific dataset IDs to search |
| `autoInject` | boolean | No | `true` | Auto-inject relevant knowledge into conversations |
| `similarityThreshold` | number | No | `0.1` | Minimum similarity score (0-1) |
| `topK` | number | No | `5` | Maximum chunks to retrieve |
| `maxInjectChars` | number | No | `2000` | Maximum characters for auto-injected context |

### 4. Restart OpenClaw

```bash
openclaw restart
```

## Usage

### AI Agent Tools

The plugin registers tools that the AI can use:

- `ragflow_search` - Search knowledge base
- `ragflow_list_datasets` - List available knowledge bases
- `ragflow_health` - Check plugin health status

### CLI Commands

```bash
# Search knowledge base
openclaw ragflow search "your query"

# List all knowledge bases
openclaw ragflow datasets

# Check plugin health
openclaw ragflow health
```

### Auto-Context Injection

When enabled (default), the plugin automatically searches for relevant knowledge before each AI conversation and injects it into context. The AI will automatically have access to relevant information without needing explicit tool calls.

## Changelog

### v1.1.0 (2026-06-01)

- **Bug Fix**: Fixed issue where long conversation history caused 0 character retrieval
  - Query length is now limited to 500 characters to avoid overwhelming RAGFlow API
- **Improved**: Added detailed debug logging for troubleshooting
- **Improved**: Better handling of empty chunks and missing fields
- **Improved**: More robust error handling with cooldown mechanism

### v1.0.0 (Original)

- Initial release by [@redredrrred](https://github.com/redredrrred/openclaw-ragflow)

## Troubleshooting

### Plugin Not Loading

```bash
# Check plugin status
openclaw doctor

# Check logs
tail -f ~/.openclaw/logs/gateway.log
```

### API Connection Error

```bash
# Check RAGFlow server is running
curl http://localhost:80/api/v1/datasets -H "Authorization: Bearer YOUR_API_KEY"

# Test plugin health
openclaw ragflow health
```

### Auto-Inject Not Working

- Check `autoInject: true` is set in config
- Verify `datasetIds` are correct (empty array = search all)
- Check plugin health status: `openclaw ragflow health`
- Plugin enters cooldown after 3 consecutive errors (1 minute cooldown)

### No Results Returned

- Lower `similarityThreshold` (e.g., `0.05`)
- Increase `topK` (e.g., `10`)
- Check dataset has documents uploaded
- Verify documents have been parsed
- Try manual search: `openclaw ragflow search "your query"`

## License

MIT

## Links

- [RAGFlow Documentation](https://ragflow.io/docs)
- [RAGFlow API Reference](https://ragflow.io/docs/dev/http_api_reference)
- [OpenClaw Plugins](https://docs.openclaw.ai/tools/plugin)

## Contributing

Issues and pull requests are welcome! If you find any bugs or have feature requests, please open an issue.
