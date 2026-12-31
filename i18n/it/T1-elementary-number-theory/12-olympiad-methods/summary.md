---
title: Riepilogo
source: content/T1-elementary-number-theory/12-olympiad-methods/summary.md
source_hash: "77e0f54b"
translator: agent
reviewed_by: ""
---

- Se $p \mid a^n - 1$, allora l'ordine di $a$ modulo $p$ divide $n$ e $p - 1$ (@prop:oly-order-divides). Con il più piccolo fattore primo di $n$, questo mostra che $n \mid 2^n - 1$ solo per $n = 1$ (@prop:oly-n-divides-2n).
- Per un primo dispari $p$ con $p \mid a - b$ e $p \nmid ab$, vale $v_p(a^n - b^n) = v_p(a - b) + v_p(n)$ (@thm:oly-lte). Per $p = 2$ e $n$ pari si aggiunge il termine $v_2(a + b) - 1$ (@thm:oly-lte-two).
- Il salto di Viète sostituisce una radice di un'equazione di secondo grado con l'altra e scende a una soluzione piccola (@def:oly-vieta-jump). Dimostra che $(x^2 + y^2)/(xy + 1)$ è un quadrato quando è un intero (@prop:oly-imo1988), e costruisce tutte le terne di Markov a partire da $(1, 1, 1)$ (@thm:oly-markov-tree).
- $a^n - b^n$ ha un fattore primo che non divide nessun $a^k - b^k$ precedente, eccetto per $2^6 - 1$ e per $n = 2$ con $a + b$ potenza di 2 (@thm:oly-zsigmondy). I fattori primi di $\Phi_n(a)$ che non sono primitivi si riducono al più grande fattore primo di $n$, che compare una volta sola (@prop:oly-zsigmondy-weak).
- Un buon modulo fa assumere alle potenze pochi valori: quadrati modulo 8, quarte potenze modulo 16, cubi modulo 7 e 9 (@prop:oly-cubes-mod-9). Una congruenza non può escludere un'equazione che ha soluzioni; allora la scomposizione e le stime completano la dimostrazione.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Phi_n(x)$ | il polinomio ciclotomico $n$-esimo | @sec:oly-zsigmondy |
