---
title: Visita in profondità e ponti
source: content/D1-discrete-mathematics/10-connectivity/04-depth-first-search.md
source_hash: "85b2c14e"
translator: agent
reviewed_by: ""
---

Una persona in un labirinto con un gomitolo di filo usa una strategia diversa dall'onda della sezione precedente. Cammina avanti finché trova un corridoio che non ha ancora usato e, quando è bloccata, segue il filo fino all'ultimo posto con un nuovo corridoio. Questa è la **visita in profondità**. Trova gli stessi vertici della visita in ampiezza, ma il suo albero ha una proprietà che l'altro albero non ha, e questa proprietà individua gli archi deboli di un grafo.

## La ricerca

La visita in profondità si scrive in modo più conciso come funzione che chiama sé stessa.

::: algorithm alg:dfs (Visita in profondità da s)
1. chiama $\mathrm{visit}(s)$, dove $\mathrm{visit}(u)$ fa così:
2. $\quad$ segna $u$ come visto
3. $\quad$ per ogni vicino $v$ di $u$ che non è visto:
4. $\quad\quad$ poni $\mathrm{parent}(v) = u$ e chiama $\mathrm{visit}(v)$
:::

::: lean alg:dfs
:::

```go file=examples/D1/dfs/dfs.go region=dfs
var visit func(u int)
visit = func(u int) {
    seen[u] = true
    order = append(order, u)
    for _, v := range g.Neighbors(u) {
        if !seen[v] {
            parent[v] = u // the edge uv goes into the tree
            visit(v)      // go deeper before the next neighbour of u
        }
    }
}
visit(s)
```

La chiamata $\mathrm{visit}(v)$ termina solo quando ogni vertice raggiungibile attraverso vertici non ancora visti è stato segnato. Poi la ripetizione in $u$ continua con il vicino successivo. La ricerca segna ogni vertice una volta e legge ogni lista di adiacenza una volta, quindi il suo tempo è proporzionale a $n + m$, come per la visita in ampiezza. Trova esattamente i vertici raggiungibili da $s$, e quindi trova anche le componenti.

Gli archi dell'albero $v\,\mathrm{parent}(v)$ formano l'[albero in profondità]{.idx}. Lo disegniamo con $s$ in alto e ogni vertice sotto il suo genitore, come nella @fig:dfs-tree. Un vertice $a$ è un [antenato]{.idx} di $v$ quando $a$ si trova sul cammino che sale da $v$ a $s$ attraverso i genitori. I vertici che $\mathrm{visit}(a)$ segna sono $a$ e i vertici sotto di esso, suoi [discendenti]{.idx}.

::: figure fig:dfs-tree {fig=d1-dfs-tree width=0.5}
Visita in profondità da $s$, con i vicini di ogni vertice presi in ordine crescente. I numeri indicano l'ordine in cui la ricerca segna i vertici. Gli archi dell'albero sono in colore. Ogni arco tratteggiato unisce un vertice a un antenato.
:::

::: proposition prop:conn-dfs-ancestor (Nessun arco trasversale)
Sia $T$ l'albero di una visita in profondità di un grafo connesso $G$. Per ogni arco $uv$ di $G$, uno tra $u$ e $v$ è un antenato dell'altro.
:::

::: proof
Supponi che la ricerca segni $u$ prima di $v$. Quando $\mathrm{visit}(u)$ inizia, $v$ non è visto. La chiamata $\mathrm{visit}(u)$ esamina il vicino $v$ prima di terminare. A quel momento o $v$ è già visto, ed è stato segnato durante $\mathrm{visit}(u)$, oppure non lo è, e allora $\mathrm{visit}(u)$ chiama $\mathrm{visit}(v)$. In entrambi i casi $v$ viene segnato durante $\mathrm{visit}(u)$, quindi $v$ è un discendente di $u$.
:::

::: lean prop:conn-dfs-ancestor
:::

La visita in ampiezza ha la proprietà opposta: i suoi archi fuori dall'albero uniscono vertici nello stesso livello o in due livelli adiacenti, e mai un vertice a un antenato due o più livelli sopra.

## Ponti

Alcuni archi tengono insieme un grafo più di altri. Nella @fig:components, togliere un arco del cammino al centro spezza la componente in due, ma togliere un arco del ciclo no.

::: definition def:bridge (Ponte)
Un arco $e$ di un grafo $G$ è un **ponte** quando $G - e$ ha più componenti di $G$.
:::

::: lean def:bridge
:::

Per la dimostrazione della @prop:conn-edges-components, togliere un arco aumenta il numero di componenti al più di 1. Quindi un ponte $uv$ spezza una componente in esattamente due, una con $u$ e una con $v$.

::: proposition prop:conn-bridge-cycle (Ponti e cicli)
Un arco $e = uv$ è un ponte se e solo se nessun ciclo di $G$ contiene $e$.
:::

::: proof
Supponi che un ciclo contenga $e$. Il resto del ciclo è un cammino da $u$ a $v$ in $G - e$. Ogni passeggiata di $G$ che usa $e$ può seguire invece questo cammino, quindi la relazione di raggiungibilità di $G - e$ è quella di $G$, ed $e$ non è un ponte.

Supponi che $e$ non sia un ponte. Allora $u$ e $v$ si trovano in una stessa componente di $G - e$, poiché vi si trovano in $G$ e le componenti di $G$ restano intatte. Quindi $G - e$ ha un cammino $(v, \dots, u)$ da $v$ a $u$. Insieme all'arco $uv$ forma un ciclo: i suoi vertici sono distinti e la sua lunghezza è almeno 3, poiché il cammino non usa $e$ e quindi ha lunghezza almeno 2.
:::

::: lean prop:conn-bridge-cycle
:::

Un grafo i cui gradi sono tutti pari non ha ponti: lo dimostri nell'@exr:conn-bridge-even contando i gradi dispari nei due pezzi. Una rete stradale senza ponti, in questo senso, sopravvive alla chiusura di qualsiasi singola strada.

## Trovare i ponti con una sola visita

Si potrebbe testare ogni arco con una ricerca su $G - e$ per trovare tutti i ponti, in tempo proporzionale a $m(n + m)$. Una sola visita in profondità basta, per un'idea di Tarjan [@tarjan1972]. Per la @prop:conn-dfs-ancestor, ogni arco che non è nell'albero va da un vertice verso un antenato, e chiude un ciclo con il cammino dell'albero tra i due. Un [arco all'indietro]{.idx} di questo tipo, da sotto $v$ a sopra $v$, mette l'arco dell'albero da $v$ al suo genitore su un ciclo. Viceversa, supponi che nessun arco all'indietro salga dai discendenti di $v$ a un vertice sopra $v$. Allora l'unico arco dai discendenti di $v$ al resto del grafo è l'arco dell'albero verso il genitore di $v$, ed è un ponte.

Quindi la ricerca numera i vertici nell'ordine in cui li segna. Per ogni $v$ calcola $\mathrm{low}(v)$, il numero più piccolo raggiunto dai discendenti di $v$ con un arco all'indietro, o il numero di $v$ stesso se questo è più piccolo. L'arco dell'albero da $u$ verso $v$ è un ponte esattamente quando $\mathrm{low}(v)$ è maggiore del numero di $u$. La funzione `Bridges` di `examples/D1/dfs` calcola $\mathrm{low}(v)$ alla fine di $\mathrm{visit}(v)$, dai valori dei figli di $v$ e dagli archi all'indietro in $v$. Nella @fig:dfs-tree, gli archi dell'albero dal vertice con numero 3 verso 4 e dal 2 verso 8 sono i ponti.

::: pitfall pit:conn-dfs-deep (Troppe chiamate annidate)
La ricerca ricorsiva chiama $\mathrm{visit}$ dentro $\mathrm{visit}$, una volta per ogni vertice del cammino più lungo dalla radice nell'albero. Su un cammino con un milione di vertici questo fa un milione di chiamate. Go ingrandisce la sua pila quando serve, ma molti linguaggi si fermano con un errore. Una ricerca che mantiene la propria pila evita il problema.
:::

::: check chk:conn-dfs
1. Esegui la visita in profondità su $C_5$ a partire da un vertice. Quale arco non è nell'albero, e quali vertici unisce?
2. Quali archi di $P_n$ sono ponti? Quali archi di $C_n$?
3. In un grafo con $n$ vertici, $m$ archi e $c$ componenti, quanti archi hanno in totale gli alberi in profondità di tutte le componenti?
:::
