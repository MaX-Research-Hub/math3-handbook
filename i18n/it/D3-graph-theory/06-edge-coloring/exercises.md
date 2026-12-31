---
title: Esercizi
source: content/D3-graph-theory/06-edge-coloring/exercises.md
source_hash: "f5c1fd4c"
translator: agent
reviewed_by: ""
---

::: exercise exr:ecol-small {level=1 compute=true}
Trova l'indice cromatico del ciclo $C_n$, della stella $K_{1,n}$, di $K_{2,3}$, del prisma e della ruota $W_n$ con $n \ge 4$ vertici sul bordo. Il prisma è il grafo cubico formato da due triangoli $abc$ e $a'b'c'$ e dagli archi $aa'$, $bb'$ e $cc'$. Verifica i tuoi valori per piccoli $n$ con `ChromaticIndex` in `examples/D3/edgecolor`.
:::

::: exercise exr:ecol-line-k4 {level=1}
1. Dimostra che $L(K_4)$ è l'ottaedro $K_{2,2,2}$.
2. Sia $S$ un insieme di archi di un grafo in cui due archi qualsiasi condividono un estremo. Dimostra che tutti gli archi di $S$ contengono un vertice, oppure $S$ è l'insieme degli archi di un triangolo.
3. Deduci che $\omega(L(G)) = \Delta(G)$ per ogni grafo $G$ con $\Delta(G) \ge 3$.
:::

::: exercise exr:ecol-k33 {level=1 compute=true}
Sia $K_{3,3}$ con i lati $\{a_1, a_2, a_3\}$ e $\{b_1, b_2, b_3\}$. Per una colorazione propria $c$ degli archi con i colori $1, 2, 3$, scrivi $c(a_i b_j)$ nella riga $i$ e colonna $j$ di una tabella $3 \times 3$. Dimostra che così si ottiene una biiezione tra queste colorazioni proprie degli archi e i quadrati latini di ordine 3, e contali. Verifica il conteggio con un breve programma che usa `Proper`.
:::

::: exercise exr:ecol-complete {level=2}
1. Dimostra che $\chi'(K_n) = n - 1$ per $n$ pari e $\chi'(K_n) = n$ per $n$ dispari. Usa il @thm:fctr-complete-one-factorization e il @thm:ecol-overfull.
2. Dimostra che $K_n - e$ è di classe due per $n$ dispari con $n \ge 5$. Che cosa succede per $n = 3$?
:::

::: exercise exr:ecol-cut-vertex {level=2}
Sia $G$ un grafo $r$-regolare con $r \ge 1$ che ha un vertice di taglio $v$. Dimostra che $G$ è di classe due. Considera una componente $C$ di $G - v$ che contiene un vicino di $v$, e la parità di $|C|$.
:::

::: exercise exr:ecol-petersen-line {level=2 compute=true}
Sia $P$ il grafo di Petersen. Trova il numero di vertici e di archi di $L(P)$ e i loro gradi. Usa l'@exr:ecol-line-k4 per trovare $\omega(L(P))$, e trova $\chi(L(P))$. Verifica le tue risposte con `LineGraph` e `Colorable`.
:::

::: exercise exr:ecol-hamiltonian-tait {level=2}
Dimostra che un grafo cubico con un ciclo hamiltoniano ha una colorazione di Tait. Dimostra che il prisma dell'@exr:ecol-small e il cubo $Q_3$ hanno cicli hamiltoniani.
:::

::: exercise exr:ecol-greedy-bad {level=2}
La colorazione propria degli archi golosa prende gli archi in un dato ordine e assegna a ogni arco il colore più piccolo che nessun arco precedente a nessuno dei suoi estremi ha ancora usato. Dimostra che per ogni $\Delta \ge 2$ esiste un albero con grado massimo $\Delta$ e un ordine dei suoi archi per cui l'algoritmo goloso usa $2\Delta - 1$ colori. Quindi la stima della @prop:ecol-greedy-bound è ottimale per l'algoritmo goloso.
:::

::: exercise exr:ecol-shannon-sharp {level=2}
1. Dimostra che il triangolo di Shannon con grado massimo $\Delta$ ha $\chi' = \lfloor 3\Delta/2 \rfloor$, e che per $\Delta$ dispari la sua molteplicità è $\mu = (\Delta + 1)/2$.
2. Dimostra che per $\Delta$ dispari la stima del @thm:ecol-vizing-multigraph supera di uno il valore effettivo per questo multigrafo.
3. Dimostra che il @thm:ecol-vizing-multigraph implica il @thm:ecol-shannon per ogni multigrafo con $\mu \le \Delta/2$.
:::

::: exercise exr:ecol-konig-hall {level=3}
Ecco una terza dimostrazione del @thm:ecol-konig. Sia $G$ bipartito con lati $X$ e $Y$ e con $\Delta = \Delta(G) \ge 1$.

1. Usa il teorema di Hall (@thm:hall) per trovare un accoppiamento $M_X$ che copre tutti i vertici di grado $\Delta$ in $X$, e nello stesso modo un accoppiamento $M_Y$ per $Y$.
2. Ogni componente di $M_X \cup M_Y$ è un cammino o un ciclo pari. Scegli archi da ogni componente per ottenere un accoppiamento che copre tutti i vertici di grado $\Delta$.
3. Togli questo accoppiamento e usa l'induzione su $\Delta$.
:::

::: exercise exr:ecol-rotation {level=3}
Dimostra il @lem:ecol-fan-rotation.
:::

::: exercise exr:ecol-parity-lemma {level=3}
Sia $G$ un grafo cubico con una colorazione di Tait, e sia $S$ un insieme di vertici. Per ogni colore, mostra che il numero di archi di quel colore con un estremo in $S$ e un estremo fuori da $S$ ha la stessa parità di $|S|$. Deduci che un grafo cubico con un ponte non ha colorazione di Tait.
:::

::: exercise exr:ecol-petersen-parity {level=3}
Numera il grafo di Petersen come nel Capitolo 4: il ciclo esterno $u_0 u_1 u_2 u_3 u_4$, gli archi interni $v_i v_{i+2}$ e i raggi $u_i v_i$, con indici modulo 5. Supponi che abbia una colorazione di Tait.

1. Usa l'@exr:ecol-parity-lemma con $S = \{u_0, \dots, u_4\}$ per mostrare che un colore è su tre raggi e gli altri due colori su un solo raggio ciascuno.
2. Sia il colore 1 su tre raggi, e siano $u_j v_j$ e $u_k v_k$ gli altri due raggi. Dimostra che $u_j u_k$ e $v_j v_k$ sono entrambi archi di colore 1.
3. Ricava una contraddizione.
:::

::: exercise exr:ecol-petersen-vertex {level=3}
Sia $P$ il grafo di Petersen e $v$ un vertice.

1. Dimostra che $P - v$ è di classe due. Usa la parità del numero di vertici coperti da un accoppiamento.
2. Dimostra che nessun sottografo $H$ di $P - v$ con $\Delta(H) = 3$ è sovraccarico. Quindi il @thm:ecol-overfull non spiega la classe di $P - v$.
:::

::: exercise exr:ecol-konig-paper {level=4}
D. Kőnig dimostrò nel 1916 che i grafi bipartiti regolari ammettono fattorizzazioni in 1-fattori, e dedusse da ciò il suo teorema sulla colorazione degli archi [@konig1916]. Il suo passo porta a un supergrafo regolare, come nella @sec:ecol-konig, ma senza archi multipli. Sia $G$ un grafo bipartito con grado massimo $\Delta$ e grado minimo $\delta < \Delta$. Prendi una seconda copia $G'$ di $G$, con i lati scambiati, e unisci ogni vertice $x$ di grado minore di $\Delta$ alla sua copia $x'$. Dimostra che il risultato è un grafo bipartito semplice con grado minimo $\delta + 1$ che contiene $G$. Deduci che $G$ è un sottografo di un grafo bipartito semplice $\Delta$-regolare.
:::

::: exercise exr:ecol-misra-paper {level=4}
J. Misra e D. Gries diedero l'@alg:ecol-misra-gries con tempo di esecuzione $O(mn)$ [@misra1992].

1. Fai smettere di crescere il ventaglio appena un colore $d$ libero nel suo ultimo vertice è libero in $u$, oppure è il colore di un arco $uw$ con $w$ nel ventaglio. Mostra che la dimostrazione del @thm:ecol-misra-gries funziona ancora.
2. Mantieni una tabella che dà, per ogni vertice $x$ e ogni colore $\gamma$, il vicino $y$ con $c(xy) = \gamma$, oppure nessuno. Mantieni anche un elenco dei colori liberi in ogni vertice. Mostra che un passo dell'algoritmo richiede allora tempo $O(n)$.
:::

::: exercise exr:ecol-shannon-paper {level=4}
La stima di Shannon [@shannon1949] ha una breve dimostrazione per $\Delta$ pari mediante 2-fattori.

1. Sia $G$ un multigrafo senza lacci con grado massimo pari $\Delta$. Dimostra che $G$ è un sottografo di un multigrafo $\Delta$-regolare senza lacci. Usa due copie di $G$.
2. Usa il @cor:fctr-two-factorable, la cui dimostrazione con i circuiti euleriani funziona per i multigrafi senza lacci, per colorare gli archi di $G$ con $3\Delta/2$ colori.
3. Perché questo metodo dà una stima più debole per $\Delta$ dispari?
:::

::: exercise exr:ecol-holyer-paper {level=4}
L'articolo di Holyer [@holyer1981] dà anche un risultato sulle colorazioni dei vertici.

1. Mostra che il problema del @thm:ecol-holyer è in NP.
2. Mostra che il grafo delle linee di un grafo cubico è 4-regolare.
3. Deduci dal @thm:ecol-holyer che il problema di decidere se un grafo 4-regolare ha una colorazione dei vertici con tre colori è NP-completo.
:::
