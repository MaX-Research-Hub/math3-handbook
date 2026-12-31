---
title: Riepilogo
source: content/D1-discrete-mathematics/01-counting/summary.md
source_hash: "14fed16b"
translator: agent
reviewed_by: ""
---

- Un insieme finito $A$ ha cardinalità $n$ quando esiste una biiezione da $[n] = \{1, \dots, n\}$ a $A$ (@def:finite-count). Una biiezione conserva la cardinalità (@prop:cnt-same-size), ed è questo il fondamento di ogni conteggio del capitolo.
- La regola della somma: la cardinalità dell'unione di insiemi finiti disgiunti è la somma delle loro cardinalità (@thm:sum-rule). La regola del complementare conta ciò che un insieme esclude. Le sovrapposizioni e i casi mancanti sono i due errori più comuni.
- La regola del prodotto: $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$, e nella sua forma generale una successione di $k$ scelte, dove la scelta $i$-esima ha sempre $n_i$ opzioni, dà $n_1 n_2 \cdots n_k$ risultati (@thm:product-rule).
- Una parola di lunghezza $k$ su un alfabeto $A$ è un elemento di $A^k$ (@def:word). Esistono $n^k$ parole di lunghezza $k$ su $n$ lettere, e $\lvert B \rvert^{\lvert A \rvert}$ funzioni da $A$ a $B$ (@thm:count-functions).
- Un insieme di $n$ elementi ha $2^n$ sottoinsiemi (@thm:count-subsets), per la biiezione tra sottoinsiemi e parole binarie. Un programma li elenca contando da 0 a $2^n - 1$ in binario (@alg:enumerate-subsets).
- Una dimostrazione biiettiva mostra che due insiemi hanno la stessa cardinalità con una biiezione tra loro. Cambiare lo stato dell'elemento 1 mostra che $[n]$ ha tanti sottoinsiemi pari quanti dispari (@prop:cnt-even-odd).
- Il doppio conteggio conta un insieme di coppie per righe e per colonne, e le due somme coincidono (@thm:double-counting). Indica sempre l'insieme che entrambi i membri contano.
- Il conteggio delle strette di mano: la somma dei gradi è il doppio del numero di strette di mano (@prop:handshake-count), quindi il numero di persone con un grado dispari è pari.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $[n]$ | l'insieme $\{1, 2, \dots, n\}$ dei primi $n$ interi positivi | @sec:what-counting-means |
| $\lvert A \rvert$ | il numero di elementi di un insieme finito $A$ | @sec:what-counting-means |
| $A^{k}$ | l'insieme delle parole di lunghezza $k$ sull'alfabeto $A$ | @sec:functions-subsets-words |
| $B^{A}$ | l'insieme delle funzioni da $A$ a $B$ | @sec:functions-subsets-words |
| $\chi_{S}$ | la funzione indicatrice di un sottoinsieme $S$, con valore 1 su $S$ e 0 fuori da $S$ | @sec:functions-subsets-words |
| $\mathcal{P}(A)$ | l'insieme delle parti di $A$, l'insieme dei suoi sottoinsiemi | @sec:functions-subsets-words |
| $\lfloor x \rfloor$ | la parte intera di $x$, il più grande intero minore o uguale a $x$ | @sec:double-counting |
| $\deg(p)$ | il numero di strette di mano che coinvolgono $p$ | @sec:handshake-count |
