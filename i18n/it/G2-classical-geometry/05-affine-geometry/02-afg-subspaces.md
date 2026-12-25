---
title: Sottispazi affini
source: content/G2-classical-geometry/05-affine-geometry/02-afg-subspaces.md
source_hash: "1d199b7c"
translator: agent
reviewed_by: ""
---

Una retta è un punto insieme a una direzione. In questa sezione $\mathcal{A}$ è uno spazio affine su $V$, e un sottospazio di $V$ è un [[subspace|sottospazio]] nel senso di A1.

::: definition def:afg-affine-subspace (Sottospazio affine)
Un **sottospazio affine** di $\mathcal{A}$ è un insieme
$$ S = P + W = \{ P + w : w \in W \} , $$
dove $P$ è un punto e $W$ è un sottospazio di $V$. Lo spazio $W$ è la direzione di $S$, e $\dim S = \dim W$. Un sottospazio affine di dimensione $0$, $1$ o $2$ è un punto, una retta o un piano. Se $\dim \mathcal{A} = n$, un sottospazio affine di dimensione $n - 1$ è un [iperpiano]{.idx}.
:::

::: lean def:afg-affine-subspace
:::

La direzione $W$ è l'insieme delle differenze $Q - R$ con $Q, R \in S$. Le soluzioni di $Mx = b$ formano un sottospazio affine di $F^n$ con direzione $\{ x : Mx = 0 \}$, se esistono.

::: proposition prop:afg-subspace-combinations (Sottospazi e combinazioni)
Un insieme non vuoto $S$ di punti è un sottospazio affine esattamente quando contiene ogni combinazione affine di ogni lista finita di suoi punti.
:::

::: proof
Sia $S = P + W$ e $X_i = P + w_i$. Se $\sum_i \lambda_i = 1$, allora $\sum_i \lambda_i X_i = P + \sum_i \lambda_i w_i$ appartiene a $S$. Viceversa, supponiamo che $S$ contenga le combinazioni affini dei suoi punti, fissiamo $P \in S$ e poniamo $W = \{ Q - P : Q \in S \}$. Per $Q, R \in S$ e $t \in F$,
$$ (Q - P) + (R - P) = (Q + R - P) - P , \qquad t (Q - P) = \bigl( t Q + (1 - t) P \bigr) - P . $$
I punti $Q + R - P$ e $tQ + (1 - t)P$ sono combinazioni affini di punti di $S$, quindi entrambi i vettori appartengono a $W$. Quindi $W$ è un sottospazio, e $S = P + W$.
:::

::: lean prop:afg-subspace-combinations
:::

Quindi un'intersezione di sottospazi affini è vuota oppure è un sottospazio affine.

## Sottospazi paralleli

::: definition def:afg-parallel (Sottospazi paralleli)
Due **sottospazi affini paralleli** sono due sottospazi affini le cui direzioni $W$ e $U$ soddisfano $W \subseteq U$ oppure $U \subseteq W$.
:::

::: lean def:afg-parallel
:::

Due rette sono parallele quando hanno la stessa direzione, come $\ell$ e $m$ nella @fig:afg-parallel. Sottospazi paralleli con $W \subseteq U$ sono disgiunti o annidati: se $X$ appartiene a entrambi, allora $X + W \subseteq X + U$. Per ogni punto $Q$ passa esattamente un sottospazio affine $Q + W$ con direzione $W$. Quindi $F^2$ è un piano affine nel senso della @def:hax-affine-plane per ogni campo $F$.

::: figure fig:afg-parallel {fig=g2-afg-parallel width=0.6}
Due piani paralleli. Le rette $\ell$ e $m$ nei due piani sono parallele, e le rette $\ell$ e $n$ sono sghembe.
:::

## L'inviluppo affine e l'indipendenza affine

::: definition def:afg-span (Inviluppo affine)
L'**inviluppo affine** $\operatorname{aff} X$ di un insieme non vuoto $X$ di punti è l'intersezione di tutti i sottospazi affini che contengono $X$.
:::

::: lean def:afg-span
:::

Per la @prop:afg-subspace-combinations, $\operatorname{aff} X$ è l'insieme delle combinazioni affini di liste finite di punti di $X$. Se $X = \{ P_0, \dots, P_k \}$, allora $\operatorname{aff} X = P_0 + \operatorname{span}(P_1 - P_0, \dots, P_k - P_0)$, con lo [[span|sottospazio generato]] di A1.

::: definition def:afg-affine-independent (Indipendenza affine e basi affini)
I punti $P_0, \dots, P_k$ sono **affinemente indipendenti** se i vettori $P_1 - P_0, \dots, P_k - P_0$ sono linearmente indipendenti. Una **base affine** di $\mathcal{A}$ è una lista di punti affinemente indipendenti il cui inviluppo affine è $\mathcal{A}$.
:::

::: lean def:afg-affine-independent
:::

Se $\sum_i \lambda_i = 0$, allora $\sum_i \lambda_i P_i = \sum_{i \ge 1} \lambda_i (P_i - P_0)$. Quindi i punti sono affinemente indipendenti esattamente quando $\sum_i \lambda_i P_i = 0$ con $\sum_i \lambda_i = 0$ implica che tutti i $\lambda_i$ siano $0$, e la scelta di $P_0$ non conta. Una base affine di uno spazio di dimensione $n$ ha $n + 1$ punti, come nel @thm:afg-barycentric-unique.

## La congiungente di due sottospazi

La congiungente $S \vee T$ di due sottospazi affini è $\operatorname{aff}(S \cup T)$. Usiamo la somma $W + U$ di due sottospazi, con $\dim(W + U) = \dim W + \dim U - \dim(W \cap U)$ da A1.

::: theorem thm:afg-join-dimension (Dimensione della congiungente)
Siano $S = P + W$ e $T = Q + U$ sottospazi affini. Allora
$$ \dim (S \vee T) = \begin{cases} \dim(W + U) & \text{se } S \cap T \ne \emptyset , \\ \dim(W + U) + 1 & \text{se } S \cap T = \emptyset . \end{cases} $$
:::

::: proof
Per prima cosa, $S$ e $T$ si intersecano esattamente quando $Q - P \in W + U$. Se $X$ appartiene a entrambi, allora $Q - P = (X - P) - (X - Q)$ è in $W + U$. Se $Q - P = w - u$ con $w \in W$ e $u \in U$, allora $P + w = Q + u$ appartiene a entrambi.

Sia $D = W + U + F (Q - P)$. Mostriamo che $S \vee T = P + D$. L'insieme $P + D$ è un sottospazio affine. Contiene $S = P + W$, e contiene $T$, poiché $Q + u = P + (Q - P) + u$. Viceversa, un sottospazio affine che contiene $S$ e $T$ ha la forma $P + D'$. La sua direzione $D'$ contiene $W$, il vettore $Q - P$, e $(Q + u) - P$ per ogni $u \in U$, quindi contiene $U$ e $D'$ contiene $D$.

Quindi $\dim(S \vee T) = \dim D$, che è $\dim (W + U)$ quando $Q - P \in W + U$ e $\dim(W + U) + 1$ altrimenti.
:::

::: lean thm:afg-join-dimension
:::

::: corollary cor:afg-lines-planes (Rette e piani) {lean="none: this library has not stated it yet"}
1. Due rette in un piano affine sono uguali, parallele, o si intersecano in un punto.
2. Due piani in uno spazio affine di dimensione $3$ sono uguali, paralleli, o si intersecano in una retta.
3. In uno spazio affine di dimensione $3$, due rette che non si intersecano e non sono parallele generano tutto lo spazio.
:::

::: proof
(1) Siano $\ell$ e $m$ rette disgiunte con direzioni $W$ e $U$. Allora $\dim(W + U) + 1 \le 2$, quindi $W + U$ ha dimensione $1$, e $W = U$. (2) Lo stesso conteggio per piani disgiunti dà $W = U$. Se si intersecano e sono distinti, $\dim(W \cap U) = 2 + 2 - 3 = 1$. (3) Qui $\dim(W + U) = 2$, quindi la congiungente ha dimensione $3$.
:::

Le rette del punto (3) sono [rette sghembe]{.idx}, come $\ell$ e $n$ nella @fig:afg-parallel.

::: check chk:afg-subspaces
1. Trova la direzione e la dimensione dell'insieme delle soluzioni di $x + y + z = 1$ in $\mathbb{R}^3$.
2. I punti $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 1)$ e $(1, 1, -1)$ di $\mathbb{R}^3$ sono affinemente indipendenti?
3. La retta $\ell$ per $(0, 0, 0)$ con direzione $(1, 0, 0)$ e la retta $m$ per $(0, 1, 1)$ con direzione $(0, 1, 0)$ sono date in $\mathbb{R}^3$. Si intersecano? Qual è la dimensione di $\ell \vee m$?
:::
