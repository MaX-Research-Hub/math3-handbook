---
title: Riepilogo
source: content/N9-partial-differential-equations/06-wave-equation/summary.md
source_hash: "c0d94e02"
translator: agent
reviewed_by: ""
---

- Su una retta ogni soluzione di classe $C^2$ è una somma $F(x + ct) + G(x - ct)$. La formula di d'Alembert dà l'unica soluzione per i dati, e su $[0, T]$ dipende da essi in modo stabile (@thm:pwv-dalembert). Per dati continui la formula è un limite di soluzioni (@prop:pwv-generalized).
- Il valore in $(x, t)$ usa solo i dati in $[x - ct, x + ct]$ (@def:pwv-domains). La regola del parallelogramma è l'equazione senza derivate (@prop:pwv-parallelogram).
- Un estremo fisso richiede che lì valga $g = h = g'' = 0$. La soluzione si ottiene con il prolungamento dispari, e su $[0, L]$ ha periodo $\frac{2L}{c}$ (@prop:pwv-reflection).
- Le medie sferiche trasformano l'equazione delle onde in un'equazione in $r$ e $t$ che è esatta fino a $r = 0$ (@prop:pwv-epd). Per $n = 3$ la funzione $rM_u$ si muove come una corda (@cor:pwv-string).
- Per $g \in C^3$ e $h \in C^2$, la formula di Kirchhoff dà l'unica soluzione in $\mathbb{R}^3$ (@thm:pwv-kirchhoff). Per discesa, la formula di Poisson dà l'unica soluzione in $\mathbb{R}^2$ (@thm:pwv-poisson). Non serve nessuna condizione sulla crescita.
- In $\mathbb{R}^3$ i dati agiscono solo sulla sfera $|y - x| = t$, e un suono ha una fine netta. In $\mathbb{R}^2$ un'onda ha una coda, e in entrambi i casi nessun segnale è più veloce della velocità $c$ (@prop:pwv-huygens).
- In un fuoco una soluzione può perdere una derivata (@prop:pwv-focus). Per dati nulli all'esterno di una palla, in $\mathbb{R}^3$ la soluzione è al più una costante moltiplicata per $\frac1t$ (@prop:pwv-decay).
- Una sorgente di classe $C^2$ dà il potenziale ritardato: un punto $y$ agisce su $x$ con il ritardo $|y - x|$ (@thm:pwv-retarded).
- Lo schema leapfrog è esatto per il numero di Courant $\lambda = 1$, stabile per $\lambda \le 1$ e instabile per $\lambda > 1$ con tasso di crescita $\big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2$ (@prop:pwv-leapfrog).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $M_u(x, r, t)$ | la media di $u$ al tempo $t$ sulla sfera di raggio $r$ con centro $x$, anche per $r \le 0$ | @sec:pwv-spherical-means |
| $\gamma$ | il valore iniziale di un'onda radiale come funzione pari della distanza dall'origine | @sec:pwv-focus |
| $\eta$ | la velocità iniziale di un'onda radiale come funzione pari della distanza dall'origine | @sec:pwv-focus |
| $\delta$ | il passo spaziale di una griglia sulla retta | @sec:pwv-leapfrog |
| $U_j^k$ | il valore che uno schema calcola in $x = j\delta$ al tempo $k$ volte il passo di tempo | @sec:pwv-leapfrog |
| $\lambda$ | il numero di Courant dello schema leapfrog | @sec:pwv-leapfrog |
| $q$ | il tasso di crescita dello schema leapfrog | @sec:pwv-leapfrog |
