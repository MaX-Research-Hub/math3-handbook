---
title: Richiami sui grafi orientati
source: content/D3-graph-theory/09-directed-graphs/01-dig-basics.md
source_hash: "5af7d49c"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 abbiamo definito un grafo orientato $D$ con i suoi vertici e i suoi archi (@def:kcon-directed-graph). Un arco $uv$ va dalla sua coda $u$ alla sua testa $v$, e $D$ può avere sia l'arco $uv$ sia l'arco $vu$. Il grado uscente $\deg^{+}(v)$ conta gli archi che escono da $v$, e il grado entrante $\deg^{-}(v)$ conta gli archi che entrano in $v$. Questa sezione aggiunge le passeggiate e i cicli, e ordina i vertici di un grafo orientato privo di cicli orientati.

## Passeggiate, cammini e cicli

Una [passeggiata orientata]{.idx} da $v_0$ a $v_k$ è una successione di vertici $v_0, v_1, \dots, v_k$ in cui ogni $v_{i-1}v_i$ è un arco. La sua lunghezza è $k$, il numero di archi. È un cammino orientato quando i suoi vertici sono tutti distinti. È un [ciclo orientato]{.idx} quando $k \ge 2$, $v_k = v_0$ e i vertici $v_0, \dots, v_{k-1}$ sono tutti distinti. Quindi i due archi $uv$ e $vu$ formano un ciclo orientato di lunghezza 2. Diciamo che $u$ [raggiunge]{.idx} $v$ quando $D$ ha un cammino orientato da $u$ a $v$. Ogni vertice raggiunge se stesso.

Una passeggiata orientata da $u$ a $v$ contiene un cammino orientato da $u$ a $v$: togli la parte tra due visite dello stesso vertice, e ripeti. Allo stesso modo, una passeggiata orientata chiusa di lunghezza positiva contiene un ciclo orientato.

Il lemma delle strette di mano del Capitolo 1 (@eq:kcon-directed-handshake) ha una forma locale. Per un insieme $X$ di vertici, sia $a^{+}(X)$ il numero di archi con la coda in $X$ e la testa fuori da $X$. Sia $a^{-}(X)$ il numero di archi con la testa in $X$ e la coda fuori da $X$.

::: proposition prop:dig-degree-sum (Somma dei gradi)
Sia $D$ un grafo orientato con $m$ archi. Allora $\sum_{v} \deg^{+}(v) = \sum_{v} \deg^{-}(v) = m$. Inoltre, per ogni insieme $X$ di vertici,
$$ \sum_{v \in X} \bigl(\deg^{+}(v) - \deg^{-}(v)\bigr) = a^{+}(X) - a^{-}(X) . $$ {#eq:dig-degree-sum}
:::

::: proof
Ogni arco aggiunge 1 al grado uscente della sua coda e 1 al grado entrante della sua testa, quindi entrambe le somme valgono $m$. Nell'@eq:dig-degree-sum, un arco con entrambi gli estremi in $X$ aggiunge $1 - 1 = 0$ al primo membro. Un arco che esce da $X$ aggiunge 1, un arco che entra in $X$ aggiunge $-1$, e un arco senza estremi in $X$ non aggiunge nulla.
:::

::: lean prop:dig-degree-sum
:::

## Grafi orientati aciclici

::: definition def:dig-topological-order (Grafo orientato aciclico e ordine topologico)
Un **grafo orientato aciclico** è un grafo orientato privo di cicli orientati. Un **ordine topologico** di un grafo orientato $D$ è un ordine $v_1, v_2, \dots, v_n$ dei suoi vertici tale che ogni arco vada in avanti: per ogni arco $v_i v_j$ si ha $i < j$.
:::

::: lean def:dig-topological-order
:::

Una [sorgente]{.idx} è un vertice con grado entrante 0, e un [pozzo]{.idx} è un vertice con grado uscente 0. In un ordine topologico il primo vertice è una sorgente e l'ultimo è un pozzo.

::: theorem thm:dig-topological-order (Ordini topologici)
Un grafo orientato ha un ordine topologico se e solo se è aciclico.
:::

::: proof
Sia $v_1, \dots, v_n$ un ordine topologico. Lungo un ciclo orientato l'indice del vertice cresce a ogni arco, quindi non può tornare al punto di partenza. Quindi $D$ è aciclico.

Viceversa, sia $D$ aciclico con $n \ge 1$ vertici. Intanto, $D$ ha una sorgente. Prendi un cammino orientato $P$ di lunghezza massima, con primo vertice $u$. Un arco $wu$ con $w$ su $P$ chiude un ciclo orientato, e un arco $wu$ con $w$ fuori da $P$ dà un cammino più lungo. Quindi nessun arco entra in $u$. Ora procedi per induzione su $n$. Metti la sorgente $u$ per prima. Il grafo $D - u$ è aciclico, quindi ha un ordine topologico per induzione, e lo metti dopo $u$. Ogni arco uscente da $u$ esce da $u$, quindi va in avanti.
:::

::: lean thm:dig-topological-order
:::

La dimostrazione è un algoritmo. Toglie una sorgente dopo l'altra, e fallisce esattamente quando il grafo ha un ciclo orientato. A. B. Kahn lo pubblicò nel 1962 per le reti dei grandi progetti [@kahn1962].

::: algorithm alg:dig-topological (Ordine topologico con sorgenti)
Input: un grafo orientato $D$.

1. calcola $\deg^{-}(v)$ per ogni vertice $v$, e sia $R$ l'insieme delle sorgenti
2. finché $R$ non è vuoto: togli un vertice $v$ da $R$ e mettilo al posto successivo nell'ordine. Per ogni arco $vw$, riduci $\deg^{-}(w)$ di 1 e aggiungi $w$ a $R$ se diventa 0
3. se l'ordine contiene tutti gli $n$ vertici, restituiscilo; altrimenti $D$ ha un ciclo orientato
:::

Ogni arco viene esaminato una sola volta, quindi l'algoritmo impiega un tempo proporzionale a $n + m$. In `examples/D3/digraph` la funzione `Topological` mantiene $R$ come una pila:

```go file=examples/D3/digraph/digraph.go region=topological
indeg := make([]int, n)
for _, heads := range out {
    for _, w := range heads {
        indeg[w]++
    }
}
var ready []int // the vertices that no arc enters from the vertices not yet in the order
for v := range n {
    if indeg[v] == 0 {
        ready = append(ready, v)
    }
}
for len(ready) > 0 {
    v := ready[len(ready)-1]
    ready = ready[:len(ready)-1]
    order = append(order, v)
    for _, w := range out[v] { // remove v and its arcs
        indeg[w]--
        if indeg[w] == 0 {
            ready = append(ready, w)
        }
    }
}
```

I grafi orientati aciclici descrivono dipendenze. In un corso i vertici sono gli argomenti, e un arco $uv$ dice che l'argomento $v$ usa l'argomento $u$. Un ordine topologico è un ordine in cui insegnarli. Una biblioteca di dimostrazioni formali, come in F4, ha la stessa struttura: da ogni lemma partono archi verso i risultati che lo usano, e un verificatore di dimostrazioni legge i lemmi in un ordine topologico. La @fig:dig-topological disegna un grafo orientato aciclico a livelli. Il livello di un vertice è il numero di vertici di un cammino orientato di lunghezza massima che termina in esso, quindi ogni arco va a un livello superiore.

::: figure fig:dig-topological {fig=d3-dig-topological width=0.75}
Un grafo orientato aciclico con otto vertici, disegnato in quattro livelli successivi. Ogni arco va a un livello successivo, quindi qualsiasi ordine che elenchi i livelli uno dopo l'altro è un ordine topologico. I numeri sotto i vertici danno un ordine di questo tipo.
:::

Un grafo orientato aciclico ha in generale molti ordini topologici. Ne ha esattamente uno se e solo se ha un cammino orientato che attraversa tutti i suoi vertici (@exr:dig-topological-count).

::: check chk:dig-basics
1. I vertici sono $1, \dots, 4$ e gli archi sono $12$, $13$, $24$ e $34$. Elenca tutti gli ordini topologici.
2. Usa l'@eq:dig-degree-sum per dimostrare che in un grafo orientato in cui ogni vertice ha $\deg^{+}(v) = \deg^{-}(v)$ il numero di archi uscenti da ogni insieme $X$ è uguale al numero di archi entranti in esso.
3. Perché un grafo orientato aciclico con almeno un vertice ha un pozzo?
:::
