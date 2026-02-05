# Expression Syntax Edge Cases & Gotchas

Database di edge cases per expressions n8n.

---

## EX-001: Missing Expression Wrapper (CRITICAL)

**Problema:** Le expressions nei parametri dei nodi richiedono wrapper `={{}}`.

**Pattern Errato:**
```javascript
// SBAGLIATO - in node parameters
$json.email
$node["HTTP Request"].json.data
$now.format("yyyy-MM-dd")
```

**Pattern Corretto:**
```javascript
// CORRETTO - in node parameters
={{ $json.email }}
={{ $node["HTTP Request"].json.data }}
={{ $now.format("yyyy-MM-dd") }}
```

**Eccezione:** Nei Code nodes, NON usare `={{}}`:
```javascript
// Code node - accesso diretto
const email = $json.email;  // CORRETTO
const email = {{ $json.email }};  // SBAGLIATO
```

**Impatto:** Critical - expression trattata come stringa letterale

---

## EX-002: Code Node Expression Confusion

**Problema:** Nei Code nodes le expressions funzionano diversamente.

**In Node Parameters:**
```javascript
// Usa ={{}}
Text: "={{ $json.name }}"
```

**In Code Node:**
```javascript
// Accesso diretto, no wrapper
const name = $json.name;
const items = $input.all();
```

**Gotcha Comune:**
```javascript
// SBAGLIATO in Code node
const value = "{{ $json.field }}";  // Stringa letterale

// CORRETTO in Code node
const value = $json.field;
```

**Impatto:** Critical - variabili non sostituite

---

## EX-003: Node Name with Spaces

**Problema:** I riferimenti a nodi con spazi nel nome richiedono bracket notation.

**Pattern Errato:**
```javascript
$node.HTTP Request.json.data
$node.My Node.json.value
```

**Pattern Corretto:**
```javascript
$node["HTTP Request"].json.data
$node["My Node"].json.value
```

**Best Practice:**
```javascript
// Usa sempre bracket notation per sicurezza
$node["NodeName"].json.field
```

**Impatto:** High - ReferenceError o undefined

---

## EX-004: Chained Optional Access

**Problema:** Accesso a proprietà nested senza optional chaining causa crash.

**Pattern Rischioso:**
```javascript
{{ $json.user.address.city }}
// Crash se user o address è undefined/null
```

**Pattern Sicuro:**
```javascript
{{ $json.user?.address?.city ?? 'Unknown' }}
// Usa optional chaining e nullish coalescing
```

**Alternative:**
```javascript
// In Code node
const city = $json.user?.address?.city || 'Unknown';

// Con if check
if ($json.user && $json.user.address) {
  return $json.user.address.city;
}
```

**Impatto:** High - workflow crash su dati incompleti

---

## EX-005: Array Access Syntax

**Problema:** Accesso agli elementi array richiede sintassi specifica.

**Pattern Corretto:**
```javascript
// Primo elemento
{{ $json.items[0].name }}

// Ultimo elemento (con Lodash)
{{ $json.items.slice(-1)[0].name }}

// Iterazione (in Set node con "Keep All Items")
{{ $json.name }}  // Applicato a ogni item
```

**Gotcha:** In expression, non puoi fare loop. Usa Code node per trasformazioni complesse.

**Impatto:** Medium - risultati inaspettati

---

## EX-006: String Concatenation

**Problema:** Concatenazione stringhe in expressions ha sintassi specifica.

**Pattern Errato:**
```javascript
// SBAGLIATO
={{ "Hello " + $json.name + "!" }}
// A volte funziona, a volte no
```

**Pattern Corretto:**
```javascript
// Template literal
={{ `Hello ${$json.name}!` }}

// Oppure
={{ "Hello " + String($json.name) + "!" }}
```

**Impatto:** Low - ma può causare "undefined" in output

---

## EX-007: Date/Time Expressions

**Problema:** Manipolazione date richiede libreria DateTime di Luxon.

**Pattern Errato:**
```javascript
// JavaScript Date non disponibile direttamente
={{ new Date().toISOString() }}
```

**Pattern Corretto:**
```javascript
// Usa $now (DateTime object)
={{ $now.toISO() }}
={{ $now.toFormat("yyyy-MM-dd") }}
={{ $now.plus({ days: 7 }).toISO() }}

// Parse date string
={{ DateTime.fromISO($json.date).toFormat("dd/MM/yyyy") }}
```

**Formati Comuni:**
```javascript
$now.toISO()           // "2024-01-15T10:30:00.000+00:00"
$now.toFormat("yyyy-MM-dd")  // "2024-01-15"
$now.toFormat("HH:mm")       // "10:30"
$now.toMillis()              // 1705314600000
```

**Impatto:** Medium - formati data sbagliati

---

## EX-008: Number vs String

**Problema:** I valori possono arrivare come stringhe quando ci aspettiamo numeri.

**Scenario:**
```javascript
// $json.count potrebbe essere "42" (stringa) o 42 (numero)
{{ $json.count + 1 }}  // "421" se stringa, 43 se numero
```

**Pattern Sicuro:**
```javascript
// Forza conversione
={{ Number($json.count) + 1 }}
={{ parseInt($json.count) + 1 }}

// Per comparazioni
={{ Number($json.count) > 10 }}
```

**Impatto:** High - calcoli sbagliati

---

## EX-009: Boolean Expressions

**Problema:** Valori "truthy" e "falsy" in expressions.

**Valori Falsy:**
```javascript
false
0
""
null
undefined
NaN
```

**Gotcha:**
```javascript
// String "false" è truthy!
{{ $json.isActive }}  // "false" → truthy!

// Pattern corretto
={{ $json.isActive === true }}
={{ $json.isActive === "true" }}
```

**Impatto:** Medium - logica condizionale sbagliata

---

## EX-010: JSON Stringify/Parse

**Problema:** Serializzazione oggetti in expressions.

**Pattern:**
```javascript
// Oggetto a stringa
={{ JSON.stringify($json.data) }}

// Stringa a oggetto (in Code node)
const obj = JSON.parse($json.jsonString);

// In expression con oggetto inline
={{ JSON.stringify({ name: $json.name, email: $json.email }) }}
```

**Gotcha:**
```javascript
// Circular reference causa errore
JSON.stringify($json)  // Potrebbe fallire se ci sono riferimenti circolari
```

**Impatto:** Low - ma importante per API che richiedono JSON string

---

## EX-011: Accessing Previous Node Output

**Problema:** Riferimento a output di nodi specifici.

**Pattern:**
```javascript
// Nodo precedente diretto
{{ $json.field }}

// Nodo specifico per nome
{{ $node["HTTP Request"].json.data }}

// Primo item del nodo
{{ $node["My Node"].first().json.field }}

// Tutti gli items
{{ $node["My Node"].all() }}  // Array
```

**Gotcha:**
```javascript
// .json vs .first().json
$node["Node"].json       // Potrebbe essere undefined
$node["Node"].first().json  // Più sicuro
```

**Impatto:** Medium - accesso a dati sbagliati

---

## EX-012: $input vs $json

**Problema:** Differenza tra `$input` e `$json`.

**$json:**
```javascript
// Dati JSON del primo item
$json.field
```

**$input:**
```javascript
// Metodi per accesso avanzato
$input.first()   // Primo item
$input.last()    // Ultimo item
$input.all()     // Tutti gli items (array)
$input.item      // Item corrente in loop
```

**Uso in Code Node:**
```javascript
// Processa tutti gli items
for (const item of $input.all()) {
  console.log(item.json.name);
}

// Ritorna multipli items
return $input.all().map(item => ({
  json: { processed: item.json.name }
}));
```

**Impatto:** Medium - loop e batch processing

---

## Test Suite Expressions

```json
{
  "testSuite": "expression-gotchas",
  "testCases": [
    {
      "id": "EX-001-test",
      "name": "Expression wrapper required",
      "nodeType": "n8n-nodes-base.set",
      "parameter": "value1",
      "wrongValue": "$json.email",
      "correctValue": "={{ $json.email }}",
      "input": { "email": "test@example.com" },
      "expectedOutput": "test@example.com"
    },
    {
      "id": "EX-003-test",
      "name": "Node name with spaces",
      "expression": "$node[\"HTTP Request\"].json.data",
      "nodeOutput": { "HTTP Request": { "json": { "data": "value" } } },
      "expected": "value"
    },
    {
      "id": "EX-008-test",
      "name": "Number string handling",
      "input": { "count": "42" },
      "wrongExpression": "$json.count + 1",
      "wrongResult": "421",
      "correctExpression": "Number($json.count) + 1",
      "correctResult": 43
    }
  ]
}
```
