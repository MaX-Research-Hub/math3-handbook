---
title: Omomorfismi indotti
source: content/G5-algebraic-topology/02-fundamental-group/04-fgrp-functor.md
source_hash: "3f747fcc"
translator: agent
reviewed_by: ""
---

Un'applicazione trasforma lacci in lacci e omotopie di cammini in omotopie di cammini. Induce quindi un omomorfismo tra gruppi fondamentali. Questa sezione dimostra le regole relative a questi omomorfismi. Grazie a esse, gli spazi omotopicamente equivalenti hanno gruppi isomorfi, e il gruppo di un prodotto è il prodotto dei gruppi. In questa sezione $f$ e $g$ sono applicazioni, mentre $\gamma$ e $\delta$ sono lacci.

## L'omomorfismo di un'applicazione

::: definition def:fgrp-induced (Omomorfismo indotto)
Sia $f \colon X \to Y$ un'applicazione e sia $x_0 \in X$. L'**omomorfismo indotto** $f_* \colon \pi_1(X, x_0) \to \pi_1(Y, f(x_0))$ è dato da $f_*[\gamma] = [f \circ \gamma]$.
:::

La regola è ben definita: se $H$ è un'omotopia di cammini da $\gamma$ a $\gamma'$, allora $f \circ H$ è un'omotopia di cammini da $f \circ \gamma$ a $f \circ \gamma'$. È un omomorfismo, poiché $f \circ (\gamma \cdot \delta) = (f \circ \gamma) \cdot (f \circ \delta)$ per l'@eq:fgrp-product. Due regole seguono subito da $(g \circ f) \circ \gamma = g \circ (f \circ \gamma)$ e $\mathrm{id} \circ \gamma = \gamma$:
$$ (g \circ f)_* = g_* \circ f_* , \qquad (\mathrm{id}_X)_* = \mathrm{id} . $$ {#eq:fgrp-functor}
Nel linguaggio di F6, $\pi_1$ è un funtore dagli spazi con un punto scelto, e dalle applicazioni che conservano il punto scelto, ai gruppi. Un omeomorfismo $f$ ha un'inversa $g$, e l'@eq:fgrp-functor dà $g_* f_* = \mathrm{id}$ e $f_* g_* = \mathrm{id}$. Quindi gli spazi omeomorfi hanno gruppi fondamentali isomorfi.

Le regole mostrano già che alcune applicazioni non esistono. Sia $A \subseteq X$ con l'inclusione $i \colon A \to X$, e sia $r \colon X \to A$ una retrazione (@def:htpy-retraction). Allora $r \circ i = \mathrm{id}_A$, quindi $r_* i_* = \mathrm{id}$ su $\pi_1(A, a_0)$ per ogni $a_0 \in A$. Quindi $i_*$ è iniettivo e $r_*$ è suriettivo. La Sezione 2.6 usa questo fatto per il disco e la sua circonferenza di bordo. Per il toro, la circonferenza $A = S^1 \times \{ (1, 0) \}$ è un retratto, con la proiezione $(z, z') \mapsto (z, (1, 0))$. Quindi l'inclusione del meridiano induce un omomorfismo iniettivo, come conferma la Sezione 2.5: è $m \mapsto (m, 0)$ da $\mathbb{Z}$ a $\mathbb{Z}^2$.

## Applicazioni omotope

Sia $F$ un'omotopia da $f$ a $g \colon X \to Y$, e sia $x_0 \in X$. Il cammino $h(t) = F(x_0, t)$ è la traccia del punto base, da $f(x_0)$ a $g(x_0)$. I due omomorfismi $f_*$ e $g_*$ portano nei gruppi in due punti diversi, e la traccia li confronta.

::: theorem thm:fgrp-homotopy-invariance (Invarianza omotopica) {lean="none: Mathlib has the equivalence of fundamental groupoids of a homotopy equivalence, but not the isomorphism of the fundamental groups"}
1. Sia $F$ un'omotopia da $f$ a $g \colon X \to Y$ e sia $h(t) = F(x_0, t)$. Allora $g_* = \beta_h \circ f_*$ come omomorfismi da $\pi_1(X, x_0)$ a $\pi_1(Y, g(x_0))$.
2. Se $f \colon X \to Y$ è un'equivalenza omotopica, allora $f_* \colon \pi_1(X, x_0) \to \pi_1(Y, f(x_0))$ è un isomorfismo per ogni $x_0 \in X$.
:::

::: proof
1. Sia $\gamma$ un laccio in $x_0$ e poni $G(s, t) = F(\gamma(s), t)$, un'applicazione $I \times I \to Y$. Manda il lato inferiore del quadrato in $f \circ \gamma$, il lato superiore in $g \circ \gamma$, e tutti e due i lati verticali in $h$. Nel quadrato convesso, il cammino lungo il lato inferiore e su per il lato destro e il cammino su per il lato sinistro e lungo il lato superiore hanno gli stessi estremi $(0, 0)$ e $(1, 1)$. Quindi sono omotopi come cammini, per l'osservazione dopo la @def:fgrp-path-homotopy. Componendo con $G$ ottieni $(f \circ \gamma) \cdot h \simeq_p h \cdot (g \circ \gamma)$. Moltiplica a sinistra per $\bar{h}$ e usa la @prop:fgrp-path-laws: $g \circ \gamma \simeq_p \bar{h} \cdot (f \circ \gamma) \cdot h$. Questo dice che $g_*[\gamma] = \beta_h f_*[\gamma]$.
2. Sia $g \colon Y \to X$ con $g f \simeq \mathrm{id}_X$ e $f g \simeq \mathrm{id}_Y$. Poni $x_1 = g f(x_0)$. Per la parte 1 e l'@eq:fgrp-functor, $g_* f_* = (g f)_* = \beta_h$ per un cammino $h$, che è un isomorfismo per il @thm:fgrp-basepoint. Qui $f_*$ parte da $x_0$, e $g_*$ va da $\pi_1(Y, f(x_0))$ a $\pi_1(X, x_1)$. Quindi $g_*$ è suriettivo. Allo stesso modo $f_* g_* = (f g)_*$, con $f_*$ ora nel punto $x_1$, è un isomorfismo, quindi $g_*$ è iniettivo. Così $g_*$ è un isomorfismo, e anche $f_* = g_*^{-1} \beta_h$ lo è.
:::

La parte 2 richiede attenzione ai punti base. L'applicazione $g$ non deve riportare $f(x_0)$ in $x_0$, quindi $g_*$ e l'inversa di $f_*$ vivono in punti diversi, e $\beta_h$ li collega.

::: corollary cor:fgrp-contractible (Spazi contraibili)
Uno spazio contraibile è semplicemente connesso.
:::

::: proof
Sia $X$ contraibile. Per la @def:htpy-contractible esistono applicazioni $f \colon X \to \{ * \}$ e $g \colon \{ * \} \to X$ con $g f \simeq \mathrm{id}_X$. Sia $H$ un'omotopia da $\mathrm{id}_X$ a $g f$. Per ogni $x$, il cammino $t \mapsto H(x, t)$ unisce $x$ al punto $g(*)$, quindi $X$ è connesso per archi. Per la parte 2 del @thm:fgrp-homotopy-invariance, $\pi_1(X, x_0)$ è isomorfo al gruppo di un punto, che è banale.
:::

Ogni invariante del Capitolo 1 ha ora un gruppo. Per la @prop:htpy-punctured-space, $\pi_1(\mathbb{R}^n \setminus \{ 0 \}) \cong \pi_1(S^{n-1})$. Per l'@ex:htpy-mobius il nastro di Möbius ha il gruppo della circonferenza, e per l'@ex:htpy-letters ogni lettera maiuscola ha il gruppo di un punto, della circonferenza o della figura a otto.

## Prodotti

Siano $\mathrm{pr}_X \colon X \times Y \to X$ e $\mathrm{pr}_Y \colon X \times Y \to Y$ le due proiezioni.

::: proposition prop:fgrp-product (Gruppo fondamentale di un prodotto) {lean="none: Mathlib has the product of fundamental groupoids, but not the isomorphism of the fundamental groups"}
Siano $x_0 \in X$ e $y_0 \in Y$. L'applicazione
$$ \pi_1(X \times Y, (x_0, y_0)) \to \pi_1(X, x_0) \times \pi_1(Y, y_0) , \qquad [\gamma] \mapsto ((\mathrm{pr}_X)_* [\gamma], (\mathrm{pr}_Y)_* [\gamma]) $$
è un isomorfismo.
:::

::: proof
È un omomorfismo, poiché lo sono tutte e due le componenti. Per il @thm:spq-product-universal, un'applicazione in $X \times Y$ è una coppia di applicazioni, una in ogni fattore. Quindi un laccio $\gamma$ in $(x_0, y_0)$ è una coppia $(\alpha, \beta)$ di lacci in $x_0$ e $y_0$, e un'omotopia di cammini in $X \times Y$ è una coppia di omotopie di cammini. Il laccio $(\alpha, \beta)$ va in $([\alpha], [\beta])$, quindi l'applicazione è suriettiva. Se $\alpha \simeq_p c_{x_0}$ con $H$ e $\beta \simeq_p c_{y_0}$ con $G$, allora $(H, G)$ è un'omotopia di cammini da $(\alpha, \beta)$ al laccio costante. Quindi il nucleo è banale.
:::

La proposizione riduce il toro $T^2 \cong S^1 \times S^1$ alla circonferenza, che la Sezione 2.5 tratta.

::: check chk:fgrp-functor
1. Sia $f \colon X \to Y$ un'applicazione costante. Quanto vale $f_*$?
2. Sia $i \colon S^1 \to \mathbb{R}^2$ l'inclusione. Quanto vale $i_*$? Puoi concludere che $\pi_1(S^1)$ è banale?
3. Sia $F(z, t) = e^{2\pi i t} z$ un'omotopia da $\mathrm{id}$ a $\mathrm{id}$ su $S^1 \subseteq \mathbb{C}$. Qual è la traccia $h$ del punto base $1$, e che cosa afferma qui la parte 1 del @thm:fgrp-homotopy-invariance?
:::
