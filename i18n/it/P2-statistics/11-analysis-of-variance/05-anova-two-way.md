---
title: Due fattori
source: content/P2-statistics/11-analysis-of-variance/05-anova-two-way.md
source_hash: "da02a62b"
translator: agent
reviewed_by: ""
---

Minh prova due piani d'irrigazione e tre varietà di riso su dodici appezzamenti. Ognuna delle sei coppie piano-varietà ha due appezzamenti. Vuole tre risposte: il piano conta, la varietà conta, e la varietà migliore dipende dal piano?

## Il modello

::: definition def:anova-two-way-model (Modello a due vie)
Il fattore $A$ ha $a$ livelli e il fattore $B$ ha $b$ livelli. La cella $(i, j)$ contiene $n$ unità, con le risposte
$$ Y_{ijl} = \mu + \alpha_i + \beta_j + \gamma_{ij} + \varepsilon_{ijl} , \qquad l = 1, \ldots, n , $$
dove gli $\varepsilon_{ijl}$ sono indipendenti $\mathcal{N}(0, \sigma^2)$ e $\sum_i \alpha_i = \sum_j \beta_j = 0$, $\sum_i \gamma_{ij} = 0$ per ogni $j$, $\sum_j \gamma_{ij} = 0$ per ogni $i$. L'analisi di questo modello è l'**analisi della varianza a due vie**. Un disegno con lo stesso numero di unità in ogni cella è **bilanciato**.
:::

::: lean def:anova-two-way-model
:::

Gli $\alpha_i$ e i $\beta_j$ sono gli **effetti principali**. La media della cella è $\mu_{ij} = \mu + \alpha_i + \beta_j + \gamma_{ij}$.

::: definition def:anova-interaction (Interazione)
L'**interazione** della cella $(i, j)$ è $\gamma_{ij} = \mu_{ij} - \overline{\mu}_{i\cdot} - \overline{\mu}_{\cdot j} + \overline{\mu}_{\cdot\cdot}$, dove un punto indica una media su quell'indice. I fattori **interagiscono** quando qualche $\gamma_{ij} \ne 0$.
:::

::: lean def:anova-interaction
:::

Senza interazione, l'effetto di un cambio di varietà è lo stesso sotto ogni piano, e le spezzate delle medie di cella rispetto a $j$ sono parallele (@fig:anova-interaction).

::: figure fig:anova-interaction {fig=p2-anova-interaction width=1}
Medie di cella di un disegno a due fattori rispetto al livello di $B$, una spezzata per ogni livello di $A$. Nel primo riquadro: nessuna interazione, le spezzate sono parallele. Nel secondo riquadro: interazione, la distanza tra le spezzate cambia con $B$.
:::

## La decomposizione

Scrivi $\overline{Y}_{ij\cdot}$ per una media di cella, $\overline{Y}_{i\cdot\cdot}$ e $\overline{Y}_{\cdot j\cdot}$ per le medie di riga e di colonna e $\overline{Y}$ per la media generale. Definisci
$$ \operatorname{SSA} = bn\sum_i (\overline{Y}_{i\cdot\cdot} - \overline{Y})^2 , \qquad \operatorname{SSB} = an\sum_j (\overline{Y}_{\cdot j\cdot} - \overline{Y})^2 , $$
$$ \operatorname{SSAB} = n\sum_{i,j} (\overline{Y}_{ij\cdot} - \overline{Y}_{i\cdot\cdot} - \overline{Y}_{\cdot j\cdot} + \overline{Y})^2 , \qquad \operatorname{SSE} = \sum_{i,j,l} (Y_{ijl} - \overline{Y}_{ij\cdot})^2 . $$

::: theorem thm:anova-two-way-decomposition (Decomposizione a due vie)
In un disegno bilanciato, $\operatorname{SST} = \operatorname{SSA} + \operatorname{SSB} + \operatorname{SSAB} + \operatorname{SSE}$. Se tutti gli $\alpha_i$ sono 0, allora $\frac{\operatorname{SSA}/(a - 1)}{\operatorname{SSE}/(ab(n - 1))} \sim F(a - 1, ab(n - 1))$. Lo stesso vale per $B$ con $b - 1$ e per l'interazione con $(a - 1)(b - 1)$ gradi di libertà.
:::

::: proof
Scrivi $Y_{ijl} - \overline{Y} = r_i + c_j + g_{ij} + e_{ijl}$ con $r_i = \overline{Y}_{i\cdot\cdot} - \overline{Y}$, $c_j = \overline{Y}_{\cdot j\cdot} - \overline{Y}$, $g_{ij} = \overline{Y}_{ij\cdot} - \overline{Y}_{i\cdot\cdot} - \overline{Y}_{\cdot j\cdot} + \overline{Y}$ ed $e_{ijl} = Y_{ijl} - \overline{Y}_{ij\cdot}$. Come vettori di $\mathbb{R}^{abn}$ queste quattro parti sono ortogonali. Per esempio, $\sum_{i,j,l} r_ic_j = n(\sum_i r_i)(\sum_j c_j) = 0$, perché il disegno è bilanciato e $\sum_i r_i = 0$. Inoltre $\sum_{i,j,l} r_ig_{ij} = n\sum_i r_i\sum_j g_{ij} = 0$, perché ogni riga di $g$ ha somma 0. La parte $e$ ha somma 0 in ogni cella, e le altre tre sono costanti sulle celle. Le lunghezze al quadrato sono le quattro somme dei quadrati, e il teorema di Pitagora dà la loro somma.

Le quattro parti sono le proiezioni di $\mathbf{Y}$ su quattro sottospazi ortogonali. Le loro dimensioni sono $a - 1$, $b - 1$, $(a - 1)(b - 1)$ e $ab(n - 1)$, dal numero di valori liberi sotto le condizioni di somma. Se tutti gli $\alpha_i = 0$, il vettore delle medie ha proiezione nulla sullo spazio delle righe. Allora il @thm:sdist-projection-chi-squared, applicato a $\frac{\mathbf{Y} - \mathbb{E}\mathbf{Y}}{\sigma}$, rende $\frac{\operatorname{SSA}}{\sigma^2}$ e $\frac{\operatorname{SSE}}{\sigma^2}$ indipendenti $\chi^2(a - 1)$ e $\chi^2(ab(n - 1))$. Il rapporto ha la legge della @def:sdist-f. I casi di $B$ e dell'interazione sono analoghi.
:::

::: lean thm:anova-two-way-decomposition
:::

::: algorithm alg:anova-two-way (Tabella a due vie)
1. Calcola le medie di cella, di riga, di colonna e la media generale.
2. Calcola $\operatorname{SSA}$, $\operatorname{SSB}$, $\operatorname{SSAB}$ e $\operatorname{SSE}$ come sopra, e $\operatorname{SST}$ come controllo.
3. Dividi ogni somma per i propri gradi di libertà per ottenere i quadrati medi.
4. Dividi i quadrati medi di $A$, $B$ e $AB$ per $\operatorname{MSE}$ e trova i valori p nella coda superiore della legge $F$.
:::

```go file=examples/P2/anova/anova.go region=twoway
var ssa, ssb, ssab, sse, sst float64
for i := range y {
    ssa += float64(b*n) * (row[i] - grand) * (row[i] - grand)
    for j := range y[i] {
        g := cell[i][j] - row[i] - col[j] + grand
        ssab += float64(n) * g * g
        for _, v := range y[i][j] {
            sse += (v - cell[i][j]) * (v - cell[i][j])
            sst += (v - grand) * (v - grand)
        }
    }
}
for j := range col {
    ssb += float64(a*n) * (col[j] - grand) * (col[j] - grand)
}
```

::: example ex:anova-minh (Irrigazione e varietà)
Le rese di Minh, in tonnellate per ettaro, sono $(6, 8)$, $(9, 11)$, $(7, 9)$ sotto il piano 1 e $(10, 12)$, $(14, 12)$, $(15, 17)$ sotto il piano 2, per le varietà 1, 2, 3. Le medie di cella sono $7, 10, 8$ e $11, 13, 16$. Le medie dei piani sono 8.33 e 13.33, le medie delle varietà sono 9, 11.5 e 12, e $\overline{Y} = 10.83$.

| fonte | SS | df | MS | F | p |
|---|---|---|---|---|---|
| piano | 75 | 1 | 75 | 37.5 | 0.0009 |
| varietà | 20.67 | 2 | 10.33 | 5.17 | 0.050 |
| interazione | 14 | 2 | 7 | 3.5 | 0.098 |
| errore | 12 | 6 | 2 | | |
| totale | 121.67 | 11 | | | |

Il piano 2 è migliore di 5 tonnellate. Le stime delle interazioni sono $\pm 0.5$, $\pm 1$ e $\mp 1.5$: la varietà 3 è la peggiore sotto il piano 1 e la migliore sotto il piano 2. Con due appezzamenti per cella il test $F$ dell'interazione ha poca potenza, e $p = 0.098$ non dimostra che le spezzate sono parallele.
:::

La @fig:anova-two-way-table mostra una tabella più grande, dove l'interazione è la parte di ogni media di cella che la riga e la colonna non spiegano.

::: figure fig:anova-two-way-table {fig=p2-anova-two-way-table width=0.8}
Una tabella $3 \times 4$ di medie di cella suddivisa in media generale, effetti di riga, effetti di colonna e interazioni. Ogni media di cella è la somma delle quattro parti al suo posto. Le interazioni hanno somma 0 lungo ogni riga e ogni colonna.
:::

Se l'interazione è presente, un effetto principale è una media sui livelli dell'altro fattore e può nascondere effetti opposti. Confronta allora le medie di cella, o i livelli di un fattore a ogni livello dell'altro.

::: example ex:anova-minh-simple (I piani varietà per varietà)
Per Minh, confronta i due piani dentro ogni varietà. La differenza di due medie di cella ha errore standard $\sqrt{2\operatorname{MSE}/n} = \sqrt{2 \cdot 2/2} = 1.41$ con 6 gradi di libertà, e $t_{6,0.025} = 2.447$. Le differenze, piano 2 meno piano 1, sono 4, 3 e 8 tonnellate, con $t = 2.83$, $2.12$ e $5.66$. Il piano 2 è molto migliore per la varietà 3, e per la varietà 2 i dati non mostrano una differenza al 5%. L'effetto principale di 5 tonnellate è la media di 4, 3 e 8 e nasconde quanto sono diversi. Tre test così fatti insieme richiedono una correzione della @sec:anova-contrasts.
:::

::: pitfall pit:anova-unbalanced (Disegni sbilanciati)
La dimostrazione richiede celle di dimensioni uguali. Con dimensioni disuguali le parti $r$ e $c$ non sono ortogonali, e $\operatorname{SSA}$ dipende dal fatto che $B$ sia stimato per primo. I programmi stampano allora somme dei quadrati sequenziali o aggiustate la cui somma non è $\operatorname{SST}$. Usa il confronto di modelli annidati della @sec:anova-regression.
:::

## Più fattori

Lo stesso schema funziona per tre o più fattori in un disegno bilanciato. Prendi i fattori $A$, $B$ e $C$ con $a$, $b$ e $c$ livelli, con $n$ unità per cella. La somma dei quadrati totale si divide in sette parti più l'errore: tre effetti principali, tre interazioni di due fattori e un'interazione di tutti e tre. I gradi di libertà di ogni parte sono il prodotto dei $(\text{livelli} - 1)$ dei rispettivi fattori, come $(a - 1)(b - 1)(c - 1)$ per $ABC$. Ogni parte è il quadrato della lunghezza di una proiezione sul proprio sottospazio, come nel @thm:anova-two-way-decomposition, e ogni $F$ divide il proprio quadrato medio per $\operatorname{MSE}$. Per esempio, tre fattori a due livelli con $n = 2$ danno 16 unità: sette parti di un grado di libertà ognuna e 8 per l'errore. Le interazioni di tre o più fattori sono spesso difficili da interpretare, e una grande interazione suggerisce di guardare le medie di cella.

::: check chk:anova-two-way
1. Un disegno $3 \times 4$ ha $n = 2$ unità per cella. Dai i gradi di libertà delle quattro somme dei quadrati.
2. Le medie di cella di una tabella $2 \times 2$ sono $\mu_{11} = 5$, $\mu_{12} = 7$, $\mu_{21} = 6$, $\mu_{22} = 8$. Trova $\gamma_{11}$.
3. Perché l'interazione non si può testare quando $n = 1$?
:::
