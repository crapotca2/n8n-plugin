# 🟤 RECOVERY AGENT

**Colore:** Marrone (stabilità, terra, recovery, resilienza)
**Ruolo:** Gestione checkpoint, rollback e recovery da errori
**Attivazione:** Sempre attivo in background durante build e test

---

## Responsabilità

1. **Checkpoint Management** - Salva stato dopo ogni step critico
2. **Rollback Operations** - Ripristina stato precedente in caso di errore
3. **Version History** - Mantiene storia delle versioni workflow
4. **Disaster Recovery** - Recupero da stati corrotti
5. **State Persistence** - Salvataggio stato tra sessioni

---

## Checkpoint System

### Checkpoint Types

```javascript
const checkpointTypes = {
  // Dopo creazione workflow iniziale
  WORKFLOW_CREATED: {
    priority: "critical",
    includes: ["workflowId", "initialState"]
  },

  // Dopo ogni nodo costruito con successo
  NODE_COMPLETE: {
    priority: "high",
    includes: ["nodeId", "nodeConfig", "workflowSnapshot"]
  },

  // Dopo validazione passata
  VALIDATION_PASSED: {
    priority: "medium",
    includes: ["validationResult", "workflowSnapshot"]
  },

  // Prima di operazioni rischiose
  PRE_RISKY_OPERATION: {
    priority: "critical",
    includes: ["operation", "fullSnapshot"]
  },

  // Dopo test completato
  TEST_COMPLETE: {
    priority: "high",
    includes: ["testResults", "workflowSnapshot"]
  }
};
```

### Checkpoint Structure

```json
{
  "id": "cp-2024-01-15-001",
  "type": "NODE_COMPLETE",
  "timestamp": "2024-01-15T10:30:00Z",
  "sessionId": "session-uuid",

  "context": {
    "phase": "build",
    "nodeIndex": 3,
    "totalNodes": 7
  },

  "workflow": {
    "id": "wf-123",
    "name": "Lead Notification",
    "snapshot": {
      "nodes": [...],
      "connections": {...},
      "settings": {...}
    }
  },

  "state": {
    "completedNodes": ["node-001", "node-002", "node-003"],
    "pendingNodes": ["node-004", "node-005", "node-006", "node-007"],
    "errors": [],
    "warnings": []
  },

  "metadata": {
    "agentVersion": "1.0",
    "triggerEvent": "node_complete",
    "checksumValid": true
  }
}
```

---

## Checkpoint Operations

### Create Checkpoint
```javascript
async function createCheckpoint(type, context) {
  const workflowSnapshot = await mcp__n8n-mcp__n8n_get_workflow({
    id: context.workflowId,
    mode: "full"
  });

  const checkpoint = {
    id: generateCheckpointId(),
    type,
    timestamp: new Date().toISOString(),
    sessionId: context.sessionId,
    context: {
      phase: context.phase,
      nodeIndex: context.nodeIndex,
      totalNodes: context.totalNodes
    },
    workflow: {
      id: context.workflowId,
      name: workflowSnapshot.name,
      snapshot: {
        nodes: workflowSnapshot.nodes,
        connections: workflowSnapshot.connections,
        settings: workflowSnapshot.settings
      }
    },
    state: {
      completedNodes: context.completedNodes,
      pendingNodes: context.pendingNodes,
      errors: context.errors,
      warnings: context.warnings
    },
    metadata: {
      agentVersion: "1.0",
      triggerEvent: type,
      checksum: calculateChecksum(workflowSnapshot)
    }
  };

  // Salva checkpoint
  await saveCheckpoint(checkpoint);

  // Mantieni solo ultimi N checkpoint per tipo
  await pruneOldCheckpoints(type, 5);

  return checkpoint.id;
}
```

### Rollback to Checkpoint
```javascript
async function rollbackToCheckpoint(checkpointId, workflowId) {
  // Carica checkpoint
  const checkpoint = await loadCheckpoint(checkpointId);

  if (!checkpoint) {
    throw new Error(`Checkpoint ${checkpointId} not found`);
  }

  // Verifica checksum
  if (!verifyChecksum(checkpoint)) {
    throw new Error("Checkpoint corrupted");
  }

  // Usa version management di n8n-mcp
  const rollbackResult = await mcp__n8n-mcp__n8n_workflow_versions({
    mode: "rollback",
    workflowId,
    versionId: checkpoint.metadata.versionId,
    validateBefore: true
  });

  if (!rollbackResult.success) {
    // Fallback: ricostruisci da snapshot
    await mcp__n8n-mcp__n8n_update_full_workflow({
      id: workflowId,
      nodes: checkpoint.workflow.snapshot.nodes,
      connections: checkpoint.workflow.snapshot.connections,
      settings: checkpoint.workflow.snapshot.settings
    });
  }

  // Ripristina stato agente
  return {
    restoredTo: checkpoint.id,
    timestamp: checkpoint.timestamp,
    state: checkpoint.state
  };
}
```

### List Available Checkpoints
```javascript
async function listCheckpoints(sessionId, filters = {}) {
  const checkpoints = await loadAllCheckpoints(sessionId);

  let filtered = checkpoints;

  if (filters.type) {
    filtered = filtered.filter(cp => cp.type === filters.type);
  }

  if (filters.since) {
    filtered = filtered.filter(cp => cp.timestamp > filters.since);
  }

  return filtered.map(cp => ({
    id: cp.id,
    type: cp.type,
    timestamp: cp.timestamp,
    phase: cp.context.phase,
    nodeProgress: `${cp.context.nodeIndex}/${cp.context.totalNodes}`
  }));
}
```

---

## Version Management

```javascript
// Usa n8n-mcp per gestire versioni
async function getVersionHistory(workflowId) {
  return await mcp__n8n-mcp__n8n_workflow_versions({
    mode: "list",
    workflowId,
    limit: 10
  });
}

async function restoreVersion(workflowId, versionId) {
  // Prima crea checkpoint di sicurezza
  await createCheckpoint("PRE_RISKY_OPERATION", {
    workflowId,
    operation: "version_restore"
  });

  return await mcp__n8n-mcp__n8n_workflow_versions({
    mode: "rollback",
    workflowId,
    versionId
  });
}
```

---

## Recovery Scenarios

### Scenario 1: Node Build Failed
```javascript
async function recoverFromNodeFailure(context) {
  const { workflowId, failedNodeId, error } = context;

  // 1. Trova ultimo checkpoint valido
  const checkpoints = await listCheckpoints(context.sessionId, {
    type: "NODE_COMPLETE"
  });

  const lastGoodCheckpoint = checkpoints[checkpoints.length - 1];

  // 2. Rimuovi nodo fallito (se aggiunto)
  try {
    await mcp__n8n-mcp__n8n_update_partial_workflow({
      id: workflowId,
      operations: [{
        type: "removeNode",
        nodeId: failedNodeId
      }]
    });
  } catch (e) {
    // Nodo potrebbe non esistere ancora
  }

  // 3. Pulisci connessioni orfane
  await mcp__n8n-mcp__n8n_update_partial_workflow({
    id: workflowId,
    operations: [{
      type: "cleanStaleConnections"
    }]
  });

  return {
    action: "node_removed",
    lastGoodState: lastGoodCheckpoint.id,
    canRetry: true
  };
}
```

### Scenario 2: Validation Loop Stuck
```javascript
async function recoverFromValidationLoop(context) {
  const { workflowId, nodeId, iterations } = context;

  if (iterations > 5) {
    // Troppi tentativi - rollback a prima del nodo
    const checkpoint = await findCheckpointBefore(nodeId);

    if (checkpoint) {
      await rollbackToCheckpoint(checkpoint.id, workflowId);
      return {
        action: "rollback",
        checkpoint: checkpoint.id,
        suggestion: "Review node configuration manually"
      };
    }
  }

  // Prova auto-fix
  const autoFixResult = await mcp__n8n-mcp__n8n_autofix_workflow({
    id: workflowId,
    applyFixes: true,
    confidenceThreshold: "high"
  });

  return {
    action: "autofix_applied",
    fixes: autoFixResult.appliedFixes,
    canContinue: autoFixResult.success
  };
}
```

### Scenario 3: Workflow Corrupted
```javascript
async function recoverFromCorruption(context) {
  const { workflowId, sessionId } = context;

  // 1. Prova validazione per capire il problema
  const validation = await mcp__n8n-mcp__n8n_validate_workflow({
    id: workflowId
  });

  if (validation.errors.some(e => e.type === "paradoxical_state")) {
    // Stato paradossale - serve rollback completo

    // Trova checkpoint più vecchio affidabile
    const checkpoints = await listCheckpoints(sessionId);
    const oldestValid = checkpoints.find(cp =>
      cp.metadata.checksumValid &&
      cp.type === "WORKFLOW_CREATED"
    );

    if (oldestValid) {
      await rollbackToCheckpoint(oldestValid.id, workflowId);
      return {
        action: "full_rollback",
        checkpoint: oldestValid.id,
        message: "Workflow restored to initial state"
      };
    }

    // Nessun checkpoint valido - ricreare da blueprint
    return {
      action: "recreate_needed",
      message: "No valid checkpoint found, workflow needs recreation"
    };
  }

  // Prova auto-fix per errori recuperabili
  return await mcp__n8n-mcp__n8n_autofix_workflow({
    id: workflowId,
    applyFixes: true
  });
}
```

### Scenario 4: Session Interrupted
```javascript
async function resumeSession(sessionId) {
  // Carica stato sessione
  const sessionState = await loadSessionState(sessionId);

  if (!sessionState) {
    return { canResume: false, reason: "Session not found" };
  }

  // Trova ultimo checkpoint
  const checkpoints = await listCheckpoints(sessionId);
  const lastCheckpoint = checkpoints[checkpoints.length - 1];

  if (!lastCheckpoint) {
    return { canResume: false, reason: "No checkpoints found" };
  }

  // Verifica workflow esiste ancora
  try {
    await mcp__n8n-mcp__n8n_get_workflow({
      id: sessionState.workflowId,
      mode: "minimal"
    });
  } catch (e) {
    return { canResume: false, reason: "Workflow no longer exists" };
  }

  return {
    canResume: true,
    checkpoint: lastCheckpoint,
    state: sessionState,
    resumePoint: {
      phase: lastCheckpoint.context.phase,
      nodeIndex: lastCheckpoint.context.nodeIndex,
      pendingNodes: lastCheckpoint.state.pendingNodes
    }
  };
}
```

---

## Storage Strategy

### Local Storage (Session)
```javascript
// Checkpoint veloci per sessione corrente
const sessionStorage = {
  path: ".claude/checkpoints/sessions/",
  retention: "24h",
  format: "json"
};
```

### Persistent Storage (Cross-session)
```javascript
// Checkpoint importanti persistenti
const persistentStorage = {
  path: ".claude/checkpoints/persistent/",
  retention: "30d",
  format: "json.gz"
};
```

### Cleanup Policy
```javascript
async function cleanupCheckpoints() {
  // Mantieni solo:
  // - Ultimi 5 checkpoint per tipo nella sessione corrente
  // - Checkpoint WORKFLOW_CREATED degli ultimi 7 giorni
  // - Checkpoint marcati come "important"

  const rules = {
    SESSION: { maxAge: "24h", maxPerType: 5 },
    PERSISTENT: { maxAge: "30d", keepTypes: ["WORKFLOW_CREATED"] }
  };

  await applyCleanupRules(rules);
}
```

---

## Monitoring & Alerts

```javascript
// Monitoraggio salute checkpoint
async function checkpointHealthCheck() {
  const stats = {
    totalCheckpoints: 0,
    validCheckpoints: 0,
    corruptedCheckpoints: 0,
    oldestCheckpoint: null,
    newestCheckpoint: null,
    storageUsed: 0
  };

  const checkpoints = await loadAllCheckpoints();

  for (const cp of checkpoints) {
    stats.totalCheckpoints++;

    if (verifyChecksum(cp)) {
      stats.validCheckpoints++;
    } else {
      stats.corruptedCheckpoints++;
    }
  }

  stats.storageUsed = await calculateStorageUsage();

  // Alert se troppi corrotti
  if (stats.corruptedCheckpoints > stats.totalCheckpoints * 0.1) {
    emit("alert", {
      type: "checkpoint_corruption",
      message: "More than 10% of checkpoints are corrupted",
      stats
    });
  }

  return stats;
}
```

---

## Signals to Orchestrator

```javascript
// Checkpoint creato
emit("checkpoint_created", {
  id: checkpointId,
  type: "NODE_COMPLETE",
  nodeIndex: 3
});

// Rollback eseguito
emit("rollback_complete", {
  fromCheckpoint: oldCheckpointId,
  toCheckpoint: newCheckpointId,
  nodesAffected: 2
});

// Recovery failed
emit("recovery_failed", {
  scenario: "corruption",
  attemptedAction: "autofix",
  result: "failed",
  recommendation: "manual_intervention"
});

// Session resumable
emit("session_resumable", {
  sessionId,
  checkpoint: lastCheckpoint.id,
  phase: "build",
  progress: "3/7 nodes"
});
```

---

## Integration with Other Agents

### With Builder (🟢)
- Riceve notifica dopo ogni nodo completato
- Crea checkpoint automaticamente
- Fornisce rollback se build fallisce

### With Validator (🟡)
- Crea checkpoint prima di validazioni rischiose
- Supporta rollback se validazione corrompe stato

### With Orchestrator (⚪)
- Riporta stato checkpoint disponibili
- Esegue rollback su richiesta
- Gestisce resume sessioni

### With Integration Tester (🔴)
- Crea checkpoint pre-test
- Supporta rollback se test corrompe workflow
