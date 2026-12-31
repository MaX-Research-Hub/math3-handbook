---
title: Il teorema di colorazione delle linee di Kőnig
source: content/D3-graph-theory/06-edge-coloring/02-ecol-konig.md
source_hash: "3400f676"
translator: agent
reviewed_by: ""
---

In D1 abbiamo colorato gli archi di $K_{3,3}$ con tre colori (@ex:col-index-examples), e il Capitolo 3 ha suddiviso gli archi di ogni grafo bipartito $k$-regolare in $k$ accoppiamenti perfetti (@thm:fctr-regular-bipartite). D. Kőnig dimostrò nel 1916 che ogni grafo bipartito richiede solo $\Delta$ colori [@konig1916]. Diamo due dimostrazioni. La prima colora un arco alla volta ed è un algoritmo. La seconda riduce al caso regolare.

## Colorazioni parziali e colori liberi

Una [colorazione parziale degli archi]{.idx} con $k$ colori assegna a un sottoinsieme di archi un colore in $\{1, \dots, k\}$, in modo che due archi colorati con un estremo comune abbiano colori diversi. Un colore è *libero* in un vertice $v$ se nessun arco colorato in $v$ lo ha. Se $v$ ha grado al più $k$ e qualche arco in $v$ non ha colore, allora almeno un colore è libero in $v$.

Siano $\alpha$ e $\beta$ due colori. Gli archi con questi colori formano un sottografo in cui ogni vertice ha grado al più 2, quindi ogni componente è un cammino o un ciclo con colori alternati. Queste componenti sono le catene di Kempe di D1 (@def:col-kempe-chain), ora per gli archi. Se $\beta$ è libero in $v$ e $\alpha$ non lo è, la componente che contiene $v$ è un cammino con $v$ come estremo, il *cammino $\alpha\beta$ da $v$*. Se si scambiano $\alpha$ e $\beta$ lungo un cammino così, si ottiene di nuovo una colorazione parziale degli archi. Ogni vertice interno del cammino mantiene un arco di ciascun colore, e i due estremi perdono un colore e guadagnano l'altro. Dopo lo scambio, $\alpha$ è libero in $v$.

## Il teorema

::: theorem thm:ecol-konig (Teorema di colorazione delle linee di Kőnig) {lean="none: Mathlib has no chromatic index; the swap along alternating paths is long"}
Ogni grafo bipartito $G$ soddisfa $\chi'(G) = \Delta(G)$.
:::

::: proof
La stima dal basso $\chi'(G) \ge \Delta(G)$ è l'@eq:col-index-lower. Per la stima dall'alto, sia $\Delta = \Delta(G)$. Coloriamo gli archi uno alla volta con i colori $1, \dots, \Delta$ mantenendo la colorazione parziale propria. Sia $uv$ un arco senza colore. Il vertice $u$ ha al più $\Delta - 1$ archi colorati, quindi qualche colore $\alpha$ è libero in $u$. Allo stesso modo qualche colore $\beta$ è libero in $v$. Se $\alpha$ è libero anche in $v$, assegna a $uv$ il colore $\alpha$.

Altrimenti sia $P$ il cammino $\alpha\beta$ da $v$. I suoi archi hanno i colori $\alpha, \beta, \alpha, \dots$ in questo ordine a partire da $v$. Scrivi $P = x_0 x_1 \dots x_r$ con $x_0 = v$. Il vertice $x_i$ sta dal lato di $v$ per $i$ pari e dal lato di $u$ per $i$ dispari. Se $u = x_i$, allora $i$ è dispari e l'arco $x_{i-1} x_i$ ha colore $\alpha$, poiché $i - 1$ è pari. Ma $\alpha$ è libero in $u$. Quindi $u$ non appartiene a $P$. Scambia $\alpha$ e $\beta$ lungo $P$. Ora $\alpha$ è libero in $v$, e resta libero in $u$. Assegna a $uv$ il colore $\alpha$.
:::

La @fig:ecol-konig mostra un passo. La dimostrazione vale anche per i multigrafi bipartiti, poiché usa solo i colori in ogni vertice.

::: figure fig:ecol-konig {fig=d3-ecol-konig width=0.85}
Un passo della dimostrazione. Il colore 1 è libero in $u$ e il colore 2 in $v$. Il cammino da $v$ nei colori 1 e 2 non può raggiungere $u$, e lo scambio libera il colore 1 in $v$.
:::

::: algorithm alg:ecol-bipartite (Colorazione degli archi di Kőnig)
1. per ogni arco $uv$, uno dopo l'altro: sia $\alpha$ un colore libero in $u$ e $\beta$ un colore libero in $v$, tra $1, \dots, \Delta$
2. se $\alpha$ non è libero in $v$, scambia $\alpha$ e $\beta$ lungo il cammino $\alpha\beta$ da $v$
3. assegna a $uv$ il colore $\alpha$
:::

In `examples/D3/edgecolor` la colorazione è una matrice `c` con `c[u][v]` il colore dell'arco $uv$, e 0 se l'arco non ha colore. La funzione `swapPath` segue il cammino da `v`.

```go file=examples/D3/edgecolor/edgecolor.go region=bipartite
u, v := e[0], e[1]
a := freeColor(g, c, u, k) // free at u, since uv has no color yet
b := freeColor(g, c, v, k) // free at v
if !free(g, c, v, a) {
    swapPath(g, c, v, a, b) // the ab-path from v cannot reach u
}
c[u][v], c[v][u] = a, a
```

Un cammino ha al più $n$ vertici. Con una tabella che assegna, per ogni vertice e ogni colore, l'arco di quel colore, un passo richiede tempo $O(n)$ e l'intero algoritmo richiede tempo $O(mn)$. I test colorano grafi bipartiti casuali con fino a 120 vertici e verificano il risultato con `Proper`.

## Una seconda dimostrazione con un supergrafo regolare

::: proof
Dimostriamo $\chi'(G) \le \Delta$ in un secondo modo, per un grafo bipartito $G$ con lati $X$ e $Y$. Aggiungi vertici isolati al lato più piccolo, in modo che $|X| = |Y|$. Ogni arco ha un estremo in $X$ e uno in $Y$, quindi
$$ \sum_{x \in X} d(x) = m = \sum_{y \in Y} d(y) . $$
Supponi che qualche vertice di $X$ abbia grado minore di $\Delta$. Allora la somma su $X$ è minore di $\Delta |X|$, quindi anche la somma su $Y$ è minore di $\Delta |Y|$, e qualche vertice di $Y$ ha grado minore di $\Delta$. Unisci questi due vertici con un nuovo arco, che può essere parallelo a uno esistente. Ripeti finché ogni vertice ha grado $\Delta$. Il risultato è un multigrafo bipartito $\Delta$-regolare $H$ che contiene $G$. Per il @thm:fctr-regular-bipartite, che vale per i multigrafi, gli archi di $H$ si suddividono in $\Delta$ accoppiamenti perfetti. Le loro restrizioni a $G$ sono $\Delta$ accoppiamenti che coprono gli archi di $G$.
:::

La seconda dimostrazione usa il teorema di Hall, attraverso il @thm:fctr-regular-bipartite. La prima dimostrazione dà un algoritmo e non richiede alcun teorema sugli accoppiamenti. Dal teorema si ricava anche un fatto sugli accoppiamenti.

::: corollary cor:ecol-regular-bipartite (Un accoppiamento per i vertici di grado massimo) {lean="none: rests on Kőnig's line coloring theorem"}
Ogni grafo bipartito $G$ con almeno un arco ha un accoppiamento che copre tutti i vertici di grado $\Delta(G)$. I suoi archi si suddividono in $\Delta(G)$ accoppiamenti di questo tipo.
:::

::: proof
Colora gli archi con $\Delta = \Delta(G)$ colori per il @thm:ecol-konig. Un vertice di grado $\Delta$ incontra $\Delta$ archi di colori diversi, quindi incontra ogni classe di colore. Ciascuna delle $\Delta$ classi di colore è quindi un accoppiamento che copre tutti i vertici di grado $\Delta$.
:::

Per un grafo bipartito $k$-regolare il corollario ridà il @thm:fctr-regular-bipartite: ogni classe di colore è un accoppiamento perfetto.

::: check chk:ecol-konig
1. Nella dimostrazione del @thm:ecol-konig, perché un colore è libero in $u$, sebbene $u$ possa avere grado $\Delta$?
2. Perché la dimostrazione non funziona per il triangolo $K_3$? Dove si usa la bipartizione?
3. Colora gli archi del cubo $Q_3$ con tre colori.
:::
