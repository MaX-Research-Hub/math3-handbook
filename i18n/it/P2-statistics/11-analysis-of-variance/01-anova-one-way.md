---
title: Confronto di più medie
source: content/P2-statistics/11-analysis-of-variance/01-anova-one-way.md
source_hash: "6bf40da8"
translator: agent
reviewed_by: ""
---

La domanda di Lan è una delle tante simili. Un medico confronta tre trattamenti, un ingegnere confronta quattro leghe, un insegnante confronta cinque modi di insegnare le frazioni. In ogni caso $k$ gruppi di unità ricevono $k$ trattamenti, e vogliamo sapere se i trattamenti cambiano la risposta media. S22 ha incontrato esperimenti di questo tipo, e il motivo per cui si assegnano i trattamenti in modo casuale.

## Il modello

Scrivi $Y_{ij}$ per la risposta dell'unità $j$ nel gruppo $i$, con $i = 1, \ldots, k$ e $j = 1, \ldots, n_i$. Il numero totale di unità è $N = n_1 + \cdots + n_k$.

::: definition def:anova-one-way-model (Modello a una via)
Il modello di **analisi della varianza a una via** è
$$ Y_{ij} = \mu + \alpha_i + \varepsilon_{ij} , \qquad i = 1, \ldots, k , \quad j = 1, \ldots, n_i , $$ {#eq:anova-one-way}
dove gli errori $\varepsilon_{ij}$ sono indipendenti $\mathcal{N}(0, \sigma^2)$, e i parametri soddisfano la condizione aggiuntiva $\sum_i n_i\alpha_i = 0$. Il numero $\alpha_i$ è l'**effetto del trattamento** del gruppo $i$, e $\mu_i = \mu + \alpha_i$ è la media del gruppo $i$.
:::

::: lean def:anova-one-way-model
:::

Le medie dei gruppi $\mu_1, \ldots, \mu_k$ sono $k$ numeri liberi. Il modello le esprime con $k + 1$ parametri, quindi serve una condizione per fissare $\mu$ e gli $\alpha_i$. Con la condizione aggiuntiva, $\mu = \frac1N\sum_i n_i\mu_i$ è la media pesata delle medie dei gruppi, e $\alpha_i = \mu_i - \mu$. Il modello suppone che i gruppi differiscano solo nelle loro medie: la varianza $\sigma^2$ è la stessa in tutti i gruppi. La @sec:anova-assumptions verifica questa ipotesi.

La domanda di Lan è l'ipotesi nulla
$$ H_0 : \alpha_1 = \cdots = \alpha_k = 0 , $$
cioè $\mu_1 = \cdots = \mu_k$. L'alternativa è che almeno due medie siano diverse.

## Le stime

Scrivi $\overline{Y}_{i\cdot} = \frac{1}{n_i}\sum_j Y_{ij}$ per la media del gruppo $i$ e $\overline{Y}_{\cdot\cdot} = \frac1N\sum_{i,j} Y_{ij}$ per la media generale. Il punto sta al posto dell'indice su cui si fa la media. La somma $\sum_{i,j}(Y_{ij} - \mu_i)^2$ si spezza in $k$ somme, una per ogni gruppo, e la somma relativa al gruppo $i$ è minima quando $\mu_i = \overline{Y}_{i\cdot}$. Quindi le stime dei minimi quadrati sono
$$ \hat\mu_i = \overline{Y}_{i\cdot} , \qquad \hat\mu = \overline{Y}_{\cdot\cdot} , \qquad \hat\alpha_i = \overline{Y}_{i\cdot} - \overline{Y}_{\cdot\cdot} . $$
Soddisfano la condizione aggiuntiva, poiché $\sum_i n_i\overline{Y}_{i\cdot} = N\overline{Y}_{\cdot\cdot}$. Ogni $\hat\mu_i$ è non distorto, con varianza $\frac{\sigma^2}{n_i}$.

::: example ex:anova-lan-estimates (Stime di Lan)
I raccolti di Lan in kg sono A: 20, 22, 19, 23, 21; B: 24, 26, 23, 25, 27; C: 22, 20, 24, 21, 23; D: 27, 24, 29, 26, 24. Le medie dei gruppi sono 21, 25, 22 e 26, e la media generale è 23.5. Gli effetti stimati sono $\hat\alpha = (-2.5, 1.5, -1.5, 2.5)$, la cui somma è 0.
:::

::: example ex:anova-unequal-groups (Gruppi di dimensioni diverse)
Un insegnante prova tre metodi su classi di 4, 8 e 12 alunni, con punteggi medi 60, 66 e 72. La media generale è $\frac{4 \cdot 60 + 8 \cdot 66 + 12 \cdot 72}{24} = 68$, non la media semplice 66 delle tre medie di gruppo. Gli effetti sono $\hat\alpha = (-8, -2, 4)$, e $4 \cdot (-8) + 8 \cdot (-2) + 12 \cdot 4 = 0$. La stima di $\mu_1$ è la meno precisa, con varianza $\frac{\sigma^2}{4}$, tre volte quella di $\hat\mu_3$.
:::

Altri libri usano la condizione $\sum_i \alpha_i = 0$, che rende $\mu$ la media semplice dei $\mu_i$. Per l'insegnante dà $\mu = 66$ e gli effetti $(-6, 0, 6)$. Le due condizioni danno le stesse medie di gruppo $\mu_i$, e il test di $H_0$ qui sotto dipende solo da queste. Per gruppi di dimensioni uguali le due condizioni coincidono.

## Perché non molti test t

Lan potrebbe confrontare i gruppi a coppie con il test $t$ per due campioni della @prop:hyt-two-sample. Con $k = 4$ ci sono $\binom42 = 6$ coppie. Ogni test ha livello 0.05, ma la probabilità che almeno uno dei sei rifiuti è maggiore. Questa probabilità è il [[family-wise-error-rate|tasso di errore complessivo]] della @def:hyt-fwer.

::: pitfall pit:anova-many-t-tests (Molti test t trovano differenze che non esistono)
Abbiamo simulato 20000 insiemi di dati con quattro gruppi di 5 unità con medie uguali, e abbiamo eseguito i sei test $t$ al livello 0.05 su ognuno. Almeno un test ha rifiutato nel 20.5% degli insiemi di dati. Con dieci gruppi e 45 coppie, il tasso è salito al 63%. Più gruppi ci sono, più è probabile trovare una «differenza».
:::

I sei test sono dipendenti, poiché ogni media di gruppo entra in tre di essi, quindi il tasso è minore di $1 - 0.95^6 = 0.26$. È comunque quattro volte il livello di ogni test. L'analisi della varianza pone una sola domanda su tutti i dati, con un test di livello esatto $\alpha$. Quando rifiuta, la @sec:anova-contrasts indica quali medie differiscono, con un controllo del tasso di errore complessivo.

::: check chk:anova-one-way
1. Uno studio ha 3 gruppi con 4, 6 e 10 unità. Trova $N$ e il numero di parametri $\mu_1, \mu_2, \mu_3, \sigma^2$ del modello.
2. Le medie dei gruppi sono 10, 12 e 15. Trova $\hat\mu$ e gli $\hat\alpha_i$ con la condizione $\sum_i n_i\alpha_i = 0$.
3. Perché serve la condizione aggiuntiva?
:::
