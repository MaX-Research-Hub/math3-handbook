---
title: La formula di Cartan
source: content/G4-manifolds/08-forms-on-manifolds/05-dfm-cartan.md
source_hash: "baf43387"
translator: agent
reviewed_by: ""
---

Una rotazione della sfera trasporta una cella piccola in una cella della stessa area. Il flusso che spinge ogni punto lungo il suo meridiano, verso il polo nord, comprime le celle. La @fig:dfm-cartan mostra i due casi. Il Capitolo 7 ha misurato queste variazioni con la derivata di Lie: un campo tensoriale è conservato da un flusso esattamente quando la sua derivata di Lie è $0$ (@thm:tlie-invariance). Per le forme, la derivata di Lie ha una formula con $d$ e $i_X$, senza il flusso.

::: figure fig:dfm-cartan {fig=g4-dfm-cartan width=1.0}
Due flussi su $S^2$ e la forma d'area $\omega$. (a) Il campo di rotazione $X = -y \, \partial_x + x \, \partial_y$ porta la cella con longitudine in $[-0.3, 0.2]$ e latitudine in $[0.1, 0.6]$ nella cella ruotata dell'angolo $1.2$. Le due celle hanno la stessa area, e $\mathcal{L}_X \omega = 0$. (b) Il campo gradiente $Y$ dell'altezza $z$ spinge ogni punto lungo il suo meridiano. Il suo flusso porta la cella sull'equatore con longitudine in $[0.4, 0.9]$ e latitudine in $[-0.25, 0.25]$ in una cella verso il polo nord al tempo $t = 1.2$. L'area si riduce: in un punto dell'equatore il fattore è $\operatorname{sech}^2 t$, che vale $0.305$ per $t = 1.2$, e $\mathcal{L}_Y \omega = -2z \, \omega$.
:::

## La derivata di Lie di una forma

Sia $X$ un campo vettoriale su $M$ con flusso $\theta$. Il Capitolo 7 ha definito la derivata di Lie di un campo tensoriale covariante $A$ come $(\mathcal{L}_X A)_p = \frac{d}{dt}\big|_{t=0} (\theta_t^* A)_p$ (@def:tlie-lie-derivative). Per una $k$-forma $\omega$, ogni $\theta_t^*\omega$ è una $k$-forma per la @def:dfm-pullback. I tensori alternati in $p$ formano un sottospazio, e la derivata di una curva in un sottospazio vi resta dentro. Quindi $\mathcal{L}_X \omega$ è di nuovo una $k$-forma. Soddisfa tre regole, per forme $\alpha \in \Omega^k(M)$ e $\beta$.

1. $\mathcal{L}_X f = Xf$ per una funzione $f$.
2. $\mathcal{L}_X(\alpha \wedge \beta) = \mathcal{L}_X \alpha \wedge \beta + \alpha \wedge \mathcal{L}_X \beta$.
3. $\mathcal{L}_X(d\alpha) = d(\mathcal{L}_X \alpha)$.

La regola 1 è l'@eq:tlie-lie-function. Per la regola 2, $\theta_t^*(\alpha \wedge \beta) = \theta_t^*\alpha \wedge \theta_t^*\beta$ per la regola 2 della @sec:dfm-pullback, e il prodotto esterno è bilineare, quindi la derivata in $t$ segue la regola del prodotto. Per la regola 3, $\theta_t^*(d\alpha) = d(\theta_t^*\alpha)$ per il @thm:dfm-pullback-d. In una carta, le componenti di $\theta_t^*\alpha$ sono lisce in $(t, x)$, quindi la derivata in $t$ in $0$ commuta con le derivate parziali in $x$ che compongono $d$.

Queste regole calcolano $\mathcal{L}_X$ in una carta. Per la regola 3, $\mathcal{L}_X(dx^i) = d(Xx^i) = dX^i$. Per le regole 1 e 2,
$$ \mathcal{L}_X\big( f \, dx^{i_1} \wedge \dots \wedge dx^{i_k} \big) = (Xf) \, dx^{i_1} \wedge \dots \wedge dx^{i_k} + \sum_{r=1}^k f \, dx^{i_1} \wedge \dots \wedge dX^{i_r} \wedge \dots \wedge dx^{i_k} . $$ {#eq:dfm-lie-coordinates}
Questo è il passo 3 dell'@alg:dfm-d.

## La formula di Cartan

Con $d$ e il prodotto interno si costruisce un secondo operatore con le stesse tre regole.

::: theorem thm:dfm-cartan (Formula di Cartan) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Per un campo vettoriale $X$ e una forma $\omega$ su $M$,
$$ \mathcal{L}_X \omega = d(i_X \omega) + i_X(d\omega) . $$ {#eq:dfm-cartan}
:::

Questa identità è la **formula di Cartan**. Su una funzione $f$ si scrive $\mathcal{L}_X f = i_X(df) = df(X) = Xf$, poiché $i_X f = 0$. Su una $1$-forma $\omega$ si scrive $(\mathcal{L}_X \omega)(Y) = Y(\omega(X)) + d\omega(X, Y)$. Con l'@eq:dfm-invariant-formula, questo diventa $X(\omega(Y)) - \omega([X, Y])$, la formula dell'@eq:tlie-lie-formula del Capitolo 7 per $k = 1$.

::: proof
Sia $P = d \, i_X + i_X \, d$. Mostriamo che $P$ soddisfa le tre regole di $\mathcal{L}_X$. La regola 1 vale per il calcolo qui sopra. Per la regola 3, $d^2 = 0$ dà $P d\alpha = d \, i_X \, d\alpha = d P\alpha$. Per la regola 2, sia $\alpha$ di grado $k$. Per l'@eq:dfm-interior-antiderivation e la proprietà 2 del @thm:dfm-exterior-derivative,
$$ d \, i_X(\alpha \wedge \beta) = d(i_X\alpha) \wedge \beta + (-1)^{k-1} i_X\alpha \wedge d\beta + (-1)^k d\alpha \wedge i_X\beta + \alpha \wedge d(i_X\beta) , $$
$$ i_X \, d(\alpha \wedge \beta) = i_X(d\alpha) \wedge \beta + (-1)^{k+1} d\alpha \wedge i_X\beta + (-1)^k i_X\alpha \wedge d\beta + \alpha \wedge i_X(d\beta) . $$
Nella somma, i termini centrali si cancellano a coppie, e $P(\alpha \wedge \beta) = P\alpha \wedge \beta + \alpha \wedge P\beta$.

Sia $P$ sia $\mathcal{L}_X$ sono locali, poiché $d$, $i_X$ e il flusso vicino a $p$ vedono solo la forma vicino a $p$. Fissa $p$ in una carta $(U, (x^i))$, dove $\omega = \sum_I \omega_I \, dx^I$, e prendi una funzione a gobba $\psi$ uguale a $1$ vicino a $p$ e a supporto contenuto in $U$, come nella dimostrazione del @thm:dfm-exterior-derivative. Vicino a $p$, $\omega$ coincide con la forma globale $\tilde{\omega} = \sum_I (\psi \omega_I) \, d(\psi x^{i_1}) \wedge \dots \wedge d(\psi x^{i_k})$, una somma di termini della forma seguente. Per una forma $f \, dg^1 \wedge \dots \wedge dg^k$ con funzioni globali $f$ e $g^j$, le regole da 1 a 3 danno a $P$ e $\mathcal{L}_X$ lo stesso valore,
$$ (Xf) \, dg^1 \wedge \dots \wedge dg^k + \sum_{r=1}^{k} f \, dg^1 \wedge \dots \wedge d(Xg^r) \wedge \dots \wedge dg^k . $$
Quindi $P\tilde{\omega} = \mathcal{L}_X \tilde{\omega}$, e per la località $(P\omega)_p = (\mathcal{L}_X \omega)_p$. Quindi $P = \mathcal{L}_X$.
:::

Il pacchetto verifica l'@eq:dfm-cartan su $100$ forme casuali di grado da $0$ a $4$ su $\mathbb{R}^4$ con campi polinomiali casuali. Lì $\mathcal{L}_X$ viene dall'@eq:dfm-lie-coordinates, quindi il test confronta due calcoli indipendenti. Lo stesso test conferma la regola 3.

## La rotazione conserva la forma d'area

Sia $X = (-y, x, 0)$ il campo di rotazione di $S^2$ (@ex:vff-sphere-rotation), e $\omega$ la forma d'area. Su $\mathbb{R}^3$ l'@eq:dfm-interior-covectors dà
$$ i_X \Phi = -xz \, dx - yz \, dy + (x^2 + y^2) \, dz . $$
Sugli spazi tangenti a $S^2$, $x \, dx + y \, dy + z \, dz = \frac12 d(x^2 + y^2 + z^2) = 0$. Quindi lì $-z(x \, dx + y \, dy) = z^2 \, dz$, e
$$ i_X \omega = (x^2 + y^2 + z^2) \, dz = dz . $$ {#eq:dfm-rotation-interior}
Allora la formula di Cartan dà $\mathcal{L}_X \omega = d(dz) + i_X(d\omega) = 0$, poiché $d\omega = 0$ su una superficie. Per il @thm:tlie-invariance le rotazioni conservano $\omega$, come nel riquadro (a) della @fig:dfm-cartan. In $\mathbb{R}^3$ vale lo stesso per $\Phi$, ma contano tutti e due i termini della formula. Il primo termine è $d(i_X \Phi) = 3x \, dx \wedge dz + 3y \, dy \wedge dz$. Il secondo è $i_X(d\Phi) = 3 \, i_X \mathrm{vol} = -3x \, dx \wedge dz - 3y \, dy \wedge dz$, per l'@eq:dfm-d-phi. Si cancellano, e $\mathcal{L}_X \Phi = 0$, come conferma il pacchetto.

Il campo gradiente $Y = e_3 - z \, p$ dell'altezza $z$ (@prop:tlie-gradient-height) si comporta diversamente. Si ha $\omega(Y, w) = \det(p, e_3 - zp, w) = \det(p, e_3, w) = (p \times e_3) \cdot w$, quindi
$$ i_Y \omega = y \, dx - x \, dy , \qquad \mathcal{L}_Y \omega = d(y \, dx - x \, dy) = -2 \, dx \wedge dy = -2z \, \omega . $$ {#eq:dfm-gradient-lie}
Per l'ultimo passo, $dx \wedge dy(v, w) = e_3 \cdot (v \times w)$, e $v \times w = \omega(v, w) \, p$ per vettori tangenti, quindi $dx \wedge dy = z \, \omega$ su $S^2$. Il fattore $-2z$ è negativo nell'emisfero boreale, dove il flusso comprime le celle. Un punto che parte dall'equatore ha $z(t) = \tanh t$ lungo il flusso. L'area vicino al punto si riduce del fattore $\exp\big( -\int_0^t 2\tanh s \, ds \big) = \operatorname{sech}^2 t$, come mostra il riquadro (b).

## Flussi che conservano il volume

Su $\mathbb{R}^n$ sia $\mathrm{vol} = dx^1 \wedge \dots \wedge dx^n$. Per un campo vettoriale $X$, l'@eq:dfm-interior-covectors dà
$$ i_X \mathrm{vol} = \sum_{i=1}^n (-1)^{i-1} X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n . $$

::: proposition prop:dfm-divergence-free (Divergenza e volume) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Per un campo vettoriale $X$ su un insieme aperto di $\mathbb{R}^n$, $\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$. Quindi il flusso di $X$ conserva la forma di volume esattamente quando $\operatorname{div} X = 0$.
:::

::: proof
Per la formula di Cartan e $d \, \mathrm{vol} = 0$, $\mathcal{L}_X \mathrm{vol} = d(i_X \mathrm{vol})$. In $d\big( X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n \big)$ sopravvive solo il termine $\partial_i X^i \, dx^i$ di $dX^i$. Portare $dx^i$ al suo posto richiede $i - 1$ scambi, che cancellano il segno $(-1)^{i-1}$. Quindi $d(i_X \mathrm{vol}) = \sum_i \partial_i X^i \, \mathrm{vol}$. La seconda affermazione è il @thm:tlie-invariance.
:::

Su $\mathbb{R}^3$, $i_X \mathrm{vol}$ è la forma di flusso $\Phi_X$, e la proposizione è la terza formula della @prop:dfm-grad-curl-div. Il campo $G = (yz, x^2 z, xy)$ ha $\operatorname{div} G = 0$, e il pacchetto conferma $\mathcal{L}_G \mathrm{vol} = 0$ dall'@eq:dfm-lie-coordinates. N2 interpretava $\operatorname{div} X$ come la rapidità con cui il flusso dilata i volumi, e la proposizione rende esatta questa interpretazione.

::: check chk:dfm-cartan
1. Usa la formula di Cartan per calcolare $\mathcal{L}_X(dx \wedge dy)$ su $\mathbb{R}^2$ con $X = x \, \partial_x$. Verifica il risultato con il flusso $\theta_t(x, y) = (e^t x, y)$.
2. Il flusso di $X = (x, -y, 0)$ conserva il volume di $\mathbb{R}^3$? E quello di $(x, y, z)$?
3. Dimostra che $\mathcal{L}_X \omega$ è esatta quando $\omega$ è chiusa.
:::
