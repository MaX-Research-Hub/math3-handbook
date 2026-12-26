---
title: Operatori normali
source: content/A2-advanced-linear-algebra/09-spectral/02-spec-normal.md
source_hash: "c2d3f1b2"
translator: agent
reviewed_by: ""
---

Supponiamo che un operatore $T$ ammetta una base ortonormale di autovettori. La sua matrice $D$ in questa base è diagonale, e la matrice di $T^*$ è la trasposta coniugata $\overline{D}$, anch'essa diagonale. Due matrici diagonali commutano, quindi $T^*T = TT^*$. Questa condizione necessaria dà la classe di operatori di questo capitolo.

## La definizione

::: definition def:spec-normal (Operatore normale)
Un operatore $T$ su uno spazio con prodotto scalare di dimensione finita è **normale** quando $T^*T = TT^*$. Una matrice quadrata complessa $A$ con $A^*A = AA^*$ è una **matrice normale**.
:::

::: lean def:spec-normal
:::

La maggior parte degli operatori del Capitolo 8 è normale:

- un operatore autoaggiunto, poiché $T^*T = T^2 = TT^*$;
- un operatore antiautoaggiunto, poiché $T^*T = -T^2 = TT^*$;
- un operatore unitario, poiché $U^*U = I = UU^*$;
- ogni polinomio $p(T)$ in un operatore normale $T$ (@exr:spec-normal-poly).

Ma un operatore normale può non essere di nessuno di questi tipi. La matrice $\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$ è normale. Non è né autoaggiunta né antiautoaggiunta, e non è unitaria, poiché dilata ogni vettore di $\sqrt2$. La matrice $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ non è normale: $A^*A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$ ma $AA^* = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$.

La decomposizione cartesiana $T = A + iB$ dell'@eq:cip-cartesian offre un secondo punto di vista. Un breve calcolo dà $T^*T - TT^* = 2i(AB - BA)$. Quindi $T$ è normale esattamente quando le sue due parti autoaggiunte commutano (@exr:spec-normal-parts). Nel linguaggio dei numeri complessi, $z = x + iy$ ha parti che commutano perché tutti i numeri commutano. Per gli operatori ciò vale solo per quelli normali.

## Il criterio della norma

::: proposition prop:spec-normal-norm (Il criterio della norma)
Un operatore $T$ su uno spazio con prodotto scalare complesso di dimensione finita è normale se e solo se $\lVert Tv \rVert = \lVert T^*v \rVert$ per ogni vettore $v$.
:::

::: proof
Per ogni $v$,
$$ \lVert Tv \rVert^2 - \lVert T^*v \rVert^2 = \langle Tv, Tv \rangle - \langle T^*v, T^*v \rangle = \langle v, (T^*T - TT^*)v \rangle . $$
L'operatore $S = T^*T - TT^*$ è autoaggiunto. Se $T$ è normale, allora $S = 0$, e le due norme coincidono. Viceversa, se le norme coincidono, allora $\langle v, Sv \rangle = 0$ per ogni $v$, e quindi $S = 0$ per l'osservazione dopo il @thm:cip-self-adjoint-real.
:::

::: lean prop:spec-normal-norm
:::

Il criterio ha tre conseguenze immediate per un operatore normale $T$.

::: proposition prop:spec-normal-eigen (Autovettori di un operatore normale)
Sia $T$ normale. Allora:

1. $\ker T = \ker T^*$;
2. se $Tv = \lambda v$, allora $T^*v = \overline{\lambda}v$;
3. gli autovettori di $T$ relativi ad autovalori diversi sono ortogonali.
:::

::: proof
La parte 1 segue dal criterio della norma: $Tv = 0$ esattamente quando $T^*v = 0$. Per la parte 2, l'operatore $T - \lambda I$ è normale, perché la sua aggiunta è $T^* - \overline{\lambda}I$, e questi due commutano. Applichiamo la parte 1 a questo operatore: $(T - \lambda I)v = 0$ dà $(T^* - \overline{\lambda}I)v = 0$. Per la parte 3, siano $Tu = \lambda u$ e $Tv = \mu v$ con $\lambda \neq \mu$. Per la parte 2, $T^*u = \overline{\lambda}u$, quindi
$$ \lambda\langle u, v \rangle = \langle \overline{\lambda}u, v \rangle = \langle T^*u, v \rangle = \langle u, Tv \rangle = \mu\langle u, v \rangle . $$
Dunque $(\lambda - \mu)\langle u, v \rangle = 0$, e $\langle u, v \rangle = 0$.
:::

::: lean prop:spec-normal-eigen
:::

La parte 3 afferma che un operatore normale separa i suoi autospazi in modo ortogonale. La matrice $M$ della @fig:spec-opening non soddisfa questa proprietà: i suoi autovettori $(1, 0)$ e $(1, 1)$ non sono ortogonali, quindi $M$ non è normale.

::: pitfall pit:spec-normal-sum (Somme e prodotti di operatori normali)
Gli operatori normali non formano un sottospazio e non sono chiusi per prodotto. Sia $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ sia $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ sono normali, ma la loro somma $\begin{pmatrix} 0 & 2 \\ 0 & 0 \end{pmatrix}$ non lo è. Le somme e i prodotti di operatori normali sono normali quando gli operatori commutano (@sec:spec-commuting).
:::

::: check chk:spec-normal
La matrice $\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$ è normale? È autoaggiunta?
:::
