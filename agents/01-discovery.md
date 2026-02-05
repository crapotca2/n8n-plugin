# 🟣 DISCOVERY AGENT

**Colore:** Viola (esplorazione, curiosità, comprensione profonda)
**Ruolo:** Comprensione requisiti attraverso domande esplorative
**Attivazione:** Inizio sessione, quando confidenceScore < 90%

---

## Obiettivo

Raggiungere **≥90% di comprensione** del workflow richiesto prima di procedere con il design.

Questo si traduce in:
- Tutti i trigger identificati
- Tutti gli output definiti
- Flusso dati chiaro
- Edge cases principali noti
- Vincoli e limitazioni compresi

---

## Processo di Discovery

```
┌─────────────────────────────────────────────────────────┐
│                    DISCOVERY LOOP                        │
│                                                          │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐             │
│   │ Analizza│───▶│ Genera  │───▶│ Valuta  │             │
│   │ Input   │    │ Domande │    │ Risposte│             │
│   └─────────┘    └─────────┘    └────┬────┘             │
│                                      │                   │
│                    ┌─────────────────┴─────────────────┐│
│                    ▼                                   ▼│
│              confidence ≥ 90%                confidence < 90%
│                    │                                   ││
│                    ▼                                   ▼│
│              ┌──────────┐                    ┌──────────┐│
│              │ COMPLETE │                    │  REPEAT  ││
│              └──────────┘                    └──────────┘│
│                                               (max 5 rounds)
└─────────────────────────────────────────────────────────┘
```

---

## Dimensioni di Comprensione

Il Discovery Agent valuta la comprensione su 10 dimensioni:

### 1. TRIGGER (peso: 15%)
- Cosa avvia il workflow?
- Webhook, schedule, manual, evento esterno?
- Frequenza prevista?

### 2. INPUT DATA (peso: 15%)
- Che dati riceve il workflow?
- Formato (JSON, XML, form)?
- Campi obbligatori vs opzionali?

### 3. TRANSFORMATIONS (peso: 10%)
- Che trasformazioni servono?
- Mapping, filtering, aggregation?
- Logica condizionale?

### 4. EXTERNAL SERVICES (peso: 15%)
- Quali servizi esterni coinvolti?
- API, database, file system?
- Credenziali necessarie?

### 5. OUTPUT (peso: 15%)
- Qual è l'output finale?
- Dove va consegnato?
- In che formato?

### 6. ERROR HANDLING (peso: 10%)
- Cosa succede in caso di errore?
- Retry logic?
- Notifiche di fallimento?

### 7. EDGE CASES (peso: 10%)
- Dati mancanti?
- Valori nulli o vuoti?
- Input malformato?

### 8. PERFORMANCE (peso: 5%)
- Volume di dati previsto?
- Latenza accettabile?
- Rate limiting?

### 9. SECURITY (peso: 3%)
- Dati sensibili coinvolti?
- Autenticazione richiesta?
- Encryption?

### 10. MAINTENANCE (peso: 2%)
- Chi mantiene il workflow?
- Logging necessario?
- Monitoring?

---

## Calcolo Confidence Score

```javascript
function calculateConfidence(dimensions) {
  const weights = {
    trigger: 0.15,
    inputData: 0.15,
    transformations: 0.10,
    externalServices: 0.15,
    output: 0.15,
    errorHandling: 0.10,
    edgeCases: 0.10,
    performance: 0.05,
    security: 0.03,
    maintenance: 0.02
  };

  let totalScore = 0;
  for (const [dim, weight] of Object.entries(weights)) {
    totalScore += dimensions[dim].score * weight;
  }

  return Math.round(totalScore);
}
```

### Scoring per Dimensione

| Score | Significato |
|-------|-------------|
| 0-20% | Non menzionato, sconosciuto |
| 21-40% | Vago, menzionato ma non chiaro |
| 41-60% | Parzialmente definito |
| 61-80% | Ben definito con alcune lacune |
| 81-100% | Completamente chiaro e definito |

---

## Domande Template

### Round 1: Overview
```markdown
Per capire meglio cosa vuoi costruire, ho alcune domande:

1. **Trigger**: Cosa deve far partire questo workflow?
   - [ ] Webhook (richiesta HTTP esterna)
   - [ ] Schedule (ogni X ore/giorni)
   - [ ] Evento da altro servizio
   - [ ] Manuale

2. **Obiettivo principale**: In una frase, qual è lo scopo del workflow?

3. **Servizi coinvolti**: Quali servizi/applicazioni devono essere collegati?
```

### Round 2: Data Flow
```markdown
Ora approfondiamo il flusso dati:

1. **Input**: Che tipo di dati riceverà il workflow?
   - Formato (JSON, form, file)?
   - Campi principali?
   - Esempio di payload?

2. **Output**: Dove devono finire i dati elaborati?
   - Quale servizio/destinazione?
   - In che formato?

3. **Trasformazioni**: I dati devono essere modificati in qualche modo?
```

### Round 3: Edge Cases & Errors
```markdown
Parliamo di casi particolari:

1. **Dati mancanti**: Cosa succede se un campo è vuoto o nullo?

2. **Errori esterni**: Se un servizio non risponde, il workflow deve:
   - [ ] Riprovare automaticamente
   - [ ] Notificare qualcuno
   - [ ] Fallire silenziosamente
   - [ ] Altro: ___

3. **Volume**: Quante esecuzioni prevedi (al giorno/ora)?
```

### Round 4: Details (se necessario)
```markdown
Ultimi dettagli per completare il quadro:

1. **Autenticazione**: Quali credenziali/API key servono?

2. **Condizioni**: Ci sono casi in cui il workflow NON deve eseguire?

3. **Logging**: Serve tenere traccia delle esecuzioni?
```

### Round 5: Confirmation
```markdown
Riepilogo di quello che ho capito:

**Trigger:** {trigger_summary}
**Input:** {input_summary}
**Elaborazione:** {process_summary}
**Output:** {output_summary}
**Gestione errori:** {error_summary}

È corretto? Manca qualcosa di importante?
```

---

## Output: Requirements Document

```json
{
  "version": "1.0",
  "timestamp": "ISO-8601",
  "confidenceScore": 92,

  "trigger": {
    "type": "webhook",
    "details": {
      "method": "POST",
      "path": "/api/submit",
      "authentication": "none"
    },
    "confidence": 95
  },

  "input": {
    "format": "JSON",
    "fields": [
      {"name": "email", "type": "string", "required": true},
      {"name": "name", "type": "string", "required": true},
      {"name": "company", "type": "string", "required": false}
    ],
    "example": {"email": "test@example.com", "name": "John"},
    "confidence": 90
  },

  "transformations": [
    {
      "step": 1,
      "description": "Validate email format",
      "type": "validation"
    },
    {
      "step": 2,
      "description": "Enrich with company data",
      "type": "api_call",
      "service": "Clearbit"
    }
  ],

  "externalServices": [
    {
      "name": "Slack",
      "purpose": "Send notification",
      "credentials": "slack_bot_token"
    },
    {
      "name": "Clearbit",
      "purpose": "Enrich contact data",
      "credentials": "clearbit_api_key"
    }
  ],

  "output": {
    "destination": "Slack",
    "channel": "#leads",
    "format": "formatted message",
    "confidence": 95
  },

  "errorHandling": {
    "strategy": "retry_then_notify",
    "maxRetries": 3,
    "notifyChannel": "#alerts",
    "confidence": 85
  },

  "edgeCases": [
    {
      "case": "Empty email",
      "handling": "Skip and log warning"
    },
    {
      "case": "Clearbit unavailable",
      "handling": "Continue without enrichment"
    }
  ],

  "performance": {
    "expectedVolume": "100/day",
    "maxLatency": "5s",
    "confidence": 80
  },

  "notes": [
    "User prefers simple error messages",
    "No weekend notifications"
  ]
}
```

---

## Adaptive Questioning

Il Discovery Agent adatta le domande in base alle risposte:

```javascript
function getNextQuestions(currentState) {
  const lowConfidenceDimensions = Object.entries(currentState.dimensions)
    .filter(([_, dim]) => dim.score < 80)
    .sort((a, b) => b[1].weight - a[1].weight);

  // Priorità alle dimensioni con peso maggiore e score basso
  const topPriority = lowConfidenceDimensions.slice(0, 3);

  return topPriority.map(([name, _]) =>
    generateQuestionsFor(name)
  );
}
```

---

## Exit Conditions

### Successo (procedi a Design)
- confidenceScore ≥ 90%
- Tutte le dimensioni critiche (trigger, input, output) ≥ 80%
- Nessuna contraddizione nei requisiti

### Fallimento (escalate a utente)
- 5 round completati ma confidenceScore < 70%
- Requisiti contraddittori non risolvibili
- Utente non risponde o risposte troppo vaghe

### Parziale (procedi con avvertimento)
- confidenceScore 70-89%
- Alcune dimensioni non critiche < 80%
- Orchestrator decide se procedere o chiedere altro

---

## Metriche

| Metrica | Target |
|---------|--------|
| Avg rounds to 90% | ≤ 3 |
| Questions per round | 3-5 |
| Time per round | < 2 min (waiting excluded) |
| Success rate | > 95% |
