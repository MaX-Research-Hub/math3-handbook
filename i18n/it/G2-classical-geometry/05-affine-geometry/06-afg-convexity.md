---
title: Insiemi convessi
source: content/G2-classical-geometry/05-affine-geometry/06-afg-convexity.md
source_hash: "532990d0"
translator: agent
reviewed_by: ""
---

In questa sezione $\mathcal{A}$ è uno spazio affine su $\mathbb{R}$ di dimensione $n$, come $\mathbb{R}^n$. Il segmento da $P$ a $Q$ è l'insieme dei punti $(1 - t) P + t Q$ con $0 \le t \le 1$.

Un insieme $C$ di punti è [convesso]{.idx sub="set"} se contiene il segmento tra due qualsiasi dei suoi punti. Una combinazione affine $\sum_i \lambda_i P_i$ con tutti i $\lambda_i \ge 0$ è una [combinazione convessa]{.idx}. Dischi, semipiani e sottospazi affini sono convessi, e l'intersezione di insiemi convessi è convessa.

::: proposition prop:afg-convex-combinations (Insiemi convessi e combinazioni)
Un insieme convesso contiene ogni combinazione convessa dei suoi punti.
:::

::: proof
Per induzione sul numero $k$ di punti. Sia $X = \sum_{i=1}^{k} \lambda_i P_i$ con $\lambda_i \ge 0$ e $\lambda_k < 1$, e sia $s = 1 - \lambda_k$. Allora $Y = \sum_{i < k} (\lambda_i / s) P_i$ è una combinazione convessa di $k - 1$ punti, quindi $Y \in C$, e $X = sY + (1 - s) P_k$ appartiene al segmento da $Y$ a $P_k$. Se $\lambda_k = 1$, allora $X = P_k$.
:::

::: lean prop:afg-convex-combinations
:::

::: definition def:afg-convex-hull (Inviluppo convesso)
L'**inviluppo convesso** $\operatorname{conv} X$ di un insieme $X$ di punti è l'intersezione di tutti gli insiemi convessi che contengono $X$.
:::

::: lean def:afg-convex-hull
:::

Per la @prop:afg-convex-combinations, $\operatorname{conv} X$ è l'insieme delle combinazioni convesse di punti di $X$. Una trasformazione affine $f$ conserva le combinazioni convesse, quindi $f(\operatorname{conv} X) = \operatorname{conv} f(X)$.

::: theorem thm:afg-caratheodory (Teorema di Carathéodory)
Ogni punto di $\operatorname{conv} X$ è una combinazione convessa di al massimo $n + 1$ punti di $X$.
:::

::: lean thm:afg-caratheodory
:::

La dimostrazione è l'@exr:afg-caratheodory. Constantin Carathéodory dimostrò il teorema nel 1907 [@caratheodory1907].

## Teorema di Radon

::: theorem thm:afg-radon (Teorema di Radon)
Ogni lista di $n + 2$ punti di $\mathcal{A}$ si può dividere in due parti i cui inviluppi convessi si intersecano.
:::

::: proof
Gli $n + 1$ vettori $X_i - X_1$, $i \ge 2$, in uno spazio di dimensione $n$ sono linearmente dipendenti, quindi $\sum_i c_i X_i = 0$ per pesi $c_i$ con somma $0$, non tutti nulli. Sia $I$ l'insieme degli $i$ con $c_i > 0$ e $J$ il resto. Entrambi sono non vuoti, e
$$ s = \sum_{i \in I} c_i = - \sum_{j \in J} c_j > 0 . $$
Spostiamo i termini di $J$ dall'altra parte e dividiamo per $s$:
$$ \sum_{i \in I} \frac{c_i}{s} X_i = \sum_{j \in J} \frac{-c_j}{s} X_j . $$
Entrambi i membri sono combinazioni convesse, quindi il loro punto comune appartiene a entrambi gli inviluppi convessi.
:::

::: lean thm:afg-radon
:::

La suddivisione del teorema è una [partizione di Radon]{.idx}. La @fig:afg-radon mostra i tre tipi di partizioni di punti nel piano.

::: figure fig:afg-radon {fig=g2-afg-radon}
Partizioni di Radon nel piano. (a) Un punto appartiene al triangolo degli altri tre. (b) Le due diagonali di un quadrilatero convesso si intersecano. (c) In un pentagono convesso, una dipendenza tra tutti e cinque i punti determina un segmento che attraversa un triangolo.
:::

## Teorema di Helly

Tre insiemi convessi nel piano possono intersecarsi a due a due senza avere un punto comune, come mostrano le strisce della @fig:afg-helly (a).

::: theorem thm:afg-helly (Teorema di Helly)
Siano $C_1, \dots, C_m$ insiemi convessi in $\mathcal{A}$ con $m \ge n + 1$. Se $n + 1$ qualsiasi di essi hanno un punto comune, allora tutti gli $m$ hanno un punto comune.
:::

::: proof
Per induzione su $m$. Per $m = n + 1$ l'enunciato coincide con l'ipotesi. Sia $m \ge n + 2$ e supponiamo che l'enunciato valga per $m - 1$ insiemi. Per ogni $k$, gli $m - 1$ insiemi diversi da $C_k$ hanno un punto comune $X_k$. Ci sono $m \ge n + 2$ punti $X_1, \dots, X_m$, quindi sono affinemente dipendenti, e la dimostrazione del @thm:afg-radon suddivide gli indici in due parti $I$ e $J$ con un punto $X$ in $\operatorname{conv} \{ X_i : i \in I \}$ e in $\operatorname{conv} \{ X_j : j \in J \}$.

Mostriamo che $X$ appartiene a ogni $C_k$. Se $k \notin I$, allora ogni $X_i$ con $i \in I$ appartiene a $C_k$, poiché $X_i$ appartiene a tutti gli insiemi tranne forse $C_i$. Poiché $C_k$ è convesso, contiene $\operatorname{conv} \{ X_i : i \in I \}$, e quindi anche $X$. Se $k \in I$, allora $k \notin J$, e lo stesso ragionamento con $J$ mostra che $X \in C_k$.
:::

::: lean thm:afg-helly
:::

::: figure fig:afg-helly {fig=g2-afg-helly}
Teorema di Helly nel piano. (a) Tre strisce si intersecano a due a due, ma nessun punto appartiene a tutte e tre. (b) Quattro dischi: tre qualsiasi si intersecano, quindi si intersecano tutti e quattro.
:::

Eduard Helly lo pubblicò nel 1923 [@helly1923], dopo che Johann Radon lo aveva dimostrato nel 1921 con il ragionamento qui sopra [@radon1921].

::: check chk:afg-convexity
1. L'insieme $\{ (x, y) : xy \ge 1, \ x > 0 \}$ è convesso? È convesso $\{ (x, y) : xy \ge 1 \}$?
2. Trova una partizione di Radon dei punti $(0, 0)$, $(2, 0)$, $(0, 2)$, $(2, 2)$.
3. Sono dati quattro insiemi convessi nel piano, e tre qualsiasi di essi hanno un punto comune. Tutti e quattro devono avere un punto comune? Vale lo stesso per quattro insiemi convessi nello spazio?
:::
