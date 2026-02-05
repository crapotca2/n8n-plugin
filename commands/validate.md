# /n8n:validate - Workflow Validator

Validate an existing n8n workflow and get detailed error analysis.

---

## Usage

```
/n8n:validate [workflow_id or file_path]
```

### Examples

```
/n8n:validate abc123
/n8n:validate n8n-workflows-draft/my-workflow.json
/n8n:validate  # validates last created workflow
```

---

## Workflow

### Step 1: Load Workflow

- If ID provided: fetch via `n8n_get_workflow`
- If file path: read local JSON
- If neither: use last workflow in draft folder

### Step 2: Run Validation

Delegate to n8n subagent:

1. **Structure Validation**
   - Valid JSON structure
   - Required fields present
   - Node connections valid

2. **Node Validation**
   - Each node has required parameters
   - Credential references exist
   - Operation-specific fields set

3. **Expression Validation**
   - Syntax correct (`{{ }}` patterns)
   - Variable references valid
   - No undefined $json paths

4. **Connection Validation**
   - No orphan nodes
   - Trigger exists
   - Data flow is complete

### Step 3: Report Issues

For each error:
- **Location**: Which node
- **Type**: What kind of error
- **Message**: Error description
- **Fix**: Suggested solution

### Step 4: Auto-Fix Option

If errors found:
- Offer `n8n_autofix_workflow`
- Show what will be changed
- Confirm before applying

---

## Output

```markdown
## Validation Report: [Workflow Name]

**Workflow ID:** [id]
**Status:** Valid / Invalid

### Summary
- Nodes: [count]
- Connections: [count]
- Errors: [count]
- Warnings: [count]

### Errors (if any)

#### Error 1: [Node Name]
- **Type:** Missing required field
- **Field:** `authentication.credentials`
- **Fix:** Add credential reference for OAuth2

#### Error 2: [Node Name]
- **Type:** Expression syntax error
- **Expression:** `{ $json.email }`
- **Fix:** Use double braces: `{{ $json.email }}`

### Warnings (if any)

- Node "HTTP Request" has no error handling
- Webhook has no response configuration

### Auto-Fix Available
[X] Apply automatic fixes? (will fix [N] issues)
```

---

## Validation Profiles

Different validation strictness levels:

| Profile | Use Case |
|---------|----------|
| `minimal` | Quick check, required fields only |
| `runtime` | Standard validation |
| `strict` | Production-ready check |
| `ai-friendly` | For AI Agent workflows |

Usage:
```
/n8n:validate abc123 --profile=strict
```

---

## Delegation

This command delegates to the n8n subagent for:
- `n8n_get_workflow` - fetch workflow
- `n8n_validate_workflow` - run validation
- `n8n_autofix_workflow` - apply fixes
