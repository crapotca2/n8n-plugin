# /n8n:debug - Workflow Debugger

Debug n8n workflow errors with AI-powered analysis.

---

## Usage

```
/n8n:debug [error message or workflow_id]
```

### Examples

```
/n8n:debug "Cannot read property 'email' of undefined"
/n8n:debug "NodeOperationError: The resource could not be found"
/n8n:debug abc123  # debug workflow by ID
```

---

## Workflow

### Step 1: Error Analysis

Parse the error message:
- Error type (NodeOperationError, ExpressionError, etc.)
- Node where error occurred
- Stack trace (if available)
- Input data that caused error

### Step 2: Pattern Matching

Match against known error patterns:

#### Expression Errors
```
"Cannot read property 'X' of undefined"
→ Check: Is data nested under $json.body?
→ Fix: Use $json.body.X instead of $json.X
```

#### Node Errors
```
"The resource could not be found"
→ Check: Does the resource ID exist?
→ Fix: Verify API endpoint and authentication
```

#### Code Node Errors
```
"SyntaxError: Unexpected token"
→ Check: JavaScript syntax
→ Fix: Validate code syntax
```

### Step 3: Root Cause Identification

Check common causes:
1. **Webhook body nesting** - Most common issue
2. **Missing credentials** - Auth not configured
3. **Expression syntax** - Single vs double braces
4. **Data type mismatch** - String vs number vs array
5. **Missing required fields** - Node not fully configured

### Step 4: Suggested Fixes

Provide actionable solutions:
- Exact code/config changes needed
- Alternative approaches
- Prevention tips

### Step 5: Apply Fix

If user approves:
- Fetch workflow with `n8n_get_workflow`
- Apply fix with `n8n_update_partial_workflow`
- Validate with `n8n_validate_workflow`

---

## Output

```markdown
## Debug Report

**Error:** [error message]
**Node:** [node name]
**Type:** [error category]

### Analysis

The error occurs because [explanation].

**Root Cause:**
- [detailed cause]

**Evidence:**
- [supporting details from error]

### Fix

**Before:**
```javascript
{{ $json.email }}
```

**After:**
```javascript
{{ $json.body.email }}
```

### Prevention

To avoid this error in the future:
1. Always check if webhook data is nested under `.body`
2. Use optional chaining: `{{ $json.body?.email }}`
3. Add IF node to validate data structure

### Apply Fix?
- [ ] Yes, update the workflow
- [ ] No, I'll fix it manually
```

---

## Common Error Catalog

| Error | Cause | Quick Fix |
|-------|-------|-----------|
| "undefined" property | Wrong data path | Add `.body` for webhooks |
| "The resource..." | Invalid ID/auth | Check credentials |
| "Expression error" | Syntax wrong | Double-check `{{ }}` |
| "Invalid JSON" | Malformed data | Validate JSON structure |
| "Timeout" | Slow external API | Increase timeout setting |

---

## Delegation

This command delegates to the n8n subagent for:
- `n8n_get_workflow` - fetch workflow
- `n8n_validate_workflow` - check current state
- `n8n_update_partial_workflow` - apply fixes
- `n8n_autofix_workflow` - auto-fix common issues
