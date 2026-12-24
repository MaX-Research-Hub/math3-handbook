---
title: Esercizi
source: content/S20-sequences-and-series/10-infinite-sums/exercises.md
source_hash: "e54a1e5f"
translator: agent
reviewed_by: ""
---

::: exercise exr:inf-first-sums {level=1}
Scrivi le somme parziali $S_1, S_2, S_3, S_4$ di ciascuna serie. Indica quali sembrano avvicinarsi a un numero. (a) $\frac1{10} + \frac1{100} + \frac1{1000} + \dots$ (b) $1 + 2 + 3 + 4 + \dots$ (c) $1 - 2 + 3 - 4 + \dots$
:::

::: exercise exr:inf-tolerance {level=1}
Per la serie $\frac12 + \frac14 + \frac18 + \dots$, trova il più piccolo $N$ che funziona nella @def:inf-sum per le tolleranze $\varepsilon = 0.1$, $\varepsilon = 0.01$ e $\varepsilon = 0.0001$.
:::

::: exercise exr:inf-decimals {level=1}
Scrivi $0.555\dots$ e $0.1212\dots$ come serie. Usa il @thm:gsm-sum per le somme parziali, e scrivi ogni decimale come frazione.
:::

::: exercise exr:inf-use-rules {level=1}
Trova la somma di ciascuna serie con la @prop:inf-rules. (a) $\sum_{k=1}^{\infty} \frac7{2^k}$ (b) $\sum_{k=1}^{\infty} \frac4{k(k + 1)}$ (c) $\sum_{k=1}^{\infty} \left(\frac1{2^k} - \frac1{k(k + 1)}\right)$
:::

::: exercise exr:inf-which-test {level=1}
Per ciascuna serie, indica che cosa ti dice il @thm:inf-term-test. (a) $\sum_{k=1}^{\infty} \frac{k + 1}{k}$ (b) $\sum_{k=1}^{\infty} (-1)^k \cdot 3$ (c) $\sum_{k=1}^{\infty} \frac1{k + 5}$
:::

::: exercise exr:inf-down {level=1}
Dimostra che le somme parziali di $10 + 7 + 4 + 1 - 2 - \dots$ scendono sotto ogni numero. La serie è divergente?
:::

::: exercise exr:inf-hare {level=2}
Una lepre corre a $8$ m/s e una tartaruga a $0.8$ m/s. La tartaruga parte $72$ m avanti. Scrivi gli istanti delle prime tre fasi dell'inseguimento di Zenone, trova il tempo totale come somma di una serie e verificalo con un'equazione.
:::

::: exercise exr:inf-odd-pairs {level=2}
Il Capitolo 8 ha dimostrato nell'@ex:dmn-guess che $\sum_{k=1}^{n} \frac1{(2k - 1)(2k + 1)} = \frac{n}{2n + 1}$. Trova la somma della serie infinita, e trova il più piccolo $N$ per la tolleranza $\varepsilon = 0.01$.
:::

::: exercise exr:inf-gap-two {level=2}
Dimostra che $\frac2{k(k + 2)} = \frac1k - \frac1{k + 2}$. Trova le somme parziali di $\sum_{k=1}^{\infty} \frac2{k(k + 2)}$ e la somma della serie.
:::

::: exercise exr:inf-three-factors {level=2}
Dimostra che $\frac1{k(k + 1)(k + 2)} = \frac12\left(\frac1{k(k + 1)} - \frac1{(k + 1)(k + 2)}\right)$, e trova la somma di $\sum_{k=1}^{\infty} \frac1{k(k + 1)(k + 2)}$.
:::

::: exercise exr:inf-upper {level=2}
Raggruppa $\frac12 + \frac13$, poi $\frac14 + \dots + \frac17$, e così via. Dimostra per induzione che $H_{2^{m+1} - 1} \le m + 1$ per ogni $m \ge 0$, e concludi che $H_{2^m} \le 1 + m$.
:::

::: exercise exr:inf-doubling {level=2}
Tom scrive: «Sia $S = 1 + 2 + 4 + 8 + \dots$. Allora $S = 1 + 2(1 + 2 + 4 + \dots) = 1 + 2S$, quindi $S = -1$.» Trova l'errore, e stabilisci se la serie ha una somma.
:::

::: exercise exr:inf-odd-harmonic {level=2}
Dimostra che $1 + \frac13 + \frac15 + \frac17 + \dots$ è divergente. Confronta i suoi termini con $\frac1{2k}$, e usa la @prop:inf-rules.
:::

::: exercise exr:inf-decide {level=2}
Stabilisci se ciascuna serie ha una somma, e spiega perché. (a) $\sum_{k=1}^{\infty} \frac1{k \cdot 2^k}$ (b) $\sum_{k=1}^{\infty} \frac1{2k + 1}$ (c) $\sum_{k=1}^{\infty} \frac{k}{k^2 + 1}$ (d) $\sum_{k=1}^{\infty} \frac{k}{k + 1000}$
:::

::: exercise exr:inf-root-sum {level=3}
Dimostra che $\frac1{\sqrt1} + \frac1{\sqrt2} + \dots + \frac1{\sqrt n} \ge \sqrt n$ per ogni $n \ge 1$. Usa questo risultato per dimostrare di nuovo che $\sum \frac1{\sqrt k}$ è divergente, senza usare la serie armonica.
:::

::: exercise exr:inf-five-thirds {level=3}
Dimostra che $\frac1{k^2} < \frac1{k - \frac12} - \frac1{k + \frac12}$ per $k \ge 2$. Dimostra che ogni somma parziale di $\sum \frac1{k^2}$ è minore di $\frac53$, e confronta con $\frac{\pi^2}{6}$.
:::

::: exercise exr:inf-squares-of-terms {level=3}
Sia $a_k \ge 0$ per ogni $k$, e supponiamo che $\sum a_k$ abbia una somma. Dimostra che anche $\sum a_k^2$ ha una somma.
:::

## Parliamone

1. Zenone diceva che un corridore deve portare a termine infiniti compiti. La somma $\frac12 + \frac14 + \dots = 1$ gli dà una risposta? Quale parte della sua domanda riguarda i numeri, e quale riguarda il tempo e il movimento?
2. Alcuni studenti pensano che $0.999\dots$ debba essere minore di 1. Spiega loro, con le somme parziali, perché i due sono uguali.
