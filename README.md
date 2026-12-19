# Metric Diagnostics AI Agent

Agente AI locale costruito con **OpenAI Codex CLI** e una skill personalizzata (`SKILL.md`) per diagnosticare in modo strutturato e riproducibile perché una metrica di business è variata rispetto a una baseline (YoY, MoM, QoQ o target).

## Struttura del progetto

```text
metric-diagnostics-agent/
├── .agents/
│   └── skills/
│       └── metric-diagnostics/
│           └── SKILL.md              # Istruzioni e workflow diagnostico in 6 step
├── data/
│   └── vendite_test.csv              # Dataset di test (nov 2025 vs nov 2026)
└── reports/
    └── diagnostic_vendite_novembre_2026.md  # Report di output generato dall'agente
```

## Come funziona il workflow

La skill `metric-diagnostics` guida l'agente attraverso 6 fasi:

1. **Definizione della domanda diagnostica** (metrica, periodo focale, baseline, granularità e fonte).
2. **Data Quality Guardrail** (ispezione di schema, tipi di dato, nulli, duplicati e completezza dei periodi prima del calcolo).
3. **Quantificazione del pattern** (variazione assoluta e percentuale esatta prima di cercare cause).
4. **Piano diagnostico** (selezione dei tagli rilevanti per il business: cliente, segmento, categoria, ecc.).
5. **Decomposizione dei driver** (contributi additivi riconciliati, separazione tra *mix shift* ed effetto interno, residui).
6. **Implicazioni e report riproducibile** (salvataggio automatico in `reports/` distinguendo evidenze verificate, ipotesi plausibili, punti aperti e codice Python/Pandas eseguito).

## Caso di validazione (`vendite_test.csv`)

L'agente è stato testato su un dataset vendite simulato (novembre 2025 vs novembre 2026) contenente anomalie intenzionali:
* **Qualità dati:** rilevata e rimossa la riga duplicata (`order_id` `2008`) e segnalato il valore mancante (`unit_price` nullo sull'ordine `2009`).
* **Variazione totale:** fatturato da **€70.500** a **€52.800** (**-€17.700**, **-25,1%**).
* **Principali driver negativi:** cliente **Alfa Srl** (-€17.600), segmento **Enterprise** (-€20.000), categoria **Software** (-€12.000).
* **Output completo:** [`reports/diagnostic_vendite_novembre_2026.md`](reports/diagnostic_vendite_novembre_2026.md)

## Come usarlo in locale

### Prerequisiti
* OpenAI Codex CLI installato
* Python 3 con `pandas` (utilizzato dall'agente per ispezione e calcoli)

### Esecuzione
1. Clona il repository ed entra nella cartella:
   ```bash
   git clone [https://github.com/deste37/metric-diagnostics-agent.git](https://github.com/deste37/metric-diagnostics-agent.git)
   cd metric-diagnostics-agent
   ```
2. Inserisci un file `.csv` o `.xlsx` nella cartella `data/`.
3. Avvia Codex CLI e invoca la skill:
   ```bash
   codex
   ```
   ```text
   $metric-diagnostics Analizza data/nome_file.csv: verifica prima la qualità dei dati, poi spiega perché [metrica] è variata rispetto a [periodo] scomponendo il movimento per [dimensioni]. Salva il report in reports/.
   ```

## Stack
* **Agentic AI:** OpenAI Codex CLI (`v0.179.0`), Custom Skills (`SKILL.md`)
* **Analisi dati:** Python, Pandas
* **Reporting:** Markdown riproducibile
