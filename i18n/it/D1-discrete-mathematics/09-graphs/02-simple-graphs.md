---
title: Grafi semplici
source: content/D1-discrete-mathematics/09-graphs/02-simple-graphs.md
source_hash: "5e2b12cc"
translator: agent
reviewed_by: ""
---

Questa sezione dà la definizione di grafo che il resto del volume utilizza, e le parole che vanno con essa. La parola più importante è il grado di un vertice: il numero di archi incidenti in esso.

## Vertici e archi

::: definition def:simple-graph (Grafo semplice)
Un **grafo semplice** $G = (V, E)$ è un insieme finito $V$ insieme con un insieme $E$ di sottoinsiemi di $V$ con 2 elementi. Gli elementi di $V$ sono i **vertici** di $G$, e gli elementi di $E$ sono gli **archi** di $G$. Scrivi $V(G)$ ed $E(G)$ per i due insiemi quando sono in gioco più grafi.
:::

::: lean def:simple-graph
:::

Un arco $\{u, v\}$ è un insieme di due vertici distinti, quindi un grafo semplice non ha lacci. È un elemento dell'insieme $E$, quindi nessun arco compare due volte. D'ora in poi, **grafo** significa grafo semplice, e i multigrafi tornano solo dove una sezione lo dice. Di solito scriviamo $n = \lvert V \rvert$ e $m = \lvert E \rvert$, e scriviamo l'arco $\{u, v\}$ come $uv$ per brevità. Allora $uv$ e $vu$ sono lo stesso arco.

::: definition def:graph-adjacent (Adiacenti, vicini)
Sia $G = (V, E)$ un grafo. Due vertici $u$ e $v$ sono **adiacenti** quando $uv \in E$. Allora $u$ è un [vicino]{.idx} di $v$, l'arco $uv$ [unisce]{.idx} $u$ e $v$, e $u$ e $v$ sono gli [estremi]{.idx} dell'arco. L'**intorno** di $v$ è l'insieme $N(v) = \{u \in V : uv \in E\}$ dei suoi vicini.
:::

::: lean def:graph-adjacent
:::

Un grafo è la stessa cosa di una relazione con due proprietà. Sia $R$ una [[relation|relazione]] su $V$ con $u \mathrel{R} v$ esattamente quando $uv \in E$. Allora $R$ è [[symmetric-relation|simmetrica]], poiché $uv = vu$, e nessun vertice è in relazione con sé stesso, poiché non ci sono lacci. Viceversa, una relazione simmetrica su un insieme finito $V$ in cui nessun elemento è in relazione con sé stesso dà un grafo: prendi come archi gli insiemi $\{u, v\}$ con $u \mathrel{R} v$. Quindi i due punti di vista trasportano la stessa informazione. Il punto di vista per insiemi è migliore per contare gli archi, e quello per relazioni è migliore per le dimostrazioni sull'adiacenza.

::: example ex:graph-small (Un grafo con cinque vertici)
Sia $V = \{1, 2, 3, 4, 5\}$ ed $E = \{12, 13, 23, 34, 45\}$. Questo è il grafo nel primo riquadro della @fig:adjacency nell'ultima sezione di questo capitolo: un triangolo $1, 2, 3$ con una coda $3, 4, 5$. Qui $N(3) = \{1, 2, 4\}$ e $N(5) = \{4\}$. I vertici 1 e 4 non sono adiacenti, e hanno il vicino 3 in comune.
:::

Un grafo con $n$ vertici ha al massimo $\binom{n}{2} = n(n-1)/2$ archi, poiché ogni arco è un 2-sottoinsieme di $V$ e ce ne sono $\binom{n}{2}$. Il grafo che li ha tutti è il grafo completo della @sec:special-graphs.

## Grado

::: definition def:degree (Grado)
Il **grado** di un vertice $v$ in un grafo $G$ è il numero dei suoi vicini, $\deg(v) = \lvert N(v) \rvert$. È anche il numero degli archi che contengono $v$. Quando dobbiamo indicare il grafo, scriviamo $\deg_G(v)$.
:::

::: lean def:degree
:::

Un vertice di grado 0 è [isolato]{.idx}. Il grado minimo di $G$ è $\delta(G)$ e quello massimo è $\Delta(G)$. La **sequenza dei gradi** di $G$ è la lista dei gradi dei suoi vertici, scritta in ordine decrescente. Per il grafo dell'@ex:graph-small i gradi di $1, 2, 3, 4, 5$ sono $2, 2, 3, 2, 1$, quindi la sua sequenza dei gradi è $(3, 2, 2, 2, 1)$, con $\delta(G) = 1$ e $\Delta(G) = 3$.

::: definition def:graph-regular (Grafo regolare)
Un grafo è **regolare** di grado $k$, o $k$-regolare, quando ognuno dei suoi vertici ha grado $k$.
:::

::: lean def:graph-regular
:::

Un grafo 0-regolare non ha archi. Un grafo 1-regolare è un insieme di archi senza estremi comuni, come le coppie di ballerini su una pista da ballo. Un grafo 2-regolare è un'unione di cicli, come dimostra il Capitolo 10. Un grafo 3-regolare è anche detto [cubico]{.idx}, dal cubo, i cui spigoli e vertici formano un grafo 3-regolare con 8 vertici.

Il grado è un numero che ogni vertice può conoscere da sé: una persona a una festa sa quante mani ha stretto. Molte domande sui grafi sono domande sui gradi. Nove persone possono ciascuna stringere 3 mani? Due persone a una festa devono necessariamente aver stretto lo stesso numero di mani? La sezione seguente risponde alla prima domanda per tutti i grafi in una volta, e l'@exr:graph-same-degree risponde alla seconda.

::: pitfall pit:graph-n-and-m (Le lettere n e m)
In questo volume $n$ è il numero dei vertici e $m$ il numero degli archi, salvo indicazioni contrarie nel testo. Alcuni libri usano $p$ e $q$, oppure $\lvert G \rvert$ e $\lVert G \rVert$. Un grafo con $n$ vertici ha $m \le n(n-1)/2$; una stima come $m \le n$ vale per alcune famiglie di grafi, come gli alberi, e non vale per altre.
:::

::: check chk:graph-simple
1. Elenca gli intorni dei cinque vertici dell'@ex:graph-small, e verifica che $\lvert N(v) \rvert$ dà i gradi $2, 2, 3, 2, 1$.
2. Un grafo ha insieme dei vertici $\{a, b, c, d\}$ e ogni coppia tranne $ad$ come arco. Trova la sua sequenza dei gradi, $\delta(G)$ e $\Delta(G)$.
3. La relazione «è un vicino di» è una relazione di equivalenza? Quale delle tre proprietà possiede?
:::
