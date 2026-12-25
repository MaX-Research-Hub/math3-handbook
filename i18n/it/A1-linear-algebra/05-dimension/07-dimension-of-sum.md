---
title: La dimensione di una somma
source: content/A1-linear-algebra/05-dimension/07-dimension-of-sum.md
source_hash: "708c36ed"
translator: agent
reviewed_by: ""
---

La @sec:subspace-sums ha costruito la somma $U + W$ e l'intersezione $U \cap W$ di due sottospazi. In $\mathbb{R}^3$ due piani diversi per $\mathbf{0}$ si incontrano sempre in una retta, come nella @fig:intersection-planes, e la loro somma è tutto $\mathbb{R}^3$. Due rette per $\mathbf{0}$ possono non incontrarsi fuori da $\mathbf{0}$. La dimensione spiega la differenza: un conteggio di dimensioni obbliga i piani a incontrarsi.

::: theorem thm:dimension-of-sum (Dimensione di una somma)
Siano $U$ e $W$ sottospazi di uno spazio vettoriale $V$ di dimensione finita. Allora
$$ \dim (U + W) + \dim (U \cap W) = \dim U + \dim W . $$
:::

::: proof
Il sottospazio $U \cap W$ ha una base $\mathbf{z}_1, \dots, \mathbf{z}_k$, per la @prop:subspace-dimension e il @thm:basis-exists. È linearmente indipendente in $U$, quindi si estende a una base $\mathbf{z}_1, \dots, \mathbf{z}_k, \mathbf{u}_1, \dots, \mathbf{u}_p$ di $U$. Allo stesso modo si estende a una base $\mathbf{z}_1, \dots, \mathbf{z}_k, \mathbf{w}_1, \dots, \mathbf{w}_q$ di $W$. Quindi $\dim (U \cap W) = k$, $\dim U = k + p$ e $\dim W = k + q$. Mostriamo che la lista
$$ \mathbf{z}_1, \dots, \mathbf{z}_k, \ \mathbf{u}_1, \dots, \mathbf{u}_p, \ \mathbf{w}_1, \dots, \mathbf{w}_q $$
è una base di $U + W$. Allora $\dim (U + W) = k + p + q$, e la formula segue: $(k + p + q) + k = (k + p) + (k + q)$.

La lista genera $U + W$. Ogni vettore di $U + W$ è $\mathbf{u} + \mathbf{w}$ con $\mathbf{u}$ combinazione degli $\mathbf{z}_i$ e degli $\mathbf{u}_i$, e $\mathbf{w}$ combinazione degli $\mathbf{z}_i$ e dei $\mathbf{w}_i$.

La lista è linearmente indipendente. Sia
$$ a_1\mathbf{z}_1 + \dots + a_k\mathbf{z}_k + b_1\mathbf{u}_1 + \dots + b_p\mathbf{u}_p + c_1\mathbf{w}_1 + \dots + c_q\mathbf{w}_q = \mathbf{0} . $$
Il vettore $\mathbf{y} = c_1\mathbf{w}_1 + \dots + c_q\mathbf{w}_q$ sta in $W$. Per l'equazione è anche $-\sum a_i\mathbf{z}_i - \sum b_i\mathbf{u}_i$, che sta in $U$. Quindi $\mathbf{y}$ sta in $U \cap W$, e $\mathbf{y} = d_1\mathbf{z}_1 + \dots + d_k\mathbf{z}_k$ per certi coefficienti $d_i$. Allora $\sum c_i\mathbf{w}_i - \sum d_i\mathbf{z}_i = \mathbf{0}$ è una combinazione della base di $W$, quindi tutti i $c_i$ e i $d_i$ sono nulli. Ora l'equazione diventa $\sum a_i\mathbf{z}_i + \sum b_i\mathbf{u}_i = \mathbf{0}$, una combinazione della base di $U$, quindi tutti gli $a_i$ e i $b_i$ sono nulli.
:::

La formula ricorda il conteggio degli elementi dell'unione di due insiemi finiti, $|S \cup T| + |S \cap T| = |S| + |T|$. La dimostrazione è lo stesso conteggio, fatto su basi. L'analogia si ferma a tre sottospazi: la formula per tre insiemi finiti non ha una versione per le dimensioni (@exr:three-lines).

Con il @thm:direct-sum-criterion il teorema dà un criterio per la somma diretta con un conteggio: la somma $U + W$ è diretta esattamente quando $\dim (U + W) = \dim U + \dim W$. Il teorema dà anche un minimo per l'intersezione. Poiché $U + W$ è contenuto in $V$, si ha $\dim (U + W) \le \dim V$ per la @prop:subspace-dimension, e quindi
$$ \dim (U \cap W) \ge \dim U + \dim W - \dim V . $$ {#eq:intersection-bound}
Per due piani in $\mathbb{R}^3$ il minimo è $2 + 2 - 3 = 1$, quindi si incontrano almeno in una retta. Per due rette in $\mathbb{R}^3$ il minimo è $1 + 1 - 3 < 0$, e non dice nulla.

## Esempi in quattro dimensioni

In $\mathbb{R}^4$ l'occhio non può verificare le risposte, e la formula fa il lavoro.

::: example ex:sum-r4 (Sottospazi di $\mathbb{R}^4$)
1. Due piani in $\mathbb{R}^4$ possono incontrarsi solo in $\mathbf{0}$. I piani $U = \operatorname{span}(\mathbf{e}_1, \mathbf{e}_2)$ e $W = \operatorname{span}(\mathbf{e}_3, \mathbf{e}_4)$ hanno $U \cap W = \{\mathbf{0}\}$, quindi $\dim (U + W) = 4$, e $\mathbb{R}^4 = U \oplus W$.
2. Due sottospazi di dimensione 3 in $\mathbb{R}^4$ si incontrano almeno in un piano, per l'@eq:intersection-bound: $3 + 3 - 4 = 2$. Prendiamo $U$ dato da $x_1 + x_2 + x_3 + x_4 = 0$ e $W$ dato da $x_1 = x_2$. Il vettore $(1, 1, 0, 0)$ sta in $W$ e non in $U$, quindi $U + W$ è più grande di $U$, e per la @prop:subspace-dimension è $\mathbb{R}^4$. Quindi $\dim (U \cap W) = 3 + 3 - 4 = 2$. Un controllo diretto: l'intersezione è data da $x_1 = x_2$ e $2x_1 + x_3 + x_4 = 0$, con le due variabili libere $x_1$ e $x_3$.
3. Sia $U$ generato da $\mathbf{u}_1 = (1, 0, 1, 0)$ e $\mathbf{u}_2 = (0, 1, 0, 1)$, e $W$ da $\mathbf{w}_1 = (1, 1, 0, 0)$ e $\mathbf{w}_2 = (0, 0, 1, 1)$. Entrambi sono piani. Il vettore $(1, 1, 1, 1)$ è $\mathbf{u}_1 + \mathbf{u}_2$ e anche $\mathbf{w}_1 + \mathbf{w}_2$, quindi appartiene a entrambi, e l'intersezione è almeno una retta. Il paragrafo successivo trova che è esattamente questa retta.
:::

Per sottospazi di $\mathbb{R}^m$ dati da liste generatrici, il teorema diventa un calcolo. Siano le colonne di $A$ una base di $U$ e le colonne di $B$ una base di $W$. Allora $U + W$ è lo spazio delle colonne della matrice a blocchi $[\,A \ B\,]$, quindi $\dim (U + W) = \operatorname{rank} [\,A \ B\,]$. Un vettore di $U \cap W$ è $A\mathbf{x} = B\mathbf{y}$, cioè una soluzione di $[\,A \ B\,]\begin{bmatrix} \mathbf{x} \\ -\mathbf{y} \end{bmatrix} = \mathbf{0}$. Nel punto 3 dell'esempio,
$$ [\,A \ B\,] = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 \\ 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & -1 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
Il rango è 3, quindi $\dim (U + W) = 3$ e $\dim (U \cap W) = 2 + 2 - 3 = 1$. L'intersezione è la retta per $(1, 1, 1, 1)$. La soluzione speciale $(-1, -1, 1, 1)$ dà $\mathbf{x} = (-1, -1)$ e $\mathbf{y} = (-1, -1)$, e $A\mathbf{x} = -(1, 1, 1, 1)$ è un punto di quella retta.

Questo calcolo è un caso di un fatto generale. Quando le colonne di $A$ e di $B$ sono linearmente indipendenti, l'applicazione da $N([\,A \ B\,])$ a $U \cap W$ che manda $(\mathbf{x}, -\mathbf{y})$ in $A\mathbf{x}$ è una corrispondenza biunivoca che rispetta somme e multipli. Quindi $\dim (U \cap W) = \dim N([\,A \ B\,])$, e l'@eq:dim-column-null dà di nuovo il teorema per questo caso: $\dim (U + W) + \dim (U \cap W) = \operatorname{rank} [\,A \ B\,] + \dim N([\,A \ B\,])$, che è il numero di colonne $\dim U + \dim W$.

La libreria Lean di questo libro enuncia il @thm:dimension-of-sum con il `finrank` di Mathlib, dove `U ⊔ W` è la somma e `U ⊓ W` è l'intersezione, e lo dimostra con `Submodule.finrank_sup_add_finrank_inf_eq`. L'@exr:dimension-of-sum-proof chiede la dimostrazione del testo in Lean.

::: lean thm:dimension-of-sum
:::

::: check chk:dimension-of-sum
1. I sottospazi $U$ e $W$ di $\mathbb{R}^5$ hanno ciascuno dimensione 3. Quanto può valere $\dim (U \cap W)$?
2. Due sottospazi di dimensione 4 in $\mathbb{R}^6$ possono incontrarsi solo in $\mathbf{0}$?
3. $U$ e $W$ sono sottospazi di $\mathbb{R}^4$ con $\dim U = 2$, $\dim W = 3$ e $U \cap W = \{\mathbf{0}\}$. È possibile?
:::
