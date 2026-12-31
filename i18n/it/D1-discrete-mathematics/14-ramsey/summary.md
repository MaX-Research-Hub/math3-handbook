---
title: Riepilogo
source: content/D1-discrete-mathematics/14-ramsey/summary.md
source_hash: "6208151d"
translator: agent
reviewed_by: ""
---

- Una colorazione degli archi di $K_n$ con $r$ colori è una funzione qualsiasi dagli archi a $\{1, \dots, r\}$, senza condizioni sui vertici. Un insieme di vertici è monocromatico se tutti gli archi interni a esso hanno lo stesso colore (@def:monochromatic).
- Ogni colorazione degli archi di $K_6$ con due colori contiene un triangolo monocromatico, e il pentagono con il pentagramma mostra che $K_5$ non basta (@thm:r33, @ex:ram-k5).
- Il numero di Ramsey $R(s, t)$ è il più piccolo $n$ tale che ogni colorazione in rosso e blu di $K_n$ contiene un $K_s$ rosso o un $K_t$ blu (@def:ramsey-number). Nei grafi: una clique di dimensione $s$ o un insieme indipendente di dimensione $t$.
- La partizione in un vertice (@lem:ram-split) dimostra che i numeri esistono (@thm:ramsey-finite) e dà $R(s, t) \le R(s - 1, t) + R(s, t - 1)$ e $R(s, t) \le \binom{s + t - 2}{s - 1}$, quindi $R(k, k) < 4^{k-1}$ (@thm:ramsey-upper-bound).
- I valori esatti sono rari: $R(3, 3) = 6$, $R(3, 4) = 9$, $R(4, 4) = 18$, $R(4, 5) = 25$, e $43 \le R(5, 5) \le 46$ (@fig:ramsey-table).
- La fusione di due colori in uno dimostra il teorema di Ramsey per $r$ colori (@thm:ram-multicolor). Per i triangoli, $R(3, 3, 3) = 17$ (@prop:ram-r333).
- Il conteggio delle colorazioni dimostra $R(k, k) > 2^{k/2}$ senza una costruzione: la maggior parte delle colorazioni di $K_n$ è buona quando $n \le 2^{k/2}$ (@thm:erdos-lower-bound).
- Teorema di Schur: ogni colorazione di $\{1, \dots, R_r(3) - 1\}$ con $r$ colori contiene $x$, $y$ e $x + y$ dello stesso colore. La dimostrazione colora l'arco $\{i, j\}$ con il colore di $|i - j|$ (@thm:schur).
- Ogni colorazione delle coppie di $\mathbb{N}$ con due colori contiene un insieme monocromatico infinito (@prop:ramsey-infinite-pairs). La dimostrazione usa due volte il principio dei cassetti infinito.
- Il teorema di van der Waerden garantisce progressioni aritmetiche monocromatiche in ogni colorazione di un intervallo sufficientemente lungo (@thm:van-der-waerden).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R(s, t)$ | il numero di Ramsey $R(s, t)$, il più piccolo $n$ tale che ogni colorazione in rosso e blu degli archi di $K_n$ contiene un $K_s$ rosso o un $K_t$ blu | @sec:ramsey-numbers |
