---
title: Il gruppo di rivestimento universale
source: content/G12-lie-groups/04-lie-correspondence/03-lcor-universal-cover.md
source_hash: "e87e040a"
translator: agent
reviewed_by: ""
---

L'applicazione $\rho \colon SU(2) \to SO(3)$ è un [[covering-map|morfismo di rivestimento]] ed è un omomorfismo, e $SU(2)$ è semplicemente connesso. Mostriamo che ogni gruppo di Lie connesso $G$ ammette un simile rivestimento. Il [[universal-cover|rivestimento universale]] di G5 è uno spazio; qui diventa un gruppo.

## Omomorfismi che sono rivestimenti

::: lemma lem:lcor-covering-hom (Omomorfismi con differenziale biiettivo) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Siano $G$ e $H$ gruppi di Lie connessi e sia $F \colon G \to H$ un omomorfismo di gruppi di Lie tale che $dF_e \colon \mathfrak{g} \to \mathfrak{h}$ sia biiettivo.

1. $F$ è suriettiva e $\ker F$ è un sottogruppo discreto del centro di $G$.
2. $F$ è un morfismo di rivestimento.
3. Se $H$ è semplicemente connesso, allora $F$ è un isomorfismo.
:::

::: proof
1\. Il rango di $F$ è lo stesso in ogni punto (@prop:gliea-constant-rank), quindi $F$ è un diffeomorfismo locale. La sua immagine è un sottogruppo aperto del gruppo connesso $H$, quindi è $H$ (@prop:gliea-components). Sia $N = \ker F$. Poiché $F$ è iniettiva vicino a $e$, qualche intorno di $e$ incontra $N$ solo in $e$, quindi $N$ è discreto. Un sottogruppo normale discreto di un gruppo connesso è centrale, ancora per la @prop:gliea-components.

2\. Sia $W$ un intorno aperto di $e$ tale che $F$ sia un diffeomorfismo da $W$ su un insieme aperto e tale che $w^{-1}w' \in N$ con $w, w' \in W$ valga solo per $w = w'$. Sia $y = F(x)$. Se $F(z) \in yF(W)$, allora $F(z) = F(xw)$ per qualche $w \in W$, quindi $z = xwn$ con $n \in N$. Poiché $n$ è centrale,
$$ F^{-1}(yF(W)) = \bigcup_{n \in N} nxW . $$
Questi insiemi aperti sono a due a due disgiunti: se $nxw = n'xw'$, allora $w^{-1}w' = n(n')^{-1} \in N$, quindi $w = w'$ e $n = n'$. Inoltre $F$ manda ognuno di essi diffeomorphicamente su $yF(W)$. Quindi $yF(W)$ è coperto uniformemente.

3\. Sia $n \in N$ e sia $\gamma$ un cammino in $G$ da $e$ a $n$. Allora $F \circ \gamma$ è un laccio in $e$. Poiché $H$ è semplicemente connesso, è omotopo al laccio costante con estremi fissi. Quindi il suo sollevamento $\gamma$ termina nello stesso punto del cammino costante in $e$ (@cor:covr-path-homotopy). Quindi $n = e$. Quindi $F$ è iniettiva, suriettiva e un diffeomorfismo locale, il che la rende un isomorfismo.
:::

## Il rivestimento come gruppo

Sia $G$ un gruppo di Lie connesso. Come varietà è connesso per archi, localmente connesso per archi e [[semilocally-simply-connected|semilocalmente semplicemente connesso]]. Quindi ammette un rivestimento universale $p \colon \widetilde G \to G$ per il @thm:covr-universal: un morfismo di rivestimento con $\widetilde G$ semplicemente connesso.

::: theorem thm:lcor-universal-cover-group (Il gruppo di rivestimento universale) {lean="none: Mathlib has no universal cover of a space"}
Sia $G$ un gruppo di Lie connesso, $p \colon \widetilde G \to G$ il suo rivestimento universale e $\tilde e$ un punto di $\widetilde G$ con $p(\tilde e) = e$.

1. Lo spazio topologico $\widetilde G$ ammette una e una sola struttura di gruppo di Lie con elemento neutro $\tilde e$ per cui $p$ è un omomorfismo e un diffeomorfismo locale. Quindi $dp_{\tilde e}$ è un isomorfismo di algebre di Lie.
2. Il nucleo di $p$ è un sottogruppo discreto del centro di $\widetilde G$.
3. Per un laccio $\gamma$ in $G$ in $e$, sia $\tilde\gamma$ il suo sollevamento che parte da $\tilde e$. Allora $[\gamma] \mapsto \tilde\gamma(1)$ è un isomorfismo da $\pi_1(G, e)$ a $\ker p$.
4. Se $p' \colon G' \to G$ è un omomorfismo di gruppi di Lie con $G'$ semplicemente connesso e $dp'$ biiettivo, allora esiste un e un solo isomorfismo $f \colon \widetilde G \to G'$ con $p' \circ f = p$.
:::

Chiamiamo $\widetilde G$ con questa struttura il **gruppo di rivestimento universale** di $G$. Il piano della dimostrazione è sollevare il prodotto e l'inverso di $G$. Le leggi di gruppo valgono perché un sollevamento è determinato dal suo valore in un punto.

::: proof
*Passo 1: il prodotto.* Gli spazi $\widetilde G \times \widetilde G$ e $\widetilde G \times \widetilde G \times \widetilde G$ sono semplicemente connessi (@prop:fgrp-product) e localmente connessi per archi. Per il @cor:covr-simply-connected-lift l'applicazione continua $(x, y) \mapsto p(x)p(y)$ ammette esattamente un sollevamento $\tilde m \colon \widetilde G \times \widetilde G \to \widetilde G$ con $\tilde m(\tilde e, \tilde e) = \tilde e$. Quindi $p(\tilde m(x, y)) = p(x)p(y)$. Allo stesso modo $x \mapsto p(x)^{-1}$ ammette un sollevamento $\tilde\iota$ con $\tilde\iota(\tilde e) = \tilde e$.

*Passo 2: le leggi di gruppo.* Le applicazioni $(x, y, z) \mapsto \tilde m(\tilde m(x, y), z)$ e $(x, y, z) \mapsto \tilde m(x, \tilde m(y, z))$ sono sollevamenti della stessa applicazione $(x, y, z) \mapsto p(x)p(y)p(z)$ e coincidono in $(\tilde e, \tilde e, \tilde e)$. Due sollevamenti su uno spazio connesso che coincidono in un punto sono uguali (@prop:covr-unique-lift). Quindi $\tilde m$ è associativa. Le applicazioni $x \mapsto \tilde m(x, \tilde e)$, $x \mapsto \tilde m(\tilde e, x)$ e $x \mapsto x$ sono sollevamenti di $p$ che fissano $\tilde e$, quindi sono uguali. Le applicazioni $x \mapsto \tilde m(x, \tilde\iota(x))$ e $x \mapsto \tilde m(\tilde\iota(x), x)$ sono sollevamenti dell'applicazione costante $e$ con valore $\tilde e$ in $\tilde e$, quindi sono costanti. Quindi $\widetilde G$ è un gruppo con prodotto e inversi continui, e $p$ è un omomorfismo.

*Passo 3: la struttura liscia.* Come rivestimento di uno spazio di Hausdorff, $\widetilde G$ è di Hausdorff. Ciascun punto ha un intorno aperto che $p$ manda omeomorphicamente sul dominio di una carta di $G$. Queste applicazioni, seguite dalle carte di $G$, sono carte di $\widetilde G$. Le loro funzioni di transizione sono funzioni di transizione di $G$, quindi sono lisce.

Serve una base numerabile. Sia $K$ un intorno compatto di $\tilde e$ con $K = K^{-1}$. L'unione degli insiemi $K^j$ dei prodotti di $j$ elementi di $K$ è un sottogruppo aperto, quindi è anche chiuso, ed è $\widetilde G$ perché $\widetilde G$ è connesso. Ciascun $K^j$ è compatto, quindi un numero finito di domini di carte lo copre. Quindi un numero numerabile di domini copre $\widetilde G$, e ognuno ha una base numerabile.

Con questa struttura $p$ è un diffeomorfismo locale. Vicino a ciascun punto $\tilde m$ è $(x, y) \mapsto p(x)p(y)$ seguito da un inverso locale di $p$. Quindi $\tilde m$ è liscia, e allo stesso modo $\tilde\iota$ lo è.

*Passo 4: unicità.* In qualsiasi struttura come nella parte 1, il prodotto e l'inverso sono sollevamenti con valore $\tilde e$ in $\tilde e$, quindi sono $\tilde m$ e $\tilde\iota$. Le carte sono fissate perché $p$ è un diffeomorfismo locale. Questo dimostra la parte 1. La parte 2 è il @lem:lcor-covering-hom.

*Passo 5: parte 3.* L'applicazione è ben definita, poiché lacci omotopi hanno sollevamenti con lo stesso estremo (@cor:covr-path-homotopy). È suriettiva: per $x \in \ker p$ prendi un cammino da $\tilde e$ a $x$ e proiettalo. È iniettiva: se $\tilde\gamma(1) = \tilde e$, allora $\tilde\gamma$ è un laccio in uno spazio semplicemente connesso, quindi si può contrarre, e $p$ trasporta l'omotopia in $G$. Siano ora $\gamma$ e $\delta$ due lacci e $a = \tilde\gamma(1) \in \ker p$. Il sollevamento del cammino che prima percorre $\gamma$ e poi $\delta$ è $\tilde\gamma$ seguito da $a\tilde\delta$, perché $p(a\tilde\delta(t)) = \delta(t)$. Termina in $a\tilde\delta(1) = \tilde\gamma(1)\tilde\delta(1)$. Quindi l'applicazione è un omomorfismo.

*Passo 6: parte 4.* Per il @lem:lcor-covering-hom l'applicazione $p'$ è un rivestimento, quindi $p$ ammette un e un solo sollevamento $f \colon \widetilde G \to G'$ con $p' \circ f = p$ e $f(\tilde e) = e'$, dove $e'$ è l'elemento neutro di $G'$. Le applicazioni $(x, y) \mapsto f(xy)$ e $(x, y) \mapsto f(x)f(y)$ sono sollevamenti della stessa applicazione e coincidono in $(\tilde e, \tilde e)$, quindi $f$ è un omomorfismo. Vicino a $\tilde e$ essa è $p$ seguito da un inverso locale di $p'$. Quindi è liscia e $df$ è biiettivo, e $f$ è un isomorfismo per la parte 3 del @lem:lcor-covering-hom.
:::

La @fig:lcor-cover mostra il primo esempio, il gruppo delle circonferenze e il suo gruppo di rivestimento universale $\mathbb{R}$.

::: figure fig:lcor-cover {fig=g12-lcor-cover width=1.0}
(a) Il rivestimento universale $p(t) = e^{it}$ della circonferenza, con $\mathbb{R}$ disegnato come elica sopra la circonferenza. I punti sopra $1$ formano il nucleo $2\pi\mathbb{Z}$. (b) Lo stesso nucleo sulla retta. Un laccio che percorre $k$ volte la circonferenza si solleva in un cammino da $0$ a $2\pi k$. Dopo i lacci $\gamma$ con $k = 2$ e $\delta$ con $k = -1$ il sollevamento è in $4\pi - 2\pi = 2\pi$.
:::

::: proposition prop:lcor-pi1-abelian (Gruppi fondamentali dei gruppi di Lie) {lean="none: Mathlib has the fundamental group of a space, but not the result that it is abelian for a topological group"}
Sia $G$ un gruppo di Lie connesso. Allora $\pi_1(G, e)$ è abeliano. Per due lacci $\gamma$ e $\delta$ in $e$, il laccio $t \mapsto \gamma(t)\delta(t)$ sta nella classe $[\gamma][\delta]$.
:::

::: proof
Per il @thm:lcor-universal-cover-group il gruppo $\pi_1(G, e)$ è isomorfo a un sottogruppo del centro di $\widetilde G$. Il sollevamento di $t \mapsto \gamma(t)\delta(t)$ da $\tilde e$ è $t \mapsto \tilde\gamma(t)\tilde\delta(t)$, perché $p$ è un omomorfismo. Il suo estremo è $\tilde\gamma(1)\tilde\delta(1)$, che è l'immagine di $[\gamma][\delta]$.
:::

Quindi una superficie di genere $2$ o una figura a otto, i cui gruppi fondamentali non sono abeliani, non possono essere un gruppo di Lie. La proposizione permette anche di calcolare: per moltiplicare classi, si moltiplicano i lacci.

::: example ex:lcor-un-cover (Il gruppo di rivestimento universale di $U(n)$)
Sia $n \ge 1$ e sia $p \colon SU(n) \times \mathbb{R} \to U(n)$, $p(A, t) = e^{it}A$. Questo è un omomorfismo, poiché gli scalari commutano con le matrici. Il suo differenziale $(X, s) \mapsto X + isI$ è biiettivo, perché $Y \in \mathfrak{u}(n)$ è $\big(Y - \frac1n(\operatorname{tr} Y)I\big) + \frac1n(\operatorname{tr} Y)I$ e $\operatorname{tr} Y \in i\mathbb{R}$. Il gruppo $SU(n)$ è semplicemente connesso (@thm:gsub-pi1-classical), quindi $SU(n) \times \mathbb{R}$ è semplicemente connesso. Per il @thm:lcor-universal-cover-group esso è il gruppo di rivestimento universale di $U(n)$.

Il nucleo è formato dalle coppie $(e^{-it}I, t)$ con $\det(e^{-it}I) = e^{-int} = 1$, cioè $t = 2\pi k/n$ con $k \in \mathbb{Z}$. Quindi
$$ \ker p = \{ (e^{-2\pi ik/n}I, 2\pi k/n) : k \in \mathbb{Z} \} \cong \mathbb{Z} , $$
e $\pi_1(U(n)) \cong \mathbb{Z}$, come nel @thm:gsub-pi1-classical. Per $n \ge 2$ il generatore non sta nel fattore $\mathbb{R}$.
:::

::: check chk:lcor-universal-cover
1. Trova il gruppo di rivestimento universale del toro $\mathbb{R}^n/\mathbb{Z}^n$ e il nucleo.
2. Il gruppo $O(3)$ non è connesso. Quale ipotesi del @thm:lcor-universal-cover-group non è soddisfatta, e dove la dimostrazione la usa?
3. Lo spazio $\mathbb{R}^2$ privato di due punti può essere un gruppo di Lie?
:::
