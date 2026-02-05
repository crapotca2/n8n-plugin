# /n8n:build - Interactive Workflow Builder

Build n8n workflows interactively with AI assistance and validation.

---

## Usage

```
/n8n:build [description]
```

### Examples

```
/n8n:build "webhook that receives form data and saves to Google Sheets"
/n8n:build "scheduled job that syncs CRM contacts to Mailchimp"
/n8n:build "AI agent that answers customer questions from knowledge base"
```

---

## Workflow

### Phase 1: Requirements Discovery

1. Analyze the description
2. Ask clarifying questions if needed:
   - What triggers the workflow? (webhook, schedule, manual, event)
   - What data sources/destinations?
   - What transformations needed?
   - Error handling requirements?

### Phase 2: Pattern Selection

Select from 5 proven patterns:
- **Webhook Processing** - External trigger → transform → action
- **HTTP API Integration** - Fetch data → process → store/send
- **Database Sync** - Source DB → transform → target DB
- **AI Agent** - Trigger → AI reasoning → tool use → response
- **Scheduled Report** - Cron trigger → aggregate → notify

### Phase 3: Node Discovery

Use n8n subagent to:
1. Search for required nodes: `search_nodes`
2. Get node details: `get_node_essentials`
3. Verify node capabilities

### Phase 4: Build

1. Create workflow draft
2. Configure each node with proper:
   - Parameters
   - Credentials references
   - Expression syntax
3. Connect nodes

### Phase 5: Validate

1. Run `n8n_validate_workflow`
2. If errors, run `n8n_autofix_workflow`
3. Present final workflow for review

### Phase 6: Save

1. Save JSON to `n8n-workflows-draft/[name].json`
2. Save spec to `n8n-workflows-draft/[name].spec.md`
3. Ask user: Deploy now or review first?

---

## Output

```markdown
## Workflow Built: [Name]

**Pattern:** [selected pattern]
**Nodes:** [count] nodes configured

### Node Chain
1. [Trigger] → 2. [Node] → 3. [Node] → ...

### Validation
- Status: Passed/Failed
- Warnings: [if any]

### Files Created
- `n8n-workflows-draft/[name].json`
- `n8n-workflows-draft/[name].spec.md`

### Next Steps
- [ ] Review the workflow JSON
- [ ] Deploy with `/n8n:deploy`
- [ ] Test with `/n8n:validate`
```

---

## Delegation

This command delegates to the n8n subagent for:
- Node discovery and configuration
- Workflow validation
- MCP tool operations

The main agent handles:
- Requirements gathering
- Pattern selection
- User interaction
- File management
