---
title: Soluzioni
source: content/N9-partial-differential-equations/08-energy-methods/solutions.md
source_hash: "ca58c0d9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pne-opening
1. Per esempio $\partial_\nu w = -a w$ con $a \ge 0$, oppure $w = 0$ su una parte di $\partial U$ e $\partial_\nu w = 0$ sul resto.
2. È $-\int_U |\nabla w|^2 \, dx - \int_U w^2 \, dx$, quindi l'energia decresce più in fretta che per il calore.
3. Qui $|\nabla w|^2 = x^2 + y^2 = r^2$, e il primo membro è $2\pi \int_0^1 r^3 \, dr = \frac\pi2$. Per $r = 1$ vale $w = \frac12 \sin 2\theta$ e $\partial_\nu w = 2w$. Il secondo membro è $\int_0^{2\pi} \frac12 \sin^2 2\theta \, d\theta = \frac\pi2$.
:::

::: answer chk:pne-laplace
1. Due, una per ogni disco.
2. La funzione armonica $u = x$, con $D(u) = 1$. Per $v = x^2$ vale $D(v) = \frac43$ e $D(v - u) = \int_0^1 (2x - 1)^2 \, dx = \frac13$. Infatti $\frac43 = 1 + \frac13$.
3. Per l'@eq:pne-pythagoras $\int_U |\nabla v - \nabla u|^2 \, dx = D(v) - D(u) \le \varepsilon$. I gradienti sono vicini in media.
:::

::: answer chk:pne-counterexample
1. L'integrale è $\pi \sum_k 2^k 2^{-2sk}$, che è finito solo per $s > \frac12$.
2. $u = \frac12 x(1 - x)$. Per la parte 1 del teorema $D(u) = \int_0^1 u \, dx = \frac{1}{12}$, quindi $J(u) = \frac{1}{24} - \frac{1}{12} = -\frac{1}{24}$.
3. Nella parte 1, nel teorema di Riesz-Fréchet. In uno spazio non completo un funzionale limitato può non avere la forma $D(u, \cdot)$.
:::

::: answer chk:pne-waves
1. $\frac12 \int_0^\pi (g'^2 + h^2) \, dx = \frac12 \big( 4 \cdot \frac\pi2 + \frac\pi2 \big) = \frac{5\pi}{4}$.
2. $E + \frac12 \kappa \int_{\partial U} u^2 \, dS$, poiché $E' = -\kappa \int_{\partial U} u \, u_t \, dS$. La parte aggiunta è l'energia della molla.
3. No, a meno che $u$ sia sempre $0$. Quando l'onda è ferma con $u = 0$ l'energia è $0$, e resta costante.
:::

::: answer chk:pne-cone
1. La velocità è $2$, quindi devono coincidere sul disco chiuso di centro $0$ e raggio $6$.
2. Sia $u = F(x + t) + G(x - t)$. La funzione integranda è $(u_t - u_x)^2 = 4G'(x - t)^2$ all'estremo destro e $(u_t + u_x)^2 = 4F'(x + t)^2$ all'estremo sinistro. All'estremo destro $x - t = x_0 + t_0 - 2t$, che percorre $(x_0 - t_0, x_0 + t_0)$. Quindi lì $G$ è costante, e allo stesso modo $F$. Nel cono servono solo questi valori.
3. È $5$. La costante $5$ è una soluzione con gli stessi dati su questa palla.
:::

::: answer chk:pne-heat
1. $\lambda_1 = \frac{3\pi^2}{a^2}$, quindi il tasso è $\frac{6\pi^2}{a^2}$. Per $2a$ è un quarto.
2. $\frac{d}{dt} \lVert u \rVert^2 = -2D(u) + 6 \lVert u \rVert^2 \le -2(\lambda_1 - 3) \lVert u \rVert^2$. Quindi funziona per $\lambda_1 > 3$.
3. Nell'ultimo passaggio: $D(s) \ge D(t)$ per $\varepsilon \le s \le t$.
:::

::: answer chk:pne-backward
1. $y = \frac12 e^{-2\pi^2 t}$, $y' = -\pi^2 e^{-2\pi^2 t}$ e $y'' = 2\pi^4 e^{-2\pi^2 t}$. Quindi $(y')^2 = \pi^4 e^{-4\pi^2 t} = y \, y''$, con uguaglianza.
2. Sì. Allora $\partial_\nu w = 0$ su $\partial U$ e tutti gli integrali di bordo sono di nuovo $0$.
3. La maggiorazione è $\delta^{t}$. Per $t = \frac12$ è $10^{-3}$, e per $t = \frac{1}{10}$ è $10^{-0.6} = 0.25$.
:::

::: answer chk:pne-damping
1. $\lambda_1 = 2\pi^2$, quindi $a = 2\sqrt2 \, \pi = 8.89$, e questo è anche il tasso migliore (non raggiunto, perché la radice è doppia).
2. La funzione è la parte reale di $e^{-zt} \sin \pi x$ con $z = \beta + i\omega$ e $z^2 - 3z + \pi^2 = 0$. Quindi $\beta = \frac32$ e $\omega = \sqrt{\pi^2 - \frac94} = 2.760$. Poiché $3 < 2\pi$, il tasso è $3$.
3. Per $t = 0$ tutta l'energia $\frac12 \int h^2$ è cinetica. Per $t = R$ ogni metà è $\frac14 \int h^2$.
:::

::: answer chk:pne-schemes
1. Il prodotto è $\lVert U^{k+1} - U^k \rVert^2 = -\frac\mu2 \langle D(U^{k+1} + U^k), D(U^{k+1} - U^k) \rangle = \frac\mu2 \big( \lVert DU^k \rVert^2 - \lVert DU^{k+1} \rVert^2 \big)$, ed è almeno $0$.
2. $s = \sin^2 \frac{19\pi}{40} = 0.99384$, quindi il fattore è $\frac{1 - 19.877}{1 + 19.877} = -0.904$.
3. Con $V = U_1^k$ e $W = U_1^{k+1}$ l'energia è $\frac{\delta}{2\tau^2} \big( (W - V)^2 + 2\lambda^2 VW \big) = \frac{\delta}{2\tau^2} \big( V^2 + W^2 - 2(1 - \lambda^2) VW \big)$. È positiva solo per $|1 - \lambda^2| < 1$, cioè per $\lambda < \sqrt2$. Su una griglia fine il valore limite si avvicina a $1$.
:::

::: answer chk:pne-n11-link
1. Sì. Per $0 < x < 1$ vale $u(x)^2 = \big( \int_0^x u' \, ds \big)^2 \le \int_0^1 u'^2 \, ds$.
2. $B(v, v) \ge a_0 D(v)$ richiede $a_0 > 0$. Per $A = 0$ e $f \ne 0$ non esiste soluzione.
:::

## Esercizi

::: solution exr:pne-sine-energy
L'energia cinetica è $\frac12 \int_0^\pi \sin^2 x \sin^2 t \, dx = \frac\pi4 \sin^2 t$, e l'energia potenziale è $\frac12 \int_0^\pi \cos^2 x \cos^2 t \, dx = \frac\pi4 \cos^2 t$. La somma è $\frac\pi4$. Tutta l'energia è cinetica quando $\cos t = 0$, cioè quando la corda è diritta.
:::

::: solution exr:pne-insulated
$m' = \int_0^1 u_{xx} \, dx = u_x(1, t) - u_x(0, t) = 0$. La funzione $w = u - m$ risolve lo stesso problema, e per l'@eq:pne-heat-energy $\frac{d}{dt} \frac12 \int_0^1 w^2 \, dx = -\int_0^1 w_x^2 \, dx \le 0$. La differenza di due soluzioni con lo stesso dato iniziale risolve il problema con dato iniziale $0$, quindi $m = 0$ e $\int_0^1 w^2 \, dx \le 0$. Quindi la differenza è $0$.
:::

::: solution exr:pne-saddle
$|\nabla u|^2 = 4(x^2 + y^2)$, quindi $D(u) = 2\pi \int_0^1 4r^3 \, dr = 2\pi$. Sulla circonferenza $x^2 = 1 - y^2$, quindi $v = 1 - 2y^2$ ha gli stessi valori al bordo. $D(v) = 16 \int y^2 = 16 \cdot \frac\pi4 = 4\pi$. Infine $v - u = 1 - x^2 - y^2$ ha $D(v - u) = 2\pi$, e $4\pi = 2\pi + 2\pi$.
:::

::: solution exr:pne-neumann-condition
Per il teorema della divergenza $-\int_U f \, dx = \int_U \Delta u \, dx = \int_{\partial U} \partial_\nu u \, dS = \int_{\partial U} b \, dS$. In equilibrio il calore prodotto in $U$ e il calore che entra attraverso $\partial U$ danno somma $0$.
:::

::: solution exr:pne-robin
La differenza $w$ soddisfa $\Delta w = 0$ e $\partial_\nu w = -aw$ su $\partial U$. Per l'@eq:pne-laplace-energy $\int_U |\nabla w|^2 \, dx = -\int_{\partial U} a w^2 \, dS \le 0$. Quindi entrambi gli integrali sono $0$, e $w$ è una costante $c$, poiché $U$ è connesso. Allora $c^2 \int_{\partial U} a \, dS = 0$. L'integrale è positivo, perché $a \ge 0$ è continua e non è $0$ ovunque. Quindi $c = 0$. Se $U$ ha una componente sul cui bordo $a = 0$, lì puoi aggiungere una costante.
:::

::: solution exr:pne-klein-gordon
Sia $E = \frac12 \int_U (u_t^2 + |\nabla u|^2 + u^2) \, dx$. Se $u_t = 0$ su $\partial U$, allora per l'@eq:pne-by-ut $E' = \int_U u_t (u_{tt} - \Delta u + u) \, dx = 0$. La differenza di due soluzioni con gli stessi dati ha $E = 0$ per $t = 0$, quindi $E = 0$ per ogni $t$. Il termine $u^2$ dice subito che la differenza è $0$.
:::

::: solution exr:pne-heat-decay
Sia $y(t) = \lVert u(\cdot, t) \rVert^2$ e $D(t) = D(u(\cdot, t))$. Per $t > 0$ l'@eq:pne-heat-energy dà $y' = -2D$. La funzione $u(\cdot, t)$ è di classe $C^2$ su $\bar U$ e vale $0$ su $\partial U$, quindi appartiene a $V(U)$ per la @prop:psv-classical. Sia $c_k$ il suo sviluppo rispetto alle autofunzioni $\varphi_k$. Allora $D = \sum \lambda_k c_k^2 \ge \lambda_1 y$ per il @thm:psv-eigenfunctions. Quindi $(e^{2\lambda_1 t} y)' \le 0$ su $(0, T]$. Poiché $u$ è continua sul compatto $\bar U \times [0, T]$, $y$ è continua in $0$ con $y(0) = \lVert g \rVert^2$. Questo dà la prima disuguaglianza.

Per $t > 0$ vale $u_t = 0$ su $\partial U$. Per l'@eq:pne-by-ut $D' = -2 \int_U u_t \, \Delta u \, dx = -2 \int_U u_t^2 \, dx \le 0$. Per $0 < \varepsilon < t$ questo dà l'@eq:pne-heat-balance, quindi $2(t - \varepsilon) D(t) \le y(\varepsilon) \le \lVert g \rVert^2$. Fai tendere $\varepsilon \to 0$.
:::

::: solution exr:pne-density
Sia $E = \frac12 \int_0^L (\rho u_t^2 + u_x^2) \, dx$. Allora $E' = \int_0^L (u_t u_{xx} + u_x u_{xt}) \, dx = [u_t u_x]_0^L = 0$. La differenza $w$ di due soluzioni con gli stessi dati ha $E = 0$. Quindi $w_t = 0$, e $w = 0$. La densità è almeno $\rho_0 = \min \rho > 0$, quindi $\int_0^L u_t^2 \, dx \le \frac{2E(0)}{\rho_0}$. Poiché $u(0, t) = 0$, $|u(x, t)| \le \int_0^L |u_x| \, dx \le \sqrt{2L \, E(0)}$.
:::

::: solution exr:pne-source
Sia $\varphi = v - u$, quindi $\varphi = 0$ su $\partial U$. Come nella dimostrazione del @thm:pne-dirichlet, $\int_U \nabla u \cdot \nabla\varphi \, dx = -\int_U \varphi \, \Delta u \, dx = \int_U f \varphi \, dx$. Quindi $J(u + \varphi) = J(u) + \int_U \nabla u \cdot \nabla\varphi \, dx - \int_U f\varphi \, dx + \frac12 D(\varphi) = J(u) + \frac12 D(\varphi)$.
:::

::: solution exr:pne-equipartition
Sia $H(x) = \int_{-R}^x h \, ds$, $F = \frac12 (g + H)$ e $G = \frac12 (g - H)$. La formula di d'Alembert è $u = F(x + t) + G(x - t)$. Per il @cor:pne-support $u$ è $0$ per $|x| > R + t$, quindi gli integrali sono finiti. Vale
$$ u_x^2 - u_t^2 = (F' + G')^2 - (F' - G')^2 = 4 F'(x + t) \, G'(x - t) . $$
Poiché $F'$ e $G'$ sono $0$ fuori da $(-R, R)$, il prodotto è $0$ a meno che $|x + t| < R$ e $|x - t| < R$. Allora $2t = (x + t) - (x - t) < 2R$. Quindi per $t \ge R$ il prodotto è $0$ per ogni $x$, e i due integrali sono uguali. La loro somma è $2E$, che è costante.

Per $h = 0$ la differenza delle due metà è $\frac12 \int g'(x + t) \, g'(x - t) \, dx$. Sia $0 < s < R$, e sia $g$ composta da due colline strette uguali con centri $\pm s$. Per $t = s$ la differenza è $\frac12 \int \psi'^2 \, dx > 0$, dove $\psi$ è una collina, se le colline sono più strette di $s$. Poiché $s$ può essere vicino a $R$, nessun tempo minore funziona per tutti i dati.
:::

::: solution exr:pne-cubic
*Parte 1.* Sia $q = \frac12 u_t^2 + \frac12 |\nabla u|^2 + \frac14 u^4$. Allora $q_t = u_t (\Delta u - u^3) + \nabla u \cdot \nabla u_t + u^3 u_t = \operatorname{div}(u_t \nabla u)$. Come nella dimostrazione del @thm:pne-cone la derivata è $-\int_{\partial B} (q - u_t \, \partial_\nu u) \, dS$ con $B = B_{t_0 - t}$, ed è al più $0$ per l'@eq:pne-flux e $u^4 \ge 0$.

*Parte 2.* Sia $w = u - \tilde u$. Allora $w_{tt} = \Delta w - pw$ con $p = u^2 + u\tilde u + \tilde u^2$, e $0 \le p \le M$ nel cono. Sia $e(t) = \frac12 \int_{B_{t_0 - t}} (w_t^2 + |\nabla w|^2 + w^2) \, dx$. Come prima i termini di bordo sono al più $0$, quindi per $0 < t < t_0$
$$ e'(t) \le \int_{B_{t_0 - t}} (1 - p) \, w \, w_t \, dx \le (1 + M) \int_{B_{t_0 - t}} |w \, w_t| \, dx \le (1 + M) \, e(t) . $$
Quindi $e^{-(1 + M)t} e(t)$ non cresce. È $0$ per $t = 0$, quindi $e = 0$, e $w = 0$ nel cono.
:::

::: solution exr:pne-damped
Sia $z = u_t + \beta u$. L'equazione dà $z_t = \Delta u - (a - \beta) u_t = \Delta u - (a - \beta) z + \gamma u$. Inoltre $z = 0$ su $\partial U$, e $u_t = z - \beta u$. Quindi
$$ \frac{d}{dt} \, \tfrac12 \lVert z \rVert^2 = -\int_U \nabla z \cdot \nabla u \, dx - (a - \beta) \lVert z \rVert^2 + \gamma \langle z, u \rangle , $$
$$ \frac{d}{dt} \, \tfrac12 \big( D(u) - \gamma \lVert u \rVert^2 \big) = \int_U \nabla u \cdot \nabla z \, dx - \beta D(u) - \gamma \langle u, z \rangle + \beta\gamma \lVert u \rVert^2 . $$
La somma è $F' = -(a - \beta) \lVert z \rVert^2 - \beta D(u) + \beta\gamma \lVert u \rVert^2 = -2\beta F - (a - 2\beta) \lVert z \rVert^2 \le -2\beta F$. Quindi $F(t) \le e^{-2\beta t} F(0)$.

Ora confronta. Per ogni $t$ vale $u \in V(U)$ per la @prop:psv-classical, quindi $\lambda_1 \lVert u \rVert^2 \le D(u)$ come nella soluzione dell'@exr:pne-heat-decay. Sia $\theta = 1 - \frac{\gamma}{\lambda_1} \in (0, 1)$. Allora $F \ge \frac12 \lVert z \rVert^2 + \frac\theta2 D(u)$. Da $\beta \le a - \beta$ segue $\beta^2 \le \gamma < \lambda_1$. Quindi $\lVert u_t \rVert^2 \le 2 \lVert z \rVert^2 + 2\beta^2 \lVert u \rVert^2 \le 2 \lVert z \rVert^2 + 2D(u)$, e
$$ E \le \lVert z \rVert^2 + \tfrac32 D(u) \le \tfrac3\theta F . $$
D'altra parte $\frac12 \lVert z \rVert^2 \le \lVert u_t \rVert^2 + \beta^2 \lVert u \rVert^2$ e $\beta^2 - \frac\gamma2 \le \frac{\beta^2}{2} \le \frac{\lambda_1}{2}$. Quindi $F \le \lVert u_t \rVert^2 + \frac12 D(u) + \frac12 D(u) = 2E$. Insieme $E(t) \le \frac3\theta F(t) \le \frac3\theta e^{-2\beta t} F(0) \le \frac6\theta e^{-2\beta t} E(0)$.
:::

::: solution exr:pne-caccioppoli
*Parte 1.* Il campo $\eta^2 u \nabla u$ è $0$ vicino al bordo di $B(x_0, 2R)$, e la sua divergenza è $\eta^2 |\nabla u|^2 + 2\eta u \nabla u \cdot \nabla\eta$. L'integrale della divergenza è $0$, quindi
$$ \int \eta^2 |\nabla u|^2 \, dx = -2 \int \eta u \nabla u \cdot \nabla\eta \, dx \le \frac12 \int \eta^2 |\nabla u|^2 \, dx + 2 \int u^2 |\nabla\eta|^2 \, dx . $$
Quindi $\int \eta^2 |\nabla u|^2 \, dx \le 4 \int u^2 |\nabla\eta|^2 \, dx \le \frac{16}{R^2} \int_{B(x_0, 2R)} u^2 \, dx$.

*Parte 2.* Sia $|u| \le M$. Tutte le derivate di $u$ sono armoniche. Sia $v$ una derivata di $u$ d'ordine $k$. Applica la parte 1 alle derivate di ordine $k - 1, \dots, 0$ con i raggi $R, 2R, \dots, 2^{k-1}R$. Questo dà
$$ \int_{B(0, R)} v^2 \, dx \le \frac{16^k}{R^{2k}} \int_{B(0, 2^k R)} u^2 \, dx \le 16^k \, M^2 \omega_n 2^{kn} R^{n - 2k} . $$
Per $2k > n$ il secondo membro tende a $0$ al crescere di $R$, quindi $v = 0$. Tutte le derivate d'ordine $k$ sono $0$, e $u$ è un polinomio. Un polinomio limitato è costante su ogni retta, quindi $u$ è costante.
:::

::: solution exr:pne-maxwell
Sia $q = \frac12 (|E|^2 + |B|^2)$. Allora $q_t = E \cdot \operatorname{curl} B - B \cdot \operatorname{curl} E = -\operatorname{div}(E \times B)$. Come nella dimostrazione del @thm:pne-cone l'integrale $e(t)$ di $q$ su $B_{t_0 - t}$ ha derivata $-\int_{\partial B_{t_0 - t}} \big( q + (E \times B) \cdot \nu \big) \, dS$. Poiché $|E \times B| \le |E| |B| \le q$, ottieni $e' \le 0$. Da $e(0) = 0$ e $e \ge 0$ segue $e = 0$. Quindi $E = B = 0$ nel cono. Le equazioni $\operatorname{div} E = \operatorname{div} B = 0$ non servono.
:::

::: solution exr:pne-weierstrass
*Parte 1.* Sia $A = \arctan \frac1\varepsilon$. Allora $v_\varepsilon(-1) = 0$, $v_\varepsilon(1) = 1$ e $v_\varepsilon' = \frac{1}{2A} \cdot \frac{\varepsilon}{x^2 + \varepsilon^2}$. Con $x^2 \le x^2 + \varepsilon^2$
$$ J(v_\varepsilon) \le \frac{1}{4A^2} \int_{-1}^1 \frac{\varepsilon^2}{x^2 + \varepsilon^2} \, dx = \frac{2 \varepsilon A}{4A^2} = \frac{\varepsilon}{2A} \le \frac{2\varepsilon}{\pi} , $$
poiché $A \ge \frac\pi4$. Se $J(v) = 0$, allora $v' = 0$ per $x \ne 0$, e per continuità ovunque. Allora $v$ è costante, contro $v(-1) \ne v(1)$.

*Parte 2.* La differenza è $\int_0^l \int_0^{l'} W_y \, dy \, dx$. Da $\big( |W_y| - \frac12 \big)^2 \ge 0$ segue $|W_y| \le W_y^2 + \frac14$. Integra sul rettangolo, e usa $\iint W_y^2 \le D$.

*Parte 3.* La media $\frac12 (v_j + v_k)$ appartiene a $\mathcal{A}$, quindi il suo integrale di Dirichlet è almeno $d$. Per la legge del parallelogramma per la forma $\int \nabla v \cdot \nabla w \, dx$
$$ D(v_j - v_k) = 2D(v_j) + 2D(v_k) - 4D\big( \tfrac12 (v_j + v_k) \big) \le 2D(v_j) + 2D(v_k) - 4d \to 0 . $$
Quindi i gradienti formano una successione di Cauchy in media. La classe $\mathcal{A}$ non è completa, e bisogna trovare il limite altrove. Hilbert lo trovò con integrali su rettangoli. Il limite delle differenze $v_j - v_1$ appartiene allo spazio $V(U)$ per definizione.
:::

::: solution exr:pne-friedrichs-lewy
*Parte 1.* Vale $2u_t (u_{tt} - u_{xx}) = (u_t^2 + u_x^2)_t - (2u_t u_x)_x$. La regione $G$ sta tra il grafico di $\varphi$ e quello di $t_1 - |x - x_1|$, e per $|\varphi'| < 1$ ogni retta per $P$ incontra il grafico una sola volta. Per il teorema di Green (@thm:green-general), con la normale esterna $(\nu_x, \nu_t)$,
$$ 0 = \int_{\partial G} \big( (u_t^2 + u_x^2) \, \nu_t - 2u_t u_x \, \nu_x \big) \, dS . $$
Sul grafico $u = 0$, quindi la derivata di $u$ lungo il grafico è $u_x + \varphi' u_t = 0$. Con $u_t = 0$ ottieni $u_x = 0$, e questa parte dell'integrale è $0$. Sulla retta sinistra la normale è $\frac{1}{\sqrt2} (-1, 1)$ e la funzione integranda è $\frac{1}{\sqrt2} (u_t + u_x)^2$. Sulla retta destra è $\frac{1}{\sqrt2} (u_t - u_x)^2$. Quindi $u_t + u_x = 0$ sulla retta sinistra. Questa è la derivata di $u$ nella direzione $(1, 1)$ della retta. Quindi $u$ è costante su questa retta, e $u(P) = 0$.

*Parte 2.* Sia $I_t = (x_0 - t_0 + t, x_0 + t_0 - t)$ e $e(t) = \frac12 \int_{I_t} (u_t^2 + u_x^2 + u^2) \, dx$. Come nell'@exr:pne-cubic i termini ai due estremi sono al più $0$. Sia $M$ una maggiorazione di $|\alpha|$, $|\beta|$ e $|\gamma|$. Allora
$$ e'(t) \le \int_{I_t} u_t \, (\alpha u_t + \beta u_x + \gamma u + u) \, dx \le (3M + 1) \int_{I_t} (u_t^2 + u_x^2 + u^2) \, dx = (6M + 2) \, e(t) . $$
Poiché $e(0) = 0$, segue che $e = 0$, e $u = 0$ nel triangolo.
:::

::: solution exr:pne-leapfrog-energy
Calcola con `Energies` in `examples/N9/energy`. Per $\lambda = 0.9$ l'energia è $2.637867$, e per $\lambda = 1$ è $2.631111$. In $10^5$ passi entrambe variano meno di $10^{-12}$. Per $\lambda = 1.05$ è $2.627467$ e costante a $10^{-7}$ per $20$ passi. Dopo $40$ passi il programma dà un'energia di circa $-330$. Questo valore è un errore di arrotondamento, quindi un ordine diverso delle operazioni dà un valore diverso. Presto i numeri diventano troppo grandi per la macchina. L'energia delle righe esatte è costante. Ma qui è una differenza di numeri grandi, poiché le righe crescono, e gli errori di arrotondamento in questi numeri sono maggiori dell'energia. Un'energia costante controlla le righe solo se è positiva.
:::

::: solution exr:pne-lean-energy
La funzione è decrescente in senso lato su $[0, \infty)$, perché la sua derivata è al più $0$ nell'interno. Quindi $E(t) \le E(0) = 0$.

```lean
import Mathlib.Analysis.Calculus.Deriv.MeanValue

open Set

theorem energy_zero {E : ℝ → ℝ} (hd : Differentiable ℝ E)
    (h0 : E 0 = 0) (hpos : ∀ t, 0 ≤ E t) (h' : ∀ t, 0 < t → deriv E t ≤ 0) :
    ∀ t, 0 ≤ t → E t = 0 := by
  have hanti : AntitoneOn E (Ici 0) :=
    antitoneOn_of_deriv_nonpos (convex_Ici 0) hd.continuous.continuousOn
      hd.differentiableOn fun t ht => h' t (by simpa using ht)
  intro t ht
  have h1 : E t ≤ E 0 := hanti self_mem_Ici ht ht
  exact le_antisymm (h0 ▸ h1) (hpos t)
```
:::
