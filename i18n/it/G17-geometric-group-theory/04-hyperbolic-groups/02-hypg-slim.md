---
title: Triangoli sottili
source: content/G17-geometric-group-theory/04-hyperbolic-groups/02-hypg-slim.md
source_hash: "9851c5d7"
translator: agent
reviewed_by: ""
---

Per $r \geq 0$ l'$r$-intorno di un insieme $A$ è $N_r(A) = \{ p : d(p, A) \leq r \}$. Un triangolo geodetico con vertici $x, y, z$ è formato da tre geodetiche $[x, y]$, $[y, z]$ e $[z, x]$, i suoi lati.

::: definition def:hypg-slim (Triangolo sottile)
Sia $\delta \geq 0$. Un **triangolo sottile** con costante $\delta$ è un triangolo geodetico in cui ogni lato sta nel $\delta$-intorno dell'unione degli altri due lati.
:::

::: definition def:hypg-hyperbolic (Spazio iperbolico)
Uno spazio metrico geodetico è $\delta$-iperbolico se tutti i suoi triangoli geodetici sono sottili con costante $\delta$. È uno **spazio iperbolico di Gromov** se è $\delta$-iperbolico per qualche $\delta \geq 0$.
:::

Per la @prop:hypg-plane il piano $\mathbb{H}^2$ è iperbolico con $\delta = \log(1 + \sqrt2)$. Uno spazio limitato è iperbolico, con il suo diametro come costante. Il piano euclideo non è iperbolico.

::: example ex:hypg-tree (Alberi)
Sia $T$ un albero con lati di lunghezza $1$. Tra due punti esiste un unico cammino senza ritorni, ed è l'unica geodetica. In un triangolo i cammini $[x, y]$ e $[x, z]$ hanno una parte iniziale comune $[x, m]$. Il cammino da $y$ a $m$ e poi a $z$ non ha ritorni, quindi è $[y, z]$. Così ogni lato sta nell'unione degli altri due, e $T$ è $0$-iperbolico.
:::

::: example ex:hypg-lattice (Il reticolo non è iperbolico)
Prendi il grafo di Cayley di $\mathbb{Z}^2$ rispetto ai generatori $(1, 0)$ e $(0, 1)$, e i vertici $(0, 0)$, $(2n, 0)$, $(0, 2n)$. Il lato da $(2n, 0)$ a $(0, 2n)$ passi per $(2n, 2n)$. La sua lunghezza è $4n$, la distanza tra gli estremi, quindi è una geodetica. Il punto $(n, 2n)$ su di esso ha distanza $n$ dal lato sull'asse verticale e $2n$ dall'altro lato. Quindi nessun $\delta$ funziona per tutti gli $n$.
:::

In un poligono con $n \geq 3$ lati geodetici in uno spazio $\delta$-iperbolico, ogni lato sta nel $(n - 2)\delta$-intorno dell'unione degli altri. Questo segue per induzione: una diagonale stacca un triangolo con questo lato e uno dei suoi vicini. Per i quadrilateri la costante è $2\delta$.

## Il prodotto di Gromov

Per quanto tempo due geodetiche che partono dallo stesso punto $o$ restano insieme? In un albero la risposta è una formula.

::: definition def:hypg-gromov-product (Prodotto di Gromov)
Sia $X$ uno spazio metrico e $o, y, z \in X$. Il **prodotto di Gromov** di $y$ e $z$ in $o$ è
$$ (y \mid z)_o = \tfrac12 \bigl( d(o, y) + d(o, z) - d(y, z) \bigr) . $$
:::

Per la disuguaglianza triangolare $0 \leq (y \mid z)_o \leq \min(d(o, y), d(o, z))$, e $(o \mid z)_y + (y \mid z)_o = d(o, y)$. Così ogni triangolo ha un treppiede con le stesse tre distanze tra i suoi estremi: i suoi rami hanno lunghezze $(y \mid z)_o$, $(o \mid z)_y$ e $(o \mid y)_z$ (@fig:hypg-product). In un albero il triangolo è questo treppiede, e $(y \mid z)_o$ è la lunghezza della parte comune di $[o, y]$ e $[o, z]$.

::: figure fig:hypg-product {fig=g17-hypg-product width=1.0}
(a) Un triangolo nel modello del disco. I tre punti contrassegnati dividono i lati nelle lunghezze dei prodotti di Gromov. (b) Il treppiede con le stesse distanze tra gli estremi.
:::

::: example ex:hypg-words (Inizi comuni di parole)
Nel gruppo libero $F(a, b)$ siano $g = ab^2a$, $h = ab^{-1}a$ e $k = ab^2b$, tutte parole ridotte. Il grafo di Cayley è un albero. Quindi $(g \mid h)_1 = 1$, la lunghezza dell'inizio comune $a$, e $(g \mid k)_1 = 3$ per $ab^2$. Come controllo, $g^{-1}k = a^{-1}b$ dà $\frac12(4 + 4 - 2) = 3$.
:::

::: lemma lem:hypg-product (Prodotti e distanze)
Sia $X$ $\delta$-iperbolico e $o, y, z \in X$.

1. $(y \mid z)_o \leq d(o, [y, z]) \leq (y \mid z)_o + 2\delta$.
2. Se $p \in [o, y]$ e $q \in [o, z]$ hanno la stessa distanza $t \leq (y \mid z)_o$ da $o$, allora $d(p, q) \leq 4\delta$.
:::

::: proof
1. Sia $p \in [y, z]$. Allora $d(o, y) \leq d(o, p) + d(p, y)$ e $d(o, z) \leq d(o, p) + d(p, z)$. La somma dà $(y \mid z)_o \leq d(o, p)$. Il lato $[y, z]$ è l'unione di due sue parti chiuse, i punti entro $\delta$ da $[o, y]$ e quelli entro $\delta$ da $[o, z]$. La prima contiene $y$ e la seconda $z$, e $[y, z]$ è connesso. Quindi esistono $p \in [y, z]$ e punti $u \in [o, y]$, $v \in [o, z]$ tali che $d(p, u) \leq \delta$ e $d(p, v) \leq \delta$. Ora
$$ d(y, z) = d(y, p) + d(p, z) \leq d(y, u) + d(v, z) + 2\delta \leq d(o, y) + d(o, z) - 2d(o, p) + 4\delta , $$
poiché $d(y, u) = d(o, y) - d(o, u)$ e $d(o, u) \geq d(o, p) - \delta$, e analogamente per $v$. Quindi $d(o, p) \leq (y \mid z)_o + 2\delta$.

2. Allo stesso modo esiste $p_0 \in [o, y]$ entro $\delta$ da qualche $q_0 \in [o, z]$ e da un punto di $[y, z]$. Poni $e_1 = d(o, p_0) + d(p_0, z) - d(o, z)$ e $e_2 = d(y, p_0) + d(p_0, z) - d(y, z)$. Tutti e due appartengono a $[0, 2\delta]$, e $2(y \mid z)_o = 2d(o, p_0) - e_1 + e_2$. Quindi $\lvert d(o, p_0) - (y \mid z)_o \rvert \leq \delta$.

Sia $t > d(o, p_0)$. Allora $a = d(p, p_0) = t - d(o, p_0) \leq \delta$, e $\lvert d(o, q_0) - t \rvert \leq \delta + a$. Quindi $d(p, q) \leq d(p, p_0) + d(p_0, q_0) + d(q_0, q) \leq a + \delta + \delta + a \leq 4\delta$.

Sia $t \leq d(o, p_0)$. Nel triangolo $o, p_0, q_0$ il punto $p$ è entro $\delta$ da un punto $u$ di $[o, q_0]$ o di $[p_0, q_0]$. Se $u \in [o, q_0]$, allora $\lvert d(o, u) - t \rvert \leq \delta$ e $d(p, q) \leq 2\delta$. Se $u \in [p_0, q_0]$, poni $a = d(p, p_0)$ e $b = d(p, q_0)$. Allora $a + b \leq 2\delta + d(p_0, q_0) \leq 3\delta$ e $d(q_0, q) = \lvert d(o, q_0) - t \rvert \leq a + \delta$. Quindi $d(p, q) \leq b + a + \delta \leq 4\delta$.
:::

## Una condizione su quattro punti

::: proposition prop:hypg-four-points (La condizione sui quattro punti)
Sia $X$ uno spazio metrico e $\eta \geq 0$. Considera la disuguaglianza
$$ (x \mid z)_o \geq \min\bigl( (x \mid y)_o, (y \mid z)_o \bigr) - \eta . $$ {#eq:hypg-four-points}

1. Se $X$ è $\delta$-iperbolico, allora l'@eq:hypg-four-points vale con $\eta = 3\delta$ per tutti gli $o, x, y, z \in X$.
2. Se $X$ è geodetico e l'@eq:hypg-four-points vale con $\eta$ per tutti gli $o, x, y, z \in X$, allora $X$ è $4\eta$-iperbolico.
:::

::: proof
1. Per il @lem:hypg-product esiste $p \in [x, z]$ tale che $d(o, p) \leq (x \mid z)_o + 2\delta$. È entro $\delta$ da un punto $w$ di $[x, y]$ o $[y, z]$. Allora $d(o, w) \leq (x \mid z)_o + 3\delta$, e per lo stesso lemma $d(o, w)$ è almeno $(x \mid y)_o$ o almeno $(y \mid z)_o$.

2. Sia $p$ un punto del lato $[x, y]$ di un triangolo $x, y, z$. Poiché $(y \mid z)_x + (x \mid z)_y = d(x, y)$, si ha $d(x, p) \leq (y \mid z)_x$ oppure $d(y, p) \leq (x \mid z)_y$. I due casi sono analoghi, quindi sia $t = d(x, p) \leq (y \mid z)_x$. Sia $q \in [x, z]$ con distanza $t$ da $x$. Allora $(p \mid y)_x = t$ e $(z \mid q)_x = t$. Usiamo la disuguaglianza in $x$ due volte:
$$ (y \mid q)_x \geq \min\bigl( (y \mid z)_x, t \bigr) - \eta = t - \eta , \qquad (p \mid q)_x \geq \min\bigl( t, (y \mid q)_x \bigr) - \eta \geq t - 2\eta . $$
Ma $(p \mid q)_x = t - \frac12 d(p, q)$. Quindi $d(p, q) \leq 4\eta$.
:::

La condizione ha una forma senza punto base. Se inseriamo la definizione dei prodotti nell'@eq:hypg-four-points e rinominiamo i punti, otteniamo
$$ d(x, y) + d(z, t) \leq \max\bigl( d(x, z) + d(y, t), \; d(x, t) + d(y, z) \bigr) + 2\eta \qquad \text{per ogni } x, y, z, t . $$ {#eq:hypg-four-sums}
Quattro punti si dividono in due coppie in tre modi, il che dà tre somme di distanze. Quindi il valore minimo di $\eta$ è la metà della differenza massima possibile tra la somma maggiore e la seconda somma maggiore. In un albero le due somme maggiori sono sempre uguali. La Sezione 4.9 calcola $\eta$ per gli spazi metrici finiti. In questo capitolo «$\delta$-iperbolico» si riferisce sempre ai triangoli sottili, e allora l'@eq:hypg-four-points vale con $3\delta$.

::: check chk:hypg-slim
1. Calcola $(g \mid h)_1$ in $\mathbb{Z}^2$ per $g = (n, 0)$ e $h = (0, n)$, e per $g = (n, n)$ e $h = (n, 0)$.
2. I quattro punti $(0, 0), (n, 0), (0, n), (n, n)$ di $\mathbb{Z}^2$: quali sono le tre somme nell'@eq:hypg-four-sums, e quale $\eta$ richiedono?
3. Una circonferenza di lunghezza $1$ è iperbolica? E le circonferenze di lunghezza $1, 2, 3, \dots$ unite in un punto comune formano uno spazio iperbolico?
:::
