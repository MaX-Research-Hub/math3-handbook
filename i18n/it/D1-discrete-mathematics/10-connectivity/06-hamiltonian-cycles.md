---
title: Cicli hamiltoniani
source: content/D1-discrete-mathematics/10-connectivity/06-hamiltonian-cycles.md
source_hash: "62841015"
translator: agent
reviewed_by: ""
---

La domanda di Eulero cerca un viaggio di andata e ritorno che usi ogni arco una volta. La stessa domanda per i vertici cerca un viaggio di andata e ritorno che visiti ogni vertice una volta. Sembra la gemella della domanda di Eulero, ma è molto più difficile. Non si conosce nessuna condizione che un programma possa verificare rapidamente, e i migliori risultati generali danno condizioni sufficienti ma non necessarie.

## Il gioco di Hamilton

::: definition def:hamiltonian-cycle (Ciclo hamiltoniano)
Un **ciclo hamiltoniano** di un grafo $G$ è un ciclo che contiene ogni vertice di $G$. Un [cammino hamiltoniano]{.idx} è un cammino che contiene ogni vertice. Un grafo con un ciclo hamiltoniano è [hamiltoniano]{.idx}.
:::

::: lean def:hamiltonian-cycle
:::

Nel 1857 Hamilton inventò un gioco, il gioco dell'Icosiano, sui vertici di un dodecaedro. Il giocatore deve trovare un viaggio di andata e ritorno lungo gli spigoli che visiti tutti i 20 vertici. La @fig:hamilton-dodecahedron mostra il grafo disegnato nel piano e una soluzione. I grafi $K_n$ e $C_n$ per $n \ge 3$ sono hamiltoniani. L'ipercubo $Q_d$ per $d \ge 2$ è anch'esso hamiltoniano, per una lista di parole binarie in cui due parole vicine differiscono in una sola posizione (@exr:conn-gray-code).

::: figure fig:hamilton-dodecahedron {fig=d1-hamilton-dodecahedron width=0.4}
Il grafo del dodecaedro, con 20 vertici e 30 archi, ogni vertice di grado 3. Gli archi colorati formano un ciclo hamiltoniano.
:::

Per mostrare che un grafo è hamiltoniano, basta dare un ciclo. Per mostrare che non lo è, una ricerca su tutti gli $n!$ ordini dei vertici funziona solo per $n$ piccolo. Per alcuni grafi un ragionamento di conteggio aiuta.

::: proposition prop:conn-hamilton-components (Togliere vertici da un grafo hamiltoniano)
Sia $G$ un grafo hamiltoniano e $S$ un insieme non vuoto di $k$ vertici. Allora $G - S$, il grafo senza i vertici di $S$ e dei loro archi, ha al più $k$ componenti connesse.
:::

::: proof
Sia $C$ un ciclo hamiltoniano. Togli i $k$ vertici di $S$ da $C$. Il ciclo si spezza in al più $k$ pezzi, ciascuno un cammino o vuoto, e questi cammini contengono tutti i vertici di $G - S$. Ogni cammino sta in una componente connessa di $G - S$, quindi ci sono al più $k$ componenti connesse.
:::

::: lean prop:conn-hamilton-components
:::

Quindi $K_{p,q}$ con $p < q$ non è hamiltoniano: togliendo i $p$ vertici del lato più piccolo restano $q$ vertici isolati. Un grafo bipartito con un numero dispari di vertici non è hamiltoniano, poiché un ciclo alterna tra i due lati e ha lunghezza pari. Il grafo di Petersen non è hamiltoniano, ma nessuno di questi due criteri lo mostra. L'@exr:conn-petersen-hamilton dà una dimostrazione per casi.

Decidere se un grafo è hamiltoniano è uno dei problemi NP-completi. Un algoritmo veloce per questo problema darebbe algoritmi veloci per migliaia di altri problemi, e nessuno sa se esista. È la questione P contro NP, di cui tratta un volume successivo.

## Teorema di Dirac

Un grafo con molti archi dovrebbe essere hamiltoniano. Dirac rese precisa questa idea nel 1952 [@dirac1952].

::: theorem thm:dirac (Teorema di Dirac)
Sia $G$ un grafo con $n \ge 3$ vertici e $\delta(G) \ge n/2$. Allora $G$ è hamiltoniano.
:::

::: proof
Poiché $n/2 \ge (n - 1)/2$, $G$ è connesso per l'@ex:conn-large-degree. Sia $P = (v_1, \dots, v_k)$ un cammino di lunghezza massima in $G$. Ogni vicino di $v_1$ sta su $P$, altrimenti un cammino più lungo partirebbe da quel vicino. Lo stesso vale per $v_k$. Quindi $k \ge \delta(G) + 1 \ge n/2 + 1$, e $k \ge 3$ poiché $n \ge 3$.

Sia $A$ l'insieme degli $i \in \{1, \dots, k - 1\}$ con $v_1 v_{i+1} \in E$, e sia $B$ l'insieme degli $i \in \{1, \dots, k - 1\}$ con $v_i v_k \in E$. Allora $\lvert A \rvert = \deg(v_1) \ge n/2$ e $\lvert B \rvert = \deg(v_k) \ge n/2$. Entrambi sono sottoinsiemi di un insieme con $k - 1 < n$ elementi, quindi condividono un elemento $i$. Per questo $i$,
$$ C = (v_1, v_2, \dots, v_i, v_k, v_{k-1}, \dots, v_{i+1}, v_1) $$
è un ciclo attraverso tutti i $k$ vertici di $P$, come mostra la @fig:dirac-rotation.

Supponi $k < n$. Poiché $G$ è connesso, qualche vertice $w$ fuori da $C$ è adiacente a un vertice $v_j$ di $C$. Parti da $w$, vai a $v_j$, e poi percorri $C$ fino al vicino di $v_j$ su $C$ in una delle due direzioni. Questo cammino ha $k + 1$ vertici, in contraddizione con la scelta di $P$. Quindi $k = n$, e $C$ è un ciclo hamiltoniano.
:::

::: lean thm:dirac
:::

::: figure fig:dirac-rotation {fig=d1-dirac-rotation width=0.75}
Il passo chiave nella dimostrazione del teorema di Dirac. Il cammino più lungo $v_1, \dots, v_k$ sta sulla retta. Gli archi $v_1 v_{i+1}$ e $v_i v_k$ sostituiscono l'arco tratteggiato $v_i v_{i+1}$, e il risultato è un ciclo attraverso tutti i vertici del cammino.
:::

La soglia $n/2$ non si può abbassare. Il grafo $K_{k, k+1}$ ha $n = 2k + 1$ vertici e $\delta = k = (n - 1)/2$, e non è hamiltoniano per la @prop:conn-hamilton-components. Ore trovò un teorema più forte con la stessa dimostrazione [@ore1960], e Bondy e Chvátal ne trovarono uno ancora più forte [@bondy1976]. L'@exr:conn-ore-closure ti guida in entrambi.

::: pitfall pit:conn-dirac-converse (La condizione di Dirac non è necessaria)
Il teorema dà una condizione sufficiente, non necessaria. Il ciclo $C_{100}$ è hamiltoniano e ha $\delta = 2$. Se un grafo non soddisfa la condizione di Dirac, non sai ancora nulla.
:::

::: check chk:conn-hamilton
1. $K_{3,3}$ è hamiltoniano? E $K_{3,4}$?
2. Il teorema di Dirac mostra che $Q_3$ è hamiltoniano? Lo è?
3. Un grafo con 10 vertici ha tutti i gradi almeno 5. Spiega perché ha un cammino hamiltoniano.
:::
