# Data Handling Edge Cases & Gotchas

Database di edge cases per gestione dati in n8n.

---

## DA-001: Empty Array Handling

**Problema:** Array vuoti causano "No items to process" in alcuni nodi.

**Scenario:**
```javascript
// Se $json.items = []
// Nodi come Loop Over Items falliscono o non producono output
```

**Gestione:**
```javascript
// Code node - check prima del loop
const items = $json.items || [];
if (items.length === 0) {
  return [{ json: { status: 'no_items', items: [] } }];
}
return items.map(item => ({ json: item }));
```

**In IF Node:**
```javascript
// Condition: array non vuoto
$json.items.length > 0
```

**Impatto:** Medium - workflow si blocca senza output

---

## DA-002: Null vs Undefined

**Problema:** `null` e `undefined` hanno comportamenti diversi.

**Differenze:**
```javascript
// undefined - proprietà non esiste
$json.nonExistent === undefined  // true

// null - proprietà esiste ma è null
$json.nullValue === null  // true

// Gotcha: loose equality
null == undefined  // true
null === undefined // false
```

**Pattern Sicuro:**
```javascript
// Check entrambi
if ($json.value == null) {
  // Handles both null and undefined
}

// Nullish coalescing
const value = $json.value ?? 'default';
```

**Impatto:** Medium - logica condizionale sbagliata

---

## DA-003: Unicode e Special Characters

**Problema:** Caratteri speciali possono causare problemi di encoding.

**Caratteri Problematici:**
- Emoji: 😀 (multi-byte)
- Accenti: é, ñ, ü
- CJK: 日本語, 中文
- RTL: עברית, العربية

**Scenario:**
```javascript
// String length può essere ingannevole
"👨‍👩‍👧‍👦".length  // 11 (non 1!)
```

**Best Practice:**
```javascript
// Per contare caratteri visibili
[..."👨‍👩‍👧‍👦"].length  // Spread operator

// Per JSON con unicode
JSON.stringify(data)  // OK, escapa automaticamente
```

**Impatto:** Low-Medium - display o troncamento issues

---

## DA-004: Very Long Strings

**Problema:** Stringhe molto lunghe possono causare timeout o memory issues.

**Limiti Pratici:**
- Expression evaluation: ~1MB
- HTTP Request body: dipende da API
- Database fields: dipende da schema

**Gestione:**
```javascript
// Tronca se necessario
const maxLength = 10000;
const text = $json.longText;
const truncated = text.length > maxLength
  ? text.substring(0, maxLength) + '...'
  : text;
```

**Impatto:** Medium - performance o errori

---

## DA-005: Number Precision

**Problema:** JavaScript floating point precision issues.

**Classico Problema:**
```javascript
0.1 + 0.2 === 0.3  // false! (0.30000000000000004)
```

**Per Currency/Financial:**
```javascript
// Lavora in centesimi (interi)
const priceInCents = Math.round($json.price * 100);

// Per display
const displayPrice = (priceInCents / 100).toFixed(2);
```

**Big Numbers:**
```javascript
// JavaScript perde precisione oltre 2^53
Number.MAX_SAFE_INTEGER  // 9007199254740991

// Per numeri più grandi, usa stringhe
const bigId = $json.bigNumber.toString();
```

**Impatto:** High per applicazioni finanziarie

---

## DA-006: Date String Parsing

**Problema:** Parsing date da stringhe è error-prone.

**Formati Comuni:**
```javascript
// ISO 8601 (preferito)
"2024-01-15T10:30:00.000Z"

// US format
"01/15/2024"  // MM/DD/YYYY

// EU format
"15/01/2024"  // DD/MM/YYYY

// Ambiguo!
"01/02/2024"  // Jan 2 o Feb 1?
```

**Pattern Sicuro:**
```javascript
// Usa Luxon con formato esplicito
DateTime.fromFormat($json.date, "dd/MM/yyyy")
DateTime.fromISO($json.isoDate)

// Verifica parsing
const dt = DateTime.fromFormat($json.date, "yyyy-MM-dd");
if (!dt.isValid) {
  throw new Error(`Invalid date: ${$json.date}`);
}
```

**Impatto:** High - date sbagliate

---

## DA-007: Nested Object Access

**Problema:** Accesso a oggetti deeply nested senza check.

**Pattern Rischioso:**
```javascript
$json.user.profile.settings.theme.color
// Crash se qualsiasi livello è undefined
```

**Pattern Sicuro:**
```javascript
// Optional chaining
$json.user?.profile?.settings?.theme?.color ?? 'default'

// In Code node - destructuring con default
const { user: { profile: { settings = {} } = {} } = {} } = $json;
const color = settings?.theme?.color || 'default';
```

**Impatto:** High - crash su dati parziali

---

## DA-008: Array of Objects Processing

**Problema:** Processare array di oggetti richiede attenzione al formato output.

**Input:**
```json
{
  "items": [
    {"id": 1, "name": "A"},
    {"id": 2, "name": "B"}
  ]
}
```

**Code Node Output (CORRETTO):**
```javascript
// Ritorna array di {json: ...}
return $json.items.map(item => ({
  json: item
}));
// Output: [{json: {id:1, name:"A"}}, {json: {id:2, name:"B"}}]
```

**Output SBAGLIATO:**
```javascript
// NON ritornare array piatto
return $json.items;
// Questo non funziona!
```

**Impatto:** Critical - dati non processabili

---

## DA-009: Boolean String Coercion

**Problema:** Stringhe "true"/"false" non sono booleani.

**Scenario:**
```json
{"isActive": "false"}  // String, non boolean!
```

**Check:**
```javascript
// SBAGLIATO
if ($json.isActive) {
  // "false" (stringa) è truthy!
}

// CORRETTO
if ($json.isActive === true || $json.isActive === "true") {
  // Check esplicito
}

// Parsing
const isActive = $json.isActive === true ||
                 $json.isActive === "true" ||
                 $json.isActive === "1";
```

**Impatto:** High - logica condizionale sbagliata

---

## DA-010: Object Key Case Sensitivity

**Problema:** JSON keys sono case-sensitive.

**Scenario:**
```json
{
  "Email": "test@example.com",
  "email": "other@example.com"
}
```

**Accesso:**
```javascript
$json.Email !== $json.email  // true, sono diverse!
```

**Normalizzazione:**
```javascript
// In Code node - normalizza keys
const normalized = {};
for (const [key, value] of Object.entries($json)) {
  normalized[key.toLowerCase()] = value;
}
```

**Impatto:** Medium - dati non trovati

---

## DA-011: Circular References

**Problema:** Oggetti con riferimenti circolari causano errori di serializzazione.

**Scenario:**
```javascript
const obj = { name: "test" };
obj.self = obj;  // Circular!

JSON.stringify(obj);  // TypeError: Converting circular structure to JSON
```

**Gestione:**
```javascript
// Usa replacer per rimuovere circolari
const seen = new WeakSet();
JSON.stringify(obj, (key, value) => {
  if (typeof value === 'object' && value !== null) {
    if (seen.has(value)) return '[Circular]';
    seen.add(value);
  }
  return value;
});
```

**Impatto:** Medium - serializzazione fallisce

---

## DA-012: Binary Data Handling

**Problema:** Dati binari (file, immagini) richiedono gestione speciale.

**Accesso Binary Data:**
```javascript
// In $binary
$binary.data.data       // Base64 encoded content
$binary.data.mimeType   // "image/png", "application/pdf", etc.
$binary.data.fileName   // Original filename

// Dimensione
const sizeInBytes = Buffer.from($binary.data.data, 'base64').length;
```

**Conversione:**
```javascript
// Binary to string (se è testo)
const text = Buffer.from($binary.data.data, 'base64').toString('utf8');

// String to binary
const base64 = Buffer.from(text, 'utf8').toString('base64');
```

**Impatto:** Medium - file non processabili

---

## Test Suite Data

```json
{
  "testSuite": "data-gotchas",
  "testCases": [
    {
      "id": "DA-001-test",
      "name": "Empty array handling",
      "input": { "items": [] },
      "expectedBehavior": "Workflow handles gracefully, returns status"
    },
    {
      "id": "DA-008-test",
      "name": "Array output format",
      "codeNode": "return $json.items.map(i => ({json: i}))",
      "input": { "items": [{"a": 1}, {"a": 2}] },
      "expectedOutput": [
        {"json": {"a": 1}},
        {"json": {"a": 2}}
      ]
    },
    {
      "id": "DA-009-test",
      "name": "Boolean string coercion",
      "input": { "active": "false" },
      "wrongCheck": "if ($json.active)",
      "wrongResult": "truthy (string 'false' is truthy!)",
      "correctCheck": "if ($json.active === true)",
      "correctResult": "falsy"
    }
  ]
}
```
