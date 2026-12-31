---
title: Alberi ricoprenti di peso minimo
source: content/D1-discrete-mathematics/11-trees/04-minimum-spanning-trees.md
source_hash: "eb5b28a6"
translator: agent
reviewed_by: ""
---

Torniamo alle città e ai cavi dell'inizio del capitolo. Ogni cavo possibile ha un prezzo, e vogliamo la rete più economica che colleghi tutte le città. Questa sezione mostra che una scelta golosa, l'arco più economico che non fa danni, dà sempre la rete più economica.

## Il problema

Un [grafo pesato]{.idx} è un grafo $G$ con un numero $w(e)$, il peso di $e$, per ogni arco $e$. Il peso di un sottografo $H$ è la somma $w(H)$ dei pesi dei suoi archi.

::: definition def:minimum-spanning-tree (Albero ricoprente di peso minimo)
Un **albero ricoprente di peso minimo** di un grafo pesato connesso $G$ è un albero ricoprente $T$ di $G$ con il peso minimo $w(T)$ tra tutti gli alberi ricoprenti di $G$.
:::

::: lean def:minimum-spanning-tree
:::

Un grafo connesso ha un numero finito di alberi ricoprenti, quindi esiste un albero ricoprente di peso minimo. Possono essercene diversi, quando i pesi sono uguali. I pesi possono essere negativi, e nulla di quanto segue richiede che siano positivi.

Per un insieme $S$ di vertici con $S \ne \emptyset$ e $S \ne V$, il [taglio]{.idx} di $S$ è l'insieme degli archi con un estremo in $S$ e un estremo fuori da $S$. Un albero ricoprente deve contenere almeno un arco di ogni taglio: il cammino nell'albero da un vertice di $S$ a un vertice fuori da $S$ lascia $S$ per qualche arco.

::: theorem thm:cut-property (Proprietà del taglio)
Sia $G$ un grafo pesato connesso e sia $F$ un insieme di archi contenuto in un qualche albero ricoprente di peso minimo. Sia $S$ un insieme di vertici con $S \ne \emptyset$, $S \ne V$, tale che nessun arco di $F$ sia nel taglio di $S$. Se $e$ è un arco del taglio di $S$ con il peso minimo, allora $F \cup \{e\}$ è contenuto in un qualche albero ricoprente di peso minimo.
:::

::: proof
Sia $T$ un albero ricoprente di peso minimo che contiene $F$. Se $e \in T$ abbiamo finito. Altrimenti, sia $e = uv$ con $u \in S$. Per la @prop:tree-exchange, $e$ e il cammino da $u$ a $v$ in $T$ formano un ciclo. Il cammino parte da $S$ e finisce fuori da $S$, quindi ha un arco $f$ nel taglio di $S$. Allora $T' = T + e - f$ è un albero ricoprente, e $w(T') = w(T) + w(e) - w(f) \le w(T)$, poiché $e$ ha il peso minimo nel taglio. Quindi $T'$ è anch'esso un albero ricoprente di peso minimo. Contiene $e$ e contiene $F$, poiché $f$ è nel taglio e nessun arco di $F$ lo è.
:::

::: lean thm:cut-property
:::

Con $F = \emptyset$ il teorema dice che un arco di peso minimo di un taglio appartiene a un qualche albero ricoprente di peso minimo. La @fig:cut-property mostra un taglio il cui arco di peso minimo è più pesante di molti archi del grafo. Il ragionamento della dimostrazione dice di più: se $e$ è l'unico arco di peso minimo del taglio, allora $w(T') < w(T)$ per ogni $T$ che non contiene $e$, quindi ogni albero ricoprente di peso minimo contiene $e$.

::: figure fig:cut-property {fig=d1-cut-property width=0.5}
Il taglio di $S = \{c, f\}$ ha i quattro archi scuri e colorati. L'arco colorato $ac$ di peso 7 è quello di peso minimo tra essi, quindi appartiene a ogni albero ricoprente di peso minimo. Sei archi del grafo sono più leggeri di 7, ma nessuno di essi è nel taglio.
:::

## Algoritmo di Kruskal

L'algoritmo di Kruskal esamina gli archi in ordine di peso e prende un arco quando non chiude alcun ciclo con gli archi presi prima.

::: algorithm alg:kruskal (Algoritmo di Kruskal)
1. ordina gli archi in modo che $w(e_1) \le w(e_2) \le \dots \le w(e_m)$; poni $F = \emptyset$
2. per $i = 1, \dots, m$:
3. $\quad$ se gli estremi di $e_i$ appartengono a componenti diverse del grafo $(V, F)$:
4. $\quad\quad$ aggiungi $e_i$ a $F$
5. restituisci $F$
:::

::: lean alg:kruskal
:::

La @fig:kruskal-steps mostra un'esecuzione. L'algoritmo prende gli archi di peso 1, 2, 3, 4 e 5, rifiuta 6, poiché $b$ e $d$ sono già collegati, prende 7 e rifiuta tutti gli altri. L'albero ha peso $1 + 2 + 3 + 4 + 5 + 7 = 22$.

::: figure fig:kruskal-steps {fig=d1-kruskal-steps width=1.0}
L'algoritmo di Kruskal in quattro passi. Gli archi presi sono colorati, quelli rifiutati sono tratteggiati e gli archi non ancora esaminati sono grigi. Ogni arco rifiutato ha entrambi gli estremi in un albero della foresta presa finora.
:::

::: theorem thm:kruskal-correct (L'algoritmo di Kruskal è corretto)
Per un grafo pesato connesso $G$, l'algoritmo di Kruskal restituisce un albero ricoprente di peso minimo.
:::

::: proof
Dimostriamo che dopo ogni passo $F$ è contenuto in un qualche albero ricoprente di peso minimo. Questo vale all'inizio, con $F = \emptyset$. Supponi che valga prima che l'algoritmo prenda $e_i = uv$. Sia $S$ l'insieme dei vertici della componente di $u$ in $(V, F)$. Nessun arco di $F$ è nel taglio di $S$, e $e_i$ sì, poiché $v \notin S$. Ogni $e_j$ con $j < i$ è stato o preso, quindi è in $F$, o rifiutato, quindi i suoi estremi erano in una stessa componente della foresta in quel momento. Le componenti possono solo crescere, quindi gli estremi di un arco rifiutato sono ancora in una stessa componente, e quell'arco non è nel taglio di $S$. Quindi ogni arco del taglio è un qualche $e_j$ con $j \ge i$, e $e_i$ è uno di peso minimo. Per il @thm:cut-property, $F \cup \{e_i\}$ è contenuto in un qualche albero ricoprente di peso minimo.

Alla fine, $F$ è contenuto in un albero ricoprente di peso minimo $T$. Supponi $F \ne T$. Allora $(V, F)$ è una foresta con meno di $n - 1$ archi, quindi ha almeno due componenti per la @prop:tree-forest-edges. Poiché $G$ è connesso, qualche arco di $G$ collega due di esse. Quando l'algoritmo ha esaminato questo arco, i suoi estremi erano in componenti diverse, che sono più piccole di quelle attuali, quindi l'algoritmo lo ha preso. Questa è una contraddizione, quindi $F = T$.
:::

::: lean thm:kruskal-correct
:::

## Union-find

Il passo 3 dell'@alg:kruskal chiede se due vertici appartengono a una stessa componente della foresta costruita finora. Per rispondere non serve una visita del grafo. Una struttura [union-find]{.idx} mantiene una partizione di $V$ in blocchi con due operazioni: $\mathrm{Find}(x)$ dà un nome al blocco di $x$, e $\mathrm{Union}(x, y)$ unisce i blocchi di $x$ e $y$. Il passo 3 chiede se $\mathrm{Find}(u) \ne \mathrm{Find}(v)$, e il passo 4 chiama $\mathrm{Union}(u, v)$.

::: algorithm alg:union-find (Union-find con unione per dimensione e compressione dei cammini)
1. ogni blocco è un albero con radice; ogni elemento $x$ memorizza $\mathrm{parent}(x)$, e la radice ha $\mathrm{parent}(r) = r$
2. $\mathrm{Find}(x)$: segui i genitori da $x$ alla radice $r$; poi poni $\mathrm{parent}(y) = r$ per ogni $y$ lungo il cammino; restituisci $r$
3. $\mathrm{Union}(x, y)$: trova le radici $r$ e $s$; se $r \ne s$, appendi la radice dell'albero più piccolo sotto l'altra radice
:::

::: lean alg:union-find
:::

Il blocco di $x$ è identificato dalla radice del suo albero. Il cambio dei genitori nel passo 2 è la [compressione dei cammini]{.idx}, mostrata nella @fig:union-find. Le funzioni `Find` e `Union` di `examples/D1/mst` eseguono questi passi:

```go file=examples/D1/mst/mst.go region=unionfind

// Find returns the root of the tree of x, and hangs each vertex on the way directly below the root.
func (uf *UnionFind) Find(x int) int {
    root := x
    for uf.parent[root] != root {
        root = uf.parent[root]
    }
    for uf.parent[x] != root { // path compression
        next := uf.parent[x]
        uf.parent[x] = root
        x = next
    }
    return root
}

// Union joins the blocks of x and y, and reports whether they were different blocks.
func (uf *UnionFind) Union(x, y int) bool {
    rx, ry := uf.Find(x), uf.Find(y)
    if rx == ry {
        return false
    }
    if uf.size[rx] < uf.size[ry] { // the smaller tree goes below the root of the larger
        rx, ry = ry, rx
    }
    uf.parent[ry] = rx
    uf.size[rx] += uf.size[ry]
    return true
}

```

::: figure fig:union-find {fig=d1-union-find width=0.7}
Un albero di union-find. Nel primo riquadro: $\mathrm{Find}(5)$ sale lungo il cammino colorato fino alla radice 1. Nel secondo: dopo la chiamata, gli elementi di quel cammino puntano direttamente alla radice, e una successiva $\mathrm{Find}$ da uno qualsiasi di loro richiede un solo passo.
:::

::: proposition prop:tree-union-size (L'unione per dimensione mantiene bassi gli alberi)
Con l'unione per dimensione, ogni albero di altezza $h$ ha almeno $2^h$ elementi. Quindi $\mathrm{Find}$ richiede al massimo $\log_2 n$ passi verso l'alto.
:::

::: proof
Procediamo per induzione sul numero di unioni; la compressione dei cammini può solo diminuire le altezze. All'inizio ogni albero ha altezza 0 e 1 elemento. Un'unione appende la radice $s$ dell'albero più piccolo, di dimensione $b$ e altezza $h_s$, sotto la radice $r$ di un albero di dimensione $a \ge b$. La nuova altezza è al massimo il maggiore tra $h_r$ e $h_s + 1$. Il nuovo albero ha $a + b \ge 2b \ge 2 \cdot 2^{h_s}$ elementi, e anche almeno $2^{h_r}$. Quindi ha almeno $2^{h}$ elementi per la sua nuova altezza $h$. Un albero ha al massimo $n$ elementi, quindi $2^h \le n$.
:::

::: lean prop:tree-union-size
:::

Con anche la compressione dei cammini, Tarjan dimostrò che $k$ operazioni su $n$ elementi richiedono un tempo proporzionale a $k \, \alpha(n)$, dove $\alpha$ cresce così lentamente che $\alpha(n) \le 4$ per ogni $n$ che sta in un computer [@tarjan1975]. Quindi ordinare gli archi costa più del resto, e l'algoritmo di Kruskal richiede un tempo proporzionale a $m \log m$. La funzione `Kruskal` di `examples/D1/mst` ordina gli archi e poi fa questo:

```go file=examples/D1/mst/mst.go region=kruskal
uf := NewUnionFind(n)
var tree []Edge
total := 0.0
for _, e := range sorted { // the edges by increasing weight
    if uf.Union(e.U, e.V) { // the ends lie in different trees: take e
        tree = append(tree, e)
        total += e.W
    }
}
```

## Algoritmo di Prim

L'algoritmo di Prim fa crescere un albero a partire da un vertice iniziale. A ogni passo aggiunge l'arco di peso minimo che esce dall'albero.

::: algorithm alg:prim (Algoritmo di Prim)
1. poni $S = \{s\}$ e $F = \emptyset$
2. finché $S \ne V$:
3. $\quad$ sia $e = uv$ un arco del taglio di $S$ con il peso minimo, con $u \in S$
4. $\quad$ aggiungi $e$ a $F$ e $v$ a $S$
5. restituisci $F$
:::

::: lean alg:prim
:::

L'algoritmo di Prim è corretto con lo stesso ragionamento. Prima di ogni passo $F$ è un albero con insieme dei vertici $S$, quindi nessun arco di $F$ è nel taglio di $S$, e il @thm:cut-property si applica all'arco scelto. Sul grafo della @fig:kruskal-steps da $s = a$ prende $ad$, $de$, $eg$, $ab$, $ac$ e $cf$, lo stesso albero in un ordine diverso. Un [heap]{.idx} contiene gli archi che escono dall'albero e dà rapidamente quello di peso minimo. La funzione `Prim` inserisce ogni arco nell'heap quando il suo primo estremo entra nell'albero. Salta un arco che esce dall'heap con entrambi gli estremi nell'albero:

```go file=examples/D1/mst/mst.go region=prim
in := make([]bool, n) // in[v]: v is a vertex of the tree
h := &edgeHeap{}
add := func(v int) {
    in[v] = true
    for _, e := range adj[v] {
        if !in[e.V] {
            heap.Push(h, e)
        }
    }
}
var tree []Edge
total := 0.0
add(0)
for h.Len() > 0 {
    e := heap.Pop(h).(Edge) // the lightest edge in the heap
    if in[e.V] {            // both ends are in the tree by now
        continue
    }
    tree = append(tree, e)
    total += e.W
    add(e.V)
}
```

Ogni arco entra nell'heap al massimo una volta, e ogni operazione sull'heap richiede un tempo proporzionale a $\log m$, quindi anche l'algoritmo di Prim richiede un tempo proporzionale a $m \log m$.

::: pitfall pit:tree-mst-paths (Un albero ricoprente di peso minimo non dà cammini minimi)
Il cammino tra due città in un albero ricoprente di peso minimo può essere molto più lungo del cammino minimo nel grafo. In $C_n$ con tutti i pesi pari a 1, un albero ricoprente di peso minimo è un cammino, e i suoi due estremi, vicini nel grafo, distano $n - 1$ passi nell'albero ma 1 solo passo nel grafo. Un albero ricoprente di peso minimo minimizza il peso totale, non le distanze.
:::

::: check chk:tree-mst
1. Sul grafo della @fig:kruskal-steps, quali archi appartengono a ogni albero ricoprente di peso minimo? Usa la proprietà del taglio con un insieme $S$ di un vertice.
2. Esegui l'algoritmo di Prim sullo stesso grafo da $g$. In quale ordine prende gli archi?
3. Dimostra che se tutti i pesi sono diversi, l'albero ricoprente di peso minimo è unico.
:::
