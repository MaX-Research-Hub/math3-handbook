---
title: Liste e selezionabilità
source: content/D3-graph-theory/07-list-coloring/01-lcol-lists.md
source_hash: "ae7f08da"
translator: agent
reviewed_by: ""
---

Una colorazione come quelle di D1 assegna a ogni vertice uno dei $k$ colori, e tutti i vertici usano gli stessi $k$ colori. In una colorazione con liste ogni vertice ha il proprio insieme di colori permessi. Le liste nascono da problemi di orari e di frequenze: una classe può avere lezione solo in determinate ore, e una stazione radio può usare solo alcuni canali. In questo capitolo i colori sono interi positivi e i grafi sono semplici.

## Colorazioni con liste

::: definition def:lcol-list-assignment (Assegnazione di liste e colorazione con liste)
Sia $G$ un grafo. Un'**assegnazione di liste** $L$ di $G$ dà a ogni vertice $v$ un insieme finito $L(v)$ di colori, la *lista* di $v$. Una **colorazione con liste** da $L$, o *$L$-colorazione*, è una colorazione propria $c$ di $G$ tale che $c(v) \in L(v)$ per ogni vertice $v$. Il grafo $G$ è [$L$-colorabile]{.idx} se ha una $L$-colorazione.
:::

::: lean def:lcol-list-assignment
:::

Se tutte le liste sono $\{1, \dots, k\}$, una $L$-colorazione è una colorazione propria con $k$ colori. Se le liste sono diverse, trovare una colorazione da esse può essere più difficile, perché due vertici adiacenti potrebbero dover condividere i loro pochi colori. Ci chiediamo quale dimensione delle liste sia sempre sufficiente, qualunque siano le liste.

::: definition def:lcol-choosable (Grafo selezionabile)
Sia $k \ge 1$. Un grafo $G$ è **$k$-selezionabile** se $G$ è $L$-colorabile per ogni assegnazione di liste $L$ con $|L(v)| \ge k$ per tutti i vertici $v$.
:::

::: lean def:lcol-choosable
:::

Basta verificare liste di dimensione esattamente $k$. Una lista più lunga contiene una lista di dimensione $k$, e una colorazione con le liste più corte è una colorazione con quelle più lunghe. Un grafo $k$-selezionabile è anche $(k+1)$-selezionabile, per lo stesso motivo.

::: definition def:lcol-choice-number (Numero di scelta)
Il **numero di scelta** $\operatorname{ch}(G)$ di un grafo $G$ è il più piccolo $k$ per cui $G$ è $k$-selezionabile.
:::

::: lean def:lcol-choice-number
:::

Alcuni libri chiamano $\operatorname{ch}(G)$ numero cromatico con liste e scrivono $\chi_\ell(G)$. Il numero di scelta esiste, per la stima dall'alto del risultato seguente. Ricorda dal Capitolo 5 che il numero di colorazione $\operatorname{col}(G)$ è il più piccolo $k$ per cui i vertici hanno un ordine in cui ogni vertice ha meno di $k$ vicini prima di sé.

::: proposition prop:lcol-choice-bounds (Stime per il numero di scelta)
Ogni grafo $G$ soddisfa
$$ \chi(G) \le \operatorname{ch}(G) \le \operatorname{col}(G) \le \Delta(G) + 1 . $$
:::

::: proof
Sia $k = \operatorname{ch}(G)$. Le liste $L(v) = \{1, \dots, k\}$ hanno dimensione $k$, quindi $G$ ha una $L$-colorazione. Questa è una colorazione propria con $k$ colori, e $\chi(G) \le k$.

Sia $k = \operatorname{col}(G)$ e prendi un ordine dei vertici in cui ogni vertice ha meno di $k$ vicini prima di sé. Sia $L$ un'assegnazione di liste di dimensione $k$. Colora i vertici in questo ordine, assegnando a ogni vertice un colore della sua lista che nessun vicino precedente ha. I vicini precedenti usano al più $k - 1$ colori, quindi un colore così esiste. Il risultato è una $L$-colorazione. Infine, $\operatorname{col}(G) \le \Delta(G) + 1$ vale per ogni ordine.
:::

::: lean prop:lcol-choice-bounds
:::

La stima dall'alto è la colorazione golosa, come nel @thm:greedy-bound, con le liste al posto dei colori $1, \dots, k$. Il metodo goloso non tiene conto di quali colori contengano le liste. Quindi ogni albero è 2-selezionabile, poiché il suo numero di colorazione è 2, e ogni grafo planare è 6-selezionabile, poiché ogni sottografo di un grafo planare ha un vertice di grado al più 5.

Per un grafo completo le due stime coincidono: $\chi(K_n) = n = \operatorname{col}(K_n)$, quindi $\operatorname{ch}(K_n) = n$. Per un ciclo dispari, $\chi = 3 = \operatorname{col}$. Per i grafi bipartiti le due stime sono lontane, e il numero di scelta sta nel mezzo.

## Liste che mettono in crisi un grafo bipartito

Nella @fig:lcol-opening ci sono liste di dimensione 2 su $K_{3,3}$. Ogni lato ha le tre liste $\{1, 2\}$, $\{1, 3\}$ e $\{2, 3\}$, cioè i tre sottoinsiemi a 2 elementi di $\{1, 2, 3\}$.

::: example ex:lcol-k33 ($K_{3,3}$ non è 2-selezionabile)
Supponi che $c$ sia una $L$-colorazione per queste liste. Sia $A$ l'insieme dei colori che $c$ usa sul lato superiore. Se $A$ contiene un solo colore, diciamo $1$, allora il vertice con lista $\{2, 3\}$ non ha alcun colore in $A$, il che è impossibile. Quindi $|A| \ge 2$, e $A$ contiene una delle tre liste. Il vertice del lato inferiore con questa lista è adiacente a tutti i vertici del lato superiore, quindi entrambi i suoi colori sono già usati dai vicini. Questa è una contraddizione. La @fig:lcol-k33 mostra due degli otto casi.
:::

::: figure fig:lcol-k33 {fig=d3-lcol-k33 width=0.8}
Due tentativi di colorare $K_{3,3}$ con le liste della @fig:lcol-opening. In ogni lista il numero in grassetto è il colore scelto. In ogni tentativo il lato superiore usa due colori, e il vertice del lato inferiore la cui lista è proprio questi due colori resta senza colore.
:::

Quindi $\operatorname{ch}(K_{3,3}) \ge 3$, benché $\chi(K_{3,3}) = 2$. Infatti $\operatorname{ch}(K_{3,3}) = 3$ (@exr:lcol-k33). La stessa idea funziona con liste più grandi.

::: theorem thm:lcol-bipartite-not-choosable (Grafi bipartiti con numero di scelta grande)
Siano $k \ge 2$ e $m = \binom{2k-1}{k}$. Allora il grafo bipartito completo $K_{m,m}$ non è $k$-selezionabile.
:::

::: proof
Sia $S = \{1, \dots, 2k - 1\}$. L'insieme $S$ ha esattamente $m$ sottoinsiemi di dimensione $k$. Assegna questi $m$ sottoinsiemi come liste agli $m$ vertici del lato $X$, un sottoinsieme a ogni vertice, e fai lo stesso per il lato $Y$. Supponi che $c$ sia una $L$-colorazione. Sia $A$ l'insieme dei colori che $c$ usa su $X$, e $B$ quello dei colori su $Y$.

Supponi che $|A| \le k - 1$. Allora $S \setminus A$ ha almeno $k$ elementi, quindi contiene un sottoinsieme di dimensione $k$. Questo sottoinsieme è la lista di qualche vertice $x \in X$, e allora $c(x) \notin A$, il che è impossibile. Quindi $|A| \ge k$, e nello stesso modo $|B| \ge k$. Ogni vertice di $X$ è adiacente a ogni vertice di $Y$, quindi $A$ e $B$ sono sottoinsiemi disgiunti di $S$. Allora $|S| \ge |A| + |B| \ge 2k$, il che contraddice $|S| = 2k - 1$.
:::

::: lean thm:lcol-bipartite-not-choosable
:::

Per $k = 2$ il teorema dà $m = 3$, e le liste sono quelle della @fig:lcol-opening. I grafi $K_{m,m}$ hanno tutti numero cromatico 2. Quindi la differenza $\operatorname{ch}(G) - \chi(G)$ può essere grande quanto si vuole, anche per i grafi bipartiti.

La dimensione $m$ cresce rapidamente con $k$. D4 Metodo probabilistico mostra con colorazioni casuali che $\operatorname{ch}(K_{n,n})$ cresce come $\log_2 n$, quindi liste di dimensione circa $\log_2 n$ sono sempre sufficienti per $K_{n,n}$ [@erdos1979]. Questa crescita è lenta, ma non è limitata.

## Ricerca di liste cattive

Per un grafo piccolo un programma può verificare la $k$-selezionabilità. Basta verificare liste di dimensione $k$ formate dai colori $1, \dots, kn$, poiché $n$ liste di dimensione $k$ contengono in tutto al più $kn$ colori, e i colori possono essere rinominati. Per ogni scelta di liste il programma cerca una $L$-colorazione con una ricerca a ritroso. In `examples/D3/listcolor` la funzione `BadLists` restituisce liste che non ammettono alcuna colorazione, oppure `nil`, e `ListColor` esegue la ricerca. Per grafi più grandi il programma usa una tavolozza di $p < kn$ colori. Un controllo così può trovare liste cattive, ma non può dimostrare che non ne esistano.

::: pitfall pit:lcol-same-lists (Liste tutte uguali)
Per dimostrare che un grafo non è $k$-selezionabile, le liste devono essere diverse. Con liste uguali di dimensione $k$, una $L$-colorazione è una colorazione con $k$ colori. Per un grafo bipartito bastano sempre due colori uguali per tutti, e le liste della @fig:lcol-opening funzionano solo perché sono diverse.
:::

::: check chk:lcol-lists
1. Dimostra che $\operatorname{ch}(K_n) = n$ e $\operatorname{ch}(C_{2m+1}) = 3$.
2. Dimostra che un grafo è 1-selezionabile se e solo se non ha archi.
3. Un grafo $G$ ha un vertice $v$ di grado minore di $k$. Dimostra che $G$ è $k$-selezionabile se e solo se lo è $G - v$.
:::
