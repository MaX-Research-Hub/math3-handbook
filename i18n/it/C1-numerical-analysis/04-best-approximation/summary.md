---
title: Riepilogo
source: content/C1-numerical-analysis/04-best-approximation/summary.md
source_hash: "5ec2bc56"
translator: agent
reviewed_by: ""
---

- Una migliore approssimazione da un sottospazio di dimensione finita esiste sempre (@thm:bap-existence). È unica nella norma 2 (@prop:bap-unique-2-norm) e può non esserlo nella norma 1; nella norma del massimo è unica se si approssima con $\mathcal{P}_n$.
- Il metodo dei minimi quadrati con la base monomiale porta alla matrice di Hilbert, il cui numero di condizionamento cresce di un fattore di circa 30 per riga (@def:bap-hilbert, @fig:bap-hilbert). Una base ortogonale rende diagonali le equazioni normali (@eq:bap-ls-orth).
- I polinomi ortogonali soddisfano una ricorrenza a tre termini (@thm:bap-three-term) e i loro zeri sono reali, semplici e interni all'intervallo (@prop:bap-zeros-real). I polinomi di Legendre corrispondono al caso $w = 1$.
- $T_n(\cos \theta) = \cos n\theta$ definisce i polinomi di Chebyshev (@def:bap-chebyshev-t). Soddisfano $T_{n + 1} = 2x T_n - T_{n - 1}$ e $2^{1 - n} T_n$ ha la norma del massimo minima tra i polinomi monici di grado $n$ su $[-1, 1]$ (@thm:bap-chebyshev-minimal).
- $p$ è la migliore approssimazione uniforme di grado $n$ esattamente quando $f - p$ equioscilla in $n + 2$ punti (@thm:bap-equioscillation). L'alternanza in $n + 2$ punti qualsiasi dà un limite inferiore per $E_n(f)$ (@prop:bap-de-la-vallee-poussin) e l'algoritmo di Remez usa questo fatto per calcolare la migliore approssimazione.
- I coefficienti di Chebyshev di $f$ decrescono come $k^{-\nu - 1}$ quando $f^{(\nu)}$ ha variazione limitata (@prop:bap-bv-decay) e come $\rho^{-k}$ quando $f$ è analitica all'interno dell'ellisse di Bernstein $E_\rho$ (@thm:bap-analytic-decay).
- L'errore dell'interpolante di Chebyshev è al più $2 + \frac{2}{\pi} \log(n + 1)$ volte quello della migliore approssimazione (@prop:bap-near-best), per cui in pratica si interpola nei punti di Chebyshev e si valuta con l'algoritmo di Clenshaw.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $E_n(f)$ | l'errore della migliore approssimazione uniforme di $f$ con polinomi di grado al più $n$ | @sec:bap-normed |
| $H_n$ | la matrice di Hilbert di ordine $n$, con elementi $1/(i + j + 1)$ | @sec:bap-least-squares |
| $P_k$ | il polinomio di Legendre di grado $k$ | @sec:bap-least-squares |
| $T_n$ | il polinomio di Chebyshev di grado $n$, con $T_n(\cos \theta) = \cos n\theta$ | @sec:bap-chebyshev |
| $a_k$ | i coefficienti di Chebyshev di $f$ | @sec:bap-series |
| $E_\rho$ | l'ellisse di Bernstein, immagine della circonferenza $\lvert z \rvert = \rho$ con $x = \frac{1}{2}(z + z^{-1})$ | @sec:bap-series |
