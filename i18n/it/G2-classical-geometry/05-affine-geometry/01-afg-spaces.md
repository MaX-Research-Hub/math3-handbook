---
title: Spazi affini
source: content/G2-classical-geometry/05-affine-geometry/01-afg-spaces.md
source_hash: "3c433b82"
translator: agent
reviewed_by: ""
---

Nello [[vector-space|spazio vettoriale]] $\mathbb{R}^2$ l'origine è speciale: è il vettore nullo. Nel piano della geometria nessun punto è speciale. Non puoi sommare due punti, ma la differenza $Q - P$ è il vettore che porta $P$ in $Q$.

::: definition def:afg-affine-space (Spazio affine)
Sia $V$ uno spazio vettoriale su un campo $F$. Uno **spazio affine** su $V$ è un insieme non vuoto $\mathcal{A}$ dotato di una regola che aggiunge un vettore a un punto: per ogni punto $P$ e ogni $v \in V$ assegna un punto $P + v$. La regola deve soddisfare tre condizioni.

1. $P + 0 = P$ per ogni punto $P$.
2. $(P + u) + v = P + (u + v)$ per ogni punto $P$ e ogni $u, v \in V$.
3. Per due punti qualsiasi $P$ e $Q$ esiste un unico $v \in V$ tale che $P + v = Q$. Poniamo $v = Q - P$.

Gli elementi di $\mathcal{A}$ sono punti, lo spazio $V$ è la direzione di $\mathcal{A}$ e la dimensione di $\mathcal{A}$ è $\dim V$.
:::

::: lean def:afg-affine-space
:::

Molti testi scrivono $\overrightarrow{PQ}$ per $Q - P$.

::: example ex:afg-spaces (Tre spazi affini)
1. Ogni spazio vettoriale $V$ è uno spazio affine rispetto a sé stesso, con $P + v$ dato dalla somma in $V$. In particolare $F^n$ è uno spazio affine su $F^n$ e $Q - P$ è la differenza dei due vettori.
2. Se l'insieme $S$ delle soluzioni di un sistema lineare $Mx = b$ non è vuoto, è uno spazio affine sul nucleo $N$ di $M$. Una soluzione più un vettore di $N$ è una soluzione, e due soluzioni differiscono per un vettore di $N$.
3. Il piano $z = 1$ in $\mathbb{R}^3$ è uno spazio affine sul piano $z = 0$.
:::

Per i punti $P$, $Q$, $R$, la condizione 2 dà
$$ (Q - P) + (R - Q) = R - P . $$
Questa è la [relazione di Chasles]{.idx}. Dà $P - Q = -(Q - P)$.

## Combinazioni affini

Una scelta di un'origine $O$ trasforma $\mathcal{A}$ in una copia di $V$, mediante $P \mapsto P - O$. Alcune somme pesate di punti non dipendono da questa scelta.

::: definition def:afg-affine-combination (Combinazione affine)
Siano $P_1, \dots, P_k$ punti e $\lambda_1, \dots, \lambda_k \in F$ con $\lambda_1 + \dots + \lambda_k = 1$. La **combinazione affine** dei punti con questi pesi è il punto
$$ \lambda_1 P_1 + \dots + \lambda_k P_k = O + \lambda_1 (P_1 - O) + \dots + \lambda_k (P_k - O) , $$
per ogni punto $O$.
:::

::: lean def:afg-affine-combination
:::

::: proposition prop:afg-combination-origin (Le combinazioni affini non dipendono dall'origine)
Se $\lambda_1 + \dots + \lambda_k = 1$, il punto $O + \sum_i \lambda_i (P_i - O)$ è lo stesso per ogni scelta di $O$. Se $\lambda_1 + \dots + \lambda_k = 0$, il vettore $\sum_i \lambda_i (P_i - O)$ è lo stesso per ogni scelta di $O$.
:::

::: proof
Sia $O'$ un secondo punto e $u = O - O'$. Per la relazione di Chasles, $P_i - O' = (P_i - O) + u$. Quindi
$$ O' + \sum_i \lambda_i (P_i - O') = O' + \Bigl( \sum_i \lambda_i \Bigr) u + \sum_i \lambda_i (P_i - O) . $$
Se i pesi hanno somma $1$, il membro di destra è $O' + u + \sum_i \lambda_i (P_i - O) = O + \sum_i \lambda_i (P_i - O)$. Se hanno somma $0$, il termine con $u$ è nullo e la parte vettoriale è la stessa per $O$ e $O'$.
:::

::: lean prop:afg-combination-origin
:::

Quindi una somma di punti con pesi di somma $0$ è un vettore, come $Q - P$, e la scriviamo anche come $\sum_i \lambda_i P_i$. Altre somme pesate richiedono un'origine.

Le combinazioni affini $(1 - t) P + t Q = P + t (Q - P)$ di due punti $P \ne Q$ formano la retta $PQ$, come nella @fig:afg-combination (a). Il valore $t = 1/2$ dà il punto medio. La combinazione affine $\tfrac13 P + \tfrac13 Q + \tfrac13 R$ di tre punti è il loro [baricentro]{.idx}.

::: figure fig:afg-combination {fig=g2-afg-combination}
Combinazioni affini. (a) I punti $(1 - t) P + t Q$ sulla retta $PQ$. (b) Il punto $X = \tfrac12 P + \tfrac14 Q + \tfrac14 R$ ha pesi positivi e sta all'interno del triangolo, mentre $Y = -\tfrac12 P + Q + \tfrac12 R$ sta all'esterno.
:::

## Coordinate baricentriche

Sia $\mathcal{A}$ di dimensione $n$ e siano $P_0, \dots, P_n$ punti tali che i vettori $P_1 - P_0, \dots, P_n - P_0$ formino una [[basis|base]] di $V$. Una lista di questo tipo è una base affine (la @def:afg-affine-independent).

::: theorem thm:afg-barycentric-unique (Coordinate baricentriche)
Sia $P_0, \dots, P_n$ una base affine di $\mathcal{A}$. Ogni punto $X$ è una combinazione affine $X = \lambda_0 P_0 + \dots + \lambda_n P_n$ per un'unica lista di pesi $(\lambda_0, \dots, \lambda_n)$ con somma $1$.
:::

::: proof
Prendiamo $O = P_0$. Allora $X = \sum_i \lambda_i P_i$ con $\sum_i \lambda_i = 1$ significa $X - P_0 = \sum_{i \ge 1} \lambda_i (P_i - P_0)$ e $\lambda_0 = 1 - \lambda_1 - \dots - \lambda_n$. I vettori $P_i - P_0$ formano una base, quindi $X - P_0$ ha un'unica lista di coordinate $\lambda_1, \dots, \lambda_n$ rispetto a essa, e queste determinano $\lambda_0$.
:::

::: lean thm:afg-barycentric-unique
:::

::: definition def:afg-barycentric (Coordinate baricentriche)
I pesi $(\lambda_0, \dots, \lambda_n)$ del @thm:afg-barycentric-unique sono le **coordinate baricentriche** di $X$ rispetto alla base affine $P_0, \dots, P_n$.
:::

::: lean def:afg-barycentric
:::

In un triangolo $ABC$ i punti con una coordinata $0$ formano i lati, e i punti con tutte le coordinate positive formano l'interno, come nella @fig:afg-opening.

::: example ex:afg-barycentric-triangle (Il triangolo standard)
Prendi la base affine $A = (0, 0)$, $B = (1, 0)$, $C = (0, 1)$ di $\mathbb{R}^2$. Per $X = (x, y)$ si ha $X - A = x (B - A) + y (C - A)$, quindi le coordinate baricentriche di $X$ sono $(1 - x - y, x, y)$. Il punto $(1, 1)$ ha coordinate $(-1, 1, 1)$ e sta oltre il lato $BC$.
:::

Pesi $m_i$ di somma $m > 0$ nei punti $P_i$ hanno come centro di massa $\sum_i (m_i / m) P_i$. August Ferdinand Möbius introdusse le coordinate baricentriche nel 1827 [@mobius1827].

::: check chk:afg-spaces
1. $2P - Q$ è un punto, un vettore, o nessuno dei due? E $P + Q - 2R$? E $P + Q$?
2. Trova le coordinate baricentriche di $(2, 3)$ rispetto alla base affine $(0, 0)$, $(1, 0)$, $(0, 1)$.
3. Quale punto ha le coordinate baricentriche $(1/2, 1/2, 0)$ rispetto a un triangolo $ABC$?
:::
