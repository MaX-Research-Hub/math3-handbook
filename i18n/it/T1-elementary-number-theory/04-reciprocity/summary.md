---
title: Riepilogo
source: content/T1-elementary-number-theory/04-reciprocity/summary.md
source_hash: "31ad5a27"
translator: agent
reviewed_by: ""
---

- Per primi dispari distinti $p$ e $q$, $\left(\frac{p}{q}\right) \left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$ (@thm:rcp-reciprocity). I due simboli coincidono tranne quando $p \equiv q \equiv 3 \pmod 4$. Con le leggi supplementari per $-1$ e 2, la legge calcola ogni simbolo di Legendre, e il fatto che $a$ sia un quadrato modulo $p$ dipende solo da $p$ modulo $4|a|$.
- Il lemma di Eisenstein scrive $\left(\frac{a}{p}\right)$ per $a$ dispari come $(-1)^T$ con $T = \sum_k \lfloor ka/p \rfloor$ (@thm:rcp-eisenstein). Le due somme per $p$ e $q$ contano i punti a coordinate intere sotto e sopra la diagonale di un rettangolo con $\frac{p-1}{2} \cdot \frac{q-1}{2}$ punti (@prop:rcp-lattice-count), il che dimostra la legge.
- La somma di Gauss $g = \sum_a \left(\frac{a}{p}\right) \zeta^a$ soddisfa $g^2 = \left(\frac{-1}{p}\right) p$ (@thm:rcp-gauss-sum-square). Elevare $g$ alla potenza $q$ in due modi, con polinomi modulo $q$ e modulo $\Phi_p$, dà una seconda dimostrazione.
- Il simbolo di Jacobi estende il simbolo di Legendre a moduli positivi dispari (@def:rcp-jacobi). Obbedisce alla stessa legge (@thm:rcp-jacobi-reciprocity), quindi l'@alg:rcp-jacobi lo calcola, insieme a ogni simbolo di Legendre, senza fattorizzazione, in circa lo stesso numero di passi dell'algoritmo di Euclide. Un simbolo di Jacobi uguale a 1 non dimostra che $a$ sia un quadrato (@pit:rcp-jacobi-not-square).
- La reciprocità stabilisce quali primi dividono $n^2 + 1$, $n^2 - 2$ e $n^2 + n + 1$ (@prop:rcp-primes-n2-plus-1), e dà il test di Pépin per i numeri di Fermat.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\left(\frac{a}{n}\right)$ | il simbolo di Jacobi di $a$ modulo un intero positivo dispari $n$, prodotto dei simboli di Legendre sui fattori primi di $n$ | @sec:rcp-jacobi |
| $\Phi_p(x)$ | il polinomio ciclotomico $1 + x + \dots + x^{p - 1}$ per un primo $p$, le cui radici sono le radici $p$-esime dell'unità diverse da 1 | @sec:rcp-gauss-sums |
