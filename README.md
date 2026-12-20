# Metric Diagnostics & Data Quality AI Agents

Suite di agenti AI locali costruita con **OpenAI Codex CLI** e skill personalizzate (`SKILL.md`) per coprire l'intero workflow di analytics affidabile in modo strutturato e riproducibile:
1. **`analyze-data-quality`** — certifica se i dati sono affidabili prima di analizzarli.
2. **`metric-diagnostics`** — diagnostica perché una metrica di business è variata rispetto a una baseline (YoY, MoM, QoQ o target).

## Struttura del progetto

```text
metric-diagnostics-agent/
├── .agents/
│   └── skills/
│       ├── analyze-data-quality/
│       │   └── SKILL.md                           # Audit qualità dati in 8 step
│       └── metric-diagnostics/
│           └── SKILL.md                           # Diagnostica driver KPI in 6 step
├── data/
│   └── vendite_test.csv                           # Dataset di test (nov 2025 vs nov 2026)
└── reports/
    ├── data_quality_vendite_test_2026-12-20.md    # Report di audit qualità dati
    └── diagnostic_vendite_novembre_2026.md        # Report diagnostico sui driver di fatturato
```

## Come funziona il workflow in coppia

### 1. `analyze-data-quality` (Audit qualità dati)
Verifica se un dataset è sicuro da usare attraverso 8 fasi:
1. **Contesto e domanda di qualità** (grana attesa, chiavi candidate, colonne temporali, regole di dominio).
2. **Percorso ispezionabile** (esecuzione in Python/Pandas o SQL con codice tracciato).
3. **Profilazione compatta** (righe, colonne, tipi inferiti, nulli, distinti, intervalli temporali).
4. **Controlli core** (completezza, unicità, validità, consistenza, integrità, timeliness, volume/shape).
5. **Controlli specifici per tipo di tabella** (eventi, dimensioni, fatti, feature ML, esperimenti A/B).
6. **Anomalie temporali e distribuzioni** (drift, ritardi di aggiornamento, outlier robusti).
7. **Rischi analitici e severità** (*Critica, Alta, Media, Bassa* con confidenza e impatto a valle).
8. **Rimedi, test automatici e report** salvato in `reports/`.

### 2. `metric-diagnostics` (Root-Cause Analysis)
Spiega il movimento di un KPI solo dopo aver verificato i dati, in 6 fasi:
1. **Definizione della domanda diagnostica** (metrica, periodo focale, baseline, granularità e fonte).
2. **Data Quality Guardrail** (ispezione di schema, tipi, nulli, duplicati e completezza dei periodi).
3. **Quantificazione del pattern** (variazione assoluta e percentuale esatta prima di cercare cause).
4. **Piano diagnostico** (selezione dei tagli rilevanti: cliente, segmento, categoria, ecc.).
5. **Decomposizione dei driver** (contributi additivi riconciliati, *mix shift* vs effetto interno, residui).
6. **Implicazioni e report riproducibile** salvato in `reports/` con evidenze verificate, ipotesi, punti aperti e codice Python/Pandas eseguito.

## Caso di validazione (`vendite_test.csv`)

Entrambi gli agenti sono stati testati su un dataset vendite simulato (19 righe grezze, 9 colonne; novembre 2025 vs novembre 2026) contenente anomalie intenzionali:

* **Audit qualità (`analyze-data-quality`):**
  * Rilevato il duplicato esatto `order_id=2008` (1 riga su 19, 5,3%), che sul dato grezzo sovrastimava il fatturato di novembre 2026 di **4.800** e le unità di **4**, riducendo artificialmente il calo YoY da **−17.700 (−25,1%)** a **−12.900 (−18,3%)**.
  * Segnalato il valore mancante `unit_price` su `order_id=2009` (1/19, 5,3%) con prezzo implicito pari a `400`, senza imputazione automatica.
  * Verificata la coerenza aritmetica `units × unit_price = revenue` su tutte le 18 righe con prezzo presente, zero valori negativi o stringhe vuote.
  * Report completo: [`reports/data_quality_vendite_test_2026-12-20.md`](reports/data_quality_vendite_test_2026-12-20.md)

* **Diagnosi KPI (`metric-diagnostics`):**
  * Variazione totale deduplicata: fatturato da **€70.500** a **€52.800** (**−€17.700**, **−25,1%**).
  * Principali driver negativi: cliente **Alfa Srl** (−€17.600), segmento **Enterprise** (−€20.000), categoria **Software** (−€12.000).
  * Report completo: [`reports/diagnostic_vendite_novembre_2026.md`](reports/diagnostic_vendite_novembre_2026.md)

## Come usarli in locale

### Prerequisiti
* OpenAI Codex CLI installato
* Python 3 con `pandas`

### Esecuzione
1. Clona il repository ed entra nella cartella:
   ```bash
   git clone [https://github.com/deste37/metric-diagnostics-agent.git](https://github.com/deste37/metric-diagnostics-agent.git)
   cd metric-diagnostics-agent
   ```
2. Inserisci un file `.csv` o `.xlsx` nella cartella `data/`.
3. Avvia Codex CLI:
   ```bash
   codex
   ```
4. Esegui prima l'audit qualità dati:
   ```text
   $analyze-data-quality Esegui un audit completo di qualità dati su data/nome_file.csv e salva il report in reports/.
   ```
5. Poi lancia la diagnosi sui driver di business:
   ```text
   $metric-diagnostics Analizza data/nome_file.csv: spiega perché [metrica] è variata rispetto a [periodo] scomponendo il movimento per [dimensioni]. Salva il report in reports/.
   ```

## Stack
* **Agentic AI:** OpenAI Codex CLI (`v0.179.0`), Custom Skills (`SKILL.md`)
* **Analisi dati:** Python, Pandas
* **Reporting:** Markdown riproducibile
