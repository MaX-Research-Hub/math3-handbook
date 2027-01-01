---
title: Migliore approssimazione e polinomi di Chebyshev
source: content/C1-numerical-analysis/04-best-approximation/index.md
source_hash: "ad94d3d5"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha fissato i nodi e poi ha chiesto quanto è buono l'interpolante. Questo capitolo pone la domanda al contrario: tra tutti i polinomi di grado $n$, quale è più vicino a $f$, e quanto è vicino? Nella norma del massimo la risposta ha una forma molto chiara. La @fig:bap-opening mostra l'errore del miglior polinomio di grado 4 per $e^{x}$ su $[-1, 1]$.

::: figure fig:bap-opening {fig=c1-bap-opening width=0.95}
L'errore $e^{x} - p^*(x)$ della migliore approssimazione $p^*$ di grado 4 a $e^{x}$ su $[-1, 1]$, in unità di $10^{-4}$. Tocca le rette tratteggiate $\pm E_4$ con $E_4 = 5.4667 \cdot 10^{-4}$ in sei punti (segnati con pallini), con segni alterni, estremi inclusi.
:::

L'errore oscilla tra $+E_4$ e $-E_4$ in sei punti, due più del grado. Il teorema di equioscillazione della @sec:bap-minimax dice che questo schema caratterizza la migliore approssimazione, e l'algoritmo di Remez lo usa per calcolare $p^*$. Lungo la strada il capitolo tratta la norma 2, dove la migliore approssimazione è una proiezione ortogonale e i polinomi ortogonali sostituiscono i monomi mal condizionati. Poi tratta i polinomi di Chebyshev, che risolvono esattamente il più semplice di questi problemi. La serie di Chebyshev spiega poi quanto rapidamente decresce $E_n(f)$, e l'ultima sezione mostra che l'interpolazione nei punti di Chebyshev vale quasi quanto la migliore approssimazione e costa molto meno.

I programmi sono in `examples/C1/approx/`, e ogni figura è disegnata da un programma in `figs/C1/` che ne verifica i numeri.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che esiste una migliore approssimazione in un sottospazio di dimensione finita, e stabilire quando è unica;
- calcolare approssimazioni ai minimi quadrati con polinomi ortogonali, e spiegare perché la matrice di Hilbert è un modo pessimo di trovarle;
- usare la ricorrenza a tre termini per i polinomi di Legendre e di Chebyshev, e dimostrare la proprietà di minimalità di $T_n$;
- enunciare e dimostrare il teorema di equioscillazione, e usarlo per verificare un candidato a migliore approssimazione;
- eseguire l'algoritmo di Remez e stimare $E_n(f)$ a ogni passo;
- stimare i coefficienti di Chebyshev di $f$ a partire dalla sua regolarità, e stimare quanti punti richiede un interpolante di Chebyshev per una data accuratezza.

## Prerequisiti

Da N1 ti servono la [[uniform-norm|norma uniforme]] (@def:uniform-norm), il teorema di Weierstrass (@thm:extreme-value) e il teorema di approssimazione di Weierstrass (@thm:weierstrass-approximation). Da N2 ti servono gli assiomi di una [[norm]] (@def:rn-norm), l'equivalenza delle norme su $\mathbb{R}^{m}$ (@thm:norms-equivalent) e il teorema di Heine-Borel (@thm:heine-borel). Da A1 ti servono i [[inner-product|prodotti interni]] e la [[orthogonal-projection|proiezione ortogonale]] (@thm:best-approximation), il [[gram-schmidt|processo di Gram-Schmidt]] (@thm:gram-schmidt), le [[normal-equations|equazioni normali]] (@def:normal-equations) e i coefficienti di Fourier (@def:fourier-coefficient). Il Capitolo 3 dà il polinomio nodale (@def:itp-node-polynomial), i punti di Chebyshev (@def:itp-chebyshev-points) e la disuguaglianza di Lebesgue (@thm:itp-lebesgue).
