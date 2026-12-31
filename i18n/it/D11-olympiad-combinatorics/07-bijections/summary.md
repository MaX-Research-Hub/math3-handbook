---
title: Riepilogo
source: content/D11-olympiad-combinatorics/07-bijections/summary.md
source_hash: "256d2930"
translator: agent
reviewed_by: ""
---

- Una biiezione dimostra che due insiemi hanno la stessa cardinalità, e un'applicazione $k$ a 1 dimostra $\lvert A \rvert = k \lvert B \rvert$. Le composizioni di $n$ in $k$ parti corrispondono agli insiemi di $k - 1$ spazi tra $n$ punti (@ex:bij-compositions). Nelle lampade dell'IMO 2008, un'applicazione $2^{k-n}$ a 1 dà $N = 2^{k-n} M$ senza calcolare $N$ né $M$ (@prop:bij-lamps).
- I cammini di Dyck, gli alberi binari, i modi di mettere le parentesi e le triangolazioni sono un unico oggetto in quattro forme. Il triangolo sulla base di un poligono è la radice dell'albero, e le diagonali portano i prodotti della parentesizzazione.
- Gli interi al più 1 disposti attorno a una circonferenza con somma $k \ge 1$ hanno esattamente $k$ punti di partenza buoni (@thm:bij-cycle-lemma). Così $\frac{a - b}{a + b} \binom{a+b}{a}$ parole con $a$ lettere $+1$ e $b$ lettere $-1$ hanno solo somme parziali positive (@prop:bij-good-words), e $C_n = \binom{2n+1}{n}/(2n + 1)$ (@ex:bij-catalan-rotation).
- Un'involuzione che inverte il segno fuori dai suoi punti fissi lascia solo i punti fissi in una somma alternata (@lem:bij-involution). Aggiungere o togliere un elemento dimostra le somme alternate di coefficienti binomiali (@ex:bij-partial-alternating), e aggiungere o togliere l'indice minore dimostra il principio di inclusione-esclusione e la formula per $D_n$.
- Due tipi di dismutazioni, secondo la lunghezza del ciclo che passa per $n$, danno $D_n = (n - 1)(D_{n-1} + D_{n-2})$ (@prop:bij-derangement-recurrence).
- Separare le parti e unire le parti uguali secondo le cifre in base $k$ dei loro numeri è una biiezione tra partizioni senza parti divisibili per $k$ e partizioni senza parti ripetute $k$ o più volte (@thm:bij-glaisher).
- La mossa di Franklin tra la base e la pendenza di un diagramma è un'involuzione che inverte il segno sulle partizioni in parti distinte. Solo le partizioni dei numeri pentagonali $j (3j \mp 1)/2$ le resistono, quindi $e(n) - o(n)$ è $(-1)^j$ oppure 0 (@thm:bij-pentagonal).
- Un'iniezione dimostra una disuguaglianza, e un elemento che non è tra i suoi valori rende la disuguaglianza stretta. Spostare il primo numero accanto al suo partner dimostra che la maggior parte delle permutazioni dell'IMO 1989 ha la proprietà P (@prop:bij-imo1989).
- Una traslazione suddivide un insieme in orbite. Quando ogni orbita ha $p$ elementi e contiene un elemento buono, il conteggio è una divisione. Questo dà $\frac1p \bigl( \binom{2p}{p} - 2 \bigr) + 2$ sottoinsiemi nell'IMO 1995 (@prop:bij-imo1995).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $e(n)$ | il numero di partizioni di $n$ in un numero pari di parti distinte | @sec:bij-partitions |
| $o(n)$ | il numero di partizioni di $n$ in un numero dispari di parti distinte | @sec:bij-partitions |
