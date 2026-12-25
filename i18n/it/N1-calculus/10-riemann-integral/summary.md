---
title: Riepilogo
source: content/N1-calculus/10-riemann-integral/summary.md
source_hash: "cf048b04"
translator: agent
reviewed_by: ""
---

- Una partizione $P$ di $[a, b]$ la divide in pezzi. Su ogni pezzo l'estremo inferiore $m_k$ e l'estremo superiore $M_k$ di una funzione limitata $f$ danno la somma inferiore $L(f, P) = \sum m_k \Delta x_k$ e la somma superiore $U(f, P) = \sum M_k \Delta x_k$ (@def:lower-sum, @def:upper-sum).
- Un raffinamento non diminuisce la somma inferiore e non aumenta la somma superiore (@lem:ri-refinement), quindi ogni somma inferiore è minore o uguale a ogni somma superiore, anche per due partizioni diverse (@lem:ri-lower-upper).
- L'integrale inferiore $L(f)$ è l'estremo superiore delle somme inferiori, e l'integrale superiore $U(f)$ è l'estremo inferiore delle somme superiori. La funzione è integrabile secondo Riemann quando coincidono, e il valore comune è l'integrale $\int_a^b f$ (@def:riemann-integrable, @def:riemann-integral).
- Criterio di Riemann: $f$ è integrabile se e solo se per ogni $\varepsilon > 0$ esiste una partizione tale che $U(f, P) - L(f, P) < \varepsilon$ (@thm:riemann-criterion). Con pezzi uguali, $\int_0^1 x^2 \, dx = \tfrac13$ segue da uno scarto di $\tfrac1n$.
- Le funzioni monotone (@thm:monotone-integrable) e le funzioni continue (@thm:continuous-integrable) sono integrabili. La prima dimostrazione usa una somma telescopica, la seconda la continuità uniforme.
- L'integrale è lineare, additivo rispetto agli intervalli e preserva l'ordine, e $|f|$ è integrabile con $|\int f| \le \int |f|$ (@thm:integral-properties). Con la convenzione sull'orientamento, $\int_a^b = \int_a^c + \int_c^b$ per qualsiasi ordine di $a$, $b$ e $c$.
- Una funzione continua assume il suo valor medio $\frac{1}{b - a} \int_a^b f$ in un punto (@prop:mean-value-integral). Una funzione continua $f \ge 0$ con un valore positivo ha un integrale positivo.
- Le somme di Riemann $S(f, P, t) = \sum f(t_k) \Delta x_k$ con punti scelti qualsiasi tendono all'integrale quando la maglia tende a 0 (@thm:riemann-sums-converge). Quindi limiti di somme come $\sum_{k=1}^{n} k^2/n^3$ sono integrali.
- La funzione di Dirichlet è limitata e non integrabile (@prop:ri-dirichlet). Una funzione limitata è integrabile esattamente quando il suo insieme dei punti di discontinuità ha misura zero (@rem:ri-lebesgue).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L(f, P)$ | la somma inferiore $L(f, P)$ di una funzione limitata $f$ rispetto a una partizione $P$; con $f$ da solo, l'integrale inferiore $L(f)$, l'estremo superiore delle somme inferiori | @sec:ri-darboux |
| $U(f, P)$ | la somma superiore $U(f, P)$ di una funzione limitata $f$ rispetto a una partizione $P$; con $f$ da solo, l'integrale superiore $U(f)$, l'estremo inferiore delle somme superiori | @sec:ri-darboux |
| $\int_{a}^{b} f$ | l'integrale di Riemann di $f$ da $a$ a $b$, scritto anche $\int_a^b f(x) \, dx$ | @sec:ri-definition |
| $S(f, P, t)$ | la somma di Riemann di $f$ rispetto a una partizione $P$ con i punti scelti $t$ | @sec:ri-riemann-sums |
| $\operatorname{mesh}(P)$ | la maglia di una partizione, la larghezza massima dei suoi pezzi | @sec:ri-riemann-sums |
