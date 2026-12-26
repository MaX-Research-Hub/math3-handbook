---
title: Il problema di Riemann e tempi lunghi
source: content/N9-partial-differential-equations/10-conservation-laws/07-pcs-riemann.md
source_hash: "b07bcfa9"
translator: agent
reviewed_by: ""
---

Il problema dell'@eq:pcs-law con i dati
$$ g(x) = u_- \ \text{ per } x < 0 , \qquad g(x) = u_+ \ \text{ per } x > 0 $$ {#eq:pcs-riemann-data}
con due numeri $u_-$ e $u_+$ è il **problema di Riemann**. I dati hanno lo stesso aspetto a ogni scala, quindi la soluzione dipende solo da $\frac xt$. È il mattone per soluzioni più complesse e per il metodo numerico della @sec:pcs-godunov.

::: theorem thm:pcs-riemann (Il problema di Riemann) {lean="none: needs the entropy solution theory with jumps and fans, which Mathlib does not have"}
Sia $f \in C^1(\mathbb{R})$ strettamente convessa. La soluzione entropica con i dati dell'@eq:pcs-riemann-data è

1. la costante, se $u_- = u_+$;
2. l'urto $u = u_-$ per $x < st$ e $u = u_+$ per $x > st$ con velocità $s = \frac{f(u_+) - f(u_-)}{u_+ - u_-}$, se $u_- > u_+$;
3. il ventaglio della @prop:pcs-fan, se $u_- < u_+$.

Se $f$ è strettamente concava, allora l'urto corrisponde al caso $u_- < u_+$ e il ventaglio al caso $u_- > u_+$.
:::

::: proof
Per il @cor:pcs-unique c'è al più una soluzione entropica. Quindi verifichiamo solo che queste funzioni sono soluzioni entropiche. In ogni caso $u = g$ per $|x| \ge Ct$ con una costante $C$, quindi l'integrale di $|u(x, t) - g(x)|$ è al più $2C|u_+ - u_-|t$, e i dati sono soddisfatti. La parte 1 è chiara.

Parte 2. Per $u_- > u_+$ la condizione della corda (@eq:pcs-chord) è verificata, perché il grafico di una funzione convessa sta sotto le sue corde. La @prop:pcs-entropy-jump con $\sigma(t) = st$ e $D = \mathbb{R} \times (0, \infty)$ dà l'@eq:pcs-entropy.

Parte 3. Sia $u = \varphi(\frac xt)$ il ventaglio e sia $k$ un numero. Allora $\max(\varphi, k)$ è la funzione della @prop:pcs-fan con valori $\max(u_-, k)$ e $\max(u_+, k)$, oppure una costante. Lo stesso vale per $\min(\varphi, k)$. Quindi sia $\max(u, k)$ sia $\min(u, k)$ soddisfano l'equazione integrale per $t > 0$. Per l'@eq:pcs-max-min la differenza delle due equazioni è l'@eq:pcs-entropy, con uguaglianza.

Se $f$ è strettamente concava, poni $v(x, t) = -u(x, t)$ e $F(v) = -f(-v)$. Allora $F$ è strettamente convessa, e $u$ è una soluzione entropica per $f$ se e solo se $v$ lo è per $F$: la disuguaglianza per $u$ e $k$ diventa quella per $v$ e $-k$. L'ordine dei due valori si inverte.
:::

## Urti che si incontrano

Dai problemi di Riemann si possono costruire a mano soluzioni più complesse. Dove due onde si incontrano, si riparte da capo.

::: example ex:pcs-merge (Due urti che si uniscono)
Per l'equazione di Burgers sia $g = 2$ per $x < 0$, $g = 1$ per $0 < x < 1$ e $g = 0$ per $x > 1$. Il primo urto ha velocità $\frac{2 + 1}{2} = \frac32$ e il secondo $\frac{1 + 0}{2} = \frac12$. Si incontrano quando $\frac32 t = 1 + \frac12 t$, cioè per $t = 1$ e $x = \frac32$. Da quel momento i dati sono quelli di un problema di Riemann con $2$ a sinistra e $0$ a destra. Quindi c'è un sol'urto $x = \frac32 + (t - 1) = t + \frac12$ con velocità $1$ (@fig:pcs-merge). Tutti i salti decrescono, quindi la @prop:pcs-entropy-jump si applica ovunque tranne nel punto $(\frac32, 1)$, e un singolo punto non crea problemi (@sec:pcs-integral).

I dati $2$ per $x < \frac12$ e $0$ per $x > \frac12$ danno la stessa soluzione dal tempo $1$ in poi. Lo stato intermedio è scomparso senza lasciare traccia.
:::

::: figure fig:pcs-merge {fig=n9-pcs-merge width=0.7}
La soluzione dell'@ex:pcs-merge nel piano $(x, t)$, con i valori nelle tre regioni e le caratteristiche sottili. Gli urti (linee spesse) si uniscono in $(\frac32, 1)$.
:::

::: example ex:pcs-box (Un urto che incontra un ventaglio)
Per l'equazione di Burgers sia $g = 1$ su $[0, 1]$ e $g = 0$ altrove. In $x = 0$ i dati crescono, e un ventaglio $u = \frac xt$ si propaga tra $x = 0$ e $x = t$. In $x = 1$ decrescono, e un urto si propaga con velocità $\frac12$. Il bordo anteriore $x = t$ del ventaglio incontra l'urto $x = 1 + \frac t2$ per $t = 2$ e $x = 2$.

Dopo questo istante il valore a sinistra dell'urto è $\frac{\sigma}{t}$ e quello a destra è $0$. Quindi l'urto segue
$$ \sigma'(t) = \frac{\sigma(t)}{2t} , \qquad \sigma(2) = 2 , \qquad \text{quindi }  \sigma(t) = \sqrt{2t} . $$ {#eq:pcs-box-shock}
La soluzione è $\frac xt$ per $0 < x < \sqrt{2t}$ e $0$ altrove (@fig:pcs-box). La quantità si conserva: $\int_0^{\sqrt{2t}} \frac xt \, dx = 1$. Il valore massimo è $\sqrt{2/t}$.
:::

::: figure fig:pcs-box {fig=n9-pcs-box width=0.75}
La soluzione con dati $1$ su $[0, 1]$. Il ventaglio è in ombra. L'urto (linea spessa) parte da $x = 1$ con velocità $\frac12$, incontra il bordo del ventaglio in $(2, 2)$ e da lì segue $x = \sqrt{2t}$.
:::

::: example ex:pcs-sine-shock (L'onda sinusoidale dopo la rottura)
Sia $u_t + uu_x = 0$ con $g(x) = \sin x$. Per l'@ex:pfo-breaking-sine la soluzione è regolare fino a $t = 1$, e si rompe in $x = \pi$. Sia $t > 1$. Per la simmetria $u(2\pi - x, t) = -u(x, t)$ cerchiamo un urto fermo in $x = \pi$, con valore $w$ a sinistra e $-w$ a destra. La sua velocità è $\frac{w - w}{2} = 0$, come ci si aspetta.

La caratteristica da $\xi = \pi - z$ trasporta il valore $\sin z$ e arriva in $x = \pi$ al tempo $t$ se
$$ z = t \sin z . $$ {#eq:pcs-sine-shock}
Per $t > 1$ questa ha una e una sola soluzione $z \in (0, \pi)$, perché $\frac{z}{\sin z}$ cresce da $1$ a $\infty$. L'applicazione $\xi \mapsto \xi + t\sin \xi$ è una biiezione da $|\xi| \le \pi - z$ a $|x| \le \pi$: la sua derivata $1 + t\cos \xi$ è almeno $1 - t\cos z = 1 - z\cot z > 0$. Quindi $u$ è regolare tra gli urti ed è $2\pi$-periodica. Il salto decresce e la sua altezza è $2w = 2\sin z = \frac{2z}{t}$. Per $t = \frac\pi2$ vale $z = \frac\pi2$, e l'altezza ha il valore massimo $2$. Per $t = 2$ vale $z = 1.8955$ e $w = 0.9477$. Per $t$ grande, $z$ è vicino a $\pi$ e l'altezza decresce come $\frac{2\pi}{t}$.
:::

## Tempi lunghi

Nell'@ex:pcs-box l'altezza decresce come $\frac{1}{\sqrt t}$. Questo è un fatto generale.

::: proposition prop:pcs-decay (Decadimento) {lean="none: needs the Lax-Oleinik formula, which Mathlib does not have"}
Sia $f \in C^2(\mathbb{R})$ con $f'' \ge \theta > 0$, sia $g$ limitata e integrabile e sia $u$ la soluzione dell'@eq:pcs-lax-oleinik. Allora per ogni $t > 0$ e $x \notin N_t$
$$ |u(x, t)| \le \Big( \frac{2}{\theta t} \int_{-\infty}^\infty |g(y)| \, dy \Big)^{1/2} . $$ {#eq:pcs-decay}
:::

L'idea della dimostrazione: se $u(x, t) = w > 0$, allora per l'@eq:pcs-one-sided $u$ non può essere piccola subito a sinistra di $x$. Lì i valori formano almeno un triangolo di altezza $w$ e base $\theta tw$. La sua area $\frac12 \theta tw^2$ è al più $\int |u(y, t)| \, dy \le \int |g| \, dy$. I dettagli sono l'oggetto dell'@exr:pcs-decay-proof. Per il dato $1$ su $[0, 1]$ la stima è $\sqrt{2/t}$, quindi la costante è ottimale.

Per dati a supporto compatto, la soluzione dell'equazione di Burgers a tempi lunghi è quasi $\frac xt$ tra due urti, e $0$ fuori. Il grafico assomiglia alla lettera N, e la funzione si chiama [onda a N]{.idx}. La @fig:pcs-n-wave mostra un esempio, e la dimostrazione è l'oggetto dell'@exr:pcs-lax1957. Dei dati restano solo due numeri.

::: figure fig:pcs-n-wave {fig=n9-pcs-n-wave width=0.9}
La soluzione di $u_t + uu_x = 0$ con $g = -1$ su $(-1, 0)$, $g = 2$ su $(0, 1)$ e $g = 0$ altrove, ai tempi $t = 0$, $2$ e $8$. Da $t = 2$ in poi, $u = \frac xt$ per $-\sqrt{2t} < x < 2\sqrt t$ e $u = 0$ fuori. Le aree dei due triangoli restano $1$ e $2$.
:::

::: check chk:pcs-riemann
1. Risolvi il problema di Riemann per $f(u) = u^4$ con $u_- = 1$, $u_+ = 0$, e con $u_- = 0$, $u_+ = 1$.
2. A quale istante il valore massimo della soluzione nell'@ex:pcs-box è uguale a $\frac12$?
3. Per i dati $g = 1$ su $[0, 1]$, che cosa resta dei dati al tempo $t = 8$? Da quali punti $y$ vengono i valori?
:::
