---
title: Serie di Fourier su un gruppo compatto
source: content/G12-lie-groups/07-peter-weyl-theorem/06-pewe-plancherel.md
source_hash: "4a8e49c7"
translator: agent
reviewed_by: ""
---

Sulla circonferenza $f = \sum_m c_me^{imt}$ con $c_m = \int f(t)\,e^{-imt} \, \frac{dt}{2\pi}$. Il termine $c_me^{imt}$ è la convoluzione di $f$ con il carattere $e^{imt}$, e in questa forma la formula vale per ogni gruppo compatto.

Per $f \in L^2(G)$ e $V \in \widehat G$ il coefficiente di Fourier non è un numero ma un'applicazione lineare,
$$ \hat f(V) = \int_G f(g)\,g^{-1}|_V \, dg \colon V \to V . $$ {#eq:pewe-fourier-coefficient}
Poiché $\operatorname{tr}\big( x^{-1}g|_V \big) = \chi_V(x^{-1}g)$, si ottiene la convoluzione con il carattere:
$$ (f * \chi_V)(g) = \int_G f(x)\,\chi_V(x^{-1}g) \, dx = \operatorname{tr}\big( \hat f(V)\,g|_V \big) . $$ {#eq:pewe-part}

::: theorem thm:pewe-plancherel (Serie di Fourier e norma) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
Sia $G$ un gruppo compatto.

1. Le funzioni $\sqrt{d_V}\,\langle e_i, ge_j \rangle$, per ogni $V \in \widehat G$ e una base ortonormale $(e_i)$ di ogni $V$, formano un sistema ortonormale completo di $L^2(G)$. L'insieme $\widehat G$ è finito o numerabile.
2. Per ogni $V \in \widehat G$ l'applicazione $f \mapsto d_V \, f * \chi_V$ è la proiezione ortogonale di $L^2(G)$ su $\mathcal{M}(V)$. Per ogni $f \in L^2(G)$
$$ f = \sum_{V \in \widehat G} d_V \, f * \chi_V , $$ {#eq:pewe-series}
dove la serie converge in $L^2(G)$, in qualunque ordine.
3. Per $f, h \in L^2(G)$
$$ \lVert f \rVert^2 = \sum_{V \in \widehat G} d_V \operatorname{tr}\big( \hat f(V)^*\hat f(V) \big) , \qquad \widehat{f * h}(V) = \hat h(V)\,\hat f(V) . $$ {#eq:pewe-plancherel}
:::

::: proof
1\. Le funzioni sono ortonormali per il @thm:pewe-orthogonality. Una funzione ortogonale a tutte loro è ortogonale a $\mathcal{R}(G)$, che è denso per il @thm:pewe-peter-weyl. Quindi è $0$. Lo spazio $C(G)$ è separabile per la norma suprema (@cor:sw-separable), quindi $L^2(G)$ è separabile, e un sistema ortonormale in esso è al più numerabile.

2\. Per l'@eq:pewe-character-convolution l'applicazione è l'identità su $\mathcal{M}(V)$ e $0$ su $\mathcal{M}(V')$ per $V' \ne V$ in $\widehat G$. È continua, perché $\lVert f * \chi_V \rVert \le \lVert f \rVert\,\lVert \chi_V \rVert$. La proiezione ortogonale su $\mathcal{M}(V)$ ha gli stessi valori sulla somma densa $\mathcal{R}(G)$, quindi le due applicazioni coincidono. La serie è lo sviluppo di $f$ nel sistema completo della parte 1 (@thm:hilb-parseval), con i termini di ogni blocco, che sono in numero finito, raggruppati insieme.

3\. Siano $a_{ij}$ gli elementi di $A = \hat f(V)$ in una base ortonormale. Allora $\operatorname{tr}(Ag|_V) = \sum_{i,j} a_{ij}\,\langle e_j, ge_i \rangle$. Per l'ortonormalità il quadrato della sua norma è $\sum_{i,j} |a_{ij}|^2/d_V = \operatorname{tr}(A^*A)/d_V$. Quindi $\lVert d_V \, f * \chi_V \rVert^2 = d_V\operatorname{tr}(A^*A)$, e la somma su $V$ è $\lVert f \rVert^2$. Per la seconda formula poni $g = xy$ in
$$ \int_G\int_G f(x)\,h(x^{-1}g)\,g^{-1}|_V \, dx \, dg = \int_G\int_G f(x)\,h(y)\,y^{-1}x^{-1}|_V \, dx \, dy = \hat h(V)\,\hat f(V) . $$
:::

La prima formula dell'@eq:pewe-plancherel è la [formula di Plancherel]{.idx} di un gruppo compatto. Nella seconda l'ordine dei fattori è invertito. Per un gruppo finito con $N$ elementi $L^2(G)$ ha dimensione $N$, quindi la parte 1 dà $\sum_V d_V^2 = N$.

## Funzioni di classe

::: corollary cor:pewe-class-functions (I caratteri formano una base delle funzioni di classe) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
Sia $f \in L^2(G)$ una funzione di classe: per ogni $x \in G$ si ha $f(xgx^{-1}) = f(g)$ per quasi ogni $g$. Allora in $L^2(G)$
$$ f = \sum_{V \in \widehat G} \langle \chi_V, f \rangle\,\chi_V , \qquad \lVert f \rVert^2 = \sum_{V \in \widehat G} |\langle \chi_V, f \rangle|^2 . $$ {#eq:pewe-class-series}
Quindi i caratteri $\chi_V$ con $V \in \widehat G$ formano un sistema ortonormale completo dello spazio delle funzioni di classe in $L^2(G)$.
:::

::: proof
La sostituzione $g \to x^{-1}gx$ dà $x\hat f(V)x^{-1} = \int f(g)\,(xgx^{-1})^{-1}|_V \, dg = \hat f(V)$. Quindi $\hat f(V)$ è uno scalare per il lemma di Schur. La sua traccia è $\int f\,\overline{\chi_V} \, dg = \langle \chi_V, f \rangle$. Quindi $d_V \, f * \chi_V = d_V\operatorname{tr}(\hat f(V)\,g|_V) = \langle \chi_V, f \rangle\,\chi_V$. Ora usa le parti 1 e 2 del teorema.
:::

::: example ex:pewe-angle (L'angolo di una rotazione)
Sia $f$ l'angolo $\theta \in [0, \pi]$ di una rotazione. Questa è una funzione di classe su $SO(3)$. Con la densità $(1 - \cos\theta)/\pi$ e $\chi_{2l} = 1 + 2\cos\theta + \dots + 2\cos l\theta$, i suoi coefficienti $c_l = \langle \chi_{2l}, f \rangle$ sono integrali di $\theta$ per un coseno. In $(1 - \cos\theta)\chi_{2l} = \cos l\theta - \cos(l + 1)\theta$ tutti gli altri termini si cancellano. Per $l \ge 1$ si ha $\int_0^\pi \theta\cos l\theta \, d\theta = ((-1)^l - 1)/l^2$. Quindi
$$ c_0 = \frac\pi2 + \frac2\pi , \qquad c_l = -\frac{2}{\pi l^2} \; (l \text{ dispari}) , \qquad c_l = \frac{2}{\pi(l + 1)^2} \; (l \ge 2 \text{ pari}) . $$ {#eq:pewe-angle}
Il coefficiente $c_0$ è l'angolo medio, $2.2074$ radianti o $126.48^\circ$. La formula della norma è una verifica: $\sum_l c_l^2$ deve essere la media di $\theta^2$, cioè $\frac{\pi^2}3 + 2 = 5.2899$. I termini con $l \le 2$ danno già $5.2830$.
:::

## Funzioni lisce

La convergenza in $L^2(G)$ non dice niente sui singoli punti. Per le funzioni lisce su un gruppo di Lie si ottiene di più.

::: proposition prop:pewe-smooth-series (Convergenza uniforme) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
Sia $G$ un gruppo di Lie compatto e $f \in C^\infty(G)$. Allora la serie dell'@eq:pewe-series converge uniformemente a $f$: per ogni $\varepsilon > 0$ esiste un insieme finito $F_0 \subseteq \widehat G$ tale che $\lVert f - S_Ff \rVert_\infty \le \varepsilon$ per $S_Ff = \sum_{V \in F} d_V \, f * \chi_V$ e per ogni $F \supseteq F_0$ finito. Lo stesso vale per tutte le derivate $X_1 \cdots X_mf$ con campi invarianti a sinistra $X_1, \dots, X_m$.
:::

::: proof
*Passo 1: derivate.* Un campo invariante a sinistra agisce come $(Xf)(g) = \frac{d}{dt}f(g\exp tX)\big|_{t=0}$. Le funzioni in $\mathcal{M}(V)$ sono lisce, per il @thm:gexp-continuous-smooth. Poiché $\chi_V$ è una funzione di classe, $(f * \chi_V)(g) = (\chi_V * f)(g) = \int \chi_V(x)\,f(x^{-1}g) \, dx$. Sotto l'integrale $X$ agisce su $f$, quindi $X(f * \chi_V) = (Xf) * \chi_V$. Quindi $XS_Ff = S_FXf$, e lo stesso vale per un prodotto di più campi.

*Passo 2: una stima del massimo.* Siano $Y_1, \dots, Y_d$ una base dei campi invarianti a sinistra, $d = \dim G$. Affermazione: esiste una costante $C$ tale che
$$ \lVert u \rVert_\infty \le C\sum_{m=0}^d \sum_{i_1, \dots, i_m} \lVert Y_{i_1} \cdots Y_{i_m}u \rVert \qquad \text{per ogni } u \in C^\infty(G) . $$ {#eq:pewe-sobolev}
Ricopri $G$ con un numero finito di carte e prendi una [[smooth-partition-of-unity|partizione liscia dell'unità]] $\psi_1, \dots, \psi_r$ le cui funzioni hanno supporti compatti nelle carte (per il @thm:pou-partition-exists). In coordinate $w = \psi_au$ è una funzione liscia a supporto compatto su $\mathbb{R}^d$. Quindi $w(x)$ è l'integrale di $\partial_1 \cdots \partial_dw$ su tutti i $y$ con $y_i \le x_i$ per ogni $i$, e $|w(x)| \le \int_{\mathbb{R}^d} |\partial_1 \cdots \partial_dw| \, dy$.

Nella carta ogni $\partial_i$ è una combinazione di $Y_1, \dots, Y_d$ con coefficienti lisci. Quindi $\partial_1 \cdots \partial_d(\psi_au)$ è una somma di termini $c\,Y_{i_1} \cdots Y_{i_m}u$ con $m \le d$ e funzioni lisce $c$ a supporto compatto nella carta. Lì $dy$ è una funzione liscia moltiplicata per $dg$. Quindi l'integrale è al più una costante moltiplicata per la somma degli integrali $\int |Y_{i_1} \cdots Y_{i_m}u| \, dg \le \lVert Y_{i_1} \cdots Y_{i_m}u \rVert$. Somma le stime per $\psi_1u, \dots, \psi_ru$.

*Passo 3.* Poni $u = f - S_Ff$. Per il Passo 1 ogni termine nell'@eq:pewe-sobolev è $\lVert h - S_Fh \rVert$ per una di un numero finito di funzioni lisce $h = Y_{i_1} \cdots Y_{i_m}f$. Per il @thm:pewe-plancherel queste norme sono piccole quanto si vuole, se $F$ contiene un opportuno insieme finito. Per le derivate usa $X_1 \cdots X_mf$ al posto di $f$.
:::

::: check chk:pewe-plancherel
1. Scrivi $\hat f(V)$ per $f = \chi_U$ con $U \in \widehat G$.
2. Che cosa dice $\lVert f \rVert^2 = \sum_V d_V\operatorname{tr}(\hat f(V)^*\hat f(V))$ per $G = U(1)$?
3. Sia $f \in C(G)$ con $\int_G f\,\varphi \, dg = 0$ per ogni $\varphi$ in ogni $\mathcal{M}(V)$ con $V$ non banale. Quanto vale $f$?
:::
