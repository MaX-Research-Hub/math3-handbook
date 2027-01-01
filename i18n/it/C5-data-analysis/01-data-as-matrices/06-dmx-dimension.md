---
title: La maledizione della dimensionalità
source: content/C5-data-analysis/01-data-as-matrices/06-dmx-dimension.md
source_hash: "3274ce01"
translator: agent
reviewed_by: ""
---

I pinguini vivono in $\mathbb{R}^4$, un'immagine di una cifra in $\mathbb{R}^{64}$ e un profilo di espressione genica in $\mathbb{R}^{20000}$. Le immagini nel piano guidano il nostro modo di pensare le distanze, ma in dimensioni elevate diverse di queste immagini sono sbagliate. R. Bellman ha chiamato questo problema la **maledizione della dimensionalità** [@bellman1961]. Voleva dire che una griglia con 10 punti lungo ogni asse ha $10^d$ punti, quindi riempire uno spazio con dati richiede un numero di elementi che cresce esponenzialmente con $d$. Questa sezione mostra altri due volti della maledizione.

## La maggior parte di un cubo sta negli angoli

Sia $V_d$ il volume della palla unitaria in $\mathbb{R}^d$. La palla è contenuta nel cubo $[-1, 1]^d$, che ha volume $2^d$.

::: proposition prop:dmx-ball-volume (La palla nel cubo)
Il volume della palla unitaria in $\mathbb{R}^d$ è
$$ V_d = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)} , $$
con la [[gamma-function|funzione gamma]] $\Gamma$. La frazione $V_d / 2^d$ del cubo $[-1, 1]^d$ che sta dentro la palla decresce a 0 per $d \to \infty$, e anche $V_d \to 0$.
:::

::: lean prop:dmx-ball-volume
:::

L'@exr:dmx-ball-volume dimostra la formula per induzione su $d$ e i limiti con la formula di Stirling. Le frazioni valgono 0.785 nel piano, 0.524 nello spazio, 0.164 per $d = 5$, 0.0025 per $d = 10$ e $2.5 \times 10^{-8}$ per $d = 20$. Un punto estratto uniformemente dal cubo in $\mathbb{R}^{20}$ quasi mai cade nella palla. Si trova vicino al bordo, verso un vertice, e un vertice dista $\sqrt{d}$ dal centro, mentre le facce distano 1.

## Le distanze si concentrano

Il secondo volto riguarda le distanze tra punti casuali. In dimensioni elevate tutte queste distanze sono quasi uguali.

::: theorem thm:dmx-distance-concentration (Concentrazione delle distanze) {lean="none: Mathlib has the laws of large numbers for one sequence, but not the limit in the dimension of the ratio of the largest and the smallest of n distances, with new coordinates for each d"}
Sia $\xi$ una variabile aleatoria con varianza $\sigma^2 > 0$ e $\operatorname{E} \xi^4 < \infty$. Per ogni $d$, siano $q$ e $x_1, \ldots, x_n$ vettori aleatori indipendenti in $\mathbb{R}^d$ le cui $(n + 1)d$ coordinate sono copie indipendenti di $\xi$. Siano $D_{\max}$ e $D_{\min}$ la massima e la minima delle distanze $\lVert x_i - q \rVert_2$. Allora per $n$ fissi e ogni $\varepsilon > 0$,
$$ \lim_{d \to \infty} P\Big( \frac{D_{\max}}{D_{\min}} > 1 + \varepsilon \Big) = 0 . $$
:::

::: proof
Piano: ogni distanza al quadrato divisa per $d$ è una media di $d$ termini indipendenti, quindi è vicina al suo valore atteso per la disuguaglianza di Chebyshev, e la disuguaglianza di Boole tratta tutte le $n$ distanze insieme.

Fissa $i$ e scrivi $\lVert x_i - q \rVert_2^2 = \sum_{k = 1}^{d} y_k$ con $y_k = (x_{ik} - q_k)^2$. Le $y_k$ sono indipendenti, con la legge di $(\xi - \xi')^2$ per una copia indipendente $\xi'$. La loro media è $\operatorname{E}(\xi - \xi')^2 = 2\sigma^2$. Poiché $(a - b)^4 \le 8(a^4 + b^4)$, la loro varianza $\tau^2$ è al più $\operatorname{E}(\xi - \xi')^4 \le 16 \operatorname{E} \xi^4 < \infty$. La media $\frac1d \sum_k y_k$ ha media $2\sigma^2$ e varianza $\tau^2/d$. Sia $\delta > 0$. Per la disuguaglianza di Chebyshev (@thm:chebyshev-inequality),
$$ P\Big( \Big\lvert \frac{\lVert x_i - q \rVert_2^2}{d} - 2\sigma^2 \Big\rvert \ge \delta \Big) \le \frac{\tau^2}{d \delta^2} . $$
La probabilità che ciò accada per almeno uno dei $n$ punti è al più $n \tau^2/(d \delta^2)$. Fuori da questo evento, con $\delta < 2\sigma^2$, tutte le distanze al quadrato sono comprese tra $d(2\sigma^2 - \delta)$ e $d(2\sigma^2 + \delta)$, quindi
$$ \frac{D_{\max}}{D_{\min}} \le \sqrt{\frac{2\sigma^2 + \delta}{2\sigma^2 - \delta}} . $$
Dato $\varepsilon$, scegli $\delta$ così piccolo che il secondo membro sia al più $1 + \varepsilon$. Allora $P(D_{\max}/D_{\min} > 1 + \varepsilon) \le n \tau^2/(d \delta^2)$, che tende a 0 per $d \to \infty$.
:::

La dimostrazione dà qualcosa di più del limite. Per coordinate uniformi su $[0, 1]$, $2\sigma^2 = \frac16$ e $\tau^2 = \frac{7}{180}$, quindi le distanze al quadrato divise per $d$ hanno dispersione relativa $\sqrt{7/180}/(1/6)/\sqrt{d} \approx 1.18/\sqrt{d}$. Il rapporto tende a 1 con velocità $1/\sqrt{d}$. Il limite consente anche di far crescere $n$, purché $n/d \to 0$, e l'@exr:dmx-distance-concentration migliora questo risultato. La @fig:dmx-concentration mostra una simulazione.

::: figure fig:dmx-concentration {fig=c5-dmx-concentration width=0.85}
Il rapporto tra la massima e la minima distanza da un punto casuale a 100 altri punti casuali, tutti con coordinate uniformi su $[0, 1]$, in funzione della dimensione $d$. La curva è la mediana su 50 prove e la fascia va dal 10° al 90° percentile. Entrambi gli assi sono logaritmici.
:::

Il rapporto mediano è 16.5 per $d = 2$, 2.56 per $d = 10$, 1.34 per $d = 100$ e 1.09 per $d = 1000$.

## Che cosa significa per i primi vicini

Un metodo dei primi vicini predice l'etichetta di un nuovo elemento a partire dagli elementi più vicini ad esso. Se tutte le distanze sono quasi uguali, gli elementi più vicini somigliano al nuovo poco più degli altri, e il metodo tira a indovinare. Il teorema suppone coordinate indipendenti con un'unica legge, e i dati reali non soddisfano questa ipotesi. I pixel di un'immagine di una cifra sono fortemente dipendenti, e le immagini giacciono vicino a un insieme di dimensione molto inferiore a 64.

Le cifre mostrano la differenza. Per ciascuna delle 1797 immagini, calcola il rapporto tra la massima e la minima distanza dalle altre 1796 immagini. La mediana di questo rapporto è 4.12, e l'80 per cento delle immagini ha un rapporto tra 3.03 e 5.57. Per 1797 punti con 64 coordinate uniformi indipendenti, la mediana è circa 1.61. Quindi le cifre si comportano come dati in una dimensione molto inferiore, e con loro i primi vicini funzionano bene. Il Capitolo 5 usa questo fatto, e la Parte IV del volume ritorna su dati che hanno dimensione alta ma struttura di dimensione bassa.

::: check chk:dmx-dimension
1. Quale frazione del quadrato $[-1, 1]^2$ cade nel disco unitario?
2. Nella dimostrazione, perché la media di $(\xi - \xi')^2$ è uguale a $2\sigma^2$?
3. Le coordinate di un punto in $\mathbb{R}^{100}$ sono 100 copie di un numero casuale. Il teorema si applica?
:::
