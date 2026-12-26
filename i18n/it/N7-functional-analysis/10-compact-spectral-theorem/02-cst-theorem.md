---
title: Il teorema spettrale
source: content/N7-functional-analysis/10-compact-spectral-theorem/02-cst-theorem.md
source_hash: "158eb145"
translator: agent
reviewed_by: ""
---

In questa sezione $H \ne \{0\}$ e $T \in B(H)$ è compatto e autoaggiunto, quindi $\langle x, T y \rangle = \langle T x, y \rangle$ per ogni $x, y \in H$. Allora $\langle x, T x \rangle$ è reale per ogni $x$. La dimostrazione ha quattro passi.

## Passo 1: un autovalore di modulo massimo

Per una matrice simmetrica, il valore massimo e il valore minimo di $\langle x, A x \rangle$ sulla sfera unitaria sono autovalori, raggiunti negli autovettori. La @fig:cst-quadratic-form mostra questo caso per
$$ A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix} , \qquad \langle x, A x \rangle = 1 + 2 \sin 2\theta \quad \text{per } x = (\cos\theta, \sin\theta) . $$
Il valore massimo $3$ è raggiunto in $\theta = \pi/4$, sull'autovettore $(1, 1)/\sqrt2$, e il valore minimo $-1$ in $\theta = 3\pi/4$, sull'autovettore $(-1, 1)/\sqrt2$. Dunque $\lVert A \rVert = 3$, il modulo massimo di un autovalore.

::: figure fig:cst-quadratic-form {fig=n7-cst-quadratic-form width=0.95}
La matrice simmetrica $A$ con righe $(1, 2)$ e $(2, 1)$. A sinistra: la circonferenza unitaria e la sua immagine tramite $A$, un'ellisse con gli assi lungo gli autovettori (frecce). A destra: $\langle x, A x \rangle$ per $x = (\cos\theta, \sin\theta)$, $0 \le \theta \le \pi$, con i suoi valori estremi (punti).
:::

Su uno spazio di dimensione infinita l'estremo superiore di $|\langle x, T x \rangle|$ può non essere raggiunto. La compattezza di $T$ dà invece l'autovettore.

::: proposition prop:cst-norm-eigenvalue (Un autovalore di modulo massimo)
Sia $T \in B(H)$ compatto e autoaggiunto. Allora $\lVert T \rVert$ oppure $-\lVert T \rVert$ è un autovalore di $T$.
:::

::: proof
Se $T = 0$, allora ogni $x \ne 0$ è un autovettore relativo a $0 = \lVert T \rVert$. Sia $T \ne 0$. Per la @prop:sptr-numerical-norm esistono vettori unitari $x_n$ con $|\langle x_n, T x_n \rangle| \to \lVert T \rVert$. La dimostrazione di quella proposizione usa solo la legge del parallelogramma e $\langle x, T y \rangle = \langle T x, y \rangle$, quindi vale anche per scalari reali. I numeri $\langle x_n, T x_n \rangle$ sono reali, quindi una sottosuccessione tende a $\mu = \lVert T \rVert$ oppure a $\mu = -\lVert T \rVert$. Tieni solo questa sottosuccessione. Allora
$$ \lVert T x_n - \mu x_n \rVert^2 = \lVert T x_n \rVert^2 - 2 \mu \langle x_n, T x_n \rangle + \mu^2 \le 2 \mu^2 - 2 \mu \langle x_n, T x_n \rangle \to 0 . $$
Poiché $T$ è compatto e $(x_n)$ è limitata, una sua sottosuccessione ha $T x_{n_k} \to y$. Allora anche $\mu x_{n_k} \to y$, quindi $\lVert y \rVert = |\mu| > 0$. Per continuità, $T y = \lim T(\mu x_{n_k}) = \mu y$. Quindi $\mu$ è un autovalore con autovettore $y$.
:::

::: lean prop:cst-norm-eigenvalue
:::

Per $K$ la proposizione dà l'autovalore $\lVert K \rVert = 1/\pi^2$ dell'@exr:bop-k-norm. Per gli scalari complessi c'è una seconda via. Per il @thm:sptr-self-adjoint gli estremi di $W(T)$ appartengono a $\sigma(T)$, e per la @prop:sptr-numerical-norm quello di modulo maggiore è $\lVert T \rVert$ oppure $-\lVert T \rVert$. Per $T \ne 0$, la parte 1 del @thm:fred-spectrum lo rende un autovalore.

## Passo 2: complementari invarianti

::: proposition prop:cst-invariant (Complementari ortogonali invarianti)
Sia $T \in B(H)$ autoaggiunto e sia $E \subseteq H$ un sottospazio con $T(E) \subseteq E$. Allora $T(E^\perp) \subseteq E^\perp$. Se $T$ è compatto, la restrizione di $T$ al sottospazio chiuso $E^\perp$ è un operatore compatto autoaggiunto sullo spazio di Hilbert $E^\perp$.
:::

::: proof
Sia $y \in E^\perp$ e $x \in E$. Allora $T x \in E$, quindi $\langle x, T y \rangle = \langle T x, y \rangle = 0$. Dunque $T y \in E^\perp$. La restrizione $S$ di $T$ a $E^\perp$ soddisfa $\langle x, S y \rangle = \langle S x, y \rangle$ per $x, y \in E^\perp$, quindi è autoaggiunto. La palla unitaria di $E^\perp$ è contenuta nella palla unitaria di $H$, quindi la sua immagine tramite $S$ è relativamente compatta in $H$. Poiché $E^\perp$ è chiuso, la chiusura di questa immagine sta in $E^\perp$ e lì è compatta.
:::

::: lean prop:cst-invariant
:::

## Passo 3: una successione di autovettori

Sia $\mu_1$ l'autovalore della @prop:cst-norm-eigenvalue, con $|\mu_1| = \lVert T \rVert$, e sia $e_1$ un autovettore unitario relativo. Se $\mu_1 = 0$, allora $T = 0$ e ci fermiamo. Altrimenti sia $H_1 = \{ e_1 \}^\perp$. Lo spazio generato da $e_1$ è invariante, quindi per la @prop:cst-invariant la restrizione $T_1$ di $T$ a $H_1$ è un operatore compatto e autoaggiunto. Applica la @prop:cst-norm-eigenvalue a $T_1$. Ottieni un vettore unitario $e_2 \in H_1$ con $T e_2 = \mu_2 e_2$ e $|\mu_2| = \lVert T_1 \rVert \le |\mu_1|$.

Continua allo stesso modo. Dopo $n$ passi hai autovettori ortonormali $e_1, \dots, e_n$, con
$$ T e_k = \mu_k e_k , \qquad |\mu_k| = \lVert T_{k-1} \rVert , \qquad |\mu_1| \ge |\mu_2| \ge \cdots \ge |\mu_n| > 0 , $$
dove $T_k$ è la restrizione di $T$ a $H_k = \{ e_1, \dots, e_k \}^\perp$ e $T_0 = T$. Il procedimento si ferma quando $T_n = 0$ oppure quando $H_n = \{0\}$. Altrimenti dà una successione ortonormale infinita. Allora $\mu_n \to 0$. Infatti, per $n \ne m$,
$$ \lVert T e_n - T e_m \rVert^2 = \lVert \mu_n e_n - \mu_m e_m \rVert^2 = \mu_n^2 + \mu_m^2 . $$
La successione $(T e_n)$ ha una sottosuccessione convergente, poiché $T$ è compatto. Lungo questa il primo membro tende a $0$, quindi $\mu_n^2 \to 0$ lungo la sottosuccessione. Poiché $|\mu_n|$ decresce, $\mu_n \to 0$.

## Passo 4: lo sviluppo

::: theorem thm:cst-spectral (Teorema spettrale per operatori compatti autoaggiunti)
Sia $H$ uno spazio di Hilbert su $\mathbb{R}$ o $\mathbb{C}$ e sia $T \in B(H)$ compatto e autoaggiunto. Esiste una successione ortonormale $(e_n)$ in $H$, finita o infinita, e numeri reali $\mu_n \ne 0$ con $T e_n = \mu_n e_n$ e $|\mu_1| \ge |\mu_2| \ge \cdots$, tali che:

1. se la successione è infinita, allora $\mu_n \to 0$;
2. per ogni $x \in H$,
$$ T x = \sum_{n} \mu_n \langle e_n, x \rangle \, e_n ; $$ {#eq:cst-expansion}
3. $H$ è la somma ortogonale di $\ker T$ e della chiusura dello spazio generato dagli $e_n$;
4. ogni autovalore $\mu \ne 0$ di $T$ coincide con qualche $\mu_n$, e il suo autospazio è generato dagli $e_n$ con $\mu_n = \mu$, che sono in numero finito.
:::

::: proof
Prendi $e_n$ e $\mu_n$ dal passo 3. La parte 1 è stata dimostrata lì. Per la parte 2, sia $x \in H$ e sia
$$ y_N = x - \sum_{n \le N} \langle e_n, x \rangle \, e_n . $$
Allora $y_N \in H_N$, e $\lVert y_N \rVert \le \lVert x \rVert$ per la disuguaglianza di Bessel. Poiché $T e_n = \mu_n e_n$,
$$ \Big\lVert T x - \sum_{n \le N} \mu_n \langle e_n, x \rangle \, e_n \Big\rVert = \lVert T y_N \rVert \le \lVert T_N \rVert \, \lVert y_N \rVert \le \lVert T_N \rVert \, \lVert x \rVert . $$
Se la successione si ferma a $N$, allora $T_N = 0$ oppure $H_N = \{0\}$, e il secondo membro è $0$. Altrimenti $\lVert T_N \rVert = |\mu_{N+1}| \to 0$. Questo dimostra l'@eq:cst-expansion.

Per la parte 3, sia $P x = \sum_n \langle e_n, x \rangle e_n$, la proiezione ortogonale sulla chiusura $E$ dello spazio generato dagli $e_n$ (@thm:hilb-parseval applicato in $E$). Per l'@eq:cst-expansion e la continuità di $T$, $T(x - P x) = T x - \sum_n \mu_n \langle e_n, x \rangle e_n = 0$. Quindi $x = P x + (x - P x)$ con $x - P x \in \ker T$. Viceversa, ogni $z \in \ker T$ è ortogonale a $E$, poiché $\langle e_n, z \rangle = \langle T e_n, z \rangle / \mu_n = \langle e_n, T z \rangle / \mu_n = 0$.

Per la parte 4, sia $T x = \mu x$ con $\mu \ne 0$. Allora $x = T x / \mu$ appartiene a $E$ per l'@eq:cst-expansion, e il prodotto scalare dell'@eq:cst-expansion con $e_m$ dà $(\mu_m - \mu) \langle e_m, x \rangle = 0$. Quindi $x$ è una combinazione degli $e_m$ con $\mu_m = \mu$, che sono in numero finito.
:::

::: lean thm:cst-spectral
:::

Questo è il **teorema spettrale per operatori compatti autoaggiunti**. Vale senza l'ipotesi che $H$ sia separabile. La successione $(\mu_n)$ elenca ogni autovalore diverso da zero tante volte quanta è la dimensione del suo autospazio, che è finita. Ritrovi così le parti 1 e 2 del @thm:fred-spectrum, ora con una dimostrazione valida anche per scalari reali. La @fig:cst-steps mostra i quattro passi in $\mathbb{R}^3$.

::: figure fig:cst-steps {fig=n7-cst-steps width=0.5}
I quattro passi per una matrice simmetrica $3 \times 3$. L'autovettore $e_1$, il piano invariante $H_1 = \{e_1\}^\perp$ (in ombra) con $e_2$ al suo interno, e la retta $H_2 = \{e_1, e_2\}^\perp$ di $e_3$ (tratteggiata).
:::

::: corollary cor:cst-eigenbasis (Un sistema completo di autovettori)
Sia $H$ separabile e sia $T \in B(H)$ compatto e autoaggiunto. Allora $H$ ha un sistema ortonormale completo numerabile di autovettori di $T$. Se $\ker T = \{0\}$, gli $e_n$ del @thm:cst-spectral formano un sistema di questo tipo.
:::

::: proof
Il sottospazio chiuso $\ker T$ è separabile, quindi ha un sistema ortonormale completo numerabile per il @thm:hilb-separable. I suoi vettori sono autovettori relativi a $0$. Insieme agli $e_n$ formano un sistema ortonormale, che è completo per la parte 3 del @thm:cst-spectral.
:::

::: lean cor:cst-eigenbasis
:::

## Di nuovo i seni

Per $K$ gli autovettori sono i multipli di $e_n = \sqrt2 \sin(n \pi x)$, e $\ker K = \{0\}$. Sia $K f = 0$ e sia $u$ di classe $C^2$ con $u(0) = u(1) = 0$. Allora $u = K(-u'')$, quindi $\langle u, f \rangle = \langle -u'', K f \rangle = 0$, e queste funzioni $u$ sono dense. Dunque gli $e_n$ formano un sistema ortonormale completo di $L^2[0, 1]$ per il @cor:cst-eigenbasis e la parte 4 del @thm:cst-spectral. In questa base $K$ è la matrice diagonale con elementi $1/(n^2 \pi^2)$, come promesso nel Capitolo 3, e l'@eq:cst-string-expansion vale per ogni $f \in L^2[0, 1]$.

Il @thm:cst-spectral mantiene le promesse di A2, Capitolo 9 e Sezione 14.6, e di N3, Capitolo 10.

::: check chk:cst-theorem
1. Sia $T$ l'operatore diagonale $T x = (x_1, x_2/2, x_3/3, \ldots)$ su $\ell^2$. Trova $\mu_n$ ed $e_n$ del @thm:cst-spectral.
2. Sia $T$ compatto e autoaggiunto con $\lVert T \rVert = 1$, e supponi che $1$ non sia un autovalore. Che cosa dà la @prop:cst-norm-eigenvalue?
3. Sia $u$ un vettore unitario e sia $T x = \langle u, x \rangle u - \langle v, x \rangle v$ con un vettore unitario $v \perp u$. Trova $\ker T$ e lo sviluppo @eq:cst-expansion.
:::
