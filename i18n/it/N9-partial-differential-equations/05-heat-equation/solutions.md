---
title: Soluzioni
source: content/N9-partial-differential-equations/05-heat-equation/solutions.md
source_hash: "f24303f6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pht-opening
1. Dopo $9$ ore. Il tempo cresce come il quadrato della distanza.
2. Per $u = x$ entrambi i membri sono $0$. Per $u = x^2 + 2t$ entrambi i membri sono $2$. Vale $x = t^{1/2} \cdot \frac{x}{\sqrt t}$, quindi $\alpha = -\frac12$, e $x^2 + 2t = t \big( \frac{x^2}{t} + 2 \big)$, quindi $\alpha = -1$.
3. $K_1(0) = (4\pi)^{-1/2} = 0.2821$. Decresce del fattore $\sqrt{100} = 10$.
:::

::: answer chk:pht-cauchy
1. $u(x, t) = 3 + e^{-4t} \cos 2x$, per linearità e per l'@ex:pht-gaussian.
2. Qui $a = \frac18$, quindi per $0 < t < T_a = 2$.
3. La maggiorante nell'@eq:pht-envelope ha il fattore $(4\pi\tau_0)^{-n/2}$, e $p(z, \frac1t)$ è limitato solo per $\frac1t \le \frac{1}{\tau_0}$.
4. $u(x, t) = \int_{-\infty}^x K_t(z) \, dz = \frac12 \big( 1 + \operatorname{erf}\big( \frac{x}{\sqrt{4t}} \big) \big)$. Per $x$ fissato tende a $\frac12$.
:::

::: answer chk:pht-duhamel
1. Il valore iniziale $e^{-s} \cos x$ al tempo $s$ diventa $e^{-(t-s)} e^{-s} \cos x = e^{-t} \cos x$. Quindi $u = t e^{-t} \cos x$. Verifica: $u_t = e^{-t} \cos x - u$ e $u_{xx} = -u$.
2. Nel Passo 2 per le maggioranti di $h_{x_i}$ e $h_{x_i x_j}$, che permettono di derivare sotto il segno di integrale. Nel Passo 3 per la maggiorante integrabile, e nel Passo 4 per la grandezza della parte eliminata.
3. Solo la prima, $h(x, t, t - \varepsilon) = 1$. Qui $h = 1$ e $\Delta h = 0$.
:::

::: answer chk:pht-half-line
1. $\frac{x}{\sqrt{4kt}} = \frac{0.1}{\sqrt{4 \cdot 10^{-6} \cdot 10^4}} = 0.5$. La temperatura è $20 \cdot 0.5205 = 10.4$ gradi.
2. Al quadrato, $T_0^2$. Metà della temperatura dà un quarto dell'età, $24$ milioni di anni.
3. La lunghezza è proporzionale alla radice quadrata del periodo, e $35 \, \mathrm{m}$ è $10$ volte $3.5 \, \mathrm{m}$. Quindi il periodo è $100$ anni.
:::

::: answer chk:pht-maximum
1. Il massimo è $1$ in $(0, 0)$, in basso. Il minimo è $-2$ in $(\pm 1, 1)$, sui lati.
2. Sì. Per ogni $T' < T$ il teorema vale su $\overline{U_{T'}}$, quindi $u \le \max_{\Gamma_T} u$ per $t < T$. Per continuità questo vale anche per $t = T$.
3. Sia $w = \frac{x(1-x)}{2}$. Allora $w_t = 0 = w_{xx} + 1$, e $w \ge 0 = u$ su $\Gamma_T$. La parte 3 del @cor:pht-uniqueness-bounded dà $u \le w$.
:::

::: answer chk:pht-growth
1. Sia $\sigma = S - t$, quindi $\Phi_S = \sigma^{-1/2} e^{x^2/(4\sigma)}$. Allora $\partial_t \Phi_S = \big( \frac{1}{2\sigma} + \frac{x^2}{4\sigma^2} \big) \Phi_S$. Inoltre $\partial_x \Phi_S = \frac{x}{2\sigma} \Phi_S$ e $\partial_x^2 \Phi_S = \big( \frac{1}{2\sigma} + \frac{x^2}{4\sigma^2} \big) \Phi_S$.
2. La minorazione, $u \ge -Ae^{a|x|^2}$, che è la maggiorazione per $-u$. Vale perché $u$ è limitata.
3. Sì. Scegli $a > 0$ con $4aT < 1$. Esiste un numero $A$ tale che $|x| \le Ae^{ax^2}$ per ogni $x$. Quindi sia $u$ sia i dati soddisfano le maggiorazioni, e si applica il @cor:pht-well-posed.
:::

::: answer chk:pht-tychonoff
1. Qui $\varphi' = 2t$, $\varphi'' = 2$ e le derivate successive sono $0$. Quindi $u = t^2 + tx^2 + \frac{x^4}{12}$, e $u_t = 2t + x^2 = u_{xx}$.
2. Per la convergenza uniforme nel Passo 1 vicino a $t = 0$. La prima maggiorazione, che contiene $\frac8t$, dà la convergenza uniforme solo per $t \ge \tau_0 > 0$.
3. Tutti i termini di $u_x$ hanno potenze dispari di $x$, quindi $v(0, t) = 0$. Ma $v$ non è $0$. Altrimenti $u(x, t) = \varphi(t)$ per ogni $x$, e allora $u_{xx} = 0$ non è $u_t = \varphi'(t)$.
:::

::: answer chk:pht-smoothing
1. Per $|x|$ no, poiché non è analitica in $0$ (@prop:pht-interior). Per $x^2$ sì: $u = x^2 + 2(t - 1)$.
2. Lì $\zeta = 1$ su un aperto, quindi $\zeta_s$, $\nabla\zeta$ e $\Delta\zeta$ valgono $0$.
3. È $\varepsilon e^{100 \cdot 0.1} = \varepsilon e^{10}$, circa $22000 \, \varepsilon$.
:::

::: answer chk:pht-schemes
1. Per $\tau \le 5 \cdot 10^{-5}$. Quindi servono almeno $20000$ passi.
2. Per $\lambda = \frac12$ i valori sono $0, \frac12, 0, \frac12, 0$. Per $\lambda = 1$ sono $0, 1, -1, 1, 0$.
3. Se il valore massimo $W_i$ si trova a un estremo, è $0$, e questo dà lo $0$ nella prima disuguaglianza dell'@eq:pht-implicit-maximum. Per l'errore si usa che $E_0^k = E_N^k = 0$.
:::

::: answer chk:pht-p4-link
1. $\int_{-1}^1 K_{1/2}(x) \, dx = \operatorname{erf}\big( \frac{1}{\sqrt2} \big) = 0.683$.
2. $u(x, t) = \mathbb{E} \, g(x + B_t) = (K_{t/2} * g)(x)$.
3. È $(K_{t/2} * \cos)(0) = e^{-t/2}$.
:::

## Esercizi

::: solution exr:pht-kernel-solves
Entrambi valgono $\big( \frac{x^2}{4t^2} - \frac{1}{2t} \big) K_t(x)$. Per il secondo, $\partial_x K_t = -\frac{x}{2t} K_t$, e un'altra derivata dà $-\frac{1}{2t} K_t + \frac{x^2}{4t^2} K_t$. La temperatura cresce dove $x^2 > 2t$, cioè oltre la radice della distanza quadratica media, e decresce al di qua.
:::

::: solution exr:pht-polynomial
Sono $x^2 + 2t$, $x^3 + 6xt$ e $x^4 + 12x^2 t + 12t^2$. Per quest'ultima $u_t = 12x^2 + 24t = u_{xx}$. Sia $T > 0$ e scegli $a > 0$ con $4aT < 1$. Un polinomio $q$ soddisfa $|q(x, t)| \le Be^{ax^2}$ per ogni $x$ e $0 \le t \le T$, con un numero $B$. Quindi i dati soddisfano l'ipotesi del corollario, e $q$ appartiene a $\mathcal{E}_T$, dove la soluzione è unica. Questo vale per ogni $T$.
:::

::: solution exr:pht-gaussian-width
Con $c = -1$ e $n = 3$, $u = (1 + 4t)^{-3/2} e^{-|x|^2/(1 + 4t)}$. Il valore massimo è $(1 + 4t)^{-3/2} = \frac18$ per $1 + 4t = 4$, quindi per $t = \frac34$. L'integrale di $e^{-|x|^2/q}$ su $\mathbb{R}^3$ è $(\pi q)^{3/2}$, quindi l'integrale di $u$ è $\pi^{3/2}$ a ogni istante.
:::

::: solution exr:pht-half-time
Serve $\frac{1}{2\sqrt t} = 0.47694$, quindi $t = \frac{1}{4 \cdot 0.47694^2} = 1.099$. Per lo strato $|x| < b$ la funzione $u(bx, b^2 t)$ è la soluzione del primo problema, quindi il tempo è $1.099 \, b^2$.
:::

::: solution exr:pht-semigroup
Vale
$$ -\frac{|x - y|^2}{4s} - \frac{|y|^2}{4t} = -\frac{s + t}{4st} \Big| y - \frac{t}{s + t} x \Big|^2 - \frac{|x|^2}{4(s + t)} . $$
Infatti i termini con $|y|^2$ e con $x \cdot y$ coincidono, e per $|x|^2$ serve $\frac{1}{4s} = \frac{t}{4s(s + t)} + \frac{1}{4(s + t)}$, ed è vero. L'integrale rispetto a $y$ del primo esponenziale è $\big( \frac{4\pi st}{s + t} \big)^{n/2}$. Insieme ai fattori $(4\pi s)^{-n/2} (4\pi t)^{-n/2}$ questo dà $(4\pi(s + t))^{-n/2}$. Quindi la convoluzione è $K_{s+t}(x)$.
:::

::: solution exr:pht-decay
1. $K_t(z) \le (4\pi t)^{-n/2}$ per ogni $z$, e $|u| \le \int K_t(x - y) |g(y)| \, dy$.
2. La funzione $K_t(x - y) g(y)$ è integrabile su $\mathbb{R}^n \times \mathbb{R}^n$ per il @thm:fub-tonelli, poiché $\iint K_t(x - y) |g(y)| \, dx \, dy = \int |g|$. Quindi il @thm:fub-fubini dà $\int u \, dx = \int g(y) \int K_t(x - y) \, dx \, dy = m$.
3. Sia $\phi(z) = e^{-|z|^2/4}$. Il suo gradiente ha lunghezza $\frac{|z|}{2} \phi(z) \le 1$, quindi $|\phi(z) - \phi(z')| \le |z - z'|$ per il teorema di Lagrange. Inoltre $|\phi(z) - \phi(z')| \le 1$. Poiché $t^{n/2} K_t(z) = (4\pi)^{-n/2} \phi(z/\sqrt t)$,
$$ t^{n/2} |u(x, t) - mK_t(x)| \le (4\pi)^{-n/2} \int_{\mathbb{R}^n} \min\Big( 1, \frac{|y|}{\sqrt t} \Big) |g(y)| \, dy . $$
Il secondo membro non dipende da $x$. La sua funzione integranda è al più $|g|$ e tende a $0$ al crescere di $t$ per ogni $y$. Per il @thm:mct-dominated l'integrale tende a $0$.
:::

::: solution exr:pht-reaction
1. Sia $v = e^{-ct} u$. Allora $v_t = e^{-ct}(u_t - cu) = v_{xx}$ e $v(\cdot, 0) = g$. Quindi $u = e^{ct} (K_t * g)$ è una soluzione, ed è l'unica in $\mathcal{E}_T$, perché lo è anche $v$.
2. La funzione risolve l'equazione se $\mu = c - \frac{\pi^2}{L^2}$. Cresce se e solo se $L > \frac{\pi}{\sqrt c}$.
:::

::: solution exr:pht-drift
Se $v_t = v_{xx}$ e $u(x, t) = v(x + bt, t)$, allora $u_t = bv_x + v_t = bu_x + u_{xx}$. Quindi $u(x, t) = (K_t * g)(x + bt)$. Per $g = e^{-x^2}$ ottieni $u = (1 + 4t)^{-1/2} e^{-(x + bt)^2/(1 + 4t)}$, con valore massimo in $x = -bt$.
:::

::: solution exr:pht-odd
1. Sostituisci $y \to -y$ in $u(-x, t) = \int K_t(-x - y) g(y) \, dy$ e usa il fatto che $K_t$ è pari. Il risultato è $\int K_t(x - y) g(-y) \, dy$, che è $-u(x, t)$ oppure $u(x, t)$.
2. Per $g$ su $(0, \infty)$, limitata e misurabile, poni $u(x, t) = \int_0^\infty (K_t(x - y) + K_t(x + y)) g(y) \, dy$. Questa funzione è $K_t * \tilde g$ con il prolungamento pari $\tilde g$, quindi il @thm:pht-cauchy dà l'equazione e il limite $g(x_0)$ nei punti $x_0 > 0$ dove $g$ è continua. Per la parte 1 e la regolarità, $u(\cdot, t)$ è una funzione pari e liscia, quindi $u_x(0, t) = 0$.
3. Il prolungamento pari è lo strato caldo. Quindi $u(0, t) = \operatorname{erf}\big( \frac{1}{2\sqrt t} \big)$.
:::

::: solution exr:pht-explicit
1. Sia $\lambda \le \frac12$ e siano tutti gli $U_j^k$ in $[a, b]$ con $a \le 0 \le b$. Per $0 < j < N$ il valore $U_j^{k+1}$ è una media di tre di essi con pesi $\ge 0$ e somma $1$, quindi anch'esso appartiene a $[a, b]$, e lo stesso vale per i due valori agli estremi $0$. L'induzione dimostra la parte 1. Allo stesso modo $\max_j |E_j^{k+1}| \le \max_j |E_j^k| + r$, e l'induzione dà la stima con $kr$.
2. Sia $u_j^k = u(jh, t_k)$. La formula di Taylor in $t$ dà $\frac{u_j^{k+1} - u_j^k}{\tau} = u_t(jh, t_k) + \frac\tau2 u_{tt}(jh, \xi)$ per un istante $\xi$ compreso tra $t_k$ e $t_{k+1}$. La formula di Taylor in $x$ all'ordine $4$, per $u_{j+1}^k$ e $u_{j-1}^k$, dà una seconda differenza che differisce da $u_{xx}(jh, t_k)$ per al più $\frac{h^2}{12} M$. Poiché $u_t = u_{xx}$ (per $t = 0$ per continuità),
$$ u_j^{k+1} = \lambda u_{j-1}^k + (1 - 2\lambda) u_j^k + \lambda u_{j+1}^k + \tau\varrho_j^k , \qquad |\varrho_j^k| \le M \Big( \frac\tau2 + \frac{h^2}{12} \Big) . $$
L'errore $E_j^k = U_j^k - u_j^k$ è $0$ agli estremi e per $k = 0$. Quindi la parte 1 con $r = \tau M \big( \frac\tau2 + \frac{h^2}{12} \big)$ dà la stima, poiché $k\tau = t_k$.
3. Se $U_j^k = q(-1)^j$, allora $U_j^{k+1} = q(-1)^j(-\lambda + 1 - 2\lambda - \lambda) = (1 - 4\lambda) q (-1)^j$. Per $\lambda > \frac12$ vale $1 - 4\lambda < -1$, quindi le potenze non sono limitate.
:::

::: solution exr:pht-ancient
Sia $|u| \le M$.

1. Fissa $t \le 0$ e $\tau > 0$. La funzione $(x, s) \mapsto u(x, t - \tau + s)$ per $0 \le s \le \tau$ è una soluzione limitata con dato iniziale $u(\cdot, t - \tau)$, e $K_s * u(\cdot, t - \tau)$ è un'altra. Per il @thm:pht-growth applicato alla differenza e alla sua opposta, sono uguali. Prendi $s = \tau$.
2. Per $x, x'$ reali
$$ |u(x, t) - u(x', t)| \le M \int_{\mathbb{R}} |K_\tau(x - y) - K_\tau(x' - y)| \, dy \le M |x - x'| \int_{\mathbb{R}} |K_\tau'(z)| \, dz = \frac{M|x - x'|}{\sqrt{\pi\tau}} . $$
Per il secondo passaggio scrivi la differenza come integrale di $K_\tau'$ e scambia gli integrali. L'ultimo passaggio è l'@eq:pht-kernel-gradient. Il primo membro non dipende da $\tau$, quindi fai tendere $\tau \to \infty$. Quindi $u(\cdot, t)$ è costante per ogni $t$. Allora $u_t = u_{xx} = 0$ e $u$ è costante.
3. $u = e^{x + t}$.
:::

::: solution exr:pht-periodic
Spezza l'integrale su $\mathbb{R}$ in integrali su intervalli di lunghezza $1$. Poiché $g$ ha periodo $1$,
$$ u(x, t) = \sum_{j \in \mathbb{Z}} \int_0^1 K_t(x - y + j) g(y) \, dy = \int_0^1 P(x - y) g(y) \, dy , \qquad P(z) = \sum_{j \in \mathbb{Z}} K_t(z + j) . $$
Ora $\int_{\mathbb{R}} K_t = \sum_j \int_0^1 K_t(z + j + s) \, ds$. La differenza $|K_t(z + j) - K_t(z + j + s)|$ è al più $\int_{z+j}^{z+j+1} |K_t'|$ per $0 \le s \le 1$. Somma su $j$:
$$ |P(z) - 1| \le \int_{\mathbb{R}} |K_t'| = 2K_t(0) = \frac{1}{\sqrt{\pi t}} . $$
Quindi $|u - m| = \big| \int_0^1 (P(x - y) - 1) g(y) \, dy \big| \le \frac{1}{\sqrt{\pi t}} \max |g|$.

La maggiorazione non è ottimale. La funzione $u(\cdot, s) - m$ è periodica con media $0$. Se parti da questa funzione, la maggiorazione dice che dopo il tempo $\frac4\pi$ il suo massimo è al più la metà. Ripeti il ragionamento, e trovi che $\max |u(\cdot, t) - m|$ decade esponenzialmente. Il dato iniziale $\cos 2\pi x$ dà il tasso esatto $e^{-4\pi^2 t}$.
:::

::: solution exr:pht-mean-value
1. Poni $\sigma = -s$. La condizione $(4\pi\sigma)^{-n/2} e^{-|y|^2/(4\sigma)} > r^{-n}$ significa $|y|^2 < 2n\sigma \log\frac{r^2}{4\pi\sigma}$. Quindi $E(r)$ non è vuoto solo per $0 < \sigma < \frac{r^2}{4\pi}$, e la sua fetta al tempo $-\sigma$ è una palla di raggio $\rho(\sigma)$, dove $\rho(\sigma)^2 = 2n\sigma \log\frac{r^2}{4\pi\sigma} \to 0$ per $\sigma \to 0$. Per $r$ piccolo la chiusura di $E(r)$ sta dove $u$ è regolare.
2. Poiché $K_t$ risolve l'equazione del calore, $k_s = -\Delta k$. Quindi $w_s + \Delta w = \frac{k_s}{k} + \frac{\Delta k}{k} - \frac{|\nabla k|^2}{k^2} = -|\nabla w|^2$. Da $w = -\frac n2 \log(4\pi\sigma) - \frac{|y|^2}{4\sigma}$ si ricava $\nabla w = -\frac{y}{2\sigma}$.
3. La funzione $\psi$ è positiva in $E(r)$ e vale $0$ sul bordo di ogni fetta, e $\nabla\psi = \nabla w$, $\psi_s = w_s$. In ogni fetta integriamo per parti, prima con $\psi$ e poi con $\frac{\psi^2}{2}$:
$$ \int u |\nabla w|^2 \, dy = -\int \psi (\nabla u \cdot \nabla w + u \Delta w) \, dy = \int \Big( \frac{\psi^2}{2} \Delta u + u \psi w_s + u \psi |\nabla w|^2 \Big) \, dy . $$
Qui abbiamo usato $-\int \psi \nabla\psi \cdot \nabla u = \int \frac{\psi^2}{2} \Delta u$ e la parte 2. Ora $u\psi w_s = u \big( \frac{\psi^2}{2} \big)_s$. Integra su $s < -\varepsilon$, per parti in $s$, con $\frac{\psi^2}{2}$ prolungata con $0$ fuori da $E(r)$, che ha derivata continua. Il risultato è $-\iint u_s \frac{\psi^2}{2}$ più il termine $\int u \frac{\psi^2}{2} \, dy$ in $s = -\varepsilon$. Lì $\psi \le \frac n2 \log\frac{r^2}{4\pi\varepsilon}$, e il volume della fetta è una costante moltiplicata per $\big( \varepsilon \log\frac{r^2}{4\pi\varepsilon} \big)^{n/2}$, quindi questo termine tende a $0$. Poiché $u_s = \Delta u$, i termini con $\frac{\psi^2}{2}$ si cancellano. Tutti gli integrali convergono: sulla fetta $|\nabla w|^2 \le \frac{n}{2\sigma} \log\frac{r^2}{4\pi\sigma}$, quindi il suo integrale è al più una potenza del logaritmo moltiplicata per $\sigma^{n/2 - 1}$.
4. Sia $\psi_+ = \max(\psi, 0)$. Per la parte 3, $I(r) = \iint u |\nabla w|^2 \psi_+ \, dy \, ds$ su tutto $(y, s)$ con $s < 0$. In funzione di $r$, $\psi_+$ vale $0$ oppure $w + n\log r$, con derivata $0$ oppure $\frac nr$, tranne che sull'insieme $\psi = 0$, di misura nulla. Per la convergenza dominata $I'(r) = \frac nr \iint_{E(r)} u |\nabla w|^2 = \frac nr I(r)$. Quindi $r^{-n} I(r)$ è costante.

Resta il limite per $r \to 0$. Sia $c$ il valore di $r^{-n} I(r)$ per $u = 1$. Poiché $E(r)$ si riduce all'origine e $u$ è continua lì, $r^{-n} I(r) \to c \, u(0, 0)$ e quindi $r^{-n} I(r) = c \, u(0, 0)$ per ogni $r$ piccolo. Per $c$ usiamo $\int_{|y| < \rho} |y|^2 \, dy = \frac{n\omega_n}{n + 2} \rho^{n+2}$ e la variabile $l = \log\frac{r^2}{4\pi\sigma}$, con $\rho^2 = 2n\sigma l$ e $d\sigma = -\sigma \, dl$:
$$ c = r^{-n} \int \frac{1}{4\sigma^2} \, \frac{n\omega_n}{n + 2} (2n\sigma l)^{n/2 + 1} \, d\sigma = \frac{n\omega_n (2n)^{n/2+1}}{4(n + 2)(4\pi)^{n/2}} \int_0^\infty l^{n/2+1} e^{-nl/2} \, dl . $$
L'ultimo integrale vale $\big( \frac2n \big)^{n/2+2} \Gamma\big( \frac n2 + 2 \big)$ e $\Gamma\big( \frac n2 + 2 \big) = \frac{n + 2}{2} \Gamma\big( \frac n2 + 1 \big)$. Quindi $c = \pi^{-n/2} \omega_n \Gamma\big( \frac n2 + 1 \big) = 1$. Poiché $|\nabla w|^2 = \frac{|y|^2}{4s^2}$, questo è l'@eq:pht-mean-value.
:::

::: solution exr:pht-slow
1. Sostituisci $\sqrt t \, y$ al posto di $y$ in $\int K_t(y) g(y) \, dy$. Poiché $\sqrt t \, K_t(\sqrt t \, y) = K_1(y)$, questa è la tesi.
2. Sia $y \ne 0$, e siano $p = \sqrt{\log(1 + ty^2)}$ e $q = \sqrt{\log(1 + t)}$. Allora
$$ p - q = \frac{1}{p + q} \log\frac{1 + ty^2}{1 + t} \to 0 \qquad (t \to \infty) , $$
dato che il logaritmo tende a $\log y^2$ e $p + q \to \infty$. Quindi $g(\sqrt t \, y) - g(\sqrt t) \to 0$ per ogni $y \ne 0$. La funzione integranda $K_1(y) \big( g(\sqrt t \, y) - g(\sqrt t) \big)$ è al più $2K_1(y)$, quindi per il @thm:mct-dominated $u(0, t) - g(\sqrt t) \to 0$. Il numero $q$ cresce con continuità verso $\infty$, quindi $g(\sqrt t) = \cos q$ assume i valori $1$ e $-1$ a tempi arbitrariamente grandi. Perciò $u(0, t)$ si avvicina infinite volte sia a $1$ sia a $-1$.
3. I dati non sono né integrabili né periodici.
:::

::: solution exr:pht-widder
1. Fissa $t$ e sia $S \le T - t$. Sia $\chi$ continua con $0 \le \chi \le 1$, $\chi = 1$ per $|y| \le R$ e $\chi = 0$ per $|y| \ge R + 1$. Sia $v(x, s) = \int K_s(x - y) \chi(y) u(y, t) \, dy$. I dati $\chi u(\cdot, t)$ sono continui e in valore assoluto al più un certo $M$, quindi $v$ è una soluzione, continua per $s \ge 0$. Per $|x| \ge r > R + 1$ e $0 < s \le S$, la parte 2 della @prop:pht-kernel dà $v(x, s) \le M \int_{|z| \ge r - R - 1} K_s(z) \, dz \le \frac{2SM}{(r - R - 1)^2}$. Fissato $\varepsilon > 0$, per $r$ grande questo è al più $\varepsilon$. Nel cilindro su $(-r, r)$ la soluzione $v - \varepsilon$ è al più $u(x, t + s)$ sul bordo parabolico: per $s = 0$ poiché $\chi \le 1$, e per $|x| = r$ poiché $u \ge 0$. Per il @thm:pht-maximum questo vale anche all'interno. Fai tendere $r \to \infty$ e $\varepsilon \to 0$: ottieni $v(x, s) \le u(x, t + s)$. Poi fai tendere $R \to \infty$, e la tesi viene dalla convergenza monotona.
2. Sia $g = u(\cdot, 0)$. Per la parte 1, $\int K_T(y) g(y) \, dy \le u(0, T)$ è finito, quindi $G(y) = g(y) e^{-y^2/(4T)}$ è integrabile. La dimostrazione del @thm:pht-cauchy funziona con $a = \frac{1}{4T}$ e con $g = G e^{ay^2}$, dove la funzione integrabile $G$ prende il posto della costante $A$. Nel Passo 1 la maggiorante ha in più il fattore $G(y)$. Nel Passo 3 la maggiorante per $|z| > \delta$ e $|x| \le R$ è
$$ K_t(z) \, e^{|x - z|^2/(4T)} \le e^{R^2/(2T)} \, (4\pi t)^{-1/2} \, e^{-\delta^2/(8t)} \qquad \Big( t \le \frac T4 \Big) , $$
che tende a $0$. Quindi $K_t * g$ è una soluzione per $0 < t < T$, continua per $t \ge 0$ con dato iniziale $g$. Per la parte 1 è al più $u$. Quindi la differenza è una soluzione $\ge 0$ su $[0, T)$ con dato iniziale $0$.
3. La funzione $u$ è continua, quindi $w$ ha la derivata continua $w_t = u$. Per $\varepsilon > 0$ sia $w_\varepsilon(x, t) = \int_\varepsilon^t u \, ds$. Possiamo derivare sotto il segno di integrale, quindi $\partial_x^2 w_\varepsilon = \int_\varepsilon^t u_s \, ds = u(x, t) - u(x, \varepsilon)$. Quindi, con due numeri $\alpha_\varepsilon, \beta_\varepsilon$,
$$ w_\varepsilon(x, t) = \alpha_\varepsilon + \beta_\varepsilon x + \int_0^x (x - y) \big( u(y, t) - u(y, \varepsilon) \big) \, dy . $$
Fai tendere $\varepsilon \to 0$. Il primo membro tende a $w$, e $u(y, \varepsilon) \to 0$ uniformemente sugli insiemi limitati. Quindi anche $\alpha_\varepsilon$ e $\beta_\varepsilon$ convergono, e $w = \alpha + \beta x + \int_0^x (x - y) u(y, t) \, dy$. Quindi $w_{xx} = u = w_t \ge 0$, e $w$ è convessa in $x$.
4. Per la convessità $w(x, t) \le \frac12 \big( w(x + z, t) + w(x - z, t) \big)$. La media su $0 \le z \le 1$ dà $w(x, t) \le \frac12 \int_{x-1}^{x+1} w(y, t) \, dy$. Su questo intervallo $K_s(y) \ge (4\pi s)^{-1/2} e^{-(|x| + 1)^2/(4s)}$. La funzione $w$ soddisfa le ipotesi della parte 1. Cresce in $t$, poiché $w_t = u \ge 0$. Quindi per $t \le T - s$
$$ w(x, t) \le \sqrt{\pi s} \, e^{(|x| + 1)^2/(4s)} \int_{\mathbb{R}} K_s(y) w(y, t) \, dy \le \sqrt{\pi s} \, e^{(|x| + 1)^2/(4s)} \, w(0, T) . $$
Poiché $(|x| + 1)^2 \le 2x^2 + 2$, questa è una maggiorazione della forma dell'@eq:pht-growth-solution. Per il @thm:pht-growth, $w \le 0$ su $[0, T - s]$. Quindi $w = 0$ e $u = w_t = 0$ lì. Il numero $s > 0$ è arbitrario, e $u$ è continua, quindi $u = 0$ su $[0, T]$. Nella parte 2 l'intervallo era $[0, T)$. Usiamo il risultato su $[0, T']$ per ogni $T' < T$.
5. Assume valori negativi in $\mathbb{R} \times (0, T]$ per ogni $T > 0$, per piccolo che sia.
:::

::: solution exr:pht-tychonoff-1935
1. Su $\operatorname{Re} z > 0$ la funzione $z^{-p}$ è olomorfa con il ramo principale del logaritmo. La funzione $(1 + w)^{-p}$ è continua in $w = 0$ con valore $1$, quindi esiste $\theta \in (0, 1)$ tale che $\operatorname{Re} (1 + w)^{-p} \ge \frac12$ per $|w| \le \theta$. Sulla circonferenza $|z - t| = \theta t$ vale $z = t(1 + w)$ e $|e^{-1/z^p}| \le e^{-1/(2t^p)}$. La stima di Cauchy (@thm:cif-estimates) dà la tesi.
2. Poni $s = \frac1t$. Il massimo di $s^k e^{-s^p/2}$ è in $s^p = \frac{2k}{p}$, quindi $|\varphi_p^{(k)}| \le k! \, C_1^k \, k^{k/p}$ con una costante $C_1$. Questo vale anche per $t \le 0$, dove tutte le derivate sono $0$. Le maggioranti dei termini nel Passo 1 della dimostrazione del @thm:pht-tychonoff hanno ora rapporti della grandezza di $k^{1 + 1/p}/k^2$. Tendono a $0$ perché $p > 1$. Quindi la serie converge come prima. Come nella parte 3 di quel teorema, $|u| \le \exp\big( \frac{x^2 s}{\theta} - \frac{s^p}{2} \big)$. Per $x \ne 0$ poni $s = |x|^{2/(p-1)} \sigma$. L'esponente è $|x|^{2p/(p-1)} \big( \frac\sigma\theta - \frac{\sigma^p}{2} \big)$ e la parentesi ha un massimo finito $C$ per $\sigma > 0$.
3. Prendi $p \ge 1 + \frac2\varepsilon$. Allora $\frac{2p}{p-1} = 2 + \frac{2}{p-1} \le 2 + \varepsilon$. Poiché $|x|^q \le 1 + |x|^{2+\varepsilon}$ per $q \le 2 + \varepsilon$, la soluzione della parte 2 appartiene alla classe, e lo stesso vale per $0$. Entrambe hanno dato iniziale $0$.
4. Ripetiamo il Passo 1 della dimostrazione del @thm:pht-growth con l'intervallo $U = (0, r)$ al posto della palla, con $v = u - \mu\Phi_S$. Sulla base e in $x = 0$ vale $v \le 0$, e in $x = r$ vale $v \le 0$ per $r$ abbastanza grande. Quindi $v \le 0$, e passando al limite per $\mu \to 0$ ottieni $u \le 0$ per $t \le \frac{1}{8a}$. Lo stesso vale per $-u$. Poi prosegui a passi, come nel Passo 2.
:::

::: solution exr:pht-orders
1. I coefficienti dei seni di $x(1 - x)$ sono $\frac{8}{(m\pi)^3}$ per $m$ dispari e $0$ per $m$ pari. Gli errori massimi nei punti della griglia sono questi.

| $N$ | esplicito, $\lambda = 0.4$ | esplicito, $\lambda = \frac16$ | implicito, $\lambda = 0.4$ | implicito, $\tau = h$ |
|---|---|---|---|---|
| $16$ | $4.19 \cdot 10^{-4}$ | $2.11 \cdot 10^{-7}$ | $1.01 \cdot 10^{-3}$ | $2.36 \cdot 10^{-2}$ |
| $32$ | $1.04 \cdot 10^{-4}$ | $1.32 \cdot 10^{-8}$ | $2.53 \cdot 10^{-4}$ | $1.29 \cdot 10^{-2}$ |
| $64$ | $2.61 \cdot 10^{-5}$ | $8.22 \cdot 10^{-10}$ | $6.33 \cdot 10^{-5}$ | $6.79 \cdot 10^{-3}$ |
| $128$ | $6.51 \cdot 10^{-6}$ | $5.14 \cdot 10^{-11}$ | $1.58 \cdot 10^{-5}$ | $3.48 \cdot 10^{-3}$ |

I logaritmi in base $2$ dei quozienti danno gli ordini $2$, $4$, $2$ e, lentamente, $1$.

2. I coefficienti sono ora $\frac{2}{m\pi} \big( \cos \frac{m\pi}{4} - \cos \frac{3m\pi}{4} \big)$. Con il valore $1$ nei salti, l'errore per $\lambda = 0.4$ è $2.33 \cdot 10^{-2}$ per $N = 16$ e $3.18 \cdot 10^{-3}$ per $N = 128$, e l'ordine è solo $1$. Il dato iniziale sulla griglia è un blocco troppo largo di circa $h$. Con il valore $\frac12$ gli errori sono $2.30 \cdot 10^{-3}$ e $3.59 \cdot 10^{-5}$, e l'ordine torna a essere $2$. Per $\lambda = \frac16$ l'ordine è ancora $1$ oppure $2$, non più $4$. Il test `TestOrdersAtJump` del pacchetto ripete la parte 2.
:::

::: solution exr:pht-lean-mass
Mathlib enuncia `integral_gaussian b : ∫ x : ℝ, Real.exp (-b * x ^ 2) = √(π / b)`. Usalo con $b = \frac{1}{4t}$ e porta il fattore costante fuori dall'integrale.

```lean
import Mathlib.Analysis.SpecialFunctions.Gaussian.GaussianIntegral

open Real MeasureTheory

theorem heat_kernel_mass {t : ℝ} (ht : 0 < t) :
    ∫ x : ℝ, (√(4 * π * t))⁻¹ * exp (-(1 / (4 * t)) * x ^ 2) = 1 := by
  rw [integral_const_mul, integral_gaussian]
  have h : π / (1 / (4 * t)) = 4 * π * t := by field_simp
  rw [h]
  exact inv_mul_cancel₀ (by positivity)
```
:::
