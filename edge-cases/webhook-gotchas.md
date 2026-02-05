# Webhook Edge Cases & Gotchas

Database di edge cases per webhook in n8n.

---

## WH-001: Webhook Body Nesting (CRITICAL)

**Problema:** I dati del webhook sono sotto `$json.body`, non direttamente sotto `$json`.

**Pattern Errato:**
```javascript
// SBAGLIATO
$json.email
$json.name
{{ $json.user_id }}
```

**Pattern Corretto:**
```javascript
// CORRETTO
$json.body.email
$json.body.name
{{ $json.body.user_id }}
```

**Struttura Completa Webhook Output:**
```javascript
{
  "headers": {
    "content-type": "application/json",
    "user-agent": "Mozilla/5.0...",
    "authorization": "Bearer xxx"
  },
  "params": {
    // URL path parameters
  },
  "query": {
    // URL query parameters (?foo=bar)
    "foo": "bar"
  },
  "body": {
    // PAYLOAD DATI QUI
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

**Test Case:**
```json
{
  "input": {
    "body": { "email": "test@example.com", "name": "John" }
  },
  "wrongAccess": "$json.email",
  "wrongResult": "undefined",
  "correctAccess": "$json.body.email",
  "correctResult": "test@example.com"
}
```

**Impatto:** Critical - workflow fallisce silenziosamente con dati undefined

---

## WH-002: Query Parameters Access

**Problema:** I parametri URL query sono sotto `$json.query`.

**URL:** `https://n8n.example.com/webhook/abc?utm_source=google&campaign=summer`

**Pattern Errato:**
```javascript
$json.utm_source
{{ $json.campaign }}
```

**Pattern Corretto:**
```javascript
$json.query.utm_source
{{ $json.query.campaign }}
```

**Impatto:** High - parametri tracking/filtro non funzionano

---

## WH-003: Headers Access

**Problema:** Gli header HTTP sono sotto `$json.headers` con nomi case-insensitive normalizzati.

**Pattern Errato:**
```javascript
$json.Authorization
$json["Content-Type"]
```

**Pattern Corretto:**
```javascript
$json.headers.authorization
$json.headers["content-type"]
```

**Note:** Gli header vengono normalizzati in lowercase.

**Impatto:** High - autenticazione e content negotiation falliscono

---

## WH-004: Empty Body Handling

**Problema:** Richieste GET o POST senza body hanno `$json.body` undefined o oggetto vuoto.

**Scenario:**
- GET request senza body
- POST con Content-Type sbagliato
- POST con body malformato

**Gestione Corretta:**
```javascript
// Nel Code node
const body = $json.body || {};
const email = body.email || 'default@example.com';

// In expression
={{ $json.body?.email ?? 'no-email' }}
```

**Test Case:**
```json
{
  "input": {},
  "expectedBehavior": "Workflow gestisce gracefully senza crash"
}
```

**Impatto:** Medium - crash per accesso a proprietà di undefined

---

## WH-005: Content-Type Mismatch

**Problema:** Se il client invia Content-Type sbagliato, il body potrebbe essere stringa invece di oggetto.

**Scenario:**
- Client invia JSON ma con `Content-Type: text/plain`
- n8n non parsa automaticamente

**Gestione:**
```javascript
// Code node
let body = $json.body;
if (typeof body === 'string') {
  try {
    body = JSON.parse(body);
  } catch (e) {
    // Handle parse error
  }
}
```

**Impatto:** Medium - dati accessibili ma non parsati

---

## WH-006: Binary Data (Files)

**Problema:** Upload file via webhook richiedono configurazione speciale.

**Setup Corretto:**
1. Webhook node: `Binary Property Name` impostato
2. Access: `$binary.data` per il file

**Pattern:**
```javascript
// Accesso file
$binary.data.data       // Base64 content
$binary.data.mimeType   // File type
$binary.data.fileName   // Original name
```

**Impatto:** High - file non accessibili senza configurazione

---

## WH-007: Response Mode Confusion

**Problema:** Confusion tra `responseMode` options.

**Opzioni:**
- `onReceived`: Risponde immediatamente, workflow continua in background
- `lastNode`: Risponde con output dell'ultimo nodo
- `responseNode`: Risponde quando raggiunge "Respond to Webhook" node

**Gotcha:** Con `lastNode`, se l'ultimo nodo fallisce, la risposta è l'errore.

**Best Practice:**
```javascript
// Usa responseNode per controllo esplicito
Webhook (responseMode: "responseNode")
  → Processing
  → Respond to Webhook (success case)
  → Respond to Webhook (error case, different path)
```

**Impatto:** High - risposte inaspettate al client

---

## WH-008: Webhook Path Uniqueness

**Problema:** Due webhook con stesso path causano conflitto.

**Scenario:**
- Workflow A: `/webhook/submit`
- Workflow B: `/webhook/submit`
- Solo uno dei due funziona

**Best Practice:**
```javascript
// Usa path unici
/webhook/leads-v2-submit
/webhook/form-${workflowId}
```

**Impatto:** High - workflow sbagliato viene triggerato

---

## WH-009: Rate Limiting Headers

**Problema:** Webhook ricevono rate limiting info in headers ma spesso ignorati.

**Headers Comuni:**
```javascript
$json.headers["x-ratelimit-remaining"]
$json.headers["x-ratelimit-reset"]
$json.headers["retry-after"]
```

**Best Practice:**
```javascript
// Check rate limits
const remaining = parseInt($json.headers["x-ratelimit-remaining"] || "100");
if (remaining < 10) {
  // Log warning or throttle
}
```

**Impatto:** Low - ma utile per debugging

---

## WH-010: IP Address Access

**Problema:** Ottenere IP del client per logging/security.

**Access:**
```javascript
// Header forwarded (behind proxy)
$json.headers["x-forwarded-for"]
$json.headers["x-real-ip"]

// Direct connection
$json.headers["x-client-ip"]
```

**Note:** Ordine di priorità dipende dalla configurazione del proxy/load balancer.

**Impatto:** Low - importante solo per security/audit

---

## Test Suite Webhook

```json
{
  "testSuite": "webhook-gotchas",
  "testCases": [
    {
      "id": "WH-001-test",
      "name": "Body nesting verification",
      "input": { "body": { "key": "value" } },
      "assertions": [
        { "access": "$json.body.key", "expected": "value" },
        { "access": "$json.key", "expected": "undefined" }
      ]
    },
    {
      "id": "WH-002-test",
      "name": "Query params verification",
      "input": { "query": { "param": "test" } },
      "assertions": [
        { "access": "$json.query.param", "expected": "test" }
      ]
    },
    {
      "id": "WH-004-test",
      "name": "Empty body handling",
      "input": {},
      "assertions": [
        { "expression": "$json.body?.email ?? 'default'", "expected": "default" }
      ]
    }
  ]
}
```
