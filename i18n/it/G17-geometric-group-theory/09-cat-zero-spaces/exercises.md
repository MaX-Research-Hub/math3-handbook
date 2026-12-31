---
title: Esercizi
source: content/G17-geometric-group-theory/09-cat-zero-spaces/exercises.md
source_hash: "544d104e"
translator: agent
reviewed_by: ""
---

::: exercise exr:catz-tripod {level=1}
Un tripode ha le gambe $1, 2, 3$. Calcola le sue tre mediane e confrontale con le mediane del triangolo di confronto.
:::

::: exercise exr:catz-circle {level=1}
Dimostra che una circonferenza di lunghezza $L$ non è uno spazio CAT(0). Trova $p, x, y$ e un punto medio $m$ per cui l'@eq:catz-cn è falsa.
:::

::: exercise exr:catz-max-norm {level=1}
Dimostra che $\mathbb{R}^2$ con la distanza $\max(|x_1 - y_1|, |x_2 - y_2|)$ non è uno spazio CAT(0). Trova tutti i punti medi di $(0, 0)$ e $(2, 0)$.
:::

::: exercise exr:catz-tree-lengths {level=1}
Il gruppo libero su $a, b$ agisce sul suo grafo di Cayley, un albero. Trova le lunghezze di traslazione e gli assi di $a$, $ab$ e $aba^{-1}$.
:::

::: exercise exr:catz-convex-subset {level=2}
Dimostra che un sottoinsieme convesso di uno spazio CAT(0) è uno spazio CAT(0). Il piano privato di un disco aperto è uno spazio CAT(0) con la distanza data dalle lunghezze dei cammini?
:::

::: exercise exr:catz-limit {level=2}
Sia $g$ un'isometria di uno spazio CAT(0) $X$ e sia $x \in X$. Dimostra che $\frac1n d(x, g^nx) \to \ell(g)$. Confronta $m$ e $gm$ per il punto medio $m$ di $[x, gx]$.
:::

::: exercise exr:catz-convex-distance {level=2}
Dimostra l'@eq:catz-convex. Sia $C$ un sottoinsieme convesso di uno spazio CAT(0). Dimostra che la distanza da $C$ è una funzione convessa su ogni geodetica.
:::

::: exercise exr:catz-genus-two {level=2}
Incolla tre quadrati lungo le parole $abAP$, $pBqD$ e $cdCQ$. Dimostra che il risultato è una superficie di genere $2$ con un vertice. Una superficie chiusa di genere $g \geq 2$ è formata da quadrati, almeno cinque in ogni vertice. Quanti vertici può avere al più?
:::

::: exercise exr:catz-two-trees {level=3}
Sia $F$ libero di rango $2$ e sia $T$ il suo albero. Dimostra che $F \times F$ agisce geometricamente su $T \times T$. Per due rette $c, c'$ che passano per il vertice $1$ di $T$ il prodotto $c \times c'$ è un piano piatto. Quando un sottogruppo $\mathbb{Z}^2$ di $F \times F$ agisce su questo piano con quoziente compatto?
:::

::: exercise exr:catz-central {level=3}
Sia $z$ un elemento centrale di ordine infinito in un gruppo CAT(0) $G$. Trova un omomorfismo $\varphi \colon G \to \mathbb{Z}$ con $\varphi(z) \neq 0$ e un sottogruppo $N \times \langle z \rangle$ di indice finito. Perché questo esclude di nuovo il gruppo di Heisenberg?
:::

::: exercise exr:catz-braids {level=3}
Dimostra che il gruppo delle trecce $B_3$ dell'@eq:pres-braid-group è $\langle x, y \mid x^2 = y^3 \rangle$. Incolla una striscia di larghezza $1$ a due circonferenze, con un bordo che gira due volte attorno alla prima e l'altro bordo tre volte attorno alla seconda. Dimostra che $B_3$ agisce geometricamente sul prodotto di un albero e una retta.
:::

::: exercise exr:catz-solvable {level=4 source=gromollwolf1971}
Sia $S$ un sottogruppo risolubile di un gruppo CAT(0) $G$. Dimostra che $S$ è finitamente generato e ha un sottogruppo abeliano di indice finito. Dimostra prima che una successione crescente di sottogruppi, tutti con un sottogruppo abeliano di indice finito, si ferma.
:::

::: exercise exr:catz-random-centre {level=2 compute=true}
Prendi $1000$ vertici casuali di un albero casuale con $5000$ vertici, e $1000$ punti casuali di un disco di raggio $3$ in $\mathbb{H}^2$. Calcola il raggio circoscritto e la metà della distanza massima.
:::

::: exercise exr:catz-lean-cn {level=2 lean=true}
Dimostra in Lean che l'@eq:catz-cn è un'uguaglianza in ogni spazio vettoriale reale con prodotto scalare.
:::

## Approfondimenti

1. Un topografo conosce solo le distanze tra i punti. Come può scoprire che non vive su una sfera?
2. Due formiche camminano lungo rette parallele in uno spazio CAT(0). Che cosa possono dire sullo spazio tra loro?
