---
title: Moti rigidi
source: content/G3-curves-and-surfaces/01-space-curves/03-scv-rigid-motions.md
source_hash: "8a61076f"
translator: agent
reviewed_by: ""
---

Un filo di ferro piegato ha la stessa forma, ovunque lo mettiamo sul tavolo e comunque lo giriamo. Quindi la curvatura e la torsione, che descrivono la sua forma, non dovrebbero cambiare quando la curva viene spostata. Questa sezione rende precisi questi spostamenti e verifica l'affermazione. Trova anche l'unica eccezione: uno specchio conserva la curvatura ma cambia il segno della torsione, così come trasforma una vite destrorsa in una sinistrorsa.

## Moti rigidi dello spazio

S12 chiama moto rigido un'applicazione del piano quando conserva la distanza tra due punti qualsiasi (@def:mov-rigid). La stessa definizione funziona nello spazio: un'applicazione $M : \mathbb{R}^3 \to \mathbb{R}^3$ è un moto rigido quando $\lVert M(\mathbf{x}) - M(\mathbf{y}) \rVert = \lVert \mathbf{x} - \mathbf{y} \rVert$ per ogni $\mathbf{x}, \mathbf{y}$. Rotazioni, traslazioni e riflessioni rispetto a piani sono moti rigidi, e lo sono anche tutte le loro composizioni.

::: proposition prop:scv-rigid-form (La forma di un moto rigido)
Un'applicazione $M : \mathbb{R}^3 \to \mathbb{R}^3$ è un moto rigido se e solo se $M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ per una matrice ortogonale $Q$ e un vettore $\mathbf{b}$. La matrice $Q$ e il vettore $\mathbf{b}$ sono unici.
:::

::: proof
Se $M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$, allora $M(\mathbf{x}) - M(\mathbf{y}) = Q(\mathbf{x} - \mathbf{y})$, e $Q$ conserva le lunghezze per la @prop:orthogonal-matrix.

Viceversa, sia $M$ un moto rigido, sia $\mathbf{b} = M(\mathbf{0})$ e $F(\mathbf{x}) = M(\mathbf{x}) - \mathbf{b}$. Allora $F$ conserva le distanze e $F(\mathbf{0}) = \mathbf{0}$, quindi $\lVert F(\mathbf{x}) \rVert = \lVert \mathbf{x} \rVert$. Sviluppiamo i due membri di $\lVert F(\mathbf{x}) - F(\mathbf{y}) \rVert^2 = \lVert \mathbf{x} - \mathbf{y} \rVert^2$ e semplifichiamo i quadrati delle lunghezze: otteniamo $F(\mathbf{x}) \cdot F(\mathbf{y}) = \mathbf{x} \cdot \mathbf{y}$. Quindi i vettori $\mathbf{f}_i = F(\mathbf{e}_i)$ della base standard formano una base ortonormale, e la matrice $Q$ con colonne $\mathbf{f}_1, \mathbf{f}_2, \mathbf{f}_3$ è ortogonale. Per ogni $\mathbf{x}$, le coordinate di $F(\mathbf{x})$ in questa base sono $F(\mathbf{x}) \cdot \mathbf{f}_i = \mathbf{x} \cdot \mathbf{e}_i = x_i$. Quindi $F(\mathbf{x}) = \sum x_i\mathbf{f}_i = Q\mathbf{x}$. Unicità: $\mathbf{b} = M(\mathbf{0})$, e poi $Q\mathbf{x} = M(\mathbf{x}) - \mathbf{b}$ per ogni $\mathbf{x}$.
:::

::: lean prop:scv-rigid-form
:::

Per la @prop:orth-matrix-group, $\det Q = \pm 1$. Il segno divide i moti rigidi in due tipi.

::: definition def:scv-rigid-motion (Moti rigidi propri e impropri)
Un moto rigido $M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ di $\mathbb{R}^3$ è un **moto rigido proprio** se $\det Q = 1$ e un **moto rigido improprio** se $\det Q = -1$.
:::

::: lean def:scv-rigid-motion
:::

Le traslazioni e le rotazioni sono proprie. La riflessione $(x, y, z) \mapsto (-x, y, z)$ rispetto al piano $x = 0$ è impropria, e lo è anche l'applicazione $\mathbf{x} \mapsto -\mathbf{x}$, poiché $\det(-I) = (-1)^3$. Le composizioni di due moti propri, oppure di due moti impropri, sono proprie, per la regola del prodotto dei determinanti. L'@exr:scv-rigid-matrix trova il moto rigido che porta un triedro in un altro.

## Il prodotto vettoriale e le matrici ortogonali

Una rotazione trasforma il prodotto vettoriale di due vettori nel prodotto vettoriale delle loro immagini. Una riflessione lo inverte, perché il prodotto vettoriale dipende dall'orientazione dello spazio.

::: lemma lem:scv-cross-orthogonal (Prodotto vettoriale e matrici ortogonali)
Per una matrice ortogonale $3 \times 3$ $Q$ e vettori $\mathbf{u}, \mathbf{v}$,
$$ Q\mathbf{u} \times Q\mathbf{v} = (\det Q)\, Q(\mathbf{u} \times \mathbf{v}) . $$
:::

::: proof
Sia $\mathbf{w}$ un vettore qualsiasi. Il prodotto misto è un determinante (@prop:triple-product), quindi per la regola del prodotto
$$ (Q\mathbf{u} \times Q\mathbf{v}) \cdot Q\mathbf{w} = \det(Q\mathbf{u}, Q\mathbf{v}, Q\mathbf{w}) = \det Q \, \det(\mathbf{u}, \mathbf{v}, \mathbf{w}) = (\det Q)\,(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{w} . $$
Poiché $Q$ conserva i prodotti scalari, il secondo membro è $(\det Q)\, Q(\mathbf{u} \times \mathbf{v}) \cdot Q\mathbf{w}$. Quindi i due vettori del lemma hanno lo stesso prodotto scalare con ogni vettore $Q\mathbf{w}$. Quando $\mathbf{w}$ varia in tutto $\mathbb{R}^3$, lo stesso fa $Q\mathbf{w}$, e due vettori con gli stessi prodotti scalari con tutti i vettori sono uguali.
:::

::: lean lem:scv-cross-orthogonal
:::

## Invarianza della curvatura e della torsione

::: proposition prop:scv-invariance (Curvatura e torsione dopo un moto rigido)
Sia $\boldsymbol{\gamma}$ una curva regolare di classe $C^3$ con $\kappa > 0$, sia $M(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$ un moto rigido e $\tilde{\boldsymbol{\gamma}} = M \circ \boldsymbol{\gamma}$. Allora $\tilde{\boldsymbol{\gamma}}$ ha la stessa velocità e la stessa curvatura di $\boldsymbol{\gamma}$, la sua torsione è $\tilde\tau = (\det Q)\,\tau$, e il suo triedro è
$$ \tilde{\mathbf{T}} = Q\mathbf{T} , \qquad \tilde{\mathbf{N}} = Q\mathbf{N} , \qquad \tilde{\mathbf{B}} = (\det Q)\,Q\mathbf{B} . $$
:::

::: proof
Le derivate sono $\tilde{\boldsymbol{\gamma}}^{(k)} = Q\boldsymbol{\gamma}^{(k)}$ per $k = 1, 2, 3$, poiché $\mathbf{b}$ è costante. Quindi $\lVert \tilde{\boldsymbol{\gamma}}' \rVert = \lVert \boldsymbol{\gamma}' \rVert$, e per il @lem:scv-cross-orthogonal $\tilde{\boldsymbol{\gamma}}' \times \tilde{\boldsymbol{\gamma}}'' = (\det Q)\,Q(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'')$, un vettore della stessa lunghezza. Il determinante nella torsione acquista il fattore $\det Q$. Ora l'@eq:scv-frame-any e l'@eq:scv-kappa-tau-any danno tutte le affermazioni, e $\tilde{\mathbf{N}} = \tilde{\mathbf{B}} \times \tilde{\mathbf{T}} = (\det Q)^2\, Q(\mathbf{B} \times \mathbf{T}) = Q\mathbf{N}$.
:::

::: lean prop:scv-invariance
:::

::: example ex:scv-mirror-helix (L'elica allo specchio)
La riflessione $(x, y, z) \mapsto (-x, y, z)$ trasforma l'elica $(r\cos t, r\sin t, ct)$ con $c > 0$ in $(-r\cos t, r\sin t, ct)$. Per la @prop:scv-invariance la sua curvatura è $r/(r^2 + c^2)$ e la sua torsione è $-c/(r^2 + c^2) < 0$. Vista dall'alto, la nuova elica gira in senso orario mentre sale: è una vite sinistrorsa. La @fig:scv-rigid mostra un'elica insieme a una copia ruotata e a una copia speculare.
:::

::: figure fig:scv-rigid {fig=g3-scv-rigid width=0.85}
Un'elica (al centro), la sua immagine secondo un moto rigido proprio (a destra) e la sua immagine nella riflessione rispetto a un piano (a sinistra, il piano è tratteggiato). Le prime due hanno la stessa torsione. L'immagine speculare gira nel verso opposto e ha la torsione opposta.
:::

Quindi $\kappa$ è una proprietà della forma della curva, e $\tau$ è una proprietà della sua forma insieme all'orientazione dello spazio. La torsione non dipende dal verso in cui la curva è percorsa. Se $\tilde{\boldsymbol{\beta}}(s) = \boldsymbol{\beta}(-s)$, allora $\tilde{\mathbf{T}} = -\mathbf{T}$, $\tilde{\mathbf{N}} = \mathbf{N}$ e $\tilde{\mathbf{B}} = -\mathbf{B}$, e $\tilde{\mathbf{B}}' = \mathbf{B}'(-s) = -\tau\mathbf{N}$ mostra che $\tilde\tau = \tau$. Un'elica destrorsa è destrorsa da tutte e due le estremità, come una vite.

::: check chk:scv-rigid-motions
1. L'applicazione $(x, y, z) \mapsto (y, x, z)$ è un moto rigido proprio o improprio? E $(x, y, z) \mapsto (-x, -y, z + 1)$?
2. Un'applicazione $M$ soddisfa $\lVert M(\mathbf{x}) \rVert = \lVert \mathbf{x} \rVert$ per ogni $\mathbf{x}$. È necessariamente un moto rigido?
3. Trova la torsione della curva $(-t, t^2, t^3)$ in $t = 0$ senza calcolare.
:::
