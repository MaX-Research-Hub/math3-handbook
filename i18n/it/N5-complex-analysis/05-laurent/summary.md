---
title: Riepilogo
source: content/N5-complex-analysis/05-laurent/summary.md
source_hash: "8669df4c"
translator: agent
reviewed_by: ""
---

- Una serie di Laurent $\sum_{n \in \mathbb{Z}} c_n (z - a)^n$ converge su una corona circolare $A(a; r, R)$ e la sua somma è olomorfa su di essa (@def:laur-laurent-series).
- Ogni funzione olomorfa su una corona circolare è la somma di una serie di Laurent, con $c_n = \frac{1}{2\pi i} \oint f(\zeta) (\zeta - a)^{-n-1} d\zeta$ (@thm:laur-laurent, @prop:laur-uniqueness). I coefficienti soddisfano $|c_n| \le M(\rho) \rho^{-n}$ (@prop:laur-coefficients).
- Le serie di Laurent si ottengono da serie note (@ex:laur-three-annuli). I numeri di Bernoulli sono i coefficienti di $z/(e^z - 1)$ e danno la serie di $\cot z$ (@prop:laur-bernoulli). L'@alg:laur-coefficients calcola i coefficienti a partire dai valori su una circonferenza.
- Una singolarità isolata è eliminabile, un polo o essenziale, a seconda che la parte principale sia $0$, finita o infinita (@def:laur-removable, @def:laur-pole, @def:laur-essential). È eliminabile quando $f$ è limitata in un intorno (@thm:laur-riemann-removable).
- In un polo di ordine $m$, $f = g/(z - a)^m$ con $g(a) \ne 0$, e $|f| \to \infty$ (@thm:laur-pole-order). I poli di $f$ sono zeri di $1/f$ dello stesso ordine (@prop:laur-reciprocal).
- In una singolarità essenziale i valori sono densi in $\mathbb{C}$ (@thm:laur-casorati-weierstrass) e, per il teorema di Picard, la funzione esclude al più un valore (@thm:laur-picard).
- In $\infty$ i ruoli delle potenze positive e negative si scambiano (@def:laur-infinity). Una funzione intera con un polo in $\infty$ è un polinomio (@thm:laur-entire-polynomial) e una funzione meromorfa sulla sfera è razionale (@thm:laur-rational).
- Una funzione razionale è un polinomio più le sue parti principali (@cor:laur-partial-fractions).
