---
title: Basi ortonormali
source: content/A1-linear-algebra/10-orthogonality/02-orthonormal-bases.md
source_hash: "61be3a91"
translator: agent
reviewed_by: ""
---

Vogliamo scrivere $\mathbf{v} = (1, 2, 3)$ nella base $\mathbf{u}_1 = (1, 1, 1)$, $\mathbf{u}_2 = (1, -1, 0)$, $\mathbf{u}_3 = (1, 1, -2)$ di $\mathbb{R}^3$. Nel Capitolo 5 questo significava risolvere un sistema $3 \times 3$ per le coordinate. Ma questi tre vettori sono ortogonali tra loro: $\mathbf{u}_1 \cdot \mathbf{u}_2 = 0$, $\mathbf{u}_1 \cdot \mathbf{u}_3 = 0$ e $\mathbf{u}_2 \cdot \mathbf{u}_3 = 0$. Prendiamo il prodotto scalare di $\mathbf{v} = c_1\mathbf{u}_1 + c_2\mathbf{u}_2 + c_3\mathbf{u}_3$ con $\mathbf{u}_1$. Due dei tre termini a destra sono 0, e ciò che resta è $\mathbf{v} \cdot \mathbf{u}_1 = c_1 \, \mathbf{u}_1 \cdot \mathbf{u}_1$, quindi $c_1 = 6/3 = 2$. Allo stesso modo $c_2 = -1/2$ e $c_3 = -3/6 = -1/2$. Verifica: $2(1, 1, 1) - \tfrac12(1, -1, 0) - \tfrac12(1, 1, -2) = (1, 2, 3)$. Ogni coordinata si ottiene da un solo prodotto scalare, senza risolvere alcun sistema.

## Liste ortogonali e ortonormali

::: definition def:orthogonal-set (Insieme ortogonale)
Una lista $\mathbf{u}_1, \dots, \mathbf{u}_k$ di vettori di uno spazio con prodotto interno è un **insieme ortogonale** quando $\langle \mathbf{u}_i, \mathbf{u}_j \rangle = 0$ per ogni $i \neq j$.
:::

::: definition def:orthonormal (Lista ortonormale e base ortonormale)
Una lista $\mathbf{q}_1, \dots, \mathbf{q}_k$ è **ortonormale** quando è un insieme ortogonale di versori:
$$ \langle \mathbf{q}_i, \mathbf{q}_j \rangle = \begin{cases} 1 & \text{se } i = j, \\ 0 & \text{se } i \neq j. \end{cases} $$ {#eq:orth-orthonormal}
Una **base ortonormale** di uno spazio con prodotto interno $V$ è una lista ortonormale che è una [[basis|base]] di $V$.
:::

Usiamo la lettera $\mathbf{q}$ per i vettori di una lista ortonormale. Un insieme ortogonale può contenere il vettore nullo, ma una lista ortonormale no, poiché ogni suo vettore ha lunghezza 1. Se $\mathbf{u}_1, \dots, \mathbf{u}_k$ è un insieme ortogonale di vettori non nulli, allora $\mathbf{u}_1 / \lVert \mathbf{u}_1 \rVert, \dots, \mathbf{u}_k / \lVert \mathbf{u}_k \rVert$ è ortonormale: dividere per un numero positivo lascia i prodotti interni uguali a 0 e porta le lunghezze a 1.

::: example ex:orth-orthonormal-lists (Liste ortonormali)
1. La [[standard-basis|base canonica]] $\mathbf{e}_1, \dots, \mathbf{e}_n$ di $\mathbb{R}^n$ è una base ortonormale.
2. I vettori $\mathbf{q}_1 = (\tfrac35, \tfrac45)$ e $\mathbf{q}_2 = (-\tfrac45, \tfrac35)$ formano una base ortonormale di $\mathbb{R}^2$. Sono la base canonica ruotata dell'angolo $\theta$ con $\cos\theta = \tfrac35$.
3. I vettori $(1, 1, 1)/\sqrt3$, $(1, -1, 0)/\sqrt2$ e $(1, 1, -2)/\sqrt6$ sono i vettori dell'esempio iniziale ridotti a lunghezza 1. Formano una base ortonormale di $\mathbb{R}^3$.
4. Nello spazio delle funzioni continue su $[-\pi, \pi]$ con $\langle f, g \rangle = \int_{-\pi}^{\pi} f g \, dx$, le funzioni $1, \cos x, \sin x, \cos 2x, \sin 2x, \dots$ formano un insieme ortogonale. Per esempio $\int_{-\pi}^{\pi} \sin x \cos x \, dx = \tfrac12 \int_{-\pi}^{\pi} \sin 2x \, dx = 0$. Il Capitolo 11 usa questo insieme per approssimare funzioni.
5. La lista $(1, 0)$, $(1, 1)$ è una base di $\mathbb{R}^2$ ma non un insieme ortogonale, poiché $(1, 0) \cdot (1, 1) = 1$.
:::

## Gli insiemi ortogonali sono indipendenti

::: theorem thm:orthogonal-independent (Gli insiemi ortogonali sono indipendenti)
Un insieme ortogonale $\mathbf{u}_1, \dots, \mathbf{u}_k$ di vettori non nulli è [[linear-independence|linearmente indipendente]]. In particolare, ogni lista ortonormale è linearmente indipendente, e una lista ortonormale di $n$ vettori in uno spazio di [[dimension|dimensione]] $n$ è una base ortonormale.
:::

::: proof
Sia $c_1\mathbf{u}_1 + \dots + c_k\mathbf{u}_k = \mathbf{0}$. Prendiamo il prodotto interno di entrambi i membri con $\mathbf{u}_j$. Per linearità,
$$ c_1 \langle \mathbf{u}_1, \mathbf{u}_j \rangle + \dots + c_k \langle \mathbf{u}_k, \mathbf{u}_j \rangle = \langle \mathbf{0}, \mathbf{u}_j \rangle = 0 . $$
Ciascun termine con $i \neq j$ è 0, quindi $c_j \langle \mathbf{u}_j, \mathbf{u}_j \rangle = 0$. Poiché $\mathbf{u}_j \neq \mathbf{0}$, la positività dà $\langle \mathbf{u}_j, \mathbf{u}_j \rangle > 0$, e quindi $c_j = 0$. Ciò vale per ogni $j$. L'ultima parte segue dal @cor:n-vectors-basis: $n$ vettori indipendenti in uno spazio di dimensione $n$ formano una base.
:::

Il teorema dice, per esempio, che le funzioni $1, \cos x, \sin x, \dots, \cos nx, \sin nx$ sono indipendenti, un fatto non facile da vedere dai loro grafici.

## Coordinate tramite prodotti interni

Il calcolo dell'esempio iniziale funziona in ogni spazio con prodotto interno.

::: proposition prop:orth-coordinates (Coordinate in una base ortogonale)
Sia $\mathbf{u}_1, \dots, \mathbf{u}_n$ una base ortogonale di $V$ formata da vettori non nulli. Allora ogni $\mathbf{v}$ in $V$ è
$$ \mathbf{v} = \frac{\langle \mathbf{v}, \mathbf{u}_1 \rangle}{\langle \mathbf{u}_1, \mathbf{u}_1 \rangle}\mathbf{u}_1 + \dots + \frac{\langle \mathbf{v}, \mathbf{u}_n \rangle}{\langle \mathbf{u}_n, \mathbf{u}_n \rangle}\mathbf{u}_n . $$
Se la base $\mathbf{q}_1, \dots, \mathbf{q}_n$ è ortonormale, la formula diventa
$$ \mathbf{v} = \langle \mathbf{v}, \mathbf{q}_1 \rangle \mathbf{q}_1 + \dots + \langle \mathbf{v}, \mathbf{q}_n \rangle \mathbf{q}_n . $$ {#eq:orth-coordinates}
:::

::: proof
Poiché gli $\mathbf{u}_i$ formano una base, $\mathbf{v} = c_1\mathbf{u}_1 + \dots + c_n\mathbf{u}_n$ per certi numeri $c_i$. Il prodotto interno con $\mathbf{u}_j$ dà $\langle \mathbf{v}, \mathbf{u}_j \rangle = c_j \langle \mathbf{u}_j, \mathbf{u}_j \rangle$, come nella dimostrazione del @thm:orthogonal-independent. Dividiamo per $\langle \mathbf{u}_j, \mathbf{u}_j \rangle > 0$. Per una base ortonormale ogni $\langle \mathbf{q}_j, \mathbf{q}_j \rangle$ è 1.
:::

Quindi la $j$-esima [[coordinate-vector|coordinata]] di $\mathbf{v}$ in una base ortonormale è $\langle \mathbf{v}, \mathbf{q}_j \rangle$, la lunghezza dell'ombra di $\mathbf{v}$ sulla retta di $\mathbf{q}_j$, con un segno. La @fig:orthonormal-coordinates lo mostra nel piano.

::: figure fig:orthonormal-coordinates {fig=a1-orthonormal-coordinates width=0.6}
Il vettore $\mathbf{v} = (2, 1)$ nella base ortonormale $\mathbf{q}_1 = (\tfrac35, \tfrac45)$, $\mathbf{q}_2 = (-\tfrac45, \tfrac35)$. Le linee tratteggiate scendono da $\mathbf{v}$ perpendicolarmente sulle due rette, in $\langle \mathbf{v}, \mathbf{q}_1 \rangle \mathbf{q}_1 = 2\mathbf{q}_1$ e $\langle \mathbf{v}, \mathbf{q}_2 \rangle \mathbf{q}_2 = -\mathbf{q}_2$.
:::

Qui $\mathbf{v} \cdot \mathbf{q}_1 = \tfrac65 + \tfrac45 = 2$ e $\mathbf{v} \cdot \mathbf{q}_2 = -\tfrac85 + \tfrac35 = -1$, quindi $\mathbf{v} = 2\mathbf{q}_1 - \mathbf{q}_2$. Verifica: $2(\tfrac35, \tfrac45) - (-\tfrac45, \tfrac35) = (2, 1)$.

In una base ortonormale, i prodotti interni e le lunghezze si calcolano dalle coordinate tramite il prodotto scalare, in qualunque spazio.

::: proposition prop:orth-parseval (Lunghezze dalle coordinate)
Sia $\mathbf{q}_1, \dots, \mathbf{q}_n$ una base ortonormale di $V$, e siano $\mathbf{v} = \sum a_i\mathbf{q}_i$ e $\mathbf{w} = \sum b_i\mathbf{q}_i$. Allora
$$ \langle \mathbf{v}, \mathbf{w} \rangle = a_1 b_1 + \dots + a_n b_n \quad\text{e}\quad \lVert \mathbf{v} \rVert^2 = a_1^2 + \dots + a_n^2 . $$ {#eq:orth-parseval}
:::

::: proof
Sviluppiamo per linearità in ciascun argomento: $\langle \mathbf{v}, \mathbf{w} \rangle = \sum_i \sum_j a_i b_j \langle \mathbf{q}_i, \mathbf{q}_j \rangle$. Per l'@eq:orth-orthonormal restano solo i termini con $i = j$, e ciascuno di essi è $a_i b_i$. Poniamo $\mathbf{w} = \mathbf{v}$ per la seconda formula.
:::

::: lean prop:orth-parseval
:::

Per $\mathbf{v} = (2, 1)$ sopra, $\lVert \mathbf{v} \rVert^2 = 2^2 + (-1)^2 = 5$, che è anche $2^2 + 1^2$ nella base canonica. L'@eq:orth-parseval è il teorema di Pitagora con $n$ lati ortogonali. È falsa in una base che non è ortonormale: nella base $(1, 0)$, $(1, 1)$ il vettore $(0, 1)$ ha coordinate $-1$ e $1$, e $(-1)^2 + 1^2 = 2 \neq 1$.

## Matrici a colonne ortonormali

Mettiamo i vettori $\mathbf{q}_1, \dots, \mathbf{q}_k$ di $\mathbb{R}^m$ come colonne di una matrice $Q$ di dimensioni $m \times k$. L'elemento $(i, j)$ di $Q^{\mathsf T}Q$ è la riga $i$ di $Q^{\mathsf T}$ per la colonna $j$ di $Q$, che è $\mathbf{q}_i \cdot \mathbf{q}_j$. Quindi
$$ \text{le colonne di } Q \text{ sono ortonormali} \quad\text{esattamente quando}\quad Q^{\mathsf T}Q = I_k . $$ {#eq:orth-qtq}
Questa è l'@eq:orth-orthonormal per tutte le coppie in una volta sola. Se $k = m$, le coordinate di un vettore $\mathbf{v}$ nella base delle colonne sono $\mathbf{c} = (\mathbf{q}_1 \cdot \mathbf{v}, \dots, \mathbf{q}_m \cdot \mathbf{v}) = Q^{\mathsf T}\mathbf{v}$. Nel Capitolo 5 le coordinate erano $\mathbf{c} = Q^{-1}\mathbf{v}$, quindi l'inversa di una $Q$ di questo tipo è la sua [[transpose|trasposta]]. La @sec:orthogonal-matrices studia queste matrici.

::: example ex:orth-coordinates-matrix (Coordinate con un solo prodotto tra matrici)
Sia $Q$ la matrice con colonne $(1, 1, 1)/\sqrt3$, $(1, -1, 0)/\sqrt2$ e $(1, 1, -2)/\sqrt6$, e sia $\mathbf{v} = (1, 2, 3)$. Allora
$$ Q^{\mathsf T}\mathbf{v} = \left( \frac{6}{\sqrt3}, \frac{-1}{\sqrt2}, \frac{-3}{\sqrt6} \right) = \left( 2\sqrt3, -\frac{\sqrt2}{2}, -\frac{\sqrt6}{2} \right) . $$
Queste sono le coordinate nella base ortonormale. Differiscono dai numeri $2, -\tfrac12, -\tfrac12$ dell'esempio iniziale per i fattori $\sqrt3$, $\sqrt2$, $\sqrt6$, le lunghezze dei vettori prima di dividerli. La somma dei loro quadrati è $12 + \tfrac12 + \tfrac32 = 14 = \lVert \mathbf{v} \rVert^2$, come dice la @prop:orth-parseval.
:::

::: pitfall pit:orth-formula-needs-orthogonal
La formula $c_j = \langle \mathbf{v}, \mathbf{u}_j \rangle / \langle \mathbf{u}_j, \mathbf{u}_j \rangle$ vale solo per basi ortogonali. Nella base $\mathbf{u}_1 = (1, 0)$, $\mathbf{u}_2 = (1, 1)$ dà per $\mathbf{v} = (0, 1)$ i numeri $0$ e $\tfrac12$, e $0\mathbf{u}_1 + \tfrac12\mathbf{u}_2 = (\tfrac12, \tfrac12) \neq \mathbf{v}$. Le vere coordinate sono $-1$ e $1$. Se la base non è ortogonale, risolvi il sistema, oppure prima rendi ortogonale la base con il metodo della @sec:gram-schmidt.
:::

::: check chk:orthonormal-bases
1. Dimostra che $(1, 2, 2)/3$, $(2, 1, -2)/3$ e $(2, -2, 1)/3$ formano una base ortonormale di $\mathbb{R}^3$, e trova le coordinate di $(3, 0, 3)$ in essa.
2. Per quali numeri $a$ e $b$ il vettore $(a, b)$ è un versore ortogonale a $(\tfrac35, \tfrac45)$?
3. Una matrice $Q$ di dimensioni $4 \times 2$ soddisfa $Q^{\mathsf T}Q = I_2$. Quanto vale $\lVert Q\mathbf{x} \rVert$ per $\mathbf{x} = (3, 4)$?
:::
