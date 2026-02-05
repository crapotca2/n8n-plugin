# n8n Skills

This directory references the skills from the [n8n-skills](https://github.com/czlonkowski/n8n-skills) repository.

## Skill Locations

The skills are located in the `n8n-skills/skills/` directory at the project root:

```
../n8n-skills/skills/
├── n8n-mcp-tools-expert/     # MCP tool usage guidance (HIGHEST PRIORITY)
├── n8n-expression-syntax/    # {{ }} expression patterns
├── n8n-workflow-patterns/    # 5 architectural patterns
├── n8n-validation-expert/    # Error interpretation
├── n8n-node-configuration/   # Node setup guidance
├── n8n-code-javascript/      # Code node JS patterns
├── n8n-code-python/          # Code node Python patterns
├── n8n-native-enforcer/      # Prefer native nodes
├── n8n-node-reviewer/        # Node configuration review
├── n8n-orchestrator/         # Workflow coordination
└── n8n-robustness-checker/   # Robustness checks
```

## How to Load Skills

Skills are automatically loaded based on context. To explicitly load:

```
Load skill: n8n-mcp-tools-expert from ../n8n-skills/skills/
```

## Skill Details

### n8n-mcp-tools-expert (Priority: HIGHEST)

Expert guide for using n8n-mcp MCP tools effectively.

**Activates when**: Searching nodes, validating, using MCP tools

**Key content**:
- Tool selection guide
- nodeType format differences
- Validation profiles
- Auto-sanitization system

### n8n-expression-syntax

Correct n8n expression syntax and patterns.

**Activates when**: Writing expressions, using {{ }}

**Critical gotcha**: Webhook data is under `$json.body`

### n8n-workflow-patterns

5 proven architectural patterns for workflows.

**Patterns**:
1. Webhook Processing
2. HTTP API Integration
3. Database Sync
4. AI Agent
5. Scheduled Report

### n8n-validation-expert

Interpret validation errors and guide fixing.

**Features**:
- Error catalog with fixes
- Validation loop workflow
- False positives guide

### n8n-node-configuration

Operation-aware node configuration.

**Features**:
- Property dependencies
- Required fields per operation
- AI connection types

### n8n-code-javascript

JavaScript in Code nodes.

**Key patterns**:
- Data access ($input.all(), $input.first())
- Correct return format: `[{json: {...}}]`
- Built-in functions

### n8n-code-python

Python in Code nodes with limitations.

**Important**: No external libraries (requests, pandas)

## Credits

All skills created by **Romuald Czlonkowski**:
- GitHub: [@czlonkowski](https://github.com/czlonkowski)
- Repository: [n8n-skills](https://github.com/czlonkowski/n8n-skills)

Licensed under MIT.
