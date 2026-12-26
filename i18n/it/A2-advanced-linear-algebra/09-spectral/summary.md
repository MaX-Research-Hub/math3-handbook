---
title: Riepilogo
source: content/A2-advanced-linear-algebra/09-spectral/summary.md
source_hash: "1d9678eb"
translator: agent
reviewed_by: ""
---

- Schur: ogni matrice quadrata complessa si scrive come $A = QTQ^*$ con $Q$ unitaria e $T$ triangolare superiore, e $\lVert A \rVert_F^2 = \sum |\lambda_j|^2 + \sum_{j < k} |t_{jk}|^2$.
- Un operatore è normale quando $T^*T = TT^*$. Ciò vale esattamente quando $\lVert Tv \rVert = \lVert T^*v \rVert$ per ogni $v$, ed esattamente quando le parti $A$ e $B$ di $T = A + iB$ commutano.
- Il teorema spettrale complesso: un operatore ammette una base ortonormale di autovettori esattamente quando è normale. Allora $T = \lambda_1P_1 + \dots + \lambda_mP_m$ con proiezioni ortogonali $P_j$.
- L'immagine numerica di un operatore normale è il poligono convesso avente come vertici gli autovalori.
- Un operatore normale reale ammette una base ortonormale in cui la sua matrice ha numeri reali e blocchi $\begin{pmatrix} a & -b \\ b & a \end{pmatrix}$ sulla diagonale.
- Una famiglia commutante di operatori normali ammette una base ortonormale di autovettori. Una matrice normale può essere diagonalizzata mediante la matrice hermitiana $A + cB$ e il metodo di Jacobi.
- Un operatore è positivo quando è autoaggiunto e $\langle v, Tv \rangle \ge 0$. Ciò vale esattamente quando i suoi autovalori sono almeno 0, ed esattamente quando $T = R^*R$. Un operatore positivo ammette una sola radice quadrata positiva $\sqrt T$.
- Decomposizione polare: $T = U\sqrt{T^*T}$ con $U$ unitario. Il fattore positivo è unico, e $U$ è unico quando $T$ è invertibile.
- La SVD di un operatore: $Tv = \sum_k \sigma_k\langle e_k, v \rangle f_k$ con basi ortonormali $e_k$ e $f_k$ e i valori singolari $\sigma_k$.
- Il metodo di Newton $X \leftarrow \frac12(X + X^{-*})$ converge al fattore polare unitario e, nelle fasi finali, il numero di cifre esatte raddoppia ad ogni passo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\sqrt{T}$ | la radice quadrata positiva di un operatore positivo | @sec:spec-positive |
| $\lVert A \rVert_F$ | la norma di Frobenius di una matrice | @sec:spec-schur |
