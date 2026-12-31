---
title: Grafi 2-connessi e orecchie
source: content/D3-graph-theory/01-graph-connectivity/03-kcon-ears.md
source_hash: "8d31e691"
translator: agent
reviewed_by: ""
---

Whitney descrisse i grafi 2-connessi in due modi: con cicli che passano per coppie di vertici, e con un ciclo a cui si aggiungono cammini uno alla volta.

## Decomposizioni in orecchie

::: definition def:kcon-ear-decomposition (Decomposizione in orecchie)
Un'[orecchia]{.idx} di un sottografo $H$ di $G$ è un cammino di $G$ che ha per estremi due vertici distinti di $H$, mentre gli altri vertici e gli archi non appartengono a $H$. Una **decomposizione in orecchie** di $G$ è una sequenza $P_0, P_1, \dots, P_k$ in cui $P_0$ è un ciclo, ogni $P_i$ con $i \ge 1$ è un'orecchia di $P_0 \cup \dots \cup P_{i-1}$, e $P_0 \cup \dots \cup P_k = G$.
:::

::: lean def:kcon-ear-decomposition
:::

Un'orecchia può essere un singolo arco tra due vertici di $H$. Un'[orecchia chiusa]{.idx} di $H$ è un ciclo di $G$ che ha esattamente un vertice in $H$ e nessun arco in $H$. Una [decomposizione in orecchie chiuse]{.idx} permette sia orecchie sia orecchie chiuse dopo $P_0$.

Ogni orecchia aggiunge un vertice in meno di quanti archi aggiunge, e il ciclo $P_0$ ha tanti vertici quanti archi. Perciò una decomposizione in orecchie di un grafo con $n$ vertici e $m$ archi ha $m - n + 1$ cammini, contati $P_0$ compreso. Lo stesso conteggio vale per una decomposizione in orecchie chiuse. La @fig:kcon-ears mostra i $15 - 10 + 1 = 6$ cammini di una decomposizione in orecchie del grafo di Petersen.

::: figure fig:kcon-ears {fig=d3-kcon-ears width=0.6}
Una decomposizione in orecchie del grafo di Petersen: il ciclo esterno $P_0 = 0\,1\,2\,3\,4\,0$, poi le orecchie $P_1 = 0\,5\,7\,2$, $P_2 = 1\,6\,8\,3$, $P_3 = 4\,9\,7$, $P_4 = 9\,6$ e $P_5 = 8\,5$, ciascuna nel proprio colore.
:::

## Teorema di Whitney

::: theorem thm:kcon-whitney-two-connected (Teorema di Whitney sui grafi 2-connessi) {lean="none: Mathlib has no vertex connectivity and no ear decompositions; the proof is long"}
Per un grafo $G$ con almeno tre vertici, le condizioni seguenti sono equivalenti:

1. $G$ è 2-connesso;
2. ogni coppia di vertici di $G$ sta su un ciclo comune;
3. $G$ ha una decomposizione in orecchie.
:::

::: proof
(2) implica (1). Supponi che $G - v$ sia disconnesso, con $x$ e $y$ in componenti diverse. Un ciclo per $x$ e $y$ è formato da due cammini da $x$ a $y$ che condividono solo le estremità, e uno di essi evita $v$. Questo contraddice la scelta di $x$ e $y$. Anche $G$ è connesso, quindi $G$ è 2-connesso.

(1) implica (2). Siano $x \ne y$ e procedi per induzione sulla distanza $d(x, y)$. Se $d(x, y) = 1$, allora $G - xy$ è connesso per il @thm:kcon-whitney-inequality, poiché $\kappa'(G) \ge \kappa(G) \ge 2$. Un cammino da $x$ a $y$ in $G - xy$ insieme all'arco $xy$ forma un ciclo. Se $d(x, y) \ge 2$, sia $w$ il vertice che precede $y$ in un cammino minimo da $x$ a $y$. Allora $d(x, w) = d(x, y) - 1$, quindi per induzione esiste un ciclo $C$ per $x$ e $w$, unione di due cammini $P$ e $Q$ da $x$ a $w$. Se $y \in C$ abbiamo finito. Altrimenti, poiché $G - w$ è connesso, ha un cammino $R$ da $x$ a $y$. Sia $z$ l'ultimo vertice di $R$ che sta su $C$; non è $w$, quindi possiamo prenderlo su $P$. Allora $P$ da $x$ a $z$ seguito da $R$ da $z$ a $y$, e $Q$ seguito dall'arco $wy$, sono due cammini da $x$ a $y$ che condividono solo le estremità. Insieme formano un ciclo per $x$ e $y$.

(3) implica (1). Un ciclo è 2-connesso. Sia $H$ 2-connesso e $P$ un'orecchia di $H$ con estremi $a \ne b$; mostriamo che $H \cup P$ è 2-connesso. Se $v$ è un vertice interno di $P$, allora $(H \cup P) - v$ è $H$ con due cammini appesi in $a$ e $b$. Se $v \in H$, allora $H - v$ è connesso, e i vertici interni di $P$ sono appesi ad $a$ o a $b$, uno dei quali non è $v$. Perciò nessun vertice disconnette $H \cup P$, e l'induzione sulle orecchie dà (1).

(1) implica (3). Un grafo 2-connesso ha un ciclo per (2). Tra i sottografi di $G$ con una decomposizione in orecchie, prendine uno più grande possibile, $H$. Ogni arco di $G$ tra due vertici di $H$ sta in $H$, altrimenti sarebbe un'orecchia di lunghezza 1. Supponi $V(H) \ne V(G)$. Poiché $G$ è connesso, ha un arco $uv$ con $u \in H$ e $v \notin H$. Il grafo $G - u$ è connesso, quindi ha un cammino da $v$ a $H - u$; prendine la parte fino al primo vertice $w$ in $H$. Con l'arco $uv$ davanti, questo è un'orecchia di $H$ da $u$ a $w$. Questo contraddice la scelta di $H$. Perciò $V(H) = V(G)$ e allora $H = G$.
:::

La dimostrazione che (1) implica (3) mostra che la decomposizione può partire da un ciclo qualsiasi. Le orecchie chiuse fanno lo stesso lavoro per gli archi, e la dimostrazione è l'@exr:kcon-closed-ears.

::: theorem thm:kcon-closed-ears (Orecchie chiuse) {lean="none: Mathlib has no ear decompositions; the proof is long"}
Un grafo con almeno due vertici è 2-connesso per archi se e solo se ha una decomposizione in orecchie chiuse.
:::

## Orecchie da una visita in profondità

Una visita in profondità fornisce una decomposizione in orecchie in tempo lineare. Dai a ogni arco all'indietro il verso dal suo estremo in alto $v$ a quello in basso $w$. Per ogni arco all'indietro, nell'ordine in cui la visita incontra $v$, l'algoritmo scende a $w$ e risale l'albero finché non raggiunge un vertice marcato. Il cammino percorso è una [catena]{.idx}.

::: algorithm alg:kcon-ears (Orecchie mediante catene)
1. esegui la visita in profondità; siano $v_1, \dots, v_n$ i vertici nell'ordine della visita
2. per $v = v_1, \dots, v_n$, e per ogni arco all'indietro da $v$ verso un qualche $w$:
3. $\quad$ marca $v$ e inizia la catena $v, w$
4. $\quad$ finché l'ultimo vertice $x$ della catena non è marcato: marca $x$ e aggiungi $\mathrm{parent}(x)$ alla catena
5. $\quad$ restituisci la catena
:::

```go file=examples/D3/connectivity/connectivity.go region=ears
visited := make([]bool, n)
for _, v := range order {
    for _, w := range g.Neighbors(v) {
        if pre[w] < pre[v] || parent[w] == v {
            continue // only the back edges from v down to a descendant w
        }
        visited[v] = true
        ear := []int{v, w}
        for x := w; !visited[x]; x = parent[x] { // climb the tree to a visited vertex
            visited[x] = true
            ear = append(ear, parent[x])
        }
        ears = append(ears, ear)
    }
}
```

::: proposition prop:kcon-chains (Le catene formano una decomposizione in orecchie) {lean="none: a statement about the output of the chain algorithm, and Mathlib has no model of it"}
Se $G$ è 2-connesso, le catene dell'@alg:kcon-ears, nell'ordine in cui l'algoritmo le restituisce, formano una decomposizione in orecchie di $G$. La prima catena è un ciclo per la radice, e ogni catena successiva è un'orecchia.
:::

::: proof
Sia $r$ la radice. Poiché $G - r$ è connesso, $r$ ha un solo figlio, e poiché $r$ ha grado almeno 2, un arco all'indietro va da $r$ verso un qualche $w$. La prima catena sale da $w$ attraverso vertici non marcati fino a $r$, quindi è un ciclo. Ogni catena successiva comincia da un vertice marcato e finisce al primo vertice marcato della sua risalita, e i suoi vertici interni sono nuovi. Resta da mostrare che i suoi due estremi sono distinti e che le catene usano ogni arco.

Considera un vertice $x \ne r$. Una catena che parte da $u$ sale da un discendente di $u$ e si ferma a $u$ o più in basso. Perciò solo le catene che partono da un antenato proprio di $x$, da $x$ o da sotto $x$ incontrano i discendenti di $x$. L'arco dell'albero da $x$ al suo genitore non è un ponte, quindi un arco all'indietro va da un antenato proprio di $x$ verso i discendenti di $x$ (Sezione 2). La sua catena viene prima delle catene che partono da $x$ o più in basso, poiché la visita raggiunge prima gli antenati. Quindi la prima catena che incontra i discendenti di $x$ parte da un antenato proprio di $x$, li trova non marcati e risale attraverso $x$ fino al suo genitore. Così ogni vertice viene marcato prima che le sue catene inizino, ogni arco dell'albero appartiene a una catena, e così anche ogni arco all'indietro, che dà inizio a una catena.

Ora sia $C'$ una catena successiva che inizia in $v$ e scende a $w$, e sia $c$ il figlio di $v$ i cui discendenti contengono $w$. Se $v = r$, la prima catena ha marcato $c$. Se $v \ne r$, allora $\mathrm{low}(c) < \mathrm{pre}(v)$ per la @prop:kcon-lowpoint, poiché $v$ non è un vertice di taglio. Perciò un arco all'indietro va da un antenato proprio di $v$ verso i discendenti di $c$, e come sopra una catena che inizia sopra $v$ marca $c$ prima delle catene in $v$. In entrambi i casi la risalita di $C'$ si ferma a $c$ o più in basso, quindi i due estremi di $C'$ sono distinti.
:::

Per il grafo di Petersen la funzione `Ears` restituisce un'altra decomposizione con sei cammini, e il suo test controlla il risultato su 500 grafi 2-connessi casuali. Se $G$ non è 2-connesso, una catena dopo la prima è un ciclo, oppure qualche arco resta fuori dalle catene. J. M. Schmidt ne ha fatto un test di 2-connessione in tempo lineare.

::: check chk:kcon-ears
1. Quante orecchie ha una decomposizione in orecchie di $K_4$? Scrivine una.
2. Perché il grafo formato da due triangoli che condividono un vertice non è 2-connesso? Quale decomposizione in orecchie chiuse ha?
3. Quali vertici interni delle orecchie nella @fig:kcon-ears hanno grado 2 in $P_0 \cup \dots \cup P_3$?
:::
