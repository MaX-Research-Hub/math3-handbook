---
title: Somme dei quadrati e test F
source: content/P2-statistics/11-analysis-of-variance/02-anova-sums-of-squares.md
source_hash: "84913801"
translator: agent
reviewed_by: ""
---

La deviazione di una risposta dalla media generale ha due parti: la deviazione della media del suo gruppo dalla media generale, e la deviazione della risposta dalla media del suo gruppo. La @fig:anova-opening mostra le due parti per un appezzamento. Elevando al quadrato e sommando su tutte le unità si ottengono tre somme dei quadrati, e la prima è esattamente la somma delle altre due.

## La decomposizione

::: definition def:anova-sums-of-squares (Somme dei quadrati)
Per i dati di uno schema a una via, le somme dei quadrati totale, tra i gruppi ed entro i gruppi sono
$$ \operatorname{SST} = \sum_{i,j} (Y_{ij} - \overline{Y}_{\cdot\cdot})^2 , \qquad \operatorname{SSB} = \sum_i n_i (\overline{Y}_{i\cdot} - \overline{Y}_{\cdot\cdot})^2 , \qquad \operatorname{SSW} = \sum_{i,j} (Y_{ij} - \overline{Y}_{i\cdot})^2 . $$
:::

::: lean def:anova-sums-of-squares
:::

$\operatorname{SSB}$ è la **somma dei quadrati tra i gruppi**: è grande quando le medie dei gruppi sono lontane tra loro. $\operatorname{SSW}$ è la **somma dei quadrati entro i gruppi**: misura la variabilità interna ai gruppi, e $\frac{\operatorname{SSW}}{N - k}$ combina le $k$ varianze campionarie, con pesi $n_i - 1$.

::: theorem thm:anova-decomposition (La decomposizione delle somme dei quadrati)
Per qualsiasi valore dei numeri $y_{ij}$, $\operatorname{SST} = \operatorname{SSB} + \operatorname{SSW}$.
:::

::: proof
Scrivi $y_{ij} - \overline{y}_{\cdot\cdot} = (\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}) + (y_{ij} - \overline{y}_{i\cdot})$ ed eleva al quadrato:
$$ \operatorname{SST} = \sum_{i,j}(\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot})^2 + \sum_{i,j}(y_{ij} - \overline{y}_{i\cdot})^2 + 2\sum_i (\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}) \sum_j (y_{ij} - \overline{y}_{i\cdot}) . $$
La prima somma è $\operatorname{SSB}$, perché il suo termine non dipende da $j$. La seconda è $\operatorname{SSW}$. Nell'ultimo termine la somma interna vale $n_i\overline{y}_{i\cdot} - n_i\overline{y}_{i\cdot} = 0$ per ogni $i$.
:::

::: lean thm:anova-decomposition
:::

La @fig:anova-decomposition mostra la suddivisione per ognuno dei venti appezzamenti di Lan. I quadrati delle parti inferiori danno $\operatorname{SSB} = 85$, e i quadrati delle parti superiori danno $\operatorname{SSW} = 48$.

::: figure fig:anova-decomposition {fig=p2-anova-decomposition width=1}
La deviazione $y_{ij} - \overline{y}_{\cdot\cdot}$ di ognuno dei venti appezzamenti di Lan, disegnata come una barra a partire dalla media generale. La barra si divide in una parte $\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}$ tra i gruppi (da 0 al pallino) e una parte $y_{ij} - \overline{y}_{i\cdot}$ entro il gruppo (dal pallino alla fine della barra). La prima parte è la stessa per i cinque appezzamenti di un gruppo.
:::

L'identità ha un significato geometrico. Metti le $N$ risposte in un vettore $\mathbf{y}$ di $\mathbb{R}^N$. Sia $\mathbf{m}$ il vettore che ripete ogni media di gruppo $\overline{y}_{i\cdot}$ nelle posizioni del gruppo $i$, e $\overline{y}_{\cdot\cdot}\mathbf{1}$ il vettore della media generale. Allora $\mathbf{y} - \overline{y}_{\cdot\cdot}\mathbf{1} = (\mathbf{m} - \overline{y}_{\cdot\cdot}\mathbf{1}) + (\mathbf{y} - \mathbf{m})$, le due parti sono ortogonali, e il teorema è il teorema di Pitagora (@fig:anova-geometry).

::: figure fig:anova-geometry {fig=p2-anova-geometry width=0.7}
Il vettore dei dati centrati $\mathbf{y} - \overline{y}_{\cdot\cdot}\mathbf{1}$, la sua proiezione $\mathbf{m} - \overline{y}_{\cdot\cdot}\mathbf{1}$ sullo spazio dei trattamenti, disegnato come un piano, e il residuo $\mathbf{y} - \mathbf{m}$, perpendicolare al piano. Le lunghezze al quadrato sono $\operatorname{SST}$, $\operatorname{SSB}$ e $\operatorname{SSW}$.
:::

## La tabella ANOVA e il test F

::: definition def:anova-mean-square (Quadrati medi e statistica F)
Il **quadrato medio** tra i gruppi è $\operatorname{MSB} = \frac{\operatorname{SSB}}{k - 1}$, e il quadrato medio entro i gruppi è $\operatorname{MSW} = \frac{\operatorname{SSW}}{N - k}$. La statistica $F$ è $F = \frac{\operatorname{MSB}}{\operatorname{MSW}}$.
:::

::: lean def:anova-mean-square
:::

Ogni quadrato medio è una somma dei quadrati divisa per i suoi gradi di libertà. Ci sono $k$ medie di gruppo, legate tra loro da una relazione lineare con la media generale, quindi $\operatorname{SSB}$ ha $k - 1$ gradi di libertà. Le $n_i$ deviazioni di ogni gruppo hanno somma 0, quindi $\operatorname{SSW}$ ha $\sum_i (n_i - 1) = N - k$ gradi di libertà. Anche i gradi di libertà si sommano, come le somme dei quadrati: $(k - 1) + (N - k) = N - 1$. La **tabella ANOVA** elenca, per ogni fonte di variazione, la somma dei quadrati, i gradi di libertà, il quadrato medio e la statistica $F$.

::: theorem thm:anova-f-null (La legge della statistica F)
Supponi il modello della @def:anova-one-way-model, con $1 < k < N$. Allora

1. $\frac{\operatorname{SSW}}{\sigma^2} \sim \chi^2(N - k)$, e $\operatorname{SSW}$ è indipendente dalle medie di gruppo $\overline{Y}_{1\cdot}, \ldots, \overline{Y}_{k\cdot}$;
2. sotto $H_0$, $\frac{\operatorname{SSB}}{\sigma^2} \sim \chi^2(k - 1)$ e $F \sim F(k - 1, N - k)$.
:::

::: proof
Sia $\mathbf{Y}$ il vettore delle risposte, $\boldsymbol{\mu}$ la sua media e $\mathbf{Z} = \frac{1}{\sigma}(\mathbf{Y} - \boldsymbol{\mu})$, un vettore normale standard di $\mathbb{R}^N$. Sia $V_T$ lo spazio dei trattamenti, generato dagli indicatori dei $k$ gruppi, di dimensione $k$. Sia $V_0$ la retta di $\mathbf{1}$, che sta in $V_T$. Siano $P_T$ e $P_0$ le matrici di proiezione su $V_T$ e $V_0$.

La proiezione di $\mathbf{y}$ su $V_T$ è il vettore $\mathbf{m}$ delle medie di gruppo, perché $\mathbf{y} - \mathbf{m}$ è ortogonale a ogni indicatore: le sue componenti hanno somma 0 in ogni gruppo. Allo stesso modo $P_0\mathbf{y} = \overline{y}_{\cdot\cdot}\mathbf{1}$. Quindi $\operatorname{SSW} = \lVert (I - P_T)\mathbf{Y} \rVert^2$ e $\operatorname{SSB} = \lVert (P_T - P_0)\mathbf{Y} \rVert^2$. La matrice $P_T - P_0$ è la proiezione su $L = V_T \cap V_0^\perp$, di dimensione $k - 1$.

1. La media $\boldsymbol{\mu}$ sta in $V_T$, quindi $(I - P_T)\mathbf{Y} = \sigma(I - P_T)\mathbf{Z}$. Per il @thm:sdist-projection-chi-squared con $P = P_T$, $\frac{\operatorname{SSW}}{\sigma^2} = \lVert (I - P_T)\mathbf{Z} \rVert^2 \sim \chi^2(N - k)$, ed è indipendente da $P_T\mathbf{Z}$. Le medie di gruppo sono le componenti di $P_T\mathbf{Y} = \boldsymbol{\mu} + \sigma P_T\mathbf{Z}$.
2. Sotto $H_0$, $\boldsymbol{\mu} = \mu\mathbf{1}$ sta in $V_0$, quindi $(P_T - P_0)\mathbf{Y} = \sigma(P_T - P_0)\mathbf{Z}$. Lo stesso teorema con la proiezione su $L$ dà $\frac{\operatorname{SSB}}{\sigma^2} \sim \chi^2(k - 1)$. È una funzione delle medie di gruppo, quindi è indipendente da $\operatorname{SSW}$ per la parte 1. Allora $F = \frac{(\operatorname{SSB}/\sigma^2)/(k - 1)}{(\operatorname{SSW}/\sigma^2)/(N - k)}$ è il rapporto della @def:sdist-f, e $\sigma$ si semplifica.
:::

::: lean thm:anova-f-null
:::

Il **test F** rifiuta $H_0$ al livello $\alpha$ quando $F > F_{k-1,N-k,\alpha}$, e il suo valore p è $\mathbb{P}(F' \ge F)$ con $F' \sim F(k - 1, N - k)$. Il test è unilaterale: le differenze tra le medie rendono $\operatorname{SSB}$ grande, e niente lo rende piccolo. La @fig:anova-f-null confronta valori simulati di $F$ con la densità.

::: figure fig:anova-f-null {fig=p2-anova-f-null width=0.8}
Un istogramma di 20000 valori di $F$ per quattro gruppi di 5 valori normali con medie uguali, simulati con un seme fisso, e la densità di $F(3, 16)$. La coda ombreggiata oltre $F_{3,16,0.05} = 3.239$ contiene il 5.0% dei valori simulati.
:::

::: example ex:anova-lan-table (La tabella ANOVA di Lan)
Per i dati di Lan, $\operatorname{SSB} = 5\big((-2.5)^2 + 1.5^2 + (-1.5)^2 + 2.5^2\big) = 85$. I quattro gruppi hanno somme dei quadrati delle deviazioni pari a 10, 10, 10 e 18, quindi $\operatorname{SSW} = 48$ e $\operatorname{SST} = 133$.

| Fonte | SS | df | MS | $F$ |
| --- | --- | --- | --- | --- |
| Tra i gruppi | 85 | 3 | 28.33 | 9.44 |
| Entro i gruppi | 48 | 16 | 3.00 | |
| Totale | 133 | 19 | | |

$F = 9.44$ è ben sopra $F_{3,16,0.05} = 3.239$, e il valore p è 0.0008. I fertilizzanti differiscono. La stima di $\sigma$ è $s = \sqrt{\operatorname{MSW}} = 1.73$ kg.
:::

La tabella è il risultato di un algoritmo breve. Due passate sui dati sono più sicure della formula $\operatorname{SST} = \sum y_{ij}^2 - N\overline{y}_{\cdot\cdot}^2$, che perde cifre quando la media è grande rispetto alla dispersione.

::: example ex:anova-cancellation (Cifre perse)
Aggiungi $10^8$ a ognuno dei venti valori di Lan, come se un contatore li avesse registrati partendo da un valore iniziale grande. Le deviazioni non cambiano, quindi $\operatorname{SST} = 133$. In doppia precisione, aggiungendo i valori in ordine, la formula $\sum y_{ij}^2 - N\overline{y}_{\cdot\cdot}^2$ dà 128. La somma dei quadrati è vicina a $2 \cdot 10^{17}$, dove due numeri in doppia precisione vicini distano 32. Con $10^9$ al posto di $10^8$ dà 0. Le due passate danno 133 in tutti e due i casi, perché elevano al quadrato le deviazioni, che sono piccole.
:::

::: algorithm alg:anova-one-way (Analisi della varianza a una via)
In ingresso: gruppi $y_{i1}, \ldots, y_{in_i}$ per $i = 1, \ldots, k$, e un livello $\alpha$.

1. Calcola $N$, le medie di gruppo $\overline{y}_{i\cdot}$ e la media generale $\overline{y}_{\cdot\cdot}$.
2. In una seconda passata, aggiungi $n_i(\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot})^2$ a $\operatorname{SSB}$ e ogni $(y_{ij} - \overline{y}_{i\cdot})^2$ a $\operatorname{SSW}$.
3. Calcola $\operatorname{MSB}$, $\operatorname{MSW}$ e $F$.
4. Restituisci la tabella e il valore p $\mathbb{P}(F' \ge F)$, con la funzione di ripartizione di $F$ dall'@alg:sdist-incomplete-beta.
:::

```go file=examples/P2/anova/anova.go region=oneway
// OneWay returns the one-way ANOVA table of k groups, which may differ in
// size: the rows "between", "within" and "total".
func OneWay(groups [][]float64) Table {
    k, n, sum := len(groups), 0, 0.0
    for _, g := range groups {
        n += len(g)
        for _, v := range g {
            sum += v
        }
    }
    grand := sum / float64(n)
    ssb, ssw, sst := 0.0, 0.0, 0.0
    for _, g := range groups {
        m := mean(g)
        ssb += float64(len(g)) * (m - grand) * (m - grand)
        for _, v := range g {
            ssw += (v - m) * (v - m)
            sst += (v - grand) * (v - grand)
        }
    }
    t := Table{{Source: "between", SS: ssb, DF: k - 1}, {Source: "within", SS: ssw, DF: n - k}}
    return finish(t, sst, n-1)
}
```

## Due gruppi

Con due gruppi, l'analisi della varianza coincide con il test $t$ per due campioni.

::: proposition prop:anova-f-two-groups (F è t al quadrato)
Per $k = 2$, $F = T^2$, dove $T$ è la statistica $t$ per due campioni con varianza combinata della @prop:hyt-two-sample. Il test $F$ e il test $t$ bilaterale danno lo stesso valore p.
:::

::: proof
Con $k = 2$, $\overline{y}_{\cdot\cdot} = \frac{n_1\overline{y}_{1\cdot} + n_2\overline{y}_{2\cdot}}{n_1 + n_2}$, quindi $\overline{y}_{1\cdot} - \overline{y}_{\cdot\cdot} = \frac{n_2}{N}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})$ e $\overline{y}_{2\cdot} - \overline{y}_{\cdot\cdot} = -\frac{n_1}{N}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})$. Allora
$$ \operatorname{SSB} = \frac{n_1n_2^2 + n_2n_1^2}{N^2}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2 = \frac{(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2}{\frac{1}{n_1} + \frac{1}{n_2}} . $$
$\operatorname{MSB} = \operatorname{SSB}$, e $\operatorname{MSW}$ è la varianza combinata $s_p^2$ con $N - 2$ gradi di libertà. Quindi $F = \frac{(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2}{s_p^2(1/n_1 + 1/n_2)} = T^2$. Se $T \sim t(N - 2)$, allora $T^2 \sim F(1, N - 2)$, e $\mathbb{P}(T^2 \ge t^2) = \mathbb{P}(|T| \ge |t|)$.
:::

::: lean prop:anova-f-two-groups
:::

::: check chk:anova-sums-of-squares
1. Tre gruppi di 4 unità hanno medie 5, 7 e 9 e varianze campionarie 2, 3 e 1. Calcola $\operatorname{SSB}$, $\operatorname{SSW}$ e $F$.
2. Uno studio ha $k = 4$ gruppi e $N = 30$ unità. Calcola i gradi di libertà delle tre righe della sua tabella ANOVA.
3. Perché il test $F$ rifiuta solo per valori grandi di $F$?
:::
