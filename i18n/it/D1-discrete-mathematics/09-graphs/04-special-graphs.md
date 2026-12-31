---
title: Grafi speciali
source: content/D1-discrete-mathematics/09-graphs/04-special-graphs.md
source_hash: "d72f7891"
translator: agent
reviewed_by: ""
---

Alcuni grafi compaiono così spesso da avere un nome. Questa sezione introduce sei famiglie e un grafo singolo, mostrati nella @fig:graph-gallery. Per ciascuno contiamo i vertici e gli archi e determiniamo i gradi. Sono i casi di prova per i teoremi dei capitoli successivi.

::: figure fig:graph-gallery {fig=d1-graph-gallery width=1.0}
Sei grafi con un nome. Il grafo completo $K_5$ ha tutte le 10 coppie come archi. Il ciclo $C_6$ e il cammino $P_4$ sono anelli e file di vertici. Il grafo bipartito completo $K_{3,3}$ unisce ogni vertice di un lato a ciascun vertice dell'altro. Il cubo $Q_3$ ha 8 vertici e 12 archi. Il grafo di Petersen ha 10 vertici e 15 archi.
:::

## Grafi completi, cammini e cicli

::: definition def:graph-complete-path-cycle (Grafi completi, cammini, cicli)
Sia $n \ge 1$.

1. Il **grafo completo** $K_n$ ha $n$ vertici e ogni coppia di essi come arco.
2. Il **cammino** $P_n$ ha i vertici $v_1, \dots, v_n$ e gli archi $v_1 v_2, v_2 v_3, \dots, v_{n-1} v_n$.
3. Per $n \ge 3$, il **ciclo** $C_n$ è il cammino $P_n$ con un arco in più, $v_n v_1$.
:::

::: lean def:graph-complete-path-cycle
:::

Il grafo $K_n$ ha $\binom{n}{2}$ archi ed è $(n - 1)$-regolare. Il cammino $P_n$ ha $n - 1$ archi; i suoi due vertici terminali hanno grado 1 e gli altri grado 2, quando $n \ge 3$. Il ciclo $C_n$ ha $n$ archi ed è 2-regolare. Un ciclo richiede $n \ge 3$: con due vertici l'arco $v_2 v_1$ sarebbe l'arco $v_1 v_2$ una seconda volta. Il grafo con $n$ vertici e nessun arco è il [grafo vuoto]{.idx}.

Alcuni libri misurano un cammino con i suoi archi e scrivono $P_n$ per il cammino con $n$ archi e $n + 1$ vertici. In questo volume l'indice è sempre il numero di vertici. La lunghezza di un cammino, il suo numero di archi, arriva nel Capitolo 10.

## Grafi bipartiti

::: definition def:bipartite-graph (Grafo bipartito)
Un grafo $G = (V, E)$ è **bipartito** quando $V$ è l'unione di due insiemi disgiunti $X$ e $Y$ tali che ogni arco ha un estremo in $X$ e un estremo in $Y$. La coppia $(X, Y)$ è una [bipartizione]{.idx} di $G$, e $X$ e $Y$ sono i suoi [lati]{.idx}.
:::

::: lean def:bipartite-graph
:::

Nessun arco di un grafo bipartito ha entrambi gli estremi nello stesso lato. Il grafo di operai e lavori nella @sec:graphs-as-models è bipartito, con gli operai su un lato e i lavori sull'altro. Il cammino $P_n$ è bipartito: metti i vertici di indice dispari in $X$ e quelli di indice pari in $Y$. Il ciclo $C_n$ è bipartito quando $n$ è pari e non lo è quando $n$ è dispari. Il Capitolo 10 dimostra la regola generale: un grafo è bipartito esattamente quando non ha alcun ciclo di lunghezza dispari.

::: definition def:graph-complete-bipartite (Grafo bipartito completo)
Per $p, q \ge 1$, il **grafo bipartito completo** $K_{p,q}$ ha due lati disgiunti $X$ con $p$ vertici e $Y$ con $q$ vertici, e tutte le $pq$ coppie $xy$ con $x \in X$ e $y \in Y$ come archi.
:::

::: lean def:graph-complete-bipartite
:::

I vertici di $X$ hanno grado $q$ e quelli di $Y$ hanno grado $p$. Il grafo $K_{1,q}$ è una [stella]{.idx}. Il grafo $K_{3,3}$ è il grafo di un vecchio rompicapo: unire tre case a tre pozzi, ogni casa a ogni pozzo, senza che due sentieri si incrocino. Il Capitolo 13 dimostra che questo non è possibile nel piano.

::: proposition prop:graph-bipartite-sides (Gradi nei due lati)
Sia $G$ un grafo bipartito con lati $X$ e $Y$. Allora
$$ \sum_{x \in X} \deg(x) = \sum_{y \in Y} \deg(y) = \lvert E \rvert . $$
In particolare, se $G$ è $k$-regolare con $k \ge 1$, allora $\lvert X \rvert = \lvert Y \rvert$.
:::

::: proof
Ogni arco ha esattamente un estremo in $X$. Quindi le coppie $(x, e)$ con $x \in X$ e $x \in e$ sono in biiezione con gli archi, e il loro numero è $\lvert E \rvert$; contate per vertici è la somma dei gradi in $X$. Lo stesso vale per $Y$. Se $G$ è $k$-regolare, le due somme sono $k \lvert X \rvert$ e $k \lvert Y \rvert$, e poiché $k \ge 1$ possiamo dividere per $k$.
:::

::: lean prop:graph-bipartite-sides
:::

## Ipercubi e il grafo di Petersen

::: definition def:graph-hypercube (Ipercubo)
Per $d \ge 1$, l'**ipercubo** $Q_d$ ha come vertici le $2^d$ parole binarie di lunghezza $d$, e due parole sono adiacenti quando differiscono in esattamente una posizione.
:::

::: lean def:graph-hypercube
:::

Il cubo $Q_3$ della @fig:graph-gallery ha le parole $000, 001, \dots, 111$ nei suoi vertici, con una posizione della parola per ogni direzione nello spazio. Ogni parola ha esattamente $d$ vicini, uno per ogni posizione che si può cambiare, quindi $Q_d$ è $d$-regolare, e per il @thm:handshake ha $d \, 2^d / 2 = d \, 2^{d-1}$ archi. L'ipercubo è bipartito: sia $X$ l'insieme delle parole con un numero pari di 1 e $Y$ quello delle parole con un numero dispari. Un cambiamento in una posizione cambia il numero di 1 di unità, quindi ogni arco unisce $X$ e $Y$. I computer in una rete sono talvolta collegati come vertici di $Q_d$, così ognuno ha solo $d$ collegamenti e ogni messaggio richiede al massimo $d$ passi.

::: definition def:graph-petersen (Grafo di Petersen)
Il **grafo di Petersen** ha come vertici i 2-sottoinsiemi di $\{1, 2, 3, 4, 5\}$, e due di essi sono adiacenti quando sono disgiunti.
:::

::: lean def:graph-petersen
:::

Ci sono $\binom{5}{2} = 10$ vertici. Un 2-sottoinsieme $\{a, b\}$ è disgiunto dai $\binom{3}{2} = 3$ sottoinsiemi degli altri tre elementi, quindi il grafo è 3-regolare, con 15 archi. Il disegno della @fig:graph-gallery lo mostra come un ciclo esterno di cinque vertici, una stella interna di cinque e cinque raggi. Per esempio il ciclo esterno può essere $12, 34, 51, 23, 45$, ciascuno disgiunto dal successivo. I vertici interni sono $35, 52, 24, 41, 13$, ciascuno unito al vertice esterno che gli è disgiunto. Il grafo di Petersen non ha triangoli né cicli di lunghezza 4. Molte congetture sui grafi cadono già con questo grafo, ed esso appare nei Capitoli 10 e 13 come controesempio.

::: example ex:graph-k4-q3 (Contare gli archi in tre modi)
Il grafo $K_4$ ha $\binom{4}{2} = 6$ archi. Per il lemma delle strette di mano ha $4 \cdot 3 / 2 = 6$. È anche il grafo del tetraedro, con 4 vertici e 6 archi. Il grafo $Q_3$ ha $3 \cdot 2^2 = 12$ archi, i 12 spigoli di un cubo, e $K_{3,3}$ ha $3 \cdot 3 = 9$.
:::

::: check chk:graph-special
1. Quanti archi hanno $K_{10}$, $C_{10}$, $P_{10}$ e $K_{4,6}$?
2. $K_3$ è bipartito? $K_{1,5}$? $Q_1$?
3. Nel grafo di Petersen, quali sono i vicini di $\{1, 2\}$? Quali vicini hanno in comune $\{1, 2\}$ e $\{1, 3\}$?
:::
