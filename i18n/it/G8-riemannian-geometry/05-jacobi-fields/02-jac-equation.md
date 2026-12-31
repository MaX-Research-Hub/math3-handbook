---
title: L'equazione di Jacobi
source: content/G8-riemannian-geometry/05-jacobi-fields/02-jac-equation.md
source_hash: "f74827d0"
translator: agent
reviewed_by: ""
---

## Due derivate lungo una superficie

Sia $f(s, t)$ un'applicazione liscia da un insieme aperto del piano a $M$, e sia $V(s, t) \in T_{f(s, t)}M$ che dipende in modo liscio da $s, t$. Indichiamo con $D_s$ e $D_t$ le derivate covarianti lungo le curve $s \mapsto f(s, t)$ e $t \mapsto f(s, t)$. Per l'@eq:lcc-symmetry, $D_s \partial_t f = D_t \partial_s f$. Per le derivate seconde l'ordine conta.

::: lemma lem:jac-commute (Scambio di $D_s$ e $D_t$)
$$ D_s D_t V - D_t D_s V = R(\partial_s f, \partial_t f) V . $$ {#eq:jac-commute}
:::

::: proof
$V$ è una sezione del fibrato $f^*TM$, e $D_s, D_t$ sono le derivate della connessione $f^*\nabla$ (parte 5 della @prop:lcc-induced) nelle direzioni $\partial_s, \partial_t$. Il primo membro è la curvatura di $f^*\nabla$ su $\partial_s, \partial_t$, perché $[\partial_s, \partial_t] = 0$. Sia $\omega$ la matrice delle forme di connessione di $\nabla$ in un riferimento locale. Allora $f^*\nabla$ ha matrice $f^*\omega$, e per il @thm:lcc-structure la matrice di curvatura è
$$ d(f^*\omega) + f^*\omega \wedge f^*\omega = f^*(d\omega + \omega \wedge \omega) = f^*\Omega . $$
Il suo valore su $\partial_s, \partial_t$ è $\Omega(\partial_s f, \partial_t f)$, la matrice di $R(\partial_s f, \partial_t f)$.
:::

## L'equazione

Sia $\gamma \colon I \to M$ una geodetica. Per un campo $J$ lungo $\gamma$ poni $J' = D_t J$ e $J'' = D_t D_t J$. Sia
$$ R_\gamma X = R(X, \gamma') \gamma' . $$ {#eq:jac-r-gamma}
Per ogni $t$ questa è un'applicazione lineare di $T_{\gamma(t)}M$ con $R_\gamma \gamma' = 0$. È simmetrica: per le parti 3 e 1 della @prop:rcur-symmetries
$$ \langle R_\gamma X, Y \rangle = R(X, \gamma', \gamma', Y) = R(\gamma', Y, X, \gamma') = R(Y, \gamma', \gamma', X) = \langle X, R_\gamma Y \rangle . $$ {#eq:jac-symmetric}

::: definition def:jac-field (Campo di Jacobi)
Un **campo di Jacobi** lungo la geodetica $\gamma$ è un campo vettoriale liscio $J$ lungo $\gamma$ tale che
$$ J'' + R(J, \gamma') \gamma' = 0 . $$ {#eq:jac-equation}
Questa è l'**equazione di Jacobi lungo una geodetica riemanniana**.
:::

*Il segno.* Supponi che $M$ abbia curvatura costante $k$, sia $|\gamma'| = 1$ e $J \perp \gamma'$. Per l'@eq:rcur-constant, $R(J, \gamma')\gamma' = k \big( \langle \gamma', \gamma' \rangle J - \langle J, \gamma' \rangle \gamma' \big) = kJ$. L'equazione è $J'' = -kJ$, con soluzioni $\sin$ e $\cos$ sulla sfera unitaria, come nell'@eq:jac-surface.

::: theorem thm:jac-equation (I campi di variazione sono campi di Jacobi)
Sia $\gamma \colon [a, b] \to M$ una geodetica.

1. Sia $f \colon (-\delta, \delta) \times [a, b] \to M$ liscia con $f(0, t) = \gamma(t)$, e sia ogni curva $t \mapsto f(s, t)$ una geodetica. Allora $J(t) = \partial_s f(0, t)$ è un campo di Jacobi.
2. Per $u, w \in T_{\gamma(a)}M$ esiste esattamente un campo di Jacobi con $J(a) = u$ e $J'(a) = w$. I campi di Jacobi lungo $\gamma$ formano uno spazio vettoriale di dimensione $2n$.
3. Ogni campo di Jacobi lungo $\gamma$ è il campo $\partial_s f(0, \cdot)$ di una famiglia come nella parte 1.
:::

::: proof
1. Scambiamo le derivate, prima con l'@eq:lcc-symmetry e poi con l'@eq:jac-commute per $V = \partial_t f$:
$$ D_t D_t \partial_s f = D_t D_s \partial_t f = D_s D_t \partial_t f - R(\partial_s f, \partial_t f) \partial_t f . $$
Le curve in $t$ sono geodetiche, quindi $D_t \partial_t f = 0$. Per $s = 0$ l'equazione diventa $J'' = -R(J, \gamma')\gamma'$.

2. Siano $E_1, \dots, E_n$ campi paralleli lungo $\gamma$ che sono ortonormali in $a$, e quindi in ogni $t$. Poni $J = J^i E_i$. Allora $J'' = (J^i)'' E_i$, e l'@eq:jac-equation è il sistema lineare
$$ (J^i)'' + r_{ij}(t) J^j = 0 , \qquad r_{ij} = \langle R_\gamma E_j, E_i \rangle , $$ {#eq:jac-system}
con coefficienti lisci su $[a, b]$. Come sistema del primo ordine in $(J^i, (J^i)')$ è lineare, quindi è lipschitziano con una costante unica su tutto $[a, b]$. Per il @thm:cmap-picard-lindelof esiste una soluzione su $[a, b]$ per ogni coppia di valori iniziali. Somme e multipli di soluzioni sono soluzioni. Quindi $J \mapsto (J(a), J'(a))$ è un isomorfismo lineare su $T_{\gamma(a)}M \times T_{\gamma(a)}M$.

3. Sia $J$ un campo di Jacobi, e sia $\sigma(s)$ una curva liscia con $\sigma(0) = \gamma(a)$ e $\sigma'(0) = J(a)$. Sia $W(s) \in T_{\sigma(s)}M$ il trasporto parallelo di $\gamma'(a) + s J'(a)$ lungo $\sigma$ da $0$ a $s$. È liscia in $s$, con $W(0) = \gamma'(a)$ e $D_s W(0) = J'(a)$. Come nella @fig:jac-variation, definiamo
$$ f(s, t) = \gamma_{W(s)}(t - a) . $$ {#eq:jac-family}
Per la parte 2 del @thm:rgeo-geodesic-flow le coppie $(t, v)$ per cui esiste $\gamma_v(t)$ formano un insieme aperto, su cui $\gamma_v(t)$ è liscia. L'insieme contiene il compatto formato da tutti i $(t - a, W(0))$ con $a \le t \le b$. Quindi contiene $(t - a, W(s))$ per ogni $t \in [a, b]$ se $|s|$ è abbastanza piccolo, e lì $f$ è definita e liscia.

Per la parte 1, $\partial_s f(0, \cdot)$ è un campo di Jacobi. Il suo valore in $a$ è $\sigma'(0) = J(a)$. La sua derivata in $a$ è $D_t \partial_s f = D_s \partial_t f = D_s W(0) = J'(a)$. Per la parte 2 coincide con $J$.
:::

::: figure fig:jac-variation {fig=g8-jac-variation width=1.0}
Una famiglia di geodetiche sulla superficie $z = \frac{1}{4}(x^2 - y^2)$ che parte da una curva $\sigma$, come nell'@eq:jac-family. La curva spessa è $\gamma$. Le frecce sono $J = \partial_s f$, moltiplicate per $0.4$.
:::

## La parte tangenziale

Per un campo di Jacobi $\langle J, \gamma' \rangle'' = \langle J'', \gamma' \rangle = -\langle R_\gamma J, \gamma' \rangle = -\langle J, R_\gamma \gamma' \rangle = 0$. Quindi
$$ \langle J, \gamma' \rangle = \alpha + \beta t , \qquad \alpha, \beta \in \mathbb{R} . $$ {#eq:jac-tangential}
Per $|\gamma'| = 1$ il campo $(\alpha + \beta t)\gamma'$ è esso stesso un campo di Jacobi, poiché la sua seconda derivata e $R_\gamma \gamma'$ si annullano. Il resto $J - (\alpha + \beta t) \gamma'$ è un campo di Jacobi ortogonale a $\gamma'$. La parte tangenziale deriva dalla famiglia $\gamma(t + s(\alpha + \beta t))$, uno sfasamento e una variazione della velocità. Solo la parte ortogonale sente la curvatura.

::: lemma lem:jac-wronskian (Una costante per due campi di Jacobi)
Se $J$ e $V$ sono campi di Jacobi lungo la stessa geodetica, allora $\langle J', V \rangle - \langle J, V' \rangle$ è costante.
:::

La derivata è $\langle J'', V \rangle - \langle J, V'' \rangle$, e si annulla perché $R_\gamma$ è simmetrica (@exr:jac-wronskian). Per $n = 2$ e campi $J = xE$, $V = yE$ con un campo unitario parallelo $E \perp \gamma'$ è il determinante di Wronski $x'y - xy'$.

::: check chk:jac-equation
1. Sulla sfera unitaria sia $E$ parallelo lungo una geodetica di velocità unitaria, con $|E| = 1$ e $E \perp \gamma'$. Trova il campo di Jacobi con $J(0) = E(0)$ e $J'(0) = 0$. Da quale famiglia di circonferenze massime proviene?
2. Quali campi di Jacobi lungo $\gamma$ hanno $J(a) = 0$ e $J'(a) = \gamma'(a)$?
3. Quale sarebbe l'@eq:jac-equation con l'altra convenzione di segno per $R$?
:::
