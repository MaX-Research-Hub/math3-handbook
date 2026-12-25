---
title: Riepilogo
source: content/A1-linear-algebra/08-eigenvalues/summary.md
source_hash: "5555b7b0"
translator: agent
reviewed_by: ""
---

- Un autovettore di una matrice quadrata $A$ è un vettore non nullo $\mathbf{v}$ tale che $A\mathbf{v} = \lambda\mathbf{v}$. Il numero $\lambda$ è il suo autovalore. Sulla retta di un autovettore, $A$ agisce come moltiplicazione per $\lambda$.
- Il numero $\lambda$ è un autovalore esattamente quando $\lambda I - A$ è singolare, cioè quando $p_A(\lambda) = \det(\lambda I - A) = 0$. Il polinomio caratteristico $p_A$ ha grado $n$ e coefficiente direttore 1, il suo coefficiente successivo è $-\operatorname{tr} A$ e il suo termine noto è $(-1)^n \det A$.
- Per una matrice $2 \times 2$, $p_A(\lambda) = \lambda^2 - (\operatorname{tr} A)\lambda + \det A$. Gli autovalori di una matrice triangolare sono i suoi elementi diagonali.
- L'autospazio $E_\lambda = N(A - \lambda I)$ è un sottospazio. Gli autovettori relativi a autovalori distinti sono linearmente indipendenti, e basi di autospazi distinti formano una lista linearmente indipendente.
- Una matrice è diagonalizzabile, $A = PDP^{-1}$, esattamente quando possiede una base di autovettori. Le colonne di $P$ sono gli autovettori e la diagonale di $D$ contiene i loro autovalori. Una matrice con $n$ autovalori distinti è diagonalizzabile.
- La molteplicità geometrica $\dim E_\lambda$ è al massimo la molteplicità algebrica di $\lambda$ come radice di $p_A$. Quando $p_A$ si scompone in fattori di primo grado reali, $A$ è diagonalizzabile esattamente quando le due molteplicità coincidono per ogni autovalore.
- Matrici simili $A$ e $P^{-1}AP$ hanno lo stesso polinomio caratteristico, quindi gli stessi autovalori, traccia e determinante.
- Su $\mathbb{C}$ ogni matrice $n \times n$ ha $n$ autovalori, contati con molteplicità. La loro somma è $\operatorname{tr} A$ e il loro prodotto è $\det A$. Gli autovalori non reali di una matrice reale si presentano a coppie coniugate, e una matrice reale $2 \times 2$ con autovalori $a \pm bi$ è una matrice rotazione-dilatazione in una base opportuna.
- Le potenze di una matrice diagonalizzabile sono $A^k = PD^kP^{-1}$, quindi $\mathbf{u}_{k+1} = A\mathbf{u}_k$ ha soluzione $\sum c_i\lambda_i^k\mathbf{v}_i$. Questo dà la formula di Binet per i numeri di Fibonacci.
- Il metodo delle potenze moltiplica ripetutamente per $A$ e trova l'autovalore di modulo massimo, con un errore che decresce come $|\lambda_2/\lambda_1|^k$. L'iterazione inversa con uno spostamento $\sigma$ trova l'autovalore più vicino a $\sigma$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $p_A(\lambda)$ | il polinomio caratteristico $\det(\lambda I - A)$ | @sec:characteristic-polynomial |
| $\operatorname{tr} A$ | la traccia di $A$, la somma degli elementi diagonali | @sec:characteristic-polynomial |
| $E_\lambda$ | l'autospazio $N(A - \lambda I)$ relativo all'autovalore $\lambda$ | @sec:eigenspaces |
| $\operatorname{diag}(d_1, \dots, d_n)$ | la matrice diagonale con elementi diagonali $d_1, \dots, d_n$ | @sec:diagonalization |
| $R(\mathbf{x})$ | il quoziente di Rayleigh $\mathbf{x} \cdot A\mathbf{x} / \mathbf{x} \cdot \mathbf{x}$ | @sec:power-method |
