---
title: Il teorema di Hall
source: content/D1-discrete-mathematics/12-matchings/02-hall-theorem.md
source_hash: "b9df5255"
translator: agent
reviewed_by: ""
---

## La condizione

Sia $G$ un grafo bipartito con vertici $X$ e $Y$. Per un insieme $S \subseteq X$, indichiamo con $N(S)$ l'insieme dei vertici adiacenti ad almeno un vertice di $S$. Se un accoppiamento copre $X$, assegna a ogni vertice di $S$ un partner distinto in $N(S)$, quindi
$$ \lvert N(S) \rvert \ge \lvert S \rvert \quad \text{per ogni } S \subseteq X . $$ {#eq:match-hall-condition}
Questa è la [condizione di Hall]{.idx}. Nella @fig:hall-violator non è soddisfatta: tre vertici di $X$ hanno in tutto solo due vicini.

::: figure fig:hall-violator {fig=d1-hall-violator width=0.45}
Il grafo della @fig:matching. L'insieme $S = \{x_2, x_4, x_5\}$ ha intorno $N(S) = \{y_1, y_3\}$, con solo due elementi. Qualsiasi accoppiamento lascia libero un vertice di $S$.
:::

Hall dimostrò nel 1935 che la condizione è anche sufficiente [@hall1935]. La dimostrazione che segue, per induzione, è quella pubblicata da Halmos e Vaughan nel 1950 [@halmos1950].

::: theorem thm:hall (Teorema di Hall)
Un grafo bipartito con vertici $X$ e $Y$ ammette un accoppiamento che copre $X$ se e solo se $\lvert N(S) \rvert \ge \lvert S \rvert$ per ogni $S \subseteq X$.
:::

::: proof
Abbiamo già mostrato che la condizione è necessaria. Per il viceversa usiamo l'induzione forte su $\lvert X \rvert$. Se $\lvert X \rvert = 1$, il vertice di $X$ ha un vicino e quell'arco è l'accoppiamento. Supponi $\lvert X \rvert \ge 2$ e che valga l'@eq:match-hall-condition. Ci sono due casi.

Caso 1: $\lvert N(S) \rvert \ge \lvert S \rvert + 1$ per ogni insieme $S$ con $\emptyset \ne S \subsetneq X$. Scegli $x \in X$ e un vicino $y$ di $x$, ed elimina entrambi da $G$. Nel grafo più piccolo un insieme non vuoto $S \subseteq X \setminus \{x\}$ ha perso al massimo il vicino $y$, quindi conserva almeno $\lvert S \rvert + 1 - 1 = \lvert S \rvert$ vicini. Per induzione il grafo più piccolo ammette un accoppiamento che copre $X \setminus \{x\}$. Con l'arco $xy$ si copre $X$.

Caso 2: esiste un insieme $S_0$ con $\emptyset \ne S_0 \subsetneq X$ tale che $\lvert N(S_0) \rvert = \lvert S_0 \rvert$. Sia $G_1$ il grafo su $S_0 \cup N(S_0)$ con gli archi di $G$ tra questi insiemi. I vicini di un insieme $S \subseteq S_0$ appartengono tutti a $N(S_0)$, quindi $G_1$ soddisfa la condizione di Hall e per induzione ammette un accoppiamento $M_1$ che copre $S_0$. Sia $G_2$ il grafo su $(X \setminus S_0) \cup (Y \setminus N(S_0))$ con gli archi di $G$ fra questi insiemi. Per $T \subseteq X \setminus S_0$, l'intorno di $T$ in $G_2$ è $N(T) \setminus N(S_0)$, e
$$ \lvert N(T) \setminus N(S_0) \rvert = \lvert N(T \cup S_0) \rvert - \lvert N(S_0) \rvert \ge \lvert T \rvert + \lvert S_0 \rvert - \lvert S_0 \rvert = \lvert T \rvert . $$
Quindi $G_2$ soddisfa la condizione di Hall e per induzione ammette un accoppiamento $M_2$ che copre $X \setminus S_0$. I grafi $G_1$ e $G_2$ non hanno vertici in comune, quindi $M_1 \cup M_2$ è un accoppiamento. Ricopre $X$.
:::

::: lean thm:hall
:::

Il teorema si racconta spesso come una storia di matrimoni. Ciascuna donna di un gruppo conosce alcuni uomini, e tutte le donne possono sposare uomini che conoscono esattamente quando $k$ donne qualsiasi, per ogni $k$, conoscono in tutto almeno $k$ uomini. Hall lo enunciò per famiglie di insiemi. Gli insiemi $A_1, \dots, A_n$ hanno [rappresentanti distinti]{.idx} quando esistono elementi $a_i \in A_i$ con $a_i \ne a_j$ per $i \ne j$. Ciò avviene se e solo se l'unione di $k$ insiemi qualsiasi, per ogni $k$, ha almeno $k$ elementi. Questo è il @thm:hall per il grafo che unisce $i$ agli elementi di $A_i$.

::: pitfall pit:match-hall-all-sets (Bisogna controllare tutti gli insiemi)
La condizione di Hall riguarda tutti i $2^{\lvert X \rvert}$ sottoinsiemi di $X$, non solo i singoli vertici e non solo $X$ stesso. Nella @fig:hall-violator ogni vertice di $X$ ha un vicino e $\lvert N(X) \rvert = 5 = \lvert X \rvert$, ma l'insieme $S$ non la soddisfa. Controllare tutti i sottoinsiemi richiede troppo tempo per un grafo grande; la @sec:augmenting-paths trova o un accoppiamento che copre $X$ o un insieme che viola la condizione, in tempo polinomiale.
:::

## Grafi regolari

::: corollary cor:match-regular (Grafi bipartiti regolari)
Sia $k \ge 1$. Ogni grafo bipartito $k$-regolare ammette un accoppiamento perfetto.
:::

::: proof
Siano $X$ e $Y$ i due lati. Ogni arco ha un estremo in $X$, quindi il grafo ha $k \lvert X \rvert$ archi, e nello stesso modo $k \lvert Y \rvert$ archi. Quindi $\lvert X \rvert = \lvert Y \rvert$. Sia $S \subseteq X$. I $k \lvert S \rvert$ archi incidenti ai vertici di $S$ hanno tutti l'altro estremo in $N(S)$, e i vertici di $N(S)$ hanno in totale solo $k \lvert N(S) \rvert$ archi. Quindi $k \lvert S \rvert \le k \lvert N(S) \rvert$, e la condizione di Hall è soddisfatta. L'accoppiamento che copre $X$ copre anche $Y$, poiché $\lvert X \rvert = \lvert Y \rvert$.
:::

::: lean cor:match-regular
:::

Tolto un accoppiamento perfetto, resta un grafo bipartito $(k-1)$-regolare. Gli archi di un grafo bipartito $k$-regolare si decompongono quindi in $k$ accoppiamenti perfetti. Ciò fu dimostrato da Kőnig nel 1916.

## Rettangoli latini

Un [quadrato latino]{.idx} di ordine $n$ è una tabella $n \times n$ con i simboli $1, \dots, n$ in cui ogni simbolo compare una volta in ogni riga e una volta in ogni colonna. Un [rettangolo latino]{.idx} è una tabella di $r \le n$ righe in cui nessun simbolo compare due volte in una colonna. Un rettangolo latino si può sempre estendere a un quadrato latino?

Colleghiamo ogni colonna $j$ ai simboli che non compaiono ancora nella colonna $j$, come nella @fig:latin-rectangle. Una colonna contiene $r$ simboli, quindi ne manca $n - r$. Un simbolo compare una volta in ogni riga, quindi si trova in $r$ colonne e manca in $n - r$ colonne. Il grafo è quindi bipartito e $(n - r)$-regolare. Per $r < n$, il @cor:match-regular garantisce un accoppiamento perfetto, e il partner della colonna $j$ può occupare la colonna $j$ di una nuova riga. La nuova riga usa ogni simbolo una volta sola e non ripete alcun simbolo in una colonna. Passo dopo passo il rettangolo diventa un quadrato (@exr:match-latin-square).

::: figure fig:latin-rectangle {fig=d1-latin-rectangle width=0.8}
Nel primo riquadro: un rettangolo latino con le righe $1\,2\,3\,4\,5$ e $3\,1\,4\,5\,2$, e una nuova terza riga $2\,3\,5\,1\,4$. Nel secondo: la colonna $c_j$ è collegata ai tre simboli che mancano nella colonna $j$. Il grafo è 3-regolare e l'accoppiamento perfetto colorato dà la nuova riga.
:::

::: check chk:match-hall
1. Trova un insieme $S \subseteq X$ di quattro elementi con $\lvert N(S) \rvert < \lvert S \rvert$ nella @fig:hall-violator.
2. Sia $X = \{a, b, c\}$ e $Y = \{1, 2, 3\}$, con $N(a) = \{1, 2\}$, $N(b) = \{2, 3\}$ e $N(c) = \{1, 3\}$. Mostra con il @cor:match-regular che il grafo ammette un accoppiamento perfetto, e trovane due.
3. Da' un esempio di grafo bipartito con $\lvert X \rvert = \lvert Y \rvert = 3$ in cui ogni vertice ha grado almeno 1, ma che non ha accoppiamento perfetto.
:::
