---
title: Forme armoniche
source: content/G8-riemannian-geometry/12-bochner-method/02-boch-harmonic.md
source_hash: "358580cc"
translator: agent
reviewed_by: ""
---

## L'equazione

::: definition def:boch-harmonic (Forma armonica)
Una forma $\omega$ con $\Delta_H\omega = 0$ è una **forma armonica su una varietà riemanniana**. Lo spazio delle $k$-forme armoniche di $M$ è $\mathcal{H}^k(M)$.
:::

Una funzione armonica in questo senso è una con $\Delta f = 0$.

::: proposition prop:boch-closed-coclosed (Chiusa e cochiusa)
Sia $M$ compatta. Allora $\Delta_H\omega = 0$ se e solo se $d\omega = 0$ e $\delta\omega = 0$.
:::

::: proof
Se $\Delta_H\omega = 0$, allora tutti e due i termini nell'@eq:boch-energy sono $0$. Il viceversa è chiaro.
:::

In particolare una funzione armonica su una varietà $M$ compatta e connessa è costante. Su $\mathbb{R}$ la funzione $x$ è armonica, ma $dx \ne 0$. Quindi qui $M$ deve essere compatta.

::: proposition prop:boch-shortest (La forma minima di una classe)
Sia $M$ compatta e sia $\omega$ una $k$-forma chiusa.

1. Se $\omega$ è armonica, allora $\|\omega + d\alpha\|^2 = \|\omega\|^2 + \|d\alpha\|^2$ per ogni $\alpha \in \Omega^{k-1}(M)$. Quindi $\omega$ è l'unica forma della sua classe con la norma minima $\|\cdot\|$, e la classe non ha altre forme armoniche.
2. Se nessuna forma della sua classe ha norma minore, allora $\omega$ è armonica.
:::

::: proof
1. $(\omega, d\alpha) = (\delta\omega, \alpha) = 0$. Questo dà la formula, e $\|\omega + d\alpha\| > \|\omega\|$ se $d\alpha \ne 0$. Un'altra forma armonica della classe sarebbe a sua volta l'unica minima.

2. Sia $\alpha = \delta\omega$. La funzione $\|\omega + t \, d\alpha\|^2$ di $t$ ha un minimo in $t = 0$. Lì la sua derivata è $2(\omega, d\alpha) = 2\|\delta\omega\|^2$. Quindi $\delta\omega = 0$.
:::

Nello spazio delle forme, una classe è un sottospazio affine, e la forma armonica è il piede della perpendicolare da $0$ (@fig:boch-shortest). «Minima» è inteso rispetto all'integrale. In singoli punti un'altra forma della classe può essere più corta.

::: figure fig:boch-shortest {fig=g8-boch-shortest width=1.0}
La classe di $dx$ sul toro $\mathbb{R}^2/\mathbb{Z}^2$ con la metrica piatta. (a) Le forme $\omega_t = dx + t\eta$ con $\eta = d\big( \frac{\sqrt2}{2\pi} \sin 2\pi x \big)$ nel piano delle forme ortonormali $dx$ ed $\eta$. Qui $\|\omega_t\|^2 = 1 + t^2$. (b) La lunghezza $|\omega_t|$ nei punti $(x, y)$, per $t = 0$ e $t = 0.6$. Per $t = 0.6$ scende fino a $0.151$, ma $\|\omega_t\| = 1.166$.
:::

## Il teorema di Hodge

::: theorem thm:boch-hodge (Hodge)
Sia $M$ una varietà riemanniana compatta. Ogni classe in $H^k(M)$ contiene esattamente una forma armonica. Quindi $\mathcal{H}^k(M) \cong H^k(M)$, e $\dim \mathcal{H}^k(M) = b_k(M)$.
:::

::: proof
*Al più una.* Questa è la @prop:boch-shortest.

*Almeno una.* Possiamo trattare separatamente ogni componente di $M$. Per $M$ orientabile enunciamo questa parte senza dimostrazione [@demailly2012, Capitolo VI, Teorema 3.17]. La difficoltà è trovare un minimo della norma che sia una forma liscia.

Ora sia $M$ connessa e non orientabile, e sia $\pi \colon \tilde{M} \to M$ il rivestimento doppio degli orientamenti (@prop:stk-double-cover) con la metrica della @prop:rmet-covering-metric. Sia $\sigma$ l'isometria di $\tilde{M}$ che scambia i due fogli. Per una forma chiusa $\eta$ su $M$ sia $\tilde{\omega}$ la forma armonica nella classe di $\pi^*\eta$. Poiché $\sigma^*\pi^*\eta = \pi^*\eta$, la forma armonica $\sigma^*\tilde{\omega}$ sta nella stessa classe. Quindi $\sigma^*\tilde{\omega} = \tilde{\omega}$, e $\tilde{\omega} = \pi^*\omega$ per una forma $\omega$ su $M$. È armonica, perché $\pi$ è un'isometria locale. Sia $\pi^*(\omega - \eta) = d\beta$. Allora anche $\pi^*(\omega - \eta) = d\big( \frac12 (\beta + \sigma^*\beta) \big)$, e questa media è $\pi^*\gamma$ per una forma $\gamma$ su $M$. Quindi $\omega - \eta = d\gamma$.
:::

Il volume previsto G15 dimostra la parte enunciata. Indichiamo in ogni caso quando la usiamo. Il primo membro di $\dim \mathcal{H}^k = b_k$ contiene la metrica, e quello destro no. Questa è la fonte di tutti i teoremi sui $b_k$ in questo capitolo.

## Tre casi a mano

::: example ex:boch-torus (Tori piatti)
Sia $T = \mathbb{R}^n/\Lambda$ un toro piatto, e $x^i$ le coordinate di $\mathbb{R}^n$. Le forme $dx^I = dx^{i_1} \wedge \dots \wedge dx^{i_k}$ sono parallele, quindi tutte le derivate agiscono solo sui coefficienti. Per il @lem:boch-d, @eq:boch-codifferential e la regola $i_{e_j}(dx^i \wedge \alpha) + dx^i \wedge i_{e_j}\alpha = \delta_{ij} \alpha$
$$ \Delta_H \Big( \sum_I f_I \, dx^I \Big) = -\sum_I (\Delta f_I) \, dx^I . $$ {#eq:boch-flat}
Quindi $\omega$ è armonica esattamente quando ogni $f_I$ è costante. Quindi $\dim \mathcal{H}^k(T) = \binom{n}{k}$. Possiamo verificare il teorema di Hodge in due casi. Per $n = 2$ questo numero è $b_k(T)$ per la @prop:drc-torus. Per $k = 1$ è $n$, e $b_1(T) = \dim \operatorname{Hom}(\mathbb{Z}^n, \mathbb{R}) = n$ per la @prop:coh-h1-hom e il @thm:drc-de-rham.
:::

::: example ex:boch-spheres (Sfere)
Sia $0 < k < n$. Per il @thm:drc-spheres ogni $k$-forma chiusa su $S^n$ è esatta. Quindi una forma armonica sta nella classe di $0$, e per la @prop:boch-shortest è $0$. Questo vale per ogni metrica su $S^n$. Per $k = 0$ e $k = n$ le forme armoniche sono le costanti e i loro prodotti per la forma di volume.
:::

::: example ex:boch-groups (Gruppi compatti)
Sia $G$ un gruppo di Lie compatto con una [[bi-invariant-metric|metrica biinvariante]], e sia $\omega$ una $1$-forma invariante a sinistra. Per campi invarianti a sinistra $\nabla_X Y = \frac12 [X, Y]$ (@prop:lcc-biinvariant). Quindi $(\nabla_X \omega)(Y) = -\frac12 \omega([X, Y])$, e
$$ \delta\omega = \tfrac12 \sum_i \omega([e_i, e_i]) = 0 , \qquad d\omega(X, Y) = -\omega([X, Y]) . $$ {#eq:boch-left-invariant}
Quindi $\omega$ è armonica esattamente quando è $0$ su tutti i commutatori. Sulla sfera unitaria $S^3 = SU(2)$ prendi un riferimento ortonormale invariante a sinistra con $[e_1, e_2] = 2e_3$ e le sue permutazioni cicliche. Ogni vettore è un commutatore. Quindi nessuna $1$-forma invariante a sinistra su $S^3$ è chiusa, tranne $0$. Per esempio $de^3 = -2 \, e^1 \wedge e^2$, e $\delta(e^1 \wedge e^2) = -2 \, e^3$, quindi $\Delta_H e^3 = 4 \, e^3$. Queste forme sono autoforme con autovalore $4$ (@exr:boch-einstein-three).
:::

::: check chk:boch-harmonic
1. Trova la $1$-forma armonica su $\mathbb{R}/\mathbb{Z}$ con la metrica $a(x)^2 dx^2$, $a > 0$, nella classe di $dx$.
2. Sia $\varphi$ un'isometria di una varietà $M$ compatta e connessa e $\omega$ una forma armonica. La forma $\varphi^*\omega$ è armonica? Quando vale $\varphi^*\omega = \omega$, se $\varphi$ si collega all'identità con una famiglia liscia di isometrie?
3. Dove nella dimostrazione del @thm:boch-hodge si usa l'unicità?
:::
