---
title: Sottogruppi di un gruppo iperbolico
source: content/G17-geometric-group-theory/04-hyperbolic-groups/05-hypg-subgroups.md
source_hash: "bb18bc74"
translator: agent
reviewed_by: ""
---

In questa sezione $G$ è un gruppo $\delta$-iperbolico rispetto a un insieme finito di generatori $S$, con la metrica delle parole $d(g, h) = |g^{-1}h|$.

## Sottogruppi finiti

Un gruppo finito di isometrie del piano fissa il centro del disco più piccolo che contiene un'orbita. In uno spazio iperbolico possono esistere molti di questi centri, ma sono vicini tra loro.

::: lemma lem:hypg-quasi-centre (Il quasi-centro)
Sia $X$ uno spazio $\delta$-iperbolico e sia $Y \subseteq X$ un insieme limitato e non vuoto. Sia $r_Y$ l'estremo inferiore di tutti gli $r$ tali che $Y \subseteq B(x, r)$ per qualche $x \in X$. Per $\epsilon > 0$ l'insieme $C_\epsilon(Y) = \{ x \in X : Y \subseteq B(x, r_Y + \epsilon) \}$ è non vuoto, e due qualsiasi dei suoi punti distano al più $4\delta + 2\epsilon$.
:::

::: proof
Siano $x, x' \in C_\epsilon(Y)$ e sia $m$ il punto medio di $[x, x']$. Sia $y \in Y$. Allora $m$ dista al più $\delta$ da un punto $u$ di $[x, y]$ oppure di $[x', y]$, diciamo di $[x, y]$. Quindi $d(x, u) \geq \frac12 d(x, x') - \delta$ e
$$ d(m, y) \leq \delta + d(x, y) - d(x, u) \leq r_Y + \epsilon + 2\delta - \tfrac12 d(x, x') . $$
Questo vale per ogni $y$, e nessuna palla di raggio minore di $r_Y$ contiene $Y$. Quindi $\epsilon + 2\delta - \frac12 d(x, x') \geq 0$.
:::

::: theorem thm:hypg-finite-subgroups (Sottogruppi finiti)
Ogni sottogruppo finito di $G$ è coniugato a un sottogruppo contenuto nella palla $B(4\delta + 1)$. Quindi $G$ ha solo un numero finito di classi di coniugio di sottogruppi finiti.
:::

::: proof
Sia $H$ un sottogruppo finito, sia $\epsilon > 0$ e sia $x$ un punto di $C_\epsilon(H)$ nel grafo di Cayley. Per $h \in H$ si ha $hH = H$, quindi anche $hx \in C_\epsilon(H)$ e $d(x, hx) \leq 4\delta + 2\epsilon$. Sia $g$ un vertice con $d(g, x) \leq \frac12$. Allora $|g^{-1}hg| = d(g, hg) \leq 4\delta + 2\epsilon + 1$. Le lunghezze sono numeri interi, quindi per $\epsilon$ sufficientemente piccolo ottieni $|g^{-1}hg| \leq 4\delta + 1$. Questo vale per ogni $h \in H$. La palla è finita, quindi contiene solo un numero finito di sottogruppi.
:::

In un gruppo libero si ha $\delta = 0$, e $B(1)$ non contiene alcun sottogruppo finito tranne $\{ 1 \}$. Quindi un gruppo libero non ha torsione.

## Elementi di ordine infinito

Un cammino composto da pezzi geodetici lunghi che non torna mai troppo indietro compie un progresso costante.

::: lemma lem:hypg-broken (Geodetiche spezzate)
Sia $X$ uno spazio metrico che soddisfa l'@eq:hypg-four-points con $\eta$ in ogni punto base. Sia $m \geq 0$ e siano $x_0, \dots, x_n \in X$ punti con $n \geq 1$, tali che $d(x_{i-1}, x_i) > 2m + 2\eta$ per $1 \leq i \leq n$ e $(x_{i-1} \mid x_{i+1})_{x_i} \leq m$ per $1 \leq i < n$. Allora
$$ d(x_0, x_n) \geq \sum_{i=1}^n d(x_{i-1}, x_i) - 2(n - 1)(m + \eta) > 0 . $$
:::

::: proof
Dimostriamo che $(x_0 \mid x_{i+1})_{x_i} \leq m + \eta$ per $1 \leq i < n$ per induzione su $i$. Per $i = 1$ è dato dall'ipotesi. Supponi valga per $i - 1$. Poiché la somma dei prodotti in due vertici di un triangolo è il lato tra loro,
$$ (x_0 \mid x_{i-1})_{x_i} = d(x_{i-1}, x_i) - (x_0 \mid x_i)_{x_{i-1}} > m + \eta . $$
Per l'@eq:hypg-four-points si ha $m \geq (x_{i-1} \mid x_{i+1})_{x_i} \geq \min\bigl( (x_{i-1} \mid x_0)_{x_i}, (x_0 \mid x_{i+1})_{x_i} \bigr) - \eta$. Il primo dei due numeri è maggiore di $m + \eta$, quindi il secondo è al più $m + \eta$. Questa è l'affermazione per $i$. Dice che $d(x_0, x_{i+1}) \geq d(x_0, x_i) + d(x_i, x_{i+1}) - 2(m + \eta)$. Somma su $i$ e ottieni il risultato.
:::

Chiamiamo $u \in G$ *retto* se $|u| > 2(u \mid u^{-1})_1 + 6\delta$. Per i punti $x_i = u^i$ si ha $(u^{i-1} \mid u^{i+1})_{u^i} = (u^{-1} \mid u)_1$. Per la @prop:hypg-four-points possiamo prendere $\eta = 3\delta$ nel lemma. Quindi un elemento retto $u$ soddisfa
$$ |u^n| \geq n \bigl( |u| - 2(u \mid u^{-1})_1 - 6\delta \bigr) \qquad \text{per } n \geq 1 , $$ {#eq:hypg-straight}
e ha ordine infinito.

::: proposition prop:hypg-infinite-order (Elementi di ordine infinito)
Sia $G$ infinito e $\delta$-iperbolico. Allora $G$ contiene un elemento retto, quindi un elemento di ordine infinito.
:::

::: proof
Sia $\eta = 3\delta$ e sia $n \geq 1$ un intero con $n > 5\eta$. Poiché $G$ è infinito e le palle sono finite, qualche elemento ha lunghezza $2n$. Scrivilo come parola geodetica e sia $g^{-1}$ il valore della prima metà e $h$ quello della seconda metà. Allora $|g| = |h| = n$ e $|g^{-1}h| = 2n$, quindi $(g \mid h)_1 = 0$. Tutti i prodotti in questa dimostrazione sono calcolati in $1$.

Supponi che $g$ e $h$ non siano retti. Allora $(g \mid g^{-1}) \geq \frac n2 - \eta > \eta$, e lo stesso vale per $h$. Da
$$ 0 = (g \mid h) \geq \min\bigl( (g \mid g^{-1}), (g^{-1} \mid h) \bigr) - \eta $$
si ricava $(g^{-1} \mid h) \leq \eta$, e nello stesso modo $(g \mid h^{-1}) \leq \eta$. Mostriamo che $v = gh$ è retto. Intanto $|v| = d(g^{-1}, h) = 2n - 2(g^{-1} \mid h) \geq 2n - 2\eta$. Inoltre
$$ (v \mid g) = \tfrac12 \bigl( |v| + n - |h| \bigr) \geq n - \eta , \qquad (v^{-1} \mid h^{-1}) = \tfrac12 \bigl( |v| + n - |g| \bigr) \geq n - \eta . $$
Da $\eta \geq (g \mid h^{-1}) \geq \min( (g \mid v), (v \mid h^{-1}) ) - \eta$ e $n - \eta > 2\eta$ si ricava $(v \mid h^{-1}) \leq 2\eta$. Da $2\eta \geq (v \mid h^{-1}) \geq \min( (v \mid v^{-1}), (v^{-1} \mid h^{-1}) ) - \eta$ e $n - \eta > 3\eta$ si ricava $(v \mid v^{-1}) \leq 3\eta$. Quindi
$$ |v| \geq 2n - 2\eta > 8\eta \geq 2(v \mid v^{-1}) + 2\eta . $$
:::

Il Capitolo 3 costruisce un gruppo infinito con un numero finito di generatori in cui ogni elemento ha ordine finito. Per la proposizione, un gruppo così non è mai iperbolico.

## Centralizzatori

Per $g \in G$ di ordine infinito sia
$$ E(g) = \{ x \in G : xg^mx^{-1} = g^n \text{ per certi interi } m, n \neq 0 \} . $$
È un sottogruppo: se $xg^mx^{-1} = g^n$ e $yg^py^{-1} = g^q$, allora $xyg^{mp}(xy)^{-1} = xg^{mq}x^{-1} = g^{nq}$. Contiene il centralizzatore di $g$, cioè gli elementi $x$ tali che $xgx^{-1} = g$.

::: theorem thm:hypg-centralizer (Centralizzatori in gruppi iperbolici)
Sia $G$ un gruppo iperbolico e sia $g \in G$ un elemento di ordine infinito.

1. L'applicazione $n \mapsto g^n$ è un embedding quasi-isometrico $\mathbb{Z} \to G$.
2. $\langle g \rangle$ ha indice finito in $E(g)$, e quindi anche nel centralizzatore di $g$.
3. Se $xg^mx^{-1} = g^n$ con $x \in G$ e $m, n \neq 0$, allora $|m| = |n|$.
:::

::: proof
1. Si ha $|g^n| \leq |n||g|$. Se $u = g^p$ è retto per qualche $p \geq 1$, allora l'@eq:hypg-straight fornisce un numero $\epsilon_0 > 0$ con $|g^{pj}| \geq \epsilon_0 |j|$. Per $n = pj + i$ con $0 \leq i < p$ ottieni $|g^n| \geq \epsilon_0|j| - p|g|$, come vogliamo.

Supponi che nessun $g^p$ con $p \geq 1$ sia retto. Sia $k$ il numero di elementi di $B(8\delta)$, sia $K$ il massimo tra $|g^0|, |g^1|, \dots, |g^k|$ e sia $t$ l'intero con $K + 2\delta < t \leq K + 2\delta + 1$. Le potenze di $g$ sono tutte distinte, quindi qualche $\ell = |g^N|$ con $N \geq 1$ è maggiore di $4K + 14\delta + 2$. Sia $c \colon [0, \ell] \to \mathrm{Cay}(G, S)$ una geodetica da $1$ a $g^N$.

*$g^N$ ripiega la geodetica.* Il cammino $s \mapsto g^{-N}c(\ell - s)$ è una geodetica da $1$ a $g^{-N}$. Poiché $g^N$ non è retto, $(g^N \mid g^{-N})_1 \geq \frac{\ell}{2} - 3\delta$. Per il @lem:hypg-product
$$ d\bigl( g^Nc(s), c(\ell - s) \bigr) \leq 4\delta \qquad \text{per } 0 \leq s \leq \tfrac{\ell}{2} - 3\delta . $$

*$g^j$ la sposta di poco.* Sia $0 \leq j \leq k$. La geodetica $g^jc$ va da $g^j$ a $g^{N+j}$. Nel quadrilatero $1, g^N, g^{N+j}, g^j$ il punto $c(t)$ dista al più $2\delta$ da un altro lato. Non è uno dei due lati corti, poiché i loro punti distano al più $|g^j| \leq K$ da $1$ o da $g^N$, e $K + 2\delta < t < \ell - K - 2\delta$. Quindi $d(c(t), g^jc(t')) \leq 2\delta$ per qualche $t'$, con $|t' - t| \leq K + 2\delta$. Quindi $0 \leq t' \leq 2K + 4\delta + 1 \leq \frac{\ell}{2} - 3\delta$. Ora applichiamo $g^N$, che commuta con $g^j$, e usiamo il primo passo per $t$ e $t'$. Ottieni
$$ d\bigl( c(\ell - t), g^jc(\ell - t') \bigr) \leq 4\delta + 2\delta + 4\delta = 10\delta . $$
La distanza da $c(t)$ a $c(\ell - t)$ è $\ell - 2t$, e da $g^jc(t')$ a $g^jc(\ell - t')$ è $\ell - 2t'$. Queste differiscono al più di $12\delta$, quindi $|t - t'| \leq 6\delta$ e $d(c(t), g^jc(t)) \leq 8\delta$.

*La contraddizione.* Poiché $t$ è un intero, $c(t)$ è un elemento $v \in G$. I $k + 1$ elementi distinti $v^{-1}g^jv$ con $0 \leq j \leq k$ appartengono tutti a $B(8\delta)$, che ha solo $k$ elementi.

2. Per la parte 1, l'applicazione $s \mapsto g^{\lfloor s \rfloor}$ su $\mathbb{R}$ è una quasi-geodetica. Sia $R$ il numero del @thm:hypg-morse per essa. Sia $xg^mx^{-1} = g^n$ con $m, n \neq 0$. Per $j = mi + r$ con $0 \leq r < |m|$ si ha $xg^{mi} = g^{ni}x$. Quindi $xg^j$ dista al più $T = |x| + |m||g|$ da $g^{ni}$. Per $i \geq 1$ sia $\sigma$ una geodetica da $xg^{-i}$ a $xg^i$, e siano $g^a$ e $g^b$ potenze di $g$ a distanza al più $T$ dai suoi estremi. Qualche punto $u \in \sigma$ dista al più $R$ da $x$, e $u$ dista al più $2\delta$ da uno dei tre altri lati del quadrilatero $xg^{-i}, xg^i, g^b, g^a$. Per $i$ grande i punti $xg^{\pm i}$ sono così lontani da $x$ che questo lato è $[g^a, g^b]$. Ogni suo punto dista al più $R$ da una potenza di $g$. Quindi $d(x, \langle g \rangle) \leq 2R + 2\delta$. Ogni classe laterale $\langle g \rangle x$ in $E(g)$ incontra la palla finita $B(2R + 2\delta)$, e le classi laterali sono in numero finito.

3. Il gruppo $E(g)$ agisce sull'insieme finito delle classi laterali $y\langle g \rangle$ in esso. Il nucleo è un sottogruppo normale di indice finito contenuto in $\langle g \rangle$. È quindi $\langle g^p \rangle$ per qualche $p \geq 1$. Per $x \in E(g)$ anche l'elemento $xg^px^{-1}$ lo genera, quindi è $g^p$ oppure $g^{-p}$. Quindi $g^{np} = xg^{mp}x^{-1} = g^{\pm mp}$, e $n = \pm m$.
:::

::: corollary cor:hypg-no-plane (Niente piani)
Un gruppo iperbolico non ha sottogruppi isomorfi a $\mathbb{Z}^2$.
:::

::: proof
Sia $g \neq 1$ un elemento di un sottogruppo isomorfo a $\mathbb{Z}^2$. Il sottogruppo è contenuto nel centralizzatore di $g$, e $\langle g \rangle$ ha indice infinito in esso. Ciò contraddice la parte 2 del teorema.
:::

::: example ex:hypg-not-hyperbolic (Due gruppi che non sono iperbolici)
1. Nel gruppo di Heisenberg $H(\mathbb{Z})$ gli elementi $x$ e $z$ generano un sottogruppo isomorfo a $\mathbb{Z}^2$. Quindi $H(\mathbb{Z})$ non è iperbolico. Una seconda ragione è la parte 1 del teorema, poiché $|z^k| \leq 4\sqrt{k} + 4$ (@prop:wmet-heisenberg-centre).
2. In $BS(1, 2)$ si ha $tat^{-1} = a^2$, e $a$ ha ordine infinito (@prop:wmet-bs-normal). Per la parte 3 del teorema, $BS(1, 2)$ non è un sottogruppo di un gruppo iperbolico. Però non ha sottogruppi isomorfi a $\mathbb{Z}^2$ (@chk:hypg-subgroups).
:::

::: check chk:hypg-subgroups
1. Dimostra che ogni elemento $u \neq 1$ di un gruppo libero è retto rispetto a una base e con $\delta = 0$. Scrivi la sua parola ridotta come $xvx^{-1}$ con $x$ il più lungo possibile.
2. Trova $E(g)$ per $g = a^2$ in $F(a, b)$.
3. Due applicazioni $u \mapsto 2^ku + d$ e $u \mapsto 2^lu + e$ commutano. Dimostra che $BS(1, 2)$ non ha sottogruppi isomorfi a $\mathbb{Z}^2$.
:::
