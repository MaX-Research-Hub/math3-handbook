---
title: Colorazioni degli archi e grafi delle linee
source: content/D3-graph-theory/06-edge-coloring/01-ecol-line-graphs.md
source_hash: "922973b6"
translator: agent
reviewed_by: ""
---

In D1 una colorazione propria degli archi di $G$ con $k$ colori è definita come una funzione dagli archi a $\{1, \dots, k\}$ in cui due archi con un estremo comune ricevono colori diversi (@def:edge-coloring). Ogni classe di colore è un accoppiamento. L'indice cromatico $\chi'(G)$ è il più piccolo $k$ per cui esiste una tale colorazione. In questo capitolo i grafi sono semplici, tranne nella @sec:ecol-multigraphs, che ammette archi multipli.

## Il grafo delle linee

Una colorazione propria degli archi di $G$ è una colorazione propria dei vertici di un altro grafo.

::: definition def:ecol-line-graph (Grafo delle linee)
Sia $G$ un grafo con almeno un arco. Il **grafo delle linee** $L(G)$ è il grafo i cui vertici sono gli archi di $G$, in cui due vertici sono adiacenti quando i due archi corrispondenti hanno un estremo comune.
:::

::: lean def:ecol-line-graph
:::

La @fig:ecol-line-graph mostra il *grafo toro* e il suo grafo delle linee. Il grafo toro ha un triangolo, e anche il suo grafo delle linee ne ha uno. Ogni vertice $v$ di $G$ dà una clique in $L(G)$, formata dagli $d(v)$ archi incidenti in $v$. Un arco $uv$ di $G$ ha $d(u) + d(v) - 2$ vicini in $L(G)$, poiché ogni altro arco incidente in $u$ o in $v$ condivide un estremo con esso, e nessun arco condivide entrambi gli estremi con esso.

::: figure fig:ecol-line-graph {fig=d3-ecol-line-graph width=0.8}
Il grafo toro $G$ e il suo grafo delle linee $L(G)$. I vertici di $L(G)$ portano i colori degli archi di $G$, e la colorazione di $L(G)$ è propria perché lo è quella degli archi di $G$.
:::

::: theorem thm:ecol-line-chromatic (Le colorazioni proprie degli archi sono colorazioni proprie del grafo delle linee)
Sia $G$ un grafo con almeno un arco. Una funzione sugli archi di $G$ è una colorazione propria degli archi di $G$ se e solo se è una colorazione propria dei vertici di $L(G)$. Quindi $\chi'(G) = \chi(L(G))$.
:::

::: proof
Entrambe le condizioni dicono che due archi con un estremo comune ricevono colori diversi.
:::

::: lean thm:ecol-line-chromatic
:::

Quindi i risultati di D1 e del Capitolo 5 sulle colorazioni proprie dei vertici si applicano ai grafi delle linee. Il primo è la stima golosa.

::: proposition prop:ecol-greedy-bound (La stima golosa per gli archi)
Ogni grafo $G$ con almeno un arco soddisfa $\Delta(G) \le \chi'(G) \le 2\Delta(G) - 1$.
:::

::: proof
I $\Delta(G)$ archi incidenti in un vertice di grado massimo formano una clique in $L(G)$, quindi richiedono colori diversi. Per la stima dall'alto, ogni vertice $uv$ di $L(G)$ ha grado $d(u) + d(v) - 2 \le 2\Delta(G) - 2$. Per il @thm:greedy-bound, la colorazione golosa di $L(G)$ usa al più $\Delta(L(G)) + 1 \le 2\Delta(G) - 1$ colori.
:::

::: lean prop:ecol-greedy-bound
:::

La stima dall'alto è lontana dal valore vero. Una clique di $L(G)$ è un insieme di archi che condividono a due a due un estremo. In un insieme così gli archi passano tutti per uno stesso vertice oppure formano un triangolo, come dimostrerai nell'@exr:ecol-line-k4. Quindi $\omega(L(G)) = \Delta(G)$ quando $\Delta(G) \ge 3$. Il teorema di Vizing dice allora che un grafo delle linee $H$ ha $\chi(H) \le \omega(H) + 1$. Per i grafi generali, il Capitolo 5 ha mostrato che $\chi$ può essere molto più grande di $\omega$.

Il grafo delle linee ha $m$ vertici e fino a $\sum_v \binom{d(v)}{2}$ archi. Quindi per i programmi coloriamo direttamente gli archi di $G$, come in `examples/D3/edgecolor`, e usiamo `LineGraph` solo per le verifiche.

## Il teorema di Menger per gli archi

Il Capitolo 1 ha dimostrato il teorema di Menger per gli archi (@thm:kcon-menger-edge), e l'@exr:kcon-line-graph chiede una seconda dimostrazione a partire dalla versione per i vertici. Eccola.

::: proposition prop:ecol-menger-edge (Menger per gli archi da Menger per i vertici) {lean="none: needs the line graph and Menger's theorem, and Menger's theorem is not in Mathlib"}
Siano $x$ e $y$ due vertici distinti di $G$. Sia $G'$ il grafo ottenuto da $G$ aggiungendo due nuovi vertici $x'$ e $y'$ e due nuovi archi $a = x'x$ e $b = yy'$. Allora:

1. un insieme $F$ di archi di $G$ interseca ogni cammino da $x$ a $y$ in $G$ se e solo se $F$ separa $a$ da $b$ in $L(G')$;
2. esistono $k$ cammini disgiunti sugli archi da $x$ a $y$ in $G$ se e solo se esistono $k$ cammini internamente disgiunti da $a$ a $b$ in $L(G')$.

Quindi il @thm:kcon-menger, applicato ad $a$ e $b$ in $L(G')$, dà il @thm:kcon-menger-edge.
:::

::: proof
I vertici $a$ e $b$ non sono adiacenti in $L(G')$, poiché $x \ne y$. Un cammino $x = w_0, w_1, \dots, w_r = y$ in $G$ con archi $e_i = w_{i-1} w_i$ dà il cammino $a, e_1, \dots, e_r, b$ in $L(G')$, poiché archi consecutivi condividono un estremo. Viceversa, sia $a, f_1, \dots, f_s, b$ un cammino in $L(G')$. Allora $f_1$ contiene $x$, $f_s$ contiene $y$, e archi consecutivi condividono un estremo. Quindi gli archi $f_1, \dots, f_s$ formano un sottografo connesso di $G$ che contiene $x$ e $y$, e questo sottografo contiene un cammino da $x$ a $y$.

La parte 1 segue: un cammino da $x$ a $y$ che evita $F$ dà un cammino da $a$ a $b$ che evita $F$, e viceversa. Per la parte 2, cammini disgiunti sugli archi in $G$ danno cammini in $L(G')$ con insiemi di vertici interni disgiunti. Viceversa, cammini internamente disgiunti in $L(G')$ usano insiemi di archi di $G$ disgiunti, e i cammini in $G$ che essi contengono sono disgiunti sugli archi. Un insieme separante di $L(G')$ non contiene $a$ né $b$, quindi è un insieme di archi di $G$. La cardinalità minima di un tale insieme è il numero minimo di archi che separano $x$ da $y$ per la parte 1. Per la parte 2 del @thm:kcon-menger, questo è uguale al numero massimo di cammini disgiunti sugli archi da $x$ a $y$.
:::

::: check chk:ecol-line-graphs
1. Disegna $L(K_{1,4})$ e $L(P_5)$, dove $P_5$ è il cammino con cinque vertici.
2. Un grafo ha gradi $3, 3, 2, 2, 2$ e sei archi. Quanti archi ha il suo grafo delle linee?
3. Perché $L(G')$ nella @prop:ecol-menger-edge ha bisogno degli archi nuovi $a$ e $b$, invece degli archi incidenti in $x$ e $y$?
:::
