---
title: Riepilogo
source: content/T1-elementary-number-theory/06-sums-of-squares/summary.md
source_hash: "8ea9e35c"
translator: agent
reviewed_by: ""
---

- Un primo dispari è somma di due quadrati esattamente quando è $\equiv 1 \pmod 4$ (@thm:sqs-two-squares-prime). Una dimostrazione usa il lemma di Thue (@thm:sqs-thue) e una radice quadrata di $-1$; la dimostrazione di Zagier usa un'involuzione (@prop:sqs-zagier-involution).
- L'identità di Brahmagupta-Fibonacci (@prop:sqs-brahmagupta) dà il criterio: $n$ è somma di due quadrati esattamente quando ogni primo $q \equiv 3 \pmod 4$ vi compare con esponente pari (@thm:sqs-two-squares). Il numero di rappresentazioni è $r_2(n) = 4 \sum_{d \mid n} \chi(d)$ (@prop:sqs-r2).
- Gli interi gaussiani ammettono divisione con resto (@prop:sqs-gaussian-division), l'algoritmo di Euclide e la fattorizzazione unica. I loro primi sono $1 + i$, i primi $q \equiv 3 \pmod 4$ e i fattori $a \pm bi$ dei primi $p \equiv 1 \pmod 4$ (@thm:sqs-gaussian-primes). Un MCD di $p$ e $a + i$ scrive $p$ come $x^2 + y^2$ in modo rapido (@alg:sqs-two-squares).
- Ogni intero non negativo è somma di quattro quadrati (@thm:sqs-four-squares), per l'identità di Eulero (@prop:sqs-euler-identity) e discesa. I numeri $4^a(8b + 7)$ non sono somma di tre quadrati (@prop:sqs-three-squares-obstruction), e tutti gli altri sì (@prop:sqs-three-squares).
- Nel problema di Waring, $g(2) = 4$, $g(3) = 9$ e $g(4) = 19$, e $g(k)$ è finito per ogni $k$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $r_2(n)$ | il numero di coppie di interi $(x, y)$ con $x^2 + y^2 = n$ | @sec:sqs-two-all |
| $\chi(d)$ | 0 per $d$ pari, 1 per $d \equiv 1 \pmod 4$ e $-1$ per $d \equiv 3 \pmod 4$ | @sec:sqs-two-all |
| $\mathbb{Z}[i]$ | l'anello degli interi gaussiani $a + bi$ | @sec:sqs-gaussian |
| $N(\alpha)$ | la norma $a^2 + b^2$ di un intero gaussiano $a + bi$ | @sec:sqs-gaussian |
| $r_4(n)$ | il numero di quadruple di interi la cui somma dei quadrati è $n$ | @sec:sqs-four |
| $g(k)$ | il più piccolo $s$ tale che ogni intero positivo sia somma di $s$ potenze di esponente $k$ | @sec:sqs-three-waring |
