---
title: Pullback
source: content/N2-multivariable-calculus/16-differential-forms/05-df-pullback.md
source_hash: "a7a9fbbd"
translator: agent
reviewed_by: ""
---

La regola di sostituzione per una variabile si scrive $\int_{\varphi(a)}^{\varphi(b)} f(y) \, dy = \int_a^b f(\varphi(x)) \, \varphi'(x) \, dx$. Si sostituisce $y$ con $\varphi(x)$ e $dy$ con $\varphi'(x) \, dx$. Il pullback fa lo stesso con le forme in più variabili.

## La definizione

Siano $U \subseteq \mathbb{R}^m$ e $V \subseteq \mathbb{R}^n$ aperti, con coordinate $x_1, \dots, x_m$ su $U$ e $y_1, \dots, y_n$ su $V$. Sia $\boldsymbol{\varphi} = (\varphi_1, \dots, \varphi_n) \colon U \to V$ un'applicazione liscia.

::: definition def:pullback-form (Pullback di una forma)
Il **pullback** di una $k$-forma $\omega = \sum_I a_I \, dy_I$ su $V$ tramite $\boldsymbol{\varphi}$ è la $k$-forma su $U$
$$ \boldsymbol{\varphi}^{*} \omega = \sum_I (a_I \circ \boldsymbol{\varphi}) \; d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k} , \qquad d\varphi_i = \sum_{j=1}^{m} \frac{\partial \varphi_i}{\partial x_j} \, dx_j . $$ {#eq:df-pullback}
Per una funzione $f$ su $V$, $\boldsymbol{\varphi}^{*} f = f \circ \boldsymbol{\varphi}$.
:::

::: lean def:pullback-form
:::

Quindi si sostituisce $\mathbf{y} = \boldsymbol{\varphi}(\mathbf{x})$ nei coefficienti e si sostituisce $dy_i$ con $d\varphi_i$. Il valore di $d\varphi_i$ su un vettore $\mathbf{v}$ è la $i$-esima coordinata di $D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}$. Con il punto 3 della @prop:df-wedge-rules questo dà il significato del pullback:
$$ (\boldsymbol{\varphi}^{*} \omega)(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_k) = \omega(\boldsymbol{\varphi}(\mathbf{x}))\big( D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}_1, \dots, D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}_k \big) . $$ {#eq:df-pullback-value}
Per misurare i vettori in $\mathbf{x}$, il pullback li trasporta in avanti con la derivata e misura le immagini con $\omega$ (@fig:df-pullback). Dall'@eq:df-pullback segue $\boldsymbol{\varphi}^{*}(\alpha \wedge \beta) = \boldsymbol{\varphi}^{*} \alpha \wedge \boldsymbol{\varphi}^{*} \beta$. Dall'@eq:df-pullback-value e dalla regola della catena $D(\boldsymbol{\psi} \circ \boldsymbol{\varphi}) = D\boldsymbol{\psi} \, D\boldsymbol{\varphi}$ (@thm:chain-rule-rn) segue $(\boldsymbol{\psi} \circ \boldsymbol{\varphi})^{*} \omega = \boldsymbol{\varphi}^{*}(\boldsymbol{\psi}^{*} \omega)$.

::: figure fig:df-pullback {fig=n2-pullback width=0.95}
L'applicazione polare $\mathbf{P}(r, \theta) = (r \cos\theta, r \sin\theta)$. (a) Il dominio, con i vettori $\mathbf{e}_1$, $\mathbf{e}_2$ nel punto $(r, \theta) = (1.5, 0.6)$ e una piccola cella della griglia. (b) L'immagine: la cella diventa un pezzo di corona circolare, e $D\mathbf{P}$ manda $\mathbf{e}_1$ e $\mathbf{e}_2$ in $(\cos\theta, \sin\theta)$ e $r(-\sin\theta, \cos\theta)$. Il loro parallelogramma ha area $r = 1.5$, quindi $\mathbf{P}^{*}(dx \wedge dy) = r \, dr \wedge d\theta$.
:::

::: example ex:df-polar-pullback (Coordinate polari)
Per l'applicazione polare $\mathbf{P}$ della @def:polar-map, con $x = r \cos\theta$ e $y = r \sin\theta$,
$$ \mathbf{P}^{*} dx = \cos\theta \, dr - r \sin\theta \, d\theta , \qquad \mathbf{P}^{*} dy = \sin\theta \, dr + r \cos\theta \, d\theta . $$
Il loro prodotto esterno è $r \cos^2\theta \, dr \wedge d\theta - r \sin^2\theta \, d\theta \wedge dr = r \, dr \wedge d\theta$. Il fattore $r$ è il fattore dell'integrale polare (@thm:polar-integral).
:::

## Pullback e d

::: theorem thm:pullback-commutes-d (Il pullback commute con d)
Sia $\boldsymbol{\varphi} \colon U \to V$ di classe $C^2$ e sia $\omega$ una $k$-forma di classe $C^1$ su $V$. Allora $\boldsymbol{\varphi}^{*}(d\omega) = d(\boldsymbol{\varphi}^{*} \omega)$.
:::

::: proof
Per una funzione $f$ su $V$, la regola della catena dà
$$ \boldsymbol{\varphi}^{*}(df) = \sum_{i=1}^{n} \Big( \frac{\partial f}{\partial y_i} \circ \boldsymbol{\varphi} \Big) \sum_{j=1}^{m} \frac{\partial \varphi_i}{\partial x_j} \, dx_j = \sum_{j=1}^{m} \frac{\partial (f \circ \boldsymbol{\varphi})}{\partial x_j} \, dx_j = d(f \circ \boldsymbol{\varphi}) . $$
Ora sia $\omega = a \, dy_I$. Allora $\boldsymbol{\varphi}^{*} \omega = (a \circ \boldsymbol{\varphi}) \, d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k}$. Ogni $d\varphi_i$ è esatta, quindi $d(d\varphi_i) = 0$ per il @thm:d-squared-zero, e la regola del prodotto dell'@eq:df-d-product dà $d(d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k}) = 0$. Ancora per la regola del prodotto, e per il caso delle funzioni,
$$ d(\boldsymbol{\varphi}^{*} \omega) = d(a \circ \boldsymbol{\varphi}) \wedge d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k} = \boldsymbol{\varphi}^{*}(da) \wedge \boldsymbol{\varphi}^{*}(dy_I) = \boldsymbol{\varphi}^{*}(da \wedge dy_I) = \boldsymbol{\varphi}^{*}(d\omega) . $$
:::

::: lean thm:pullback-commutes-d
:::

## Cambio di variabili

Sia $m = n$. Una forma di grado $n$ su $V$ è $g \, dy_1 \wedge \dots \wedge dy_n$. Il punto 3 della @prop:df-wedge-rules applicato ai vettori $\mathbf{e}_1, \dots, \mathbf{e}_n$ dà $d\varphi_1 \wedge \dots \wedge d\varphi_n = \det D\boldsymbol{\varphi} \; dx_1 \wedge \dots \wedge dx_n$, e quindi
$$ \boldsymbol{\varphi}^{*}\big( g \, dy_1 \wedge \dots \wedge dy_n \big) = (g \circ \boldsymbol{\varphi}) \, \det D\boldsymbol{\varphi} \; dx_1 \wedge \dots \wedge dx_n . $$ {#eq:df-pullback-det}
Per un insieme $D$ compatto e di Jordan misurabile, definiamo l'integrale di una forma di grado $n$ come
$$ \int_D g \, dx_1 \wedge \dots \wedge dx_n = \int_D g , $$ {#eq:df-integral-top}
cioè l'integrale del Capitolo 10. L'ordine $x_1, \dots, x_n$ dei fattori conta: $\int_D g \, dx_2 \wedge dx_1 \wedge \dots = -\int_D g$. Ora sia $\boldsymbol{\varphi}$ un diffeomorfismo con $\det D\boldsymbol{\varphi} > 0$ su $U$. Allora il @thm:change-of-variables, con l'@eq:df-pullback-det, afferma
$$ \int_{\boldsymbol{\varphi}(D)} \omega = \int_D \boldsymbol{\varphi}^{*} \omega $$ {#eq:df-cov-forms}
per ogni forma continua $\omega$ di grado $n$. Se $\det D\boldsymbol{\varphi} < 0$ su $U$, il secondo membro prende un segno meno. Il valore assoluto dell'@eq:cov-formula è sostituito dal segno del determinante, che indica se $\boldsymbol{\varphi}$ conserva o inverte l'orientazione.

In dimensione 1 la formula dell'@eq:df-cov-forms è la regola di sostituzione. Una curva $\boldsymbol{\gamma} \colon [a, b] \to U$ porta una 1-forma nel suo pullback $\boldsymbol{\gamma}^{*} \omega = \omega(\boldsymbol{\gamma}(t))(\boldsymbol{\gamma}'(t)) \, dt$, quindi l'@eq:df-line-integral dà $\int_{\boldsymbol{\gamma}} \omega = \int_{[a, b]} \boldsymbol{\gamma}^{*} \omega$. La regola $(\boldsymbol{\gamma} \circ \varphi)^{*} = \varphi^{*} \boldsymbol{\gamma}^{*}$ insieme alla regola di sostituzione dà l'invarianza degli integrali di linea al variare del parametro (@thm:line-integral-reparametrization).

::: check chk:df-pullback
1. Sia $\boldsymbol{\varphi}(u, v) = (u^2, uv)$. Calcola $\boldsymbol{\varphi}^{*}(x \, dy)$.
2. Sia $\boldsymbol{\varphi}(u, v) = (u + v, u - v)$. Calcola $\boldsymbol{\varphi}^{*}(dx \wedge dy)$. L'applicazione $\boldsymbol{\varphi}$ conserva l'orientazione?
:::
