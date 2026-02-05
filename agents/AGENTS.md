# n8n Workflow Multi-Agent System

Sistema di sub-agents specializzati per la creazione di workflow n8n con validazione continua e gestione edge cases.

---

## Architettura Visuale

```
                                    USER REQUEST
                                         │
                                         ▼
                        ┌────────────────────────────────┐
                        │  🟣 DISCOVERY AGENT            │
                        │  Comprensione & Domande        │
                        │  Target: 90% understanding     │
                        └────────────────┬───────────────┘
                                         │
                                         ▼
                        ┌────────────────────────────────┐
                        │  ⚪ ORCHESTRATOR AGENT         │
                        │  Coordinamento & Stato         │
                        └────────────────┬───────────────┘
                                         │
              ┌──────────────────────────┼──────────────────────────┐
              │                          │                          │
              ▼                          ▼                          ▼
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│  🔵 ARCHITECT       │    │  🟠 EDGE CASE       │    │  🟤 RECOVERY        │
│  Design & Blueprint │    │  HUNTER             │    │  AGENT              │
│                     │    │  Risk Assessment    │    │  Checkpoints        │
└──────────┬──────────┘    └──────────┬──────────┘    └──────────┬──────────┘
           │                          │                          │
           └──────────────┬───────────┘                          │
                          ▼                                      │
           ┌─────────────────────────────────────┐               │
           │          BUILD LOOP                 │               │
           │  ┌─────────────┐  ┌─────────────┐   │               │
           │  │ 🟢 BUILDER  │◄─┤ 🟡 VALIDATOR│   │◄──────────────┘
           │  │ Costruzione │  │ Validazione │   │   (rollback)
           │  └─────────────┘  └─────────────┘   │
           └──────────────────────┬──────────────┘
                                  │
                                  ▼
                   ┌─────────────────────────────┐
                   │  🔴 INTEGRATION TESTER      │
                   │  Test End-to-End            │
                   └─────────────────────────────┘
                                  │
                                  ▼
                            ✅ WORKFLOW READY
```

---

## Agents Overview

| Colore | Agent | Responsabilità | Fase |
|--------|-------|----------------|------|
| 🟣 Purple | **Discovery** | Comprensione requisiti, domande esplorative | Pre-Design |
| ⚪ White | **Orchestrator** | Coordinamento, stato, escalation | Tutte |
| 🔵 Blue | **Architect** | Design pattern, blueprint | Design |
| 🟢 Green | **Builder** | Costruzione nodi | Build |
| 🟡 Yellow | **Validator** | Validazione continua | Build |
| 🟠 Orange | **Edge Case Hunter** | Risk assessment, edge cases | Design + Test |
| 🔴 Red | **Integration Tester** | Test end-to-end | Test |
| 🟤 Brown | **Recovery** | Checkpoints, rollback | Tutte |
| 🟪 Violet | **Prompt Designer** | Design prompt AI, output format | Design + Build (on-demand) |

---

## Flusso di Esecuzione

### FASE 0: DISCOVERY (🟣)
```
Input: Richiesta utente (vaga o precisa)
│
├── Discovery Agent analizza la richiesta
├── Genera domande esplorative (max 5 round)
├── Raccoglie risposte
├── Calcola % di comprensione
│
└── Output: Requirements Document (≥90% confidence)
```

### FASE 1: DESIGN (🔵 + 🟠 + 🟪 in parallelo)
```
Input: Requirements Document
│
├── Architect: Crea blueprint workflow
├── Edge Case Hunter: Analizza rischi (parallelo)
├── Prompt Designer: Prepara prompt per nodi AI (parallelo, se presenti)
│
└── Output: Blueprint + Risk Assessment + AI Prompts
```

### FASE 2: BUILD (🟢 + 🟡 iterativo, 🟤 monitoring, 🟪 on-demand)
```
Input: Blueprint + AI Prompts
│
├── Per ogni nodo nel blueprint:
│   ├── Builder: Costruisce nodo
│   ├── IF nodo AI → Prompt Designer: Genera/refina prompt (on-demand)
│   ├── Validator: Valida immediato
│   ├── Se errore → Builder corregge (max 2 retry)
│   ├── Se fallisce → Recovery crea checkpoint, Orchestrator decide
│   └── Se OK → Recovery salva checkpoint
│
└── Output: Workflow costruito + Checkpoint history
```

### FASE 3: TEST (🟠 + 🔴 in parallelo)
```
Input: Workflow costruito
│
├── Edge Case Hunter: Test edge cases
├── Integration Tester: Test end-to-end (parallelo)
│
└── Output: Test Report
```

### FASE 4: FINALIZE
```
Input: Test Report
│
├── Se tutti test OK → Deploy workflow
├── Se errori critici → Recovery rollback + retry
├── Se errori minori → Orchestrator decide (fix o accept)
│
└── Output: Workflow attivo o Report problemi
```

---

## Files Structure

```
.claude/
├── agents/
│   ├── AGENTS.md              # This file (overview)
│   ├── 00-orchestrator.md     # ⚪ Coordinatore principale
│   ├── 01-discovery.md        # 🟣 Comprensione requisiti
│   ├── 02-architect.md        # 🔵 Design workflow
│   ├── 03-builder.md          # 🟢 Costruzione nodi
│   ├── 04-validator.md        # 🟡 Validazione continua
│   ├── 05-edge-case-hunter.md # 🟠 Ricerca edge cases
│   ├── 06-integration-tester.md # 🔴 Test end-to-end
│   ├── 07-recovery.md         # 🟤 Checkpoint & rollback
│   └── 08-prompt-designer.md  # 🟪 Design prompt AI
├── schemas/
│   ├── requirements.json      # Schema requirements document
│   ├── blueprint.json         # Schema blueprint workflow
│   ├── checkpoint.json        # Schema checkpoint state
│   ├── risk-assessment.json   # Schema risk analysis
│   ├── test-report.json       # Schema test results
│   ├── prompt-request.json    # Schema richiesta prompt designer
│   └── prompt-output.json     # Schema output prompt designer
└── edge-cases/
    ├── webhook-gotchas.md     # Edge cases webhook
    ├── expression-gotchas.md  # Edge cases expressions
    ├── connection-gotchas.md  # Edge cases connessioni
    ├── data-gotchas.md        # Edge cases dati
    ├── ai-gotchas.md          # Edge cases AI nodes
    └── prompt-gotchas.md      # Edge cases prompt design
```

---

## Metriche di Successo

| Metrica | Target | Attuale (baseline) |
|---------|--------|-------------------|
| Comprensione requisiti | ≥90% | ~60% |
| Edge cases catturati | ≥95% | ~40% |
| Errori validazione pre-build | ≥80% | 0% |
| Tempo medio per workflow | -50% | baseline |
| Success rate primo tentativo | ≥85% | ~65% |
| Rollback automatici | 100% | 0% |

---

## Quick Start

Per avviare il sistema multi-agent:

```
1. Utente: "Voglio creare un workflow che..."
2. Orchestrator attiva Discovery Agent
3. Discovery fa domande fino a ≥90% comprensione
4. Orchestrator avvia Design phase
5. Build loop con validazione continua
6. Test finale
7. Deploy o report
```

---

## Comunicazione Inter-Agent

Gli agenti comunicano attraverso:

1. **State Object** - Stato condiviso gestito da Orchestrator
2. **Checkpoint Files** - Salvati da Recovery Agent
3. **Event Queue** - Messaggi tra agenti

```json
{
  "state": {
    "phase": "build",
    "currentNode": 3,
    "totalNodes": 7,
    "errors": [],
    "warnings": [],
    "checkpoints": ["cp-001", "cp-002"]
  }
}
```

---

## Prompt Designer Agent (🟪)

Il Prompt Designer e un agente specializzato che lavora **on-demand** per creare prompt AI ottimizzati.

### Quando viene invocato

1. **Design Phase**: Se il blueprint contiene nodi AI (langchain)
2. **Build Phase**: Quando il Builder incontra un nodo AI senza prompt definito
3. **Refinement**: Quando l'output AI non rispetta il formato atteso

### Responsabilita

- Determinare il formato output (JSON vs testo)
- Creare prompt in italiano di default
- Definire tool guidelines per ogni tool disponibile
- Gestire edge cases nel prompt stesso

### Context Window Optimization

Il Prompt Designer riceve solo:
- Node configuration (~5%)
- Tool list (~5%)
- Output requirements (~5%)
- Prompt templates

Totale: ~15% del context vs 100% del main agent.

### Output

I prompt vengono salvati **inline** nei parametri del nodo AI nel workflow JSON.
