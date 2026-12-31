---
title: I principi di Maupertuis e di Fermat
source: content/C8-classical-mechanics/03-variational-principles/07-varp-maupertuis.md
source_hash: "689b9c50"
translator: agent
reviewed_by: ""
---

Il principio di Hamilton fissa il tempo del moto. Un principio più antico fissa l'energia e lascia libero il tempo. Lo dimostriamo per ogni lagrangiana che non dipende dal tempo e lo confrontiamo con il principio di Fermat in ottica.

## L'azione ridotta

::: definition def:varp-reduced-action (Azione ridotta)
Sia $L$ una lagrangiana liscia su $TQ$ che non dipende dal tempo, e sia $p_i = \partial L/\partial v^i$. L'azione ridotta di una curva liscia $\gamma \colon [a, b] \to Q$ è
$$ S_0(\gamma) = \int_a^b \sum_i p_i \, (q^i)' \, dt = \int_\gamma \sum_i p_i \, dq^i , $$ {#eq:varp-reduced-action}
con $p_i$ valutato in $(\gamma, \gamma')$.
:::

::: lean def:varp-reduced-action
:::

Il numero $\sum_i p_i v^i$ è la derivata di $L$ in $v$ nella direzione $v$ della fibra, quindi non dipende dalla carta. Con la funzione energia (@def:lagm-energy-function), scritta qui come $H_L = \sum_i p_i v^i - L$, si ha $L + H_L$. Per un sistema naturale è $\lvert v \rvert_g^2$, cioè il doppio dell'energia cinetica.

::: theorem thm:varp-maupertuis (Principio di Maupertuis) {lean="none: the proof varies the time interval together with the curve on a manifold, which is not done in Lean"}
Sia $\gamma \colon [a, b] \to Q$ un moto con energia $E$. Siano $\gamma_s \colon [a_s, b_s] \to Q$, per $\lvert s \rvert < \varepsilon$, curve con $\gamma_0 = \gamma$ che tutte partono da $\gamma(a)$, arrivano in $\gamma(b)$ e hanno energia $E$ a ogni istante. Siano $a_s$ e $b_s$ lisce in $s$, con $a_s < b_s$, e sia $\gamma_s(a_s + u(b_s - a_s))$ liscia in $(s, u)$ per $0 \le u \le 1$. Allora $S_0(\gamma_s)$ ha derivata $0$ in $s = 0$.
:::

::: proof
Scrivi $\theta(s) = b_s - a_s$ e $\beta_s(u) = \gamma_s(a_s + u\,\theta(s))$. Su ogni $\gamma_s$ la funzione integranda di $S_0$ è $L + E$. Quindi
$$ S_0(\gamma_s) = A(s, \theta(s)) + E\,\theta(s) , \qquad A(s, \theta) = \int_0^1 L\big(\beta_s, \tfrac1\theta \beta_s'\big) \, \theta \, du . $$ {#eq:varp-maupertuis-split}
Per $\theta = \theta(0) = b - a$ fissato, il numero $A(s, \theta)$ è l'azione della curva $t \mapsto \beta_s((t - a)/\theta)$ su $[a, b]$. Queste curve costituiscono una variazione di $\gamma$ con estremi fissi. Quindi $\partial_s A = 0$ in $s = 0$ per il @thm:varp-hamilton-principle. Per $s = 0$ fissato, con $v = \beta_0'/\theta$,
$$ \frac{\partial}{\partial\theta} \big( L(\beta_0, \tfrac1\theta \beta_0')\,\theta \big) = L - \sum_i p_i v^i = -E . $$
Quindi $\partial_\theta A = -E$ in $\theta = b - a$. La derivata di $S_0(\gamma_s)$ in $s = 0$ è $0 - E\theta'(0) + E\theta'(0) = 0$.
:::

Questo è il **principio di Maupertuis**. Il nome è più antico dell'enunciato corretto, come raccontano le note. Jacobi chiese di usare la legge dell'energia per eliminare il tempo dall'integrale [@jacobi1866, Lezione 6], e il corollario lo fa.

::: corollary cor:varp-maupertuis-jacobi (L'azione ridotta è una lunghezza) {lean="none: it follows from the principle of Maupertuis, which is not in Lean"}
Sia $\gamma$ una curva liscia in $Q_E$ con energia $E$ in un sistema naturale. Allora $S_0(\gamma)$ è la lunghezza di $\gamma$ rispetto alla metrica di Jacobi $g_E$. La curva $\gamma$ è un moto se e solo se $S_0(\gamma_s)$ ha derivata $0$ in $s = 0$ per tutte le famiglie del @thm:varp-maupertuis.
:::

::: proof
L'energia dà $\lvert\gamma'\rvert_g = \sqrt{2(E - U)}$. Quindi $S_0(\gamma) = \int \lvert\gamma'\rvert_g^2 \, dt = \int \sqrt{2(E - U)}\,\lvert\gamma'\rvert_g \, dt$, la lunghezza rispetto a $g_E$. Se $\gamma$ è un moto, usa il teorema. Viceversa, supponi che $S_0$ sia stazionaria in $\gamma$ e sia $\sigma_s$ una variazione di $\gamma$ con estremi fissi. Per $\lvert s \rvert$ piccolo è regolare e resta in $Q_E$. Dai a $\sigma_s$ il nuovo tempo $\tau = \int_a^t \lvert\sigma_s'\rvert_g/\sqrt{2(E - U(\sigma_s))} \, dt$. Questa è liscia in $(s, t)$ con derivata positiva in $t$, e con essa $\sigma_s$ ha energia $E$. Quindi le nuove curve formano una famiglia del teorema, a meno di una traslazione del tempo. La loro azione ridotta è la lunghezza di $\sigma_s$ rispetto a $g_E$. Quindi $\gamma$ è stazionaria per questa lunghezza, e il @thm:varp-jacobi-metric dà la tesi.
:::

## Principio di Fermat

Il principio di Fermat dice che la luce segue il percorso di tempo minimo. Dà la legge della rifrazione. Supponi che la luce abbia velocità $v_1$ per $y > 0$ e $v_2$ per $y < 0$. In ogni mezzo il percorso più rapido è un segmento rettilineo.

::: proposition prop:varp-snell (Legge della rifrazione)
Siano $A = (0, a)$ e $B = (d, -b)$ con $a, b, d > 0$. Tra i percorsi a due segmenti da $A$ per un punto $(x, 0)$ fino a $B$, esattamente uno ha tempo minimo. Ha $0 < x < d$, e i suoi angoli $\alpha_1$, $\alpha_2$ con la verticale soddisfano
$$ \frac{\sin\alpha_1}{v_1} = \frac{\sin\alpha_2}{v_2} . $$ {#eq:varp-snell}
:::

::: lean prop:varp-snell
:::

La dimostrazione è nell'@exr:varp-snell. Per $a = b = 1$, $d = 2$, $v_1 = 1$ e $v_2 = 0.75$ la luce attraversa in $x = 1.270505$ (@fig:varp-refraction). I seni sono $0.785794$ e $0.589345$, con rapporto $4/3$. Il tempo è $3.267251$, contro $3.299832$ sulla retta.

::: figure fig:varp-refraction {fig=c8-varp-refraction width=0.65}
Il percorso più rapido da $A$ a $B$ quando la velocità è $1$ sopra la retta e $0.75$ sotto di essa. Il percorso si piega verso la normale nel mezzo più lento. Il segmento tratteggiato è più corto, ma richiede più tempo.
:::

In un mezzo con velocità $v(\mathbf{x})$, il tempo della luce lungo una curva è $\int \lvert d\mathbf{x}\rvert/v$. Per una massa unitaria nel piano l'azione ridotta è $\int \sqrt{2(E - U)}\,\lvert d\mathbf{x}\rvert$. Quindi le orbite di energia $E$ sono i raggi di luce di un mezzo in cui la velocità della luce è proporzionale a $1/\sqrt{2(E - U)}$. Dove la massa è veloce, la luce è lenta. Maupertuis dedusse la legge della rifrazione dalla somma di $v\,\lvert d\mathbf{x}\rvert$, e per questo dovette supporre che la luce fosse più veloce nel mezzo più denso [@maupertuis1744].

Johann Bernoulli usò la stessa analogia nel 1697 per la brachistocrona [@bernoulli1697]. La perlina alla profondità $y$ ha velocità $\sqrt{2gy}$. Considera un mezzo composto da strati sottili in cui la luce ha questa velocità. Per l'@eq:varp-snell il rapporto $\sin\alpha/\sqrt y$ è lo stesso in tutti gli strati. Con $\sin\alpha = 1/\sqrt{1 + y'^2}$ si ottiene il primo integrale $y(1 + y'^2) = \text{const}$. Nell'@exr:varp-bernoulli segui le sue orme.

::: pitfall pit:varp-fixed (Che cosa resta fisso)
I principi differiscono per le curve che confrontano. Una famiglia con tempo fisso ed energia libera mette alla prova l'azione di Hamilton, non l'azione ridotta.

| Principio | Fisso | Stazionario |
| --- | --- | --- |
| Hamilton | estremi e tempi | $\int L \, dt$ |
| Maupertuis | estremi ed energia | $\int \sum_i p_i \, dq^i$ |
| Fermat | estremi | $\int \lvert d\mathbf{x}\rvert/v$ |
:::

::: check chk:varp-maupertuis
1. Trova $S_0$ e $S$ per un punto libero di massa $m$ che si muove per una distanza $d$ con velocità $v$. Esprimi tutti e due in termini di $d$, $m$, dell'energia $E$ e del tempo $T$.
2. Un punto libero di energia $E$ va da $A$ a $B$. Nel @thm:varp-maupertuis, quali curve variate sono ammesse, e qual è il loro tempo?
3. La luce passa dall'acqua, con velocità $0.75$, all'aria, con velocità $1$. Per quali angoli $\alpha_1$ nell'acqua l'@eq:varp-snell non ha soluzione $\alpha_2$?
:::
