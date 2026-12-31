---
title: Riepilogo
source: content/D1-discrete-mathematics/08-partitions-stirling/summary.md
source_hash: "926121be"
translator: agent
reviewed_by: ""
---

- Una partizione di $[n]$ in $k$ blocchi suddivide $[n]$ in $k$ insiemi non vuoti senza ordine (@def:set-partition). Il loro numero è il numero di Stirling di seconda specie $S(n, k)$ (@def:stirling-second), e $S(n, k) = k \, S(n - 1, k) + S(n - 1, k - 1)$ (@thm:stirling-second-recurrence). Le suriezioni da $[n]$ su $[k]$ sono in numero $k! \, S(n, k)$.
- Le potenze si trasformano in fattoriali decrescenti con questi numeri: $x^n = \sum_k S(n, k) \, x^{\underline{k}}$ (@prop:powers-by-falling-factorials). Con l'identità della mazza da hockey si ottengono le somme di potenze.
- Il numero di Bell $B_n$ conta tutte le partizioni di $[n]$, e quindi tutte le relazioni di equivalenza su $[n]$ (@def:bell-number). Soddisfa $B_{n+1} = \sum_k \binom{n}{k} B_k$ (@prop:ptn-bell-recurrence), e il triangolo di Bell lo calcola con sole addizioni (@prop:ptn-bell-triangle).
- Ogni permutazione di un insieme finito suddivide l'insieme in cicli, e la sua decomposizione in cicli è unica a meno dell'ordine dei cicli e delle loro rotazioni (@def:cycle-decomposition, @thm:cycle-decomposition-unique). Le lunghezze dei cicli formano il tipo di ciclo, una partizione di un intero, cioè di $n$.
- Il numero di Stirling di prima specie $c(n, k)$ conta le permutazioni di $[n]$ con $k$ cicli (@def:stirling-first). Soddisfa $c(n, k) = (n - 1) \, c(n - 1, k) + c(n - 1, k - 1)$ (@thm:stirling-first-recurrence), e la riga $n$ ha somma $n!$.
- Il fattoriale crescente $x^{\overline{n}} = x (x + 1) \cdots (x + n - 1)$ (@def:rising-factorial) si sviluppa come $\sum_k c(n, k) \, x^k$ (@prop:ptn-rising-expansion). Con i segni, i due triangoli di numeri di Stirling sono inversi l'uno dell'altro (@rem:ptn-two-kinds).
- Le partizioni di $n$ in esattamente $k$ parti sono in numero $p_k(n)$, con $p_k(n) = p_{k-1}(n - 1) + p_k(n - k)$ (@prop:ptn-parts-recurrence). La partizione coniugata $\lambda'$ riflette il diagramma di Ferrers (@def:conjugate-partition). La coniugazione è una biiezione che scambia il numero delle parti con la parte maggiore (@thm:conjugate-partition).
- Con $k$ palline e $n$ scatole identiche i conteggi sono $S(k, n)$, $\sum_{j \le n} S(k, j)$, $p_n(k)$ e $\sum_{j \le n} p_j(k)$ (@prop:ptn-identical-boxes). Questi completano il metodo dei dodici modi. Dividi un conteggio per scatole etichettate per $n!$ solo quando ogni disposizione proviene da $n!$ funzioni (@pit:ptn-divide).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S(n, k)$ | il numero di Stirling di seconda specie, il numero di partizioni di un insieme di $n$ elementi in $k$ blocchi | @sec:set-partitions |
| $B_n$ | il numero di Bell, il numero di partizioni di un insieme di $n$ elementi | @sec:bell-numbers |
| $c(n, k)$ | il numero di permutazioni di $[n]$ con $k$ cicli | @sec:permutation-cycles |
| $x^{\overline{n}}$ | il fattoriale crescente, il prodotto degli $n$ fattori $x$, $x + 1$, fino a $x + n - 1$ | @sec:permutation-cycles |
| $p_k(n)$ | il numero di partizioni di $n$ in esattamente $k$ parti | @sec:partitions-by-parts |
| $\lambda'$ | la coniugata della partizione $\lambda$ | @sec:partitions-by-parts |
