---
title: Soluzioni
source: content/N9-partial-differential-equations/06-wave-equation/solutions.md
source_hash: "c2cff165"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pwv-opening
1. $c = \sqrt{\tau/\rho}$ diventa due volte più grande e il periodo $\frac{2L}{c}$ si dimezza.
2. Le prime due. $(x - ct)^3$ ha la forma dell'@eq:pwv-two-waves, mentre per $x^2 + c^2t^2$ entrambi i membri valgono $2c^2$. Per $\sin x \sin t$ vale $u_{tt} = -u$ e $c^2 u_{xx} = -c^2 u$, quindi è soluzione solo per $c = 1$.
3. $u(x, t) = v(x, ct) = ct$, con $h = c$.
:::

::: answer chk:pwv-dalembert
1. $\frac12 \big( (x + 2t)^2 + (x - 2t)^2 \big) = x^2 + 4t^2$ e $\frac14 \int_{x - 2t}^{x + 2t} y \, dy = \frac18 \big( (x + 2t)^2 - (x - 2t)^2 \big) = xt$. Quindi $u = x^2 + 4t^2 + xt$. Verifica: $u_{tt} = 8 = 4u_{xx}$, $u(x, 0) = x^2$ e $u_t(x, 0) = x$.
2. Con $h = 0$ solo quando $10 - t \in [-1, 1]$, cioè per $9 \le t \le 11$. Per $h \ne 0$ può muoversi solo in quello stesso intervallo, poiché per $t \ge 11$ l'integrale di $h$ è costante. Ma può restare a un'altezza diversa da $0$.
3. Per l'@eq:pwv-stability al più $0.01 + 5 \cdot 0.02 = 0.11$.
:::

::: answer chk:pwv-reflection
1. $h(0) = 1 \ne 0$. Le altre due condizioni valgono, poiché $g(0) = 0$ e $g''(0) = 0$. Se $u(0, t) = 0$ per ogni $t \ge 0$, allora $u_t(0, 0) = 0$, e questo valore deve essere $h(0)$.
2. $\tilde g(\frac38) = \frac43 \cdot \frac58 = \frac56$ e $\tilde g(\frac18) = \frac12$. Quindi $u = \frac12 \big( \frac56 + \frac12 \big) = \frac23$.
3. $t = \frac Lc$. Allora l'intervallo $[x - L, x + L]$ è un periodo completo della funzione dispari $\tilde h$, e il suo integrale è $0$.
:::

::: answer chk:pwv-spherical-means
1. La media di $|x + rz|^2 = |x|^2 + 2r \, x \cdot z + r^2$ è $M = |x|^2 + r^2$. Allora $\Delta_x M = 2n$ e $M_{rr} + \frac{n-1}{r} M_r = 2 + 2(n - 1) = 2n$.
2. È la media di $\nabla w(x) \cdot z$ su tutte le direzioni $z$, e i valori in $z$ e $-z$ si cancellano.
3. Una media di $u(\cdot, t)$ resta limitata per $r \to 0$. Quindi $F(r - t) = rM \to 0$ per $r \to 0$, e $F(-t) = 0$ per ogni $t \in [0, T]$.
:::

::: answer chk:pwv-kirchhoff
1. $M_h(x, t) = |x|^2 + t^2$, quindi $u = t|x|^2 + t^3$. Allora $u_{tt} = 6t = \Delta u$, $u(x, 0) = 0$ e $u_t(x, 0) = |x|^2$.
2. Per il Passo 1, $\partial_t^2 N_g = \Delta_x N_g$. Per $t = 0$ la funzione $N_g(\cdot, 0)$ vale $0$ per ogni $x$, quindi il suo laplaciano è $0$.
3. Per $t < 1$ tutta la sfera si trova nella palla, e $u(0, t) = t$. Per $t > 1$ è all'esterno, e $u(0, t) = 0$. La funzione non è continua in $x = 0$, $t = 1$, ed è continua in tutti gli altri punti.
:::

::: answer chk:pwv-poisson
1. In coordinate polari $\frac{1}{2\pi} \int_0^t \frac{2\pi r}{\sqrt{t^2 - r^2}} \, dr = \big[ -\sqrt{t^2 - r^2} \, \big]_0^t = t$.
2. Solo per $5 < t < 9$, per la parte 1 della @prop:pwv-huygens.
3. No. La membrana è un problema in $\mathbb{R}^2$. Se $h$ non è identicamente $0$, l'@eq:pwv-tail con $x = 0$ dà $u \ge \frac{I}{2\pi t} > 0$ per ogni $t > a$, con $c = 1$. Il centro torna a $0$ solo nel limite.
:::

::: answer chk:pwv-focus
1. $\frac{1}{2r} \int_{r-t}^{r+t} s^3 \, ds = \frac{(r + t)^4 - (r - t)^4}{8r} = \frac{8r^3t + 8rt^3}{8r} = r^2t + t^3$, come nel @chk:pwv-kirchhoff.
2. $u(0, t) = \gamma(t) + t\gamma'(t)$, e $\gamma = 0$ su $[4, \infty)$.
3. La stima è $\frac15 (0 + 0 + 1) = 0.2$. Il valore è $0.05$. (In quell'esempio la funzione $h$ ha un salto, ma la stima passa al limite delle $h_k$, con una palla un po' più grande.)
:::

::: answer chk:pwv-sources
1. $M_1 = 1$, quindi $\int_0^t (t - s) \, ds = \frac{t^2}{2}$. Nell'altra forma, $\frac{1}{4\pi} \int_0^t \frac{4\pi r^2}{r} \, dr = \frac{t^2}{2}$.
2. Il valore al tempo $t - 500 \, \mathrm{s}$, circa $8$ minuti prima.
3. È il valore della funzione integranda di $u_t$ all'estremo superiore $s = t$, che è $N_t(x, 0, t) = f(x, t)$. Per $u_t$ il valore all'estremo è $N(x, 0, t) = 0$.
:::

::: answer chk:pwv-leapfrog
1. Sia il punto $j = 0$. Per l'@eq:pwv-leapfrog-start la riga $U^1$ è $\frac12$ in $j = \pm 1$ e $0$ altrove. Allora $U_j^2 = U_{j+1}^1 + U_{j-1}^1 - U_j^0$ è $\frac12$ in $j = \pm 2$ e $\frac12 + \frac12 - 1 = 0$ in $j = 0$. La riga $U^3$ è $\frac12$ in $j = \pm 3$ e $0$ altrove. Si tratta di due impulsi che si allontanano.
2. $q = (2 + \sqrt 3)^2 = 7 + 4\sqrt 3 = 13.93$.
3. Lo schema è lineare, quindi l'errore è a sua volta una soluzione dello schema, con $U^0 = 0$. Per la parte 2 della @prop:pwv-leapfrog la sua norma dopo $1000$ passi è al più $1000 \cdot 10^{-16} = 10^{-13}$.
:::

## Esercizi

::: solution exr:pwv-sine
$u = \frac12 \big( \sin(x + ct) + \sin(x - ct) \big) = \sin x \cos ct$. I punti $x = m\pi$ con $m \in \mathbb{Z}$ non si muovono mai.
:::

::: solution exr:pwv-cosine
$u = \frac{1}{2c} \int_{x - ct}^{x + ct} \cos y \, dy = \frac{1}{2c} \big( \sin(x + ct) - \sin(x - ct) \big) = \frac1c \cos x \sin ct$.
:::

::: solution exr:pwv-domain
Il dominio di dipendenza di $(3, 2)$ è $[1, 5]$. Il triangolo ha per lati $x = t$ e $x = 6 - t$, quindi per ciascuno dei suoi punti $[x - t, x + t] \subseteq [0, 6]$, e i dati su $[0, 6]$ sono sufficienti. Il punto $(3, 3)$ ne richiede tutti. I dati su $[0, 1]$ possono modificare $u(4, t)$ se $[4 - t, 4 + t]$ incontra $[0, 1]$, cioè per $t \ge 3$.
:::

::: solution exr:pwv-spherical-waves
1. Per una funzione radiale in $\mathbb{R}^3$, $\Delta u = u_{rr} + \frac2r u_r = \frac1r (ru)_{rr}$. Con $ru = F(r - t)$ ottieni $\frac1r F''(r - t) = u_{tt}$.
2. Se $u(\cdot, t)$ è limitata vicino a $0$, allora $F(r - t) = ru \to 0$ per $r \to 0$. Quindi $F(-t) = 0$ per ogni $t$, e $F = 0$. Un'onda che si propaga solo verso l'esterno ha bisogno di una sorgente nel centro.
3. No. In $\mathbb{R}^2$, $\Delta u = u_{rr} + \frac1r u_r$, e per $u = \frac{F}{r}$
$$ u_{rr} + \frac1r u_r - u_{tt} = \Big( \frac{F''}{r} - \frac{2F'}{r^2} + \frac{2F}{r^3} \Big) + \Big( \frac{F'}{r^2} - \frac{F}{r^3} \Big) - \frac{F''}{r} = \frac{F}{r^3} - \frac{F'}{r^2} . $$
Questa espressione è $0$ per ogni $r > 0$ e $t$ solo se $F(s) = rF'(s)$ per ogni $r > 0$ e $s$, quindi $F = 0$.
:::

::: solution exr:pwv-parallelogram
Sia $u(x, t) = U(\xi, \eta)$ con $\xi = x + ct$ e $\eta = x - ct$. Allora $u_x = U_\xi + U_\eta$ e $u_t = c(U_\xi - U_\eta)$, quindi $u_{tt} - c^2 u_{xx} = -4c^2 U_{\xi\eta}$. L'equazione dice che $U_{\xi\eta} = 0$.

Quando $t$ cresce di $\alpha$ e $x$ di $c\alpha$, $\xi$ cresce di $2c\alpha$ e $\eta$ resta invariato. Quando $t$ cresce di $\beta$ e $x$ diminuisce di $c\beta$, $\eta$ diminuisce di $2c\beta$ e $\xi$ resta invariato. Quindi il parallelogramma chiuso è un rettangolo $R = [\xi_0, \xi_1] \times [\eta_1, \eta_0]$ nelle nuove variabili, con $\xi_1 = \xi_0 + 2c\alpha$ e $\eta_1 = \eta_0 - 2c\beta$. Per il teorema fondamentale, usato due volte,
$$ \int_R U_{\xi\eta} \, d\xi \, d\eta = U(\xi_1, \eta_0) - U(\xi_0, \eta_0) - U(\xi_1, \eta_1) + U(\xi_0, \eta_1) . $$
Nelle vecchie variabili questi sono i valori in $(x + c\alpha, t + \alpha)$, $(x, t)$, nel vertice più in alto e in $(x - c\beta, t + \beta)$. Se $u$ risolve l'equazione, il primo membro è $0$, ed ecco la regola.

Viceversa, supponi che la regola valga per tutti questi parallelogrammi. Allora l'integrale di $U_{\xi\eta}$ su ogni rettangolo piccolo è $0$. Se $U_{\xi\eta}$ non fosse $0$ in un punto, avrebbe un segno definito in un piccolo rettangolo attorno a quel punto, perché è continua, e l'integrale non sarebbe $0$. Quindi $U_{\xi\eta} = 0$.
:::

::: solution exr:pwv-free-end
1. Da $u_x(0, t) = 0$ per ogni $t \ge 0$ ottieni $g'(0) = u_x(0, 0) = 0$. Poni $g'(0) = 0$ e sia $\tilde g$ il prolungamento pari. È di classe $C^2$: $\tilde g'$ è il prolungamento dispari di $g'$, continuo poiché $g'(0) = 0$, e $\tilde g''$ è il prolungamento pari di $g''$. Sia $u$ la soluzione di d'Alembert per $\tilde g$ e $h = 0$. È pari in $x$, quindi $u_x(0, t) = 0$. Quindi
$$ u = \tfrac12 \big( g(x + ct) + g(x - ct) \big) \ (x \ge ct) , \qquad u = \tfrac12 \big( g(ct + x) + g(ct - x) \big) \ (0 \le x \le ct) . $$
È unica. Se $u$ è una soluzione, il suo prolungamento pari in $x$ è di classe $C^2$ su $\mathbb{R} \times [0, \infty)$, poiché $u_x$ e $u_{xt}$ valgono $0$ in $x = 0$. Risolve l'equazione con i dati $\tilde g$ e $0$, e si applica il @thm:pwv-dalembert.
2. L'impulso e la sua immagine speculare hanno lo stesso segno e si sommano in $x = 0$. L'estremità sale all'altezza $2$.
:::

::: solution exr:pwv-right-wave
Se $u = G(x - ct)$, allora $g = G$ e $h = -cG' = -cg'$. Viceversa, sia $h = -cg'$. Allora l'@eq:pwv-dalembert dà $\frac12 \big( g(x + ct) + g(x - ct) \big) - \frac12 \big( g(x + ct) - g(x - ct) \big) = g(x - ct)$. Quindi la condizione è $h = -cg'$.
:::

::: solution exr:pwv-period
Siano $\tilde g$ e $\tilde h$ i prolungamenti dispari di periodo $2\pi$, e prolunga $u$ nello stesso modo. Per la @prop:pwv-reflection, $u$ è data dall'@eq:pwv-dalembert. Da $\tilde g(y + 2\pi) = \tilde g(y)$ e $\tilde g(-y) = -\tilde g(y)$ ricavi
$$ \tilde g(x + t + \pi) = \tilde g(x + t - \pi) = -\tilde g(\pi - x - t) , \qquad \tilde g(x - t - \pi) = -\tilde g(\pi - x + t) . $$
Nell'integrale di $\tilde h$ su $[x - t - \pi, x + t + \pi]$ poni $y = \pi - y'$. Il nuovo intervallo è $[-x - t, 2\pi - x + t]$ e $\tilde h(\pi - y') = -\tilde h(y' - \pi) = -\tilde h(y' + \pi)$. Con $y'' = y' + \pi$ ottieni $-\int_{\pi - x - t}^{3\pi - x + t} \tilde h$. Un periodo completo si può eliminare, poiché il suo integrale è $0$, e resta $-\int_{\pi - x - t}^{\pi - x + t} \tilde h$. Quindi $u(x, t + \pi) = -u(\pi - x, t)$. Applica due volte questa regola, e ottieni $u(x, t + 2\pi) = u(x, t)$. La soluzione $\sin 2x \cos 2t$ ha periodo $\pi$.
:::

::: solution exr:pwv-duration
1. Per la @prop:pwv-huygens con $ct$ al posto di $t$, $u = 0$ per $ct \le d - a$ e per $ct \ge d + a$. Il suono arriva tra $\frac{d - a}{c}$ e $\frac{d + a}{c}$ e dura al più $\frac{2a}{c}$. Questo non dipende da $d$.
2. Da $\frac{99}{340} = 0.291 \, \mathrm{s}$ a $\frac{101}{340} = 0.297 \, \mathrm{s}$. Dura $\frac{2}{340} \, \mathrm{s}$, cioè $5.9$ millisecondi.
:::

::: solution exr:pwv-epd
1. Sotto l'integrale, $M_r = \frac{1}{n\omega_n} \int_{S^{n-1}} \nabla w(x + rz) \cdot z \, d\sigma(z)$. Il campo $z \mapsto \nabla w(x + rz)$ è di classe $C^1$ sulla palla unitaria chiusa $\bar B$ e ha divergenza $r \, \Delta w(x + rz)$. Sulla sfera $z$ è il versore normale esterno. Quindi
$$ M_r = \frac{r}{n\omega_n} \int_{\bar B} \Delta w(x + rz) \, dz = \frac{r^{1-n}}{n\omega_n} \int_{B(x, r)} \Delta w \, dy , $$
e in coordinate polari $r^{n-1} M_r = \int_0^r s^{n-1} M_{\Delta w}(x, s) \, ds$. La derivata rispetto a $r$ dà $M_{rr} + \frac{n-1}{r} M_r = M_{\Delta w} = \Delta_x M$. Per $w = u(\cdot, t)$ ottieni $M_{\Delta u}$, e $u_{tt} = \Delta u$ dà $M_{\Delta u} = M_{u_{tt}} = M_{tt}$.
2. Per la parte 1, il secondo membro della prima equazione nell'@eq:pwv-epd è $M_{\Delta u}$ per ogni funzione $u$ di classe $C^2$ in $x$. Il primo membro è $M_{u_{tt}}$. Quindi la media di $u_{tt} - \Delta u$ su ogni sfera $\partial B(x, r)$ è $0$. Per $r \to 0$, questa media tende a $u_{tt}(x, t) - \Delta u(x, t)$, perché la funzione è continua.
:::

::: solution exr:pwv-decay
1. Sia $d = |x|$. Se $d = 0$, allora $S$ è vuota per $t \ge a$, e per $t < a$ è tutta la sfera con area $4\pi t^2 \le 4\pi a^2$. Sia $d > 0$ e sia $\theta$ l'angolo in $x$ tra $y - x$ e $-x$. Per $y \in \partial B(x, t)$ la condizione $|y| < a$ equivale a $\cos\theta > \kappa$ con $\kappa = \frac{d^2 + t^2 - a^2}{2dt}$. Quindi $S$ è vuota, oppure è tutta la sfera, oppure è una calotta $\theta < \theta_0$ con $0 < \theta_0 < \pi$. Se è tutta la sfera, la palla $\bar B(x, t)$ è contenuta in $\bar B(0, a)$, quindi $t \le a$. L'area della calotta è $2\pi t^2 (1 - \cos\theta_0)$.

Sia $\theta_0 \le \frac\pi2$. Il bordo della calotta è una circonferenza di raggio $t \sin\theta_0$ sulla sfera $\partial B(0, a)$, quindi $t \sin\theta_0 \le a$. Poiché $0 \le \cos\theta_0 \le 1$, vale $1 - \cos\theta_0 \le 1 - \cos^2\theta_0 = \sin^2\theta_0$. L'area è al più $2\pi t^2 \sin^2\theta_0 \le 2\pi a^2$. Sia $\theta_0 > \frac\pi2$. Allora la calotta contiene una circonferenza massima di raggio $t$, che sta in $B(0, a)$, quindi $t \le a$. L'area è al più $4\pi t^2 \le 4\pi a^2$.
2. Nell'@eq:pwv-kirchhoff-surface la funzione integranda è $0$ fuori da $S$, poiché $g$, $\nabla g$ e $h$ sono $0$ per $|y| \ge a$. È al più $A + tA_1 + tB$. Per $t \ge a$
$$ |u| \le \frac{4\pi a^2}{4\pi t^2} (A + tA_1 + tB) = \frac at \Big( \frac at A + aA_1 + aB \Big) \le \frac at (A + aA_1 + aB) . $$
Per $t < a$ la media è al più $A + tA_1 + tB \le A + aA_1 + aB$, e $\frac at > 1$.
3. Per $r = |x| = t \ge \frac a2$, l'@eq:pwv-radial con $\gamma = 0$ è $u = \frac{1}{2t} \int_0^{2t} s \, \eta(s) \, ds$, e $2t \ge a$. L'integrale è positivo, poiché $\eta \ge 0$ è continua e non è $0$ ovunque su $[0, a]$.
:::

::: solution exr:pwv-telegraph
1. Con $u = e^{-t} v$ vale $u_t = e^{-t}(v_t - v)$ e $u_{tt} = e^{-t}(v_{tt} - 2v_t + v)$. Quindi $u_{tt} + 2u_t + u = e^{-t} v_{tt}$ e l'equazione diventa $v_{tt} = v_{xx}$. I dati sono $v(x, 0) = g(x)$ e $v_t(x, 0) = h(x) + g(x)$. Quindi
$$ u(x, t) = e^{-t} \Big( \frac{g(x + t) + g(x - t)}{2} + \frac12 \int_{x - t}^{x + t} \big( g(y) + h(y) \big) \, dy \Big) . $$
2. $v = F(x + t) + G(x - t)$ con $F = \frac12 (g + H)$, $G = \frac12 (g - H)$ e $H(x) = \int_{-\infty}^x (g + h) \, dy$, a meno di una costante che passa da $F$ a $G$. Per $x$ grande il valore di $H$ è $I = \int_{\mathbb{R}} (g + h) \, dy$. Quindi $F$ e $G$ possono essere entrambe nulle fuori da un intervallo limitato se e solo se $I = 0$. Per $I \ne 0$ il livello $\frac12 e^{-t} I$ resta tra gli impulsi. Valgono entrambe $\frac12 g$ se e solo se $H = 0$, cioè $h = -g$: $u = \frac12 e^{-t} \big( g(x + t) + g(x - t) \big)$. Lo smorzamento indebolisce un messaggio del fattore $e^{-t}$ ma non ne cambia la forma, poiché il fattore è lo stesso per tutte le parti. Un amplificatore può rimediare. Oliver Heaviside scoprì che un cavo bilanciato non distorce un messaggio.
:::

::: solution exr:pwv-five
1. $\frac1r \partial_r (r^3 M) = \frac1r (3r^2 M + r^3 M_r) = 3rM + r^2 M_r$. Per $n = 5$ l'@eq:pwv-epd dà $M_{tt} = M_{rr} + \frac4r M_r$. Vale $v_r = 3M + 5rM_r + r^2 M_{rr}$. Per l'equazione, $r^2 M_{rr} = r^2 M_{tt} - 4rM_r$, quindi $v_r = 3M + rM_r + r^2 M_{tt}$ e
$$ v_{rr} = 4M_r + rM_{rr} + 2rM_{tt} + r^2 M_{ttr} = 3rM_{tt} + r^2 M_{ttr} = v_{tt} , $$
perché $rM_{rr} + 4M_r = rM_{tt}$. Le derivate terze esistono poiché $u \in C^3$.
2. La funzione $v$ è di classe $C^2$ su $\mathbb{R} \times [0, \infty)$ e dispari in $r$. I suoi dati sono $v(r, 0) = \frac1r \partial_r (r^3 M_g) =: \varphi(r)$ e $v_t(r, 0) = \frac1r \partial_r (r^3 M_h) =: \psi(r)$. Per la formula di d'Alembert $v_r(0, t) = \frac12 \big( \varphi'(t) + \varphi'(-t) \big) + \frac12 \big( \psi(t) - \psi(-t) \big) = \varphi'(t) + \psi(t)$, poiché $\varphi'$ è pari e $\psi$ dispari. Inoltre $v_r(0, t) = 3M(0, t) = 3u(x, t)$. Questa è l'@eq:pwv-five.
3. Compaiono le derivate di $g$ fino all'ordine $2$ e di $h$ fino all'ordine $1$. Compaiono solo le medie su $\partial B(x, t)$ e le loro derivate in $t$. Se $g$ e $h$ sono $0$ su un aperto che contiene questa sfera, allora $u(x, t) = 0$, quindi vale il principio di Huygens. Per $h = |x|^2$ vale $M_h = |x|^2 + t^2$ e
$$ u = \frac{1}{3t} \, \partial_t \big( t^3|x|^2 + t^5 \big) = t|x|^2 + \frac53 t^3 . $$
Allora $u_{tt} = 10t$ e $\Delta u = 2 \cdot 5 \, t = 10t$. Inoltre $u = 0$ e $u_t = |x|^2$ per $t = 0$.
:::

::: solution exr:pwv-wall
1. Sia $x^* = (x_1, x_2, -x_3)$. I prolungamenti dispari sono $\tilde g(x) = g(x) - g(x^*)$ e $\tilde h(x) = h(x) - h(x^*)$, perché $B(p, a)$ sta in $x_3 > 0$. Sono di classe $C^3$ e $C^2$. Sia $w$ la soluzione su $\mathbb{R}^3$ per $g$ e $h$ data dal @thm:pwv-kirchhoff. Allora $u(x, t) = w(x, t) - w(x^*, t)$ ha i dati $\tilde g$ e $\tilde h$, risolve l'equazione ed è $0$ per $x = x^*$. Per $x_3 \ge 0$ i dati sono $g$ e $h$.

Unicità: sia $u$ la differenza di due soluzioni, di classe $C^2$ fino alla parete. Sulla parete $u$ e le sue derivate lungo la parete e in $t$ sono nulle. Quindi là $\partial_3^2 u = u_{tt} - u_{x_1x_1} - u_{x_2x_2} = 0$. Come nella dimostrazione della @prop:pwv-reflection, il prolungamento dispari in $x_3$ è di classe $C^2$ su $\mathbb{R}^3 \times [0, \infty)$. Risolve l'equazione con dati nulli, quindi è nulla per il @thm:pwv-kirchhoff.
2. $u(x, t) = w(x, t) + w(x^*, t)$. È pari in $x_3$, quindi $\partial u / \partial x_3 = 0$ sulla parete. I dati per $x_3 \ge 0$ sono di nuovo $g$ e $h$.
3. L'eco è $\pm w(x^*, t)$, l'onda che viene dall'immagine speculare, che è nulla fuori da $B(p^*, a)$. Per la @prop:pwv-huygens il suono arriva per $|x - p| - a < t < |x - p| + a$, e l'eco in $|x - p^*| - a < t < |x - p^*| + a$. Quindi l'eco comincia al tempo $|x - p^*| - a$ o dopo. Tra i due c'è sicuramente silenzio se $|x - p^*| - |x - p| > 2a$. Questa è una regione dal lato di $p$ di una falda dell'iperboloide con fuochi $p$ e $p^*$. Non è vuota, poiché in $x = p$ la differenza è $2b > 2a$.
:::

::: solution exr:pwv-functions
1. Sia $u(x, t) = U(\xi, \eta)$ come nell'@exr:pwv-parallelogram. La regola dice che $U(\xi_1, \eta_1) + U(\xi_0, \eta_0) = U(\xi_1, \eta_0) + U(\xi_0, \eta_1)$ per ogni $\xi_0 < \xi_1$ e $\eta_1 < \eta_0$. L'equazione non cambia se si scambiano $\xi_0$ e $\xi_1$, oppure $\eta_0$ e $\eta_1$, ed è ovvia se due di loro sono uguali. Quindi vale per ogni scelta dei quattro numeri. Poni $\xi_0 = \eta_0 = 0$: $U(\xi, \eta) = U(\xi, 0) + U(0, \eta) - U(0, 0)$. Poni $F(\xi) = U(\xi, 0)$ e $G(\eta) = U(0, \eta) - U(0, 0)$. Entrambe sono continue.
2. Sia $F_k(\xi) = k^2 \int_0^{1/k} \int_0^{1/k} F(\xi + y + z) \, dy \, dz$, e definisci $G_k$ nello stesso modo. Come nella dimostrazione della @prop:pwv-generalized, sono di classe $C^2$ e convergono a $F$ e $G$ uniformemente su intervalli limitati. Quindi $u_k = F_k(x + ct) + G_k(x - ct)$ sono soluzioni di classe $C^2$, e $u_k \to u$ uniformemente su insiemi limitati.
3. Il limite è continuo, poiché la convergenza è uniforme su insiemi limitati. Ogni $u_k$ soddisfa la regola dalla @prop:pwv-parallelogram. La regola contiene solo quattro valori, quindi passa al limite.
4. La regola, o il limite di soluzioni regolari, dà alla somma $F(x + ct) + G(x - ct)$ un significato chiaro per ogni $F$ e $G$ continue. In questo senso Eulero aveva ragione: una corda pizzicata è ammessa, e la formula la descrive. D'Alembert aveva ragione nel dire che in un punto angoloso la funzione non ha derivate seconde, quindi lì l'equazione stessa non vale. La disputa riguardava il significato di «soluzione», e la risposta richiede una definizione che nessuno dei due aveva.
:::

::: solution exr:pwv-light-rays
1. Per $y \ne x$ vale $|\nabla\varrho| = 1$, $\Delta\varrho = \frac2\varrho$, $\nabla \frac1\varrho = -\frac{1}{\varrho^2} \nabla\varrho$ e $\Delta \frac1\varrho = 0$. Per la regola della catena $\nabla [\varphi] = [\nabla\varphi] - [\varphi_t] \nabla\varrho$ e allo stesso modo $\operatorname{div} [\nabla u] = [\Delta u] - [\nabla u_t] \cdot \nabla\varrho$. Le divergenze dei tre termini sono
$$ \begin{aligned} \operatorname{div} \Big( \frac1\varrho [\nabla u] \Big) &= -\frac{1}{\varrho^2} \nabla\varrho \cdot [\nabla u] + \frac1\varrho [\Delta u] - \frac1\varrho [\nabla u_t] \cdot \nabla\varrho , \\ -\operatorname{div} \Big( [u] \nabla \frac1\varrho \Big) &= \frac{1}{\varrho^2} \nabla\varrho \cdot [\nabla u] - \frac{1}{\varrho^2} [u_t] , \\ \operatorname{div} \Big( \frac1\varrho [u_t] \nabla\varrho \Big) &= -\frac{1}{\varrho^2} [u_t] + \frac1\varrho [\nabla u_t] \cdot \nabla\varrho - \frac1\varrho [u_{tt}] + \frac{2}{\varrho^2} [u_t] . \end{aligned} $$
La somma è $\frac1\varrho [\Delta u - u_{tt}] = 0$. Tutti i termini sono continui per $y \ne x$, poiché $u \in C^2$.
2. Sia $\varepsilon > 0$ con $\bar B(x, \varepsilon) \subseteq U$. Per il teorema della divergenza in $U \setminus \bar B(x, \varepsilon)$, il flusso del campo $V$ attraverso $\partial U$ è uguale al suo flusso attraverso $\partial B(x, \varepsilon)$ con la normale $\nabla\varrho$, che si allontana da $x$. Su questa sfera
$$ V \cdot \nabla\varrho = \frac1\varepsilon [\nabla u] \cdot \nabla\varrho + \frac{1}{\varepsilon^2} [u] + \frac1\varepsilon [u_t] . $$
Il primo e l'ultimo termine sono al più $\frac C\varepsilon$ e l'area è $4\pi\varepsilon^2$, quindi la loro parte tende a $0$. Il termine centrale dà $4\pi$ volte la media di $u(y, t - \varepsilon)$ sulla sfera, che tende a $4\pi u(x, t)$. Il flusso attraverso $\partial U$ non dipende da $\varepsilon$, quindi è $4\pi u(x, t)$.
3. Per $U = B(x, t)$ vale $\varrho = t$ su $\partial U$, quindi $[u] = u(y, 0) = g(y)$, $[u_t] = h(y)$, $[\partial_\nu u] = \nabla g \cdot \frac{y - x}{t}$, $\partial_\nu \varrho = 1$ e $\partial_\nu \frac1\varrho = -\frac{1}{t^2}$. L'integrale diventa $\frac{1}{4\pi t^2} \int \big( \nabla g \cdot (y - x) + g + th \big) \, dS$. Questa è la formula di Kirchhoff nella forma dell'@eq:pwv-kirchhoff-surface.
:::

::: solution exr:pwv-order
1. Gli errori in $t = \frac34$ per $\lambda = \frac12$ sono $1.73 \cdot 10^{-2}$, $4.47 \cdot 10^{-3}$, $1.12 \cdot 10^{-3}$ e $2.81 \cdot 10^{-4}$. I quozienti tra errori consecutivi sono $3.88$, $3.98$ e $3.99$, quindi l'ordine è $2$. Per $\lambda = 1$ tutti gli errori sono inferiori a $10^{-14}$: si tratta di errori di arrotondamento, come dice la parte 1 della @prop:pwv-leapfrog. Il tempo $t = 1$ darebbe un'idea sbagliata. Lì $\sin k\pi t = 0$ per entrambe le onde, e un errore nella velocità cambia il valore solo al secondo ordine.
2. I quozienti sono $1.8678$, $1.8726$ e $1.8742$. Crescono verso $q = 1.8773$ dal basso. Il dato iniziale contiene le onde con $\theta$ vicino a $\pi$, i cui fattori sono un po' più piccoli di $q$, e al confronto queste si spengono lentamente.
:::

::: solution exr:pwv-lean
Le regole per $F(x - t)$ e $G(x + t)$ come funzioni di $t$ o di $x$ sono `HasDerivAt.comp_const_sub`, `comp_const_add`, `comp_sub_const` e `comp_add_const`. Usale una volta per le derivate prime, come funzioni, e un'altra volta per le seconde. Il segno $-1$ compare due volte in $t$ e `neg_neg` lo elimina.

```lean
import Mathlib.Analysis.Calculus.Deriv.Shift
import Mathlib.Analysis.Calculus.Deriv.Add

theorem two_waves {F G : ℝ → ℝ} (hF : Differentiable ℝ F) (hG : Differentiable ℝ G)
    (hF' : Differentiable ℝ (deriv F)) (hG' : Differentiable ℝ (deriv G)) (x t : ℝ) :
    deriv (fun s => deriv (fun r => F (x - r) + G (x + r)) s) t =
      deriv (fun y => deriv (fun z => F (z - t) + G (z + t)) y) x := by
  have ht : (fun s => deriv (fun r => F (x - r) + G (x + r)) s) =
      fun s => -deriv F (x - s) + deriv G (x + s) := funext fun s =>
    (((hF (x - s)).hasDerivAt.comp_const_sub x s).add
      ((hG (x + s)).hasDerivAt.comp_const_add x s)).deriv
  have hx : (fun y => deriv (fun z => F (z - t) + G (z + t)) y) =
      fun y => deriv F (y - t) + deriv G (y + t) := funext fun y =>
    (((hF (y - t)).hasDerivAt.comp_sub_const y t).add
      ((hG (y + t)).hasDerivAt.comp_add_const y t)).deriv
  have h₁ := ((hF' (x - t)).hasDerivAt.comp_const_sub x t).neg.add
    ((hG' (x + t)).hasDerivAt.comp_const_add x t)
  have h₂ := ((hF' (x - t)).hasDerivAt.comp_sub_const x t).add
    ((hG' (x + t)).hasDerivAt.comp_add_const x t)
  rw [ht, hx]
  exact (h₁.deriv.trans (by rw [neg_neg])).trans h₂.deriv.symm
```
:::
