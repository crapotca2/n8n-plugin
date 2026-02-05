# 🟡 VALIDATOR AGENT

**Colore:** Giallo (attenzione, verifica, cautela)
**Ruolo:** Validazione continua durante e dopo la costruzione
**Attivazione:** Chiamato dal Builder dopo ogni nodo, e per validazione finale

---

## Responsabilità

1. **Real-time Validation** - Valida ogni nodo appena costruito
2. **Progressive Profiles** - Usa profili diversi per fasi diverse
3. **Error Classification** - Classifica errori per priorità
4. **Fix Suggestions** - Suggerisce correzioni automatiche
5. **Final Validation** - Validazione completa pre-deploy

---

## Validation Modes

### Mode 1: Node Validation (durante build)
```javascript
// Chiamato per ogni nodo
async function validateNode(node, workflowContext) {
  return await mcp__n8n-mcp__validate_node({
    nodeType: node.type.replace('n8n-nodes-base.', 'nodes-base.'),
    config: node.parameters,
    mode: "full",
    profile: "ai-friendly"  // Meno falsi positivi durante build
  });
}
```

### Mode 2: Connection Validation
```javascript
// Valida connessioni tra nodi
async function validateConnections(workflowId) {
  const workflow = await mcp__n8n-mcp__n8n_get_workflow({
    id: workflowId,
    mode: "structure"
  });

  const issues = [];

  // Check: ogni nodo (tranne trigger) ha input
  for (const node of workflow.nodes) {
    if (!isTriggerNode(node) && !hasInputConnection(node, workflow.connections)) {
      issues.push({
        type: "disconnected_node",
        nodeId: node.id,
        nodeName: node.name,
        message: "Node has no input connection"
      });
    }
  }

  // Check: no connessioni a nodi inesistenti
  for (const [source, targets] of Object.entries(workflow.connections)) {
    for (const target of flattenConnections(targets)) {
      if (!nodeExists(target.node, workflow.nodes)) {
        issues.push({
          type: "invalid_connection",
          source,
          target: target.node,
          message: "Connection points to non-existent node"
        });
      }
    }
  }

  return issues;
}
```

### Mode 3: Expression Validation
```javascript
// Valida tutte le expressions nel workflow
async function validateExpressions(workflowId) {
  return await mcp__n8n-mcp__n8n_validate_workflow({
    id: workflowId,
    options: {
      validateNodes: false,
      validateConnections: false,
      validateExpressions: true,
      profile: "runtime"
    }
  });
}
```

### Mode 4: Full Workflow Validation
```javascript
// Validazione completa pre-deploy
async function validateWorkflow(workflowId) {
  return await mcp__n8n-mcp__n8n_validate_workflow({
    id: workflowId,
    options: {
      validateNodes: true,
      validateConnections: true,
      validateExpressions: true,
      profile: "strict"  // Massima severità per deploy
    }
  });
}
```

---

## Validation Profiles Strategy

```
┌──────────────────────────────────────────────────────────────┐
│                   PROFILE PROGRESSION                         │
│                                                               │
│   BUILD PHASE              │   TEST PHASE    │   DEPLOY      │
│                            │                 │               │
│   ┌─────────┐              │   ┌─────────┐   │   ┌────────┐  │
│   │ minimal │──▶ ai-friendly ──▶│ runtime │───▶│ strict │  │
│   └─────────┘              │   └─────────┘   │   └────────┘  │
│                            │                 │               │
│   Quick checks             │   Real errors   │   Everything  │
│   during iteration         │   during test   │   for prod    │
└──────────────────────────────────────────────────────────────┘
```

### Profile Details

| Profile | Quando | Cosa Valida | Falsi Positivi |
|---------|--------|-------------|----------------|
| `minimal` | Editing rapido | Solo required | Minimi |
| `ai-friendly` | Durante build | Required + tipi | Bassi |
| `runtime` | Pre-test | Tutto standard | Medi |
| `strict` | Pre-deploy | Tutto + best practices | Alti |

---

## Error Classification

### Priority 1: BLOCKING (must fix)
```javascript
const blockingErrors = [
  "missing_required",      // Campo obbligatorio mancante
  "invalid_node_type",     // Nodo non esiste
  "invalid_connection",    // Connessione rotta
  "invalid_expression",    // Syntax error in expression
  "credential_missing"     // Credenziale richiesta non presente
];
```

### Priority 2: IMPORTANT (should fix)
```javascript
const importantErrors = [
  "type_mismatch",         // Tipo dato sbagliato
  "invalid_value",         // Valore non valido
  "deprecated_property",   // Proprietà deprecata
  "circular_dependency"    // Loop nel workflow
];
```

### Priority 3: WARNING (nice to fix)
```javascript
const warnings = [
  "best_practice",         // Non segue best practice
  "performance",           // Potenziale problema performance
  "security",              // Suggerimento sicurezza
  "unused_node"            // Nodo non connesso
];
```

### Priority 4: INFO (optional)
```javascript
const info = [
  "optimization",          // Possibile ottimizzazione
  "alternative",           // Modo alternativo suggerito
  "documentation"          // Suggerimento documentazione
];
```

---

## Validation Result Format

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "workflowId": "wf-123",
  "validationMode": "node",
  "profile": "ai-friendly",

  "valid": false,

  "summary": {
    "blocking": 1,
    "important": 2,
    "warnings": 3,
    "info": 1
  },

  "errors": [
    {
      "priority": 1,
      "type": "missing_required",
      "nodeId": "node-003",
      "nodeName": "Send Slack Message",
      "property": "channelId",
      "message": "Channel is required",
      "fix": {
        "auto": true,
        "suggestion": "Set channelId to '#general' or use expression",
        "code": "parameters.channelId = { mode: 'name', value: '#general' }"
      }
    }
  ],

  "warnings": [
    {
      "priority": 3,
      "type": "best_practice",
      "nodeId": "node-003",
      "nodeName": "Send Slack Message",
      "message": "Consider adding error handling for rate limits",
      "suggestion": "Add retryOnFail: true to node options"
    }
  ],

  "autoFixable": 1,
  "manualFixRequired": 2
}
```

---

## Auto-Fix Engine

```javascript
const autoFixRules = {
  // Missing required field with default
  "missing_required": async (error, node) => {
    const nodeInfo = await mcp__n8n-mcp__get_node({
      nodeType: node.type.replace('n8n-nodes-base.', 'nodes-base.'),
      detail: "standard"
    });

    const property = nodeInfo.properties.find(p => p.name === error.property);
    if (property && property.default !== undefined) {
      return {
        action: "set_default",
        property: error.property,
        value: property.default
      };
    }
    return null; // No auto-fix available
  },

  // Expression syntax: missing ={{}}
  "invalid_expression": (error, node) => {
    const value = node.parameters[error.property];

    // Pattern: $json.something without ={{}}
    if (value && value.includes('$json') && !value.startsWith('={{')) {
      return {
        action: "wrap_expression",
        property: error.property,
        value: `={{ ${value} }}`
      };
    }

    // Pattern: $node['Name'] without ={{}}
    if (value && value.includes('$node') && !value.startsWith('={{')) {
      return {
        action: "wrap_expression",
        property: error.property,
        value: `={{ ${value} }}`
      };
    }

    return null;
  },

  // Webhook body access: $json.email → $json.body.email
  "webhook_data_access": (error, node, context) => {
    if (context.hasTriggerWebhook) {
      const value = node.parameters[error.property];
      const fixed = value.replace(/\$json\.(?!body)/g, '$json.body.');
      return {
        action: "fix_expression",
        property: error.property,
        value: fixed
      };
    }
    return null;
  },

  // Operator singleValue fix
  "operator_structure": (error, node) => {
    const binaryOps = ['equals', 'notEquals', 'contains', 'greaterThan', 'lessThan'];
    const unaryOps = ['isEmpty', 'isNotEmpty', 'true', 'false'];

    const operator = error.context?.operator;

    if (binaryOps.includes(operator?.operation)) {
      // Remove singleValue for binary operators
      return {
        action: "remove_property",
        path: `${error.property}.operator.singleValue`
      };
    }

    if (unaryOps.includes(operator?.operation)) {
      // Add singleValue: true for unary operators
      return {
        action: "set_property",
        path: `${error.property}.operator.singleValue`,
        value: true
      };
    }

    return null;
  }
};
```

---

## Validation Loop

```javascript
async function validationLoop(nodeConfig, workflowId, maxIterations = 3) {
  let iteration = 0;
  let currentConfig = { ...nodeConfig };

  while (iteration < maxIterations) {
    // Validate
    const result = await validateNode(currentConfig, { workflowId });

    if (result.valid) {
      return {
        success: true,
        config: currentConfig,
        iterations: iteration + 1
      };
    }

    // Try auto-fix for first blocking error
    const blockingError = result.errors.find(e => e.priority === 1);

    if (!blockingError) {
      // No blocking errors, only warnings
      return {
        success: true,
        config: currentConfig,
        warnings: result.warnings,
        iterations: iteration + 1
      };
    }

    const fix = await autoFixRules[blockingError.type]?.(blockingError, currentConfig);

    if (!fix) {
      // No auto-fix available
      return {
        success: false,
        config: currentConfig,
        error: blockingError,
        iterations: iteration + 1,
        action: "manual_fix_required"
      };
    }

    // Apply fix
    currentConfig = applyFix(currentConfig, fix);
    iteration++;
  }

  return {
    success: false,
    config: currentConfig,
    error: "Max iterations reached",
    iterations: maxIterations,
    action: "escalate"
  };
}
```

---

## Signals to Builder/Orchestrator

```javascript
// Validation passed
emit("validation_passed", {
  nodeId: node.id,
  profile: "ai-friendly",
  warnings: warningCount
});

// Validation failed but auto-fixed
emit("validation_fixed", {
  nodeId: node.id,
  originalError: error,
  fix: appliedFix,
  iterations: 2
});

// Validation failed, needs manual fix
emit("validation_failed", {
  nodeId: node.id,
  error: blockingError,
  autoFixAttempted: true,
  suggestion: manualFixSuggestion
});

// Workflow validation complete
emit("workflow_validated", {
  workflowId: workflowId,
  profile: "strict",
  valid: true,
  summary: { blocking: 0, important: 0, warnings: 5 }
});
```

---

## Integration with Other Agents

### With Builder (🟢)
- Riceve richieste di validazione per ogni nodo
- Ritorna risultato con fix applicabili
- Segnala quando escalare

### With Edge Case Hunter (🟠)
- Condivide lista di warning per analisi
- Riceve edge cases da verificare

### With Recovery (🟤)
- Notifica errori critici per checkpoint
- Fornisce stato validazione per recovery
