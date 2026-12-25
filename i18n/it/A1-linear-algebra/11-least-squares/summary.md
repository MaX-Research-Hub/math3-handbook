---
title: Riepilogo
source: content/A1-linear-algebra/11-least-squares/summary.md
source_hash: "a8361b02"
translator: agent
reviewed_by: ""
---

- Un sistema $A\mathbf{x} = \mathbf{b}$ con più equazioni che incognite di solito non ha soluzioni. Una soluzione ai minimi quadrati $\hat{\mathbf{x}}$ rende la lunghezza del residuo $\mathbf{r} = \mathbf{b} - A\mathbf{x}$, e quindi la somma dei quadrati degli errori, la più piccola possibile.
- $A\hat{\mathbf{x}}$ è la proiezione ortogonale $\mathbf{p}$ di $\mathbf{b}$ su $C(A)$, e il residuo $\mathbf{b} - \mathbf{p}$ è ortogonale a $C(A)$. Le soluzioni ai minimi quadrati esistono sempre.
- Le soluzioni ai minimi quadrati sono le soluzioni delle equazioni normali $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ (@thm:normal-equations).
- $N(A^{\mathsf T}A) = N(A)$ e $\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$. La soluzione ai minimi quadrati è unica esattamente quando le colonne di $A$ sono linearmente indipendenti, e allora $\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$. In generale le soluzioni formano $\hat{\mathbf{x}} + N(A)$.
- $\sqrt{\det(A^{\mathsf T}A)}$ è il volume del parallelepipedo generato dalle colonne indipendenti di $A$.
- La retta di regressione passa per il punto delle medie, con pendenza $\sum (t_i - \bar t)(y_i - \bar y) / \sum (t_i - \bar t)^2$. Polinomi, circonferenze e coniche si adattano nello stesso modo quando le incognite compaiono in modo lineare.
- Con $A = QR$, la soluzione ai minimi quadrati risolve $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$. La fattorizzazione QR perde circa la metà delle cifre che perdono le equazioni normali.
- Su $N$ campioni equispaziati, i campioni di $1, \cos jt, \sin jt$ con $j < N/2$ sono ortogonali. Il polinomio trigonometrico migliore ha i coefficienti di Fourier discreti, ciascuno ottenuto come un singolo prodotto scalare.
- Una variazione $\delta\mathbf{b}$ sposta $\hat{\mathbf{x}}$ di una quantità relativa al massimo $\kappa(A)\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$, dove $\kappa(A)$ è il rapporto tra la massima e la minima dilatazione di $A$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\hat{\mathbf{x}}$ | una soluzione ai minimi quadrati di $A\mathbf{x} = \mathbf{b}$ | @sec:inconsistent-systems |
| $\mathbf{r}$ | il residuo $\mathbf{b} - A\mathbf{x}$ | @sec:inconsistent-systems |
