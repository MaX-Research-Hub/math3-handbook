---
title: La completezza non è una proprietà topologica
source: content/G1-topology/11-complete-baire/01-cplt-recall.md
source_hash: "e492ef72"
translator: agent
reviewed_by: ""
---

Uno spazio metrico è [[complete-metric-space|completo]] quando ogni [[cauchy-sequence-metric|successione di Cauchy]] converge (@def:cmpl-complete). Per il @thm:baire-category, in uno spazio metrico completo un'intersezione numerabile di insiemi aperti densi è densa, quindi ogni spazio metrico completo è uno [[baire-space|spazio di Baire]]. Tutti e due gli enunciati usano la metrica. Il prossimo esempio mostra che la metrica conta.

::: proposition prop:cplt-not-topological (La completezza non è una proprietà topologica)
L'intervallo $(0, 1)$ e la retta $\mathbb{R}$, con le metriche usuali, sono omeomorfi. La retta è completa, l'intervallo no.
:::

::: proof
L'applicazione $h(x) = \tan(\pi x - \pi/2)$ è continua e strettamente crescente da $(0, 1)$ su $\mathbb{R}$, e la sua inversa $y \mapsto 1/2 + \arctan(y)/\pi$ è continua. Quindi $h$ è un omeomorfismo. La successione $1/n$ per $n \ge 2$ è una successione di Cauchy in $(0, 1)$ e non ha limite in $(0, 1)$.
:::

L'omeomorfismo trasporta la metrica di $\mathbb{R}$ nella metrica $\rho(x, y) = |h(x) - h(y)|$ su $(0, 1)$. Questa metrica è completa, poiché $h$ è un'isometria da $((0, 1), \rho)$ su $\mathbb{R}$, e induce la topologia usuale di $(0, 1)$, poiché $h$ è un omeomorfismo. Nel verso opposto, $d(x, y) = |\arctan x - \arctan y|$ è una metrica compatibile su $\mathbb{R}$ che non è completa: la successione $n$ è di Cauchy per $d$ e non ha limite. Quindi una stessa topologia può avere metriche compatibili complete e non complete.

C'è un secondo modo per trovare una metrica completa su $(0, 1)$. Sia $f(x) = 1/(x (1 - x))$ e sia $\Gamma \subseteq \mathbb{R}^2$ il grafico di $f$. L'insieme $\Gamma$ è chiuso in $\mathbb{R}^2$. I suoi punti soddisfano l'equazione $y \, x (1 - x) = 1$, e anche un limite di questi punti la soddisfa, con $0 < x < 1$. Quindi $\Gamma$ è completo, e la proiezione $(x, y) \mapsto x$ è un omeomorfismo da $\Gamma$ su $(0, 1)$. La metrica di $\Gamma$ induce la metrica completa $|x - x'| + |f(x) - f(x')|$ su $(0, 1)$ (@fig:cplt-graph-metric). La Sezione 2 usa lo stesso metodo per ogni insieme aperto.

::: figure fig:cplt-graph-metric {fig=g1-cplt-graph-metric width=0.8}
L'intervallo $(0, 1)$ come grafico $\Gamma$ di $f(x) = 1/(x (1 - x))$, sottoinsieme chiuso del piano. I punti $x_n = 2^{-n}$ si avvicinano sull'asse, ma i loro punti su $\Gamma$ si allontanano l'uno dall'altro. Quindi $(x_n)$ non è una successione di Cauchy per la metrica di $\Gamma$.
:::

::: definition def:cplt-completely-metrizable (Spazio completamente metrizzabile)
Uno spazio topologico $X$ è **completamente metrizzabile** quando ha una metrica compatibile completa.
:::

::: lean def:cplt-completely-metrizable
:::

Uno spazio omeomorfo a uno spazio completamente metrizzabile è completamente metrizzabile, quindi questa è una proprietà topologica. Ogni spazio metrico completo è completamente metrizzabile, e così è $(0, 1)$. Un sottospazio chiuso di uno spazio completamente metrizzabile è completamente metrizzabile, per il @thm:cmpl-closed-subspace. Lo spazio $\mathbb{Q}$ è metrizzabile ma non completamente metrizzabile (@prop:cplt-rationals).

La proprietà di Baire è topologica. Se un insieme è aperto e denso in $X$, lo è qualunque sia la metrica compatibile. Quindi il @thm:baire-category dà questo risultato.

::: corollary cor:cplt-baire (Gli spazi completamente metrizzabili sono spazi di Baire)
In uno spazio completamente metrizzabile ogni intersezione numerabile di insiemi aperti densi è densa.
:::

::: lean cor:cplt-baire
:::

::: check chk:cplt-recall
1. La metrica $|x - y|$ su $(0, \infty)$ è completa? Lo spazio è completamente metrizzabile?
2. Uno spazio metrizzabile ha una metrica compatibile non completa. Può comunque essere completamente metrizzabile?
3. Perché il grafico $\Gamma$ è chiuso, e perché il grafico di $1/x$ su $(0, 1)$ non basta a rendere completo $(0, 1)$ in tutti e due gli estremi?
:::
