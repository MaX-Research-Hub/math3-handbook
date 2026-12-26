---
title: Riepilogo
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/summary.md
source_hash: "88fdad00"
translator: agent
reviewed_by: ""
---

- I polinomi su un campo si dividono con resto, e il resto ha grado minore del divisore (@prop:minp-division). L'algoritmo euclideo calcola il massimo comun divisore monico $g$ e i polinomi $s, t$ tali che $s a + t b = g$ (@prop:minp-bezout). Ogni polinomio di grado positivo è prodotto di polinomi irriducibili in modo unico, a meno dell'ordine e dei fattori costanti (@prop:minp-unique-factorization).
- Per un operatore $T$ e un polinomio $p$, l'operatore $p(T)$ sostituisce $x$ con $T$. L'applicazione $p \mapsto p(T)$ conserva somme e prodotti, quindi i polinomi in $T$ commutano tra loro, e i loro nuclei e immagini sono invarianti per $T$. Se $Tv = \lambda v$, allora $p(T) v = p(\lambda) v$, e gli autovalori di $p(T)$ sono i numeri $p(\lambda)$ (@prop:minp-spectral-mapping).
- I polinomi che annullano $T$ sono i multipli di un unico polinomio monico $m_T$, il polinomio minimo (@thm:minp-minimal-polynomial). Le sue radici sono gli autovalori di $T$. Il polinomio minimo $m_{T,v}$ di un vettore deriva dalla prima relazione lineare nella successione di Krylov $v, Tv, T^2 v, \dots$, e $m_T$ è il minimo comune multiplo degli $m_{T,v_i}$ rispetto a una base (@prop:minp-lcm).
- Teorema di Cayley-Hamilton: $\chi_T(T) = 0$ (@thm:minp-cayley-hamilton). Quindi $m_T$ divide $\chi_T$, e i due hanno gli stessi fattori irriducibili. La dimostrazione con l'aggiunta funziona su ogni anello commutativo. La sostituzione $\det(TI - T) = 0$ non è una dimostrazione.
- Se $m_T = p_1^{e_1} \cdots p_k^{e_k}$ con $p_i$ monici irriducibili distinti, allora $V$ è la somma diretta dei sottospazi invarianti $V_i = \ker p_i(T)^{e_i}$, e le proiezioni su di essi sono polinomi in $T$ forniti da Bézout (@thm:minp-primary-decomposition).
- Un operatore è diagonalizzabile esattamente quando il suo polinomio minimo si spezza in fattori di primo grado distinti (@thm:minp-diagonalizable). Il polinomio $m_T$ è privo di quadrati quando $\gcd(m_T, m_T') = 1$, condizione che l'algoritmo euclideo verifica senza calcolare le radici. Le restrizioni di un operatore diagonalizzabile ai sottospazi invarianti sono diagonalizzabili.
- Se $m_T$ si spezza, allora $T = S + N$ in un solo modo con $S$ diagonalizzabile, $N$ nilpotente e $SN = NS$, e $S$ e $N$ sono polinomi in $T$ (@thm:minp-jordan-chevalley). Allora $e^{tT} = e^{tS} e^{tN}$, e la serie per $e^{tN}$ si interrompe.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $F[x]$ | i polinomi in $x$ a coefficienti in un campo $F$ | @sec:minp-polynomials |
| $\gcd(a, b)$ | il massimo comun divisore monico di due polinomi | @sec:minp-polynomials |
| $m_T$ | il polinomio minimo di un operatore $T$ | @sec:minp-minimal-polynomial |
| $m_{T,v}$ | il polinomio minimo del vettore $v$ rispetto a $T$ | @sec:minp-minimal-polynomial |
