---
title: La teoria di Riesz
source: content/N7-functional-analysis/09-compact-fredholm/04-fred-riesz.md
source_hash: "7585ad1b"
translator: agent
reviewed_by: ""
---

N3 ha dimostrato il lemma di Riesz: in ogni spazio normato $V$ con un sottospazio chiuso $W \ne V$ esistono vettori unitari a distanza almeno $\theta$ da $W$, per ogni $0 < \theta < 1$ (@thm:nsp-riesz-lemma). Riesz lo usò nel 1918 per studiare $z - T$ con un operatore compatto $T$ e uno scalare $z \ne 0$. Poiché $z - T = z (I - T/z)$ e $T/z$ è compatto, basta trattare $I - T$. In questa sezione $X$ è uno spazio di Banach e $T \in B(X)$ è compatto.

## Il nucleo e l'immagine

::: theorem thm:fred-riesz (Teorema di Riesz sulle perturbazioni compatte dell'identità)
Sia $X$ uno spazio di Banach, sia $T \in B(X)$ compatto e sia $z \in \mathbb{K}$ con $z \ne 0$.

1. Il nucleo di $z - T$ ha dimensione finita.
2. L'immagine di $z - T$ è chiusa.
3. Per ogni $k \ge 1$, $(z - T)^k = z^k (I - T_k)$ con un operatore compatto $T_k$. Quindi le parti 1 e 2 valgono anche per $(z - T)^k$.
:::

::: proof
Poni $z = 1$ e sia $N = \ker(I - T)$.

1. Su $N$ si ha $T x = x$. Dunque la palla unitaria chiusa di $N$ è uguale alla sua immagine tramite $T$ ed è compatta. Per il @cor:nsp-compact-ball, $N$ ha dimensione finita.
2. Per la @prop:hahn-finite-complemented, $X = N \oplus W$ per un sottospazio chiuso $W$. Dimostriamo che esiste $c > 0$ tale che $\lVert (I - T) w \rVert \ge c \lVert w \rVert$ per $w \in W$. In caso contrario esistono $w_n \in W$ con $\lVert w_n \rVert = 1$ e $(I - T) w_n \to 0$. Una sottosuccessione soddisfa $T w_{n_k} \to y$. Allora $w_{n_k} = (I - T) w_{n_k} + T w_{n_k} \to y$. Dunque $y \in W$, poiché $W$ è chiuso, e $\lVert y \rVert = 1$. Inoltre $(I - T) y = \lim (I - T) w_{n_k} = 0$, quindi $y \in N \cap W = \{ 0 \}$, e questa è una contraddizione. L'immagine di $I - T$ è $(I - T)(W)$, poiché $I - T$ è $0$ su $N$. È chiusa per il @thm:bop-closed-range, applicato a $I - T$ sullo spazio di Banach $W$.
3. Per la formula binomiale, $(I - T)^k = I - T_k$ con $T_k = - \sum_{j=1}^{k} \binom{k}{j} (-T)^j$. Ogni potenza $T^j$ è compatta per la @prop:fred-ideal, e quindi lo è anche $T_k$.
:::

::: lean thm:fred-riesz
:::

Il teorema non vale per $z = 0$. L'operatore $T$ stesso può avere un'immagine non chiusa. Per esempio, l'immagine di $D$ su $\ell^2$ contiene ogni successione finita, quindi è densa. Non contiene $(1, \frac12, \frac13, \ldots)$, poiché l'unica successione che $D$ manda in questa è $(1, 1, 1, \ldots) \notin \ell^2$.

## Le catene di nuclei e immagini

Poni $N_k = \ker (I - T)^k$ e $R_k = \operatorname{ran} (I - T)^k$, con $N_0 = \{ 0 \}$ e $R_0 = X$. Allora
$$ N_0 \subseteq N_1 \subseteq N_2 \subseteq \cdots , \qquad R_0 \supseteq R_1 \supseteq R_2 \supseteq \cdots . $$
Per una matrice entrambe le catene si fermano, poiché le dimensioni sono limitate. Per lo shift a destra su $\ell^2$, $\operatorname{ran} S^k$ è l'insieme degli $x$ con $x_1 = \dots = x_k = 0$, e la catena delle immagini non si ferma mai. La compattezza esclude questo caso per $I - T$.

::: example ex:fred-chains-example (Catene che si fermano dopo tre passi)
Su $\ell^2$ sia
$$ T x = \Big( x_1 + x_2, \ x_2 + x_3, \ x_3, \ \frac{x_4}{4}, \ \frac{x_5}{5}, \ \ldots \Big) . $$
$T$ è la somma di un operatore di rango $3$ e di un operatore diagonale con elementi che tendono a $0$, quindi $T$ è compatto. Allora $(I - T) x = (-x_2, -x_3, 0, \frac34 x_4, \frac45 x_5, \ldots)$. Sulle prime tre coordinate, $I - T$ manda $e_3 \mapsto -e_2 \mapsto e_1 \mapsto 0$. Sulle altre coordinate è diagonale con elementi $1 - 1/n \ge \frac34$, e lì è invertibile. Quindi $\dim N_k = k$ per $k \le 3$ e $\dim N_k = 3$ per $k \ge 3$. L'immagine $R_k$ è formata dagli $x$ con $x_j = 0$ per $3 - k < j \le 3$, e ha codimensione $\min(k, 3)$. La @fig:fred-chains mostra le due catene.
:::

::: figure fig:fred-chains {fig=n7-fred-chains width=0.95}
Le catene dell'@ex:fred-chains-example. A sinistra: $\dim N_k$ in funzione di $k$. A destra: la codimensione di $R_k$ in funzione di $k$. Entrambe crescono di $1$ a ogni passo fino a $k = 3$, e poi restano costanti.
:::

::: proposition prop:fred-chains (Le catene si fermano)
Sia $X$ uno spazio di Banach e sia $T \in B(X)$ compatto. Esistono interi $p, q \ge 0$ tali che $N_k = N_p$ per ogni $k \ge p$ e $R_k = R_q$ per ogni $k \ge q$.
:::

::: proof
Se $N_k = N_{k+1}$ per qualche $k$, allora $N_{k+1} = N_{k+2}$. Infatti, per $x \in N_{k+2}$ il vettore $(I - T) x$ appartiene a $N_{k+1} = N_k$, quindi $x \in N_{k+1}$. Dunque basta dimostrare che $N_k = N_{k+1}$ per qualche $k$. Supponi il contrario. Ogni $N_k$ è chiuso e $N_k \ne N_{k+1}$. Per il @thm:nsp-riesz-lemma esistono $x_k \in N_{k+1}$ con $\lVert x_k \rVert = 1$ e distanza almeno $\frac12$ da $N_k$. Per $j < k$,
$$ T x_k - T x_j = x_k - \big( (I - T) x_k + x_j - (I - T) x_j \big) . $$
Il vettore tra parentesi appartiene a $N_k$: $(I - T) x_k \in N_k$, $x_j \in N_{j+1} \subseteq N_k$ e $(I - T) x_j \in N_j \subseteq N_k$. Quindi $\lVert T x_k - T x_j \rVert \ge \frac12$ e la successione $(T x_k)$ non ha sottosuccessioni convergenti. Questo contraddice la compattezza di $T$.

Per le immagini, $R_k = R_{k+1}$ implica $R_{k+1} = (I - T) R_k = (I - T) R_{k+1} = R_{k+2}$. Ogni $R_k$ è chiuso per il @thm:fred-riesz. Se $R_k \ne R_{k+1}$ per ogni $k$, prendi $x_k \in R_k$ con $\lVert x_k \rVert = 1$ e distanza almeno $\frac12$ da $R_{k+1}$. Per $j > k$ vale la stessa identità, e ora il vettore tra parentesi appartiene a $R_{k+1}$. Di nuovo $\lVert T x_k - T x_j \rVert \ge \frac12$, e questa è una contraddizione.
:::

::: lean prop:fred-chains
:::

Le note del Capitolo 7 di N3 avevano annunciato gli operatori compatti di Riesz. Il @thm:fred-riesz e la @prop:fred-chains sono il nucleo della **teoria di Riesz-Schauder**, e la Sezione 9.5 aggiunge la parte di Schauder, l'aggiunto. L'@exr:fred-riesz1918 mostra che le due catene si fermano allo stesso indice $p$ e che $X = N_p \oplus R_p$.

::: check chk:fred-riesz
1. Sia $T = \frac12 I$ su uno spazio di Banach di dimensione infinita e sia $z = \frac12$. Trova il nucleo di $z - T$. Perché questo non contraddice il @thm:fred-riesz?
2. Nell'@ex:fred-chains-example, trova un vettore di $N_2$ che non appartiene a $N_1$.
3. Sia $T$ compatto con $T^2 = 0$. Trova l'operatore $T_2$ del @thm:fred-riesz.
:::
