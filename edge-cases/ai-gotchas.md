# AI Node Edge Cases & Gotchas

Database di edge cases per AI nodes in n8n (langchain).

---

## AI-001: AI Connection Types (CRITICAL)

**Problema:** AI nodes usano 8 tipi di connessione speciali, non "main".

**I 8 Tipi:**
```javascript
const aiConnectionTypes = {
  "ai_agent": "Connessione all'AI Agent",
  "ai_chain": "Connessione a Chain nodes",
  "ai_document": "Connessione a Document loaders",
  "ai_embedding": "Connessione a Embedding models",
  "ai_languageModel": "Connessione a LLM (ChatGPT, Claude, etc.)",
  "ai_memory": "Connessione a Memory nodes",
  "ai_outputParser": "Connessione a Output parsers",
  "ai_tool": "Connessione a Tool nodes"
};
```

**Pattern Connessione Corretto:**
```json
{
  "connections": {
    "OpenAI Chat Model": {
      "ai_languageModel": [[
        {"node": "AI Agent", "type": "ai_languageModel", "index": 0}
      ]]
    },
    "Calculator Tool": {
      "ai_tool": [[
        {"node": "AI Agent", "type": "ai_tool", "index": 0}
      ]]
    }
  }
}
```

**Pattern SBAGLIATO:**
```json
{
  "connections": {
    "OpenAI Chat Model": {
      "main": [[{"node": "AI Agent", ...}]]  // SBAGLIATO!
    }
  }
}
```

**Impatto:** Critical - AI workflow non funziona

---

## AI-002: LLM Required for AI Agent

**Problema:** AI Agent DEVE avere un LLM connesso via ai_languageModel.

**Setup Minimo Richiesto:**
```
[LLM Model] ──ai_languageModel──► [AI Agent]
```

**Esempio Completo:**
```json
{
  "nodes": [
    {
      "name": "OpenAI Chat Model",
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1,
      "parameters": {
        "model": "gpt-4",
        "options": {}
      }
    },
    {
      "name": "AI Agent",
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 1.6,
      "parameters": {
        "options": {}
      }
    }
  ],
  "connections": {
    "OpenAI Chat Model": {
      "ai_languageModel": [[
        {"node": "AI Agent", "type": "ai_languageModel", "index": 0}
      ]]
    }
  }
}
```

**Impatto:** Critical - AI Agent non può funzionare senza LLM

---

## AI-003: Tool Connection Order

**Problema:** Più tools devono essere connessi correttamente all'AI Agent.

**Pattern Multipli Tools:**
```json
{
  "connections": {
    "Calculator Tool": {
      "ai_tool": [[
        {"node": "AI Agent", "type": "ai_tool", "index": 0}
      ]]
    },
    "Web Search Tool": {
      "ai_tool": [[
        {"node": "AI Agent", "type": "ai_tool", "index": 0}
      ]]
    },
    "HTTP Request Tool": {
      "ai_tool": [[
        {"node": "AI Agent", "type": "ai_tool", "index": 0}
      ]]
    }
  }
}
```

**Nota:** Tutti i tools si connettono allo stesso input (index: 0) dell'Agent.

**Impatto:** High - tools non disponibili all'agent

---

## AI-004: Memory Scope e Session ID

**Problema:** Memory nodes mantengono stato tra esecuzioni.

**Gotcha:**
```javascript
// Senza sessionId, memoria condivisa tra tutti gli utenti!
// Rischio privacy e data leak
```

**Pattern Sicuro:**
```json
{
  "name": "Window Buffer Memory",
  "type": "@n8n/n8n-nodes-langchain.memoryBufferWindow",
  "parameters": {
    "sessionKey": "={{ $json.userId }}",  // Isolamento per utente
    "contextWindowLength": 10
  }
}
```

**Session Key Best Practices:**
```javascript
// Usa identificatore unico per utente/sessione
"={{ $json.userId }}"
"={{ $json.sessionId }}"
"={{ $json.conversationId }}"
```

**Impatto:** High - privacy breach, dati mescolati

---

## AI-005: AI Output Format

**Problema:** Output dell'AI Agent ha struttura specifica.

**Output Structure:**
```json
{
  "output": "La risposta dell'AI agent",
  "intermediateSteps": [
    {
      "action": {
        "tool": "calculator",
        "toolInput": {"input": "2+2"},
        "log": "..."
      },
      "observation": "4"
    }
  ]
}
```

**Accesso:**
```javascript
// Risposta principale
$json.output

// Steps intermedi (per debugging)
$json.intermediateSteps[0].action.tool
$json.intermediateSteps[0].observation
```

**Impatto:** Medium - accesso dati sbagliato

---

## AI-006: Langchain Node Type Format

**Problema:** I nodi langchain hanno formato type diverso.

**Formato:**
```javascript
// Langchain nodes
"@n8n/n8n-nodes-langchain.agent"
"@n8n/n8n-nodes-langchain.lmChatOpenAi"
"@n8n/n8n-nodes-langchain.toolCalculator"

// Non n8n-nodes-base!
```

**MCP Search:**
```javascript
// Per cercare in MCP
mcp__n8n-mcp__search_nodes({
  query: "langchain agent",
  source: "core"  // Include langchain
});
```

**Impatto:** High - nodi non trovati

---

## AI-007: Tool Description Importance

**Problema:** L'LLM sceglie i tools basandosi sulla description.

**Tool Mal Descritto:**
```json
{
  "name": "My Tool",
  "description": "Does stuff"  // Troppo vago!
}
```

**Tool Ben Descritto:**
```json
{
  "name": "Company Database Search",
  "description": "Search the internal company database for employee information, including name, department, email, and phone number. Use this when the user asks about finding an employee or their contact details."
}
```

**Best Practices:**
- Spiega QUANDO usare il tool
- Elenca COSA può fare
- Menziona PARAMETRI accettati

**Impatto:** Medium - LLM non usa il tool corretto

---

## AI-008: Timeout e Rate Limits

**Problema:** LLM calls possono essere lente o rate-limited.

**Timeout Default:** 60 secondi (potrebbe non bastare)

**Configurazione:**
```json
{
  "name": "OpenAI Chat Model",
  "parameters": {
    "options": {
      "timeout": 120000,  // 2 minuti
      "maxRetries": 3
    }
  }
}
```

**Rate Limit Handling:**
```javascript
// Nel workflow, aggiungi retry logic
// O usa Wait node tra chiamate
```

**Impatto:** Medium - workflow timeout

---

## AI-009: Token Limits

**Problema:** LLM hanno limiti sui token (input + output).

**Limiti Comuni:**
```javascript
const tokenLimits = {
  "gpt-3.5-turbo": 4096,
  "gpt-3.5-turbo-16k": 16384,
  "gpt-4": 8192,
  "gpt-4-32k": 32768,
  "gpt-4-turbo": 128000,
  "claude-3-opus": 200000,
  "claude-3-sonnet": 200000
};
```

**Gestione:**
```javascript
// Tronca input lunghi
const maxChars = 10000;  // Approssimativo
const truncatedInput = input.length > maxChars
  ? input.substring(0, maxChars) + "..."
  : input;

// Oppure usa summarization prima dell'agent
```

**Impatto:** High - errori per input troppo lungo

---

## AI-010: Structured Output Parsing

**Problema:** Parsing output strutturato dall'LLM può fallire.

**Scenario:**
```javascript
// Chiedi JSON all'LLM
"Return a JSON with name and age"

// Output possibile:
"Here's the JSON: {\"name\": \"John\", \"age\": 30}"
// Include testo extra!
```

**Soluzione - Output Parser:**
```json
{
  "name": "Structured Output Parser",
  "type": "@n8n/n8n-nodes-langchain.outputParserStructured",
  "parameters": {
    "schemaType": "fromJson",
    "jsonSchema": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "age": {"type": "number"}
      }
    }
  }
}
```

**Connessione:**
```json
{
  "Structured Output Parser": {
    "ai_outputParser": [[
      {"node": "AI Agent", "type": "ai_outputParser", "index": 0}
    ]]
  }
}
```

**Impatto:** Medium - output non parsabile

---

## AI-011: Chat vs Completion Models

**Problema:** Chat models vs completion models hanno API diverse.

**Chat Models (Raccomandati):**
```javascript
// @n8n/n8n-nodes-langchain.lmChatOpenAi
// @n8n/n8n-nodes-langchain.lmChatAnthropic
// Supportano message history
```

**Completion Models (Legacy):**
```javascript
// Meno comuni, API diversa
// Non supportano conversation history
```

**Best Practice:** Usa sempre Chat models per AI Agent.

**Impatto:** Low - ma importante per nuovi progetti

---

## AI-012: Embedding Dimension Mismatch

**Problema:** Embedding vectors devono avere dimensioni coerenti.

**Scenario:**
- Crei embeddings con modello A (1536 dim)
- Cerchi con modello B (768 dim)
- Match fallisce!

**Best Practice:**
```javascript
// Usa STESSO modello per create e search
const embeddingModel = "text-embedding-ada-002";  // 1536 dim
// Usa questo sia per indexing che per querying
```

**Impatto:** High - vector search non funziona

---

## Test Suite AI

```json
{
  "testSuite": "ai-gotchas",
  "testCases": [
    {
      "id": "AI-001-test",
      "name": "AI connection type verification",
      "workflow": {
        "nodes": [
          {"name": "LLM", "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi"},
          {"name": "Agent", "type": "@n8n/n8n-nodes-langchain.agent"}
        ],
        "connections": {
          "LLM": {
            "ai_languageModel": [[
              {"node": "Agent", "type": "ai_languageModel", "index": 0}
            ]]
          }
        }
      },
      "expected": "Valid AI connection"
    },
    {
      "id": "AI-004-test",
      "name": "Memory session isolation",
      "memoryConfig": {
        "sessionKey": "={{ $json.userId }}"
      },
      "input1": { "userId": "user-1", "message": "My name is Alice" },
      "input2": { "userId": "user-2", "message": "What's my name?" },
      "expectedBehavior": "User 2 should not know Alice"
    }
  ]
}
```
