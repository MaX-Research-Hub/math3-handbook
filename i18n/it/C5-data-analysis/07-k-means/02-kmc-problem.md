---
title: Il problema k-means
source: content/C5-data-analysis/07-k-means/02-kmc-problem.md
source_hash: "b8beb152"
translator: agent
reviewed_by: ""
---

Un buon cluster ha i suoi punti vicini al centro. Il problema k-means traduce questa idea in un numero da rendere piccolo.

::: definition def:kmc-objective (Il problema k-means)
Siano $x_1, \dots, x_n \in \mathbb{R}^p$ e $1 \le k \le n$. Per un insieme non vuoto $C$ di indici, la media è $\bar x_C = \frac{1}{|C|} \sum_{i \in C} x_i$, e
$$ W(C) = \sum_{i \in C} \lVert x_i - \bar x_C \rVert^2 , $$
con $W(\emptyset) = 0$. La **somma dei quadrati entro i cluster** di una partizione $\mathcal{C} = \{C_1, \dots, C_k\}$ in al più $k$ cluster è $W(\mathcal{C}) = W(C_1) + \dots + W(C_k)$. Per i centri $M = (m_1, \dots, m_k)$ di $\mathbb{R}^p$ scriviamo anche
$$ W(\mathcal{C}, M) = \sum_{j=1}^{k} \sum_{i \in C_j} \lVert x_i - m_j \rVert^2 . $$
Il **problema k-means** consiste nel trovare una partizione in al più $k$ cluster con il valore minimo $W_k$ di $W(\mathcal{C})$.
:::

::: lean def:kmc-objective
:::

Ammettiamo cluster vuoti, così le etichette $\ell_i \in \{1, \dots, k\}$ danno sempre una partizione. Questo non cambia $W_k$, poiché dividere un cluster non aumenta mai $W$, come vedremo di seguito.

## La media è il centro migliore

::: proposition prop:kmc-mean (La media minimizza la somma dei quadrati)
Siano $y_1, \dots, y_m \in \mathbb{R}^p$ con media $\bar y$. Per ogni $c \in \mathbb{R}^p$,
$$ \sum_{i=1}^{m} \lVert y_i - c \rVert^2 = \sum_{i=1}^{m} \lVert y_i - \bar y \rVert^2 + m \lVert \bar y - c \rVert^2 . $$ {#eq:kmc-mean}
Quindi $c = \bar y$ è l'unico punto in cui la somma a sinistra è minima.
:::

::: proof
Scrivi $y_i - c = (y_i - \bar y) + (\bar y - c)$ e sviluppa il quadrato:
$$ \lVert y_i - c \rVert^2 = \lVert y_i - \bar y \rVert^2 + 2 (\bar y - c)^{\mathsf T} (y_i - \bar y) + \lVert \bar y - c \rVert^2 . $$
Somma su $i$. I termini intermedi danno $2 (\bar y - c)^{\mathsf T} \sum_i (y_i - \bar y) = 0$, poiché $\sum_i y_i = m \bar y$. Questa è l'@eq:kmc-mean. Il suo ultimo termine è positivo per $c \ne \bar y$.
:::

::: lean prop:kmc-mean
:::

Questa è l'identità della varianza, $E(Y - c)^2 = \operatorname{Var} Y + (EY - c)^2$, per la legge uniforme sui punti. In questo capitolo serve tre volte.

Primo, la somma dei quadrati di un cluster dipende solo dalle distanze al suo interno. Ponendo $c = x_l$ nell'@eq:kmc-mean per i punti di $C$, si ottiene $\sum_{i \in C} \lVert x_i - x_l \rVert^2 = W(C) + |C| \lVert \bar x_C - x_l \rVert^2$. Sommando su $l \in C$ si ottiene $2 |C| W(C)$, quindi
$$ W(C) = \frac{1}{2 |C|} \sum_{i \in C} \sum_{l \in C} \lVert x_i - x_l \rVert^2 . $$ {#eq:kmc-pairs}
Le distanze al quadrato si ottengono dalla matrice di Gram per il @thm:dmx-gram-distance. Quindi un programma può calcolare $W$ a partire da una matrice di distanze euclidee al quadrato, senza bisogno dei punti.

Secondo, la somma totale dei quadrati si scompone. Sia $\bar x$ la media di tutti i punti e $T = \sum_i \lVert x_i - \bar x \rVert^2 = (n - 1) \operatorname{tr} S$ con la covarianza campionaria $S$. Ponendo $c = \bar x$ nell'@eq:kmc-mean per ogni cluster e sommando:
$$ T = W(\mathcal{C}) + B(\mathcal{C}) , \qquad B(\mathcal{C}) = \sum_{j=1}^{k} |C_j| \, \lVert \bar x_{C_j} - \bar x \rVert^2 . $$ {#eq:kmc-total}
Il totale $T$ non dipende dalla partizione. Quindi la partizione con $W$ minimo è anche quella le cui medie si trovano più lontano da $\bar x$, pesate per le dimensioni dei cluster. Per i pinguini standardizzati $T = 341 \cdot 4 = 1364$. I cluster della @fig:kmc-opening hanno $W = 378.28$ e $B = 985.72$, quindi rappresentano il 72.3 per cento del totale.

Terzo, ponendo $c = \bar x_{A \cup B}$ nell'@eq:kmc-mean per i punti di $A$ e per quelli di $B$, due insiemi disgiunti, si ottiene $W(A \cup B) \ge W(A) + W(B)$. Quindi dividere un cluster non aumenta mai $W$, e $W_1 \ge W_2 \ge \dots \ge W_n = 0$.

## La partizione migliore per centri dati

::: definition def:kmc-voronoi (Celle e partizione di Voronoi)
Siano $M = (m_1, \dots, m_k)$ centri in $\mathbb{R}^p$. La **cella di Voronoi** di $m_j$ è
$$ V_j = \{ x \in \mathbb{R}^p : \lVert x - m_j \rVert \le \lVert x - m_l \rVert \text{ for } l = 1, \dots, k \} . $$
La **partizione di Voronoi** dei punti per $M$ assegna $x_i$ al cluster $C_j$ con il più piccolo $j$ tale che $x_i \in V_j$. Quindi ogni punto viene assegnato al centro più vicino, con l'indice minore in caso di parità. Scrivi
$$ \varphi(M) = \sum_{i=1}^{n} \min_{1 \le j \le k} \lVert x_i - m_j \rVert^2 . $$ {#eq:kmc-phi}
:::

::: lean def:kmc-voronoi
:::

La disuguaglianza $\lVert x - m_j \rVert^2 \le \lVert x - m_l \rVert^2$ si scrive $2 (m_l - m_j)^{\mathsf T} x \le \lVert m_l \rVert^2 - \lVert m_j \rVert^2$. Per $m_l \ne m_j$ questo è un semispazio chiuso, delimitato dall'iperpiano dei punti equidistanti da $m_j$ e $m_l$. Quindi $V_j$ è un'intersezione di al più $k - 1$ semispazi, un poliedro convesso. Nel piano i bordi delle celle giacciono sugli assi dei segmenti che uniscono le coppie di centri, come nella @fig:kmc-voronoi.

::: figure fig:kmc-voronoi {fig=c5-kmc-voronoi width=0.8}
Sessanta punti uniformi in un rettangolo e le celle di Voronoi dei tre centri $c_1 = (1.5, 1)$, $c_2 = (4.5, 1.5)$ e $c_3 = (2.5, 3.2)$, disegnati come punti grandi. Ogni punto ha il segno della sua cella, e le celle contengono 20, 25 e 15 punti. I quadrati vuoti sono le medie dei punti di ogni cella. Il costo rispetto ai centri è $W(\mathcal{C}, M) = 89.59$, e rispetto alle medie scende a $W(\mathcal{C}) = 81.07$.
:::

::: proposition prop:kmc-voronoi (La partizione di Voronoi è la migliore per centri dati)
Siano $M = (m_1, \dots, m_k)$ centri.

1. Ogni partizione $\mathcal{C}$ in al più $k$ cluster soddisfa $W(\mathcal{C}, M) \ge \varphi(M)$, con uguaglianza per la partizione di Voronoi di $M$.
2. Il valore minimo di $\varphi$ su tutti gli $M \in (\mathbb{R}^p)^k$ è $W_k$, e le medie dei cluster di una partizione ottimale lo raggiungono.
:::

::: proof
Per la parte 1, confronta i termini per un singolo punto. Se $x_i$ appartiene a $C_j$, il suo termine in $W(\mathcal{C}, M)$ è $\lVert x_i - m_j \rVert^2 \ge \min_l \lVert x_i - m_l \rVert^2$, il suo termine in $\varphi(M)$. La partizione di Voronoi assegna ogni punto al centro più vicino, quindi tutti i termini coincidono.

Per la parte 2, sia $\mathcal{C}$ una qualsiasi partizione e sia $M$ l'insieme delle medie dei suoi cluster, con un punto qualsiasi per un cluster vuoto. Allora $W(\mathcal{C}) = W(\mathcal{C}, M) \ge \varphi(M)$ per la parte 1. Quindi per una partizione ottimale $W_k \ge \varphi(M)$. Ora sia $M$ un insieme qualsiasi di centri e $\mathcal{V}$ la loro partizione di Voronoi. Per la parte 1 e la @prop:kmc-mean, applicata a ogni cluster,
$$ \varphi(M) = W(\mathcal{V}, M) \ge W(\mathcal{V}) \ge W_k . $$
Entrambe le disuguaglianze insieme danno $\min_M \varphi(M) = W_k$, raggiunto dalle medie di una partizione ottimale.
:::

::: lean prop:kmc-voronoi
:::

Nella @fig:kmc-voronoi i centri non sono le medie delle loro celle, e spostarli sulle medie riduce il costo da 89.59 a 81.07. I nuovi centri hanno nuove celle, e alcuni punti cambiano cella. La @sec:kmc-lloyd ripete i due passi finché non cambia più nulla.

## L'intero problema è difficile

Dasgupta ha dimostrato che il problema k-means con $k = 2$ è NP-difficile quando la dimensione $p$ fa parte dell'input [@dasgupta2008]. Aloise, Deshpande, Hansen e Popat hanno dato una breve dimostrazione dello stesso fatto [@aloise2009]. Quindi non si conosce alcun programma che calcoli $W_2$ in tempo polinomiale in $n$ e $p$ per tutti i dati.

Alcuni casi particolari sono facili. Sulla retta, $p = 1$, ogni cella di Voronoi è un intervallo, quindi un cluster ottimale è un gruppo di punti consecutivi sulla retta. La programmazione dinamica sui punti ordinati trova quindi $W_k$ in $O(k n^2)$ operazioni.

::: check chk:kmc-problem
1. Tre punti sulla retta si trovano in 0, 1 e 5. Calcola $W$ della partizione $\{0, 1\}, \{5\}$ in due modi, per la media e per l'@eq:kmc-pairs.
2. Dimostra che $W(\mathcal{C})$ non cambia quando tutti i punti si spostano dello stesso vettore, e che viene moltiplicato per $a^2$ quando tutti i punti vengono moltiplicati per un numero $a$.
3. Due centri sono $m_1 = (0, 0)$ e $m_2 = (2, 0)$. Descrivi le loro celle di Voronoi e indica dove va il punto $(1, 5)$.
:::
