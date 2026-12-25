---
title: Riepilogo
source: content/A1-linear-algebra/07-determinants/summary.md
source_hash: "bec1ac35"
translator: agent
reviewed_by: ""
---

- L'area con segno del parallelogramma su $(a, b)$ e $(c, d)$ è $ad - bc$. Il suo segno indica se il secondo lato segue il primo nell'ordine antiorario. Il prodotto misto dà allo stesso modo il volume con segno di un parallelepipedo.
- Una funzione determinante è lineare in ogni riga, vale 0 quando due righe sono uguali e vale 1 su $I$. Esiste una e una sola funzione di questo tipo per ogni dimensione $n$ (@thm:det-unique), ed è $\det$.
- Lo scambio di due righe cambia il segno di $\det A$. La moltiplicazione di una riga per $c$ moltiplica $\det A$ per $c$. L'aggiunta di un multiplo di una riga a un'altra non cambia $\det A$.
- Il determinante di una matrice triangolare è il prodotto degli elementi diagonali. Quindi l'eliminazione calcola $\det A$ come $\pm$ il prodotto dei pivot, con il segno determinato dal numero di scambi, in circa $\tfrac13 n^3$ moltiplicazioni.
- Il determinante è una somma di $n!$ termini, uno per ogni permutazione, ciascuno con il segno della propria permutazione (@thm:det-formula). Da questa formula segue che $\det A^{\mathsf T} = \det A$, quindi ogni regola sulle righe vale anche per le colonne.
- Lo sviluppo per cofattori scrive $\det A$ lungo una qualsiasi riga o colonna con determinanti di dimensione $n - 1$, con la disposizione a scacchiera dei segni. È utile per matrici con molti zeri e per le dimostrazioni, ma il suo costo cresce come $n!$.
- Una matrice quadrata è invertibile esattamente quando $\det A \neq 0$. La regola del prodotto $\det AB = \det A \det B$ vale per tutte le matrici quadrate della stessa dimensione, e $\det A^{-1} = 1/\det A$.
- L'aggiunta dà $A^{-1} = \operatorname{adj} A / \det A$, e la regola di Cramer dà ogni incognita come quoziente di due determinanti. Entrambi sono formule utili per le dimostrazioni e per sistemi piccoli; l'eliminazione è più veloce e più accurata per quelli grandi.
- Una matrice $A$ moltiplica tutte le aree o tutti i volumi per $|\det A|$, e conserva l'orientamento esattamente quando $\det A > 0$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\det A$ | il determinante della matrice quadrata $A$ | @sec:three-rules |
| $\operatorname{sgn} \sigma$ | il segno della permutazione $\sigma$ | @sec:permutations |
| $M_{ij}$ | il minore di $A$ rispetto alla riga $i$ e alla colonna $j$ | @sec:cofactors |
| $C_{ij}$ | il cofattore $(-1)^{i+j} M_{ij}$ | @sec:cofactors |
| $\operatorname{adj} A$ | l'aggiunta di $A$, la trasposta della matrice dei cofattori | @sec:cramer |
| $\operatorname{vol} S$ | il volume di una regione $S$, oppure la sua area nel piano | @sec:volume-scaling |
