# Diagnostica fatturato — novembre 2026 vs novembre 2025

## Risposta

Il fatturato registrato è diminuito di **€17.700 (−25,1%)**, da **€70.500** a **€52.800**, dopo aver rimosso una riga 2026 duplicata. Il principale contributore verificato è il calo di **Alfa Srl (−€17.600)**, dovuto nei dati a un passaggio da €20.000 a €2.400. Per segmento, la riduzione Enterprise (−€20.000) è parzialmente compensata da Mid-Market (+€1.000) e SMB (+€1.300). Per categoria, Software scende di €12.000 e Consulenza di €5.200; Hardware cala di €500.

La riga duplicata, se lasciata nel totale, gonfia novembre 2026 di €4.800 e fa apparire la contrazione pari a soli €12.900 (−18,3%). Quindi la qualità del dato modifica materialmente sia il livello sia la variazione.

## Definizione e perimetro

- **Metrica:** somma della colonna `revenue` (fatturato registrato in euro; valuta dedotta dai valori, da confermare con il proprietario del dato).
- **Confronto:** tutte le righe datate novembre 2026 contro tutte quelle datate novembre 2025, confronto anno su anno.
- **Popolazione/grana:** righe d’ordine del CSV, trattate come ordini tramite `order_id`; nessun filtro aggiuntivo.
- **Fonte di controllo:** `data/vendite_test.csv`, unico file fornito.
- **Regola qualità applicata:** eliminata una riga completamente identica duplicata in 2026. La colonna `revenue` è mantenuta anche dove `unit_price` manca; non si ricostruiscono ricavi da quantità e prezzo.

## Qualità dei dati

| Controllo | Esito | Impatto/nota |
|---|---|---|
| Schema e tipi | 19 righe, 9 colonne; data letta inizialmente come testo, quantità e ricavo interi, prezzo float | Un solo schema nel file; nessun confronto possibile con fonti esterne |
| Date | Date valide dal 03/11/2025 al 29/11/2026; 9 righe 2025 e 10 grezze 2026 | Solo novembre è presente. Non è documentata la completezza del mese: mancano date del 30 novembre in entrambi gli anni, anche se ciò non prova vendite mancanti |
| Duplicati | `order_id` 2008 compare due volte con righe identiche; una duplicazione esatta | Rimozione di una riga riduce novembre 2026 di €4.800 e corregge il confronto |
| Valori mancanti | `unit_price` mancante su `Theta Srl`, ordine 2009, 5 unità; `revenue` è €2.000 | Totale ricavi ancora utilizzabile; il prezzo implicito sarebbe €400, ma non viene imputato |
| Coerenza ricavo | Tutte le righe con prezzo presente rispettano `units × unit_price = revenue` | Nessuna discrepanza verificata sulle righe complete |
| Categorie | 7 clienti, 3 segmenti, 3 regioni e 3 categorie prodotto, senza valori nulli o etichette evidentemente anomale | Nessuno schema drift verificabile con un solo file |

## Movimento del fatturato

| Periodo | Righe grezze | Righe dopo deduplica | Fatturato dopo deduplica | Unità dopo deduplica |
|---|---:|---:|---:|---:|
| Novembre 2025 | 9 | 9 | €70.500 | 98 |
| Novembre 2026 | 10 | 9 | €52.800 | 74 |
| **Variazione** |  |  | **−€17.700 (−25,1%)** | **−24 (−24,5%)** |

Senza deduplica, novembre 2026 totalizza €57.600 e la variazione sarebbe −€12.900 (−18,3%). L’ordine duplicato spiega la differenza di €4.800 tra le due stime del fatturato 2026.

## Scomposizione per cliente

Contributo % = variazione del gruppo divisa per la variazione complessiva di −€17.700. Un contributo positivo indica che il gruppo ha spinto la diminuzione; un valore negativo indica compensazione.

| Cliente | Nov 2025 | Nov 2026 | Variazione | Contributo alla variazione |
|---|---:|---:|---:|---:|
| Alfa Srl | €20.000 | €2.400 | **−€17.600** | **99,4%** |
| Delta Spa | €14.400 | €12.000 | −€2.400 | 13,6% |
| Zeta Srl | €4.000 | €3.000 | −€1.000 | 5,6% |
| Epsilon Srl | €4.000 | €4.800 | +€800 | −4,5% |
| Beta Spa | €14.600 | €14.800 | +€200 | −1,1% |
| Gamma Srl | €13.500 | €13.800 | +€300 | −1,7% |
| Theta Srl | €0 | €2.000 | +€2.000 | −11,3% |
| **Totale** | **€70.500** | **€52.800** | **−€17.700** | **100,0%** |

Alfa rappresenta quasi tutta la contrazione netta; gli altri cali (Delta e Zeta) sono in parte compensati da Gamma, Epsilon, Beta e dall’ingresso osservato di Theta nel dataset. L’assenza di vendite di un cliente nel periodo base non dimostra che sia un nuovo cliente in senso commerciale.

## Scomposizione per segmento

| Segmento | Nov 2025 | Nov 2026 | Variazione | Contributo alla variazione |
|---|---:|---:|---:|---:|
| Enterprise | €34.400 | €14.400 | **−€20.000** | **113,0%** |
| Mid-Market | €18.600 | €19.600 | +€1.000 | −5,6% |
| SMB | €17.500 | €18.800 | +€1.300 | −7,3% |
| **Totale** | **€70.500** | **€52.800** | **−€17.700** | **100,0%** |

La perdita in Enterprise supera il calo netto complessivo; la crescita degli altri due segmenti ne compensa €2.300. La discesa Enterprise coincide con quella di Alfa (Enterprise, −€17.600) e con la riduzione di Delta (Enterprise, −€2.400): insieme riconciliano esattamente il calo del segmento.

## Scomposizione per categoria prodotto

| Categoria | Nov 2025 | Nov 2026 | Variazione | Contributo alla variazione |
|---|---:|---:|---:|---:|
| Software | €42.000 | €30.000 | **−€12.000** | **67,8%** |
| Consulenza | €12.000 | €6.800 | **−€5.200** | **29,4%** |
| Hardware | €16.500 | €16.000 | −€500 | 2,8% |
| **Totale** | **€70.500** | **€52.800** | **−€17.700** | **100,0%** |

Software e Consulenza spiegano insieme €17.200, il 97,2% del calo netto; Hardware aggiunge €500 di contrazione. Le tre viste (cliente, segmento, categoria) sono tagli alternativi della stessa variazione, quindi i rispettivi contributi non vanno sommati tra loro.

## Verificato, ipotesi e prossimi controlli

**Verificato:** totali calcolati dalla colonna `revenue`; deduplica esatta per riga/order_id 2008; cali per cliente, segmento e categoria sopra riportati. Le scomposizioni di ciascun taglio riconciliano esattamente a −€17.700.

**Ipotesi da verificare:** il calo di Alfa/Enterprise potrebbe riflettere minori ordini, rinnovi mancati, timing o variazioni del mix. Il solo confronto annuale aggregato non consente di scegliere tra queste spiegazioni né di attribuire causalità.

**Ancora da chiarire:** confermare che `order_id` identifichi univocamente un ordine e che la riga 2008 sia una duplicazione di caricamento; confermare completezza del mese e significato/valuta di `revenue`; verificare prezzo mancante su Theta. Per capire il perché operativo, controllare ordini e fatture di Alfa e Delta, rinnovi/opportunità Enterprise, prezzi e volumi per categoria, e confrontare il mese completo con il sistema contabile.

## Codice di riproduzione

Eseguito con Python 3 e pandas; il codice seguente riproduce profilazione essenziale, deduplica e scomposizioni:

```python
import pandas as pd

path = "data/vendite_test.csv"
df = pd.read_csv(path)
df["order_date"] = pd.to_datetime(df["order_date"], errors="coerce")

# Profilazione: righe/colonne, tipi, intervallo date, null, duplicati e mesi
print(df.shape, df.dtypes, df["order_date"].min(), df["order_date"].max())
print(df.isna().sum())
print(df[df.duplicated("order_id", keep=False)])
print(df.groupby(df["order_date"].dt.to_period("M")).agg(
    rows=("order_id", "size"), revenue=("revenue", "sum")
))
print(df[df["unit_price"].notna() &
          (df["revenue"] != df["units"] * df["unit_price"])])

# Confronto: rimuove solo righe integralmente identiche
clean = df.drop_duplicates()
nov = clean[clean["order_date"].dt.month.eq(11)].copy()
nov["year"] = nov["order_date"].dt.year
print(nov.groupby("year").agg(revenue=("revenue", "sum"), units=("units", "sum")))

# Ogni tabella riconcilia la variazione totale
for dimension in ["customer", "segment", "product_category"]:
    table = nov.pivot_table(index=dimension, columns="year",
                            values="revenue", aggfunc="sum", fill_value=0)
    table[2025] = table.get(2025, 0)
    table[2026] = table.get(2026, 0)
    table["delta"] = table[2026] - table[2025]
    table["contribution_pct"] = table["delta"] / (52800 - 70500) * 100
    print(dimension, table[[2025, 2026, "delta", "contribution_pct"]])
```
