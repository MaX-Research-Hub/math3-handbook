---
title: Riepilogo
source: content/G7-algebraic-varieties/06-plane-curves/summary.md
source_hash: "1f257b91"
translator: agent
reviewed_by: ""
---

- Una curva algebrica piana è una forma non nulla $F$ a meno di un fattore costante, e sono ammessi fattori ripetuti (@def:pcrv-curve). Le curve di grado $d$ formano uno spazio proiettivo di dimensione $\frac{1}{2}d(d + 3)$.
- La parte più bassa dell'equazione in $p$ dà la molteplicità $m_p(F)$ e le rette tangenti (@def:pcrv-multiplicity). Non dipendono dalle coordinate (@prop:pcrv-invariant).
- Un punto è liscio su $F$ se $m_p(F) = 1$. Allora il suo anello locale è un anello di valutazione discreta, e ogni retta per $p$ eccetto la tangente dà un uniformizzante (@thm:pcrv-dvr).
- Una retta per $p$ incontra $F$ in $p$ con ordine almeno $m_p(F)$, e con ordine maggiore esattamente quando è una retta tangente (@prop:pcrv-lines).
- Se $\operatorname{char} k \ne 2$, un punto doppio su una componente senza fattori ripetuti è formalmente equivalente all'origine su $y^2 = x^{n + 1}$ per esattamente un $n \ge 1$ (@thm:pcrv-double-points). Il numero $n$ viene dal completamento del quadrato.
- Se $2(d - 1) \ne 0$ in $k$, i flessi sono i punti lisci dove l'hessiana è $0$ (@thm:pcrv-hessian). Una curva liscia di grado almeno $3$ ha allora un flesso (@cor:pcrv-flex).
- Se $\operatorname{char} k \ne 2, 3$, ogni cubica irriducibile è $y^2z = x^3 + axz^2 + bz^3$ in coordinate opportune, ed è liscia esattamente quando $4a^3 + 27b^2 \ne 0$. A meno di coordinate c'è una sola cubica irriducibile con un nodo e una sola con una cuspide (@thm:pcrv-cubics).
- Un punto di molteplicità $m$ impone $\frac{1}{2}m(m + 1)$ condizioni. Per più punti questo è un limite superiore (@prop:pcrv-conditions).
- Una curva irriducibile di grado $d$ con un punto di molteplicità $d - 1$ è razionale (@prop:pcrv-monoid).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $m_p(F)$, $m_p(f)$ | la molteplicità del punto $p$ sulla curva | @sec:pcrv-multiplicity |
| $\operatorname{ord}_p(G)$ | l'ordine di una funzione o di una forma in un punto liscio $p$ di una curva | @sec:pcrv-order |
| $A_n$ | il tipo di un punto doppio che sembra $y^2 = x^{n + 1}$ | @sec:pcrv-double |
| $H(F)$, $h_F$ | la matrice delle derivate seconde di $F$, e il suo determinante | @sec:pcrv-hessian |
| $S_d$ | lo spazio delle forme di grado $d$ in $x, y, z$, con $0$ | @sec:pcrv-systems |
