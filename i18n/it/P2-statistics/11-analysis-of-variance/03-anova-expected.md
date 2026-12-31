---
title: "Quadrati medi attesi e potenza"
source: content/P2-statistics/11-analysis-of-variance/03-anova-expected.md
source_hash: "e19e3336"
translator: agent
reviewed_by: ""
---

Sotto $H_0$ i due quadrati medi stimano lo stesso $\sigma^2$, e $F$ è vicino a 1. Quando le medie differiscono, $\operatorname{MSB}$ cresce. Questa sezione calcola di quanto, e trasforma la risposta in potenza del test.

## Le medie dei quadrati medi

::: theorem thm:anova-expected-mean-squares (Quadrati medi attesi)
Supponi che $Y_{ij} = \mu + \alpha_i + \varepsilon_{ij}$ con $\sum_i n_i\alpha_i = 0$ ed errori non correlati di media 0 e varianza $\sigma^2$. Allora
$$ \mathbb{E}[\operatorname{MSW}] = \sigma^2 , \qquad \mathbb{E}[\operatorname{MSB}] = \sigma^2 + \frac{1}{k - 1}\sum_{i=1}^k n_i\alpha_i^2 . $$
:::

::: proof
Sia $P$ una matrice di proiezione di rango $r$ e $\mathbf{Y} = \boldsymbol{\mu} + \boldsymbol{\varepsilon}$ con $\mathbb{E}[\boldsymbol{\varepsilon}] = \mathbf{0}$ e covarianza $\sigma^2 I$. Poiché $P$ è simmetrica con $P^2 = P$,
$$ \mathbb{E}\lVert P\mathbf{Y} \rVert^2 = \lVert P\boldsymbol{\mu} \rVert^2 + 2\boldsymbol{\mu}^{\mathsf T}P\,\mathbb{E}[\boldsymbol{\varepsilon}] + \mathbb{E}[\boldsymbol{\varepsilon}^{\mathsf T}P\boldsymbol{\varepsilon}] = \lVert P\boldsymbol{\mu} \rVert^2 + \sigma^2 \operatorname{tr} P , $$
perché $\mathbb{E}[\boldsymbol{\varepsilon}^{\mathsf T}P\boldsymbol{\varepsilon}] = \sum_{a,b} P_{ab}\mathbb{E}[\varepsilon_a\varepsilon_b] = \sigma^2\sum_a P_{aa}$, e $\operatorname{tr} P = r$. Usa le proiezioni della dimostrazione del @thm:anova-f-null. Per $P = I - P_T$, $P\boldsymbol{\mu} = \mathbf{0}$ e $r = N - k$, quindi $\mathbb{E}[\operatorname{SSW}] = (N - k)\sigma^2$. Per $P = P_T - P_0$, $P\boldsymbol{\mu}$ ripete $\mu_i - \mu = \alpha_i$ nelle $n_i$ posizioni del gruppo $i$, perché $\mu$ è la media pesata dei $\mu_i$. Quindi $\lVert P\boldsymbol{\mu} \rVert^2 = \sum_i n_i\alpha_i^2$, $r = k - 1$, e la formula per $\operatorname{MSB}$ segue.
:::

::: lean thm:anova-expected-mean-squares
:::

Il teorema non richiede la normalità. Dice che $\operatorname{MSB}$ stima $\sigma^2$ più una misura della dispersione degli effetti, con pesi $n_i$. Ecco perché valori grandi di $F$ parlano contro $H_0$, ed è il motivo della regione di rifiuto unilaterale.

::: example ex:anova-ems (Un esperimento pianificato)
Kenji pianifica quattro gruppi di 10 piantine. Si aspetta gli effetti $(-1.5, -0.5, 0.5, 1.5)$ cm e $\sigma = 2.8$ cm. Allora $\mathbb{E}[\operatorname{MSB}] = 7.84 + \frac{10 \cdot 5}{3} = 24.5$, contro $\mathbb{E}[\operatorname{MSW}] = 7.84$. Il rapporto tra le medie è 3.1, vicino al punto al 5% $F_{3,36,0.05} = 2.866$, quindi il test spesso non si accorgerà degli effetti.
:::

## Effetti fissi e casuali

Nel modello finora gli effetti $\alpha_i$ sono numeri fissi: Lan ha scelto i suoi quattro fertilizzanti, e la domanda riguarda proprio questi quattro. A volte i gruppi sono un campione casuale di una grande popolazione di gruppi, come quattro lotti di semi tra i molti che un fornitore vende. Allora la domanda riguarda la popolazione dei lotti, non i quattro nei dati.

Il **modello a effetti casuali** prende $Y_{ij} = \mu + A_i + \varepsilon_{ij}$, con $A_1, \dots, A_k$ indipendenti $\mathcal{N}(0, \sigma_A^2)$ e indipendenti dagli errori. Per gruppi di dimensione uguale $n$, la media di gruppo $\overline{Y}_{i\cdot} = \mu + A_i + \overline{\varepsilon}_{i\cdot}$ ha varianza $\sigma_A^2 + \frac{\sigma^2}{n}$, e le $k$ medie di gruppo sono indipendenti. La varianza campionaria delle medie di gruppo ha questo valore atteso, e $\operatorname{MSB}$ è $n$ volte quella varianza campionaria. Quindi
$$ \mathbb{E}[\operatorname{MSB}] = \sigma^2 + n\sigma_A^2 , \qquad \mathbb{E}[\operatorname{MSW}] = \sigma^2 . $$
L'ipotesi nulla è ora $\sigma_A^2 = 0$, e sotto di essa il rapporto $F$ ha la stessa legge $F_{k-1,N-k}$ di prima. Il test non cambia; cambia il suo significato. La differenza $\operatorname{MSB} - \operatorname{MSW}$, divisa per $n$, è uno stimatore non distorto di $\sigma_A^2$. Può essere negativa, e questo è un indizio che $\sigma_A^2$ è piccola.

::: example ex:anova-seed-lots (Varianza tra lotti)
Supponi che i quattro gruppi di Lan provengano da quattro lotti di semi estratti a caso, con $\operatorname{MSB} = 28.33$ e $\operatorname{MSW} = 3$ come nell'@ex:anova-lan-table. La stima della varianza tra i lotti è $\frac{28.33 - 3}{5} = 5.07$. La parte della varianza di un appezzamento dovuta al lotto è $\frac{5.07}{5.07 + 3} = 0.63$. Fisher chiamò questa frazione *correlazione intraclasse*, poiché è la correlazione tra due appezzamenti dello stesso lotto.
:::

## Potenza

Sotto l'alternativa, $\frac{\operatorname{SSB}}{\sigma^2}$ non è più chi-quadrato. Segue una legge chi-quadrato non centrale, e $F$ ha una legge $F$ non centrale, con noncentralità $\lambda = \frac{1}{\sigma^2}\sum_i n_i\alpha_i^2$. Il Capitolo 12 sviluppa queste leggi. La [[power-function|potenza]] del test dipende dagli effetti solo attraverso $\lambda$. Per gruppi di dimensioni uguali $n$ è comodo scrivere $\lambda = nkf^2$, con l'**ampiezza dell'effetto**
$$ f = \frac{1}{\sigma}\sqrt{\frac1k\sum_i \alpha_i^2} . $$
La potenza è facile da stimare per simulazione: estrai molti insiemi di dati dall'alternativa e conta quante volte $F > F_{k-1,N-k,\alpha}$. La funzione `PowerSim` di `examples/P2/anova` fa questo, e la @fig:anova-power mostra il risultato.

::: figure fig:anova-power {fig=p2-anova-power width=0.8}
La potenza del test $F$ al livello 0.05 per $k = 4$ gruppi di $n = 5$, 10 e 20, in funzione dell'ampiezza dell'effetto $f$. Ogni punto viene da 4000 insiemi di dati simulati con effetti proporzionali a $(-3, -1, 1, 3)$. Per $f = 0$ la potenza coincide con il livello. Per $f = 0.4$ vale circa 0.22, 0.50 e 0.84.
:::

Gli effetti di Kenji sono $f = \frac{\sqrt{1.25}}{2.8} = 0.40$. Con 10 piantine per gruppo la potenza è soltanto di circa la metà. Con 20 sale a circa 0.84. Uno studio di potenza di questo genere va fatto prima dell'esperimento, quando la dimensione dei gruppi si può ancora modificare.

::: pitfall pit:anova-no-difference (Un valore p elevato non dimostra che le medie sono uguali)
Un test $F$ che non rifiuta dice che i dati sono compatibili con medie uguali. Non dice che le medie sono uguali. Con 5 unità per gruppo e $f = 0.4$, il test sbaglia tre volte su quattro. Dai un intervallo per le differenze (@sec:anova-contrasts), che mostra quanto possono essere grandi.
:::

::: check chk:anova-expected
1. Tre gruppi di 6 hanno effetti $(-2, 0, 2)$ e $\sigma = 3$. Trova $\mathbb{E}[\operatorname{MSB}]$ e $\mathbb{E}[\operatorname{MSW}]$.
2. Trova l'ampiezza dell'effetto $f$ della domanda 1.
3. Il @thm:anova-expected-mean-squares richiede errori normali? E il @thm:anova-f-null?
:::
