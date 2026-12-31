---
title: Due colori e cicli dispari
source: content/D1-discrete-mathematics/13-colorings-planar/03-two-colorings.md
source_hash: "bbac777b"
translator: agent
reviewed_by: ""
---

Quali grafi si possono colorare con due colori? Lungo un cammino in un grafo colorato con due colori i colori si alternano, quindi girando lungo un ciclo si ritrova il colore di partenza solo se il ciclo ha un numero pari di passi.

## Cicli

::: proposition prop:odd-cycle-chromatic (Il numero cromatico di un ciclo)
Sia $n \ge 3$. Il ciclo $C_n$ ha $\chi(C_n) = 2$ quando $n$ è pari e $\chi(C_n) = 3$ quando $n$ è dispari.
:::

::: proof
Numeriamo i vertici $0, 1, \dots, n - 1$ attorno al ciclo, in modo che gli archi siano $\{i, i + 1\}$ per $0 \le i \le n - 2$ e $\{n - 1, 0\}$. Il ciclo ha un arco, quindi $\chi(C_n) \ge 2$.

Sia $n$ pari. Assegna al vertice $i$ il colore 1 quando $i$ è pari e il colore 2 quando $i$ è dispari. Gli estremi di un arco $\{i, i + 1\}$ hanno parità diverse, e anche gli estremi di $\{n - 1, 0\}$ le hanno, poiché $n - 1$ è dispari. Quindi questa è una colorazione con 2 colori.

Sia $n$ dispari e supponi che $c$ sia una colorazione con 2 colori. I vicini $i$ e $i + 1$ hanno colori diversi, quindi $c(i + 1) = 3 - c(i)$. Per induzione su $i$, $c(i) = c(0)$ per $i$ pari e $c(i) = 3 - c(0)$ per $i$ dispari. Allora $n - 1$ è pari, quindi $c(n - 1) = c(0)$, ma $n - 1$ e $0$ sono vicini. Questa contraddizione mostra che $\chi(C_n) \ge 3$. Tre colori bastano: colora il cammino $0, 1, \dots, n - 2$ alternando 1 e 2, e assegna al vertice $n - 1$ il colore 3.
:::

::: lean prop:odd-cycle-chromatic
:::

La @fig:odd-cycle-colors mostra i due casi.

::: figure fig:odd-cycle-colors {fig=d1-odd-cycle-colors width=0.95}
(a) Il ciclo $C_6$ con i colori 1 e 2 alternati. (b) Il ciclo $C_5$ colorato 1, 2, 1, 2 dall'alto in senso orario: il quinto vertice ha un vicino di ciascun colore e non gli resta nessun colore. (c) Il ciclo $C_5$ con tre colori.
:::

In Lean con Mathlib, `SimpleGraph.chromaticNumber_cycleGraph_of_odd` dà il caso dispari della @prop:odd-cycle-chromatic, e l'@exr:col-lean-cycle ti chiede di usarlo.

## Grafi bipartiti

Se un grafo è bipartito (@def:bipartite-graph) con lati $A$ e $B$, colorare $A$ con 1 e $B$ con 2 dà una colorazione con 2 colori. Viceversa, le due classi di colore di una colorazione con 2 colori sono due lati di questo tipo. Quindi un grafo è 2-colorabile esattamente quando è bipartito.

::: theorem thm:col-two-colorable (Grafi bicolorabili)
Per un grafo $G$ le condizioni seguenti sono equivalenti:

1. $G$ è 2-colorabile;
2. $G$ è bipartito;
3. $G$ non ha alcun ciclo di lunghezza dispari.
:::

::: proof
Abbiamo già mostrato che 1 e 2 sono equivalenti. Che 2 e 3 siano equivalenti è il @thm:bipartite-odd-cycle. Per la direzione da 1 a 3 esiste anche una dimostrazione diretta: se $G$ ha un ciclo dispari $C$, una colorazione con 2 colori di $G$ si restringerebbe a una colorazione con 2 colori di $C$, cosa che la @prop:odd-cycle-chromatic esclude.
:::

::: lean thm:col-two-colorable
:::

La dimostrazione del @thm:bipartite-odd-cycle nel Capitolo 10 dà anche un algoritmo. In ogni componente connessa, scegli un vertice $s$ e colora un vertice con 1 se la sua distanza da $s$ è pari e con 2 se è dispari. Se qualche arco unisce due vertici dello stesso colore, il grafo ha un ciclo dispari e non è 2-colorabile. La funzione `TwoColor` di `examples/D1/coloring` fa questo con una visita in ampiezza.

::: example ex:col-bipartite-examples (Grafi con due colori)
1. Ogni albero con almeno due vertici ha numero cromatico 2, poiché un albero non ha cicli.
2. Il grafo del cubo $Q_3$, che ha come vertici le otto parole di lunghezza 3 su $\{0, 1\}$ e un arco tra due parole che differiscono in una sola posizione, è bipartito. Colora una parola secondo la parità del numero dei suoi uni: un passo cambia questo numero di unità.
3. Il grafo di Petersen contiene un ciclo di lunghezza 5, quindi non è bipartito. Il suo numero cromatico è 3; l'@exr:col-small-graphs ti chiede una colorazione con 3 colori.
:::

::: corollary cor:col-three-odd-cycle (Tre colori e cicli dispari)
Se $\chi(G) \ge 3$, allora $G$ contiene un ciclo di lunghezza dispari.
:::

::: lean cor:col-three-odd-cycle
:::

::: pitfall pit:col-no-triangle (L'assenza di triangoli non significa due colori)
Un grafo senza triangoli può comunque richiedere tre colori: il ciclo $C_5$ non ha triangoli e $\chi(C_5) = 3$. Per dimostrare che un grafo non è 2-colorabile, cerca un ciclo dispari qualsiasi, non solo triangoli.
:::

::: check chk:col-bipartite
1. Il ciclo $C_{100}$ è 2-colorabile? E $C_{101}$?
2. Un grafo è disegnato come un quadrato con entrambe le diagonali. Qual è il suo numero cromatico?
3. Applica il metodo delle distanze alla ruota $W_5$ con $s$ nel centro. Quale arco mostra che $W_5$ non è bipartito?
:::
