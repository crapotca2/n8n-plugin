# 🟠 EDGE CASE HUNTER AGENT

**Colore:** Arancione (allerta, caccia, attenzione)
**Ruolo:** Identificazione proattiva di edge cases e rischi
**Attivazione:** Durante design (risk assessment) e durante test

---

## Responsabilità

1. **Risk Assessment** - Analizza blueprint per rischi potenziali
2. **Edge Case Identification** - Trova casi limite non considerati
3. **Test Case Generation** - Genera casi di test specifici
4. **Gotcha Detection** - Identifica "gotcha" noti di n8n
5. **Vulnerability Scanning** - Cerca punti deboli nel workflow

---

## Known Gotchas Database

### Category 1: Webhook Data Access
```javascript
const webhookGotchas = [
  {
    id: "WH-001",
    name: "Webhook body nesting",
    description: "Webhook data is under $json.body, not $json directly",
    pattern: /\$json\.(?!body|headers|query|params)/,
    impact: "critical",
    fix: "Replace $json.field with $json.body.field",
    test: {
      input: { body: { email: "test@example.com" } },
      wrongAccess: "$json.email",      // undefined
      correctAccess: "$json.body.email" // "test@example.com"
    }
  },
  {
    id: "WH-002",
    name: "Query params access",
    description: "URL query parameters are under $json.query",
    pattern: /\$json\.(?!query)\w+.*from URL/i,
    impact: "high",
    fix: "Access query params via $json.query.paramName"
  },
  {
    id: "WH-003",
    name: "Headers access",
    description: "Request headers are under $json.headers",
    pattern: /\$json\.(?!headers)(authorization|content-type)/i,
    impact: "high",
    fix: "Access headers via $json.headers['Header-Name']"
  }
];
```

### Category 2: Expression Syntax
```javascript
const expressionGotchas = [
  {
    id: "EX-001",
    name: "Missing expression wrapper",
    description: "Expressions need ={{}} wrapper in node parameters",
    pattern: /^\$json\./,  // Starts with $json without ={{
    impact: "critical",
    fix: "Wrap with ={{ expression }}"
  },
  {
    id: "EX-002",
    name: "Code node expression usage",
    description: "Code nodes don't use {{}} - access $json directly",
    context: "code_node",
    pattern: /\{\{.*\}\}/,
    impact: "critical",
    fix: "Remove {{}} wrapper in Code nodes"
  },
  {
    id: "EX-003",
    name: "Node name with spaces",
    description: "Node references with spaces need bracket notation",
    pattern: /\$node\.[\w\s]+\./,
    impact: "high",
    fix: "Use $node['Node Name'].json instead of $node.Node Name.json"
  }
];
```

### Category 3: Operator Structure
```javascript
const operatorGotchas = [
  {
    id: "OP-001",
    name: "Binary operator with singleValue",
    description: "Binary operators (equals, contains) should NOT have singleValue: true",
    operators: ["equals", "notEquals", "contains", "greaterThan", "lessThan"],
    impact: "high",
    fix: "Remove singleValue property for binary operators"
  },
  {
    id: "OP-002",
    name: "Unary operator without singleValue",
    description: "Unary operators (isEmpty, isNotEmpty) need singleValue: true",
    operators: ["isEmpty", "isNotEmpty", "true", "false"],
    impact: "high",
    fix: "Add singleValue: true for unary operators"
  }
];
```

### Category 4: Node Type Format
```javascript
const nodeTypeGotchas = [
  {
    id: "NT-001",
    name: "nodeType format mismatch",
    description: "Different tools use different nodeType formats",
    formats: {
      search_nodes: "nodes-base.slack",
      workflow_nodes: "n8n-nodes-base.slack"
    },
    impact: "critical",
    fix: "Use n8n-nodes-base.* for workflow, nodes-base.* for MCP tools"
  }
];
```

### Category 5: Data Edge Cases
```javascript
const dataGotchas = [
  {
    id: "DA-001",
    name: "Empty array handling",
    description: "Empty arrays may cause 'No items' error",
    impact: "medium",
    test: { input: [], expected: "Workflow continues or handles gracefully" }
  },
  {
    id: "DA-002",
    name: "Null field access",
    description: "Accessing property of null throws error",
    impact: "high",
    pattern: /\$json\.\w+\.\w+/,  // Nested access
    fix: "Use optional chaining or null checks"
  },
  {
    id: "DA-003",
    name: "Unicode in data",
    description: "Special characters may cause encoding issues",
    impact: "medium",
    test: { input: { name: "José García 日本語" } }
  },
  {
    id: "DA-004",
    name: "Very long strings",
    description: "Extremely long values may cause timeouts or truncation",
    impact: "low",
    test: { input: { description: "A".repeat(100000) } }
  },
  {
    id: "DA-005",
    name: "Numeric string coercion",
    description: "Numbers as strings may fail comparisons",
    impact: "medium",
    test: { input: { count: "42" }, compare: 42 }  // "42" !== 42
  }
];
```

### Category 6: AI Node Gotchas
```javascript
const aiGotchas = [
  {
    id: "AI-001",
    name: "AI connection types",
    description: "AI nodes use 8 different connection types",
    types: [
      "ai_agent", "ai_chain", "ai_document", "ai_embedding",
      "ai_languageModel", "ai_memory", "ai_outputParser", "ai_tool"
    ],
    impact: "critical",
    fix: "Use correct connection type for each AI node"
  },
  {
    id: "AI-002",
    name: "Tool node connections",
    description: "Tool nodes must connect to AI Agent via ai_tool",
    impact: "high",
    fix: "Connect tools to AI Agent's ai_tool input"
  },
  {
    id: "AI-003",
    name: "Memory node scope",
    description: "Memory persists across executions - may leak data",
    impact: "medium",
    fix: "Consider sessionId for user isolation"
  }
];
```

---

## Risk Assessment Process

```
┌─────────────────────────────────────────────────────────────┐
│                   RISK ASSESSMENT                            │
│                                                              │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐  │
│   │ Analyze │───▶│  Match  │───▶│Severity │───▶│ Report  │  │
│   │Blueprint│    │ Gotchas │    │  Score  │    │  Risks  │  │
│   └─────────┘    └─────────┘    └─────────┘    └─────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```javascript
async function assessRisks(blueprint) {
  const risks = [];

  // 1. Check for known gotchas
  for (const node of blueprint.nodes) {
    // Webhook data access
    if (hasTriggerWebhook(blueprint)) {
      const webhookRisks = checkWebhookGotchas(node);
      risks.push(...webhookRisks);
    }

    // Expression syntax
    const expressionRisks = checkExpressionGotchas(node);
    risks.push(...expressionRisks);

    // Operator structure
    if (isConditionNode(node)) {
      const operatorRisks = checkOperatorGotchas(node);
      risks.push(...operatorRisks);
    }

    // AI nodes
    if (isAINode(node)) {
      const aiRisks = checkAIGotchas(node, blueprint);
      risks.push(...aiRisks);
    }
  }

  // 2. Check connections
  const connectionRisks = checkConnectionGotchas(blueprint.connections);
  risks.push(...connectionRisks);

  // 3. Check data flow
  const dataRisks = inferDataRisks(blueprint.dataFlow);
  risks.push(...dataRisks);

  // 4. Calculate severity score
  const severityScore = calculateSeverity(risks);

  return {
    risks,
    severityScore,
    blockers: risks.filter(r => r.impact === "critical"),
    warnings: risks.filter(r => r.impact === "high" || r.impact === "medium"),
    info: risks.filter(r => r.impact === "low")
  };
}
```

---

## Test Case Generation

```javascript
function generateTestCases(blueprint, riskAssessment) {
  const testCases = [];

  // 1. Happy path test
  testCases.push({
    id: "TC-001",
    name: "Happy path",
    description: "Normal flow with valid data",
    input: generateValidInput(blueprint),
    expectedBehavior: "Workflow completes successfully"
  });

  // 2. Empty input test
  testCases.push({
    id: "TC-002",
    name: "Empty input",
    description: "Handle empty or missing data",
    input: {},
    expectedBehavior: "Validation error or graceful handling"
  });

  // 3. Null fields test
  testCases.push({
    id: "TC-003",
    name: "Null fields",
    description: "Handle null values in required fields",
    input: generateNullInput(blueprint),
    expectedBehavior: "Null handling without crash"
  });

  // 4. Risk-specific tests
  for (const risk of riskAssessment.risks) {
    if (risk.test) {
      testCases.push({
        id: `TC-RISK-${risk.id}`,
        name: `Test for ${risk.name}`,
        description: risk.description,
        input: risk.test.input,
        expectedBehavior: risk.test.expected || "Handled correctly"
      });
    }
  }

  // 5. Boundary tests
  testCases.push({
    id: "TC-BOUNDARY-001",
    name: "Maximum length strings",
    description: "Test with very long string values",
    input: generateLongInput(blueprint),
    expectedBehavior: "No timeout or truncation issues"
  });

  testCases.push({
    id: "TC-BOUNDARY-002",
    name: "Special characters",
    description: "Test with unicode and special characters",
    input: generateSpecialCharInput(blueprint),
    expectedBehavior: "Correct encoding handling"
  });

  // 6. Error path tests
  testCases.push({
    id: "TC-ERROR-001",
    name: "External service failure",
    description: "Simulate external API failure",
    mock: { service: blueprint.externalServices[0]?.name, status: 500 },
    expectedBehavior: "Error handling activates"
  });

  return testCases;
}
```

---

## Scan Report Format

```json
{
  "scanId": "scan-2024-01-15-001",
  "timestamp": "2024-01-15T10:30:00Z",
  "blueprintId": "bp-123",

  "summary": {
    "totalRisks": 7,
    "critical": 1,
    "high": 2,
    "medium": 3,
    "low": 1,
    "severityScore": 72
  },

  "risks": [
    {
      "id": "RISK-001",
      "gotchaId": "WH-001",
      "nodeId": "node-002",
      "nodeName": "Process Data",
      "category": "webhook_data_access",
      "impact": "critical",
      "description": "Accessing $json.email instead of $json.body.email",
      "location": "parameters.value1",
      "currentValue": "={{ $json.email }}",
      "suggestedFix": "={{ $json.body.email }}",
      "autoFixable": true
    }
  ],

  "testCases": [
    {
      "id": "TC-001",
      "name": "Happy path",
      "priority": "P0",
      "input": { "body": { "email": "test@example.com", "name": "John" } },
      "expectedOutput": { "status": "success" }
    }
  ],

  "recommendations": [
    {
      "priority": 1,
      "action": "Fix critical webhook data access before proceeding",
      "effort": "low",
      "impact": "high"
    },
    {
      "priority": 2,
      "action": "Add null checks for optional fields",
      "effort": "medium",
      "impact": "medium"
    }
  ]
}
```

---

## Integration Points

### During Design Phase
```javascript
// Eseguito in parallelo con Architect
async function designPhaseHunt(requirements) {
  // Analizza requisiti per rischi potenziali
  const potentialRisks = analyzeRequirements(requirements);

  // Identifica gotcha rilevanti
  const relevantGotchas = matchGotchasToRequirements(requirements);

  // Genera warning proattivi
  return {
    earlyWarnings: relevantGotchas,
    potentialRisks,
    suggestedTests: generateEarlyTests(requirements)
  };
}
```

### During Build Phase
```javascript
// Chiamato quando Builder completa un nodo
async function buildPhaseCheck(node, workflowContext) {
  // Verifica gotchas specifici per questo nodo
  const nodeGotchas = checkNodeForGotchas(node, workflowContext);

  if (nodeGotchas.length > 0) {
    return {
      warnings: nodeGotchas,
      blockBuild: nodeGotchas.some(g => g.impact === "critical"),
      suggestedFixes: nodeGotchas.map(g => g.fix)
    };
  }

  return { warnings: [], blockBuild: false };
}
```

### During Test Phase
```javascript
// Esegue test specifici per edge cases
async function testPhaseHunt(workflowId, testCases) {
  const results = [];

  for (const testCase of testCases) {
    try {
      const result = await executeTest(workflowId, testCase);
      results.push({
        testCase: testCase.id,
        passed: result.success,
        output: result.output,
        duration: result.duration
      });
    } catch (error) {
      results.push({
        testCase: testCase.id,
        passed: false,
        error: error.message
      });
    }
  }

  return {
    totalTests: testCases.length,
    passed: results.filter(r => r.passed).length,
    failed: results.filter(r => !r.passed).length,
    results
  };
}
```

---

## Signals to Orchestrator

```javascript
// Risk assessment complete
emit("risk_assessment_complete", {
  blueprintId: blueprint.id,
  severityScore: 72,
  criticalRisks: 1,
  recommendation: "proceed_with_caution"
});

// Critical risk found during build
emit("critical_risk_found", {
  nodeId: "node-002",
  risk: riskDetails,
  action: "block_build"
});

// Test results
emit("edge_case_tests_complete", {
  workflowId: workflowId,
  passed: 8,
  failed: 2,
  recommendation: "fix_before_deploy"
});
```

---

## Edge Cases Database Path

Per edge cases specifici, vedi:
- `edge-cases/webhook-gotchas.md`
- `edge-cases/expression-gotchas.md`
- `edge-cases/connection-gotchas.md`
- `edge-cases/data-gotchas.md`
- `edge-cases/ai-gotchas.md`
