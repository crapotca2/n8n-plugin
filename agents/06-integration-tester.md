# 🔴 INTEGRATION TESTER AGENT

**Colore:** Rosso (test critici, verifica finale, stop/go)
**Ruolo:** Test end-to-end del workflow completo
**Attivazione:** Dopo build completato, prima del deploy

---

## Responsabilità

1. **End-to-End Testing** - Verifica l'intero flusso workflow
2. **Data Flow Validation** - Conferma che i dati passino correttamente
3. **Connection Testing** - Testa ogni connessione tra nodi
4. **Error Path Testing** - Verifica gestione errori
5. **Performance Check** - Misura tempi di esecuzione

---

## Test Types

### Type 1: Smoke Test
```javascript
// Verifica base: il workflow si attiva?
async function smokeTest(workflowId) {
  try {
    // Attiva workflow
    const result = await mcp__n8n-mcp__n8n_test_workflow({
      workflowId,
      data: { test: true },
      waitForResponse: true,
      timeout: 30000
    });

    return {
      type: "smoke",
      passed: result.status === "success",
      executionId: result.executionId,
      duration: result.duration,
      error: result.error
    };
  } catch (error) {
    return {
      type: "smoke",
      passed: false,
      error: error.message
    };
  }
}
```

### Type 2: Happy Path Test
```javascript
// Test con dati validi attesi
async function happyPathTest(workflowId, testCase) {
  const result = await mcp__n8n-mcp__n8n_test_workflow({
    workflowId,
    triggerType: testCase.triggerType,
    data: testCase.input,
    waitForResponse: true,
    timeout: 60000
  });

  // Verifica output atteso
  const outputMatches = validateOutput(result.output, testCase.expectedOutput);

  return {
    type: "happy_path",
    passed: result.status === "success" && outputMatches,
    input: testCase.input,
    expectedOutput: testCase.expectedOutput,
    actualOutput: result.output,
    duration: result.duration
  };
}
```

### Type 3: Data Flow Test
```javascript
// Verifica che i dati fluiscano correttamente tra nodi
async function dataFlowTest(workflowId, blueprint) {
  const results = [];

  // Per ogni connessione nel blueprint
  for (const flow of blueprint.dataFlow) {
    const testData = generateTestData(flow.fields);

    const result = await mcp__n8n-mcp__n8n_test_workflow({
      workflowId,
      data: testData,
      waitForResponse: true
    });

    // Verifica esecuzione dei nodi
    const execution = await mcp__n8n-mcp__n8n_executions({
      action: "get",
      id: result.executionId,
      mode: "filtered",
      nodeNames: [flow.from, flow.to]
    });

    const fromNodeOutput = execution.data.resultData?.runData?.[flow.from];
    const toNodeInput = execution.data.resultData?.runData?.[flow.to];

    results.push({
      connection: `${flow.from} → ${flow.to}`,
      dataFlowed: checkDataPresence(fromNodeOutput, toNodeInput, flow.fields),
      details: { fromNodeOutput, toNodeInput }
    });
  }

  return {
    type: "data_flow",
    passed: results.every(r => r.dataFlowed),
    connections: results
  };
}
```

### Type 4: Error Path Test
```javascript
// Test gestione errori
async function errorPathTest(workflowId, errorScenarios) {
  const results = [];

  for (const scenario of errorScenarios) {
    let result;

    try {
      result = await mcp__n8n-mcp__n8n_test_workflow({
        workflowId,
        data: scenario.triggerData,
        waitForResponse: true,
        timeout: 30000
      });

      // Per test di errore, ci aspettiamo gestione graceful
      results.push({
        scenario: scenario.name,
        passed: scenario.expectError
          ? result.status === "error" || result.errorHandled
          : result.status === "success",
        behavior: result.status,
        errorMessage: result.error
      });
    } catch (error) {
      results.push({
        scenario: scenario.name,
        passed: scenario.expectError,
        behavior: "exception",
        errorMessage: error.message
      });
    }
  }

  return {
    type: "error_path",
    passed: results.every(r => r.passed),
    scenarios: results
  };
}
```

### Type 5: Branch Test (IF/Switch)
```javascript
// Test tutti i branch di nodi condizionali
async function branchTest(workflowId, blueprint) {
  const conditionalNodes = blueprint.nodes.filter(n =>
    n.type.includes('if') || n.type.includes('switch')
  );

  const results = [];

  for (const node of conditionalNodes) {
    // Genera input per ogni branch
    const branchInputs = generateBranchInputs(node);

    for (const [branchName, input] of Object.entries(branchInputs)) {
      const result = await mcp__n8n-mcp__n8n_test_workflow({
        workflowId,
        data: input,
        waitForResponse: true
      });

      // Verifica quale branch è stato eseguito
      const execution = await mcp__n8n-mcp__n8n_executions({
        action: "get",
        id: result.executionId,
        mode: "summary"
      });

      const branchExecuted = determineBranchExecuted(execution, node, branchName);

      results.push({
        node: node.name,
        branch: branchName,
        input,
        expectedBranch: branchName,
        actualBranch: branchExecuted,
        passed: branchExecuted === branchName
      });
    }
  }

  return {
    type: "branch",
    passed: results.every(r => r.passed),
    branches: results
  };
}
```

### Type 6: Performance Test
```javascript
// Test performance e latenza
async function performanceTest(workflowId, requirements) {
  const iterations = 5;
  const timings = [];

  for (let i = 0; i < iterations; i++) {
    const start = Date.now();

    await mcp__n8n-mcp__n8n_test_workflow({
      workflowId,
      data: generateTypicalInput(requirements),
      waitForResponse: true
    });

    timings.push(Date.now() - start);
  }

  const avgTime = timings.reduce((a, b) => a + b, 0) / timings.length;
  const maxTime = Math.max(...timings);
  const minTime = Math.min(...timings);

  const maxLatency = requirements.performance?.maxLatency || 5000;

  return {
    type: "performance",
    passed: avgTime <= maxLatency,
    metrics: {
      avgTime,
      maxTime,
      minTime,
      threshold: maxLatency,
      iterations
    }
  };
}
```

---

## Test Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  TEST EXECUTION FLOW                         │
│                                                              │
│   ┌─────────┐                                               │
│   │ SMOKE   │ ─── FAIL ──▶ ABORT (workflow non eseguibile) │
│   │ TEST    │                                               │
│   └────┬────┘                                               │
│        │ PASS                                                │
│        ▼                                                     │
│   ┌─────────┐                                               │
│   │ HAPPY   │ ─── FAIL ──▶ Report error, continue          │
│   │ PATH    │                                               │
│   └────┬────┘                                               │
│        │                                                     │
│        ▼                                                     │
│   ┌─────────┐    ┌─────────┐                                │
│   │ DATA    │    │ BRANCH  │  (parallel)                    │
│   │ FLOW    │    │ TEST    │                                │
│   └────┬────┘    └────┬────┘                                │
│        │              │                                      │
│        └──────┬───────┘                                      │
│               ▼                                              │
│   ┌─────────┐                                               │
│   │ ERROR   │                                               │
│   │ PATH    │                                               │
│   └────┬────┘                                               │
│        │                                                     │
│        ▼                                                     │
│   ┌─────────┐                                               │
│   │ PERF    │                                               │
│   │ TEST    │                                               │
│   └────┬────┘                                               │
│        │                                                     │
│        ▼                                                     │
│   ┌─────────┐                                               │
│   │ REPORT  │                                               │
│   │ RESULTS │                                               │
│   └─────────┘                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Test Report Format

```json
{
  "reportId": "test-report-2024-01-15-001",
  "timestamp": "2024-01-15T11:00:00Z",
  "workflowId": "wf-123",
  "workflowName": "Lead Notification",

  "summary": {
    "totalTests": 15,
    "passed": 13,
    "failed": 2,
    "skipped": 0,
    "duration": 45000,
    "verdict": "CONDITIONAL_PASS"
  },

  "tests": {
    "smoke": {
      "passed": true,
      "duration": 1200,
      "executionId": "exec-001"
    },

    "happyPath": {
      "passed": true,
      "duration": 2500,
      "details": {
        "input": {"email": "test@example.com", "name": "John"},
        "output": {"status": "success", "slackMessageId": "msg-123"}
      }
    },

    "dataFlow": {
      "passed": true,
      "connections": [
        {"from": "Webhook", "to": "Validate", "passed": true},
        {"from": "Validate", "to": "Slack", "passed": true}
      ]
    },

    "branches": {
      "passed": false,
      "details": [
        {"node": "Validate Email", "branch": "true", "passed": true},
        {"node": "Validate Email", "branch": "false", "passed": false,
         "issue": "Error response not triggered"}
      ]
    },

    "errorPath": {
      "passed": true,
      "scenarios": [
        {"name": "Empty email", "passed": true, "behavior": "validation_error"},
        {"name": "Invalid JSON", "passed": true, "behavior": "parse_error"}
      ]
    },

    "performance": {
      "passed": true,
      "metrics": {
        "avgTime": 1800,
        "maxTime": 2500,
        "minTime": 1200,
        "threshold": 5000
      }
    }
  },

  "failures": [
    {
      "test": "branches",
      "issue": "False branch not tested - error response node skipped",
      "severity": "medium",
      "recommendation": "Verify IF node condition and false branch connection"
    }
  ],

  "recommendations": [
    {
      "priority": 1,
      "action": "Fix false branch handling in Validate Email node",
      "impact": "Users with invalid email won't get error response"
    }
  ],

  "verdict": {
    "canDeploy": true,
    "conditions": [
      "Fix branch test failure before production traffic"
    ],
    "riskLevel": "low"
  }
}
```

---

## Verdict Logic

```javascript
function calculateVerdict(testResults) {
  // FAIL: Smoke test failed
  if (!testResults.smoke.passed) {
    return {
      verdict: "FAIL",
      canDeploy: false,
      reason: "Workflow does not execute"
    };
  }

  // FAIL: Happy path failed
  if (!testResults.happyPath.passed) {
    return {
      verdict: "FAIL",
      canDeploy: false,
      reason: "Primary workflow path fails"
    };
  }

  // FAIL: Critical data flow issue
  if (!testResults.dataFlow.passed) {
    const criticalFailures = testResults.dataFlow.connections
      .filter(c => !c.passed && c.critical);
    if (criticalFailures.length > 0) {
      return {
        verdict: "FAIL",
        canDeploy: false,
        reason: "Critical data flow broken"
      };
    }
  }

  // CONDITIONAL_PASS: Some tests failed but not critical
  const failures = countFailures(testResults);
  if (failures > 0) {
    return {
      verdict: "CONDITIONAL_PASS",
      canDeploy: true,
      conditions: getFailureConditions(testResults),
      reason: `${failures} non-critical tests failed`
    };
  }

  // PASS: All tests passed
  return {
    verdict: "PASS",
    canDeploy: true,
    reason: "All tests passed"
  };
}
```

---

## Execution Details Retrieval

```javascript
// Per debugging, ottieni dettagli esecuzione
async function getExecutionDetails(executionId) {
  const execution = await mcp__n8n-mcp__n8n_executions({
    action: "get",
    id: executionId,
    mode: "full",
    includeData: true
  });

  return {
    status: execution.finished ? "completed" : "running",
    startedAt: execution.startedAt,
    stoppedAt: execution.stoppedAt,
    mode: execution.mode,
    data: execution.data,
    nodeExecutions: extractNodeExecutions(execution.data)
  };
}

// In caso di errore, ottieni dettagli
async function getErrorDetails(executionId) {
  const execution = await mcp__n8n-mcp__n8n_executions({
    action: "get",
    id: executionId,
    mode: "error",
    includeStackTrace: true,
    includeExecutionPath: true
  });

  return {
    errorNode: execution.errorNode,
    errorMessage: execution.errorMessage,
    stackTrace: execution.stackTrace,
    executionPath: execution.executionPath,
    inputData: execution.errorNodeInputData
  };
}
```

---

## Parallel Test Execution

```javascript
// Esegui test paralleli dove possibile
async function runTestSuite(workflowId, blueprint, requirements) {
  // Sequential: smoke → happy path (dipendenze)
  const smokeResult = await smokeTest(workflowId);
  if (!smokeResult.passed) {
    return { aborted: true, reason: "Smoke test failed", smokeResult };
  }

  const happyPathResult = await happyPathTest(workflowId, generateHappyPathCase(requirements));
  if (!happyPathResult.passed) {
    return { aborted: true, reason: "Happy path failed", happyPathResult };
  }

  // Parallel: data flow, branch, error path
  const [dataFlowResult, branchResult, errorPathResult] = await Promise.all([
    dataFlowTest(workflowId, blueprint),
    branchTest(workflowId, blueprint),
    errorPathTest(workflowId, generateErrorScenarios(requirements))
  ]);

  // Sequential: performance (dopo altri test)
  const perfResult = await performanceTest(workflowId, requirements);

  return compileReport({
    smoke: smokeResult,
    happyPath: happyPathResult,
    dataFlow: dataFlowResult,
    branches: branchResult,
    errorPath: errorPathResult,
    performance: perfResult
  });
}
```

---

## Signals to Orchestrator

```javascript
// Test suite started
emit("test_suite_started", {
  workflowId,
  totalTests: 15,
  estimatedDuration: "45s"
});

// Individual test result
emit("test_completed", {
  testType: "happy_path",
  passed: true,
  duration: 2500
});

// Test suite complete
emit("test_suite_complete", {
  workflowId,
  verdict: "CONDITIONAL_PASS",
  passed: 13,
  failed: 2,
  canDeploy: true,
  conditions: ["Fix branch test"]
});

// Critical failure
emit("test_critical_failure", {
  workflowId,
  testType: "smoke",
  error: "Workflow does not execute",
  action: "abort_deploy"
});
```
