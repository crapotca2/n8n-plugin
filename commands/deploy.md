# /n8n:deploy - Safe Workflow Deployment

Deploy n8n workflows with safety checks and validation.

---

## Usage

```
/n8n:deploy [file_path or workflow_id] [options]
```

### Examples

```
/n8n:deploy n8n-workflows-draft/my-workflow.json
/n8n:deploy abc123 --activate
/n8n:deploy --dry-run
```

### Options

| Option | Description |
|--------|-------------|
| `--activate` | Activate workflow after deploy |
| `--dry-run` | Validate without deploying |
| `--backup` | Create backup before overwrite |
| `--force` | Skip confirmation (use carefully) |

---

## Workflow

### Step 1: Pre-Deploy Checks

Safety checklist:
- [ ] Workflow JSON is valid
- [ ] All required credentials exist
- [ ] No hardcoded secrets
- [ ] Webhook URLs are correct
- [ ] Error handling is configured

### Step 2: Validation

Run comprehensive validation:
1. `n8n_validate_workflow` with strict profile
2. Check for common issues
3. Report any warnings

### Step 3: Backup (if overwriting)

If updating existing workflow:
1. Fetch current version
2. Save to `n8n-workflows-draft/[name].backup.json`
3. Log backup location

### Step 4: Confirmation

Show deployment summary:
- Workflow name and ID (if updating)
- Node count
- Trigger type
- Estimated changes

Ask for confirmation unless `--force`.

### Step 5: Deploy

Delegate to n8n subagent:
- **New workflow**: `n8n_create_workflow`
- **Update**: `n8n_update_full_workflow`
- **Activate**: Include `active: true`

### Step 6: Verification

After deploy:
1. Fetch deployed workflow
2. Compare with source
3. Confirm successful deployment

### Step 7: Test (optional)

Offer to test:
- For webhooks: Show test URL
- For scheduled: Show next run time
- For manual: Offer to trigger

---

## Output

```markdown
## Deployment Report

**Workflow:** [name]
**Operation:** Create / Update
**Status:** Success / Failed

### Pre-Deploy Validation
- [X] JSON structure valid
- [X] Required fields present
- [X] Credentials referenced
- [X] No security issues

### Deployment Details
- **Workflow ID:** [id]
- **Version:** [version]
- **Nodes:** [count]
- **Active:** Yes / No

### Backup
- **Location:** n8n-workflows-draft/[name].backup.json

### Test Your Workflow

**Webhook URL:**
```
https://your-instance.app.n8n.cloud/webhook/[path]
```

**Test Command:**
```bash
curl -X POST [webhook_url] \
  -H "Content-Type: application/json" \
  -d '{"test": true}'
```

### Next Steps
- [ ] Test the webhook endpoint
- [ ] Monitor first execution
- [ ] Set up error notifications
```

---

## Safety Rules

### Never Deploy Directly to Production

1. Always save draft first
2. Validate before deploy
3. Create backup if updating
4. Test after deployment

### Credential Security

- Never include actual secrets in workflow JSON
- Use credential references: `{{ $credentials.apiKey }}`
- Verify credential names exist in n8n

### Rollback Plan

If deployment fails or causes issues:
1. Locate backup: `n8n-workflows-draft/[name].backup.json`
2. Deploy backup: `/n8n:deploy [backup_path]`
3. Investigate original issue

---

## Delegation

This command delegates to the n8n subagent for:
- `n8n_validate_workflow` - pre-deploy validation
- `n8n_get_workflow` - fetch for backup
- `n8n_create_workflow` - new deployments
- `n8n_update_full_workflow` - updates
- `n8n_test_workflow` - post-deploy test
