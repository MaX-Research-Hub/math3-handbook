---
title: Riepilogo
source: content/G6-riemann-surfaces/02-branched-coverings/summary.md
source_hash: "1ca2673b"
translator: agent
reviewed_by: ""
---

- Vicino a ogni punto un'applicazione olomorfa non costante è $z \mapsto z^{e_p}$. Le molteplicità sopra ogni punto di un codominio compatto hanno per somma il grado, e i gradi si moltiplicano nella composizione. Una funzione razionale ridotta ai minimi termini ha grado $\max(\deg p, \deg q)$, e una funzione con un solo polo, semplice, rende la superficie $\mathbb{P}^1$ (@def:brc-multiplicity, @thm:brc-degree, @prop:brc-rational-degree, @cor:brc-simple-pole).
- Un rivestimento ramificato è un'applicazione di rivestimento fuori dal suo insieme finito di punti di diramazione. La sua monodromia permuta una fibra, e il tipo di ciclo attorno a un punto di diramazione elenca le molteplicità sopra di esso. Le monodromie locali attorno a tutti i punti di diramazione di $\mathbb{P}^1$ hanno prodotto $1$ e generano un gruppo transitivo (@prop:brc-covering-off-branch, @def:brc-monodromy, @prop:brc-monodromy-product, @alg:brc-monodromy).
- La formula di Riemann-Hurwitz $2g - 2 = n (2h - 2) + \sum_p (e_p - 1)$ segue da una triangolazione sollevata. Dà genere $\lceil N/2 \rceil - 1$ a $y^2 = h(x)$ con $\deg h = N$ (@thm:brc-riemann-hurwitz, @prop:brc-hyperelliptic-genus, @alg:brc-genus).
- Un'equazione irriducibile $F(x, y) = 0$ definisce una superficie di Riemann compatta sulla quale $x$ e $y$ sono meromorfe, mediante prolungamento analitico oltre i punti buoni e carte $t$ con $t^k = x - s$ nei punti di diramazione. Una curva piana liscia di grado $d$ è connessa, di genere $(d - 1)(d - 2)/2$ (@thm:brc-algebraic-function, @eq:brc-puiseux, @prop:brc-plane-curve-genus).
- Ogni azione transitiva di $\pi_1(\mathbb{P}^1 \setminus B)$ su $n$ punti è la monodromia di un unico rivestimento ramificato di grado $n$ (@thm:brc-existence).
- Un gruppo finito $G$ di automorfismi ha stabilizzatori ciclici, $X / G$ è una superficie di Riemann, e $2g - 2 = |G| (2h - 2 + \sum_i (1 - 1/m_i))$. Per $g \ge 2$ questo dà $|G| \le 84 (g - 1)$, raggiunto dalla quartica di Klein con $168$ automorfismi (@lem:brc-stabilizer-cyclic, @thm:brc-quotient, @thm:brc-hurwitz-bound, @prop:brc-klein-automorphisms).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $e_p$ | la molteplicità di un'applicazione olomorfa in $p$ | @sec:brc-degree |
| $\deg(f)$ | il grado di un'applicazione olomorfa non costante tra superfici compatte | @sec:brc-degree |
| $\rho$ | la rappresentazione di monodromia di un rivestimento ramificato | @sec:brc-coverings |
| $\sigma_i$ | la monodromia locale attorno al punto di diramazione $b_i$ | @sec:brc-coverings |
| $X/G$ | lo spazio delle orbite di un gruppo $G$ che agisce su $X$ | @sec:brc-quotients |
| $G_x$ | lo stabilizzatore di un punto $x$, gli elementi $g$ con $g \cdot x = x$ | @sec:brc-quotients |
| $m_i$ | l'ordine degli stabilizzatori sopra il punto di diramazione $y_i$ di $X \to X / G$ | @sec:brc-quotients |
