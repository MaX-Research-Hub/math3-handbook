---
title: Statistiche d'ordine e quantili
source: content/P2-statistics/01-descriptive-statistics/03-desc-order.md
source_hash: "bcbcd2ba"
translator: agent
reviewed_by: ""
---

La mediana, la media troncata, i quartili e la MAD partono tutti dai dati ordinati. In questa sezione ordiniamo il campione stesso, determiniamo la legge di ogni valore ordinato e definiamo i quantili campionari che usano il diagramma a scatola e i grafici quantile-quantile.

## Il campione ordinato

::: definition def:desc-order-statistics (Statistiche d'ordine)
Siano $X_1, \ldots, X_n$ un campione. Per ogni esito $\omega$, ordina in modo crescente i numeri $X_1(\omega), \ldots, X_n(\omega)$, mantenendo i valori ripetuti, e sia $X_{(k)}(\omega)$ il $k$-esimo di essi. Le variabili aleatorie $X_{(1)} \le X_{(2)} \le \cdots \le X_{(n)}$ sono le **statistiche d'ordine** del campione.
:::

::: lean def:desc-order-statistics
:::

La prima è il minimo e l'ultima è il massimo: $X_{(1)} = \min_i X_i$ e $X_{(n)} = \max_i X_i$. Ciascun $X_{(k)}$ è una variabile aleatoria, perché l'evento $\{X_{(k)} \le x\}$ è «almeno $k$ degli $X_i$ sono al più $x$», un'unione finita di intersezioni degli eventi $\{X_i \le x\}$ e dei loro complementari. La stessa descrizione dà la legge di $X_{(k)}$.

::: proposition prop:desc-order-statistic-cdf (La legge di una statistica d'ordine)
Siano $X_1, \ldots, X_n$ un campione i.i.d. da $F$, con $1 \le k \le n$. Per ogni reale $x$,
$$ \mathbb{P}(X_{(k)} \le x) = \sum_{j = k}^{n} \binom{n}{j} F(x)^j \bigl(1 - F(x)\bigr)^{n - j} . $$
In particolare il massimo ha funzione di ripartizione $F(x)^n$ e il minimo ha funzione di ripartizione $1 - (1 - F(x))^n$.
:::

::: proof
Fissa $x$ e sia $N(x) = \sum_{i=1}^n \mathbf{1}\{X_i \le x\}$ il numero di valori campionari al più $x$. Gli indicatori sono indipendenti, per la @def:independent-random-variables, e ognuno vale 1 con probabilità $F(x)$. Quindi $N(x)$ ha la [[binomial-distribution|legge binomiale]] con parametri $n$ e $F(x)$. Il $k$-esimo valore più piccolo è al più $x$ esattamente quando almeno $k$ valori sono al più $x$. Quindi $\mathbb{P}(X_{(k)} \le x) = \mathbb{P}(N(x) \ge k)$, che è la somma indicata. Per $k = n$ la somma ha un solo termine, $F(x)^n$. Per $k = 1$ è $1 - \mathbb{P}(N(x) = 0) = 1 - (1 - F(x))^n$.
:::

::: lean prop:desc-order-statistic-cdf
:::

Se $F$ ha una densità $f$, la somma è derivabile rispetto a $x$. I termini si cancellano a catena, come in un esercizio del Capitolo 6 di P1, e la densità di $X_{(k)}$ è
$$ f_{(k)}(x) = n \binom{n - 1}{k - 1} F(x)^{k - 1} \bigl(1 - F(x)\bigr)^{n - k} f(x) . $$
La formula si legge direttamente. Uno dei $n$ valori cade vicino a $x$, il che dà il fattore $n f(x)$. Degli altri $n - 1$ valori, $k - 1$ cadono sotto $x$ e $n - k$ sopra. Per la legge uniforme su $(0, 1)$, $F(x) = x$ e $U_{(k)}$ ha la legge beta $\operatorname{Beta}(k, n + 1 - k)$, con media $\frac{k}{n + 1}$. La @fig:desc-order-stats mostra queste densità per $n = 10$.

::: figure fig:desc-order-stats {fig=p2-desc-order-stats width=1}
Le densità delle statistiche d'ordine $U_{(1)}, U_{(3)}, U_{(5)}, U_{(8)}$ e $U_{(10)}$ di 10 valori uniformi indipendenti su $(0, 1)$. La densità di $U_{(k)}$ è quella di $\operatorname{Beta}(k, 11 - k)$, con la sua media $\frac{k}{11}$ segnata sull'asse. Gli estremi si accumulano vicino agli estremi dell'intervallo.
:::

Il caso uniforme dà tutti i casi continui. Se $F$ è continua, allora $F(X_1), \ldots, F(X_n)$ sono indipendenti e uniformi su $(0, 1)$. Questo è la parte 2 della trasformazione inversa di P1, il @thm:inverse-transform. L'applicazione $F$ non decresce, quindi conserva l'ordine, e $F(X_{(k)})$ ha la legge di $U_{(k)}$. Quindi in media $X_{(k)}$ si colloca nel punto in cui $F$ vale $\frac{k}{n + 1}$. La Sezione 7 usa questo fatto per rappresentare graficamente i dati ordinati rispetto ai quantili di un modello.

::: example ex:desc-median-of-five (La mediana di cinque valori)
Siano $X_1, \ldots, X_5$ i.i.d. da una $F$ continua con mediana $m$, quindi con $F(m) = \frac12$. Qui $N(m)$ è binomiale con $n = 5$ e $p = \frac12$. La mediana campionaria $X_{(3)}$ sta sopra $m$ quando $N(m) \le 2$, evento che ha probabilità $\frac{1 + 5 + 10}{32} = \frac12$. La vera mediana cade fuori da $[X_{(1)}, X_{(5)}]$ quando $N(m) = 0$ oppure $N(m) = 5$, con probabilità $\frac{2}{32}$. Quindi $[X_{(1)}, X_{(5)}]$ contiene $m$ con probabilità $\frac{15}{16}$, qualunque sia $F$. Il Capitolo 8 costruisce intervalli per la mediana in questo modo.
:::

## Quantili campionari

Un quantile di $F$ di ordine $p$ è un punto sotto il quale si trova la quota $p$ della legge. La funzione quantile di P1 sceglie il più piccolo di questi punti, $F^{-1}(p) = \inf\{x : F(x) \ge p\}$. La stessa regola, applicata ai dati, dà la prima convenzione per un quantile dei dati.

::: definition def:desc-sample-quantile (Quantile campionario)
Sia $0 < p \le 1$. Il **quantile campionario** di ordine $p$ è $X_{(k)}$ con $k = \lceil np \rceil$: il più piccolo valore campionario tale che almeno la quota $p$ del campione sia al più uguale a esso.
:::

::: lean def:desc-sample-quantile
:::

I programmi di statistica usano altre convenzioni, che interpolano tra le statistiche d'ordine. Rob Hyndman e Yanan Fan ne hanno contate nove in uso [@hyndman1996]. Una comune assegna a $x_{(k)}$ l'ordine $\frac{k - 1}{n - 1}$ e unisce questi punti con segmenti rettilinei:

```go file=examples/P2/describe/describe.go region=linear
h := float64(n-1) * p // the place, counted from 0
k := int(math.Floor(h))
if k >= n-1 {
    return sorted[n-1]
}
return sorted[k] + (h-float64(k))*(sorted[k+1]-sorted[k])
```

La regola scolastica di S13, la mediana di ogni metà, è una terza convenzione per i quartili. La @fig:desc-quantile-conventions confronta le prime due su un campione piccolo, e la tabella confronta tutte e tre sui valori $1, 2, \ldots, 100$.

| | ordine $0.25$ | ordine $0.5$ | ordine $0.75$ |
| --- | --- | --- | --- |
| $X_{(\lceil np \rceil)}$ | 25 | 50 | 75 |
| lineare | 25.75 | 50.5 | 75.25 |
| scolastica (metà) | 25.5 | 50.5 | 75.5 |

::: figure fig:desc-quantile-conventions {fig=p2-desc-quantile-conventions width=1}
Due funzioni quantile campionarie dei dati 1, 2, 4, 7, 11. La funzione a gradini è $p \mapsto x_{(\lceil 5p \rceil)}$, continua a sinistra, con un salto a ogni multiplo di $\frac15$. La spezzata unisce i punti $(\frac{k-1}{4}, x_{(k)})$. Per $p = \frac12$ tutte e due danno 4; per $p = 0.3$ la funzione a gradini dà 2 e la spezzata dà 2.4.
:::

::: pitfall pit:desc-quantile-convention (Due programmi, due quartili)
Per i dati sul sonno, la regola scolastica dà $Q_1 = 1.0$ e $Q_3 = 1.8$. La regola lineare del pacchetto dà 1.05 e 1.7, mentre $\lceil np \rceil$ dà 1.0 e 1.8. Prima di confrontare quartili provenienti da due fonti, verifica che usino la stessa convenzione.
:::

## Il diagramma a scatola

La sintesi a cinque numeri di S13 elenca $x_{(1)}$, $Q_1$, la mediana, $Q_3$ e $x_{(n)}$. John Tukey lo disegnò come diagramma a scatola [@tukey1977]. La scatola va da $Q_1$ a $Q_3$ e una linea al suo interno segna la mediana. Le barriere distano $1.5 (Q_3 - Q_1)$ sotto $Q_1$ e sopra $Q_3$. I baffi raggiungono i valori più estremi entro le barriere, e ogni valore esterno a esse è disegnato come un punto.

Per i dati sul sonno la scatola va da 1.0 a 1.8, e le barriere sono a $1.0 - 1.2 = -0.2$ e $1.8 + 1.2 = 3.0$. Il valore 4.6 è esterno, quindi il diagramma a scatola della @fig:desc-opening lo disegna come un punto.

::: check chk:desc-order
1. Siano $X_1, X_2, X_3$ i.i.d. e uniformi su $(0, 1)$. Calcola $\mathbb{P}(X_{(3)} \le \frac12)$ e $\mathbb{P}(X_{(2)} \le \frac12)$.
2. Calcola i quantili campionari di ordine $0.2$ e $0.9$ dei dati 5, 1, 4, 2, 3 per definizione e con la regola lineare.
3. Calcola la sintesi a cinque numeri e le barriere dei dati 2, 3, 3, 4, 5, 6, 30. Quali valori cadono fuori dalle barriere?
:::
