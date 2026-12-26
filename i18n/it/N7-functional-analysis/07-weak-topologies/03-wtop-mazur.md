---
title: Insiemi convessi e lemma di Mazur
source: content/N7-functional-analysis/07-weak-topologies/03-wtop-mazur.md
source_hash: "fd83688b"
translator: agent
reviewed_by: ""
---

Un insieme debolmente chiuso è chiuso in norma, poiché la topologia debole è meno fine. Il viceversa non vale: per la @prop:wtop-sphere-dense la sfera unitaria di uno spazio di dimensione infinita è chiusa in norma ma non debolmente chiusa. Per gli insiemi convessi le due nozioni coincidono, ed è questo il legame principale tra la topologia debole e la norma.

::: definition def:wtop-closed-convex-hull (Inviluppo convesso chiuso)
Sia $A$ un sottoinsieme di uno spazio normato $X$. L'inviluppo convesso $\operatorname{conv} A$ è l'insieme delle combinazioni convesse $\sum_{i=1}^n t_i a_i$ con $a_i \in A$, $t_i \ge 0$ e $\sum_i t_i = 1$. L'**inviluppo convesso chiuso** $\overline{\operatorname{conv}}\, A$ è la chiusura di $\operatorname{conv} A$ in norma.
:::

::: lean def:wtop-closed-convex-hull
:::

La chiusura di un insieme convesso è convessa: se $y_k \to y$ e $z_k \to z$ con $y_k, z_k$ nell'insieme, allora $(1 - t) y_k + t z_k \to (1 - t) y + t z$. Quindi $\overline{\operatorname{conv}}\, A$ è un insieme chiuso e convesso che contiene $A$. Ogni insieme chiuso e convesso che contiene $A$ contiene $\operatorname{conv} A$ e la sua chiusura. Perciò $\overline{\operatorname{conv}}\, A$ è il più piccolo insieme chiuso e convesso che contiene $A$.

::: theorem thm:wtop-mazur (Teorema di Mazur)
Sia $X$ uno spazio normato.

1. Un insieme convesso $A \subseteq X$ è debolmente chiuso esattamente quando è chiuso in norma.
2. Se $x_n \rightharpoonup x$ in $X$, allora $x \in \overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$ per ogni $n$. Esistono quindi combinazioni convesse $y_n$ di $x_n, x_{n+1}, \ldots$ con un numero finito di coefficienti non nulli, tali che $\lVert y_n - x \rVert \to 0$.
:::

::: proof
Per la parte 1, sia $A$ convesso e chiuso in norma, e sia $x_0 \notin A$. Per il @cor:hahn-closed-convex esiste $f \in X^*$ con $c = \sup_A f < f(x_0)$. L'insieme $\{ x : f(x) > c \}$ è debolmente aperto, contiene $x_0$ e non incontra $A$. Quindi il complementare di $A$ è debolmente aperto. Il viceversa vale per ogni insieme. L'@exr:wtop-mazur chiede di dedurre la parte 2 dalla parte 1.
:::

::: lean thm:wtop-mazur
:::

La parte 2 è il **lemma di Mazur**. Un limite debole è il limite in norma di medie della successione. Per $e_n \rightharpoonup 0$ in $\ell^2$, le medie $y_n = \frac1n (e_1 + \dots + e_n)$ hanno $\lVert y_n \rVert = 1/\sqrt{n} \to 0$. La @fig:wtop-mazur le mostra. In $c_0$ le medie di $e_1, \dots, e_n$ hanno norma $1/n$.

::: figure fig:wtop-mazur {fig=n7-wtop-mazur width=0.95}
A sinistra: i vettori unitari $e_1$, $e_2$, $e_3$ di $\mathbb{R}^3$, il triangolo delle loro combinazioni convesse e il suo centro $\frac13 (e_1 + e_2 + e_3)$, il punto più vicino a $0$. A destra: per $n = 1, \dots, 30$, la norma $1$ di $e_n$ in $\ell^2$ e la norma $1/\sqrt{n}$ della media di $e_1, \dots, e_n$.
:::

La parte 1 ha una conseguenza per i sottospazi. Un sottospazio chiuso è convesso, quindi è debolmente chiuso. Quindi la chiusura in norma di un qualsiasi sottospazio coincide con la sua chiusura debole.

## Medie in uno spazio di Hilbert

In uno spazio di Hilbert $H$ le combinazioni convesse della parte 2 possono essere semplicemente medie di una sottosuccessione. È il caso degli spazi di Hilbert nel teorema di Banach e Saks. Sia $x_n \rightharpoonup x$ in $H$. Troviamo indici $n_1 < n_2 < \cdots$ tali che
$$ \Big\lVert \frac1m \sum_{k=1}^m x_{n_k} - x \Big\rVert \to 0 \quad (m \to \infty) . $$ {#eq:wtop-banach-saks}

Sostituisci $x_n$ con $x_n - x$. Allora $x_n \rightharpoonup 0$ e per la @prop:wtop-bounded esiste $M$ tale che $\lVert x_n \rVert \le M$ per ogni $n$. Sia $n_1 = 1$. Scelti $n_1 < \dots < n_k$, i $k$ numeri $\langle x_{n_i}, x_n \rangle$ con $i \le k$ tendono a $0$ per $n \to \infty$. Dunque esiste $n_{k+1} > n_k$ tale che $|\langle x_{n_i}, x_{n_{k+1}} \rangle| \le 1/k$ per ogni $i \le k$.

Ora sviluppa il quadrato della norma della somma. Ciascuno degli $m$ termini diagonali è al più $M^2$. Per ogni $k \ge 2$, i $k - 1$ termini $\langle x_{n_i}, x_{n_k} \rangle$ con $i < k$ sono in valore assoluto al più $1/(k - 1)$. Quindi
$$ \Big\lVert \sum_{k=1}^m x_{n_k} \Big\rVert^2 \le m M^2 + 2 \sum_{k=2}^m (k - 1) \cdot \frac{1}{k - 1} \le m (M^2 + 2) . $$
Dividi per $m^2$. La norma della media è al più $\sqrt{(M^2 + 2)/m}$ e tende a $0$. Questo dimostra l'@eq:wtop-banach-saks.

La sottosuccessione è necessaria. In $\ell^2$ sia $x_n = e_j$ per $2^{j - 1} \le n < 2^j$, quindi $e_j$ compare $2^{j - 1}$ volte. Per ogni $y \in \ell^2$, $\langle x_n, y \rangle = y_j \to 0$, quindi $x_n \rightharpoonup 0$. La somma dei primi $N = 2^r - 1$ termini è $\sum_{j=1}^{r} 2^{j - 1} e_j$. La sua norma è almeno $2^{r - 1} > N/2$. Dunque le medie dell'intera successione hanno norme superiori a $\frac12$ per questi $N$, e non tendono a $0$.

La dimostrazione usa il prodotto scalare, e in uno spazio di Banach generale le medie di una sottosuccessione possono non convergere. Il lemma di Mazur vale in ogni spazio normato, ma i pesi delle combinazioni convesse dipendono dalla successione.

Un esempio mostra come gli insiemi convessi controllano i limiti deboli. Sia $r_n(t)$ il segno di $\sin(2\pi n t)$ su $[0, 1]$, quindi $r_n$ assume i valori $\pm 1$ su intervalli di lunghezza $1/(2n)$. Su ogni intervallo $[j/n, (j + 1)/n]$ l'integrale di $r_n$ è $0$. Quindi per $0 \le a < b \le 1$,
$$ \Big| \int_a^b r_n(t) \, dt \Big| \le \frac1n . $$
Sia $g \in L^2[0, 1]$ e $\varepsilon > 0$. Scegli una funzione a gradini $s$ con $\lVert g - s \rVert_2 < \varepsilon$. Allora $\langle r_n, s \rangle \to 0$ per la stima precedente, e $|\langle r_n, g - s \rangle| \le \varepsilon$, poiché $\lVert r_n \rVert_2 = 1$. Quindi $r_n \rightharpoonup 0$ in $L^2[0, 1]$.

Le funzioni $1 + r_n$ assumono solo i valori $0$ e $2$, e tendono debolmente alla costante $1$. L'insieme delle funzioni a valori in $\{0, 2\}$ è chiuso in norma ma non convesso, e non è debolmente chiuso. Il limite debole appartiene all'insieme chiuso e convesso $\{ f : 0 \le f \le 2 \text{ q.o.} \}$, come deve essere per la parte 1.

## Semicontinuità inferiore

::: corollary cor:wtop-lower-semicontinuous (Semicontinuità inferiore debole)
Sia $A$ un sottoinsieme convesso chiuso di uno spazio normato $X$, e sia $\varphi \colon A \to \mathbb{R}$ convessa e continua.

1. Per ogni $c \in \mathbb{R}$, l'insieme $\{ x \in A : \varphi(x) \le c \}$ è debolmente chiuso.
2. Se $x_n \in A$ e $x_n \rightharpoonup x$, allora $x \in A$ e $\varphi(x) \le \liminf_n \varphi(x_n)$.

In particolare, se $x_n \rightharpoonup x$, allora $\lVert x \rVert \le \liminf_n \lVert x_n \rVert$.
:::

::: proof
L'insieme della parte 1 è convesso, poiché $\varphi$ è convessa, e chiuso in norma, poiché $\varphi$ è continua e $A$ è chiuso. Quindi è debolmente chiuso per il @thm:wtop-mazur. Per la parte 2, $A$ è debolmente chiuso, quindi $x \in A$. Sia $L = \liminf_n \varphi(x_n)$ e supponi $\varphi(x) > L$. Scegli $c$ con $L < c < \varphi(x)$. Infiniti $x_n$ appartengono all'insieme debolmente chiuso $\{ \varphi \le c \}$, e questi $x_n$ formano una sottosuccessione che tende debolmente a $x$. Quindi $\varphi(x) \le c$, e questo è falso. La norma è convessa e continua su $A = X$.
:::

::: lean cor:wtop-lower-semicontinuous
:::

La disuguaglianza può essere stretta: $e_n \rightharpoonup 0$ in $\ell^2$ e $\lVert 0 \rVert = 0 < 1$. Nel limite debole la norma può diminuire, ma non può aumentare. In uno spazio di Hilbert questa perdita decide la convergenza in norma: se $x_n \rightharpoonup x$ e $\lVert x_n \rVert \to \lVert x \rVert$, allora $\lVert x_n - x \rVert \to 0$. L'@exr:wtop-norms lo dimostra e mostra che non vale in $c_0$.

::: check chk:wtop-mazur
1. Il semispazio chiuso $\{ x \in \ell^2 : x_1 + x_2 \le 1 \}$ è debolmente chiuso? La sfera unitaria di $\ell^2$ è debolmente chiusa?
2. $0$ appartiene a $\overline{\operatorname{conv}} \{ e_n : n \ge 1 \}$ in $\ell^2$? Appartiene a $\operatorname{conv} \{ e_n : n \ge 1 \}$?
3. Sia $x_n = e_1 + e_n$ in $\ell^2$. Trova il limite debole $x$, $\lim_n \lVert x_n \rVert$ e $\lVert x \rVert$.
:::
