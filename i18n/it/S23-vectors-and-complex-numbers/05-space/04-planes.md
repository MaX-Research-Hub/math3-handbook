---
title: Piani
source: content/S23-vectors-and-complex-numbers/05-space/04-planes.md
source_hash: "ecfb354b"
translator: agent
reviewed_by: ""
---

Un falegname controlla con un filo a piombo che il ripiano di un tavolo sia in bolla. Il ripiano è in bolla quando il filo gli è perpendicolare. È l'idea della Sezione 2 del Capitolo 4, con una dimensione in più. Lì un punto e un vettore normale individuavano una retta nel piano. Qui un punto e un vettore normale individuano un piano nello spazio.

## L'equazione di un piano

Prendiamo un fatto dalla geometria. Sia $A$ un punto e $\mathbf{n}$ un vettore non nullo. I punti $P$ con $\overrightarrow{AP}$ perpendicolare a $\mathbf{n}$, insieme ad $A$, formano un [[plane>|piano]]: il piano per $A$ perpendicolare a $\mathbf{n}$. Chiamiamo $\mathbf{n}$ un [[normal-vector>|vettore normale]] del piano. Un filo a piombo lungo $\mathbf{n}$ per $A$ è perpendicolare a ogni retta del piano per $A$.

::: proposition prop:space-plane-equation (Equazione di un piano)
Sia $A$ un punto e $\mathbf{n} = (n_1, n_2, n_3)$ un vettore non nullo. Un punto $P$ appartiene al piano per $A$ con vettore normale $\mathbf{n}$ se e solo se
$$ \mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0. $$ {#eq:space-plane}
Con $\mathbf{p} = (x, y, z)$ e $c = \mathbf{n} \cdot \mathbf{a}$, questa è l'equazione $n_1 x + n_2 y + n_3 z = c$. Viceversa, per ogni $\mathbf{n}$ non nullo e ogni numero $c$, i punti con $n_1 x + n_2 y + n_3 z = c$ formano un piano con vettore normale $\mathbf{n}$.
:::

::: proof
La prima parte è il fatto di geometria: $\overrightarrow{AP} = \mathbf{p} - \mathbf{a}$ è perpendicolare a $\mathbf{n}$ esattamente quando il prodotto scalare è $0$, per la @prop:space-angle, e anche per $P = A$ il prodotto scalare è $0$. In componenti, $\mathbf{n} \cdot \mathbf{p} = n_1 x + n_2 y + n_3 z$, quindi l'@eq:space-plane diventa $n_1 x + n_2 y + n_3 z = \mathbf{n} \cdot \mathbf{a} = c$.

Per il viceversa, cerchiamo un punto $A$ con $\mathbf{n} \cdot \mathbf{a} = c$. Una componente di $\mathbf{n}$ non è $0$, diciamo $n_1$; allora $A = (c / n_1, 0, 0)$ funziona, e gli altri casi sono analoghi. L'equazione $\mathbf{n} \cdot \mathbf{p} = c$ diventa allora $\mathbf{n} \cdot \mathbf{p} = \mathbf{n} \cdot \mathbf{a}$, cioè l'@eq:space-plane. Per la prima parte, i suoi punti formano il piano per $A$ con vettore normale $\mathbf{n}$.
:::

::: lean prop:space-plane-equation
:::

La @fig:space-plane-normal mostra un pezzo di piano con il suo vettore normale. Come per le rette nel piano, il vettore normale si legge dall'equazione: il piano $2x - y + 3z = 6$ ha vettore normale $(2, -1, 3)$.

::: figure fig:space-plane-normal {fig=s23-space-plane-normal width=0.55}
Un piano per $A$ con vettore normale $\mathbf{n}$. Per ogni punto $P$ del piano, $\overrightarrow{AP}$ è perpendicolare a $\mathbf{n}$.
:::

::: example ex:space-plane-intercepts
Il piano $2x + 3y + 6z = 12$ incontra l'asse $x$ dove $y = z = 0$, quindi in $(6, 0, 0)$. Allo stesso modo incontra l'asse $y$ in $(0, 4, 0)$ e l'asse $z$ in $(0, 0, 2)$. Con questi tre punti si fa in fretta un disegno del piano (@fig:space-plane-intercepts). Un vettore normale è $(2, 3, 6)$, di modulo $\sqrt{4 + 9 + 36} = 7$.
:::

::: figure fig:space-plane-intercepts {fig=s23-space-plane-intercepts width=0.55}
Il piano $2x + 3y + 6z = 12$ taglia i tre assi in $(6, 0, 0)$, $(0, 4, 0)$ e $(0, 0, 2)$. Il triangolo colorato è la parte del piano davanti ai tre piani coordinati; le parti tratteggiate degli assi stanno dietro il piano.
:::

::: pitfall pit:space-equation-is-plane (Un'equazione nello spazio è un piano)
Nel piano, $x = 2$ è una retta. Nello spazio, $x = 2$ è un piano: tutti i punti $(2, y, z)$, una parete parallela al piano $yz$. Allo stesso modo, $y = 3x$ non è una retta nello spazio ma un piano verticale, poiché $z$ può assumere qualsiasi valore. Prima di disegnare un'equazione, chiediti se stai lavorando nel piano o nello spazio.
:::

Il vettore normale di un piano per tre punti $A$, $B$ e $C$ non allineati deve essere perpendicolare sia a $\overrightarrow{AB}$ sia a $\overrightarrow{AC}$. Quindi soddisfa due equazioni, che puoi risolvere a mano (@exr:space-plane-normal). In A1, *Algebra lineare*, il prodotto vettoriale dà un vettore così in un solo passo.

## Dove una retta incontra un piano

Sostituisci le equazioni parametriche della retta (@eq:space-line) nell'equazione del piano. Si ottiene un'equazione in $t$, come nell'@ex:line-meet-normal del Capitolo 4.

::: example ex:space-line-meets-plane
Dove la retta $\mathbf{r} = (1, 1, 0) + t(1, 1, 2)$ incontra il piano $x - y + 2z = 4$? Sostituisci $x = 1 + t$, $y = 1 + t$ e $z = 2t$ nell'equazione:
$$ (1 + t) - (1 + t) + 4t = 4, \qquad t = 1. $$
Il punto d'incontro è $(2, 2, 2)$ (@fig:space-line-plane).
:::

::: figure fig:space-line-plane {fig=s23-space-line-plane width=0.55}
La retta $\mathbf{r} = (1, 1, 0) + t(1, 1, 2)$ attraversa il piano $x - y + 2z = 4$ nel punto $(2, 2, 2)$, dove $t = 1$. La parte tratteggiata della retta sta dietro il piano.
:::

L'equazione in $t$ ha sempre la forma $(\mathbf{n} \cdot \mathbf{d})\,t = c - \mathbf{n} \cdot \mathbf{a}$. Se $\mathbf{n} \cdot \mathbf{d} \ne 0$, c'è esattamente una soluzione, e la retta attraversa il piano. Se $\mathbf{n} \cdot \mathbf{d} = 0$, la direzione è parallela al piano. Allora la retta sta nel piano se $A$ sta nel piano, e altrimenti non ha punti in comune con il piano.

## Distanza da un punto a un piano

La formula del Capitolo 4 per la distanza da un punto a una retta ha una gemella nello spazio. La dimostrazione è la stessa, con tre componenti.

::: theorem thm:space-distance-plane (Distanza da un punto a un piano)
Sia $\Pi$ il piano $n_1 x + n_2 y + n_3 z = c$ con $\mathbf{n} \ne \mathbf{0}$, e sia $P = (x_0, y_0, z_0)$. La distanza da $P$ a $\Pi$, cioè la distanza minima da $P$ a un punto di $\Pi$, è
$$ \frac{|n_1 x_0 + n_2 y_0 + n_3 z_0 - c|}{\sqrt{n_1^2 + n_2^2 + n_3^2}} = \frac{|\mathbf{n} \cdot \mathbf{p} - c|}{\lVert \mathbf{n} \rVert}. $$ {#eq:space-distance-plane}
:::

::: proof
Poniamo $k = (\mathbf{n} \cdot \mathbf{p} - c) / (\mathbf{n} \cdot \mathbf{n})$, e sia $F$ il punto con $\mathbf{f} = \mathbf{p} - k\mathbf{n}$. Allora $\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{p} - k\,\mathbf{n} \cdot \mathbf{n} = c$, quindi $F$ appartiene a $\Pi$. Per ogni punto $Q$ di $\Pi$, $\mathbf{n} \cdot \mathbf{q} = c$, e quindi
$$ \overrightarrow{FP} \cdot \overrightarrow{FQ} = k\mathbf{n} \cdot (\mathbf{q} - \mathbf{f}) = k(c - c) = 0. $$
Il triangolo $PFQ$ ha un angolo retto in $F$, e $PQ^2 = PF^2 + FQ^2 \ge PF^2$. Quindi la distanza è $PF = |k| \, \lVert \mathbf{n} \rVert = |\mathbf{n} \cdot \mathbf{p} - c| / \lVert \mathbf{n} \rVert$.
:::

::: lean thm:space-distance-plane
:::

Il riquadro qui sopra mostra il teorema così come lo enuncia Lean, l'assistente alle dimostrazioni.

Il punto $F$ della dimostrazione è il piede della perpendicolare da $P$ al piano. Ci si arriva da $P$ muovendosi lungo la normale.

::: example ex:space-distance-plane
Trova la distanza da $P = (3, 3, 3)$ al piano $-x + 2y + 2z = 0$. Qui $\mathbf{n} = (-1, 2, 2)$ ha modulo 3, e $\mathbf{n} \cdot \mathbf{p} = -3 + 6 + 6 = 9$. Quindi la distanza è $9 / 3 = 3$. Nella dimostrazione, $k = 9 / 9 = 1$, e il piede è $F = (3, 3, 3) - (-1, 2, 2) = (4, 1, 1)$. Verifica: $-4 + 2 + 2 = 0$, quindi $F$ è sul piano (@fig:space-plane-distance).
:::

::: figure fig:space-plane-distance {fig=s23-space-plane-distance width=0.55}
La distanza da $P = (3, 3, 3)$ al piano $-x + 2y + 2z = 0$ è misurata lungo la normale $\mathbf{n} = (-1, 2, 2)$. Il piede è $F = (4, 1, 1)$, e $PF = 3$.
:::

::: check chk:planes
1. Scrivi l'equazione del piano per $(1, 2, 3)$ con vettore normale $(2, 0, -1)$.
2. Dove il piano $x + 2y + 4z = 8$ incontra i tre assi?
3. Trova la distanza dall'origine al piano $2x - y + 2z = 9$.
4. La retta $\mathbf{r} = (1, 0, 0) + t(1, 1, 1)$ incontra il piano $x - 2y + z = 5$?
:::
