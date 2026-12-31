---
title: Vertici di taglio e blocchi
source: content/D3-graph-theory/01-graph-connectivity/02-kcon-blocks.md
source_hash: "fead2a42"
translator: agent
reviewed_by: ""
---

I vertici di taglio dividono un grafo in pezzi più connessi, che si uniscono tra loro come in un albero. Una visita in profondità li trova tutti.

## Vertici di taglio e blocchi

::: definition def:kcon-cut-vertex (Vertice di taglio)
Un vertice $v$ di un grafo $G$ è un **vertice di taglio** quando $G - v$ ha più componenti di $G$.
:::

::: lean def:kcon-cut-vertex
:::

Un vertice di taglio è per i vertici quello che un [[bridge|ponte]] è per gli archi (@def:bridge). Se $uv$ è un ponte e $\deg u \ge 2$, allora $u$ è un vertice di taglio, ma due triangoli con un vertice in comune hanno un vertice di taglio e nessun ponte.

::: definition def:kcon-block (Blocco)
Un **blocco** di un grafo $G$ è un sottografo connesso massimale $B$ di $G$ che non ha vertici di taglio suoi. Massimale significa che nessun sottografo connesso più grande di $G$ privo di vertici di taglio contiene $B$.
:::

::: lean def:kcon-block
:::

Un blocco con almeno tre vertici è 2-connesso, un blocco con due vertici è un ponte e un blocco con un vertice è un vertice isolato. La @fig:kcon-blocks mostra un grafo con cinque blocchi.

::: figure fig:kcon-blocks {fig=d3-kcon-blocks width=0.9}
Un grafo con dodici vertici e cinque blocchi: il triangolo $B_1$, il blocco 2-connesso $B_2$ su $c, d, e, f$, il ponte $B_3 = eg$, il 4-ciclo $B_4$ e il triangolo $B_5$. I vertici di taglio $c$, $e$ e $g$ sono i cerchietti vuoti.
:::

Ogni arco appartiene a un blocco, e la prossima proposizione mostra che questo blocco è unico.

::: proposition prop:kcon-blocks-meet (Due blocchi si incontrano in al più un vertice) {lean="none: Mathlib has no blocks of a graph; a block library over subgraphs is a long proof"}
Due blocchi diversi $B_1$ e $B_2$ di $G$ condividono al più un vertice. Se condividono un vertice $v$, allora $v$ è un vertice di taglio di $G$. Viceversa, ogni vertice di taglio di $G$ appartiene ad almeno due blocchi.
:::

::: proof
Prima un'osservazione. Siano $H_1$ e $H_2$ sottografi connessi privi di vertici di taglio. Se condividono almeno due vertici, allora $H_1 \cup H_2$ è connesso e non ha vertici di taglio. Infatti per ogni vertice $w$ i grafi $H_1 - w$ e $H_2 - w$ sono connessi e condividono un vertice.

Se $B_1$ e $B_2$ condividono due vertici, allora per l'osservazione $B_1 \cup B_2$ è connesso e non ha vertici di taglio. Per la massimalità $B_1 = B_1 \cup B_2 = B_2$, una contraddizione.

Ora supponi che $B_1$ e $B_2$ condividano il vertice $v$. Nessun blocco è il singolo vertice $v$, poiché un vertice isolato non appartiene a nessun altro blocco. Quindi $B_1 - v$ e $B_2 - v$ non sono vuoti. Supponi che $G - v$ abbia un cammino $P$ da $B_1 - v$ a $B_2 - v$. Allora $B_1 \cup B_2 \cup P$ non ha vertici di taglio: senza $v$ resta connesso attraverso $P$, e senza un altro vertice i due blocchi restano uniti in $v$, con i pezzi di $P$ attaccati. Questo contraddice la massimalità di $B_1$. Quindi un cammino così non esiste, e $v$ è un vertice di taglio.

Per il viceversa, sia $v$ un vertice di taglio e siano $x$ e $y$ vicini di $v$ in componenti diverse di $G - v$. Gli archi $vx$ e $vy$ non appartengono a un ciclo comune, poiché il resto di quel ciclo collegherebbe $x$ a $y$ in $G - v$. Se appartenessero allo stesso blocco $B$, allora $B$ avrebbe almeno tre vertici, quindi sarebbe 2-connesso, e $B - v$ collegherebbe $x$ a $y$. Quindi $vx$ e $vy$ appartengono a blocchi diversi, ed entrambi contengono $v$.
:::

## L'albero dei blocchi

::: definition def:kcon-block-graph (Albero dei blocchi)
L'**albero dei blocchi** di un grafo $G$ è il grafo bipartito che ha per vertici i blocchi e i vertici di taglio di $G$, con un arco tra un blocco $B$ e un vertice di taglio $c$ quando $c \in B$.
:::

::: lean def:kcon-block-graph
:::

::: theorem thm:kcon-block-tree (I blocchi formano un albero) {lean="none: Mathlib has no blocks and no block-cutvertex graph; the tree proof is long"}
Se $G$ è connesso, il suo grafo dei blocchi è un [[tree|albero]].
:::

::: proof
Il grafo è connesso. Siano $B$ e $B'$ blocchi, con $x \in B$ e $y \in B'$, e prendi un cammino da $x$ a $y$ in $G$. Ognuno dei suoi archi appartiene a un blocco. Dove il cammino passa da un blocco all'altro, i due blocchi condividono il vertice di passaggio. È un vertice di taglio per la @prop:kcon-blocks-meet, adiacente a entrambi i blocchi. Quindi i blocchi lungo il cammino, con questi vertici di taglio, formano una passeggiata da $B$ a $B'$. La dimostrazione che il grafo non ha cicli è nell'@exr:kcon-block-tree.
:::

La @fig:kcon-block-tree mostra l'albero del grafo della @fig:kcon-blocks. Un vertice di taglio ha grado almeno 2 nell'albero, per la @prop:kcon-blocks-meet, quindi le foglie dell'albero sono blocchi. Un blocco foglia contiene esattamente un vertice di taglio. Un [[tree|albero]] con almeno due vertici ha almeno due [[leaf|foglie]] (@prop:tree-two-leaves). Quindi un grafo connesso con un vertice di taglio ha almeno due blocchi foglia.

::: figure fig:kcon-block-tree {fig=d3-kcon-block-tree width=0.75}
L'albero dei blocchi del grafo della @fig:kcon-blocks. I blocchi sono riquadri e i vertici di taglio sono punti. Le foglie $B_1$, $B_4$ e $B_5$ sono i blocchi foglia.
:::

## I punti bassi trovano i blocchi

D1 ha trovato i ponti con una [[depth-first-search|visita in profondità]] (@alg:dfs), e la stessa visita trova i blocchi. La visita numera i vertici $1, 2, \dots$ nell'ordine in cui li incontra, e scriviamo $\mathrm{pre}(v)$ per il numero di $v$. Ogni arco che non è nell'albero unisce un vertice a uno dei suoi antenati (@prop:conn-dfs-ancestor); lo chiamiamo [arco all'indietro]{.idx}, dall'estremo più in basso a quello più in alto. Il [punto basso]{.idx} $\mathrm{low}(v)$ è il minimo tra $\mathrm{pre}(v)$ e i numeri $\mathrm{pre}(w)$ dei vertici $w$ che un arco all'indietro raggiunge da un discendente di $v$, dove anche $v$ conta come discendente di sé stesso. Soddisfa
$$ \mathrm{low}(u) = \min\bigl( \{\mathrm{pre}(u)\} \cup \{\mathrm{pre}(w) : uw \text{ arco all'indietro verso l'alto}\} \cup \{\mathrm{low}(v) : v \text{ figlio di } u\} \bigr) , $$ {#eq:kcon-low}
quindi la visita lo calcola quando lascia $u$.

::: proposition prop:kcon-lowpoint (Il test del punto basso) {lean="none: a statement about a run of depth-first search, and Mathlib has no model of this algorithm"}
Esegui una visita in profondità su un grafo connesso dalla radice $r$. Allora:

1. la radice $r$ è un vertice di taglio se e solo se ha almeno due figli;
2. un vertice $u \ne r$ è un vertice di taglio se e solo se ha un figlio $v$ con $\mathrm{low}(v) \ge \mathrm{pre}(u)$.
:::

::: proof
Per un vertice $v$, sia $T_v$ l'insieme dei discendenti di $v$. Per la @prop:conn-dfs-ancestor, ogni arco che esce da $T_v$ porta a un antenato di $v$: è l'arco dell'albero verso il genitore, oppure un arco all'indietro.

1. Se $r$ ha un solo figlio, $G - r$ contiene l'albero privato della sua radice, quindi è connesso. Se $r$ ha due figli $v$ e $v'$, un arco che esce da $T_v$ sale a un antenato di $v$, e l'unico è $r$. Quindi $T_v$ è una componente di $G - r$, e $r$ è un vertice di taglio.
2. Supponi che $u$ abbia un figlio $v$ con $\mathrm{low}(v) \ge \mathrm{pre}(u)$. Allora nessun arco all'indietro da $T_v$ sale oltre $u$, quindi ogni arco che esce da $T_v$ finisce in $u$. In $G - u$ l'insieme $T_v$ è separato dalla radice, e $u$ è un vertice di taglio. Viceversa, se $\mathrm{low}(v) < \mathrm{pre}(u)$ per ogni figlio $v$, ogni $T_v$ ha un arco all'indietro verso un antenato proprio di $u$. Quindi in $G - u$ ogni $T_v$ è unito alla radice, e così anche il resto, attraverso l'albero.
:::

Per trovare i blocchi stessi, la visita tiene una pila di archi. Mette in pila ogni arco dell'albero quando lo percorre in discesa e ogni arco all'indietro quando lo vede per la prima volta. Quando la visita di un figlio $v$ di $u$ termina con $\mathrm{low}(v) \ge \mathrm{pre}(u)$, gli archi sopra $uv$ nella pila, insieme a $uv$, formano un blocco, e la visita li toglie dalla pila. La @fig:kcon-lowpoint mostra i numeri per il grafo della @fig:kcon-blocks.

::: algorithm alg:kcon-blocks (Blocchi con punti bassi)
1. poni $t = 1$ e chiama $\mathrm{visit}(r, \text{none})$, dove $\mathrm{visit}(u, p)$ fa quanto segue:
2. $\quad$ poni $\mathrm{pre}(u) = \mathrm{low}(u) = t$ e aumenta $t$ di 1
3. $\quad$ per ogni vicino $v$ di $u$:
4. $\quad\quad$ se $v$ non è numerato: metti $uv$ in pila, chiama $\mathrm{visit}(v, u)$ e poni $\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{low}(v))$
5. $\quad\quad\quad$ se $\mathrm{low}(v) \ge \mathrm{pre}(u)$: togli dalla pila gli archi fino a $uv$; formano un blocco
6. $\quad\quad$ altrimenti se $v \ne p$ e $\mathrm{pre}(v) < \mathrm{pre}(u)$: metti $uv$ in pila e poni $\mathrm{low}(u) = \min(\mathrm{low}(u), \mathrm{pre}(v))$
:::

```go file=examples/D3/connectivity/connectivity.go region=blocks
var visit func(u, p int)
visit = func(u, p int) {
    pre[u], low[u] = t, t
    t++
    children := 0
    for _, v := range g.Neighbors(u) {
        switch {
        case pre[v] == -1: // a tree edge from u down to v
            stack = append(stack, [2]int{u, v})
            children++
            visit(v, u)
            low[u] = min(low[u], low[v])
            if low[v] >= pre[u] { // nothing below v climbs above u: a block ends at u
                if p != -1 || children > 1 {
                    isCut[u] = true
                }
                blocks = append(blocks, pop(&stack, [2]int{u, v}))
            }
        case v != p && pre[v] < pre[u]: // a back edge from u up to v
            stack = append(stack, [2]int{u, v})
            low[u] = min(low[u], pre[v])
        }
    }
}
```

La funzione `Blocks` di `examples/D3/connectivity` esegue questa visita da ogni vertice non ancora numerato. Un vertice $u$ è un vertice di taglio quando la condizione della riga 5 vale per esso, tranne la radice, che deve avere due figli. Ogni arco entra nella pila ed esce una volta sola, quindi il tempo è proporzionale a $n + m$. Questo è il metodo di Tarjan [@tarjan1972].

::: figure fig:kcon-lowpoint {fig=d3-kcon-lowpoint width=0.9}
L'albero della visita in profondità del grafo della @fig:kcon-blocks da $a$, con gli archi all'indietro tratteggiati. Ogni vertice mostra $\mathrm{pre}$ e $\mathrm{low}$. I figli $d$, $g$, $k$ e $h$ hanno $\mathrm{low} \ge \mathrm{pre}$ dei loro genitori $c$, $e$, $e$ e $g$, quindi questi sono i vertici di taglio.
:::

::: example
Nella @fig:kcon-lowpoint gli archi all'indietro $ec$ e $fc$ danno $\mathrm{low}(d) = 3 = \mathrm{pre}(c)$, quindi $c$ è un vertice di taglio, e gli archi messi in pila da $cd$ in poi formano il blocco $B_2$. Il figlio $g$ di $e$ ha $\mathrm{low}(g) = 7 > 5 = \mathrm{pre}(e)$, quindi $eg$ è un ponte, secondo la regola di D1.
:::

::: check chk:kcon-blocks
1. Trova i blocchi e i vertici di taglio del cammino $P_5$ e del grafo formato da due triangoli che condividono un vertice.
2. Disegna l'albero dei blocchi della rete della @fig:kcon-opening.
3. Nella @fig:kcon-lowpoint, quale vertice $u$ e quale figlio $v$ danno il blocco $B_5$, e perché $a$ non è un vertice di taglio?
:::
