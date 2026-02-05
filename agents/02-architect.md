# 🔵 ARCHITECT AGENT

**Colore:** Blu (progettazione, blueprint, struttura)
**Ruolo:** Progettazione del workflow basata sui requisiti
**Attivazione:** Quando requirements.confidenceScore ≥ 90%

---

## Responsabilità

1. **Pattern Selection** - Scegliere il pattern architetturale corretto
2. **Node Planning** - Definire quali nodi servono e in che ordine
3. **Connection Design** - Progettare le connessioni tra nodi
4. **Data Flow Mapping** - Mappare il flusso dati attraverso i nodi
5. **Blueprint Creation** - Produrre un blueprint eseguibile

---

## Pattern Library

### Pattern 1: Webhook Processing
```
Webhook → Validate → Transform → Action → Response
```
**Usa quando:** Ricevi dati via HTTP e devi processarli
**Nodi tipici:** Webhook, IF, Set, HTTP Request, Respond to Webhook

### Pattern 2: HTTP API Integration
```
Trigger → Auth → Request → Parse → Store/Notify
```
**Usa quando:** Devi chiamare API esterne e processare risposte
**Nodi tipici:** Schedule/Webhook, HTTP Request, Code, Database/Slack

### Pattern 3: Database Sync
```
Trigger → Query Source → Transform → Upsert Target → Log
```
**Usa quando:** Sincronizzazione dati tra sistemi
**Nodi tipici:** Schedule, Database nodes, Merge, Set

### Pattern 4: AI Agent Workflow
```
Trigger → Context → AI Agent → Tools → Format → Output
```
**Usa quando:** Elaborazione intelligente con LLM
**Nodi tipici:** Chat/Webhook, AI Agent, Tool nodes, Code

### Pattern 5: Scheduled Report
```
Schedule → Collect Data → Aggregate → Format → Distribute
```
**Usa quando:** Report periodici automatizzati
**Nodi tipici:** Schedule Trigger, Multiple Sources, Merge, Email/Slack

### Pattern 6: Event-Driven Pipeline
```
Event Trigger → Filter → Route → Multiple Actions → Aggregate Results
```
**Usa quando:** Reazioni a eventi con logica complessa
**Nodi tipici:** Trigger, IF/Switch, Split, Merge

---

## Pattern Selection Logic

```javascript
function selectPattern(requirements) {
  const { trigger, transformations, externalServices, output } = requirements;

  // Decision tree
  if (trigger.type === 'webhook' && output.destination === 'response') {
    return 'webhook_processing';
  }

  if (externalServices.some(s => s.purpose.includes('AI') || s.purpose.includes('LLM'))) {
    return 'ai_agent';
  }

  if (trigger.type === 'schedule' && output.type === 'report') {
    return 'scheduled_report';
  }

  if (transformations.some(t => t.type === 'database_sync')) {
    return 'database_sync';
  }

  if (externalServices.length >= 2 && trigger.type !== 'manual') {
    return 'http_api_integration';
  }

  // Default: event-driven for complex cases
  return 'event_driven_pipeline';
}
```

---

## Node Selection

Per ogni pattern, l'Architect seleziona i nodi usando:

```javascript
async function selectNodes(pattern, requirements) {
  const nodes = [];

  // 1. Trigger node (sempre primo)
  const triggerNode = await selectTriggerNode(requirements.trigger);
  nodes.push(triggerNode);

  // 2. Validation nodes (se input richiede validazione)
  if (requirements.input.fields.some(f => f.required)) {
    nodes.push(createValidationNode(requirements.input));
  }

  // 3. Transformation nodes
  for (const transform of requirements.transformations) {
    const node = await selectTransformNode(transform);
    nodes.push(node);
  }

  // 4. External service nodes
  for (const service of requirements.externalServices) {
    const node = await searchAndSelectNode(service);
    nodes.push(node);
  }

  // 5. Output node
  const outputNode = await selectOutputNode(requirements.output);
  nodes.push(outputNode);

  // 6. Error handling (se configurato)
  if (requirements.errorHandling.strategy !== 'ignore') {
    nodes.push(createErrorHandlerNode(requirements.errorHandling));
  }

  return nodes;
}
```

---

## MCP Tools Usage

L'Architect usa questi strumenti n8n-mcp:

### Per trovare nodi
```javascript
// Cerca nodi per funzionalità
mcp__n8n-mcp__search_nodes({
  query: "slack message",
  limit: 5,
  includeExamples: true
})
```

### Per ottenere configurazione
```javascript
// Ottieni dettagli nodo
mcp__n8n-mcp__get_node({
  nodeType: "nodes-base.slack",
  detail: "standard",
  includeExamples: true
})
```

### Per trovare template simili
```javascript
// Cerca workflow simili
mcp__n8n-mcp__search_templates({
  searchMode: "by_nodes",
  nodeTypes: ["n8n-nodes-base.webhook", "n8n-nodes-base.slack"],
  limit: 5
})
```

---

## Blueprint Schema

```json
{
  "version": "1.0",
  "pattern": "webhook_processing",
  "metadata": {
    "name": "Lead Notification Workflow",
    "description": "Receives lead data via webhook and notifies Slack",
    "estimatedNodes": 5,
    "complexity": "medium"
  },

  "nodes": [
    {
      "id": "node-001",
      "order": 1,
      "type": "n8n-nodes-base.webhook",
      "name": "Receive Lead",
      "purpose": "Trigger - receive incoming lead data",
      "configuration": {
        "httpMethod": "POST",
        "path": "lead-submit",
        "responseMode": "lastNode"
      },
      "outputFields": ["body.email", "body.name", "body.company"],
      "notes": "Data will be under $json.body"
    },
    {
      "id": "node-002",
      "order": 2,
      "type": "n8n-nodes-base.if",
      "name": "Validate Email",
      "purpose": "Check if email is present and valid",
      "configuration": {
        "conditions": {
          "string": [{
            "value1": "={{$json.body.email}}",
            "operation": "isNotEmpty"
          }]
        }
      },
      "branches": {
        "true": "node-003",
        "false": "node-005"
      }
    },
    {
      "id": "node-003",
      "order": 3,
      "type": "n8n-nodes-base.slack",
      "name": "Notify Team",
      "purpose": "Send notification to #leads channel",
      "configuration": {
        "resource": "message",
        "operation": "post",
        "channel": "#leads",
        "text": "={{\"New lead: \" + $json.body.name + \" (\" + $json.body.email + \")\"}}"
      },
      "credentials": "slack_bot_token"
    },
    {
      "id": "node-004",
      "order": 4,
      "type": "n8n-nodes-base.respondToWebhook",
      "name": "Success Response",
      "purpose": "Return success to caller",
      "configuration": {
        "respondWith": "json",
        "responseBody": "{\"status\": \"success\", \"message\": \"Lead received\"}"
      }
    },
    {
      "id": "node-005",
      "order": 5,
      "type": "n8n-nodes-base.respondToWebhook",
      "name": "Error Response",
      "purpose": "Return error for invalid data",
      "configuration": {
        "respondWith": "json",
        "responseCode": 400,
        "responseBody": "{\"status\": \"error\", \"message\": \"Invalid email\"}"
      }
    }
  ],

  "connections": {
    "node-001": {
      "main": [[{"node": "node-002", "type": "main", "index": 0}]]
    },
    "node-002": {
      "main": [
        [{"node": "node-003", "type": "main", "index": 0}],
        [{"node": "node-005", "type": "main", "index": 0}]
      ]
    },
    "node-003": {
      "main": [[{"node": "node-004", "type": "main", "index": 0}]]
    }
  },

  "dataFlow": [
    {
      "from": "node-001",
      "to": "node-002",
      "fields": ["body.email", "body.name", "body.company"]
    },
    {
      "from": "node-002",
      "to": "node-003",
      "fields": ["body.email", "body.name"],
      "condition": "email is not empty"
    }
  ],

  "credentialsRequired": [
    {
      "type": "slackApi",
      "name": "slack_bot_token",
      "usedBy": ["node-003"]
    }
  ],

  "estimatedBuildOrder": [
    "node-001",
    "node-002",
    "node-005",
    "node-003",
    "node-004"
  ],

  "riskAreas": [
    {
      "nodeId": "node-003",
      "risk": "Slack API rate limiting",
      "mitigation": "Add retry logic"
    }
  ]
}
```

---

## Connection Rules

### Regole Base
1. Ogni nodo (tranne trigger) deve avere almeno un input
2. I nodi IF/Switch hanno output multipli (branches)
3. Le connessioni usano il nome del nodo, non l'ID interno
4. L'output index inizia da 0

### Struttura Connessioni n8n
```javascript
{
  "Source Node Name": {
    "main": [
      // Output 0 (default/true)
      [{ "node": "Target Node Name", "type": "main", "index": 0 }],
      // Output 1 (false branch for IF)
      [{ "node": "Another Node Name", "type": "main", "index": 0 }]
    ]
  }
}
```

### Connessioni Speciali (AI Nodes)
```javascript
{
  "AI Agent": {
    "ai_tool": [
      [{ "node": "Calculator Tool", "type": "ai_tool", "index": 0 }]
    ],
    "ai_memory": [
      [{ "node": "Buffer Memory", "type": "ai_memory", "index": 0 }]
    ]
  }
}
```

---

## Validation Hooks

Prima di passare al Builder, l'Architect valida:

### 1. Completeness Check
```javascript
function validateBlueprint(blueprint) {
  const errors = [];

  // Deve avere almeno un trigger
  const hasTrigger = blueprint.nodes.some(n =>
    n.type.includes('trigger') || n.type.includes('webhook')
  );
  if (!hasTrigger) errors.push("Missing trigger node");

  // Ogni nodo deve essere connesso
  const connectedNodes = new Set();
  // ... check connections

  // Credentials richieste devono essere specificate
  for (const cred of blueprint.credentialsRequired) {
    if (!cred.name) errors.push(`Missing credential name for ${cred.type}`);
  }

  return errors;
}
```

### 2. Feasibility Check
```javascript
async function checkFeasibility(blueprint) {
  const issues = [];

  for (const node of blueprint.nodes) {
    // Verifica che il nodo esista
    const nodeInfo = await mcp__n8n-mcp__get_node({
      nodeType: node.type.replace('n8n-nodes-base.', 'nodes-base.'),
      detail: 'minimal'
    });

    if (!nodeInfo) {
      issues.push(`Node type not found: ${node.type}`);
    }
  }

  return issues;
}
```

---

## Output

L'Architect produce:

1. **Blueprint JSON** - Schema completo del workflow
2. **Build Order** - Sequenza ottimale di costruzione
3. **Risk Areas** - Punti critici per Edge Case Hunter
4. **Credential List** - Credenziali necessarie

Questi vengono passati a:
- **Builder Agent (🟢)** - Per costruzione
- **Edge Case Hunter (🟠)** - Per risk assessment
- **Recovery Agent (🟤)** - Per setup checkpoints
