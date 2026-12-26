---
title: "Collegamento: moto browniano"
source: content/N9-partial-differential-equations/05-heat-equation/10-pht-link-p4.md
source_hash: "4f7d5e7c"
translator: agent
reviewed_by: ""
---

Questa sezione legge il nucleo del calore come densità di probabilità.

## Due orologi {#sec:pht-p4-link link=P4}

Le molecole dell'acqua spingono una particella d'inchiostro in tutte le direzioni. Il modello della sua traiettoria è il moto browniano (@def:brown-brownian). P3 lo costruisce e P4 studia le sue traiettorie. Per $n = 1$ la posizione $B_t$ di un moto browniano che parte da $0$ ha la distribuzione normale con media $0$ e varianza $t$ (@prop:brown-increments). Quindi, per la @def:normal-law la sua densità è
$$ \frac{1}{\sqrt{2\pi t}} \, e^{-x^2/(2t)} = K_{t/2}(x) . $$ {#eq:pht-brownian-density}
È il nucleo del calore al tempo $\frac t2$. In analisi l'equazione è $u_t = \Delta u$, e la distanza quadratica media in una dimensione è $2t$ (@prop:pht-kernel). In probabilità la varianza è $t$, e la densità $p$ di $B_t$ risolve $p_t = \frac12 p_{xx}$. Quando passi una formula da un libro all'altro, guarda prima l'orologio.

Lo stesso vale in $\mathbb{R}^n$, dove $B_t$ ha $n$ coordinate indipendenti, perché il nucleo è un prodotto, $K_t(x) = \prod_i K_t(x_i)$ con il nucleo in una dimensione al secondo membro. La particella $x + \sqrt2 \, B_t$ ha densità $y \mapsto K_t(x - y)$. Quindi la soluzione dell'@eq:pht-solution con dati limitati è una media su tutte le traiettorie,
$$ u(x, t) = \mathbb{E} \, g\big( x + \sqrt2 \, B_t \big) . $$ {#eq:pht-mean}

::: example ex:pht-brownian (Tre fatti letti in due modi)
La regola $K_s * K_t = K_{s+t}$ dice che gli incrementi indipendenti della traiettoria su due intervalli di tempo hanno per somma l'incremento sull'unione. La media di $|x|^2$ rispetto a $K_t$ è $2nt$, che è $\mathbb{E}\, |\sqrt2 \, B_t|^2$. Il principio del massimo per dati limitati, $\inf g \le u \le \sup g$, dice che una media sta tra gli estremi dei valori.
:::

Albert Einstein ricavò l'equazione del calore per la densità delle particelle nel 1905, dall'indipendenza delle spinte [@einstein1905]. Mostrò come la distanza quadratica media dà il numero di molecole in una mole.

::: check chk:pht-p4-link
1. Qual è la probabilità che un moto browniano abbia $|B_1| \le 1$? Scrivila con $\operatorname{erf}$.
2. Scrivi la soluzione di $u_t = \frac12 u_{xx}$ con dati limitati e continui $g$ come una media, e con il nucleo del calore.
3. Calcola $\mathbb{E} \cos B_t$ con l'aiuto dell'@ex:pht-gaussian.
:::
