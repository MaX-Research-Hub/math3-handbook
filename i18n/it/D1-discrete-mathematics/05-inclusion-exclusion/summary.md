---
title: Riepilogo
source: content/D1-discrete-mathematics/05-inclusion-exclusion/summary.md
source_hash: "12e724bc"
translator: agent
reviewed_by: ""
---

- Per due insiemi, $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ (@prop:ie-two-sets), e per tre insiemi serve anche l'intersezione tripla (@prop:ie-three-sets). Le intersezioni vanno calcolate con attenzione: i multipli comuni di 4 e 6 sono i multipli di 12.
- Il principio di inclusione-esclusione conta gli elementi che non hanno nessuna delle $n$ proprietà come $\sum_J (-1)^{\lvert J \rvert} \lvert A_J \rvert$ (@thm:inclusion-exclusion). La dimostrazione conta ogni elemento: uno con $m \ge 1$ proprietà contribuisce con $(1 - 1)^m = 0$. Quando $\lvert A_J \rvert$ dipende solo da $\lvert J \rvert$, la somma ha $n + 1$ termini (@cor:ie-symmetric).
- Le dismutazioni di $[n]$, cioè le permutazioni senza punti fissi (@def:derangement), sono in numero $D_n = n! \sum_{k=0}^{n} (-1)^k / k!$ (@thm:derangement-count), e $D_n = n D_{n-1} + (-1)^n$. Esattamente $\binom{n}{k} D_{n-k}$ permutazioni hanno $k$ punti fissi. Nel collegamento con N1, $D_n / n!$ tende a $1/e$.
- Le suriezioni da un insieme di $n$ elementi a un insieme di $k$ elementi sono in numero $\operatorname{Sur}(n, k) = \sum_j (-1)^j \binom{k}{j} (k-j)^n$ (@def:surjection-count, @thm:surjection-count), e $\operatorname{Sur}(n, k) = k! \, S(n, k)$, dove $S(n, k)$ conta le partizioni in $k$ blocchi non vuoti (@prop:ie-stirling-formula).
- La funzione phi di Eulero $\varphi(n)$ conta gli $m \in [n]$ con $\gcd(m, n) = 1$ (@def:euler-phi), e $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$ con il prodotto esteso ai primi che dividono $n$ (@thm:totient-formula). Un crivello calcola $\varphi(m)$ per tutti gli $m \le n$ in una volta sola (@alg:totient-sieve).
- Se la somma alternata si interrompe dopo il termine $(-1)^t S_t$, è una stima dall'alto per $t$ pari e una stima dal basso per $t$ dispari (@thm:bonferroni). Il caso $t = 1$ è la stima dell'unione.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $D_n$ | il numero dle dismutazioni di $[n]$ | @sec:derangements |
| $\operatorname{Sur}(n, k)$ | il numero di suriezioni da un insieme di $n$ elementi a un insieme di $k$ elementi | @sec:surjections |
