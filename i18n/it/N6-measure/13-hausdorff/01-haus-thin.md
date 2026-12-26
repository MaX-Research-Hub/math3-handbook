---
title: Misurare gli insiemi sottili
source: content/N6-measure/13-hausdorff/01-haus-thin.md
source_hash: "39e00733"
translator: agent
reviewed_by: ""
---

Facciamo i tre calcoli della @fig:haus-opening con $k$ pezzi al posto dei numeri nella figura. Ricopriamo ciascun insieme con insiemi piccoli $U_1, U_2, \dots$ di diametri $d_j$, e consideriamo la somma $\sum_j d_j^{\,s}$ per un esponente $s \ge 0$.

*Il quarto di circonferenza.* Tagliamolo in $k$ archi di angolo $\pi/(2k)$. Ciascun arco è contenuto nel disco il cui diametro è la sua corda, di lunghezza $2 \sin(\pi/(4k))$. Quindi
$$ \sum_j d_j = 2k \sin\frac{\pi}{4k} \to \frac{\pi}{2}, \qquad \sum_j d_j^{\,2} = 4k \sin^2 \frac{\pi}{4k} \to 0 . $$
Con $s = 1$ le somme tendono alla lunghezza dell'arco, e con $s = 2$ tendono a $0$, l'area dell'arco.

*Il quadrato.* Tagliamo il quadrato unitario in $k^2$ quadrati di lato $1/k$ e diametro $\sqrt2/k$. Allora $\sum_j d_j^{\,2} = k^2 \cdot 2/k^2 = 2$ per ogni $k$, mentre $\sum_j d_j = \sqrt2 \, k \to \infty$. Per $s > 2$ la somma $2^{s/2} k^{2 - s}$ tende a $0$.

*L'insieme di Cantor.* Lo stadio $C_k$ della @def:cpt-cantor-set ha $2^k$ intervalli di lunghezza $3^{-k}$, e ricoprono l'insieme di Cantor $C$. Quindi
$$ \sum_j d_j^{\,s} = 2^k \, 3^{-ks} = \big( 2 \cdot 3^{-s} \big)^k . $$
Questa tende a $\infty$ se $2 \cdot 3^{-s} > 1$, e a $0$ se $2 \cdot 3^{-s} < 1$. I due casi si incontrano in $3^s = 2$, cioè in $s = \log 2/\log 3 \approx 0.6309$, dove ogni somma vale $1$.

Quindi ogni insieme ha un esponente per cui le somme non esplodono né tendono a $0$: l'esponente $1$ per l'arco, $2$ per il quadrato, e $\log 2/\log 3$ per l'insieme di Cantor. La dimensione di Hausdorff rende questo preciso. Nel ragionamento c'è però una lacuna: abbiamo usato un ricoprimento per ogni $k$, e un ricoprimento più ingegnoso potrebbe dare somme più piccole. Quindi i ricoprimenti danno solo maggiorazioni. Una minorazione richiede un ragionamento su tutti i ricoprimenti, e la @sec:haus-self-similar ne dà uno.

::: check chk:haus-thin
1. Per il ricoprimento di $C$ con $C_k$, trova $\sum_j d_j$. Con quale fatto del Capitolo 3 coincide il suo limite?
2. Ricopri $[0, 1]$ con $k$ intervalli di lunghezza $1/k$. Trova $\sum_j d_j^{\,s}$ per $s = \frac12$, $1$ e $2$, e i loro limiti.
3. Perché i ricoprimenti di questa sezione danno solo maggiorazioni?
:::
