---
title: Riepilogo
source: content/A1-linear-algebra/10-orthogonality/summary.md
source_hash: "9139f6e9"
translator: agent
reviewed_by: ""
---

- Un prodotto interno è simmetrico, lineare in ogni argomento e positivo. Il prodotto scalare standard, i prodotti pesati e l'integrale $\int f g$ sono prodotti interni. Ogni prodotto interno definisce lunghezze, distanze e angoli, e per esso valgono la disuguaglianza di Cauchy-Schwarz e la disuguaglianza triangolare.
- L'ortogonalità dipende dal prodotto interno. Un insieme ortogonale di vettori non nulli è linearmente indipendente (@thm:orthogonal-independent).
- In una base ortonormale le coordinate di $\mathbf{v}$ sono i prodotti interni $\langle \mathbf{v}, \mathbf{q}_i \rangle$, e lunghezze e prodotti interni si calcolano dalle coordinate tramite il prodotto scalare. Una matrice $Q$ ha colonne ortonormali esattamente quando $Q^{\mathsf T}Q = I$.
- Il complemento ortogonale $W^{\perp}$ è un sottospazio. Per una matrice, $N(A) = C(A^{\mathsf T})^{\perp}$ e $N(A^{\mathsf T}) = C(A)^{\perp}$. In uno spazio di dimensione finita $V = W \oplus W^{\perp}$, $\dim W + \dim W^{\perp} = \dim V$ e $(W^{\perp})^{\perp} = W$.
- La proiezione ortogonale $\mathbf{p}$ di $\mathbf{b}$ su $W$ appartiene a $W$, e $\mathbf{b} - \mathbf{p}$ appartiene a $W^{\perp}$. È $\sum \langle \mathbf{b}, \mathbf{q}_i \rangle \mathbf{q}_i$ per una base ortonormale di $W$, e $A\hat{\mathbf{x}}$ con $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ per $W = C(A)$.
- La proiezione è il punto di $W$ più vicino a $\mathbf{b}$ (@thm:best-approximation). La matrice di proiezione $P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ soddisfa $P^2 = P = P^{\mathsf T}$.
- Il processo di Gram-Schmidt trasforma vettori linearmente indipendenti in vettori ortonormali con gli stessi sottospazi generati, procedendo un vettore alla volta. Quindi ogni spazio con prodotto interno di dimensione finita ammette una base ortonormale.
- Una matrice a colonne linearmente indipendenti si scrive come $A = QR$ in un solo modo, con colonne ortonormali in $Q$ e $R$ triangolare superiore a diagonale positiva.
- Una matrice ortogonale conserva lunghezze, prodotti interni e angoli, ha $Q^{-1} = Q^{\mathsf T}$ e $\det Q = \pm 1$. Nel piano è una rotazione o una riflessione.
- Una riflessione di Householder $I - 2\mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$ manda $\mathbf{x}$ in $\mp\lVert \mathbf{x} \rVert\mathbf{e}_1$. Una sequenza di queste riflessioni produce $A = QR$ con una $Q$ ortogonale fino all'ultima cifra, mentre Gram-Schmidt perde l'ortogonalità quando le colonne di $A$ sono quasi linearmente dipendenti.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\langle \mathbf{u}, \mathbf{v} \rangle$ | il prodotto interno di $\mathbf{u}$ e $\mathbf{v}$ | @sec:inner-products |
| $W^{\perp}$ | il complemento ortogonale del sottospazio $W$ | @sec:complements |
| $P$ | la matrice di proiezione su un sottospazio | @sec:projections |
| $Q$ | una matrice a colonne ortonormali | @sec:gram-schmidt |
| $R$ | il fattore triangolare superiore in $A = QR$ | @sec:gram-schmidt |
| $H$ | una riflessione di Householder | @sec:householder |
