---
title: Residui
source: content/G6-riemann-surfaces/03-forms-on-surfaces/06-sdf-residues.md
source_hash: "0f5705eb"
translator: agent
reviewed_by: ""
---

Il coefficiente di $1/z$ nella serie di Laurent di un differenziale non dipende dalla carta. È il residuo. Su una superficie compatta i residui di un differenziale meromorfo hanno somma $0$. Questo limita i punti in cui una funzione meromorfa può avere poli.

## Il residuo in un punto

::: definition def:sdf-residue (Residuo di un differenziale)
Sia $p \in X$ e sia $\omega$ un differenziale olomorfo su $U \setminus \{ p \}$ per un intorno $U$ di $p$. Sia $z$ una carta centrata in $p$ e $\omega = f(z) \, dz$ con la serie di Laurent $f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$ per $0 < |z| < r$. Il **residuo di un differenziale meromorfo** $\omega$ in $p$ è
$$ \operatorname{Res}_p \omega = c_{-1} . $$ {#eq:sdf-residue}
Usiamo la stessa definizione quando $p$ è una singolarità essenziale.
:::

::: lean def:sdf-residue
:::

::: proposition prop:sdf-residue-chart (Il residuo non dipende dalla carta) {lean="none: Mathlib has no rule for the change of Laurent coefficients under a holomorphic change of coordinate"}
Per ogni $\rho > 0$ abbastanza piccolo, $\operatorname{Res}_p \omega = \frac{1}{2 \pi i} \int_{|z| = \rho} \omega$, dove la circonferenza è percorsa in senso antiorario. Il numero $\operatorname{Res}_p \omega$ è lo stesso per ogni carta centrata in $p$.
:::

::: proof
La formula è l'@eq:res-residue-integral nella carta $z$. Sia $w$ un'altra carta centrata in $p$ e sia $c'_{-1}$ il coefficiente di $\omega$ in $w$. Per $\rho$ piccolo la circonferenza $|z| = \rho$ è un cammino chiuso in un disco privato del centro $0 < |w| < r'$. Il suo numero di avvolgimento nel piano $w$ rispetto a $0$ è il numero di zeri di $w(z)$ in $|z| < \rho$ (@thm:argp-argument-principle), ed è $1$. Quindi per il @thm:res-residue-theorem nella carta $w$ l'integrale di $\omega$ lungo di esso è $2 \pi i \, c'_{-1}$. Quindi $c'_{-1} = c_{-1}$.
:::

Una funzione non ha residuo su una superficie: nella carta $w = 2z$ la funzione $1/z$ è $2/w$. Ma $dz/z = dw/w$.

Per la @prop:sdf-residue-chart il residuo di $dF$ è $0$ se $F$ è olomorfa su $U \setminus \{ p \}$, poiché l'integrale di $dF$ lungo un laccio è $0$. Per una funzione meromorfa $f \neq 0$ la formula dopo l'@eq:sdf-order-df dà
$$ \operatorname{Res}_p \frac{df}{f} = \operatorname{ord}_p f . $$ {#eq:sdf-residue-log}

## Il teorema dei residui

::: theorem thm:sdf-residue-theorem (Teorema dei residui su una superficie compatta) {lean="none: Mathlib has no integration of forms on a compact surface and no theorem of Stokes on a manifold"}
Sia $X$ una superficie di Riemann compatta, $S \subset X$ un insieme finito e $\omega$ un differenziale olomorfo su $X \setminus S$. Allora
$$ \sum_{p \in S} \operatorname{Res}_p \omega = 0 . $$ {#eq:sdf-residue-theorem}
In particolare, i residui di un differenziale meromorfo su $X$ hanno somma $0$.
:::

::: proof
Per ogni $p \in S$ prendi una carta $z_p$ centrata in $p$ e un disco chiuso $D_p = \{ |z_p| \leq \rho \}$, abbastanza piccolo perché i dischi siano disgiunti. Sia $M$ la superficie $X$ privata degli interni dei dischi. È compatta con bordo liscio, e $\omega$ è chiusa su di essa per il @thm:sdf-closed. Con l'orientazione del bordo $M$ sta alla sinistra di $\partial M$, quindi $\partial M$ percorre ogni circonferenza $|z_p| = \rho$ in senso orario (@fig:sdf-residues). Per l'@eq:sdf-stokes e la @prop:sdf-residue-chart,
$$ 0 = \int_M d\omega = \int_{\partial M} \omega = - \sum_{p \in S} \int_{|z_p| = \rho} \omega = - 2 \pi i \sum_{p \in S} \operatorname{Res}_p \omega . $$
Un differenziale meromorfo sulla superficie compatta $X$ ha un numero finito di poli, quindi la prima parte si applica.
:::

::: figure fig:sdf-residues {fig=g6-sdf-residues width=0.75}
La dimostrazione del teorema dei residui su una superficie di genere $2$. Vengono rimossi i dischi attorno ai poli $p_1, p_2, p_3$. Il resto $M$ è tratteggiato.
:::

Questo è il **teorema dei residui sulle superfici compatte**. Se $D \subseteq X$ è una regione compatta qualsiasi con bordo liscio e $\omega$ è olomorfa in un intorno di $D$ tranne che in un numero finito di punti interni di $D$, la stessa dimostrazione dà
$$ \int_{\partial D} \omega = 2 \pi i \sum_{p \in D} \operatorname{Res}_p \omega . $$ {#eq:sdf-residue-region}

## Due casi

*La sfera.* Sia $f$ olomorfa su $\mathbb{C}$ tranne che in un numero finito di punti, e sia $\omega = f(z) \, dz$. In $\infty$, con $w = 1/z$, si ha $\omega = - f(1/w) \, dw/w^2$. Se $f(z) = \sum c_n z^n$ per $|z|$ grande, allora $\operatorname{Res}_\infty \omega = - c_{-1}$, il numero $\operatorname{Res}(f, \infty)$ di N5. Quindi l'@eq:sdf-residue-theorem su $\mathbb{P}^1$ è di nuovo il @thm:res-sphere-sum.

*Il toro.* Una funzione meromorfa su $\mathbb{C}/\Lambda$ è una funzione ellittica $f$, e $\operatorname{Res}_{[a]} (f \, dz) = \operatorname{Res}(f, a)$. Questo dà il @thm:ell-residue-sum.

::: proposition prop:sdf-elliptic-residue (Mai un solo polo semplice) {lean="none: the proof needs the residue theorem on a parallelogram, which Mathlib does not have"}
Sia $f$ una funzione meromorfa su $\mathbb{C}/\Lambda$. I residui di $f \, dz$ hanno somma $0$. Quindi $f$ non può avere un solo polo, semplice.
:::

::: proof
Il primo enunciato è il @thm:sdf-residue-theorem. In un polo semplice il residuo di $f \, dz$ non è $0$, poiché $dz$ non ha zeri. Quindi un solo polo, semplice, darebbe una somma diversa da $0$.
:::

## Un vincolo sui poli

Sia $X$ compatta, $f$ una funzione meromorfa e $\omega$ un differenziale olomorfo su $X$. Allora $f \omega$ è un differenziale meromorfo, e
$$ \sum_{p \in X} \operatorname{Res}_p (f \omega) = 0 \quad \text{per ogni } \omega \in \Omega(X) . $$ {#eq:sdf-pole-constraint}
Ogni $\omega$ dà un'equazione lineare sulle parti principali di $f$ nei suoi poli. Su $\mathbb{P}^1$ non c'è nessuna equazione, poiché $\Omega(\mathbb{P}^1) = 0$, e per la decomposizione in fratti semplici ogni scelta di parti principali in un numero finito di punti si realizza (@prop:rsurf-sphere-functions).

::: example ex:sdf-two-poles (Due poli semplici su $y^2 = x^5 - 1$)
Sia $f$ una funzione meromorfa su $X$, la superficie $y^2 = x^5 - 1$, con esattamente due poli, tutti e due semplici, in $p_1 = (x_1, y_1)$ e $p_2 = (x_2, y_2)$ con $y_1, y_2 \neq 0$. Vicino a $p_j$ la funzione $x - x_j$ è una carta, e $f = a_j/(x - x_j) + \cdots$ con $a_j \neq 0$. I differenziali $dx/y$ e $x \, dx/y$ danno $a_1/y_1 + a_2/y_2 = 0$ e $a_1 x_1/y_1 + a_2 x_2/y_2 = 0$. Quindi $(x_1 - x_2) \, a_1/y_1 = 0$ e $x_1 = x_2$. Poiché $p_1 \neq p_2$, si ha $y_2 = - y_1$, e allora $a_1 = a_2$. Quindi i due poli devono stare sopra uno stesso punto del piano $x$. La funzione $1/(x - x_1)$ ha questi poli.
:::

Il Capitolo 6 mostra che questo è l'unico vincolo: le parti principali in un numero finito di punti di una superficie compatta vengono da una funzione meromorfa esattamente quando l'@eq:sdf-pole-constraint vale per ogni $\omega \in \Omega(X)$.

::: check chk:sdf-residues
1. Trova i residui di $z^3 \, dz/(z^2 - 1)$ in tutti i punti di $\mathbb{P}^1$ e verifica la loro somma.
2. Un differenziale meromorfo su una superficie compatta può avere esattamente un polo, semplice? Può avere esattamente un polo, doppio?
3. Trova tutti i residui di $x^2 \, dx/y$ su $y^2 = x^5 - 1$.
:::
