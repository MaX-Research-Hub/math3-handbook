---
title: Il teorema di Kőnig
source: content/D1-discrete-mathematics/12-matchings/03-konig-theorem.md
source_hash: "ee03331e"
translator: agent
reviewed_by: ""
---

## Accoppiamenti e coperture nei grafi bipartiti

Nella @sec:matchings-covers abbiamo visto che $\nu(G) \le \beta(G)$ per ogni grafo, e che i due numeri differiscono per i cicli dispari. Per i grafi bipartiti coincidono. Kőnig dimostrò questo risultato nel 1931 [@konig1931], ed Egerváry diede una versione con pesi nello stesso anno [@egervary1931].

::: theorem thm:konig (Teorema di Kőnig)
In un grafo bipartito $G$ la dimensione massima di un accoppiamento è uguale alla dimensione minima di una copertura di vertici: $\nu(G) = \beta(G)$.
:::

::: lean thm:konig
:::

La @fig:konig-cover mostra entrambi gli oggetti per il grafo della @fig:matching. La dimostrazione che segue deduce il teorema dal @thm:hall. Siano $X$ e $Y$ i lati di $G$, e sia
$$ d = \max_{S \subseteq X} \bigl( \lvert S \rvert - \lvert N(S) \rvert \bigr) , $$
la [carenza]{.idx} massima di un insieme. L'insieme vuoto dà $0$, quindi $d \ge 0$, e la condizione di Hall dice esattamente che $d = 0$.

::: figure fig:konig-cover {fig=d1-konig-cover width=0.75}
Nel primo riquadro: un accoppiamento con quattro archi nel grafo della @fig:matching. Nel secondo: la copertura di vertici $\{x_1, x_3, y_1, y_3\}$, con quattro vertici. Per la @prop:match-weak-duality ciascuno dimostra che l'altro è ottimo.
:::

::: proof
Troviamo prima una copertura di vertici con $\lvert X \rvert - d$ vertici. Sia $S_0 \subseteq X$ un insieme con $\lvert S_0 \rvert - \lvert N(S_0) \rvert = d$, e sia $C = (X \setminus S_0) \cup N(S_0)$. Un arco $xy$ con $x \in S_0$ ha $y \in N(S_0)$, e un arco con $x \notin S_0$ ha $x \in C$. Quindi $C$ è una copertura di vertici, e $\lvert C \rvert = \lvert X \rvert - \lvert S_0 \rvert + \lvert N(S_0) \rvert = \lvert X \rvert - d$.

Troviamo poi un accoppiamento con $\lvert X \rvert - d$ archi. Aggiungi $d$ nuovi vertici a $Y$, ciascuno adiacente a tutti i vertici di $X$, e chiama il nuovo grafo $G'$. Un insieme non vuoto $S \subseteq X$ ha $\lvert N(S) \rvert + d \ge \lvert S \rvert$ vicini in $G'$, per la scelta di $d$. Quindi per il @thm:hall, $G'$ ha un accoppiamento che copre $X$. Al più $d$ dei suoi archi terminano in vertici nuovi. Gli altri archi, almeno $\lvert X \rvert - d$ di essi, formano un accoppiamento di $G$.

Quindi $\beta(G) \le \lvert X \rvert - d \le \nu(G)$. Insieme a $\nu(G) \le \beta(G)$ della @prop:match-weak-duality, tutti e tre i numeri sono uguali.
:::

La dimostrazione dà una formula per la dimensione di un accoppiamento massimo, la [forma con la carenza]{.idx} del teorema di Hall:
$$ \nu(G) = \lvert X \rvert - \max_{S \subseteq X} \bigl( \lvert S \rvert - \lvert N(S) \rvert \bigr) . $$ {#eq:match-defect}
Nella @fig:hall-violator l'insieme $S = \{x_2, x_4, x_5\}$ ha carenza $3 - 2 = 1$, quindi $\nu(G) = 5 - 1 = 4$, e la copertura della dimostrazione è $(X \setminus S) \cup N(S) = \{x_1, x_3, y_1, y_3\}$, la copertura della @fig:konig-cover.

## Rette in una tabella

Kőnig enunciò il teorema per tabelle di zeri e uni. Scrivi un grafo bipartito come una tabella con una riga per ogni vertice di $X$ e una colonna per ogni vertice di $Y$, con 1 nella cella $(x, y)$ quando $xy$ è un arco. Un accoppiamento è un insieme di uni, mai due sulla stessa riga o sulla stessa colonna. Una copertura di vertici è un insieme di righe e colonne, dette rette, che contengono tutte le uni.

::: example ex:match-lines (Uni e rette)
Il grafo della @fig:matching dà la tabella
$$ \begin{bmatrix} 1 & 1 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 0 & 1 & 1 \\ 1 & 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 & 0 \end{bmatrix} . $$
Gli uni nelle celle $(1, 2)$, $(2, 3)$, $(3, 4)$ e $(4, 1)$ si trovano in righe e colonne diverse. Le righe 1 e 3 e le colonne 1 e 3 contengono tutti gli uni. Per il @thm:konig cinque uni non possono trovarsi in righe e colonne tutte diverse, poiché quattro rette bastano.
:::

Il teorema dice: il numero massimo di uni, mai due sulla stessa retta, è uguale al numero minimo di rette che contengono tutte le uni. È il primo di molti teoremi in cui un impacchettamento massimo ha la dimensione di una copertura minima. Un altro è il teorema sui flussi e sui tagli nelle reti, in un volume successivo.

::: pitfall pit:match-konig-bipartite (Kőnig richiede un grafo bipartito)
Nel triangolo $K_3$ un accoppiamento ha un arco, ma una copertura di vertici richiede due vertici. La dimostrazione qui sopra non funziona perché il triangolo non ha due lati $X$ e $Y$. Per i grafi che non sono bipartiti, la @sec:tutte-theorem dà una condizione diversa.
:::

::: check chk:match-konig
1. Calcola $\nu(K_{m,n})$ e una copertura di vertici della stessa dimensione.
2. Trova un accoppiamento massimo e una copertura di vertici minima del cammino $P_6$.
3. Il grafo del cubo $Q_3$ è bipartito e 3-regolare. Calcola $\nu(Q_3)$ e $\beta(Q_3)$.
:::
