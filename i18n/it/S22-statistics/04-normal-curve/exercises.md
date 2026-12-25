---
title: Esercizi
source: content/S22-statistics/04-normal-curve/exercises.md
source_hash: "f3cc49ba"
translator: agent
reviewed_by: ""
---

::: exercise exr:nor-density-check {level=1}
Quale di queste funzioni dà una curva di densità? Ogni funzione è 0 fuori dall'intervallo indicato. Calcola l'area totale in ogni caso.

(a) $f(x) = 0.2$ su $[0, 5]$ (b) $f(x) = 0.5$ su $[1, 4]$ (c) $f(x) = 1 - |x|$ su $[-1, 1]$ (d) $f(x) = x$ su $[0, 1]$
:::

::: exercise exr:nor-uniform {level=1}
Una curva di densità è il segmento all'altezza $\frac18$ su $[0, 8]$. Trova la proporzione

(a) da 2 a 6 (b) oltre 7 (c) uguale a 3 (d) Trova la mediana.
:::

::: exercise exr:nor-table {level=1}
Usa la tabella della @sec:nor-areas. Trova l'area sotto la curva normale standard

(a) a sinistra di 0.6; (b) a sinistra di $-1.4$; (c) a destra di 2.3. (d) tra $-1$ e 0.5; (e) tra 0.5 e 1.5; (f) fuori da $[-1.8, 1.8]$.

Fai uno schizzo per ogni punto.
:::

::: exercise exr:nor-phi-values {level=1}
(a) Calcola $\varphi(0.5)$ e $\varphi(-2.5)$ con una calcolatrice, con quattro cifre decimali.

(b) Senza calcolatrice, metti $\varphi(-0.2)$, $\varphi(0.3)$ e $\varphi(-1)$ in ordine dal più grande al più piccolo. Spiega perché con il @thm:nor-shape.
:::

::: exercise exr:nor-test-scores {level=1}
I punteggi di un test seguono una curva normale con media 100 e deviazione standard 15. Questi numeri sono inventati. Usa la regola 68-95-99.7 per trovare la proporzione dei punteggi

(a) oltre 130 (b) da 85 a 115 (c) sotto 70 (d) da 100 a 145.
:::

::: exercise exr:nor-apples {level=1}
Le masse delle mele di un frutteto seguono una curva normale con media 150 g e deviazione standard 20 g. Questi numeri sono inventati. Trova la proporzione di mele

(a) sotto 120 g (b) da 140 g a 180 g (c) oltre 200 g.
:::

::: exercise exr:nor-triangle-median {level=2}
Sia $f(x) = 1 - \frac{x}{2}$ per $0 \le x \le 2$, e 0 altrove.

(a) Dimostra che il grafico di $f$ è una curva di densità.

(b) Dimostra che l'area a sinistra di $t$, per $0 \le t \le 2$, è $t - \frac{t^2}{4}$.

(c) Trova la mediana. È a sinistra o a destra di 1? Spiega con la forma della curva.
:::

::: exercise exr:nor-coin-400 {level=2}
Una moneta equilibrata viene lanciata 400 volte. Il numero di teste ha media 200 e deviazione standard 10. Stima la probabilità di avere da 190 a 210 teste con la correzione di continuità. Usa $\Phi(1.05) = 0.8531$. Un computer dà il valore esatto 0.7063.
:::

::: exercise exr:nor-same-for-all {level=2}
(a) Spiega perché la proporzione oltre $\mu + \sigma$ è la stessa per ogni distribuzione normale, e trovala.

(b) Trova la proporzione tra $\mu - 0.5\sigma$ e $\mu + 2\sigma$.
:::

::: exercise exr:nor-check-list {level=2}
Una lista inventata ha i 10 valori 12, 15, 16, 18, 19, 20, 21, 22, 24 e 33. La sua media è 20.

(a) Dimostra che la sua deviazione standard, con il divisore $n$, è $\sqrt{30} \approx 5.48$.

(b) Quale percentuale dei valori rientra entro una e entro due deviazioni standard dalla media? Confronta con la regola 68-95-99.7.

(c) La lista è vicina a una normale? Che cosa rende difficile la decisione qui?
:::

::: exercise exr:nor-rule-reverse {level=2}
Una distribuzione normale ha il 95% dei suoi valori tra 40 e 80, per la regola 68-95-99.7. Trova la sua media e la sua deviazione standard. Poi trova la proporzione oltre 70.
:::

::: exercise exr:nor-two-machines {level=2}
La macchina A riempie sacchetti con masse che seguono una curva normale con media 1000 g e deviazione standard 8 g. La macchina B ha media 1005 g e deviazione standard 12 g. Questi numeri sono inventati.

(a) Quale macchina produce più sacchetti sotto 990 g?

(b) Quale macchina produce più sacchetti oltre 1020 g?
:::

::: exercise exr:nor-set-mean {level=2}
Una macchina riempie sacchetti con deviazione standard 8 g, e le masse seguono una curva normale. Su quale media va regolata perché solo il 2.5% dei sacchetti sia sotto 1000 g?
:::

::: exercise exr:nor-small-sigma {level=2}
(a) Dimostra che il vertice della curva normale con deviazione standard $\sigma$ è più alto di 1 quando $\sigma < \frac{1}{\sqrt{2\pi}}$.

(b) Una curva così ha comunque area totale 1. Spiega come, con il @thm:nor-any.
:::

::: exercise exr:nor-ten-coins {level=2}
Lancia una moneta equilibrata 10 volte. Il numero di teste $X$ ha media 5 e deviazione standard $\sqrt{2.5}$.

(a) Calcola $P(X \le 3)$ esattamente con la formula binomiale di S21.

(b) Stimalo con la curva normale e la correzione di continuità. Usa $\Phi(-0.95) = 0.1711$.

(c) Qui $np = 5$, sotto la regola pratica dell'@rem:nor-de-moivre, eppure la stima è buona. Perché una moneta con $p = \frac12$ si comporta meglio del caso raro del @pit:nor-small-p?
:::

::: exercise exr:nor-rectangles {level=3}
Stima $\Phi(1) - \frac12$, l'area sotto la curva normale standard da 0 a 1, con cinque rettangoli di larghezza 0.2. Dai a ogni rettangolo l'altezza della curva nel punto medio della sua base. Confronta con la tabella.
:::

::: exercise exr:nor-mirror-general {level=3}
Sia $f$ una curva di densità simmetrica rispetto alla retta $x = c$. Sia $t > 0$ e sia $L$ l'area a sinistra di $c - t$.

(a) Dimostra che l'area a destra di $c + t$ è $L$.

(b) Dimostra che la proporzione tra $c - t$ e $c + t$ è $1 - 2L$.
:::

::: exercise exr:nor-chebyshev {level=3}
Sia $x_1, \dots, x_n$ una lista qualsiasi con media $\bar{x}$ e deviazione standard $\sigma > 0$, con il divisore $n$. Sia $m$ il numero di valori con $|x_i - \bar{x}| > 2\sigma$.

(a) Dimostra che $n\sigma^2 \ge m \cdot 4\sigma^2$, e quindi che $\frac{m}{n} \le \frac14$.

(b) Concludi che almeno il 75% di ogni lista rientra entro due deviazioni standard dalla sua media. Confronta con il 95% di una distribuzione normale.
:::

::: exercise exr:nor-galton-board {level=4 source=galton1889}
In una tavola di chiodi come quella costruita da Galton, una pallina cade attraverso 10 file di chiodi. A ogni chiodo va a sinistra o a destra con probabilità $\frac12$, e i passi sono indipendenti. Sia $X$ il numero di passi verso destra, che determina il contenitore in cui la pallina arriva.

(a) Dai la distribuzione di $X$, e dimostra che $P(X = k) = P(X = 10 - k)$.

(b) Dimostra che $\frac{P(X = k + 1)}{P(X = k)} = \frac{10 - k}{k + 1}$, e usalo per dimostrare che il contenitore $k = 5$ è il più probabile.

(c) Confronta $P(X = 5)$ e $P(X \le 2)$ con la curva normale con media 5 e deviazione standard $\sqrt{2.5}$, con la correzione di continuità.
:::

## Parliamone

1. Spiega a un amico perché l'altezza di una curva di densità non è una probabilità, e che cosa significa l'area sotto la curva. Usa l'autobus dell'@ex:nor-bus.
2. La curva normale dà un'area positiva ai valori sotto 0, anche per le altezze delle persone. Perché è comunque un buon modello per le altezze in un gruppo grande di adulti?
3. Perché secondo te tante tabelle e calcolatrici danno l'area a sinistra, e non l'area tra due numeri?
4. Progetto. Misura una quantità nella tua classe, come l'apertura delle mani di ogni studente, o il tempo per dire l'alfabeto. Disegna un istogramma su scala di densità con la curva normale della stessa media e deviazione standard. Conta i valori entro una e due deviazioni standard. I dati sono vicini a una normale?
