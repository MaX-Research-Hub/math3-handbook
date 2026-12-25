---
title: Riepilogo
source: content/A1-linear-algebra/03-matrices/summary.md
source_hash: "73d3a9aa"
translator: agent
reviewed_by: ""
---

- Una matrice $A$ di tipo $m \times n$ è una tabella di numeri e agisce su $\mathbb{R}^n$. Il vettore $A\mathbf{x}$ è la combinazione delle colonne di $A$ con le componenti di $\mathbf{x}$ come pesi. Le colonne sono le immagini di $\mathbf{e}_1, \dots, \mathbf{e}_n$, quindi determinano l'applicazione.
- Rotazioni, riflessioni, scorrimenti, dilatazioni e proiezioni del piano sono matrici. Ciascuna mantiene le linee della griglia dritte, parallele e equidistanti.
- Il prodotto $AB$ è la matrice di «prima $B$, poi $A$» (@thm:product-composition). Le sue colonne sono $A\mathbf{b}_j$, e si può calcolare anche per componenti, per righe, o come somma di colonne per righe. In generale $AB \neq BA$.
- Una matrice quadrata $A$ è invertibile quando esiste una $B$ tale che $AB = BA = I$. Per le matrici quadrate una delle due equazioni basta (@thm:one-sided-inverse). L'inversa di un prodotto è $(AB)^{-1} = B^{-1}A^{-1}$, nell'ordine inverso.
- Ogni operazione per righe è un prodotto per una matrice elementare a sinistra. Una matrice quadrata è invertibile esattamente quando è un prodotto di matrici elementari, esattamente quando la sua forma a scala ridotta è $I$, e il metodo di Gauss-Jordan su $[\,A \;\, I\,]$ calcola l'inversa.
- La trasposta trasforma le righe in colonne, e $(AB)^{\mathsf T} = B^{\mathsf T}A^{\mathsf T}$. La matrice $A^{\mathsf T}A$ è simmetrica per ogni $A$.
- Le matrici si possono dividere in blocchi e moltiplicare blocco per blocco, quando i tagli combaciano. I prodotti a blocchi sfruttano bene la memoria del calcolatore.
- Se l'eliminazione non richiede scambi di righe, allora $A = LU$, con i moltiplicatori in $L$ e il risultato dell'eliminazione in $U$. Con gli scambi di righe, $PA = LU$. Una fattorizzazione risolve molti sistemi, ciascuno con due sistemi triangolari.
- L'elemento $(i, j)$ di $A^k$, dove $A$ è la matrice di adiacenza di un grafo, conta le passeggiate di lunghezza $k$ da $i$ a $j$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $AB$ | il prodotto tra matrici, prima $B$ e poi $A$ | @sec:product |
| $I_n$ | la matrice identità $n \times n$ | @sec:product |
| $I$ | la matrice identità, quando la sua dimensione è chiara | @sec:product |
| $A^{-1}$ | l'inversa di $A$ | @sec:inverses |
| $P_{ij}$ | la matrice elementare che scambia le righe $i$ e $j$ | @sec:elementary-matrices |
| $D_i(c)$ | la matrice elementare che moltiplica la riga $i$ per $c \neq 0$ | @sec:elementary-matrices |
| $E_{ij}(c)$ | la matrice elementare di $R_i \to R_i + cR_j$ | @sec:elementary-matrices |
| $A^{\mathsf T}$ | la trasposta di $A$ | @sec:transpose |
