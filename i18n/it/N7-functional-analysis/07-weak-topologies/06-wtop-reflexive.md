---
title: Riflessività e compattezza debole
source: content/N7-functional-analysis/07-weak-topologies/06-wtop-reflexive.md
source_hash: "0a724193"
translator: agent
reviewed_by: ""
---

Il teorema di Banach-Alaoglu dà la compattezza in uno spazio duale. Per la palla unitaria chiusa di $X$ stesso, l'immersione canonica $J \colon X \to X^{**}$ sposta la questione nel biduale, che è il duale di $X^*$. Questa sezione mostra che $\overline{B}_X$ è debolmente compatta esattamente quando $X$ è riflessivo (@def:refl-reflexive).

## Teorema di Goldstine

La topologia debole\* di $X^{**}$ è la topologia iniziale delle applicazioni $\xi \mapsto \xi(f)$, per $f \in X^*$. Su $J(X)$ queste applicazioni sono $J x \mapsto f(x)$. Quindi $J$ è un omeomorfismo di $X$, con la topologia debole, su $J(X)$, con la topologia debole\* di $X^{**}$. In questo senso la topologia debole di $X$ è la topologia debole\* di $X^{**}$, ristretta a $X$. Il **teorema di Goldstine** dice che $X$ è denso in $X^{**}$ in questa topologia, e che lo stesso vale per le palle.

::: theorem thm:wtop-goldstine (Teorema di Goldstine)
Sia $X$ uno spazio normato. L'insieme $J(\overline{B}_X)$ è denso in $\overline{B}_{X^{**}}$ rispetto alla topologia debole\* di $X^{**}$.
:::

::: proof
Sia $D$ la chiusura debole\* di $J(\overline{B}_X)$ in $X^{**}$. È convesso, poiché $J(\overline{B}_X)$ è convesso e l'addizione e la moltiplicazione per scalari sono debolmente\* continue. Poiché $\overline{B}_{X^{**}}$ è debolmente\* chiusa, $D \subseteq \overline{B}_{X^{**}}$. Supponi che un certo $\xi \in \overline{B}_{X^{**}}$ non stia in $D$. Applica l'@eq:wtop-separation allo spazio duale $X^{**}$ dello spazio normato $X^*$, all'insieme $D$ e al punto $\xi$. Ottieni un $f \in X^*$ con
$$ \xi(f) > \sup_{\eta \in D} \eta(f) \ge \sup_{x \in \overline{B}_X} f(x) = \lVert f \rVert . $$
Ma $\xi(f) \le \lVert \xi \rVert \lVert f \rVert \le \lVert f \rVert$. Quindi $D = \overline{B}_{X^{**}}$.
:::

::: lean thm:wtop-goldstine
:::

Il lemma di Helly del Capitolo 6 (@lem:refl-helly) è una forma finita del teorema. Approssima $\xi$ con un punto di $X$ su un numero finito di funzionali alla volta, con una piccola perdita nella norma, e questi insiemi finiti di funzionali danno gli intorni di base dell'@eq:wtop-basic-star in $X^{**}$.

Le somme $s_n$ dell'@eq:wtop-sums-c0 illustrano il teorema. Il biduale di $c_0$ è $\ell^\infty$ (@prop:refl-c0-bidual), e l'accoppiamento di $b \in \ell^\infty$ con $a \in \ell^1 = c_0^*$ è $\sum_k a_k b_k$. Quindi l'@eq:wtop-sums-c0 dice che $J s_n \to \mathbf{1} = (1, 1, \ldots)$ debolmente\* in $\ell^\infty$. Il punto $\mathbf{1}$ sta in $\overline{B}_{\ell^\infty}$ e non in $c_0$. La @fig:wtop-goldstine mostra l'approssimazione.

::: figure fig:wtop-goldstine {fig=n7-wtop-goldstine width=0.95}
A sinistra: i punti $s_1$, $s_4$ e $s_{12}$ della palla unitaria di $c_0$, come barre di altezza $1$ nelle prime $n$ posizioni, e la successione costante $\mathbf{1}$ di $\ell^\infty$ come una linea tratteggiata. A destra: gli accoppiamenti di $s_n$ con $a_k = 2^{-k}$, che tendono a $\sum_k a_k = 1$, l'accoppiamento di $\mathbf{1}$ con $a$.
:::

## Compattezza debole della palla

::: theorem thm:wtop-reflexive-ball (Riflessività e la palla)
Sia $X$ uno spazio di Banach.

1. $X$ è riflessivo esattamente quando $\overline{B}_X$ è debolmente compatta.
2. Se $X$ è riflessivo, allora ogni successione limitata in $X$ ha una sottosuccessione debolmente convergente.
:::

::: proof
Sia $X$ riflessivo, quindi $J(X) = X^{**}$. Allora $J$ è un omeomorfismo di $X$, con la topologia debole, su $X^{**}$, con la topologia debole\*. Manda $\overline{B}_X$ su $\overline{B}_{X^{**}}$, per la @prop:hahn-bidual-isometry. La palla $\overline{B}_{X^{**}}$ è debolmente\* compatta per il @thm:wtop-alaoglu applicato a $X^*$. Quindi $\overline{B}_X$ è debolmente compatta.

Viceversa, supponi che $\overline{B}_X$ sia debolmente compatta. Allora $J(\overline{B}_X)$ è compatta nella topologia debole\*, quindi è chiusa nella topologia debole\*, poiché la topologia debole\* è di Hausdorff. Per il @thm:wtop-goldstine è anche densa nella topologia debole\* in $\overline{B}_{X^{**}}$. Dunque $J(\overline{B}_X) = \overline{B}_{X^{**}}$ e $J$ è suriettiva, poiché un multiplo di ogni $\xi \in X^{**}$ appartiene a $\overline{B}_{X^{**}}$.

Per la parte 2, sia $(x_n)$ limitata, e sia $Y$ la chiusura dello spazio generato degli $x_n$. Le combinazioni razionali degli $x_n$ sono dense in $Y$, quindi $Y$ è separabile. È riflessivo per il @thm:refl-subspace. Quindi $Y^{**} = J_Y(Y)$ è separabile, e $Y^*$ è separabile per la @prop:hahn-dual-separable. Per la @prop:wtop-sequential, applicata allo spazio separabile $Y^*$, la successione limitata $(J_Y x_n)$ in $Y^{**} = (Y^*)^*$ ha una sottosuccessione che tende debolmente\* a un $J_Y y$ con $y \in Y$. Quindi $g(x_{n_k}) \to g(y)$ per ogni $g \in Y^*$. Ogni $f \in X^*$ ristretto a $Y$ è un $g \in Y^*$, quindi $x_{n_k} \rightharpoonup y$ in $X$.
:::

::: lean thm:wtop-reflexive-ball
:::

Quindi in $\ell^p$ e $L^p[0, 1]$ con $1 < p < \infty$, e in ogni spazio di Hilbert, una successione limitata ha una sottosuccessione debolmente convergente. In $c_0$, $\ell^1$ e $C[0, 1]$ la palla non è debolmente compatta, poiché questi spazi non sono riflessivi (@thm:refl-not-reflexive). In $c_0$ la successione $(s_n)$ non ha sottosuccessioni debolmente convergenti: un limite debole $s$ soddisferebbe $s_k = \lim_n e_k(s_n) = 1$ per ogni $k$.

Vale anche il viceversa della parte 2. Il **teorema di Eberlein-Šmulian** dice che un sottoinsieme $A$ di uno spazio di Banach è debolmente compatto esattamente quando ogni successione in $A$ ha una sottosuccessione che converge debolmente a un punto di $A$ [@brezis2011, Capitolo 3]. La sua dimostrazione è più difficile, poiché la topologia debole su un insieme limitato può non essere metrizzabile.

## Il metodo diretto

Una funzione continua su un insieme chiuso e limitato di $\mathbb{R}^m$ ha un minimo. In uno spazio riflessivo, la compattezza debole e il @cor:wtop-lower-semicontinuous danno lo stesso risultato per le funzioni convesse. Questo è il metodo diretto del calcolo delle variazioni.

::: proposition prop:wtop-direct-method (Il metodo diretto)
Sia $X$ uno spazio di Banach riflessivo, sia $A \subseteq X$ non vuoto, chiuso e convesso, e sia $\varphi \colon A \to \mathbb{R}$ convessa e continua. Se $A$ non è limitato, supponi che $\varphi(x) \to \infty$ per $\lVert x \rVert \to \infty$ in $A$. Allora $\varphi$ ha un minimo su $A$.
:::

::: proof
Sia $m = \inf_A \varphi$, dove per ora può essere $m = -\infty$, e prendi $x_n \in A$ con $\varphi(x_n) \to m$. La successione $(x_n)$ è limitata: se $A$ non è limitato, una sottosuccessione con $\lVert x_n \rVert \to \infty$ avrebbe $\varphi(x_n) \to \infty$. Per il @thm:wtop-reflexive-ball una sottosuccessione tende debolmente a un $x$. Per il @cor:wtop-lower-semicontinuous, $x \in A$ e $\varphi(x) \le \liminf_k \varphi(x_{n_k}) = m$. Quindi $m$ è finito, e $\varphi(x) = m$.
:::

::: lean prop:wtop-direct-method
:::

La condizione di crescita è la [[coercive-function|coercività]] di N2. Per $a \in X$ la funzione $\varphi(x) = \lVert x - a \rVert$ è convessa e continua, e cresce all'infinito. Quindi in uno spazio riflessivo ogni insieme $A$ non vuoto, chiuso e convesso ha un punto più vicino ad $a$. In $C[0, 1]$, che non è riflessivo, la @prop:refl-no-nearest dà un sottospazio chiuso senza punto più vicino a una certa funzione.

::: check chk:wtop-reflexive
1. Nel @thm:wtop-goldstine, sia $X$ di dimensione finita. Che cosa dice il teorema?
2. La successione $(e_n)$ di $\ell^1$ ha una sottosuccessione debolmente convergente? $\overline{B}_{\ell^1}$ è debolmente compatta?
3. Sia $\varphi(x) = \lVert x \rVert^2 - 2 x_1$ su $\ell^2$. Trova il suo minimo e il punto in cui è raggiunto.
:::
