---
title: Il teorema di Chvátal-Erdős
source: content/D3-graph-theory/04-hamiltonicity/03-ham-chvatal-erdos.md
source_hash: "cc0527ef"
translator: agent
reviewed_by: ""
---

Le condizioni finora contavano i gradi. Un grafo può avere gradi piccoli ed essere comunque hamiltoniano per una ragione strutturale: è difficile da tagliare e non ha un grande insieme di vertici a due a due non adiacenti. Chvátal ed Erdős confrontarono due numeri [@chvatal1972]. La connettività $\kappa(G)$ del Capitolo 1 è la minima dimensione di un insieme separante. Il numero di indipendenza $\alpha(G)$ di D1 è la massima dimensione di un [[independent-set|insieme indipendente]].

::: theorem thm:ham-chvatal-erdos (Chvátal ed Erdős) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
Sia $G$ un grafo con $n \ge 3$ vertici. Se $\kappa(G) \ge \alpha(G)$, allora $G$ è hamiltoniano.
:::

::: proof
Poni $k = \kappa(G)$. Se $\alpha(G) = 1$, allora $G = K_n$, che è hamiltoniano. Supponiamo quindi $\alpha(G) \ge 2$. Allora $k \ge 2$ e $G$ ha un ciclo. Sia $C$ un ciclo di lunghezza massima. Per la @prop:kcon-dirac-cycle, ogni $k$ vertici stanno su un ciclo comune, quindi $C$ ha almeno $k$ vertici.

Supponiamo che qualche vertice $x$ non stia su $C$. Per il lemma del ventaglio (@lem:kcon-fan), esistono $k$ cammini $P_1, \dots, P_k$ da $x$ a $V(C)$ che condividono solo $x$ e incontrano $C$ unicamente nei loro estremi $u_1, \dots, u_k$. Fissa un verso di percorrenza di $C$ e sia $u_i^+$ il vertice successivo a $u_i$. Dimostriamo tre fatti. Se uno di essi fosse falso, esisterebbe un ciclo più lungo di $C$.

1. Nessun $u_i^+$ è un estremo $u_j$. Altrimenti, sostituisci l'arco $u_i u_j$ di $C$ con $P_i$ percorso all'indietro da $u_i$ fino a $x$ e poi con $P_j$ percorso in avanti fino a $u_j$. Il nuovo ciclo contiene anche $x$.
2. Nessun $u_i^+$ è adiacente a $x$. Altrimenti, sostituisci l'arco $u_i u_i^+$ con $P_i$ percorso all'indietro fino a $x$ e con l'arco $x u_i^+$.
3. Due vertici qualsiasi $u_i^+$ e $u_j^+$ non sono adiacenti. Altrimenti, prendi questo ciclo: da $x$ lungo $P_i$ fino a $u_i$, poi all'indietro lungo $C$ da $u_i$ a $u_j^+$, l'arco $u_j^+ u_i^+$, in avanti lungo $C$ da $u_i^+$ a $u_j$ e di nuovo lungo $P_j$ fino a $x$. Questo ciclo usa ogni vertice di $C$ e anche $x$.

I vertici $u_1^+, \dots, u_k^+$ sono distinti, poiché gli estremi $u_i$ sono distinti, e nessuno di essi è $x$. Per i fatti 2 e 3, l'insieme $\{x, u_1^+, \dots, u_k^+\}$ è indipendente. Ha $k + 1 > \alpha(G)$ vertici, una contraddizione. Quindi $C$ contiene ogni vertice.
:::

La @fig:ham-chvatal-erdos mostra il terzo fatto. L'arco tratteggiato permetterebbe a un ciclo di uscire lungo un cammino del ventaglio, di percorrere $C$ in entrambi i versi e di tornare lungo un altro cammino del ventaglio.

::: figure fig:ham-chvatal-erdos {fig=d3-ham-chvatal-erdos width=0.6}
La dimostrazione del @thm:ham-chvatal-erdos con $k = 3$. Il ciclo $C$ è la circonferenza e $x$ le sta fuori. Tre cammini del ventaglio uniscono $x$ a $u_1, u_2, u_3$, e i cerchietti vuoti sono i vertici successivi lungo $C$ in senso orario. Se l'arco tratteggiato fosse presente, il ciclo $x$, $u_1$, all'indietro lungo $C$ fino a $u_2^+$, $u_1^+$, lungo $C$ fino a $u_2$, $x$ sarebbe più lungo di $C$.
:::

Il teorema è ottimale. Il grafo $K_{k,k+1}$ ha $\kappa = k$ e $\alpha = k + 1$ e non è hamiltoniano. Il grafo di Petersen ha $\kappa = 3$ e $\alpha = 4$. Per $K_{k,k}$ entrambi i numeri valgono $k$ e il teorema garantisce un ciclo hamiltoniano. La condizione non guarda affatto ai gradi.

Il join con $K_1$ dà la versione per i cammini.

::: corollary cor:ham-path-chvatal-erdos (Cammini) {lean="none: rests on thm:ham-chvatal-erdos"}
Se $\kappa(G) \ge \alpha(G) - 1$, allora $G$ è tracciabile.
:::

::: proof
Se $G$ ha un solo vertice, è tracciabile. Altrimenti sia $G' = G \vee K_1$, con il nuovo vertice $y$. Ogni insieme separante di $G'$ contiene $y$, poiché $y$ è adiacente a tutti gli altri vertici, e separa $G$ quando si toglie $y$. Quindi $\kappa(G') \ge \kappa(G) + 1$, e questo vale anche quando $G'$ è completo. Un insieme indipendente di $G'$ con due o più vertici non contiene $y$, quindi $\alpha(G') = \alpha(G)$. Perciò $\kappa(G') \ge \alpha(G')$ e $G'$ ha almeno tre vertici. Per il @thm:ham-chvatal-erdos, $G'$ è hamiltoniano, e la @prop:ham-traceable conclude la dimostrazione.
:::

Il test `examples/D3/hamilton` verifica il @thm:ham-chvatal-erdos su grafi casuali. Calcola $\kappa$ con il programma del flusso del Capitolo 1 e $\alpha$ con una ricerca, e trova oltre 200 grafi con $\kappa \ge \alpha$, tutti hamiltoniani.

::: check chk:ham-chvatal-erdos
1. Calcola $\kappa$ e $\alpha$ per il ciclo $C_n$, la ruota $W_n$ (un ciclo $C_n$ e un vertice unito a tutti i suoi vertici) e il cubo $Q_3$. Dove si applica il teorema?
2. Perché nella dimostrazione i vertici $u_i^+$ sono diversi da $x$?
3. Il grafo di Petersen ha un cammino hamiltoniano. Quale enunciato di questa sezione lo dimostra?
:::
