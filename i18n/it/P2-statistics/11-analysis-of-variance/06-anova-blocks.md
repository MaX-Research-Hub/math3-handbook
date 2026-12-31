---
title: Blocchi
source: content/P2-statistics/11-analysis-of-variance/06-anova-blocks.md
source_hash: "0df0e31c"
translator: agent
reviewed_by: ""
---

I venti appezzamenti di Lan si trovano in cinque strisce del campo, e il terreno cambia da striscia a striscia. Se i quattro fertilizzanti ricadono in modo squilibrato sulle strisce, il terreno aumenta la varianza entro i gruppi e può falsare il confronto. Lan può fare di meglio: mettere ogni fertilizzante una volta in ogni striscia e assegnarli ai quattro appezzamenti di una striscia in modo casuale.

## Il disegno

::: definition def:anova-block-design (Disegno a blocchi randomizzati)
In un **disegno a blocchi randomizzati** le unità sono suddivise in $b$ blocchi di $k$ unità simili. Ognuno dei $k$ trattamenti viene assegnato a un'unità di ogni blocco, secondo un ordine casuale dentro il blocco. Il modello è
$$ Y_{ij} = \mu + \tau_i + \beta_j + \varepsilon_{ij} , \qquad \textstyle\sum_i \tau_i = \sum_j \beta_j = 0 , $$
con $\varepsilon_{ij} \sim \mathcal{N}(0, \sigma^2)$ indipendenti, per il trattamento $i$ nel blocco $j$.
:::

::: lean def:anova-block-design
:::

Questo è il modello a due vie con $n = 1$ e senza interazione. Le somme dei quadrati dei trattamenti e dei blocchi sono $\operatorname{SS}_{\text{tr}} = b\sum_i (\overline{Y}_{i\cdot} - \overline{Y})^2$ e $\operatorname{SS}_{\text{bl}} = k\sum_j (\overline{Y}_{\cdot j} - \overline{Y})^2$. L'errore è la parte che era l'interazione:
$$ \operatorname{SSE} = \sum_{i,j} (Y_{ij} - \overline{Y}_{i\cdot} - \overline{Y}_{\cdot j} + \overline{Y})^2 , $$
con $(k - 1)(b - 1)$ gradi di libertà. La dimostrazione del @thm:anova-two-way-decomposition, con $n = 1$, dà $\operatorname{SST} = \operatorname{SS}_{\text{tr}} + \operatorname{SS}_{\text{bl}} + \operatorname{SSE}$. In questo modello il vettore delle medie non ha componente nello spazio dell'interazione, quindi $\frac{\operatorname{SSE}}{\sigma^2} \sim \chi^2((k - 1)(b - 1))$. Se tutti i $\tau_i = 0$, allora $F = \frac{\operatorname{SS}_{\text{tr}}/(k - 1)}{\operatorname{SSE}/((k - 1)(b - 1))} \sim F(k - 1, (k - 1)(b - 1))$.

```go file=examples/P2/anova/anova.go region=blocks
var sstr, ssbl, sse, sst float64
for i := range y {
    sstr += float64(b) * (tr[i] - grand) * (tr[i] - grand)
    for j, v := range y[i] {
        e := v - tr[i] - bl[j] + grand
        sse += e * e
        sst += (v - grand) * (v - grand)
    }
}
for j := range bl {
    ssbl += float64(k) * (bl[j] - grand) * (bl[j] - grand)
}
```

I blocchi tolgono qualcosa all'errore. Un'analisi a una via degli stessi dati mette $\operatorname{SS}_{\text{bl}} + \operatorname{SSE}$ nella somma dei quadrati entro i gruppi. Se i blocchi differiscono, il $\operatorname{MSE}$ è molto più piccolo di quello, e il test ha maggiore potenza. Il costo è di $b - 1$ gradi di libertà dell'errore.

::: example ex:anova-lan-strips (Il campo di Lan a strisce)
La stagione successiva Lan usa il disegno a blocchi, con le cinque strisce come blocchi. Per confrontare le due analisi, supponi che ottenga gli stessi venti raccolti. Per striscia, il fertilizzante A dà 21, 20, 23, 19, 22, B dà 26, 23, 27, 24, 25, C dà 24, 21, 23, 20, 22 e D dà 29, 27, 26, 24, 24. Le medie delle strisce sono 25, 22.75, 24.75, 21.75 e 23.25.

| fonte | SS | df | MS | F | p |
|---|---|---|---|---|---|
| fertilizzanti | 85 | 3 | 28.33 | 18.89 | 0.0001 |
| strisce | 30 | 4 | 7.5 | 5.00 | 0.013 |
| errore | 18 | 12 | 1.5 | | |
| totale | 133 | 19 | | | |

La somma dei quadrati dei fertilizzanti è la stessa 85 dell'@ex:anova-lan-table, poiché dipende solo dalle medie dei gruppi. La somma dei quadrati entro i gruppi, 48, dell'analisi a una via si divide in 30 per le strisce e 18 per l'errore. Il quadrato medio dell'errore scende da 3 a 1.5, e $F$ raddoppia, da 9.44 a 18.89. Il punto critico al 5% sale da $F_{3,16,0.05} = 3.24$ a $F_{3,12,0.05} = 3.49$, un piccolo prezzo.
:::

## Le coppie sono blocchi di due

::: proposition prop:anova-paired-as-block (Il test t per dati accoppiati è un'analisi a blocchi)
Per $k = 2$ trattamenti in $b$ blocchi, sia $d_j = Y_{1j} - Y_{2j}$, con media $\overline{d}$ e varianza $s_d^2$. Allora la statistica $F$ a blocchi è il quadrato della statistica $t$ per dati accoppiati della @prop:cint-paired:
$$ F = \Big(\frac{\overline{d}}{s_d/\sqrt b}\Big)^2 . $$
:::

::: proof
Per $k = 2$, $\overline{Y}_{1\cdot} - \overline{Y} = \frac{\overline{d}}{2}$ e $\overline{Y}_{2\cdot} - \overline{Y} = -\frac{\overline{d}}{2}$, quindi $\operatorname{SS}_{\text{tr}} = 2b\frac{\overline{d}^2}{4} = \frac{b\overline{d}^2}{2}$. Il residuo dell'unità $(1, j)$ è
$$ Y_{1j} - \tfrac12(Y_{1j} + Y_{2j}) - \overline{Y}_{1\cdot} + \overline{Y} = \tfrac12 d_j - \tfrac12\overline{d} , $$
e il residuo di $(2, j)$ è il suo opposto. Quindi $\operatorname{SSE} = \frac12\sum_j (d_j - \overline{d})^2 = \frac{(b - 1)s_d^2}{2}$ con $b - 1$ gradi di libertà. Allora $F = \frac{b\overline{d}^2/2}{s_d^2/2} = \frac{b\overline{d}^2}{s_d^2}$.
:::

::: lean prop:anova-paired-as-block
:::

::: example ex:anova-sleep-blocks (Dati sul sonno di Student)
I dieci pazienti dell'@ex:desc-sleep-pairs hanno preso tutti due farmaci. Ogni paziente è un blocco di due.

| fonte | SS | df | MS | F | p |
|---|---|---|---|---|---|
| farmaci | 12.48 | 1 | 12.48 | 16.50 | 0.003 |
| pazienti | 58.08 | 9 | 6.45 | 8.53 | |
| errore | 6.81 | 9 | 0.76 | | |
| totale | 77.37 | 19 | | | |

$F = 16.50 = 4.062^2$, il quadrato del $t$ per dati accoppiati. Un'analisi a una via che ignora i pazienti ha la somma dei quadrati entro i gruppi $58.08 + 6.81 = 64.89$ con 18 gradi di libertà, e dà $F = 3.46$ con $p = 0.079$. I pazienti differiscono molto più dei farmaci, e i blocchi eliminano quella variazione (@fig:anova-blocks).
:::

::: figure fig:anova-blocks {fig=p2-anova-blocks width=0.9}
Dati sul sonno di Student. Nel primo riquadro: le ore di sonno in più con i due farmaci come due gruppi; i gruppi si sovrappongono. Nel secondo riquadro: i due valori di ogni paziente uniti da una linea; nove delle dieci linee salgono e una è piatta.
:::

## I tre principi di Fisher

Fisher progettò le prove in campo a Rothamsted attorno a tre principi [@fisher1935; @krishnan1997]. La **replicazione** mette ogni trattamento su più unità, così che $\sigma^2$ possa essere stimata. La **randomizzazione** assegna i trattamenti alle unità per sorte, così che nessuna causa nascosta segua un trattamento e il modello di errori indipendenti sia una descrizione corretta. Il **controllo locale**, cioè l'uso dei blocchi, raggruppa unità simili, così che le loro differenze non finiscano nell'errore. Un disegno a blocchi randomizzati usa tutti e tre.

## Due fonti di variazione

Un campo può variare in due direzioni, da nord a sud e da est a ovest. Un **quadrato latino** le controlla tutte e due. Con $k$ trattamenti, il campo è diviso in $k$ righe e $k$ colonne, e ogni trattamento appare una volta in ogni riga e una volta in ogni colonna. Per i quattro fertilizzanti di Lan un quadrato è

| | col. 1 | col. 2 | col. 3 | col. 4 |
|---|---|---|---|---|
| riga 1 | A | B | C | D |
| riga 2 | B | C | D | A |
| riga 3 | C | D | A | B |
| riga 4 | D | A | B | C |

e la randomizzazione sceglie un quadrato a caso tra tutti i quadrati latini di ordine 4, poi assegna le lettere ai fertilizzanti in modo casuale. Il modello aggiunge un effetto riga e un effetto colonna all'effetto trattamento, senza interazioni. La tabella ha le righe trattamenti, righe, colonne ed errore, con $k - 1$, $k - 1$, $k - 1$ e $(k - 1)(k - 2)$ gradi di libertà. Per $k = 4$ i 15 gradi di libertà del totale si dividono come $3 + 3 + 3 + 6$. Ognuna delle tre somme dei quadrati è calcolata dalle proprie medie, come nell'@alg:anova-two-way, poiché il disegno è bilanciato per ogni coppia di fattori.

::: check chk:anova-blocks
1. Un disegno ha $k = 3$ trattamenti in $b = 6$ blocchi. Dai i gradi di libertà per trattamenti, blocchi ed errore.
2. Per i dati sul sonno, calcola $\frac{b\overline{d}^2}{s_d^2}$ con $b = 10$, $\overline{d} = 1.58$ e $s_d^2 = 1.513$.
3. Quando un disegno a blocchi può perdere potenza rispetto a un disegno a una via della stessa dimensione?
:::
