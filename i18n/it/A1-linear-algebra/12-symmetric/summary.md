---
title: Riepilogo
source: content/A1-linear-algebra/12-symmetric/summary.md
source_hash: "720afefa"
translator: agent
reviewed_by: ""
---

- Una matrice reale simmetrica ha autovalori reali, e i suoi autovettori relativi ad autovalori diversi sono ortogonali (@thm:symmetric-real-eigenvalues). Entrambi i fatti derivano dal poter spostare $A$ da un lato all'altro di un prodotto scalare.
- Il teorema spettrale: ogni matrice reale simmetrica è della forma $A = Q\Lambda Q^{\mathsf T}$ con una matrice ortogonale $Q$ di autovettori e una diagonale reale $\Lambda$ di autovalori, anche quando gli autovalori si ripetono (@thm:spectral-real). Viceversa, ogni prodotto di questo tipo è simmetrico.
- Lo stesso enunciato come somma: $A = \lambda_1\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + \dots + \lambda_n\mathbf{q}_n\mathbf{q}_n^{\mathsf T}$, una combinazione di proiezioni su rette perpendicolari. Le funzioni di $A$ agiscono sugli autovalori: $A^k$, $A^{-1}$ e $\sqrt A$ hanno la stessa $Q$.
- Una forma quadratica $\mathbf{x}^{\mathsf T}A\mathbf{x}$ diventa $\lambda_1y_1^2 + \dots + \lambda_ny_n^2$ nelle coordinate $\mathbf{y} = Q^{\mathsf T}\mathbf{x}$ degli assi principali. Nel piano, i segni dei due autovalori stabiliscono se $\mathbf{x}^{\mathsf T}A\mathbf{x} = 1$ è un'ellisse, un'iperbole o una coppia di rette.
- Una matrice simmetrica è definita positiva quando la sua energia $\mathbf{x}^{\mathsf T}A\mathbf{x}$ è positiva per ogni $\mathbf{x} \neq \mathbf{0}$. Cinque test sono equivalenti: energia positiva, autovalori positivi, $A = R^{\mathsf T}R$ con colonne di $R$ indipendenti, minori principali di guida positivi e pivot positivi (@thm:positive-definite-tests). Per le matrici semidefinite i minori principali di guida non bastano.
- Una matrice definita positiva ha una sola fattorizzazione di Cholesky $A = LL^{\mathsf T}$ (@thm:cholesky). L'algoritmo costa circa $\tfrac13 n^3$ operazioni, la metà di $LU$, non richiede scambi di righe ed è il test meno costoso per sapere se la matrice è definita positiva.
- Il quoziente di Rayleigh $R(\mathbf{x})$ è compreso tra l'autovalore minimo e quello massimo e li raggiunge negli autovettori (@thm:rayleigh). Un errore $\varepsilon$ nel vettore produce un errore dell'ordine di $\varepsilon^2$ nella stima.
- Il metodo di Jacobi diagonalizza la matrice con rotazioni piane. Ogni rotazione riduce la somma dei quadrati fuori dalla diagonale di $2a_{pq}^2$, e dopo poche passate la convergenza è quadratica.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\bar{\mathbf{x}}$ | il complesso coniugato di un vettore, elemento per elemento | @sec:real-eigenvalues |
| $\Lambda$ | la matrice diagonale degli autovalori | @sec:spectral-theorem |
| $Q$ | una matrice ortogonale le cui colonne sono autovettori | @sec:spectral-theorem |
| $\mathbf{x}^{\mathsf T}A\mathbf{x}$ | la forma quadratica di $A$, la sua energia in $\mathbf{x}$ | @sec:principal-axes |
| $LL^{\mathsf T}$ | la fattorizzazione di Cholesky di una matrice definita positiva | @sec:cholesky |
| $R(\mathbf{x})$ | il quoziente di Rayleigh di una matrice simmetrica in $\mathbf{x}$ | @sec:rayleigh |
| $\operatorname{off}(A)$ | la radice quadrata della somma dei quadrati degli elementi fuori dalla diagonale | @sec:rayleigh |
