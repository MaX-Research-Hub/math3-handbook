---
title: Basi
source: content/A1-linear-algebra/05-dimension/03-bases.md
source_hash: "012b836c"
translator: agent
reviewed_by: ""
---

Una lista generatrice raggiunge ogni vettore dello spazio. Una lista indipendente non ha vettori di troppo. Una lista con entrambe le proprietà è una base, ed è la lista più piccola che descrive tutto lo spazio.

::: definition def:basis (Base)
Una **base** di uno spazio vettoriale $V$ è una lista $\mathbf{v}_1, \dots, \mathbf{v}_n$ di vettori di $V$ linearmente indipendenti che genera $V$.
:::

L'ordine dei vettori non conta per la definizione, ma noi trattiamo una base come una lista, perché le coordinate della @sec:coordinate-vectors dipendono dall'ordine. Lo spazio $\{\mathbf{0}\}$ ha come base la lista vuota: la lista vuota è indipendente e il suo sottospazio generato è $\{\mathbf{0}\}$.

::: definition def:standard-basis (Base canonica)
La **base canonica** di $\mathbb{R}^n$ è la lista $\mathbf{e}_1, \dots, \mathbf{e}_n$, dove $\mathbf{e}_i$ ha l'elemento 1 in posizione $i$ e 0 nelle altre posizioni.
:::

I vettori $\mathbf{e}_i$ sono le colonne della matrice identità $I_n$. La combinazione $x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n$ è il vettore $(x_1, \dots, x_n)$, quindi è $\mathbf{0}$ solo quando tutti gli $x_i$ sono 0, e ogni vettore di $\mathbb{R}^n$ è una combinazione di questo tipo. Quindi la lista è una base. Lo stesso vale su qualsiasi campo $\mathbb{F}$, per $\mathbb{F}^n$.

::: example ex:bases (Basi degli spazi del Capitolo 4)
1. I monomi $1, x, \dots, x^n$ sono una base di $\mathcal{P}_n$. Lo generano per definizione di $\mathcal{P}_n$, e l'@ex:independent-polynomials mostra che sono indipendenti.
2. Le $mn$ matrici $E_{ij}$, con l'elemento 1 in posizione $(i, j)$ e 0 nelle altre posizioni, sono una base di $\mathbb{R}^{m \times n}$. Una combinazione $\sum c_{ij}E_{ij}$ è la matrice con gli elementi $c_{ij}$.
3. Il piano $x + y + z = 0$ in $\mathbb{R}^3$ è lo spazio nullo di $\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$. Le sue soluzioni speciali $(-1, 1, 0)$ e $(-1, 0, 1)$ sono una base del piano.
4. Le colonne $(1, 2)$ e $(3, 4)$ di una matrice invertibile sono una base di $\mathbb{R}^2$. Lo sono anche $(1, 0)$ e $(1, 1)$. Uno spazio ha molte basi.
:::

Il punto 3 dell'esempio è un caso di un fatto generale. Le soluzioni speciali di $A\mathbf{x} = \mathbf{0}$ generano $N(A)$, come ha mostrato la @sec:homogeneous. Sono anche indipendenti: la soluzione speciale della variabile libera $x_j$ ha l'elemento 1 in posizione $j$ e l'elemento 0 nelle posizioni delle altre variabili libere. Quindi una combinazione delle soluzioni speciali ha, nella posizione di $x_j$, il coefficiente della soluzione speciale di $x_j$, ed è $\mathbf{0}$ solo quando tutti i coefficienti sono 0. Quindi le soluzioni speciali sono una base di $N(A)$.

Le due metà della definizione dicono cose diverse sulle combinazioni $c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$. Il fatto che la lista generi lo spazio dice che ogni vettore è una combinazione di questo tipo. L'indipendenza dice che la combinazione è unica.

::: proposition prop:unique-combination (Una combinazione per ogni vettore)
La lista $\mathbf{v}_1, \dots, \mathbf{v}_n$ è una base di $V$ esattamente quando ogni vettore $\mathbf{x}$ di $V$ è una combinazione $\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ per una e una sola lista di coefficienti $c_1, \dots, c_n$.
:::

::: proof
Supponiamo che la lista sia una base. Ogni $\mathbf{x}$ è una combinazione, poiché la lista genera $V$. Se $\mathbf{x} = \sum c_i\mathbf{v}_i = \sum d_i\mathbf{v}_i$, sottraendo si ottiene $\sum (c_i - d_i)\mathbf{v}_i = \mathbf{0}$, e per indipendenza $c_i = d_i$ per ogni $i$. Viceversa, se ogni $\mathbf{x}$ è una combinazione in un solo modo, allora la lista genera $V$. Per $\mathbf{x} = \mathbf{0}$ l'unico modo è la combinazione banale, quindi la lista è indipendente.
:::

## Spazi con una base finita

Non ogni spazio vettoriale ha una lista generatrice finita. Lo spazio $\mathcal{P}$ di tutti i polinomi non ne ha nessuna: il punto 3 dell'@ex:exchange-uses ha mostrato che nessuna lista di $n$ polinomi genera $\mathcal{P}$. Diamo un nome agli spazi che ne hanno una.

::: definition def:finite-dimensional (Spazio a dimensione finita)
Uno spazio vettoriale $V$ è a **dimensione finita** quando una qualche lista finita di vettori genera $V$. Altrimenti $V$ è a dimensione infinita.
:::

Gli spazi $\mathbb{R}^n$, $\mathcal{P}_n$ e $\mathbb{R}^{m \times n}$ sono a dimensione finita. Gli spazi $\mathcal{P}$ e $\mathcal{F}(\mathbb{R})$ sono a dimensione infinita. Per $\mathcal{F}(\mathbb{R})$, supponiamo che $n$ funzioni lo generino. Gli $n + 1$ monomi $1, x, \dots, x^n$ sono funzioni indipendenti nel loro sottospazio generato, e questo contraddice il lemma di scambio. Questo libro lavora quasi sempre in spazi a dimensione finita. Il teorema seguente assegna a ciascuno di essi una base, in due modi.

::: theorem thm:basis-exists (Esistenza delle basi)
Sia $V$ uno spazio vettoriale a dimensione finita.

1. Ogni lista finita che genera $V$ contiene una base di $V$.
2. Ogni lista linearmente indipendente di vettori di $V$ può essere estesa a una base di $V$.
:::

::: proof
Per il punto 1, sia $\mathbf{w}_1, \dots, \mathbf{w}_n$ una lista che genera $V$. Scorriamo la lista in ordine. Teniamo $\mathbf{w}_j$ quando non appartiene al sottospazio generato dai vettori tenuti prima di lui, e lo scartiamo quando vi appartiene. A ogni passo i vettori tenuti sono indipendenti, per la @prop:add-vector. Un vettore scartato è una combinazione dei vettori tenuti, quindi per l'@eq:span-extra i vettori tenuti generano lo stesso spazio di tutti i vettori visti finora. Alla fine i vettori tenuti sono indipendenti e generano $V$.

Per il punto 2, siano $\mathbf{u}_1, \dots, \mathbf{u}_m$ indipendenti, e siano $\mathbf{w}_1, \dots, \mathbf{w}_n$ vettori che generano $V$. La lista $\mathbf{u}_1, \dots, \mathbf{u}_m, \mathbf{w}_1, \dots, \mathbf{w}_n$ genera $V$. Applichiamo il metodo del punto 1. Nessun $\mathbf{u}_j$ appartiene al sottospazio generato da $\mathbf{u}_1, \dots, \mathbf{u}_{j-1}$, per la @prop:independence-criterion, quindi tutti gli $\mathbf{u}_j$ vengono tenuti. Il risultato è una base che inizia con $\mathbf{u}_1, \dots, \mathbf{u}_m$.
:::

Il lemma di scambio limita le liste indipendenti: quando $n$ vettori generano $V$, ogni lista indipendente in $V$ ha al massimo $n$ vettori. Ne segue che ogni sottospazio di uno spazio a dimensione finita è a dimensione finita. Per vederlo, estendiamo una lista indipendente nel sottospazio $W$ con un vettore di $W$ fuori dal suo sottospazio generato, finché ce n'è uno. Per la @prop:add-vector la lista resta indipendente, e per il lemma di scambio il procedimento si ferma dopo al massimo $n$ passi, con una lista che genera $W$.

## Basi per eliminazione

In $\mathbb{R}^m$ la dimostrazione del @thm:basis-exists diventa un calcolo. Mettiamo $\mathbf{w}_1, \dots, \mathbf{w}_n$ come colonne di una matrice $A$. Allora il sottospazio generato dai $\mathbf{w}_j$ è lo spazio delle colonne $C(A)$, e la domanda «$\mathbf{w}_j$ appartiene al sottospazio generato dalle colonne che lo precedono?» trova risposta nella forma a scala di $A$.

::: algorithm alg:pivot-columns-basis (Base di uno spazio delle colonne)
1. riduci $A$ alla sua forma a scala ridotta $R$
2. siano $j_1 < \dots < j_r$ le colonne con pivot di $R$
3. restituisci le colonne $j_1, \dots, j_r$ di $A$
:::

L'algoritmo restituisce colonne di $A$, non di $R$. Le operazioni per righe cambiano lo spazio delle colonne, ma non cambiano lo spazio nullo, per il @thm:row-operations-preserve. Un vettore $\mathbf{c}$ in $N(A) = N(R)$ è una dipendenza tra le colonne di $A$ e anche tra le colonne di $R$, con gli stessi coefficienti. Quindi le dipendenze tra le colonne di $A$ sono le dipendenze tra le colonne di $R$. In $R$ le colonne con pivot sono vettori della base canonica distinti, quindi sono indipendenti, e ogni altra colonna è una combinazione delle colonne con pivot alla sua sinistra. Lo stesso vale per le colonne di $A$, quindi le colonne con pivot di $A$ sono una base di $C(A)$. Questo è il metodo del punto 1 della dimostrazione, con tutti i passi fatti da una sola eliminazione.

Per la matrice dell'@ex:four-columns-independence le colonne con pivot sono 1 e 3. Quindi $(1, 2, 1)$ e $(0, 1, 2)$ sono una base dello spazio delle colonne, un piano in $\mathbb{R}^3$. La funzione Go `PivotColumns` usa la funzione `RREF` della @sec:row-reduction per trovare i pivot e poi copia quelle colonne di $A$.

```go file=examples/A1/rref/basis.go region=pivotcols
_, pivots := RREF(a, tol) // only the places of the pivots are needed
basis := make([][]float64, len(pivots))
for k, j := range pivots {
    col := make([]float64, len(a))
    for i := range a {
        col[i] = a[i][j] // column j of a itself, not of rref(a)
    }
    basis[k] = col
}
return pivots, basis
```

Il punto 2 del teorema diventa un calcolo nello stesso modo. Mettiamo prima i vettori indipendenti e poi la base canonica, e teniamo le colonne con pivot.

::: algorithm alg:extend-basis (Estensione a una base)
1. sia $A$ la matrice $m \times (k + m)$ con colonne $\mathbf{u}_1, \dots, \mathbf{u}_k, \mathbf{e}_1, \dots, \mathbf{e}_m$
2. restituisci le colonne con pivot di $A$, trovate con l'@alg:pivot-columns-basis
:::

Le colonne di $A$ generano $\mathbb{R}^m$, perché gli $\mathbf{e}_i$ lo generano, quindi le colonne con pivot sono una base di $\mathbb{R}^m$. Gli $\mathbf{u}_j$ sono indipendenti, quindi nessuno è una combinazione delle colonne alla sua sinistra, e ciascuno di essi è una colonna con pivot.

```go file=examples/A1/rref/basis.go region=extend
k := len(vs)
a := make(Matrix, m) // the columns v_1, ..., v_k, e_1, ..., e_m
for i := 0; i < m; i++ {
    a[i] = make([]float64, k+m)
    for j, v := range vs {
        a[i][j] = v[i]
    }
    a[i][k+i] = 1
}
_, basis := PivotColumns(a, tol)
return basis
```

::: example ex:extend-run (Estensione di due vettori di $\mathbb{R}^3$)
Estendiamo $\mathbf{u}_1 = (1, 1, 0)$ e $\mathbf{u}_2 = (0, 1, 1)$ a una base di $\mathbb{R}^3$. L'eliminazione sulla matrice con colonne $\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ dà
$$ \begin{bmatrix} 1 & 0 & 1 & 0 & 0 \\ 1 & 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & 0 & 1 & -1 \\ 0 & 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & -1 & 1 \end{bmatrix} . $$
Le colonne con pivot sono 1, 2 e 3, quindi la base è $\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_1$. Lo scambio dell'@ex:exchange-run ha dato invece $\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_3$. Entrambe sono basi di $\mathbb{R}^3$ che estendono $\mathbf{u}_1, \mathbf{u}_2$.
:::

La libreria Lean di questo libro definisce una base come nel testo, una lista indipendente `v : Fin n → V` che genera, e mostra che ogni lista di questo tipo dà una `Basis` di Mathlib. Dimostra la @prop:unique-combination per queste liste. Dimostra il @thm:basis-exists per insiemi di vettori in uno spazio vettoriale qualsiasi, tramite Mathlib: ogni insieme generatore contiene un insieme generatore indipendente, e ogni insieme indipendente è contenuto in uno.

::: lean def:basis
:::

::: check chk:bases
1. $(1, 2)$, $(2, 4)$ è una base di $\mathbb{R}^2$? E $(1, 2)$, $(2, 1)$, $(1, 1)$?
2. Trova una base del piano $x - 2y + z = 0$ in $\mathbb{R}^3$.
3. Lo spazio di tutte le successioni $(a_1, a_2, \dots)$ di numeri reali è a dimensione finita?
:::
