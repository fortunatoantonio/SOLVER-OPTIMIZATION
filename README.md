# Ottimizzazione Mineraria con Excel Solver

Progetto didattico sull'**ottimizzazione dinamica** dell'estrazione di una risorsa esauribile (miniera), sviluppato con **Microsoft Excel** e lo strumento **Solver**.

Lo strumento permette di sperimentare in modo concreto i concetti della teoria del controllo ottimale e del modello di **Hotelling** (1931), senza richiedere competenze matematiche avanzate.

---

## Anteprima

### Foglio Excel — struttura del modello

![Foglio Excel con formule del modello](screenshots/foglio_excel_formule.png)

### Configurazione di Solver

![Finestra Parametri Risolutore di Excel](screenshots/solver_configurazione.png)

### Risultato ottimale (r = 8%, α = 0,8)

![Tabella con percorso di estrazione ottimale](screenshots/risultato_ottimale.png)

### Confronto cash flow: estrazione ottimale vs uniforme

![Grafico e tabella del confronto DCF](screenshots/confronto_cashflow.png)

### Percorso ottimale di estrazione nel tempo

![Grafico del percorso ottimale di estrazione](screenshots/percorso_estrazione_ottimale.png)

### Analisi di sensibilità al tasso di sconto

![Tabella comparativa per diversi valori di r](screenshots/sensibilita_tasso_sconto.png)

![Grafico dei percorsi ottimali al variare di r](screenshots/percorsi_ottimali.png)

---

## Autore

**Antonio Fortunato** — Matricola: 3241439

---

## Obiettivo del progetto

Fornire uno strumento didattico accessibile per:

- comprendere come massimizzare il **valore attualizzato** di una risorsa naturale non rinnovabile;
- confrontare un percorso di estrazione **uniforme** con quello **ottimale**;
- analizzare l'effetto dei parametri economici (tasso di sconto, rendimenti decrescenti) sulla strategia di estrazione nel tempo.

---

## Contesto teorico

La teoria del controllo ottimale applicata all'economia cerca il percorso che massimizza un obiettivo sotto vincoli e condizioni specifiche. Nel caso delle risorse esauribili, Hotelling ha dimostrato che la gestione ottimale prevede un piano di estrazione che massimizza il valore attualizzato dei flussi di cassa, tenendo conto di:

- scorte residue;
- tasso di sconto;
- costi e rendimenti di produzione.

### Modello in tempo discreto

Il valore della miniera è la somma dei flussi di cassa scontati dall'anno 0 a T:

$$V(x_0, u) = \sum_{t=0}^{T} \beta^t \cdot u_t^\alpha$$

dove:

| Simbolo | Significato |
|---------|-------------|
| $u_t$ | quantità estratta nell'anno $t$ |
| $\alpha$ | parametro di efficienza (rendimenti decrescenti, $0 < \alpha < 1$) |
| $\beta = 1/(1+r)$ | fattore di sconto |
| $r$ | tasso di sconto |
| $x_t$ | riserva di minerale all'inizio dell'anno $t$ |

L'evoluzione della riserva segue:

$$x_{t+1} = x_t - u_t$$

**Condizioni iniziali e finali:**

- $x_0 = 1000$ unità (riserva iniziale)
- orizzonte temporale: 10 anni ($t = 0, \ldots, 9$)
- $x_T \geq 0$ (è ottimale estrarre tutta la riserva)
- $u_t \geq 0$ per ogni $t$

---

## Struttura del repository

| File / cartella | Descrizione |
|-----------------|-------------|
| `Esempio_Mina_Con_Grafico.xlsx` | Foglio Excel interattivo con il modello e i grafici |
| `screenshots/` | Immagini illustrative per il README |
| `Progetto OCT SOLVER.pdf` | Relazione completa del progetto |
| `Presentazione pdf.pdf` | Presentazione in formato PDF |
| `Analisi_Percorsi_Ottimali_Completo.pptx` | Slide PowerPoint dell'analisi |

---

## Utilizzo del file Excel

### Requisiti

- Microsoft Excel (o equivalente compatibile con **Solver**)
- Componente aggiuntivo **Solver** abilitato

### Parametri predefiniti

| Parametro | Cella | Valore |
|-----------|-------|--------|
| $\alpha$ (efficienza) | F2 | 0,8 |
| $r$ (tasso di sconto) | F3 | 8% |
| Riserve iniziali | F4 | 1000 |
| $\beta$ (fattore di sconto) | F5 | `=1/(1+F3)` |

### Struttura del foglio `Miniera`

| Colonna | Contenuto |
|---------|-----------|
| A | Anno ($t$) |
| B | Estrazione ($u_t$) — **celle variabili di decisione** |
| C | Riserve ($x_t$) |
| D | Cash flow attualizzato |
| E–F | Parametri del modello |

Il valore totale della miniera è calcolato in **B14** (`=SUM(D2:D12)`).

### Configurazione di Solver

1. Aprire `Esempio_Mina_Con_Grafico.xlsx`
2. Selezionare la cella obiettivo **B14** (valore della miniera)
3. Avviare **Solver** dal menu Strumenti / Dati
4. Impostare:

| Impostazione | Valore |
|--------------|--------|
| Obiettivo | Massimizzare **B14** |
| Variabili | **B2:B11** (estrazione annuale) |
| Vincolo 1 | `B2:B11` = intero |
| Vincolo 2 | `B2:B11` >= 0 |
| Vincolo 3 | `$C$12` >= 0 (riserva finale non negativa) |

5. Cliccare su **Risolvi**

> **Nota:** come stima iniziale, il modello ipotizza un'estrazione uniforme di 100 unità/anno (celle B2:B11).

---

## Risultati principali

Con i parametri base ($\alpha = 0{,}8$, $r = 8\%$, $x_0 = 1000$):

| Strategia | Valore della miniera |
|-----------|---------------------|
| Estrazione uniforme (100/anno) | 288,5 |
| Estrazione ottimale (Solver) | **314,2** |

Il percorso ottimale è **decrescente nel tempo**: il fattore di sconto incentiva un'estrazione più rapida nei primi anni, mentre i rendimenti decrescenti ($\alpha < 1$) limitano questo effetto.

### Analisi di sensibilità

Modificando $r$ e $\alpha$ si osservano effetti coerenti con la teoria:

- **Tasso di sconto più basso** → percorso meno ripido, minore incentivo a estrarre subito
- **$\alpha$ più basso** (rendimenti più decrescenti) → percorso più piatto, minore guadagno rispetto all'estrazione uniforme

---

## Applicazioni oltre il settore minerario

La stessa metodologia si applica ad altri contesti di ottimizzazione dinamica, ad esempio:

- gestione di riserve naturali;
- pianificazione agricola (superficie coltivata nel tempo);
- valutazione finanziaria di asset con traiettorie di produzione ottimali.

---

## Riferimenti bibliografici

- Hotelling, H. (1931). *The Economics of Exhaustible Resources*. Journal of Political Economy, 39, 137–175.
- Weber, E. J. (2005). *Optimal Control Theory for Undergraduates*. School of Economics and Commerce, University of Western Australia.

---

## Licenza

Progetto accademico a scopo didattico. Per informazioni sull'utilizzo o la citazione, contattare l'autore.
