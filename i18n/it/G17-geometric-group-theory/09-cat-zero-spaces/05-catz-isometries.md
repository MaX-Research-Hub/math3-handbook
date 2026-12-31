---
title: Isometrie
source: content/G17-geometric-group-theory/09-cat-zero-spaces/05-catz-isometries.md
source_hash: "512967b7"
translator: agent
reviewed_by: ""
---

Una traslazione del piano sposta tutti i punti della stessa distanza. Una rotazione ha un punto fisso, e gli altri punti si spostano tanto più quanto più sono lontani. La funzione $x \mapsto d(x, gx)$ distingue questi due casi.

::: definition def:catz-translation-length (Lunghezza di traslazione)
Sia $g$ un'isometria di uno spazio metrico $X$. La sua **lunghezza di traslazione** è $\ell(g) = \inf_{x \in X} d(x, gx)$, e $\operatorname{Min}(g)$ è l'insieme di tutti gli $x$ tali che $d(x, gx) = \ell(g)$.
:::

Se $h$ è un'altra isometria, allora $d(hx, hgh^{-1}hx) = d(x, gx)$. Quindi
$$ \ell(hgh^{-1}) = \ell(g) , \qquad \operatorname{Min}(hgh^{-1}) = h \operatorname{Min}(g) . $$ {#eq:catz-conjugate}
Se $h$ commuta con $g$, allora $h$ manda $\operatorname{Min}(g)$ in se stesso. In uno spazio CAT(0) l'isometria $g$ manda geodetiche in geodetiche, quindi $x \mapsto d(x, gx)$ è convessa su ogni geodetica per l'@eq:catz-convex. Quindi $\operatorname{Min}(g)$ è chiuso e convesso.

::: definition def:catz-semisimple (Isometria semisemplice)
Un'isometria $g$ è un'**isometria semisemplice** se $\operatorname{Min}(g) \neq \emptyset$. È *ellittica* se ha un punto fisso, e *iperbolica* se è semisemplice con $\ell(g) > 0$.
:::

::: example ex:catz-isometries (Tre isometrie)
1. La glissoriflessione $g(x, y) = (x + 1, -y)$ del piano ha $d(p, gp) = \sqrt{1 + 4y^2}$ per $p = (x, y)$. Quindi $\ell(g) = 1$, e $\operatorname{Min}(g)$ è la retta $y = 0$ (@fig:catz-axis).
2. Sia $g(z) = 2z$ su $\mathbb{H}^2$. Per l'@eq:qiso-half-plane, $\cosh d(z, 2z) = 1 + \frac{|z|^2}{4 (\operatorname{Im} z)^2}$. Questo è minimo sull'asse immaginario, con valore $\frac54 = \cosh \log 2$. Quindi $\ell(g) = \log 2 = 0.693$.
3. Per $g(z) = z + 1$ su $\mathbb{H}^2$ si ha $\cosh d(z, z + 1) = 1 + \frac{1}{2(\operatorname{Im} z)^2}$. Quindi $\ell(g) = 0$, ma $g$ non ha punti fissi e non è semisemplice.
:::

::: figure fig:catz-axis {fig=g17-catz-axis width=1.0}
(a) Una glissoriflessione con $\ell(g) = 1$. Il punto $x$ si sposta di $1.887$. Il cammino dal punto medio $m$ di $[x, gx]$ attraverso $gx$ fino a $gm$ ha uno spigolo, quindi $m$ si sposta di meno. (b) L'applicazione $z \mapsto 2z$ di $\mathbb{H}^2$ sposta $i$ di $0.693$ lungo l'asse e $1 + i$ di $0.962$.
:::

Una retta che $g$ sposta in se stessa di una distanza positiva, $g c(t) = c(t + a)$, è un *asse* di $g$.

::: proposition prop:catz-axis (Assi)
Sia $g$ un'isometria di uno spazio CAT(0) $X$.

1. Se $g$ è iperbolica, allora ogni punto di $\operatorname{Min}(g)$ sta su una retta geodetica $c$ con $g c(t) = c(t + \ell(g))$ per ogni $t$.
2. Se una retta geodetica $c$ soddisfa $g c(t) = c(t + a)$ per ogni $t$ con $a > 0$, allora $g$ è iperbolica, $\ell(g) = a$, e $c$ sta in $\operatorname{Min}(g)$.
3. Se $g$ è semisemplice, allora $g^n$ è semisemplice e $\ell(g^n) = |n|\,\ell(g)$ per ogni $n \in \mathbb{Z}$.
:::

::: proof
1. Sia $x \in \operatorname{Min}(g)$ e $\ell = \ell(g)$. Le geodetiche $g^n[x, gx]$ per $n \in \mathbb{Z}$ si incollano in un cammino $c \colon \mathbb{R} \to X$ con $c(0) = x$ e $gc(t) = c(t + \ell)$. Sia $m = c(\frac{\ell}{2})$ il punto medio di $[x, gx]$. La parte di $c$ da $m$ attraverso $gx$ fino a $gm$ è formata da due geodetiche di lunghezza $\frac{\ell}{2}$. Poiché $d(m, gm) \geq \ell$, la disuguaglianza triangolare qui è un'uguaglianza, e questa parte di $c$ è una geodetica. Quindi $c$ conserva le distanze vicino al parametro $\ell$, e per le potenze di $g$ vicino a tutti i multipli di $\ell$. Tra loro $c$ è una geodetica per definizione. Quindi $c$ è una geodetica locale, e per la @prop:catz-geodesics è una retta geodetica.
2. Sia $y \in X$ e $n \geq 1$. Allora
$$ n\, d(y, gy) \geq d(y, g^n y) \geq d(c(0), g^n c(0)) - 2d(y, c(0)) = na - 2d(y, c(0)) . $$
Dividi per $n$ e fai tendere $n$ all'infinito. Quindi $d(y, gy) \geq a$, con uguaglianza su $c$.
3. Se $g$ ha un punto fisso, allora $g^n$ ha lo stesso punto fisso. Sia $g$ iperbolica con la retta $c$ della parte 1. Per $n > 0$ si ha $g^n c(t) = c(t + n\ell)$, e la parte 2 si applica a $g^n$. Per $n < 0$ usa la retta $t \mapsto c(-t)$. Il caso $n = 0$ è ovvio.
:::

::: lemma lem:catz-invariant (Insiemi invarianti)
Sia $g$ un'isometria di uno spazio CAT(0) $X$, e sia $C \subseteq X$ convesso, completo e non vuoto con $gC = C$. La restrizione di $g$ a $C$ ha lunghezza di traslazione $\ell(g)$. Se $g$ è semisemplice, lo è anche la restrizione.
:::

::: proof
Sia $\pi$ la proiezione su $C$. Il punto più vicino di $gC = C$ a $gx$ è $g\pi(x)$, quindi $\pi(gx) = g\pi(x)$. Per la @prop:catz-projection si ha $d(\pi(x), g\pi(x)) \leq d(x, gx)$. Quindi l'estremo inferiore su $C$ non è maggiore di $\ell(g)$, e $\pi$ manda $\operatorname{Min}(g)$ in $\operatorname{Min}(g) \cap C$.
:::

::: proposition prop:catz-geometric (Elementi in un'azione geometrica)
Sia un gruppo $G$ che agisce geometricamente su uno spazio CAT(0) $X$. Allora ogni $g \in G$ è semisemplice. Ha un punto fisso esattamente quando il suo ordine è finito. Quindi $\ell(g) > 0$ per ogni elemento $g$ di ordine infinito.
:::

::: proof
Sia $X = \bigcup_{h \in G} hK$ con un insieme compatto $K$. Scegli $x_n$ con $d(x_n, gx_n) \to \ell(g)$ e $h_n \in G$ con $y_n = h_n^{-1}x_n \in K$. Con $g_n = h_n^{-1}gh_n$ si ha $d(y_n, g_n y_n) = d(x_n, gx_n)$. Quindi esiste una palla $B$ che contiene tutti i $y_n$ e tutti i $g_n y_n$, e solo un numero finito di elementi di $G$ compare tra i $g_n$. Passiamo a una sottosuccessione per cui $g_n = g'$ è costante e $y_n$ tende a un punto $y \in K$. Allora $d(y, g'y) = \ell(g) = \ell(g')$ per l'@eq:catz-conjugate, quindi $g'$ è semisemplice. Poiché $g$ è coniugato a $g'$, anche $g$ è semisemplice.

Se l'ordine di $g$ è finito, allora $g$ ha un punto fisso per il @thm:catz-fixed-point, poiché $X$ è completo (@lem:catz-proper). Viceversa sia $gx = x$. Tutte le potenze $g^n$ fissano $x$. Sono un numero finito di elementi, poiché l'azione è geometrica. Quindi l'ordine di $g$ è finito.
:::

::: check chk:catz-isometries
1. Calcola $\ell(g)$ e $\operatorname{Min}(g)$ per la rotazione del piano di $90$ gradi attorno a $0$, e per il moto elicoidale $g(x, y, z) = (-y, x, z + 1)$ di $E^3$.
2. Sia $g(z, t) = (z + 1, t + 1)$ su $\mathbb{H}^2 \times \mathbb{R}$. L'isometria $g$ è semisemplice?
:::
