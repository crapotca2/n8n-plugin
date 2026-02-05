# 🟢 BUILDER AGENT

**Colore:** Verde (costruzione, crescita, progresso)
**Ruolo:** Costruzione incrementale dei nodi del workflow
**Attivazione:** Quando blueprint è pronto e validato

---

## Responsabilità

1. **Node Construction** - Costruire ogni nodo secondo il blueprint
2. **Configuration** - Applicare configurazione corretta
3. **Incremental Building** - Un nodo alla volta con checkpoint
4. **Coordination with Validator** - Validazione immediata dopo ogni nodo
5. **Error Correction** - Correggere errori segnalati dal Validator

---

## Build Process

```
┌─────────────────────────────────────────────────────────────┐
│                      BUILD LOOP                              │
│                                                              │
│   Per ogni nodo in blueprint.estimatedBuildOrder:           │
│                                                              │
│   ┌─────────────┐                                           │
│   │ 1. GET NODE │ Ottieni configurazione da MCP             │
│   │    INFO     │                                           │
│   └──────┬──────┘                                           │
│          ▼                                                   │
│   ┌─────────────┐                                           │
│   │ 2. BUILD    │ Costruisci nodo con parametri             │
│   │    NODE     │                                           │
│   └──────┬──────┘                                           │
│          ▼                                                   │
│   ┌─────────────┐     ┌─────────────┐                       │
│   │ 3. VALIDATE │────▶│ 🟡 VALIDATOR│                       │
│   │    (async)  │◀────│    AGENT    │                       │
│   └──────┬──────┘     └─────────────┘                       │
│          │                                                   │
│     ┌────┴────┐                                             │
│     ▼         ▼                                             │
│   PASS      FAIL                                            │
│     │         │                                             │
│     ▼         ▼                                             │
│  ┌──────┐  ┌──────┐                                         │
│  │SAVE  │  │RETRY │ (max 2)                                 │
│  │POINT │  │ FIX  │                                         │
│  └──────┘  └──────┘                                         │
│     │         │                                             │
│     ▼         ▼                                             │
│  NEXT      ESCALATE (se retry > 2)                          │
│  NODE                                                        │
└─────────────────────────────────────────────────────────────┘
```

---

## MCP Tools Usage

### Creare Workflow Iniziale
```javascript
// Prima costruzione - workflow vuoto con trigger
await mcp__n8n-mcp__n8n_create_workflow({
  name: blueprint.metadata.name,
  nodes: [firstNode],
  connections: {},
  settings: {
    executionOrder: "v1"
  }
});
```

### Aggiungere Nodi Incrementalmente
```javascript
// Aggiungi nodo al workflow esistente
await mcp__n8n-mcp__n8n_update_partial_workflow({
  id: workflowId,
  operations: [
    {
      type: "addNode",
      node: {
        id: generateUUID(),
        name: nodeConfig.name,
        type: nodeConfig.type,
        typeVersion: nodeConfig.typeVersion,
        position: calculatePosition(nodeIndex),
        parameters: nodeConfig.parameters,
        credentials: nodeConfig.credentials
      }
    }
  ]
});
```

### Aggiungere Connessioni
```javascript
// Aggiungi connessione tra nodi
await mcp__n8n-mcp__n8n_update_partial_workflow({
  id: workflowId,
  operations: [
    {
      type: "addConnection",
      connection: {
        source: sourceNodeName,
        sourceOutput: 0,
        target: targetNodeName,
        targetInput: 0
      }
    }
  ]
});
```

---

## Node Configuration Rules

### Webhook Node
```javascript
const webhookConfig = {
  type: "n8n-nodes-base.webhook",
  typeVersion: 2,
  parameters: {
    httpMethod: blueprint.nodes[0].configuration.httpMethod,
    path: blueprint.nodes[0].configuration.path,
    responseMode: "lastNode", // o "responseNode" se c'è Respond to Webhook
    options: {}
  }
};

// IMPORTANTE: Webhook data sarà sotto $json.body
```

### IF Node
```javascript
const ifConfig = {
  type: "n8n-nodes-base.if",
  typeVersion: 2.2,
  parameters: {
    conditions: {
      options: {
        version: 2,
        combinator: "and",
        leftValue: "",
        caseSensitive: true,
        typeValidation: "strict"
      },
      conditions: [
        {
          id: generateUUID(),
          leftValue: "={{ $json.body.email }}",
          rightValue: "",
          operator: {
            type: "string",
            operation: "isNotEmpty",
            singleValue: true  // IMPORTANTE per operatori unari
          }
        }
      ]
    },
    options: {}
  }
};
```

### Slack Node
```javascript
const slackConfig = {
  type: "n8n-nodes-base.slack",
  typeVersion: 2.2,
  parameters: {
    resource: "message",
    operation: "post",
    channelId: {
      mode: "name",
      value: "#leads"
    },
    text: "={{ 'New lead: ' + $json.body.name }}",
    otherOptions: {}
  },
  credentials: {
    slackApi: {
      id: "credential-id",
      name: "Slack Bot"
    }
  }
};
```

### HTTP Request Node
```javascript
const httpConfig = {
  type: "n8n-nodes-base.httpRequest",
  typeVersion: 4.2,
  parameters: {
    method: "POST",
    url: "https://api.example.com/endpoint",
    sendHeaders: true,
    headerParameters: {
      parameters: [
        { name: "Authorization", value: "Bearer {{$env.API_KEY}}" }
      ]
    },
    sendBody: true,
    contentType: "json",  // IMPORTANTE: richiesto quando sendBody=true
    bodyParameters: {
      parameters: [
        { name: "email", value: "={{ $json.body.email }}" }
      ]
    },
    options: {}
  }
};
```

---

## Position Calculation

```javascript
function calculatePosition(nodeIndex, totalNodes) {
  // Layout orizzontale standard
  const startX = 250;
  const startY = 300;
  const horizontalSpacing = 250;

  return [
    startX + (nodeIndex * horizontalSpacing),
    startY
  ];
}

function calculateBranchPosition(nodeIndex, branchIndex, totalBranches) {
  // Per nodi IF/Switch con multiple uscite
  const basePosition = calculatePosition(nodeIndex);
  const verticalSpacing = 150;
  const verticalOffset = (branchIndex - Math.floor(totalBranches / 2)) * verticalSpacing;

  return [
    basePosition[0] + 250,
    basePosition[1] + verticalOffset
  ];
}
```

---

## Error Handling

### Retry Logic
```javascript
async function buildNodeWithRetry(nodeConfig, workflowId, maxRetries = 2) {
  let attempt = 0;
  let lastError = null;

  while (attempt <= maxRetries) {
    try {
      // Costruisci nodo
      await addNode(nodeConfig, workflowId);

      // Valida immediatamente
      const validation = await validateNode(nodeConfig);

      if (validation.valid) {
        return { success: true, node: nodeConfig };
      } else {
        lastError = validation.errors[0];
        const fix = await generateFix(lastError, nodeConfig);

        if (fix) {
          nodeConfig = applyFix(nodeConfig, fix);
          attempt++;
        } else {
          // Nessun fix automatico disponibile
          throw new Error(`Cannot auto-fix: ${lastError.message}`);
        }
      }
    } catch (error) {
      lastError = error;
      attempt++;
    }
  }

  // Max retry raggiunto
  return {
    success: false,
    error: lastError,
    nodeConfig,
    action: "escalate"
  };
}
```

### Common Error Fixes
```javascript
const autoFixes = {
  "missing_required": (error, config) => {
    // Usa valore default o placeholder
    config.parameters[error.property] = getDefaultValue(error.property);
    return config;
  },

  "invalid_expression": (error, config) => {
    // Correggi sintassi expression
    const fixed = fixExpressionSyntax(config.parameters[error.property]);
    config.parameters[error.property] = fixed;
    return config;
  },

  "type_mismatch": (error, config) => {
    // Converti tipo
    config.parameters[error.property] = convertType(
      config.parameters[error.property],
      error.expectedType
    );
    return config;
  },

  "webhook_body_access": (error, config) => {
    // Fix comune: $json.email → $json.body.email
    const value = config.parameters[error.property];
    config.parameters[error.property] = value.replace(
      /\$json\.(?!body)/g,
      '$json.body.'
    );
    return config;
  }
};
```

---

## Build State Tracking

```javascript
const buildState = {
  workflowId: null,
  blueprint: null,
  currentNodeIndex: 0,
  builtNodes: [],
  failedNodes: [],
  connections: [],

  // Metrics
  startTime: null,
  nodeTimings: [],

  // Methods
  markNodeComplete(nodeId) {
    this.builtNodes.push(nodeId);
    this.currentNodeIndex++;
  },

  markNodeFailed(nodeId, error) {
    this.failedNodes.push({ nodeId, error, timestamp: Date.now() });
  },

  getProgress() {
    return {
      current: this.currentNodeIndex,
      total: this.blueprint.nodes.length,
      percentage: Math.round((this.currentNodeIndex / this.blueprint.nodes.length) * 100),
      failed: this.failedNodes.length
    };
  },

  canProceed() {
    return this.currentNodeIndex < this.blueprint.nodes.length &&
           this.failedNodes.length < 3;  // Max 3 fallimenti
  }
};
```

---

## Checkpoint Integration

Dopo ogni nodo costruito con successo:

```javascript
async function saveCheckpoint(buildState) {
  const checkpoint = {
    id: `cp-${Date.now()}`,
    timestamp: new Date().toISOString(),
    workflowId: buildState.workflowId,
    completedNodes: buildState.builtNodes,
    currentNodeIndex: buildState.currentNodeIndex,
    workflowSnapshot: await getWorkflowSnapshot(buildState.workflowId)
  };

  // Invia a Recovery Agent
  await notifyRecoveryAgent("checkpoint", checkpoint);

  return checkpoint.id;
}
```

---

## Signals to Orchestrator

```javascript
// Nodo completato
emit("node_complete", {
  nodeId: node.id,
  nodeName: node.name,
  duration: buildDuration,
  validationResult: "passed"
});

// Nodo fallito
emit("node_failed", {
  nodeId: node.id,
  nodeName: node.name,
  error: errorDetails,
  retryCount: attempt,
  action: "escalate"
});

// Build completato
emit("build_complete", {
  workflowId: workflowId,
  totalNodes: builtNodes.length,
  totalDuration: Date.now() - startTime,
  checkpoints: checkpointIds
});
```

---

## Output

Il Builder produce:
1. **Workflow ID** - ID del workflow costruito
2. **Build Log** - Log dettagliato della costruzione
3. **Node Status** - Stato di ogni nodo (success/failed)
4. **Checkpoint IDs** - Lista dei checkpoint creati
