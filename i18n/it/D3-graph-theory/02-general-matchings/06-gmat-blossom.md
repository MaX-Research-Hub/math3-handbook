---
title: L'algoritmo dei fiori di Edmonds
source: content/D3-graph-theory/02-general-matchings/06-gmat-blossom.md
source_hash: "8563f8aa"
translator: agent
reviewed_by: ""
---

Edmonds migliorò la ricerca di D1 nel 1965 [@edmonds1965]. Quando la ricerca incontra un ciclo dispari, lo riduce a un singolo vertice e continua. Questa sezione costruisce l'algoritmo e ne dimostra la correttezza con una barriera.

## Foreste alternate

La ricerca fa crescere insieme gli alberi di tutti i vertici liberi. Ogni vertice di un albero è pari o dispari, a seconda della distanza dalla radice.

::: definition def:gmat-alternating-tree (Foresta alternata)
Sia $M$ un accoppiamento di $G$. Una **foresta alternata** per $M$ è una foresta $F$ in $G$ con queste proprietà. Ogni albero di $F$ contiene esattamente un vertice libero, la sua radice. Un vertice a distanza pari dalla sua radice è pari, e uno a distanza dispari è dispari. Ogni vertice dispari ha esattamente due vicini in $F$: il suo genitore, e il suo compagno in $M$, che è il suo unico figlio. Un albero di $F$ è un **albero alternato**.
:::

::: lean def:gmat-alternating-tree
:::

In un albero alternato il cammino dalla radice a qualsiasi vertice è alternato. Inizia con un arco fuori da $M$, e raggiunge ogni vertice pari diverso dalla radice con un arco di $M$. La @fig:gmat-alternating-tree mostra una foresta con due alberi.

::: figure fig:gmat-alternating-tree {fig=d3-gmat-alternating-tree width=0.55}
Una foresta alternata con le radici $r$ e $r'$. I vertici pari sono pieni, i vertici dispari sono vuoti, e gli archi spessi appartengono a $M$. L'arco tratteggiato $b_3 b_4$ unisce vertici pari di due alberi. L'arco tratteggiato $b_1 b_3$ unisce vertici pari dello stesso albero.
:::

La ricerca prende un vertice pari $u$ e un arco $uv$ fuori da $M$. Ci sono quattro casi.

- Il vertice $v$ non è nella foresta. Allora $v$ è coperto, e $v$ diventa dispari con genitore $u$, e il suo compagno diventa pari.
- Il vertice $v$ è dispari. Allora l'arco non aggiunge niente.
- Il vertice $v$ è pari in un altro albero. Il cammino nell'albero dalla radice di $u$ a $u$, l'arco $uv$, e il cammino nell'albero da $v$ alla sua radice formano un cammino aumentante. Nella @fig:gmat-alternating-tree l'arco $b_3 b_4$ dà $r\,a_2\,b_2\,a_3\,b_3\,b_4\,a_4\,r'$.
- Il vertice $v$ è pari nello stesso albero. I cammini nell'albero da $u$ e da $v$ si incontrano in un vertice pari $b$, e con l'arco $uv$ chiudono un ciclo dispari. Nella @fig:gmat-alternating-tree l'arco $b_1 b_3$ chiude $r\,a_1\,b_1\,b_3\,a_3\,b_2\,a_2\,r$.

L'ultimo caso è quello che la ricerca bipartita non incontra mai. In un grafo bipartito due vertici pari stanno sullo stesso lato e non sono adiacenti.

## Fiori e riduzione

::: definition def:gmat-blossom (Fiore)
Sia $M$ un accoppiamento di $G$. Un **fiore** per $M$ è un ciclo dispari $B$ di $G$ con $(\lvert B \rvert - 1)/2$ archi in $M$. La sua base è l'unico vertice di $B$ che questi archi non toccano. Il grafo $G/B$ si ottiene da $G$ contraendo $B$ in un singolo vertice $v_B$, togliendo i lacci e gli archi paralleli, e $M/B$ è $M$ senza gli archi di $B$.
:::

::: lean def:gmat-blossom
:::

Nell'ultimo caso sopra, il ciclo dispari è un fiore con base $b$, e il cammino nell'albero dalla radice a $b$ è il suo stelo. In $G/B$ il vertice $v_B$ prende il posto di $b$, quindi la foresta resta una foresta alternata, e $v_B$ è pari. La @fig:gmat-blossom mostra una ricerca che incontra un fiore.

::: figure fig:gmat-blossom {fig=d3-gmat-blossom width=0.7}
La ricerca dai vertici liberi $r$ e $f$ con $M = \{ub, c_1 c_2, c_3 c_4, hg\}$. L'albero di $r$ ha i vertici dispari $u$, $c_1$ e $c_4$ e i vertici pari $b$, $c_2$ e $c_3$. L'arco $c_2 c_3$ chiude il fiore ombreggiato con base $b$ e stelo $r\,u\,b$.
:::

::: theorem thm:gmat-shrinking (Lemma di riduzione) {lean="none: needs the contraction of a blossom and alternating paths; the proof is long"}
Sia $B$ un fiore per $M$ la cui base $b$ è libera, oppure è unita a un vertice libero da un cammino alternato di lunghezza pari che incontra $B$ solo in $b$. Allora $M$ è un accoppiamento massimo di $G$ se e solo se $M/B$ è un accoppiamento massimo di $G/B$.
:::

::: proof
Se $b$ non è libero, fai lo scambio di $M$ e di $M/B$ lungo lo stelo. Le dimensioni non cambiano, $B$ resta un fiore, e $b$ diventa libero. Quindi sia $b$ libero. Allora $v_B$ è libero per $M/B$, e ogni arco di $M$ in un vertice di $B$ appartiene a $B$.

Supponi che $M/B$ abbia un cammino aumentante $P'$ in $G/B$. Se $P'$ evita $v_B$, è un cammino aumentante per $M$. Altrimenti $v_B$ è un estremo di $P'$, e il primo arco di $P'$ proviene da un arco $cy$ di $G$ con $c \in B$. Uno dei due cammini lungo $B$ da $b$ a $c$ ha un numero pari di archi, e termina in $c$ con un arco di $M$ a meno che $c = b$. Seguito da $cy$ e dal resto di $P'$, è un cammino aumentante per $M$.

Viceversa, supponi che $M$ abbia un cammino aumentante $P$ in $G$. Se $P$ evita $B$, è un cammino aumentante per $M/B$. Altrimenti, $b$ è l'unico vertice libero di $B$, quindi un estremo $x$ di $P$ sta fuori da $B$. Sia $c$ il primo vertice di $B$ su $P$ a partire da $x$. L'arco di $P$ che entra in $c$ proviene da fuori da $B$, quindi non è in $M$. In $G/B$ la parte di $P$ da $x$ a $c$ diventa un cammino da $x$ al vertice libero $v_B$ che termina con un arco fuori da $M/B$. È un cammino aumentante per $M/B$. Ora il teorema di Berge (@thm:berge) dà entrambe le direzioni.
:::

La @fig:gmat-shrink mostra la riduzione e il ritorno a $G$ per il fiore della @fig:gmat-blossom.

::: figure fig:gmat-shrink {fig=d3-gmat-shrink width=1.0}
Primo riquadro: il grafo $G/B$ per il fiore della @fig:gmat-blossom. L'arco $c_1 h$ è diventato $v_B h$, e la ricerca trova il cammino aumentante $r\,u\,v_B\,h\,g\,f$. Secondo riquadro: il cammino riportato in $G$. Entra in $B$ in $c_1$ e percorre la parte di lunghezza pari fino alla base $b$.
:::

## L'algoritmo

L'algoritmo fa crescere una foresta, riduce ogni fiore che incontra, e chiude un turno al primo cammino aumentante.

::: algorithm alg:gmat-blossom (Algoritmo dei fiori di Edmonds)
1. inizia con un accoppiamento $M$, per esempio $M = \emptyset$
2. fai di ogni vertice libero la radice di un albero; le radici sono pari e aspettano in una coda
3. finché la coda non è vuota, prendine un vertice pari $u$; per ogni arco $uv$ con $v$ fuori dal fiore di $u$ e diverso dal compagno di $u$:
4. $\quad$ se $v$ non è nella foresta: rendi $v$ dispari e il suo compagno $w$ pari, e metti $w$ nella coda
5. $\quad$ se $v$ è pari in un altro albero: scambia $M$ lungo il cammino aumentante, riportato in $G$ attraverso i fiori, e passa al passo 2
6. $\quad$ se $v$ è pari nello stesso albero: riduci il fiore che $uv$ chiude; i suoi vertici dispari diventano pari e entrano nella coda
7. restituisci $M$; i vertici dispari formano una barriera
:::

Il programma non costruisce $G/B$. Assegna a ogni vertice una base, la base del più grande fiore che lo contiene. Due vertici stanno nello stesso vertice ridotto esattamente quando hanno la stessa base. Questo è il ciclo di ricerca di `examples/D3/blossom`:

```go file=examples/D3/blossom/blossom.go region=search
for len(s.queue) > 0 {
    u := s.queue[0]
    s.queue = s.queue[1:]
    for _, v := range s.g.Neighbors(u) {
        switch {
        case s.base[u] == s.base[v] || s.mate[u] == v:
            continue
        case s.even[v] && s.root[v] != s.root[u]:
            return u, v
        case s.even[v]:
            s.shrink(u, v)
        case s.root[v] == -1: // v is not in the forest yet, so it is matched
            w := s.mate[v]
            s.parent[v], s.root[v], s.root[w], s.even[w] = u, s.root[u], s.root[u], true
            s.queue = append(s.queue, w)
        }
    }
}
```

La funzione `shrink` trova la base come prima base comune sui cammini da $u$ e $v$ alla radice. Registra i genitori lungo il ciclo, così che `flip` possa in seguito far passare un cammino aumentante attraverso il fiore. Nella @fig:gmat-blossom la coda contiene prima $r$ e $f$. Il vertice $b$ rende $c_1$ e $c_4$ dispari, e poi $c_2$ trova il vertice pari $c_3$ del proprio albero. Dopo la riduzione $c_1$ è pari, e il suo arco verso il vertice pari $h$ dell'albero di $f$ dà il cammino della @fig:gmat-shrink.

::: theorem thm:gmat-blossom-correct (L'algoritmo dei fiori è corretto) {lean="none: a statement about the blossom algorithm, and Mathlib has no model of it"}
L'@alg:gmat-blossom restituisce un accoppiamento massimo $M$. L'insieme $A$ dei vertici dispari della sua ultima foresta è una barriera.
:::

::: proof
Ogni scambio avviene lungo un cammino aumentante di $G$, per la dimostrazione del @thm:gmat-shrinking, quindi $M$ cresce di un arco. Dopo al più $n/2$ turni un turno termina con una coda vuota.

Guarda l'ultima foresta. Ogni vertice pari è stato esaminato dopo essere diventato pari. Quindi ogni arco che esce da un vertice pari $u$ va a un vertice dispari o resta nel fiore di $u$. Altrimenti il secondo dei due esami avrebbe aggiunto un vertice, trovato un cammino aumentante o ridotto un fiore. Quindi ogni fiore ridotto, e ogni vertice pari che non sta in nessun fiore, è una componente di $G - A$. Ha un numero dispari di vertici, poiché un fiore riduce un numero dispari di parti, ciascuna con un numero dispari di vertici.

Nella foresta ridotta, ogni vertice dispari ha un unico figlio, che è pari. Ogni vertice pari tranne una radice ha un genitore dispari. Quindi i vertici pari sono $\lvert A \rvert$ più il numero degli alberi, e c'è un albero per ogni vertice libero. Quindi $\operatorname{odd}(G - A) - \lvert A \rvert \ge n - 2\lvert M \rvert$. Per la @prop:gmat-deficiency-parity vale l'uguaglianza, e il @cor:gmat-barrier-maximum dimostra che $M$ è massimale e $A$ è una barriera.
:::

Un turno esamina ogni arco al più due volte. Una riduzione richiede un tempo proporzionale a $n$ e toglie almeno due vertici dal grafo ridotto, quindi un turno ha al più $n/2$ riduzioni. Un turno richiede un tempo proporzionale a $n^2 + m$, e l'algoritmo un tempo proporzionale a $n^3$. Il test di `examples/D3/blossom` verifica `Max` su 3000 grafi casuali con al più 12 vertici contro una ricerca su tutti gli accoppiamenti, e su 500 grafi bipartiti contro `examples/D1/matching`.

## Gli insiemi di Gallai-Edmonds da una sola ricerca

L'ultima ricerca dà anche gli insiemi del @thm:gmat-gallai-edmonds.

::: algorithm alg:gmat-gallai-edmonds (Insiemi di Gallai-Edmonds da un accoppiamento massimo)
1. fai crescere una volta la foresta dell'@alg:gmat-blossom a partire da un accoppiamento massimo $M$; non troverà nessun cammino aumentante
2. restituisci $D$ = i vertici pari, $A$ = i vertici dispari, e $C$ = i vertici fuori dalla foresta
:::

All'interno di un fiore ogni vertice $c$ ha un cammino alternato di lunghezza pari verso la base, lungo la parte pari del ciclo, e con fiori annidati vale lo stesso per induzione. Quindi ogni vertice pari $v$ ha un cammino alternato di lunghezza pari dalla sua radice. Lo scambio lungo di esso dà un accoppiamento massimo che non copre $v$, quindi $v \in D$.

I vertici dispari formano una barriera $A'$. Per il @cor:gmat-barrier-maximum ogni accoppiamento massimo copre $A'$ e i vertici fuori dalla foresta. Questi vertici sono accoppiati tra loro e non hanno nessun vicino pari, quindi formano le componenti pari di $G - A'$. Quindi $D$ è l'insieme dei vertici pari. Ogni vertice dispari ha un genitore pari, quindi $A'$ è l'insieme dei vicini di $D$ fuori da $D$. Nella @fig:gmat-gallai-edmonds la ricerca da $d_1$, non coperto da un accoppiamento massimo, restituisce gli insiemi della figura. La funzione `GallaiEdmonds` fa questo, e il suo test verifica le quattro parti del @thm:gmat-gallai-edmonds su grafi casuali.

::: check chk:gmat-blossom
1. Nella @fig:gmat-alternating-tree, quali vertici del fiore chiuso da $b_1 b_3$ sono dispari prima della riduzione?
2. Perché un fiore ha un numero dispari di vertici in ogni turno, anche quando contiene altri fiori?
3. Riporta in $G$ il cammino $r\,u\,v_B\,h\,g\,f$ della @fig:gmat-shrink nel caso in cui $h$ sia adiacente a $c_4$ al posto di $c_1$.
:::
