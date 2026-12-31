---
title: Distanza e visita in ampiezza
source: content/D1-discrete-mathematics/10-connectivity/03-breadth-first-search.md
source_hash: "8f796caf"
translator: agent
reviewed_by: ""
---

Quanti cambi di treno servono, come minimo, per andare da una città a un'altra? In un grafo la domanda riguarda il minor numero di passi di una passeggiata. Questa sezione definisce la distanza tra due vertici e dà l'algoritmo che calcola tutte le distanze da un vertice.

## Distanza

::: definition def:graph-distance (Distanza)
Siano $u$ e $v$ due vertici di un grafo $G$. La **distanza** $d(u, v)$ è la lunghezza minima di una passeggiata da $u$ a $v$. Se $v$ non è raggiungibile da $u$, poni $d(u, v) = \infty$.
:::

::: lean def:graph-distance
:::

Una passeggiata minima è un cammino, per la @prop:walk-contains-path, quindi $d(u, v)$ è anche la lunghezza minima di un cammino da $u$ a $v$. La distanza ha le proprietà della distanza in geometria: $d(u, v) = 0$ esattamente quando $u = v$, $d(u, v) = d(v, u)$ e
$$ d(u, w) \le d(u, v) + d(v, w) , $$ {#eq:conn-triangle}
dato che una passeggiata minima da $u$ a $v$ seguita da una passeggiata minima da $v$ a $w$ è una passeggiata da $u$ a $w$. Il [diametro]{.idx} di un grafo connesso è la distanza massima tra due suoi vertici. In $C_n$ vale $\lfloor n/2 \rfloor$, e nell'ipercubo $Q_d$ vale $d$, poiché la distanza tra due parole è il numero di posizioni in cui differiscono.

## La visita

Fissa un vertice iniziale $s$. I vertici a distanza 1 sono i vicini di $s$. I vertici a distanza 2 sono i vicini di questi che non sono stati visti prima, e così via. La ricerca che segue questa idea è la **visita in ampiezza**. Conserva in una [coda]{.idx} i vertici trovati ma non ancora esplorati. I nuovi elementi vanno in fondo alla coda, e l'elemento successivo da elaborare si prende in testa.

::: algorithm alg:bfs (Visita in ampiezza da s)
1. poni $\mathrm{dist}(s) = 0$ e $\mathrm{dist}(v) = -1$ per ogni altro vertice $v$; metti $s$ nella coda
2. finché la coda non è vuota:
3. $\quad$ prendi il vertice $u$ in testa alla coda
4. $\quad$ per ogni vicino $v$ di $u$ con $\mathrm{dist}(v) = -1$:
5. $\quad\quad$ poni $\mathrm{dist}(v) = \mathrm{dist}(u) + 1$ e $\mathrm{parent}(v) = u$, e metti $v$ in fondo alla coda
:::

::: lean alg:bfs
:::

Il valore $-1$ contrassegna un vertice che la ricerca non ha ancora trovato. La funzione `Search` di `examples/D1/bfs` esegue questi passi sul tipo grafo del Capitolo 9:

```go file=examples/D1/bfs/bfs.go region=bfs
dist[s] = 0
queue := []int{s}
for len(queue) > 0 {
    u := queue[0] // take the vertex at the front of the queue
    queue = queue[1:]
    for _, v := range g.Neighbors(u) {
        if dist[v] == -1 { // v is new: it goes into the next layer
            dist[v] = dist[u] + 1
            parent[v] = u
            queue = append(queue, v)
        }
    }
}
```

Ogni vertice entra nella coda al massimo una volta, poiché quando entra il suo contrassegno smette di essere $-1$. Quando $u$ esce dalla coda, la ricerca esamina i suoi $\deg(u)$ vicini. Quindi il tempo è proporzionale a $n + \sum_u \deg(u) = n + 2m$ per il @thm:handshake: la ricerca legge ogni lista di adiacenza una volta. Gli archi da ogni vertice $v \ne s$ al suo genitore formano l'[albero di ricerca]{.idx}, disegnato in colore nella @fig:bfs-layers.

::: figure fig:bfs-layers {fig=d1-bfs-layers width=0.85}
Visita in ampiezza da $s$. Ogni vertice si trova nella colonna della sua distanza da $s$, scritta sotto. Gli archi colorati uniscono ogni vertice al suo genitore; gli archi grigi sono gli altri archi del grafo. Nessun arco salta una colonna.
:::

## Perché la ricerca è corretta

La ricerca trova i vertici nell'ordine delle loro distanze da $s$. La dimostrazione segue questa idea.

::: theorem thm:bfs-distance (La visita in ampiezza trova le distanze)
Quando l'@alg:bfs si ferma, $\mathrm{dist}(v) = d(s, v)$ per ogni vertice $v$ raggiungibile da $s$, e $\mathrm{dist}(v) = -1$ per gli altri vertici. Per ogni $v \ne s$ con $\mathrm{dist}(v) \ge 0$, la passeggiata che risale i genitori, $(v, \mathrm{parent}(v), \mathrm{parent}(\mathrm{parent}(v)), \dots, s)$, è un cammino minimo da $v$ a $s$.
:::

::: proof
Innanzitutto, $\mathrm{dist}(v) \ge d(s, v)$ per ogni vertice trovato $v$. Infatti i genitori danno una passeggiata da $v$ a $s$ di lunghezza $\mathrm{dist}(v)$, poiché ogni vertice è adiacente al suo genitore e il suo valore è uno in più del valore del genitore.

In secondo luogo, i valori nella coda non decrescono mai e a ogni istante assumono al massimo due valori contigui $t$ e $t + 1$. Questo vale all'inizio, quando la coda contiene solo $s$. Un passo prende in testa un vertice $u$ con il valore minimo $t$ e mette in fondo alla coda dei vertici con valore $t + 1$. Quindi le due proprietà restano vere. Ne segue che i vertici escono dalla coda in un ordine in cui $\mathrm{dist}$ non decresce.

In terzo luogo, $\mathrm{dist}(v) \le d(s, v)$. Supponi il contrario e, tra i vertici raggiungibili per cui questo non vale, scegli $v$ con $d(s, v) = k$ minimo. Allora $v \ne s$, quindi $k \ge 1$. Sia $u$ il vertice che precede $v$ in un cammino minimo da $s$ a $v$. Allora $d(s, u) = k - 1$, quindi $\mathrm{dist}(u) = k - 1$ per la scelta di $v$, e $u$ esce dalla coda a un certo momento. A quel momento, o $v$ è già stato trovato, oppure $u$ lo trova. Se lo trova $u$, allora $\mathrm{dist}(v) = k$. Se $v$ era già stato trovato prima, lo ha trovato un vertice $w$ uscito dalla coda prima di $u$, quindi $\mathrm{dist}(v) = \mathrm{dist}(w) + 1 \le \mathrm{dist}(u) + 1 = k$. In entrambi i casi $\mathrm{dist}(v) \le k$, una contraddizione. In particolare ogni vertice raggiungibile viene trovato.

Un vertice non raggiungibile non viene mai trovato, poiché la ricerca si muove solo lungo gli archi. Quindi $\mathrm{dist}(v) = d(s, v)$ per i vertici raggiungibili, e la passeggiata lungo i genitori ha lunghezza $d(s, v)$, quindi è una passeggiata minima e quindi un cammino.
:::

::: lean thm:bfs-distance
:::

Il teorema si vede nella figura: nella @fig:bfs-layers nessun arco unisce due colonne non contigue. Un arco $uv$ dà $d(s, v) \le d(s, u) + 1$ per l'@eq:conn-triangle, e lo stesso vale scambiando $u$ e $v$, quindi le due distanze differiscono al più di 1.

## Che cosa dà la visita

La funzione `Path` di `examples/D1/bfs` restituisce la passeggiata lungo i genitori nell'ordine da $s$ a $t$, un cammino minimo. La funzione `Components` esegue la ricerca da ogni vertice che nessuna ricerca precedente ha trovato e assegna a ogni vertice il numero della sua componente connessa. Il suo tempo è di nuovo proporzionale a $n + m$, poiché ogni vertice è trovato da una sola ricerca.

::: example ex:conn-bfs-run (Una ricerca a mano)
Prendi il ciclo $C_6$ con i vertici $0, \dots, 5$ in ordine, e aggiungi l'arco $14$. Parti da $s = 0$, con i vicini in ordine crescente. La coda è $(0)$, poi $(1, 5)$, poi $(5, 2, 4)$ dopo che 1 ha trovato 2 e 4, poi $(2, 4)$, poiché 5 non trova nulla di nuovo, poi $(4, 3)$ e $(3)$. Le distanze sono $0, 1, 2, 3, 2, 1$ per i vertici $0, \dots, 5$, e il cammino verso 3 lungo i genitori è $(0, 1, 2, 3)$.
:::

::: pitfall pit:conn-mark-early (Contrassegna un vertice quando entra nella coda)
La ricerca pone $\mathrm{dist}(v)$ quando $v$ entra nella coda, non quando ne esce. Se aspetta, un vertice con due vicini nello stesso livello entra nella coda due volte e, in un grafo denso, la coda può crescere fino all'ordine di $m$ elementi.
:::

::: check chk:conn-bfs
1. Trova le distanze da un vertice del grafo di Petersen a tutti gli altri. Qual è il diametro del grafo di Petersen?
2. Nell'@ex:conn-bfs-run, che cosa cambia se la ricerca prende i vicini in ordine decrescente?
3. Perché una ricerca che usa una pila, dove l'elemento successivo si prende in fondo, non trova le distanze?
:::
