---
title: Riepilogo
source: content/C1-numerical-analysis/07-direct-methods/summary.md
source_hash: "8b1d5783"
translator: agent
reviewed_by: ""
---

- L'eliminazione calcola $PA = LU$ in $\frac{2}{3} n^{3}$ flop, e ogni risoluzione con i fattori costa $2n^{2}$ (@prop:dls-flops). Le sostituzioni in avanti e all'indietro (@def:dls-forward-substitution) sono stabili all'indietro elemento per elemento, con $\lvert \Delta L \rvert \le \gamma_n \lvert L \rvert$ (@thm:dls-triangular-backward). Non formare mai $A^{-1}$ per risolvere un sistema.
- Il pivoting parziale rende ogni moltiplicatore al più 1 in valore assoluto. Il fattore di crescita del pivot $\rho_n$ (@def:dls-growth-factor) può comunque essere $2^{n - 1}$ (@prop:dls-growth-bound), ma per matrici casuali cresce come circa $\sqrt{n}$. Il pivoting completo ha un caso peggiore molto più piccolo e è raramente necessario.
- Teorema di Wilkinson: la soluzione calcolata risolve $(A + \Delta A)\hat{x} = b$ con $\lvert \Delta A \rvert \le \gamma_{3n} P^{\mathsf T} \lvert \hat{L} \rvert \lvert \hat{U} \rvert$ (@thm:dls-wilkinson), e in norme $\lVert \Delta A \rVert_\infty \le \gamma_{3n} n^{2} \rho_n \lVert A \rVert_\infty$ (@cor:dls-normwise). L'errore in avanti è quindi circa $\kappa(A)$ volte l'errore all'indietro. Un residuo piccolo non dimostra un errore piccolo.
- Il raffinamento iterativo (@def:dls-refinement) converge quando $\kappa(A)$ volte l'errore all'indietro è inferiore a $\frac{1}{2}$, verso un limite determinato dall'accuratezza del residuo (@thm:dls-refinement). Con il residuo calcolato con il doppio delle cifre si ottiene la soluzione alla precisione di lavoro.
- La fattorizzazione di Cholesky non richiede pivoting e ha un errore all'indietro limitato da $\gamma_{n + 1} \sqrt{a_{ii} a_{jj}}$ a meno di un fattore vicino a 1 (@thm:dls-cholesky-stable). La fattorizzazione LU mantiene la banda di una matrice a banda (@def:dls-band, @prop:dls-band-lu), e una matrice strettamente diagonalmente dominante per righe non richiede pivoting e ha $\rho_n \le 2$ (@def:dls-diagonally-dominant, @thm:dls-diagonal-dominance). L'algoritmo di Thomas risolve un sistema tridiagonale in $8n - 7$ flop (@prop:dls-thomas).
- Una matrice sparsa si memorizza con i soli elementi non nulli, per esempio in righe compresse. L'eliminazione genera elementi di riempimento (@def:dls-fill-in): sul grafo della matrice, eliminare un vertice unisce tutti i suoi vicini (@prop:dls-graph-elimination). L'ordine delle incognite determina il riempimento, e l'ordine a grado minimo lo riduce.
- Le equazioni normali elevano al quadrato il numero di condizionamento (@prop:dls-normal-equations-condition) e possono fallire per matrici di rango pieno. La fattorizzazione QR di Householder è stabile all'indietro e produce un errore di circa $\kappa_2(A) u$ quando il residuo è piccolo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\rho_{n}$ | il fattore di crescita del pivot nell'eliminazione di una matrice di ordine $n$ | @sec:dls-pivoting |
| $\gamma_{n}$ | la costante $nu/(1 - nu)$ che limita un prodotto di $n$ fattori di arrotondamento | @sec:dls-lu |
| $\kappa(A)$ | il numero di condizionamento di una matrice invertibile | @sec:dls-backward |
