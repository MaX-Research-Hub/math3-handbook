---
title: La topologia debole
source: content/N7-functional-analysis/07-weak-topologies/02-wtop-weak.md
source_hash: "9e4629c5"
translator: agent
reviewed_by: ""
---

La topologia della norma di uno spazio normato $X$ rende continuo ogni $f \in X^*$. Molte topologie più piccole hanno la stessa proprietà, e la più piccola di queste è la topologia debole. Una successione converge in questa topologia quando converge su di essa ogni funzionale.

::: definition def:wtop-weak (Topologia debole)
Sia $X$ uno spazio normato. La **topologia debole\** di $X$ è la topologia iniziale (@def:tmap-initial) della famiglia di tutti gli $f \in X^*$. È la più piccola topologia su $X$ per cui ogni $f \in X^*$ è continuo. Un insieme è **debolmente aperto**, **debolmente chiuso** o **debolmente compatto** se è aperto, chiuso o compatto nella topologia debole. Una successione $(x_n)$ è **debolmente convergente** a $x \in X$, si scrive $x_n \rightharpoonup x$, se converge a $x$ nella topologia debole.
:::

::: lean def:wtop-weak
:::

Gli insiemi $f^{-1}(V)$ con $f \in X^*$ e $V$ aperto in $\mathbb{R}$ formano una sottobase, quindi le intersezioni finite di insiemi di questo tipo formano una base. Un intorno debole di un punto $x_0$ contiene dunque un insieme
$$ U(x_0; f_1, \dots, f_n; \varepsilon) = \{ x \in X : |f_i(x) - f_i(x_0)| < \varepsilon \text{ per } i = 1, \dots, n \} $$ {#eq:wtop-basic}
con $f_1, \dots, f_n \in X^*$ e $\varepsilon > 0$. Ciascuno di questi insiemi è debolmente aperto, e insieme formano una base degli intorni deboli di $x_0$. Ne segue che una successione, o più in generale una rete (@def:fil-net), converge debolmente a $x$ esattamente quando $f(x_\alpha) \to f(x)$ per ogni $f \in X^*$. In particolare $x_n \rightharpoonup x$ significa $f(x_n) \to f(x)$ per ogni $f \in X^*$.

Ogni $f \in X^*$ è continuo rispetto alla norma, quindi ogni insieme debolmente aperto è aperto in norma. Così la topologia debole è meno fine della topologia della norma, e la convergenza in norma implica la convergenza debole. La topologia debole è di Hausdorff. Se $x \ne y$, il @cor:hahn-separates-points dà un $f \in X^*$ con $f(x) \ne f(y)$. Ponendo $\varepsilon = \frac12 |f(x) - f(y)|$, gli insiemi $U(x; f; \varepsilon)$ e $U(y; f; \varepsilon)$ sono disgiunti. Dunque un limite debole è unico.

In $\ell^2$ i vettori unitari soddisfano $e_n \rightharpoonup 0$ per la @prop:wtop-orthonormal, e non convergono in norma. Nell'@ex:wtop-sin, $\sin(n x) \rightharpoonup 0$ in $L^2[0, 2\pi]$. Le somme $s_n$ dell'@eq:wtop-sums-c0 hanno $f(s_n)$ convergente per ogni $f$, ma non hanno limite debole in $c_0$.

::: proposition prop:wtop-bounded (Le successioni debolmente convergenti sono limitate)
Sia $X$ uno spazio normato e sia $x_n \rightharpoonup x$ in $X$.

1. La successione $(x_n)$ è limitata.
2. Se $f_n, f \in X^*$ e $\lVert f_n - f \rVert \to 0$, allora $f_n(x_n) \to f(x)$.
:::

::: proof
L'insieme $\{ x_n \}$ è debolmente limitato, poiché ogni successione convergente di numeri $f(x_n)$ è limitata. Quindi è limitato per la @prop:omap-weakly-bounded. Sia $M = \sup_n \lVert x_n \rVert$. Allora
$$ |f_n(x_n) - f(x)| \le |f_n(x_n) - f(x_n)| + |f(x_n) - f(x)| \le M \lVert f_n - f \rVert + |f(x_n) - f(x)| , $$
ed entrambi i termini tendono a $0$.
:::

::: lean prop:wtop-bounded
:::

Nella parte 2 serve la convergenza in norma di $(f_n)$. In $\ell^2$, $e_n \rightharpoonup 0$, e i funzionali $f_n(x) = \langle e_n, x \rangle$ tendono a $0$ in ogni punto per la @prop:wtop-orthonormal. Ma $f_n(e_n) = 1$ per ogni $n$.

## Dimensione finita e infinita

::: proposition prop:wtop-finite-dim (Dimensione finita)
Se $X$ è uno spazio normato di dimensione finita, allora la topologia debole di $X$ coincide con la sua topologia della norma.
:::

::: proof
Siano $u_1, \dots, u_m$ una base di $X$ e siano $f_i$ i funzionali coordinati, con $x = \sum_i f_i(x) u_i$. Sono lineari, quindi limitati per il @cor:nsp-finite-dim, e $f_i \in X^*$. Sia $C = \sum_i \lVert u_i \rVert$. Allora $\lVert x - x_0 \rVert \le C \max_i |f_i(x) - f_i(x_0)|$. Dunque la palla di raggio $\varepsilon$ intorno a $x_0$ contiene l'insieme $U(x_0; f_1, \dots, f_m; \varepsilon/C)$ dell'@eq:wtop-basic. Così ogni insieme aperto in norma è debolmente aperto. Il viceversa vale in ogni spazio normato.
:::

::: lean prop:wtop-finite-dim
:::

In dimensione infinita le due topologie differiscono, e gli intorni deboli sono grandi. Sia $U = U(0; f_1, \dots, f_n; \varepsilon)$. L'applicazione $Q x = (f_1(x), \dots, f_n(x))$ da $X$ a $\mathbb{R}^n$ è lineare. Se $\dim X > n$, il suo nucleo $N$ non è $\{0\}$ e $N \subseteq U$. Quindi $U$ contiene una retta passante per $0$ e non è limitato. La @fig:wtop-neighbourhood disegna $U$ per due funzionali su $\mathbb{R}^3$.

::: figure fig:wtop-neighbourhood {fig=n7-wtop-neighbourhood width=0.55}
L'insieme $|f_1(x)| < \varepsilon$, $|f_2(x)| < \varepsilon$ in $\mathbb{R}^3$, per due funzionali indipendenti $f_1$ e $f_2$. È un prisma infinito attorno alla retta $f_1 = f_2 = 0$. In uno spazio di dimensione infinita ogni intorno debole di base di $0$ contiene una retta di questo tipo.
:::

::: proposition prop:wtop-sphere-dense (La sfera è debolmente densa nella palla)
Sia $X$ uno spazio normato di dimensione infinita e sia $S = \{ x \in X : \lVert x \rVert = 1 \}$. La chiusura debole di $S$ è $\overline{B}_X$. In particolare, la palla unitaria aperta $B_X$ non è debolmente aperta.
:::

::: lean prop:wtop-sphere-dense
:::

L'@exr:wtop-sphere-l2 chiede la dimostrazione, che usa le rette negli intorni di base. In $\ell^2$ l'esercizio trova anche successioni in $S$ che tendono debolmente ai punti della palla.

Quindi la topologia debole di uno spazio di dimensione infinita è strettamente meno fine della topologia della norma. Per le successioni la differenza può scomparire. Schur dimostrò che in $\ell^1$ una successione debolmente convergente converge in norma [@albiackalton2016, Capitolo 2]. Dunque in $\ell^1$ le due topologie hanno le stesse successioni convergenti, anche se sono topologie diverse. Le successioni non bastano a descrivere la topologia debole, e le dimostrazioni di questo capitolo usano i filtri.

::: check chk:wtop-weak
1. Siano $x_n \rightharpoonup x$ e $y_n \rightharpoonup y$ in $X$, e sia $t \in \mathbb{R}$. Dimostra che $x_n + t y_n \rightharpoonup x + t y$.
2. Sia $X = \ell^2$, $f_1(x) = x_1$ e $f_2(x) = x_2$. Trova un vettore non nullo di $U(0; f_1, f_2; \varepsilon)$ di norma $100$.
3. In $\ell^2$, $\sqrt{n} \, e_n$ converge debolmente?
:::
