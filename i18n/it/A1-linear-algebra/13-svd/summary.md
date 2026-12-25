---
title: Riepilogo
source: content/A1-linear-algebra/13-svd/summary.md
source_hash: "a7d4d04e"
translator: agent
reviewed_by: ""
---

- Ogni matrice reale $m \times n$ trasforma la sfera unitaria in un ellissoide, eventualmente appiattito. Le lunghezze dei suoi semiassi sono i valori singolari $\sigma_1 \ge \sigma_2 \ge \dots$, cioè le radici quadrate degli autovalori di $A^{\mathsf T}A$ (@prop:ellipse).
- La decomposizione ai valori singolari $A = U\Sigma V^{\mathsf T}$ esiste per ogni matrice, con $U$ e $V$ ortogonali (@thm:svd). Le colonne di $V$ sono autovettori di $A^{\mathsf T}A$, e $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$. Ogni applicazione lineare è una rotazione o riflessione, una dilatazione lungo gli assi, e un'altra rotazione o riflessione.
- Il rango è il numero di valori singolari positivi, e le colonne di $U$ e $V$ sono basi ortonormali dei quattro sottospazi, accoppiati da $A\mathbf{v}_i = \sigma_i\mathbf{u}_i$ (@thm:svd-rank).
- $A$ è una somma di $r$ pezzi di rango uno, $\sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T}$. Tenere i primi $k$ pezzi dà la migliore approssimazione di rango $k$ nella norma spettrale e nella norma di Frobenius (@thm:eckart-young).
- La norma spettrale è $\sigma_1$, la norma di Frobenius è $\sqrt{\sigma_1^2 + \dots + \sigma_p^2}$, e $|\det A| = \sigma_1\cdots\sigma_n$ per $A$ quadrata (@thm:norm-sigma).
- Il numero di condizionamento $\kappa(A) = \sigma_1/\sigma_n$ dice al massimo di quanto può crescere un errore relativo in $\mathbf{b}$ nella soluzione di $A\mathbf{x} = \mathbf{b}$. In `float64` si perdono circa $\log_{10}\kappa$ cifre su 16. Formare $A^{\mathsf T}A$ fa diventare $\kappa$ il suo quadrato.
- La pseudoinversa $A^{+} = V\Sigma^{+}U^{\mathsf T}$ inverte i valori singolari positivi. $A^{+}\mathbf{b}$ è la soluzione ai minimi quadrati di norma minima di $A\mathbf{x} = \mathbf{b}$ (@thm:pseudoinverse).
- I buoni programmi non formano mai $A^{\mathsf T}A$. Il metodo di Jacobi unilaterale ruota le colonne di $A$ finché non sono ortogonali e trova i valori singolari piccoli con piena precisione relativa.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\sigma_i$ | il valore singolare numero $i$ di una matrice, in ordine decrescente | @sec:circle-to-ellipse |
| $\Sigma$ | la matrice dei valori singolari nella SVD | @sec:decomposition |
| $\lVert A \rVert$ | la norma spettrale di una matrice, il suo valore singolare massimo | @sec:norms |
| $\lVert A \rVert_F$ | la norma di Frobenius di una matrice, la radice quadrata della somma dei quadrati dei suoi elementi | @sec:norms |
| $\kappa(A)$ | il numero di condizionamento di una matrice invertibile, il rapporto tra il suo valore singolare massimo e quello minimo | @sec:norms |
| $A^{+}$ | la pseudoinversa di una matrice | @sec:pseudoinverse |
