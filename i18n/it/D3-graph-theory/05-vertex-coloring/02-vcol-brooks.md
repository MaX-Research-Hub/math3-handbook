---
title: Il teorema di Brooks
source: content/D3-graph-theory/05-vertex-coloring/02-vcol-brooks.md
source_hash: "0e895322"
translator: agent
reviewed_by: ""
---

D1 enuncia il teorema di Brooks (@thm:brooks): un grafo connesso $G$ che non è né completo né un ciclo dispari soddisfa $\chi(G) \le \Delta(G)$. In D1 è dimostrato il caso di un grafo che ha un vertice di grado minore di $\Delta(G)$ (@prop:col-brooks-nonregular). La dimostrazione colora in modo goloso nell'ordine decrescente della distanza da quel vertice $r$, con $r$ per ultimo. Ciascun vertice diverso da $r$ ha un vicino meno distante da $r$, che viene dopo, quindi al più $\Delta - 1$ dei suoi vicini sono colorati prima di lui. Il vertice $r$ ha meno di $\Delta$ vicini. Ora dimostriamo il caso regolare, con la dimostrazione data da L. Lovász nel 1975 [@lovasz1975].

## Due vicini con lo stesso colore

In un grafo $\Delta$-regolare, l'ultimo vertice $x$ di qualsiasi ordine ha $\Delta$ vicini colorati, quindi due di essi devono condividere un colore. L'idea di Lovász è di colorare per primi due vicini non adiacenti $y$ e $z$ di $x$, entrambi con il colore 1. Gli altri vertici seguono in ordine di distanza decrescente da $x$ in $G - y - z$, che deve essere connesso.

::: lemma lem:vcol-lovasz-triple (Terna di Lovász) {lean="none: needs 2-connectivity and a long case split"}
Sia $G$ un grafo $\Delta$-regolare 2-connesso con $\Delta \ge 3$ che non è completo. Allora $G$ ha un vertice $x$ con due vicini $y$ e $z$ tali che $y$ e $z$ non sono adiacenti e $G - y - z$ è connesso.
:::

::: proof
Supponi dapprima che $G$ sia 3-connesso. Il grafo è connesso e non completo, quindi ha due vertici a distanza 2, con un cammino $y x z$ tra loro. Allora $y$ e $z$ non sono adiacenti e $G - y - z$ è connesso perché $\kappa(G) \ge 3$.

Ora supponi che $\kappa(G) = 2$. Allora qualche vertice $x$ ha la proprietà che $G - x$ ha un [[cut-vertex|vertice di taglio]]: prendi $x$ in un insieme separante di due vertici. Il grafo $G - x$ è connesso, poiché $G$ è 2-connesso, e ha grado minimo almeno $\Delta - 1 \ge 2$. Per il @thm:kcon-block-tree esso ha almeno due blocchi foglia $B_1$ e $B_2$, e per l'@exr:kcon-leaf-block ogni blocco foglia è 2-connesso. Sia $c_i$ il vertice di taglio di $G - x$ in $B_i$. Se $x$ non avesse un vicino in $B_i - c_i$, allora $c_i$ separerebbe $B_i - c_i$ dal resto di $G$ e $G$ non sarebbe 2-connesso. Quindi $x$ ha un vicino $y \in B_1 - c_1$ e un vicino $z \in B_2 - c_2$.

I vertici $y$ e $z$ non sono adiacenti, perché un arco tra di essi apparterrebbe a un solo blocco di $G - x$, mentre $y$ e $z$ appartengono a blocchi diversi e non sono vertici di taglio. Il grafo $B_1 - y$ è connesso e contiene $c_1$, poiché $B_1$ è 2-connesso, e allo stesso modo $B_2 - z$ è connesso e contiene $c_2$. Quindi, tolti $y$ e $z$ da $G - x$, resta un grafo connesso. Infine $x$ ha grado $\Delta \ge 3$, quindi ha un vicino diverso da $y$ e $z$, e $G - y - z$ è connesso.
:::

::: theorem thm:vcol-brooks (Teorema di Brooks) {lean="none: Brooks's theorem is not in Mathlib; the proof is long"}
Sia $G$ un grafo connesso che non è né un grafo completo né un ciclo dispari. Allora $\chi(G) \le \Delta(G)$.
:::

::: proof
Sia $\Delta = \Delta(G)$. Se $\Delta \le 2$, allora $G$ è un cammino o un ciclo pari, poiché è connesso, non è completo e non è un ciclo dispari. Allora $\chi(G) \le 2 = \Delta$ a meno che $G$ non sia $K_1$ o $K_2$, che sono completi. Quindi supponi $\Delta \ge 3$. Se $G$ non è regolare, la @prop:col-brooks-nonregular dà il risultato. Quindi supponi che $G$ sia $\Delta$-regolare.

Supponi che $G$ abbia un vertice di taglio $v$. Siano $C_1, \dots, C_t$ le componenti di $G - v$, con $t \ge 2$, e sia $G_i = G[C_i \cup \{v\}]$. In $G_i$ il vertice $v$ ha meno di $\Delta$ vicini, poiché ha vicini in ogni $C_j$. Colora $G_i$ in modo goloso nell'ordine di distanza decrescente da $v$, con $v$ per ultimo. Come nella @prop:col-brooks-nonregular, questo usa al più $\Delta$ colori. Rinomina i colori in ogni $G_i$ in modo che $v$ riceva il colore 1. Le colorazioni sono d'accordo in $v$, e nessun arco unisce due $C_i$ diversi, quindi insieme colorano $G$ con $\Delta$ colori.

Ora sia $G$ 2-connesso. Prendi $x, y, z$ come nel @lem:vcol-lovasz-triple. Ordina i vertici come segue. Per primi vengono $y$ e $z$. Poi vengono i vertici di $G - y - z$ in ordine di distanza decrescente da $x$ in $G - y - z$, distanza che è finita perché questo grafo è connesso. Il vertice $x$ viene per ultimo. Il metodo goloso assegna a $y$ e $z$ il colore 1, poiché non sono adiacenti. Un vertice $v \notin \{x, y, z\}$ ha un vicino su un cammino minimo verso $x$ in $G - y - z$, e questo vicino viene dopo $v$. Quindi al più $\Delta - 1$ vicini di $v$ sono colorati prima di $v$, e $v$ riceve un colore al più $\Delta$. Tra i $\Delta$ vicini di $x$ ci sono $y$ e $z$, che hanno lo stesso colore, quindi usano al più $\Delta - 1$ colori. Quindi anche $x$ riceve un colore al più $\Delta$.
:::

Questo dimostra il @thm:brooks di D1. La @fig:vcol-brooks mostra l'ordine sul grafo di Petersen, che è 3-connesso. Un vertice $x$ qualsiasi e due suoi vicini formano una terna adatta, poiché il grafo di Petersen non ha triangoli.

::: figure fig:vcol-brooks {fig=d3-vcol-brooks width=0.8}
L'ordine di Lovász sul grafo di Petersen. (a) I vertici $y$ e $z$ vengono per primi. Gli altri seguono in ordine di distanza decrescente da $x$ in $G - y - z$, lungo l'albero della visita, disegnato spesso, e $x$ è l'ultimo. I numeri indicano le posizioni nell'ordine. (b) Il metodo goloso in questo ordine assegna a $y$ e $z$ il colore 1, e tre colori bastano.
:::

## L'algoritmo

La dimostrazione è un algoritmo. Richiede una visita in ampiezza, una ricerca di un vertice di taglio e, nel caso 2-connesso, una ricerca della terna.

::: algorithm alg:vcol-brooks (Una colorazione con $\Delta$ colori)
1. se $G$ è completo o un ciclo dispari, fermati; se $\Delta \le 2$, colora con due colori
2. se un vertice $r$ ha grado minore di $\Delta$: colora in modo goloso nell'ordine di distanza decrescente da $r$, con $r$ per ultimo
3. se $G$ ha un vertice di taglio $v$: colora ogni $G[C_i \cup \{v\}]$ con $v$ per ultimo come nel passo 2, e rinomina i colori in modo che $v$ abbia il colore 1 in tutti
4. altrimenti trova $x, y, z$ come nel @lem:vcol-lovasz-triple, e colora in modo goloso nell'ordine $y$, $z$, poi $G - y - z$ per distanza decrescente da $x$, con $x$ per ultimo
:::

In `examples/D3/coloring`, la funzione `farFirst` restituisce i vertici di una visita in ampiezza in ordine inverso, con la radice per ultima. Nell'ultimo caso, `Brooks` prova tutte le terne, e il lemma mostra che una riesce.

```go file=examples/D3/coloring/coloring.go region=brooks
for r := 0; r < n; r++ {
    if g.Degree(r) < delta { // not regular: color r last
        return d1col.Greedy(g, farFirst(g, r, make([]bool, n)))
    }
}
for v := 0; v < n; v++ {
    if !connectedWithout(g, v) { // a cut vertex
        return byCutVertex(g, v)
    }
}
for x := 0; x < n; x++ { // 2-connected and regular
    nb := g.Neighbors(x)
    for i, y := range nb {
        for _, z := range nb[i+1:] {
            if !g.HasEdge(y, z) && connectedWithout(g, y, z) {
                gone := make([]bool, n)
                gone[y], gone[z] = true, true
                order := append([]int{y, z}, farFirst(g, x, gone)...)
                return d1col.Greedy(g, order) // y and z get color 0
            }
        }
    }
}
```

I test eseguono `Brooks` su grafi casuali, grafi regolari casuali, ipercubi, il grafo di Petersen e un grafo 4-regolare con un vertice di taglio, e verificano ogni colorazione. La ricerca della terna costa $O(n \Delta^2 (n + m))$ passi; un tempo lineare è possibile (@exr:vcol-lovasz-paper).

::: pitfall pit:vcol-brooks-chi (La stima di Brooks è in genere lontana da $\chi$)
Il teorema di Brooks migliora la stima golosa di un solo colore. Non dice nulla sui grafi con $\chi$ molto minore di $\Delta$. La stella $K_{1,n}$ ha $\Delta = n$ e $\chi = 2$. Per una buona stima, prova prima con la degenerazione del @thm:vcol-szekeres-wilf.
:::

::: check chk:vcol-brooks
1. Perché la dimostrazione richiede che $y$ e $z$ non siano adiacenti, e perché $G - y - z$ deve essere connesso?
2. In $K_{3,3}$, trova una terna $x, y, z$ come nel @lem:vcol-lovasz-triple. Cosa dà il metodo goloso nell'ordine della dimostrazione?
3. Dove la dimostrazione usa che $G$ non è un ciclo dispari? Dove usa che $G$ non è completo?
:::
