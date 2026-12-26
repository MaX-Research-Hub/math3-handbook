---
title: Soluzioni
source: content/N9-partial-differential-equations/02-transport-characteristics/solutions.md
source_hash: "8ed350b6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pfo-opening
1. $u = \sin(x + 2t)$. La velocità è $-2$, quindi l'onda si muove verso sinistra.
2. $u = e^{-t}(x - 3t)^2$. Allora $u_t = -u - 6e^{-t}(x - 3t)$ e $3u_x = 6e^{-t}(x - 3t)$, quindi $u_t + 3u_x + u = 0$.
3. Il fumo arriva quando $x - bt < 0$, cioè dopo $t = 3$. La lettura è costante quando $6 - 2t \le -1$, a partire da $t = 3.5$.
:::

::: answer chk:pfo-flow
1. Il flusso è $\varphi_t(x, y) = (x + t, ye^{2t})$, quindi $u = g(x - t, ye^{-2t})$.
2. La funzione è costante sulle rette di direzione $(2, 3)$. Quindi $u = f(3x - 2y)$ con $f \in C^1(\mathbb{R})$.
3. $\omega(1) = 1$, quindi l'angolo è $\pi$. La particella che si trova in $(1, 0)$ al tempo $\pi$ è partita da $(-1, 0)$, e $u(1, 0, \pi) = -1$.
:::

::: answer chk:pfo-quasilinear
1. $x' = 1$, $y' = z$, $z' = -z$. Quindi $x = x_0 + s$, $z = z_0 e^{-s}$ e $y = y_0 + z_0(1 - e^{-s})$.
2. Su $y = 1$ la tangente è $(1, 0)$ e $a = (1, x)$, con determinante $x$. I dati sono non caratteristici per $x \ne 0$. Su $y = x$ la tangente è $(1, 1)$ e $a = (x, x)$, quindi sono caratteristici in ogni punto.
3. $x = \xi + s$, $y = s$, $z' = z^2$, $z(0) = 1$ danno $u = \frac{1}{1 - y}$, per $y < 1$.
:::

::: answer chk:pfo-breaking
1. Per $\arctan$ vale $F' > 0$ e $T = \infty$. Per $-\arctan$ il minimo di $F' = -\frac{1}{1 + x^2}$ è $-1$, quindi $T = 1$.
2. La velocità $F = (1 + x)^{-2}$ è positiva, quindi i valori si spostano verso destra. Decresce, quindi i valori maggiori raggiungono quelli minori e il profilo diventa più ripido.
3. Qui $F' = -3x^2$ ha estremo inferiore $-\infty$. Quindi $T = 0$, e la parte 2 del @thm:pfo-breaking esclude ogni $T' > 0$.
:::

::: answer chk:pfo-continuity
1. $\operatorname{div} b = 3$ e $J_t = e^{3t}$. Quindi $\rho = e^{-3t} \rho_0(e^{-t}x)$.
2. La derivata è $\int \rho_t \, dx + \rho b \big|_{\varphi_t(\xi_1)}^{\varphi_t(\xi_2)} = \int \big( \rho_t + (\rho b)_x \big) dx = 0$.
3. Sì: $\partial_1 x_2 + \partial_2(-\sin x_1) = 0$.
:::

::: answer chk:pfo-population
1. $u = g(a - t)$ per $a \ge t$, e $u = 0$ per $a < t$.
2. $P' = u(0, t) - \mu P = (\beta_0 - \mu)P$, quindi $P(t) = P(0)e^{(\beta_0 - \mu)t}$.
3. In generale no. $R_0$ raddoppia, ma con tassi costanti $r_0$ passa da $\beta_0 - \mu$ a $2\beta_0 - \mu$.
:::

::: answer chk:pfo-generalized
1. In tutti i punti con $x \ne bt$.
2. $\int_0^\infty \int \psi_t \, dx \, dt = -\int \psi(x, 0) \, dx$. Ogni $\psi$ con $\int \psi(x, 0) \, dx \ne 0$ lo mostra.
3. $|g_k(x - bt) - g(x - bt)| \le \sup |g_k - g| \to 0$ per ogni $x$ e $t$.
:::

::: answer chk:pfo-upwind
1. $\lambda = 20\tau \le 1$, quindi $0 < \tau \le 0.05$.
2. Dopo un passo $U_1 = \frac12$, dopo due passi $U_1 = \frac34$ e $U_2 = \frac14$. I valori per $j \le 0$ restano $1$, gli altri restano $0$.
3. Per $\lambda = 1$ lo schema copia il vicino a sinistra, e il vento percorre esattamente una cella in un passo di tempo. Se $b(x)$ varia, allora $\frac{b(x)\tau}{h} = 1$ non può valere in ogni punto della griglia.
:::

## Soluzioni

::: solution exr:pfo-gauss-shift
Per la @prop:pfo-constant, $u = e^{-(x - 3t)^2}$. Per $t = 2$ il massimo è $1$, in $x = 6$.
:::

::: solution exr:pfo-growth-line
Parti da $(\xi, 0)$. Allora $x = \xi + s$, $y = 2s$ e $z = \xi e^s$. Quindi $s = \frac y2$, $\xi = x - \frac y2$ e $u = (x - \frac y2)e^{y/2}$. Verifica: $u_x = e^{y/2}$ e $2u_y = -e^{y/2} + u$, con somma $u$. I dati sono non caratteristici, e ogni retta caratteristica incontra $y = 0$ una sola volta, quindi la soluzione è unica.
:::

::: solution exr:pfo-linear-field
L'equazione $x' = x$ dà le curve $(\xi e^t, t)$, che si diradano allontanandosi dalla retta verticale $x = 0$. La soluzione è $u = g(xe^{-t})$, per il @thm:pfo-transport. Per $t \to \infty$ tende a $g(0)$, perché $g$ è continua: i valori vicino a $0$ si distribuiscono su tutta la retta.
:::

::: solution exr:pfo-tanh
$F' = -\cosh^{-2} x$ ha minimo $-1$ in $0$. Quindi $T = 1$. Poiché $g(0) = 0$, la soluzione si rompe in $x = 0$.
:::

::: solution exr:pfo-hyperbolas
1. Le caratteristiche $(x_0 e^s, y_0 e^{-s})$ sono rami delle iperboli $xy = \text{const}$. Nel quadrante aperto, quella per $(x, y)$ incontra la diagonale una volta, in $(\sqrt{xy}, \sqrt{xy})$. Una soluzione è costante lungo di essa, quindi $u(x, y) = xy$, e questa è una soluzione.
2. Entrambe le funzioni hanno la forma $f(xy)$ con $f$ di classe $C^1$, precisamente $f(p) = p$ e $f(p) = p + \min(p, 0)^2$. Quindi $xu_x - yu_y = xyf' - xyf' = 0$. Sulla diagonale $p = x^2 \ge 0$ e $f(p) = x^2$. Le caratteristiche con $xy < 0$ non incontrano mai la diagonale, quindi i dati lì non dicono niente. Determinano $u$ dove $xy > 0$, come nella parte 1.
:::

::: solution exr:pfo-source
Il primo termine $e^{-ct}g(x - bt)$ è di classe $C^1$ e risolve l'equazione con $f = 0$, per la regola del prodotto. Per il secondo, prolunga $f$ ponendo $f(x, s) = f(x, 0)$ per $s < 0$. Sia $G(x, t, s) = e^{-c(t - s)} f(x - b(t - s), s)$. È continua, con derivate continue $\nabla_x G$ e
$$ G_t = -cG - b \cdot \nabla_x G . $$
Qui $s$ è fisso, quindi non serve alcuna derivata di $f$ rispetto all'ultima variabile. Sia $V(x, t, r) = \int_0^r G(x, t, s) \, ds$. Per il @lem:li-differentiate-under su rettangoli compatti, le derivate di $V$ rispetto a $x$ e $t$ sono gli integrali delle derivate di $G$, e sono continue. Inoltre $V_r = G(x, t, r)$ è continua. Quindi $V$ è di classe $C^1$, e per la regola della catena $v(x, t) = V(x, t, t)$ è di classe $C^1$ con
$$ v_t = G(x, t, t) + \int_0^t G_t \, ds = f(x, t) - cv - b \cdot \nabla v . $$
Quindi $v$ risolve l'@eq:pfo-source, e $v(x, 0) = 0$. La somma dei due termini ha valore iniziale $g$.
:::

::: solution exr:pfo-quasilinear-line
Il sistema $x' = z$, $y' = 1$, $z' = 1$ a partire dal punto $(\xi, \xi, \frac\xi2)$ dà $y = \xi + s$, $z = \frac\xi2 + s$ e $x = \xi + \frac{\xi s}{2} + \frac{s^2}{2}$. Con $s = y - \xi$ ottieni $x = \xi + \frac{y(y - \xi)}{2}$, quindi $\xi = \frac{2x - y^2}{2 - y}$. Allora
$$ u = y - \frac\xi2 = \frac{4y - y^2 - 2x}{2(2 - y)} . $$
Su $y = x$ questo dà $\frac{2x - x^2}{2(2 - x)} = \frac x2$. La tangente è $(1, 1)$ e la direzione è $(\frac\xi2, 1)$. Sono parallele solo per $\xi = 2$, nel punto $(2, 2)$. La formula dà una soluzione per $y < 2$, e non ha significato per $y = 2$, quindi $c = 2$.
:::

::: solution exr:pfo-only-zero
Fissato un versore $\omega$, sia $w(r) = r u(r\omega)$ per $0 \le r \le 1$. Allora $w' = u + r\omega \cdot \nabla u(r\omega) = 0$. Quindi $w(r) = w(0) = 0$, e $u(r\omega) = 0$ per $r > 0$. Per continuità $u(0) = 0$. Senza il centro, lo stesso calcolo dà $u = \frac{f(\omega)}{r}$ con $f$ di classe $C^1$ sulla circonferenza. Queste funzioni sono omogenee di grado $-1$, come nell'@ex:pfo-euler con $k = -1$. Non sono limitate vicino a $0$, a meno che non sia $f = 0$.
:::

::: solution exr:pfo-square-integral
Per il @thm:pfo-transport, $u(x, t) = g(\varphi_{-t}(x))$. Sostituisci $x = \varphi_t(\xi)$, che è una biiezione $C^1$ con determinante jacobiano $J_t = 1$ per l'@eq:pfo-jacobian:
$$ \int u(x, t)^2 \, dx = \int g(\xi)^2 J_t(\xi) \, d\xi = \int g(\xi)^2 \, d\xi . $$
Gli integrali sono finiti, poiché $g$ è continua a supporto compatto. La stessa dimostrazione vale per ogni $h$ continua con $h(0) = 0$, poiché allora $h \circ g$ ha supporto compatto. Se $h(0) \ne 0$, l'integrale su $\mathbb{R}^n$ non converge.
:::

::: solution exr:pfo-characteristic-data
Sia $e \ne 0$ un vettore normale a $a$, e scrivi i punti come $x = x_0 + sa + re$. Nelle coordinate $(s, r)$ l'equazione è $u_s + cu = 0$. Le sue soluzioni $C^1$ sono $u = e^{-cs}w(r)$ con $w \in C^1(\mathbb{R})$ arbitraria. Su $L$, dove $r = 0$, ottieni $u = e^{-cs}w(0)$. Se $g' + cg = 0$, allora $g(s) = e^{-cs}g(0)$, e ogni $w$ con $w(0) = g(0)$ dà una soluzione, per esempio $w(r) = g(0) + \kappa r$ per ogni $\kappa \in \mathbb{R}$. Se $g' + cg \ne 0$ in qualche punto, allora $g$ non è un multiplo di $e^{-cs}$, e non esiste nessuna soluzione.
:::

::: solution exr:pfo-cube-root
1. $\Phi_T' = 1 + Tg'$ è $0$ in $\xi_0$. Poiché $g'$ ha lì un minimo, $g''(\xi_0) = 0$ e quindi $\Phi_T''(\xi_0) = 0$. La derivata terza è $Tg'''(\xi_0)$. Abbiamo $\Phi_T' \ge 0$, con $0$ solo in punti isolati, quindi $\Phi_T$ è strettamente crescente. Poiché $g$ è limitata, $\Phi_T$ è illimitata in entrambe le direzioni ed è una biiezione.
2. Sia $x = \Phi_T(\xi)$ e $\eta = \xi - \xi_0$. Allora $\Phi_T(\xi_0) = x^*$, e la formula di Taylor dà $x - x^* = \frac16 Tg'''(\xi_0) \eta^3 (1 + o(1))$. L'inversa di $\Phi_T$ è continua, quindi $\eta \to 0$ per $x \to x^*$, e $\eta = \big( \frac{6(x - x^*)}{Tg'''(\xi_0)} \big)^{1/3}(1 + o(1))$. Ora $u - g(\xi_0) = g(\xi) - g(\xi_0) = -\frac1T \eta (1 + o(1))$.
3. Per la gobba, $\xi_0 = \frac{1}{\sqrt3}$, $x^* = \sqrt3$ e $g'' = (6\xi^2 - 2)(1 + \xi^2)^{-3}$. In $\xi_0$ il primo fattore è $0$, quindi $g'''(\xi_0) = 12\xi_0 (1 + \xi_0^2)^{-3} = \frac{12}{\sqrt3} \cdot \frac{27}{64} = \frac{81}{16\sqrt3}$. Allora $Tg'''(\xi_0) = \frac{8}{3\sqrt3} \cdot \frac{81}{16\sqrt3} = \frac92$, e
$$ u(x, T) - \tfrac34 \approx -\tfrac{3\sqrt3}{8} \big( \tfrac43 (x - \sqrt3) \big)^{1/3} . $$
Per il seno, $\xi_0 = x^* = \pi$, $T = 1$ e $g'''(\pi) = 1$. I minimi di $g'$ sono nei punti isolati $\pi + 2\pi k$. Si ottiene $u \approx -\big( 6(x - \pi) \big)^{1/3}$. In entrambi i casi la tangente è verticale, come per una radice cubica.
:::

::: solution exr:pfo-two-transports
1. $v_t - cv_x = u_{tt} + cu_{xt} - cu_{tx} - c^2 u_{xx} = 0$, per il @thm:schwarz. Quindi $v(x, t) = v_0(x + ct)$ con $v_0 = v(\cdot, 0) = h + cg'$, che è di classe $C^1$.
2. Per la @prop:pfo-source con smorzamento $0$ e termine noto $v$,
$$ u(x, t) = g(x - ct) + \int_0^t v_0\big( x - c(t - s) + cs \big) \, ds = g(x - ct) + \frac{1}{2c} \int_{x - ct}^{x + ct} (h + cg') \, dy , $$
con $y = x - ct + 2cs$. La parte con $g'$ è $\frac12 \big( g(x + ct) - g(x - ct) \big)$, e la formula segue.
:::

::: solution exr:pfo-population
Parte 3. Sia $\psi(r) = \int_0^A e^{-ra}\beta(a)S(a) \, da$. Poiché $\int \beta > 0$ e $\beta$ è continua a tratti, $\beta \ge \delta > 0$ su un intervallo $[\alpha, \alpha']$ con $0 < \alpha < \alpha'$, e $S > 0$. Quindi $\psi$ è strettamente decrescente. È continua, perché la funzione integranda è limitata per $r$ in un intervallo limitato (per il @thm:mct-dominated). Per $r > 0$ vale $\psi(r) \le \frac{\sup \beta}{r} \to 0$ per $r \to \infty$. Per $r < 0$ vale $\psi(r) \ge \delta S(\alpha')(\alpha' - \alpha)e^{-r\alpha} \to \infty$ per $r \to -\infty$. Quindi l'equazione $\psi(r) = 1$ ha una e una sola radice $r_0$. Poiché $\psi(0) = R_0$ e $\psi$ decresce, $r_0 > 0$ se e solo se $R_0 > 1$, e $r_0 = 0$ se e solo se $R_0 = 1$.

Parte 4. Per la parte 2 e la linearità, $v = u - c_1 e^{r_0 t}w_0$ è una soluzione $C^1$ dell'@eq:pfo-age e dell'@eq:pfo-births, e $v(a, 0) = g - c_1 w_0 \ge 0$. Sostituisci l'@eq:pfo-age-solution per $v$ nell'@eq:pfo-births. La parte dell'integrale su $a \ge t$ contiene solo $v(a - t, 0) \ge 0$, quindi
$$ D(t) \ge \int_0^t \beta(a)S(a)D(t - a) \, da . $$
Sia $D^- = \max(-D, 0)$ e $K = \sup \beta$. Poiché $D \ge -D^-$ e $S \le 1$, ottieni $D(t) \ge -K\int_0^t D^-(s) \, ds$, e quindi $D^-(t) \le K\int_0^t D^-(s) \, ds$. Per la disuguaglianza di Grönwall (@thm:dep-gronwall) $D^- = 0$. Quindi $D \ge 0$, e l'@eq:pfo-age-solution dà $v \ge 0$. La maggiorazione si ottiene con lo stesso ragionamento per $c_2 e^{r_0 t}w_0 - u$.
:::

::: solution exr:pfo-spread
1. Per induzione su $k$ e usando $\binom{k}{m} + \binom{k}{m-1} = \binom{k+1}{m}$, $U_j^k = \sum_m w_m U_{j-m}^0$. Qui $U_{j-m}^0 = 1$ esattamente per $m \ge j$. La seconda identità è il teorema binomiale per $\big( \lambda e^s + 1 - \lambda \big)^k$, moltiplicato per $e^{-k\lambda s}$. Sia $q = \lambda(1 - \lambda)$. La parentesi ha sviluppo
$$ p(s) = 1 + \tfrac{q}{2}s^2 + \tfrac{q(1 - 2\lambda)}{6}s^3 + \tfrac{q(1 - 3q)}{24}s^4 + \dots , $$
poiché $\lambda(1 - \lambda)^4 + (1 - \lambda)\lambda^4 = q(1 - 3q)$. A sinistra, i coefficienti di $\frac{s^2}{2}$ e $\frac{s^4}{24}$ sono le due somme. In $p(s)^k$ valgono $kq = \sigma^2$ e
$$ kq(1 - 3q) + 24 \tbinom k2 \tfrac{q^2}{4} = 3k^2q^2 + kq(1 - 6q) \le 3\sigma^4 + \sigma^2 . $$
2. Per $j > N$ la differenza è $\sum_{m \ge j} w_m$, mentre per $j \le N$ è $1 - \sum_{m \ge j} w_m = \sum_{m < j} w_m$. Nella somma su $j > N$ ogni $w_m$ con $m > N$ compare $m - N$ volte. Nella somma su $j \le N$ ogni $w_m$ con $m < N$ compare $N - m$ volte.
3. Sia $E_p = \sum_m |m - N|^p w_m$. Per la disuguaglianza di Cauchy-Schwarz con $\sum w_m = 1$ vale $E_1 \le E_2^{1/2} = \sigma$. L'errore è al più $h\sigma = \sqrt{h^2 k\lambda(1 - \lambda)} = \sqrt{(1 - \lambda)bt_k h}$, perché $k\lambda h = bt_k$. Per la minorazione, la disuguaglianza di Hölder con gli esponenti $\frac32$ e $3$ dà
$$ E_2 = \sum_m |m - N|^{2/3} |m - N|^{4/3} w_m \le E_1^{2/3} E_4^{1/3} . $$
Quindi $E_1 \ge E_2^{3/2} E_4^{-1/2} \ge \sigma^3 (3\sigma^4 + \sigma^2)^{-1/2} \ge \frac\sigma2$ per $\sigma \ge 1$. L'errore è esattamente dell'ordine di $\sqrt h$ a tempo fisso.
:::

::: solution exr:pfo-lagrange1779
1. Per la regola della catena $PW_x + QW_y + RW_z = 0$, poiché $W_x = G_1\varphi_x + G_2\psi_x$ e così via. Deriva $W(x, y, u) = 0$: $W_x + W_z u_x = 0$ e $W_y + W_z u_y = 0$. Quindi
$$ W_z (Pu_x + Qu_y) = -PW_x - QW_y = RW_z , $$
e dividi per $W_z \ne 0$.
2. Sia $\Phi(x, y) = \varphi(x, y, u(x, y))$. Allora $P\Phi_x + Q\Phi_y = P\varphi_x + Q\varphi_y + (Pu_x + Qu_y)\varphi_z = 0$, nei punti $z = u(x, y)$. Lo stesso vale per $\Psi(x, y) = \psi(x, y, u(x, y))$. Quindi la matrice con righe $\nabla\Phi$ e $\nabla\Psi$ manda il vettore $(P, Q) \ne 0$ in $0$, e il suo determinante è $0$.
3. Per $\varphi = \frac yx$: $x \cdot (-\frac{y}{x^2}) + y \cdot \frac1x = 0$. Per $\psi = z - xy$: $-xy - xy + 2xy = 0$. Se $\psi$ è una funzione $f$ di $\varphi$, allora
$$ u = xy + f\big( \tfrac yx \big) , \qquad f \in C^1(\mathbb{R}) , $$
e la parte 1 con $G(p, q) = q - f(p)$, $W_z = 1$, mostra che questa è una soluzione. Viceversa, sia $u$ una soluzione $C^1$ per $x > 0$. Lungo un raggio $s \mapsto (xe^s, ye^s)$ la funzione $u - xy$ è costante, come nella parte 2. Ogni raggio incontra la retta $x = 1$ una sola volta, in $(1, \frac yx)$. Quindi $u(x, y) - xy = f(\frac yx)$ con $f(p) = u(1, p) - p$, che è di classe $C^1$.
:::

::: solution exr:pfo-courant1928
1. Prendi $h_k = \frac{bt}{k\lambda}$, quindi $\tau = \frac tk$ e $(0, t)$ è il punto della griglia con $j = 0$ dopo $k$ passi. Il valore $U_0^k$ dipende solo da $g(ih_k)$ con $|i| \le k$, quindi da $g$ su $[-\frac{bt}{\lambda}, \frac{bt}{\lambda}]$. Poiché $\lambda > 1$, il punto $-bt$ è esterno a questo intervallo. Scegli $g \in C^\infty(\mathbb{R})$ a supporto compatto, con $g(-bt) = 1$ e $g = 0$ sull'intervallo. Allora $U_0^k = 0$ per ogni $k$, ma $u(0, t) = g(-bt) = 1$.
2. Per la @prop:pfo-centered i dati $\cos\frac{j\pi}{2}$ hanno estremo superiore $1$, e dopo $k$ passi l'estremo superiore è almeno $\frac{1}{\sqrt2}(1 + \lambda^2)^{k/2}$, che è illimitato in $k$.
3. Sia $\varepsilon > 0$. Una regolarizzazione $g_\varepsilon$ di $g$ è di classe $C^\infty$. Soddisfa $\sup|g - g_\varepsilon| \le \varepsilon$ se il mollificatore ha supporto abbastanza piccolo, poiché $g$ è uniformemente continua. La sua derivata seconda è la convoluzione della funzione limitata $g$ con la derivata seconda del mollificatore. Quindi è limitata da un $M_\varepsilon$. Siano $V_j^k$ i valori dello schema per $g_\varepsilon$. Lo schema è lineare, e per il principio del massimo $|U_j^k - V_j^k| \le \varepsilon$. Anche le soluzioni esatte differiscono al più di $\varepsilon$. Con l'@eq:pfo-upwind-error per $g_\varepsilon$,
$$ \sup_j |U_j^k - u(jh, t_k)| \le 2\varepsilon + \tfrac12 bt_{\max} M_\varepsilon h . $$
Questo è minore di $3\varepsilon$ per ogni $h$ abbastanza piccolo.
:::

::: solution exr:pfo-order
La funzione `Errors` in `examples/N9/transport` dà questi valori. Le prime due colonne sono gli errori massimi per la gobba, le ultime due sono le somme per il gradino.

| $h$ | gobba, $\lambda = 0.8$ | gobba, $\lambda = 0.5$ | gradino, $\lambda = 0.8$ | gradino, $\lambda = 0.5$ |
| --- | --- | --- | --- | --- |
| $1/20$ | 0.03775 | 0.08729 | 0.0784 | 0.1254 |
| $1/40$ | 0.01942 | 0.04656 | 0.0559 | 0.0889 |
| $1/80$ | 0.00985 | 0.02410 | 0.0397 | 0.0630 |
| $1/160$ | 0.00496 | 0.01227 | 0.0281 | 0.0446 |
| $1/320$ | 0.00249 | 0.00619 | 0.0199 | 0.0315 |

Per la gobba il fattore tende a $2$, l'ordine $1$ del @thm:pfo-upwind. Per il gradino è vicino a $\sqrt2 = 1.414$, l'ordine $\frac12$ dell'@exr:pfo-spread. Il numero di Courant più piccolo ha l'errore maggiore, come predice il fattore $1 - \lambda$ in entrambe le maggiorazioni.
:::

::: solution exr:pfo-lean
Basta la derivabilità di $g$, poiché serve solo la regola della catena in un punto.

```lean
import Mathlib.Analysis.Calculus.Deriv.Add
import Mathlib.Analysis.Calculus.Deriv.Comp
import Mathlib.Analysis.Calculus.Deriv.Mul

example (g : ℝ → ℝ) (b x t : ℝ) (hg : Differentiable ℝ g) :
    deriv (fun s => g (x - b * s)) t + b * deriv (fun y => g (y - b * t)) x = 0 := by
  have h := (hg (x - b * t)).hasDerivAt
  have h1 : HasDerivAt (fun s => g (x - b * s)) (deriv g (x - b * t) * (-(b * 1))) t :=
    h.comp t (((hasDerivAt_id t).const_mul b).const_sub x)
  have h2 : HasDerivAt (fun y => g (y - b * t)) (deriv g (x - b * t) * 1) x :=
    h.comp x ((hasDerivAt_id x).sub_const (b * t))
  rw [h1.deriv, h2.deriv]
  ring
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
