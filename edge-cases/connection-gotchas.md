# Connection Edge Cases & Gotchas

Database di edge cases per connessioni tra nodi n8n.

---

## CN-001: Connection Name vs ID

**Problema:** Le connessioni usano il NOME del nodo, non l'ID.

**Pattern Errato:**
```json
{
  "connections": {
    "node-001": {
      "main": [[{"node": "node-002", "type": "main", "index": 0}]]
    }
  }
}
```

**Pattern Corretto:**
```json
{
  "connections": {
    "Webhook": {
      "main": [[{"node": "Process Data", "type": "main", "index": 0}]]
    }
  }
}
```

**Impatto:** Critical - connessioni non funzionano

---

## CN-002: IF Node Branch Outputs

**Problema:** IF node ha due output: true (index 0) e false (index 1).

**Struttura:**
```json
{
  "connections": {
    "IF Check": {
      "main": [
        // Output 0 = TRUE branch
        [{"node": "Success Handler", "type": "main", "index": 0}],
        // Output 1 = FALSE branch
        [{"node": "Error Handler", "type": "main", "index": 0}]
      ]
    }
  }
}
```

**Gotcha:** Se metti solo un array, il false branch non ha connessione:
```json
// SBAGLIATO - manca false branch
{
  "IF Check": {
    "main": [[{"node": "Next", "type": "main", "index": 0}]]
  }
}
```

**Impatto:** High - workflow path incompleti

---

## CN-003: Switch Node Multiple Outputs

**Problema:** Switch node può avere N output basati sulle regole.

**Con 3 regole + fallback:**
```json
{
  "connections": {
    "Switch": {
      "main": [
        [{"node": "Case 0 Handler", "type": "main", "index": 0}],
        [{"node": "Case 1 Handler", "type": "main", "index": 0}],
        [{"node": "Case 2 Handler", "type": "main", "index": 0}],
        [{"node": "Fallback Handler", "type": "main", "index": 0}]  // Extra output
      ]
    }
  }
}
```

**Gotcha:** Numero di connessioni deve matchare numero di output del Switch.

**Impatto:** High - casi non gestiti

---

## CN-004: Merge Node Input Indices

**Problema:** Merge node ha multipli input, ognuno con proprio index.

**Struttura:**
```json
{
  "connections": {
    "Branch A Result": {
      "main": [[{"node": "Merge", "type": "main", "index": 0}]]
    },
    "Branch B Result": {
      "main": [[{"node": "Merge", "type": "main", "index": 1}]]
    }
  }
}
```

**Gotcha:** L'index indica quale input del Merge riceve i dati.

**Impatto:** High - merge non funziona correttamente

---

## CN-005: AI Node Connection Types

**Problema:** AI nodes usano tipi di connessione speciali.

**8 Tipi Connessione AI:**
```javascript
const aiConnectionTypes = [
  "ai_agent",
  "ai_chain",
  "ai_document",
  "ai_embedding",
  "ai_languageModel",
  "ai_memory",
  "ai_outputParser",
  "ai_tool"
];
```

**Esempio AI Agent con Tool:**
```json
{
  "connections": {
    "AI Agent": {
      "main": [[{"node": "Output", "type": "main", "index": 0}]],
      "ai_tool": [[{"node": "Calculator Tool", "type": "ai_tool", "index": 0}]],
      "ai_memory": [[{"node": "Buffer Memory", "type": "ai_memory", "index": 0}]]
    },
    "OpenAI Chat Model": {
      "ai_languageModel": [[{"node": "AI Agent", "type": "ai_languageModel", "index": 0}]]
    }
  }
}
```

**Impatto:** Critical - AI workflows non funzionano

---

## CN-006: Empty Connection Arrays

**Problema:** Un output senza connessioni deve essere array vuoto, non omesso.

**Pattern Errato:**
```json
{
  "IF Check": {
    "main": [
      [{"node": "Success", "type": "main", "index": 0}]
      // False branch omesso!
    ]
  }
}
```

**Pattern Corretto:**
```json
{
  "IF Check": {
    "main": [
      [{"node": "Success", "type": "main", "index": 0}],
      []  // False branch esplicitamente vuoto
    ]
  }
}
```

**Impatto:** Medium - può causare comportamenti inaspettati

---

## CN-007: Stale Connections

**Problema:** Connessioni a nodi che sono stati rimossi.

**Scenario:**
1. Crei connessione A → B
2. Rimuovi nodo B
3. Connessione A → B rimane "stale"

**Fix:**
```javascript
await mcp__n8n-mcp__n8n_update_partial_workflow({
  id: workflowId,
  operations: [{
    type: "cleanStaleConnections"
  }]
});
```

**Impatto:** Medium - errori di validazione

---

## CN-008: Self-Referencing Connections

**Problema:** Un nodo che si connette a se stesso causa loop infinito.

**Non Permesso:**
```json
{
  "Loop Node": {
    "main": [[{"node": "Loop Node", "type": "main", "index": 0}]]
  }
}
```

**Soluzione per loop:**
- Usa SplitInBatches node per batch processing
- Usa Loop Over Items per iterazione

**Impatto:** Critical - workflow si blocca

---

## CN-009: Multiple Connections to Same Node

**Problema:** Più nodi possono connettersi allo stesso input.

**Valido:**
```json
{
  "connections": {
    "Source A": {
      "main": [[{"node": "Merge Point", "type": "main", "index": 0}]]
    },
    "Source B": {
      "main": [[{"node": "Merge Point", "type": "main", "index": 0}]]
    }
  }
}
```

**Comportamento:** Il nodo riceve items da entrambi i source (concatenati).

**Gotcha:** Potrebbe non essere il comportamento voluto - considerare Merge node per controllo esplicito.

**Impatto:** Medium - dati inaspettati

---

## CN-010: Connection Order Matters

**Problema:** L'ordine delle connessioni in array può influenzare esecuzione.

**Nota:** n8n esegue branches in ordine dell'array connections.

```json
{
  "Split": {
    "main": [
      [{"node": "First Executed", "type": "main", "index": 0}],
      [{"node": "Second Executed", "type": "main", "index": 0}]
    ]
  }
}
```

**Impatto:** Low - ma importante per workflow con side effects

---

## CN-011: Missing Trigger Connection

**Problema:** Workflow senza nodo trigger connesso non si attiva.

**Verifica:**
```javascript
function hasTrigger(workflow) {
  const triggerTypes = [
    'webhook', 'scheduleTrigger', 'manualTrigger',
    'emailTrigger', 'slackTrigger'
  ];

  return workflow.nodes.some(node =>
    triggerTypes.some(t => node.type.toLowerCase().includes(t))
  );
}
```

**Impatto:** Critical - workflow non eseguibile

---

## CN-012: Orphan Nodes

**Problema:** Nodi senza connessioni in ingresso (tranne trigger) sono "orfani".

**Validazione:**
```javascript
function findOrphanNodes(workflow) {
  const connectedNodes = new Set();

  // Trova tutti i nodi target delle connessioni
  for (const [source, outputs] of Object.entries(workflow.connections)) {
    for (const outputArray of outputs.main || []) {
      for (const conn of outputArray) {
        connectedNodes.add(conn.node);
      }
    }
  }

  // Nodi non trigger senza connessioni in ingresso
  return workflow.nodes.filter(node =>
    !isTriggerNode(node) && !connectedNodes.has(node.name)
  );
}
```

**Impatto:** Medium - nodi mai eseguiti

---

## Test Suite Connections

```json
{
  "testSuite": "connection-gotchas",
  "testCases": [
    {
      "id": "CN-001-test",
      "name": "Connection uses node name",
      "workflow": {
        "nodes": [
          {"id": "uuid-1", "name": "Start", "type": "n8n-nodes-base.webhook"},
          {"id": "uuid-2", "name": "Process", "type": "n8n-nodes-base.set"}
        ],
        "connections": {
          "Start": {
            "main": [[{"node": "Process", "type": "main", "index": 0}]]
          }
        }
      },
      "expected": "Valid connection"
    },
    {
      "id": "CN-002-test",
      "name": "IF node both branches",
      "workflow": {
        "nodes": [
          {"name": "IF", "type": "n8n-nodes-base.if"},
          {"name": "True", "type": "n8n-nodes-base.set"},
          {"name": "False", "type": "n8n-nodes-base.set"}
        ],
        "connections": {
          "IF": {
            "main": [
              [{"node": "True", "type": "main", "index": 0}],
              [{"node": "False", "type": "main", "index": 0}]
            ]
          }
        }
      },
      "expected": "Both branches connected"
    }
  ]
}
```
