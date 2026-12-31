---
title: Insiemi di Siegel
source: content/G12-lie-groups/12-lattices/04-mahl-siegel.md
source_hash: "0f79b6b4"
translator: agent
reviewed_by: ""
---

Per $n = 2$ conosciamo un insieme che incontra quasi ogni orbita una volta, a meno del segno. Per $n$ più grande un insieme così è complicato. Per avere un volume finito basta meno: un insieme di misura finita che incontra ogni orbita almeno una volta. Grazie al @lem:mahl-count questo basta.

::: definition def:mahl-siegel-set (Insieme di Siegel)
L'[[siegel-set|**insieme di Siegel**]] di $SL(n, \mathbb{R})$ è l'insieme $\mathfrak{S}$ dei prodotti $g = kan$ con $k \in K$, $a \in A$, $n \in N$ e
$$ \frac{a_i}{a_{i + 1}} \le \frac{2}{\sqrt3} \quad (1 \le i < n) , \qquad |n_{ij}| \le \frac12 \quad (i < j) . $$ {#eq:mahl-siegel-set}
:::

::: lean def:mahl-siegel-set
:::

Le condizioni sono indipendenti l'una dall'altra. Questo rende $\mathfrak{S}$ facile da integrare. Per la base $v_1, \dots, v_n$ nelle colonne di $g$, il numero $a_i$ è la distanza di $v_i$ dallo spazio generato da $v_1, \dots, v_{i - 1}$. La prima condizione dice che queste distanze non diminuiscono troppo in fretta.

::: theorem thm:mahl-siegel (Riduzione delle basi) {lean="none: Siegel sets are not in Mathlib"}
$SL(n, \mathbb{R}) = \mathfrak{S} \cdot SL(n, \mathbb{Z})$. In altre parole, ogni reticolo di covolume $1$ in $\mathbb{R}^n$ ha una base positivamente orientata con l'@eq:mahl-siegel-set.
:::

::: proof
Sia $\Lambda$ un reticolo di qualsiasi covolume in uno spazio euclideo $E$ di dimensione $n$. Dimostriamo per induzione su $n$ che $\Lambda$ ha una base con l'@eq:mahl-siegel-set, il cui primo vettore è un vettore non nullo di lunghezza minima. Qui $a_i$, $n_{ij}$ sono i numeri nell'@eq:mahl-gram. Per $n = 1$ non c'è niente da dimostrare.

Sia $n \ge 2$ e sia $v_1$ un vettore non nullo di lunghezza minima, con $a_1 = |v_1|$. Sia $p$ la proiezione ortogonale di $E$ su $E' = v_1^\perp$. Sia $w \in \Lambda$ con $p(w) \ne 0$. Aggiungiamo un multiplo di $v_1$ a $w$ in modo che $w = xv_1 + p(w)$ con $|x| \le \frac12$. Poiché $|w| \ge |v_1|$,
$$ |p(w)|^2 = |w|^2 - x^2|v_1|^2 \ge \tfrac34|v_1|^2 . $$ {#eq:mahl-projection}
Quindi gli elementi non nulli di $\Lambda' = p(\Lambda)$ hanno lunghezza almeno $\frac{\sqrt3}{2}a_1$. Quindi $\Lambda'$ è discreto e genera $E'$, quindi è un reticolo in $E'$ per il @lem:gexp-discrete. Per induzione ha una base $v_2', \dots, v_n'$ con l'@eq:mahl-siegel-set, e $a_2 = |v_2'| \ge \frac{\sqrt3}{2}a_1$.

Scegli $v_j \in \Lambda$ con $p(v_j) = v_j'$ per $j \ge 2$. Gli elementi di $\Lambda$ nel nucleo di $p$ sono i multipli di $v_1$, perché $v_1$ è un vettore di lunghezza minima. Quindi $v_1, \dots, v_n$ è una base di $\Lambda$. Possiamo ancora aggiungere multipli di $v_1$ a $v_j$, e lo facciamo in modo che $|n_{1j}| \le \frac12$. Gli altri numeri $a_i$, $n_{ij}$ con $i \ge 2$ sono quelli della base $v_2', \dots, v_n'$. Così l'induzione è completa.

Se la base ha l'orientamento sbagliato, sostituisci $v_n$ con $-v_n$. Allora cambiano solo $k_n$ e i segni degli $n_{in}$. Per covolume $1$ la matrice $g$ con queste colonne sta in $SL(n, \mathbb{R})$ e in $\mathfrak{S}$.
:::

::: corollary cor:mahl-hermite (Stima di Hermite) {lean="none: the proof needs the reduction to a Siegel set, which this library has not stated yet"}
Ogni reticolo di covolume $1$ in $\mathbb{R}^n$ ha un vettore non nullo di lunghezza al più $(4/3)^{(n - 1)/4}$.
:::

::: proof
Prendi la base della dimostrazione precedente. Da $a_i \ge (\frac{\sqrt3}{2})^{i - 1}a_1$ e $\prod a_i = 1$ ricaviamo $1 \ge a_1^n(\frac{\sqrt3}{2})^{n(n - 1)/2}$. Quindi $a_1 \le (\frac{2}{\sqrt3})^{(n - 1)/2}$.
:::

Hermite usò questa stima per le forme quadratiche [@hermite1851], nel linguaggio della Sezione 12.7. Per ogni $n \ge 3$ sono note stime migliori, ma questa qui basta.

::: theorem thm:mahl-finite-volume ($SL(n, \mathbb{Z})$ è un reticolo) {lean="none: not in Mathlib"}
Per $n \ge 2$ il gruppo $SL(n, \mathbb{Z})$ è un reticolo in $SL(n, \mathbb{R})$. Con la misura dell'@eq:mahl-kan, dove $K$ ha massa $1$ e $da = \prod dt_i/t_i$, il suo covolume è al più
$$ \mu_G(\mathfrak{S}) = \prod_{i = 1}^{n - 1} \frac{1}{i(n - i)} \Big( \frac{2}{\sqrt3} \Big)^{i(n - i)} . $$ {#eq:mahl-siegel-volume}
:::

::: proof
Nelle coordinate del @lem:mahl-kan l'integrale su $\mathfrak{S}$ è un prodotto. L'integrale su $K$ è $1$, e ogni $n_{ij}$ dà $1$. Il numero $t_i$ dà $\int_0^{2/\sqrt3} t^{i(n - i)} \, dt/t$, che è finito perché $i(n - i) > 0$. Per il @thm:mahl-siegel l'insieme $\mathfrak{S}$ incontra ogni classe laterale. Quindi il @lem:mahl-count dà $\operatorname{covol}(\Gamma) \le \mu_G(\mathfrak{S}) < \infty$.
:::

Gli esponenti $i(n - i)$ vengono da $\rho(a)$. Poiché $t_1 \cdots t_{n - 1} = a_1/a_n$, un $a_1$ piccolo accanto a un $a_n$ grande rende almeno un $t_i$ piccolo, e lì la misura di Haar di $SL(n, \mathbb{R})$ ha poca massa. Questo è il motivo per cui il volume è finito benché $X_n$ non sia compatto.

::: example ex:mahl-siegel-overlap (La sovrapposizione per $n = 2$)
Per $n = 2$ le condizioni dicono che $|x| \le \frac12$ e $y \ge \frac{\sqrt3}{2}$. Questa striscia contiene $\mathcal{F}$ (@fig:mahl-siegel), e la sua area è $\frac{2}{\sqrt3} \approx 1.1547$. L'area di $\mathcal{F}$ è $\frac\pi3 \approx 1.0472$. I punti della striscia con $|\tau| < 1$ hanno una seconda copia in $\mathcal{F}$, con $\tau \mapsto -1/\tau$. Quindi la striscia conta due volte una parte $(1.1547 - 1.0472)/1.0472 \approx 10.3\%$ di tutti i reticoli.

Per $n = 3$ la stima dell'@eq:mahl-siegel-volume è $(\frac12 \cdot \frac43)^2 = \frac49$.
:::

::: figure fig:mahl-siegel {fig=g12-mahl-siegel width=0.8}
A sinistra: l'insieme di Siegel per $n = 2$ è una striscia con $\mathcal{F}$ all'interno. Le parti chiare sotto l'arco sono contate due volte. A destra: le immagini di queste parti con $\tau \mapsto -1/\tau$ stanno in $\mathcal{F}$.
:::

::: check chk:mahl-siegel
1. Dimostra che la base $(1, 0)$, $(\frac12, \frac{\sqrt3}{2})$ soddisfa le condizioni di Siegel, e che l'uguaglianza vale due volte.
2. Perché la dimostrazione prende un vettore di lunghezza minima per $v_1$? Che cosa usa?
3. Calcola la stima dell'@eq:mahl-siegel-volume per $n = 4$.
:::
