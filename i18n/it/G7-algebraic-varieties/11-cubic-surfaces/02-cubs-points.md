---
title: Rette per un punto
source: content/G7-algebraic-varieties/11-cubic-surfaces/02-cubs-points.md
source_hash: "8a0c3d2d"
translator: agent
reviewed_by: ""
---

## Sezioni piane

::: definition def:cubs-surface (Superficie cubica)
Una **superficie cubica** è una varietà $S = V(F) \subset \mathbb{P}^3$ con una forma $F \ne 0$ di grado $3$ in quattro variabili. È una *superficie cubica liscia* se $F$ è una forma liscia, cioè se $F$ e le sue quattro derivate parziali non hanno uno zero comune in $\mathbb{P}^3$.
:::

::: lean def:cubs-surface
:::

Per la @prop:tspc-smooth-form la varietà $S$ è allora liscia di dimensione $2$, e $I(S) = (F)$. Quindi il piano tangente $\mathbb{T}_pS$ in un punto $p = [a]$ di $S$ ha equazione $\sum_j \frac{\partial F}{\partial x_j}(a) \, x_j = 0$. Il piano $x^3 = 0$ mostra che è meglio chiedere una forma liscia e non solo una varietà liscia.

Per trovare le rette su $S$ tagliamo $S$ con piani. Sia $H$ un piano. Scegli coordinate $x, y, z, w$ tali che $H$ sia $w = 0$. Allora $F_H(x, y, z) = F(x, y, z, 0)$ è $0$ oppure una forma di grado $3$ su $H = \mathbb{P}^2$, e $S \cap H$ è il suo insieme degli zeri. Chiamiamo $F_H$ la *sezione* di $S$ per $H$.

::: proposition prop:cubs-plane-sections (Sezioni piane) {lean="none: Mathlib has no smooth cubic surfaces with their tangent planes and no factorization of plane cubics, so the plane sections have no statement there"}
Sia $S = V(F)$ una superficie cubica liscia e $H$ un piano.

1. $F_H \ne 0$, e $F_H$ non ha fattori multipli.
2. $S \cap H$ è una curva cubica irriducibile, oppure una conica irriducibile e una retta, oppure l'unione di tre rette distinte.
3. Un punto $p \in S \cap H$ è un punto singolare di $F_H$ esattamente quando $H = \mathbb{T}_pS$.
4. $S$ è irriducibile.
:::

::: proof
*Parte 1.* Vale $F = wQ + F_H(x, y, z)$ con una forma $Q$ di grado $2$ in $x, y, z, w$. Supponi che $F_H = g^2h$ con forme lineari $g \ne 0$ e $h$ in $x, y, z$. Questo copre tutti i casi contrari all'enunciato, anche $F_H = 0$ con $h = 0$. L'insieme $w = g = 0$ è una retta. Quindi ha un punto $p$ con $Q(p) = 0$ (@prop:pvar-line-hypersurface). Tutte le derivate dei prodotti $wQ$ e $g^2h$ sono somme di termini con un fattore $w$, $g$ o $Q$. Quindi $F$ e le sue derivate sono $0$ in $p$. Questa è una contraddizione.

*Parte 2.* Ne segue. I fattori di $F_H$ hanno grado $3$, oppure $2$ e $1$, oppure $1$, $1$ e $1$, e non sono proporzionali tra loro.

*Parte 3.* Il punto $p$ è singolare su $F_H$ esattamente quando le derivate di $F$ rispetto a $x$, $y$, $z$ sono $0$ in $p$. Questo significa che l'equazione di $\mathbb{T}_pS$ è un multiplo di $w$.

*Parte 4.* Se $S$ è riducibile, allora $F$ ha un fattore proprio, e un fattore è lineare. La sezione per il piano di questo fattore è $0$, contro la parte 1.
:::

## Al massimo tre rette

::: proposition prop:cubs-three-lines (Rette per un punto) {lean="none: Mathlib has no tangent planes of a cubic surface with the lines through a point, so this statement is not there"}
Sia $p$ un punto di una superficie cubica liscia $S = V(F)$.

1. Tutte le rette per $p$ che stanno su $S$ stanno nel piano tangente $H = \mathbb{T}_pS$.
2. Ce ne sono al massimo tre.
3. Ce ne sono esattamente tre se e solo se $p$ è un punto di molteplicità $3$ su $F_H$. Allora $S \cap H$ è l'unione delle tre rette.
:::

::: proof
Sia $p = [a]$. Se la retta per $p$ e $[v]$ sta su $S$, allora $F(a + tv) = 0$ per ogni $t$. Il coefficiente di $t$ in questo polinomio è $\sum_j \frac{\partial F}{\partial x_j}(a) \, v_j$. Quindi $[v] \in \mathbb{T}_pS$, e questa è la parte 1. Le rette sono allora contenute in $S \cap H$, e ognuna di queste dà un fattore lineare di $F_H \ne 0$. Quindi ce ne sono al massimo tre. L'@exr:cubs-three-lines chiede la parte 3.
:::

Si verificano tutti i casi (@fig:cubs-point). La maggior parte dei punti di $S$ non sta su nessuna retta di $S$, poiché vedremo che $S$ ha solo un numero finito di rette.

::: figure fig:cubs-point {fig=g7-cubs-point width=0.95}
La sezione di una superficie cubica liscia per il piano tangente in un punto $p$ che sta su una, due o tre rette della superficie. Con una retta c'è anche una conica per $p$. Con due rette, la terza retta del piano non contiene $p$.
:::

Tre rette per un punto sono un'eccezione, e i punti in cui questo accade hanno un nome.

::: definition def:cubs-eckardt (Punto di Eckardt)
Un punto $p$ di una superficie cubica liscia $S$ è un **punto di Eckardt** di $S$ se tre rette di $S$ passano per $p$.
:::

::: lean def:cubs-eckardt
:::

::: example ex:cubs-eckardt-fermat (Punti di Eckardt della superficie di Fermat)
Sia $\operatorname{char} k \ne 3$ e sia $S$ la superficie di Fermat @eq:cubs-fermat. In $p = [1 : -\omega : 0 : 0]$ con $\omega^3 = 1$ le derivate sono $3$, $3\omega^2$, $0$, $0$. Quindi il piano tangente è $x + \omega^2y = 0$. In questo piano $x^3 = -y^3$, e la sezione è $z^3 + w^3$. È un prodotto di tre forme lineari che sono $0$ in $p$. Quindi $p$ è un punto di Eckardt, e le rette sono $x + \omega^2y = z + \omega'w = 0$. Ci sono $6$ coppie di variabili e $3$ radici cubiche. Quindi la superficie ha almeno $18$ punti di Eckardt. La @sec:cubs-real dimostra che non ce ne sono altri se la caratteristica non è $2$, e che la caratteristica $2$ è diversa.
:::

::: check chk:cubs-points
1. La superficie $xyz = w^3$ contiene il punto $p = [0 : 0 : 1 : 0]$. $p$ è un punto liscio? Quali rette della superficie passano per $p$?
2. La sezione di una superficie cubica liscia per un piano $H$ è formata da tre rette che non passano per uno stesso punto. In quali punti di $S$ è $H$ il piano tangente?
3. Perché infiniti punti di una superficie cubica liscia non possono avere lo stesso piano tangente?
:::
