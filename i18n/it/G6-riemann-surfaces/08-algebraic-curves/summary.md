---
title: Riepilogo
source: content/G6-riemann-surfaces/08-algebraic-curves/summary.md
source_hash: "b81c4a9b"
translator: agent
reviewed_by: ""
---

- Le funzioni meromorfe su una superficie di Riemann compatta $X$ formano un campo $\mathcal{M}(X)$. Se $f$ ha grado $n \geq 1$, allora $\mathcal{M}(X)$ è un'estensione di $\mathbb{C}(f)$ di grado $n$, ed è $\mathbb{C}(x)[y]/(P)$ per un polinomio irriducibile $P$ (@def:acrv-function-field, @lem:acrv-symmetric, @lem:acrv-values, @thm:acrv-finite-extension, @thm:acrv-primitive). Per due funzioni con un polo comune, l'algebra lineare determina l'equazione (@alg:acrv-relation).
- Un divisore $D$ è molto ampio se e solo se $l(D - p - q) = l(D) - 2$ per ogni $p, q$. Questo vale se $\deg D \geq 2g + 1$, quindi $X$ ammette un embedding in $\mathbb{P}^{g + 1}$ (@def:acrv-very-ample, @prop:acrv-separate, @thm:acrv-very-ample).
- L'immagine di un embedding in $\mathbb{P}^n$ è una curva algebrica proiettiva liscia. Quindi ogni superficie di Riemann compatta è algebrica, e le sue funzioni meromorfe sono le funzioni razionali nelle coordinate (@def:acrv-projective-curve, @lem:acrv-projection, @thm:acrv-algebraic, @cor:acrv-rational-functions).
- Le applicazioni olomorfe $X \to Y$ non costanti corrispondono agli omomorfismi $\mathcal{M}(Y) \to \mathcal{M}(X)$ su $\mathbb{C}$. Due superfici sono biolomorfe se e solo se i loro campi di funzioni sono isomorfi su $\mathbb{C}$ (@prop:acrv-field-maps, @thm:acrv-equivalence). Una superficie con una funzione di grado $2$ ha un'equazione $y^2 = h(x)$, dove $h$ ha radici distinte (@prop:acrv-hyperelliptic-equation).
- Per $g \geq 2$ l'applicazione canonica è un embedding se e solo se $X$ non è iperellittica. Nel caso iperellittico è la funzione di grado $2$ seguita da una curva razionale normale. Le superfici di genere $3$ non iperellittiche sono le quartiche piane lisce (@def:acrv-canonical-map, @thm:acrv-canonical, @prop:acrv-hyperelliptic-canonical, @prop:acrv-genus-three).
- Su una curva piana liscia di grado $d$ il divisore $(d - 3) H$ è canonico, e il genere è $(d - 1)(d - 2)/2$. Non è mai $2$ (@prop:acrv-plane-genus, @prop:acrv-not-plane). Un nodo abbassa il genere di $1$. La chiusura di $y^2 = x^5 - 1$ ha un punto singolare, con $\delta = 4$ (@def:acrv-delta, @prop:acrv-nodes, @prop:acrv-hyperelliptic-closure, @alg:acrv-genus).
- Le superfici di genere $1$ sono le cubiche piane lisce. Se l'origine è un flesso, tre punti hanno somma $0$ se e solo se sono i punti in cui una retta incontra la cubica (@prop:acrv-cubic, @prop:acrv-group-law).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{M}(X)$ | il campo delle funzioni meromorfe su $X$ | @sec:acrv-function-field |
| $\varphi_D$ | l'applicazione in uno spazio proiettivo data da una base di $L(D)$ | @sec:acrv-embedding |
| $F^*$ | l'omomorfismo $h \mapsto h \circ F$ tra campi di funzioni | @sec:acrv-equivalence |
| $\varphi_K$ | l'applicazione canonica, data da una base di $\Omega(X)$ | @sec:acrv-canonical |
| $\delta_q$ | il numero che misura quanto una curva piana è singolare in $q$ | @sec:acrv-canonical |
