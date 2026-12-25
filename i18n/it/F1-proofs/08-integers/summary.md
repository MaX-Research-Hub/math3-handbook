---
title: Riepilogo
source: content/F1-proofs/08-integers/summary.md
source_hash: "2eb615f8"
translator: agent
reviewed_by: ""
---

- Gli interi $\mathbb{Z}$ soddisfano le regole dell'aritmetica (@def:integers) e dell'ordine (@def:int-order), insieme al principio del buon ordinamento. Da queste regole seguono $a \cdot 0 = 0$, $(-a)(-b) = ab$, la cancellazione di un fattore non nullo e le regole delle disuguaglianze.
- L'intero $a$ divide $b$, si scrive $a \mid b$, se $b = ak$ per un intero $k$ (@def:divides). Un divisore comune di $b$ e $c$ divide ogni combinazione intera $bx + cy$ (@prop:divides-rules).
- Per $b > 0$ ogni intero $a$ si scrive come $a = qb + r$ con $q$ e $0 \leq r < b$ unici (@thm:division-algorithm). Il principio del buon ordinamento dimostra l'esistenza, e la condizione su $r$ dà l'unicità.
- Il massimo comun divisore di $a$ e $b$ è il loro più grande divisore comune (@def:gcd). Poiché $\gcd(a, b) = \gcd(b, a \bmod b)$ (@lem:gcd-step), l'algoritmo di Euclide lo trova (@thm:euclid-algorithm), e due passi dimezzano i numeri (@prop:div-euclid-halving).
- Identità di Bézout: esistono interi $x$ e $y$ tali che $ax + by = \gcd(a, b)$, e il massimo comun divisore è la più piccola combinazione intera positiva (@thm:bezout). L'algoritmo esteso trova $x$ e $y$ (@alg:extended-euclid).
- L'equazione $ax + by = c$ ha soluzioni intere se e solo se $\gcd(a, b) \mid c$ (@prop:div-linear-solvable).
- Due interi coprimi hanno massimo comun divisore 1 (@def:coprime). Se $a \mid bc$ e $\gcd(a, b) = 1$, allora $a \mid c$ (@lem:div-coprime-divides).
- Ogni multiplo comune è un multiplo del minimo comune multiplo (@prop:div-lcm-divides), e $\gcd(a, b) \operatorname{lcm}(a, b) = ab$ per $a, b > 0$ (@prop:gcd-times-lcm).
- Per una base $b \geq 2$, ogni $n \geq 1$ ha esattamente una rappresentazione in base $b$, $n = (d_k \dots d_0)_b$ (@prop:base-representation-unique). Le divisioni ripetute trovano le cifre da destra, e la regola di Horner trasforma le cifre nel numero.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{Z}$ | l'insieme degli interi | @sec:integer-rules |
| $a \mid b$ | $a$ divide $b$ | @sec:divisibility |
| $a \nmid b$ | $a$ non divide $b$ | @sec:divisibility |
| $a \bmod b$ | il resto della divisione di $a$ per $b$ | @sec:division-algorithm |
| $\gcd(a, b)$ | il massimo comun divisore di $a$ e $b$ | @sec:gcd |
| $\operatorname{lcm}(a, b)$ | il minimo comune multiplo di $a$ e $b$ | @sec:bezout |
| $(d_k \dots d_0)_b$ | il numero con cifre $d_k, \dots, d_0$ in base $b$ | @sec:base-representation |
