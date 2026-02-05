# n8n Connectors

This document lists the MCP connectors and n8n integrations available with this plugin.

> **Note**: MCP is loaded only by subagents to keep the main agent context clean.

---

## Architecture: Subagent-Only MCP

```
┌─────────────────────────────────────────┐
│           MAIN AGENT (Opus)             │
│    - No MCP loaded                      │
│    - Orchestrates, decides, delegates   │
│    - Clean context window               │
└─────────────────────────────────────────┘
                    │
                    ▼ delegates to
┌─────────────────────────────────────────┐
│     n8n SUBAGENT (Sonnet)               │
│    - Loads n8n-mcp MCP server           │
│    - Executes n8n operations            │
│    - Returns results to main agent      │
└─────────────────────────────────────────┘
                    │
                    ▼ connects to
┌─────────────────────────────────────────┐
│          n8n INSTANCE                   │
│    - Workflows, nodes, templates        │
└─────────────────────────────────────────┘
```

---

## MCP Server: n8n-mcp

The core connector that bridges the n8n subagent to n8n.

### Requirements

| Variable | Description | Example |
|----------|-------------|---------|
| `N8N_API_URL` | Your n8n instance URL | `https://your-instance.app.n8n.cloud` |
| `N8N_API_KEY` | API key from n8n settings | `eyJhbGc...` |

### Capabilities

- **Node Discovery**: Search 1,084+ nodes (537 core + 547 community)
- **Workflow Management**: Create, read, update, delete workflows
- **Validation**: Multi-level validation (minimal, runtime, strict)
- **Templates**: Access 2,709 workflow templates
- **Testing**: Trigger and test workflows

---

## n8n Node Categories

The plugin supports all n8n node categories:

### Core Nodes

| Category | Examples |
|----------|----------|
| **Trigger** | Webhook, Schedule, Manual |
| **Action** | HTTP Request, Set, Code |
| **Flow** | IF, Switch, Merge, Split Out |
| **Transform** | Filter, Sort, Aggregate, Limit |
| **Data** | Spreadsheet, JSON, XML |

### Integration Nodes

| Category | Nodes |
|----------|-------|
| **CRM** | HubSpot, Salesforce, Pipedrive, Close |
| **Communication** | Slack, Discord, Telegram, Email |
| **Productivity** | Google Sheets, Notion, Airtable, Trello |
| **Dev Tools** | GitHub, GitLab, Jira, Linear |
| **Marketing** | Mailchimp, ActiveCampaign, Brevo |
| **Finance** | Stripe, QuickBooks, Xero |
| **AI/ML** | OpenAI, Anthropic, HuggingFace |
| **Database** | PostgreSQL, MySQL, MongoDB, Redis |
| **Cloud** | AWS S3, Google Cloud, Azure |

### AI Agent Nodes

| Node | Purpose |
|------|---------|
| **AI Agent** | Autonomous agent with tool access |
| **LangChain** | LangChain integration nodes |
| **OpenAI** | Chat, embeddings, assistants |
| **Anthropic** | Claude integration |
| **Memory** | Buffer, Vector Store, Window |
| **Tools** | Calculator, Code, HTTP, Wikipedia |

---

## Authentication Methods

### Credential Types

n8n supports various authentication methods:

| Method | Use Case |
|--------|----------|
| **API Key** | Simple integrations |
| **OAuth2** | User-authorized access |
| **Basic Auth** | Legacy systems |
| **Header Auth** | Custom API headers |
| **JWT** | Token-based auth |

### Setting Up Credentials

1. Create credential in n8n UI
2. Reference by name in workflow
3. Subagent validates credential existence

---

## Hosted n8n Options

### n8n Cloud

| Feature | Value |
|---------|-------|
| URL Format | `https://your-name.app.n8n.cloud` |
| API Access | Settings > API > Create Key |
| Webhook URL | `https://your-name.app.n8n.cloud/webhook/...` |

### Self-Hosted

| Feature | Value |
|---------|-------|
| URL Format | `http://localhost:5678` or custom domain |
| API Access | Environment variable `N8N_API_ENABLED=true` |
| Webhook URL | Depends on your configuration |

---

## MCP Tool Reference

### Discovery Tools

```
search_nodes       - Find nodes by keyword
get_node          - Get complete node details
get_node_essentials - Get focused node data (5KB vs 100KB+)
list_nodes        - List all available nodes
```

### Validation Tools

```
validate_node_minimal    - Check required fields only
validate_node_operation  - Full operation validation
validate_workflow        - Validate complete workflow
```

### Workflow Tools

```
n8n_create_workflow       - Create new workflow
n8n_get_workflow         - Get workflow by ID
n8n_list_workflows       - List all workflows
n8n_update_partial_workflow - Incremental updates (preferred)
n8n_update_full_workflow  - Full workflow replacement
n8n_delete_workflow      - Delete workflow
n8n_autofix_workflow     - Auto-fix common issues
n8n_test_workflow        - Test/trigger workflow
```

### Template Tools

```
search_templates  - Find workflow templates
get_template     - Get template details
```

---

## Usage Statistics

Data from n8n-mcp production usage:

| Tool | Usage Count | Success Rate |
|------|-------------|--------------|
| `n8n_update_partial_workflow` | 38,287 | 99% |
| `search_nodes` | 24,156 | 98% |
| `validate_workflow` | 19,113 | 97% |
| `get_node_essentials` | 15,892 | 99% |

**Recommended Pattern**: `search → get_essentials → build → validate`

---

## Troubleshooting

### Common Issues

| Error | Cause | Solution |
|-------|-------|----------|
| 401 Unauthorized | Invalid API key | Regenerate key in n8n settings |
| 404 Not Found | Wrong URL or workflow ID | Verify instance URL |
| 422 Unprocessable | Invalid workflow JSON | Use `n8n_autofix_workflow` |
| CORS errors | Browser restrictions | Use hosted MCP or configure CORS |

### Connection Test

```bash
# Test n8n API connection
curl -H "Authorization: Bearer YOUR_API_KEY" \
     https://your-instance.app.n8n.cloud/api/v1/workflows
```

---

## Security Notes

1. **Never expose API keys** in code or logs
2. **Use environment variables** for credentials
3. **Limit API key scope** when possible
4. **Monitor API usage** for anomalies
5. **Rotate keys regularly** (every 90 days recommended)

---

## Related Documentation

- [n8n API Documentation](https://docs.n8n.io/api/)
- [n8n-mcp GitHub](https://github.com/czlonkowski/n8n-mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/)
