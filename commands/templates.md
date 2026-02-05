# /n8n:templates - Template Search

Search and explore 2,709 n8n workflow templates.

---

## Usage

```
/n8n:templates [search query]
```

### Examples

```
/n8n:templates "CRM sync"
/n8n:templates "Slack notifications"
/n8n:templates "AI chatbot"
/n8n:templates "Google Sheets automation"
```

---

## Workflow

### Step 1: Search Templates

Delegate to n8n subagent:
- Use `search_templates` with query
- Get top 10 matching templates

### Step 2: Present Results

For each template:
- Name and description
- Node count
- Use case category
- Popularity/usage stats

### Step 3: Template Details

When user selects a template:
- Use `get_template` for full details
- Show complete workflow structure
- List required credentials

### Step 4: Use Template

Options:
- **Clone**: Create new workflow from template
- **Adapt**: Modify for specific needs
- **Learn**: Understand the pattern

---

## Output

```markdown
## Template Search: "[query]"

**Results:** [count] templates found

### Top Matches

#### 1. [Template Name]
- **Description:** [brief description]
- **Nodes:** [count] nodes
- **Category:** [category]
- **Popularity:** [stars/uses]

#### 2. [Template Name]
...

### Actions
- Type number to see details
- Type "use [number]" to clone template
- Type "adapt [number]" for customization wizard
```

---

## Template Categories

| Category | Examples |
|----------|----------|
| **CRM** | HubSpot, Salesforce, Pipedrive |
| **Marketing** | Email campaigns, social media |
| **Sales** | Lead scoring, pipeline automation |
| **Support** | Ticket routing, knowledge base |
| **Data** | ETL, sync, backup |
| **AI** | Chatbots, content generation |
| **DevOps** | CI/CD, monitoring, alerts |

---

## Delegation

This command delegates to the n8n subagent for:
- `search_templates` - find templates
- `get_template` - get full details
- `n8n_create_workflow` - clone template
