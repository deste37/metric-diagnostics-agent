# Audit qualità dati — `vendite_test.csv`

**Data audit:** 20 dicembre 2026  
**File analizzato:** `data/vendite_test.csv` (1.236 byte)  
**Esito complessivo:** utilizzabile con cautela per analisi esplorative del fatturato dopo gestione esplicita di un duplicato; non pronto come fonte autorevole senza chiarimenti su grana, completezza e semantica dei campi.

## 1. Dataset e grana

Il CSV ha 19 righe e 9 colonne: `order_id`, `order_date`, `customer`, `segment`, `region`, `product_category`, `units`, `unit_price`, `revenue`. Le date valide vanno dal 3 novembre 2025 al 29 novembre 2026; tutte le righe appartengono a novembre 2025 o novembre 2026.

La grana più plausibile è una riga per ordine, dato il nome `order_id`; tuttavia il file non documenta se ordini multi-prodotto possano produrre più righe. Sono presenti 18 ID distinti: l’ID 2008 compare su due righe integralmente identiche. Il dataset non contiene una chiave di riga indipendente che consenta di distinguere una duplicazione di caricamento da due righe legittime dello stesso ordine. Per i conteggi e gli importi “deduplicati” qui sotto è stata rimossa una sola copia della riga esatta; questa scelta va confermata dal proprietario.

| Colonna | Tipo pandas inferito | Non nulli | Distinti | Nota |
|---|---|---:|---:|---|
| `order_id` | intero | 19 | 18 | ID 2008 duplicato |
| `order_date` | stringa ISO | 19 | 18 | parsing data riuscito su tutte le righe |
| `customer` | stringa | 19 | 7 | — |
| `segment` | stringa | 19 | 3 | Enterprise, Mid-Market, SMB |
| `region` | stringa | 19 | 3 | Nord, Centro, Sud |
| `product_category` | stringa | 19 | 3 | Software, Hardware, Consulenza |
| `units` | intero | 19 | 11 | da 2 a 20 |
| `unit_price` | numerico decimale | 18 | 3 | un valore mancante; osservati 400, 500, 1.200 |
| `revenue` | intero | 19 | 14 | da 2.000 a 14.400 |

## 2. Controlli eseguiti

- Schema, tipi inferiti, conteggi, distinti, minimi/massimi e statistiche di base.
- Null e stringhe vuote; ricerca di date non interpretabili e future rispetto al 20/12/2026.
- Righe duplicate esatte, duplicati su `order_id` e su `order_id` + `order_date`.
- Segni e zeri per quantità, prezzo e ricavo; coerenza `units × unit_price = revenue` sui prezzi presenti.
- Cardinalità e frequenze di dimensioni categoriali; coerenza interna cliente-segmento/cliente-regione.
- Distribuzione per anno, date osservate e intervallo temporale; confronto descrittivo dei due novembre.
- Verifica della possibilità di stimare il prezzo mancante dal rapporto ricavo/quantità, senza imputarlo.

## 3. Risultati e gravità

| Gravità / confidenza | Evidenza | Rischio e causa plausibile | Rimedio o test |
|---|---|---|---|
| **Alta / alta** | `order_id=2008` appare due volte con tutti i 9 campi uguali. 1 riga su 19 (5,3%) è un duplicato esatto; 2 righe (10,5%) sono coinvolte nel gruppo ID ripetuto. | Sommare il file grezzo sovrastima revenue di 4.800 e units di 4 per novembre 2026. Probabile doppio caricamento, ma la semantica della grana non è documentata. | Verificare l’ordine 2008 alla fonte. Aggiungere vincolo/test di unicità su `order_id` se la grana è davvero una riga per ordine; altrimenti definire la chiave composta corretta. Monitorare duplicati esatti separatamente. |
| **Media / alta** | `unit_price` manca per ordine 2009 (1/19, 5,3%); `units=5`, `revenue=2000`. Il prezzo implicito è 400, coerente con altre righe di Consulenza, ma non verificabile da questo record. | Analisi prezzo/sconti e ricostruzioni del ricavo per riga possono essere incomplete o assumere erroneamente il prezzo standard. Il ricavo registrato è comunque disponibile. | Recuperare il prezzo sorgente o documentare perché è nullo. Test di non-null per `unit_price`, oppure null ammesso solo con motivazione e con `revenue` valorizzato. Non imputare automaticamente. |
| **Media / media** | Tutte le date parse correttamente, formato visualizzato `YYYY-MM-DD`; valori dal 2025-11-03 al 2026-11-29. Non ci sono date future rispetto al 20/12/2026. Il file non include dati oltre novembre 2026. | Se il file dovrebbe essere aggiornato giornalmente o includere dicembre, il dato è vecchio; non è noto il calendario atteso né se l’estratto sia intenzionalmente limitato a novembre. | Dichiarare periodo e frequenza di aggiornamento attesi; aggiungere soglia di freshness applicabile solo dopo aver concordato la frequenza e controlli di copertura periodo. |
| **Media / media** | Sono presenti 9 righe nel novembre 2025 e 10 grezze nel novembre 2026 (9 ID unici). Le date del mese non sono continue; ultima data 2025: 28/11; ultima 2026: 29/11. | Non è possibile stabilire se manchino ordini, se esistano date senza vendite o se l’estratto sia completo. Un confronto mensile è sensibile alla completezza del periodo. | Confrontare con sorgente contabile o calendario di caricamento. Usare copertura e conteggio di partizioni/giorni attesi, non la continuità quotidiana, come test di completezza. |
| **Bassa / alta** | Nessun valore negativo o zero in `units`, `unit_price` osservato o `revenue`. Zero stringhe vuote rilevate; nessun null in colonne diverse da `unit_price`. | Nessuna anomalia di range evidente per i valori presenti, ma i limiti di business non sono specificati. | Codificare intervalli e valori ammessi approvati dal dominio. |
| **Bassa / alta** | Per tutte le 18 righe con prezzo presente, `units × unit_price = revenue` esattamente. Nessun mismatch. | Coerenza aritmetica buona sui record verificabili; non prova che l’importo sia in euro né che prezzo e ricavo abbiano la stessa semantica (lordo/netto, sconti, imposte). | Mantenere test aritmetico con tolleranza definita se in futuro si usano decimali; documentare valuta e definizione di `revenue`. |
| **Bassa / media** | Nessuna incoerenza osservata tra segmento o regione all’interno dello stesso cliente (ogni cliente ha un solo valore per ciascuna dimensione nel file). Categorie: 7 clienti, 3 segmenti, 3 regioni, 3 categorie. | Un estratto piccolo e senza dizionario non consente di rilevare categorie mancanti o deriva rispetto al sistema sorgente. | Definire domini ammessi e confrontare periodicamente con anagrafica/dimensioni ufficiali. |
| **Non valutabile** | Non sono disponibili chiavi esterne o tabelle collegate. | Orfani, integrità referenziale, moltiplicazione da join e completezza contro fonti esterne non sono verificabili. | Eseguire controlli al join con anagrafiche ordini/clienti/prodotti quando disponibili. |

### Riepilogo numerico per periodo

| Periodo | Righe grezze | ID distinti | Revenue grezzo | Righe dopo rimozione duplicati esatti | Revenue deduplicato | Units deduplicate |
|---|---:|---:|---:|---:|---:|---:|
| Novembre 2025 | 9 | 9 | 70.500 | 9 | 70.500 | 98 |
| Novembre 2026 | 10 | 9 | 57.600 | 9 | 52.800 | 74 |

La variazione deduplicata del revenue tra i due mesi è −17.700 (−25,1% sul 2025). Sul dato grezzo risulterebbe −12.900 (−18,3%): il duplicato riduce artificialmente la contrazione di 4.800. Questo confronto è descrittivo, non prova completezza dei due mesi né spiega le cause commerciali.

## 4. Anomalie temporali e distribuzione

Sono presenti solo due finestre annuali, entrambe a novembre, quindi non esiste una serie storica sufficiente per stimare trend, drift, stagionalità o cambiamenti persistenti di mix. Non è giustificato interpretare i giorni non presenti come lacune di acquisizione: possono essere giorni senza ordini.

Il file ha una data massima di 29/11/2026 e, alla data dell’audit (20/12/2026), un ritardo di 21 giorni rispetto a tale data. La freshness è **non valutabile** senza sapere se l’estratto debba includere dicembre o se sia intenzionalmente limitato a novembre.

Statistiche osservate (dati grezzi, inclusa la copia duplicata): `units` min 2, mediana 9, max 20; `unit_price` min 400, mediana 850, max 1.200 (18 valori); `revenue` min 2.000, mediana 5.000, max 14.400. Con 19 record e prezzi concentrati su tre livelli, test robusti di outlier o deriva distributiva non sarebbero informativi; non si segnala un outlier come errore solo sulla base di queste statistiche.

## 5. Cause probabili e usi impattati

Il rischio osservabile più concreto è un duplicato di caricamento dell’ordine 2008, con impatto diretto su somme, volumi e confronto anno su anno. La causa esatta resta da confermare sulla fonte. Il prezzo mancante per 2009 potrebbe dipendere da un difetto di estrazione, da una regola di memorizzazione selettiva o da un dato realmente assente; i campi presenti non discriminano queste possibilità.

Il file può sostenere conteggi e somme esplorative se il duplicato viene gestito e il perimetro del mese è dichiarato. Revenue e units non richiedono il prezzo per essere aggregati, ma metriche di prezzo medio, sconto o controlli di ricostruzione richiedono risoluzione del null. Dashboard ufficiali, riconciliazioni contabili e modelli di previsione non dovrebbero assumere che il CSV sia completo o rappresenti euro netti/lordi senza conferma.

## 6. Interventi e test consigliati

1. Confermare la grana e la regola di unicità con il proprietario; verificare il record 2008 all’origine e correggere l’ETL se è un duplicato tecnico.
2. Recuperare o motivare il `unit_price` mancante del record 2009; conservare una traccia esplicita della mancata imputazione.
3. Documentare valuta, trattamento di sconti/imposte, significato di revenue, frequenza di aggiornamento e copertura temporale attesa.
4. Automatizzare: parsing date senza errori; `order_id` univoco se confermato; campi obbligatori; domini di categorie; units/revenue non negativi e positivi secondo la regola di business; uguaglianza aritmetica dove il prezzo è presente; freshness e volume solo con soglie concordate.
5. Se ci sono join, controllare match rate e cardinalità prima/dopo ogni join; il CSV da solo non consente questo controllo.

## 7. Assunzioni e domande aperte

- `order_id` è trattato come chiave candidata, non come chiave confermata. La duplicazione esatta è rimossa solo per la tabella di riepilogo deduplicata.
- Valuta euro e significato di “fatturato” non sono dichiarati nel CSV; i valori sono riportati senza simbolo di valuta.
- Si presume che il file contenga dati di novembre 2025 e novembre 2026 perché tutte le righe ricadono in quei mesi; non è documentata la completezza.
- Domande aperte: la grana è ordine o riga d’ordine? Il duplicato 2008 è un doppio caricamento? Qual è la valuta e `revenue` è lordo o netto? Il prezzo 2009 è recuperabile? Il file è un estratto intenzionalmente limitato a novembre?

## 8. Codice eseguito

Profilazione e controlli eseguiti con Python 3 e pandas. Il codice seguente riproduce i principali conteggi riportati (la colonna `parsed_date` viene aggiunta solo in memoria):

```python
import pandas as pd
from pathlib import Path

path = Path("data/vendite_test.csv")
df = pd.read_csv(path)
df["parsed_date"] = pd.to_datetime(df["order_date"], errors="coerce")

print("shape", df.shape, "bytes", path.stat().st_size)
print("types", df.dtypes.to_dict())
print("nulls", df.isna().sum().to_dict())
print("empty strings", {
    c: int(df[c].astype("string").str.strip().eq("").sum())
    for c in df.columns if df[c].dtype == "object"
})
print("distinct", {c: int(df[c].nunique(dropna=True)) for c in df.columns})
print("exact duplicates", int(df.duplicated().sum()))
print("duplicate order IDs", df[df.duplicated("order_id", keep=False)])
print("invalid dates", int(df["parsed_date"].isna().sum()))
print("date range", df["parsed_date"].min(), df["parsed_date"].max())
print("future dates", int((df["parsed_date"] > pd.Timestamp("2026-12-20")).sum()))
print(df[["units", "unit_price", "revenue"]].describe(
    percentiles=[0.25, 0.5, 0.75]
))

for col in ["units", "unit_price", "revenue"]:
    print(col, "negative", int((df[col] < 0).sum()),
          "zero", int((df[col] == 0).sum()))

valid_price = df["unit_price"].notna()
mismatch = valid_price & (df["revenue"] != df["units"] * df["unit_price"])
print("revenue/price mismatches", df.loc[mismatch])
print("missing-price rows", df.loc[df["unit_price"].isna(),
      ["order_id", "units", "revenue"]].assign(
          implied_price=lambda x: x["revenue"] / x["units"]))

for col in ["customer", "segment", "region", "product_category"]:
    print(col, df[col].value_counts(dropna=False).to_dict())
print("customer segment variation",
      int(df.groupby("customer")["segment"].nunique().gt(1).sum()))
print("customer region variation",
      int(df.groupby("customer")["region"].nunique().gt(1).sum()))

df["year"] = df["parsed_date"].dt.year
print(df.groupby("year").agg(
    rows=("order_id", "size"), unique_ids=("order_id", "nunique"),
    revenue=("revenue", "sum"), units=("units", "sum"),
    min_date=("parsed_date", "min"), max_date=("parsed_date", "max")
))
clean = df.drop_duplicates()
print(clean.groupby("year").agg(
    rows=("order_id", "size"), revenue=("revenue", "sum"),
    units=("units", "sum")
))
```
