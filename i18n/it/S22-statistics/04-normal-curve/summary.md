---
title: Riepilogo
source: content/S22-statistics/04-normal-curve/summary.md
source_hash: "dcd241a1"
translator: agent
reviewed_by: ""
---

1. Una curva di densità è il grafico di una funzione $f \ge 0$ con area totale 1 sotto il grafico. L'area su un intervallo è la proporzione dei valori nell'intervallo. L'altezza della curva non è una proporzione.
2. L'area su un singolo numero è 0, quindi «minore di» e «minore o uguale a» danno la stessa proporzione sotto una curva di densità.
3. La mediana di una curva di densità ha area $\frac12$ alla sua sinistra. Una curva simmetrica rispetto a $x = c$ ha mediana $c$.
4. La curva normale standard è il grafico di $\varphi(z) = \frac{1}{\sqrt{2\pi}} e^{-z^2/2}$. La sua area totale è 1; questo fatto è usato senza dimostrazione.
5. La curva normale standard è positiva, simmetrica rispetto all'asse $y$, con il massimo in 0, di altezza $\frac{1}{\sqrt{2\pi}} \approx 0.3989$, e decresce da entrambe le parti.
6. $\Phi(z)$ è l'area sotto la curva normale standard a sinistra di $z$. L'area a destra di $z$ è $1 - \Phi(z)$, l'area tra $a$ e $b$ è $\Phi(b) - \Phi(a)$, e $\Phi(-z) = 1 - \Phi(z)$.
7. La curva normale con media $\mu$ e deviazione standard $\sigma$ è il grafico di $\frac{1}{\sigma}\varphi\left(\frac{x - \mu}{\sigma}\right)$. È la curva standard dilatata del fattore $\sigma$ in orizzontale, compressa del fattore $\sigma$ in altezza e traslata di $\mu$.
8. Sotto questa curva, l'area a sinistra di $x$ è $\Phi\left(\frac{x - \mu}{\sigma}\right)$.
9. La regola 68-95-99.7: circa il 68%, il 95% e il 99.7% di una distribuzione normale cade entro una, due e tre deviazioni standard dalla media. Esattamente il 95% cade entro 1.96 deviazioni standard.
10. Una distribuzione binomiale con $np \ge 10$ e $n(1 - p) \ge 10$ è vicina a una curva normale. Per i conteggi, usa la correzione di continuità: $P(a \le X \le b)$ è l'area da $a - \frac12$ a $b + \frac12$.
11. Una lista di dati è vicina alla distribuzione normale quando il suo istogramma ha un solo picco, è approssimativamente simmetrico e la media e la mediana sono vicine. Inoltre, circa il 68% e il 95% dei valori deve cadere entro una e due deviazioni standard dalla media.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\varphi(z)$ | l'altezza della curva normale standard in $z$ | @sec:nor-standard |
| $\Phi(z)$ | l'area sotto la curva normale standard a sinistra di $z$ | @sec:nor-areas |
| $\mu$ | la media di una curva normale | @sec:nor-any |
| $\sigma$ | la deviazione standard di una curva normale | @sec:nor-any |
