---
title: Pullback
source: content/G4-manifolds/08-forms-on-manifolds/03-dfm-pullback.md
source_hash: "fbb3c5b5"
translator: agent
reviewed_by: ""
---

Un'applicazione liscia manda avanti i punti, e quindi porta indietro le forme: per valutare la nuova forma su vettori in $p$, si spingono i vettori in avanti e si valuta la vecchia forma in $F(p)$.

## Un primo esempio

Sia $\eta$ la restrizione di $x \, dy$ alla circonferenza unitaria $S^1$, e sia $c(t) = (\cos t, \sin t)$ l'applicazione da $\mathbb{R}$ a $S^1$. Al tempo $t$, il vettore $\partial_t$ va in $c'(t) = (-\sin t, \cos t)$, e $\eta$ assume su di esso il valore $x \, dy(c'(t)) = \cos t \cdot \cos t$. Quindi la forma su $\mathbb{R}$ che si ottiene da $\eta$ è
$$ c^* \eta = \cos^2 t \, dt . $$
La @fig:dfm-pullback disegna $\eta$ come una striscia di larghezza variabile attorno alla circonferenza, e $c^*\eta$ come il grafico del suo coefficiente. L'integrale di $\cos^2 t$ su un periodo è $\pi$. Il Capitolo 9 chiama questo numero l'integrale di $\eta$ sulla circonferenza.

::: figure fig:dfm-pullback {fig=g4-dfm-pullback width=1.0}
Una $1$-forma su $S^1$ e il suo pullback su $\mathbb{R}$. (a) La restrizione $\eta$ di $x \, dy$ alla circonferenza unitaria, disegnata come una striscia all'esterno della circonferenza, la cui larghezza all'angolo $\theta$ è $0.5$ volte il valore di $\eta$ sulla tangente unitaria, $\cos^2\theta$. La striscia è più larga in $(\pm 1, 0)$ e ha larghezza $0$ in $(0, \pm 1)$. (b) Il pullback $c^* \eta = \cos^2 t \, dt$ mediante $c(t) = (\cos t, \sin t)$, come grafico del suo coefficiente su $[-\pi/2, 5\pi/2]$. La parte ombreggiata su un periodo $[0, 2\pi]$ ha area $\pi$.
:::

## Il pullback e le sue regole

::: definition def:dfm-pullback (Pullback di una forma)
Sia $F \colon M \to N$ un'applicazione liscia e $\omega \in \Omega^k(N)$. Il **pullback della forma** $\omega$ con $F$ è la $k$-forma $F^*\omega$ su $M$ definita da
$$ (F^*\omega)_p(v_1, \dots, v_k) = \omega_{F(p)}\big( dF_p(v_1), \dots, dF_p(v_k) \big) , \qquad v_1, \dots, v_k \in T_pM . $$ {#eq:dfm-pullback}
Per una funzione, $F^* f = f \circ F$.
:::

::: lean def:dfm-pullback
:::

Questo è il pullback dei campi tensoriali dell'@eq:tlie-pullback-tensor, applicato a un campo tensoriale alternato. Lo scambio di $v_i$ e $v_j$ scambia $dF_p(v_i)$ e $dF_p(v_j)$, quindi $F^*\omega$ è alternato. Il Capitolo 7 ha mostrato che è liscia. Non serve che $F$ sia un diffeomorfismo, né che le due varietà abbiano la stessa dimensione: le forme hanno un pullback con ogni applicazione liscia. I campi vettoriali no.

Il pullback segue queste regole, per $\alpha$, $\beta$ forme e $f$ una funzione su $N$, e $G \colon N \to P$ liscia.

1. $F^*$ è lineare, e $F^*(f \alpha) = (f \circ F) \, F^*\alpha$.
2. $F^*(\alpha \wedge \beta) = F^*\alpha \wedge F^*\beta$.
3. $(G \circ F)^* = F^* \circ G^*$, e $\mathrm{id}^* = \mathrm{id}$.
4. $F^*(df) = d(f \circ F)$.

La regola 2 vale perché l'@eq:dfm-wedge si costruisce con i valori di $\alpha$ e $\beta$ sugli stessi vettori, e $F^*$ cambia solo i vettori. La regola 3 è la regola della catena $d(G \circ F)_p = dG_{F(p)} \circ dF_p$. La regola 4 è l'@eq:tlie-pullback-rules. Insieme, le regole permettono di calcolare i pullback in coordinate. Se $F$ ha componenti $y^i = F^i(x)$ in carte, allora le regole 1, 2 e 4 danno
$$ F^*\Big( \sum_I \omega_I \, dy^{i_1} \wedge \dots \wedge dy^{i_k} \Big) = \sum_I (\omega_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k} , \qquad dF^i = \sum_j \frac{\partial F^i}{\partial x^j} \, dx^j . $$ {#eq:dfm-pullback-coordinates}
Per calcolare il pullback si sostituisce $y = F(x)$ e si sviluppa. Questo è il pullback di N2 (@def:pullback-form). Per la curva $c$ qui sopra, $c^*(x \, dy) = \cos t \, d(\sin t) = \cos^2 t \, dt$, come abbiamo trovato. Per le coordinate polari $F(r, t) = (r \cos t, r \sin t)$,
$$ F^*(dx \wedge dy) = (\cos t \, dr - r \sin t \, dt) \wedge (\sin t \, dr + r \cos t \, dt) = r \, dr \wedge dt , $$
poiché $dr \wedge dr = dt \wedge dt = 0$ e $dt \wedge dr = -dr \wedge dt$.

La restrizione di una forma a una sottovarietà è un pullback. Se $\iota \colon S \to M$ è l'inclusione di una sottovarietà regolare, allora $\iota^*\omega$ è $\omega$ valutata sui vettori tangenti a $S$. La forma d'area di $S^2$ è $\iota^*\Phi$ per la forma $\Phi$ dell'@eq:dfm-area-form-r3, e $\eta$ qui sopra è $\iota^*(x \, dy)$.

## Forme di grado massimo e determinanti

Nell'esempio polare il fattore $r$ è il determinante jacobiano di $F$. Questo vale per ogni forma di grado massimo.

::: proposition prop:dfm-top-pullback (Il pullback di una forma di grado massimo) {lean="none: this library has not stated it yet"}
Sia $F \colon M \to N$ un'applicazione liscia tra varietà di dimensione $n$, con carte $(x^j)$ su $M$ e $(y^i)$ su $N$. Allora
$$ F^*\big( g \, dy^1 \wedge \dots \wedge dy^n \big) = (g \circ F) \, \det\Big( \frac{\partial F^i}{\partial x^j} \Big) \, dx^1 \wedge \dots \wedge dx^n . $$ {#eq:dfm-top-pullback}
:::

::: proof
Per la regola 1 basta prendere $g = 1$. Per la @prop:dfm-wedge-basis la forma di grado massimo $F^*(dy^1 \wedge \dots \wedge dy^n)$ è $h \, dx^1 \wedge \dots \wedge dx^n$, dove $h$ è il suo valore su $(\partial_1, \dots, \partial_n)$. Per l'@eq:dfm-pullback e l'@eq:dfm-wedge-det questo valore è $\det\big( dy^i(dF(\partial_j)) \big) = \det\big( \partial F^i / \partial x^j \big)$.
:::

Questa è l'@eq:df-pullback-det di N2, ora tra carte di varietà. Con $F$ l'identità di $M$ e due carte, si ottiene la trasformazione della base delle forme di grado massimo,
$$ d\tilde{x}^1 \wedge \dots \wedge d\tilde{x}^n = \det\Big( \frac{\partial \tilde{x}^i}{\partial x^j} \Big) \, dx^1 \wedge \dots \wedge dx^n , $$ {#eq:dfm-top-change}
il caso $k = n$ dell'@eq:dfm-basis-change. Un cambio di variabili in un integrale moltiplica la funzione integranda per il valore assoluto di questo determinante. Questo è il motivo per cui il Capitolo 9 ha bisogno degli orientamenti per integrare forme.

::: example ex:dfm-stereo-pullback (La forma d'area nella carta stereografica)
Sia $\sigma = \varphi_N^{-1} \colon \mathbb{R}^2 \to S^2$ l'inversa della carta stereografica, l'@eq:smf-stereo-inverse. Dimostriamo l'@eq:dfm-area-stereo, cioè $\sigma^*\omega = -4 (1 + u^2 + v^2)^{-2} \, du \wedge dv$. Per la @prop:dfm-wedge-basis, $\sigma^*\omega = h \, du \wedge dv$ con
$$ h = \omega(\sigma_u, \sigma_v) = \det(\sigma, \sigma_u, \sigma_v) , $$
dove $\sigma_u$ e $\sigma_v$ sono le derivate parziali di $\sigma$. Il Capitolo 7 ha trovato la metrica rotonda in questa carta, $4(du^2 + dv^2)/D^2$ con $D = 1 + u^2 + v^2$ (@prop:tlie-round-metric). Quindi $\sigma_u$ e $\sigma_v$ sono ortogonali, ognuno di lunghezza $2/D$. Il loro prodotto vettoriale è normale alla sfera in $\sigma$, di lunghezza $4/D^2$, quindi $h = \pm 4/D^2$. La funzione $h$ è continua sul piano connesso e non è mai $0$, quindi il suo segno è costante. All'origine, $\sigma = (0, 0, -1)$, $\sigma_u = (2, 0, 0)$ e $\sigma_v = (0, 2, 0)$, quindi $h = \det(-e_3, 2e_1, 2e_2) = -4$. Quindi $h = -4/D^2$ ovunque.

Ora confronta con le coordinate sferiche dell'@ex:dfm-area-spherical. Un punto con coordinate $(\varphi, \theta)$ ha coordinate stereografiche $u = \rho \cos\theta$, $v = \rho \sin\theta$ con $\rho = \sin\varphi / (1 - \cos\varphi) = \cot(\varphi/2)$. Quindi $\rho$ varia da $\sqrt{3}$ per $\varphi = \pi/3$ a $1$ per $\varphi = \pi/2$, e la cella della @fig:dfm-area-form è il settore del riquadro (c). Per l'esempio delle coordinate polari, $du \wedge dv = \rho \, d\rho \wedge d\theta = \rho \rho'(\varphi) \, d\varphi \wedge d\theta$, con $\rho' = -1/(2\sin^2(\varphi/2))$. Poiché $1 + \rho^2 = 1/\sin^2(\varphi/2)$,
$$ -\frac{4}{(1 + \rho^2)^2} \, \rho \rho' = 4 \sin^4\frac{\varphi}{2} \cdot \frac{\cot(\varphi/2)}{2\sin^2(\varphi/2)} = 2 \sin\frac{\varphi}{2} \cos\frac{\varphi}{2} = \sin\varphi . $$
Quindi l'@eq:dfm-area-stereo si trasforma nell'@eq:dfm-area-spherical, come deve essere per l'@eq:dfm-top-change.
:::

## L'applicazione di Hopf

Un pullback può portare una forma su una varietà di dimensione maggiore. Sia $h \colon S^3 \to S^2$ l'applicazione di Hopf dell'@eq:sie-hopf. Qui la indichiamo con $h$, perché $H$ sarà un hamiltoniano nella @sec:dfm-symplectic. Con $z_1 = x_1 + i y_1$ e $z_2 = x_2 + i y_2$, è la restrizione dell'applicazione polinomiale
$$ h(x_1, y_1, x_2, y_2) = \big( 2(x_1 x_2 + y_1 y_2), \ 2(y_1 x_2 - x_1 y_2), \ x_1^2 + y_1^2 - x_2^2 - y_2^2 \big) . $$
Le sue fibre sono le circonferenze $\{ (\lambda z_1, \lambda z_2) : \lvert \lambda \rvert = 1 \}$ della @prop:sie-hopf-map, disegnate nella @fig:sie-hopf.

::: example ex:dfm-hopf-pullback (Il pullback di Hopf della forma d'area)
Dimostriamo che, sugli spazi tangenti di $S^3$,
$$ h^*\omega = -4 \, (dx_1 \wedge dy_1 + dx_2 \wedge dy_2) . $$ {#eq:dfm-hopf-pullback}
Prendi prima il punto $q = (1, 0, 0, 0)$. Allora $h(q) = (0, 0, 1)$, dove $\omega = dx \wedge dy$ su $T_{h(q)}S^2$, il piano $(x, y)$. Lo spazio tangente $T_qS^3$ è generato da $\partial_{y_1}$, $\partial_{x_2}$ e $\partial_{y_2}$. Su di esso, i differenziali delle prime due componenti di $h$ sono $2 \, dx_2$ e $-2 \, dy_2$. Per la regola 2, $h^*\omega = (2 \, dx_2) \wedge (-2 \, dy_2) = -4 \, dx_2 \wedge dy_2$ in $q$. Il secondo membro dell'@eq:dfm-hopf-pullback coincide, poiché $dx_1 = 0$ su $T_qS^3$.

Per gli altri punti, usa la simmetria. Una matrice unitaria $2 \times 2$ $A$ di determinante $1$ agisce su $S^3 \subseteq \mathbb{C}^2$, e lascia invariante $dx_1 \wedge dy_1 + dx_2 \wedge dy_2$. Esiste una rotazione $R_A$ di $\mathbb{R}^3$ tale che $h(Az) = R_A \, h(z)$, e una rotazione lascia invariata $\omega$, poiché $\det(Rp, Rv, Rw) = \det(p, v, w)$. Queste matrici mandano $q$ in ogni punto di $S^3$, quindi l'@eq:dfm-hopf-pullback vale ovunque per la regola 3. Il pacchetto verifica l'affermazione in $20$ punti casuali di $S^3$ con vettori tangenti casuali, con precisione $10^{-9}$.
:::

Il campo delle fibre $V = (-y_1, x_1, -y_2, x_2)$ è la velocità della circonferenza $\lambda = e^{it}$ nella fibra. Soddisfa $i_V(h^*\omega) = 0$, poiché $dh(V) = 0$. Quindi $h^*\omega$ è una $2$-forma su una varietà di dimensione $3$ ed è $0$ lungo le fibre, e in ogni punto di $S^3$ il suo nucleo è la retta generata da $V$. La @sec:dfm-closed-exact la confronta con $\omega$: la forma $h^*\omega$ è la derivata di una $1$-forma su $S^3$, mentre $\omega$ non lo è su $S^2$.

::: check chk:dfm-pullback
1. Calcola $c^*(x \, dx + y \, dy)$ per $c(t) = (\cos t, \sin t)$, e spiega il risultato con la regola 4.
2. Sia $F(u, v) = (u + v, uv)$. Calcola $F^*(dx \wedge dy)$ con l'@eq:dfm-top-pullback. Dove è $0$?
3. Sia $a(p) = -p$ su $S^2$. Usa l'@eq:dfm-pullback per dimostrare che $a^*\omega = -\omega$.
:::
