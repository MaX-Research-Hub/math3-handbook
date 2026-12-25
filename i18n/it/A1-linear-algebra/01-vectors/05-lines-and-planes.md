---
title: Rette e piani
source: content/A1-linear-algebra/01-vectors/05-lines-and-planes.md
source_hash: "18455ffc"
translator: agent
reviewed_by: ""
---

Una barca parte dal punto $\mathbf{p} = (1, 3)$ e ogni ora si sposta di $\mathbf{d} = (2, -1)$. Dopo $t$ ore si trova in $\mathbf{p} + t\mathbf{d} = (1 + 2t, 3 - t)$. Un $t$ negativo dice dove si trovava prima di allora. La @fig:line-parametric segna le posizioni per $t = -1, 0, 1, 2, 3$; tutte stanno su una retta.

::: figure fig:line-parametric {fig=a1-line-parametric width=0.7}
La retta per $\mathbf{p} = (1, 3)$ nella direzione $\mathbf{d} = (2, -1)$. I punti segnati sono $\mathbf{p} + t\mathbf{d}$ per $t = -1, 0, 1, 2, 3$. La stessa retta è l'insieme delle soluzioni di $x + 2y = 7$.
:::

::: definition def:line (Retta)
Siano $\mathbf{p}$ e $\mathbf{d}$ vettori in $\mathbb{R}^n$ con $\mathbf{d} \neq \mathbf{0}$. La **retta** per $\mathbf{p}$ nella direzione $\mathbf{d}$ è l'insieme
$$ \{\, \mathbf{p} + t\mathbf{d} : t \in \mathbb{R} \,\} . $$
La formula $\mathbf{x} = \mathbf{p} + t\mathbf{d}$ è un'equazione [parametrica]{.idx} della retta, con [parametro]{.idx} $t$.
:::

La retta per l'origine nella direzione $\mathbf{d}$ è $\operatorname{span}(\mathbf{d})$, come nella @sec:linear-combinations. Ogni altra retta è un sottospazio generato, spostato dall'origine del vettore $\mathbf{p}$. Una retta ha molte equazioni parametriche: ogni suo punto può fare da $\mathbf{p}$ e ogni multiplo non nullo di $\mathbf{d}$ da direzione.

A scuola la retta della barca si scrive con una sola equazione. Il punto $(x, y) = (1 + 2t, 3 - t)$ soddisfa $x + 2y = 1 + 2t + 6 - 2t = 7$ per ogni $t$. Leggi il primo membro come un prodotto scalare: $x + 2y = (1, 2) \cdot (x, y)$. Il vettore $(1, 2)$ è ortogonale alla direzione $(2, -1)$, poiché $2 - 2 = 0$. Quindi l'equazione dice che la retta è l'insieme dei punti $\mathbf{x}$ tali che $(1, 2) \cdot \mathbf{x} = 7$.

## L'equazione normale di un piano

Nello spazio un'equazione di questo tipo dà un piano. Pensa al piano di un tavolo e a una matita in piedi sul tavolo. Ogni freccia che sta nel piano del tavolo è ortogonale alla matita. Quindi un punto $\mathbf{x}$ sta nel piano per $\mathbf{p}$ esattamente quando $\mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) = 0$, dove $\mathbf{n}$ è la direzione della matita. Questa è l'equazione $\mathbf{n} \cdot \mathbf{x} = c$ con il numero $c = \mathbf{n} \cdot \mathbf{p}$.

::: definition def:plane (Piano)
Sia $\mathbf{n}$ un vettore in $\mathbb{R}^3$ con $\mathbf{n} \neq \mathbf{0}$ e sia $c$ un numero reale. Il **piano** di equazione $\mathbf{n} \cdot \mathbf{x} = c$ è l'insieme
$$ \{\, \mathbf{x} \in \mathbb{R}^3 : \mathbf{n} \cdot \mathbf{x} = c \,\} . $$
Il vettore $\mathbf{n}$ è un **vettore normale** del piano, e $\mathbf{n} \cdot \mathbf{x} = c$ è un'equazione [normale]{.idx} del piano.
:::

In coordinate, con $\mathbf{n} = (a, b, d)$, l'equazione diventa $ax + by + dz = c$. Due punti $\mathbf{x}$ e $\mathbf{y}$ del piano danno $\mathbf{n} \cdot (\mathbf{x} - \mathbf{y}) = c - c = 0$: ogni freccia tra due punti del piano è ortogonale a $\mathbf{n}$.

::: example ex:plane-three-points (Il piano per tre punti)
Trova il piano per $P = (3, 0, 0)$, $Q = (0, 2, 0)$ e $R = (0, 0, 1)$. Le frecce $Q - P = (-3, 2, 0)$ e $R - P = (-3, 0, 1)$ stanno nel piano, quindi un vettore normale $\mathbf{n} = (a, b, d)$ deve soddisfare
$$ -3a + 2b = 0, \qquad -3a + d = 0 . $$
Scegli $a = 2$; allora $b = 3$ e $d = 6$, quindi $\mathbf{n} = (2, 3, 6)$. Il numero $c$ è $\mathbf{n} \cdot P = 6$. Il piano è $2x + 3y + 6z = 6$, disegnato nella @fig:plane-normal. Verifica: $Q$ dà $6$ e $R$ dà $6$.
:::

::: figure fig:plane-normal {fig=a1-plane-normal width=0.65}
Il piano $2x + 3y + 6z = 6$ per $P = (3, 0, 0)$, $Q = (0, 2, 0)$ e $R = (0, 0, 1)$, con il suo vettore normale $\mathbf{n} = (2, 3, 6)$. Il vettore normale è ortogonale alle frecce da $P$ a $Q$ e da $P$ a $R$.
:::

Anche un piano ha una forma parametrica. Nell'@ex:plane-three-points ogni punto del piano è $P + s(Q - P) + t(R - P)$ per numeri reali $s$ e $t$. In generale il piano per $\mathbf{p}$ che contiene le direzioni $\mathbf{a}$ e $\mathbf{b}$, nessuna delle quali è multiplo dell'altra, è l'insieme dei punti $\mathbf{p} + s\mathbf{a} + t\mathbf{b}$. Per passare dalla forma parametrica alla forma normale serve un vettore ortogonale sia a $\mathbf{a}$ sia a $\mathbf{b}$; la @sec:cross-product dà una formula per ottenerlo.

In $\mathbb{R}^3$, un'equazione in $x$, $y$, $z$ descrive un piano, anche se manca una lettera. L'equazione $x + 2y = 7$ in $\mathbb{R}^3$ è il piano con vettore normale $(1, 2, 0)$: si alza in verticale sopra la retta della @fig:line-parametric, e $z$ può assumere qualunque valore.

## La distanza da un punto a un piano

Quanto dista il punto $\mathbf{q} = (1, 1, 1)$ dal piano $2x + 3y + 6z = 6$? Il punto più vicino del piano è il piede della perpendicolare da $\mathbf{q}$, quindi partiamo da $\mathbf{q}$ e seguiamo il vettore normale fino al piano. Nella @fig:point-plane-distance la distanza è anche la lunghezza dell'ombra di $\mathbf{q} - \mathbf{p}$ sul vettore normale, per un punto $\mathbf{p}$ del piano.

::: proposition prop:point-plane-distance (Distanza da un punto a un piano)
Sia $H$ il piano $\mathbf{n} \cdot \mathbf{x} = c$ in $\mathbb{R}^3$, con $\mathbf{n} \neq \mathbf{0}$, e sia $\mathbf{q}$ un vettore in $\mathbb{R}^3$. Poni
$$ \mathbf{f} = \mathbf{q} - \frac{\mathbf{n} \cdot \mathbf{q} - c}{\lVert \mathbf{n} \rVert^2} \, \mathbf{n} . $$
Allora $\mathbf{f}$ sta in $H$, e per ogni punto $\mathbf{x}$ di $H$,
$$ \lVert \mathbf{q} - \mathbf{x} \rVert \geq \lVert \mathbf{q} - \mathbf{f} \rVert = \frac{|\mathbf{n} \cdot \mathbf{q} - c|}{\lVert \mathbf{n} \rVert} . $$
:::

::: proof
Poni $s = (\mathbf{n} \cdot \mathbf{q} - c) / \lVert \mathbf{n} \rVert^2$, così che $\mathbf{f} = \mathbf{q} - s\mathbf{n}$. Allora $\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{q} - s\, \mathbf{n} \cdot \mathbf{n} = \mathbf{n} \cdot \mathbf{q} - (\mathbf{n} \cdot \mathbf{q} - c) = c$, quindi $\mathbf{f}$ sta in $H$. Sia $\mathbf{x}$ in $H$. Allora $\mathbf{n} \cdot (\mathbf{f} - \mathbf{x}) = c - c = 0$, quindi $\mathbf{q} - \mathbf{f} = s\mathbf{n}$ è ortogonale a $\mathbf{f} - \mathbf{x}$. Per la @prop:pythagoras,
$$ \lVert \mathbf{q} - \mathbf{x} \rVert^2 = \lVert \mathbf{q} - \mathbf{f} \rVert^2 + \lVert \mathbf{f} - \mathbf{x} \rVert^2 \geq \lVert \mathbf{q} - \mathbf{f} \rVert^2 . $$
Infine, $\lVert \mathbf{q} - \mathbf{f} \rVert = |s| \, \lVert \mathbf{n} \rVert = |\mathbf{n} \cdot \mathbf{q} - c| / \lVert \mathbf{n} \rVert$ per la @prop:length-rules.
:::

Il numero $|\mathbf{n} \cdot \mathbf{q} - c| / \lVert \mathbf{n} \rVert$ è la [distanza da un punto a un piano]{.idx}, e $\mathbf{f}$ è il [piede della perpendicolare]{.idx}. La dimostrazione mostra che $\mathbf{f}$ è l'unico punto del piano a distanza minima: la disuguaglianza è un'uguaglianza solo quando $\mathbf{f} - \mathbf{x} = \mathbf{0}$.

::: example ex:point-plane-distance (Una distanza)
Per $\mathbf{q} = (1, 1, 1)$ e il piano $2x + 3y + 6z = 6$: $\mathbf{n} \cdot \mathbf{q} = 11$ e $\lVert \mathbf{n} \rVert = \sqrt{4 + 9 + 36} = 7$, quindi la distanza è $|11 - 6| / 7 = \tfrac57$. Il piede è
$$ \mathbf{f} = (1, 1, 1) - \tfrac{5}{49}(2, 3, 6) = \left( \tfrac{39}{49}, \tfrac{34}{49}, \tfrac{19}{49} \right) , $$
e infatti $2 \cdot 39 + 3 \cdot 34 + 6 \cdot 19 = 294 = 6 \cdot 49$. La distanza dall'origine allo stesso piano è $|0 - 6| / 7 = \tfrac67$.
:::

::: figure fig:point-plane-distance {fig=a1-point-plane-distance width=0.65}
La distanza $\tfrac57$ da $\mathbf{q} = (1, 1, 1)$ al piano $2x + 3y + 6z = 6$. Il segmento da $\mathbf{q}$ al piede della perpendicolare è parallelo a $\mathbf{n}$. La sua lunghezza è la lunghezza dell'ombra di $\mathbf{q} - \mathbf{p}$ su $\mathbf{n}$, per il punto $\mathbf{p} = P$ del piano.
:::

::: lean prop:point-plane-distance
:::

::: pitfall
I numeri in un'equazione normale non sono le coordinate di un punto del piano. Il piano $2x + 3y + 6z = 6$ non contiene $(2, 3, 6)$: quel vettore dà $4 + 9 + 36 = 49$. I coefficienti danno una direzione, il vettore normale.
:::

::: pitfall
Non dimenticare di dividere per $\lVert \mathbf{n} \rVert$. Il numero $|\mathbf{n} \cdot \mathbf{q} - c|$ cambia se moltiplichi l'equazione per 2, ma la distanza no.
:::

::: check chk:lines-and-planes
1. Dai un'equazione parametrica della retta per $(1, 0, 2)$ e $(3, 1, 0)$.
2. Il punto $(1, 1, 1)$ sta sul piano $x - 2y + z = 0$? Dai un vettore normale di questo piano.
3. Trova la distanza dall'origine al piano $x + 2y + 2z = 9$.
:::
