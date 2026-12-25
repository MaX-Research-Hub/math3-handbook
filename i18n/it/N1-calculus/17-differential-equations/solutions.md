---
title: Soluzioni
source: content/N1-calculus/17-differential-equations/solutions.md
source_hash: "8d0d7cce"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ode-intro
1. $y' = 2x \cdot Ce^{x^2} = 2xy$. La condizione $y(0) = C = 3$ dà $y = 3e^{x^2}$.
2. La pendenza in $(1, 2)$ è $1 + 4 = 5$. La pendenza $x^2 + y^2$ è 0 solo nell'origine.
3. Per l'@ex:ode-antiderivative, $y = 2 + \int_0^x \cos t\,dt = 2 + \sin x$.
:::

::: answer chk:ode-exponential
1. $T_{1/2} = (\ln 2)/0.1 = 6.93$ giorni.
2. Per l'@eq:ode-exp-solution, $y = 2e^{-3(x - 1)}$.
3. $k = (\ln 2)/20$ all'anno, e $e^{kt} = 10$ dà $t = 20 \ln 10 / \ln 2 = 66.4$ anni.
:::

::: answer chk:ode-separable
1. $e^y y' = 1$, quindi $e^y = x + C$, e $y(0) = 0$ dà $C = 1$. Quindi $y = \ln(1 + x)$, su $(-1, \infty)$.
2. $y y' = x$, quindi $y^2 = x^2 + 1$. Poiché $y(0) = 1 > 0$, $y = \sqrt{x^2 + 1}$, su $\mathbb{R}$.
3. Per l'@eq:ode-logistic-solution, $y = 50$ quando $9 e^{-0.5t} = 1$, quindi $t = 2 \ln 9 = 4.39$ anni.
:::

::: answer chk:ode-linear
1. $(e^{2x} y)' = 4e^{2x}$, quindi $e^{2x} y = 2e^{2x} - 2$ e $y = 2 - 2e^{-2x}$.
2. $(y/x)' = (y' - y/x)/x = 1$, quindi $y/x = x + C$ e $y = x^2 + Cx$.
3. Per l'@ex:ode-forced, $y(x) - \tfrac12(\sin x - \cos x) = Ce^{-x}$ con $C = y(0) + \tfrac12$.
:::

::: answer chk:ode-oscillator
1. $y = 2 \cos x - \sin x$, per il @thm:sin-cos-ode.
2. $R = \sqrt 2$ e $\cos \varphi = \sin \varphi = 1/\sqrt 2$, quindi $\varphi = \pi/4$ e $\cos x + \sin x = \sqrt 2 \cos(x - \pi/4)$.
3. $(\sin 2x)'' = -4 \sin 2x$, quindi $y'' + y = -3 \sin 2x$, che non è 0. La funzione risolve $y'' + 4y = 0$.
:::

::: answer chk:ode-picard
1. $\varphi_1 = 1 + x^2$, $\varphi_2 = 1 + \int_0^x 2t(1 + t^2)\,dt = 1 + x^2 + x^4/2$, $\varphi_3 = 1 + x^2 + x^4/2 + x^6/6$. Queste sono le somme parziali della serie di $e^{x^2}$, la soluzione.
2. Sì, con $L = 1$, poiché $\big| |y| - |z| \big| \le |y - z|$. No per $\sqrt{|y|}$: con $z = 0$ il rapporto $\sqrt{|y|}/|y| = 1/\sqrt{|y|}$ non è limitato per $y \to 0$.
3. Su $R$ si ha $|1 + y^2| \le 2 = M$ e $|y^2 - z^2| \le 2|y - z|$, quindi $L = 2$ e $h = \min(1, \tfrac12) = \tfrac12$. La soluzione $\tan x$ esiste su $(-\pi/2, \pi/2)$, che è un intervallo più lungo.
:::

::: answer chk:ode-euler
1. $y_1 = 1 + 0.5 \cdot 1 = 1.5$ e $y_2 = 1.5 + 0.5 \cdot (0.5 + 1.5) = 2.5$. La soluzione ha $y(1) = 2e - 2 = 3.4366$, quindi l'errore è $0.94$.
2. $s_1 = 1$ e $s_2 = 1 + h$, quindi $y_1 = 1 + \tfrac12 h (2 + h) = 1 + h + h^2/2$. Questo è l'inizio della serie di $e^h$, e la differenza è circa $h^3/6$.
3. L'errore del metodo di Eulero è circa $ch$, quindi $h$ deve ridursi del fattore 10. Per il metodo di Heun l'errore è circa $ch^2$, e il fattore è $\sqrt{10} = 3.16$.
:::

## Esercizi

::: solution exr:ode-verify
1. $y' = e^x + x e^x = e^x + y$.
2. $y' = -2x/(1 + x^2)^2 = -2x y^2$.
3. $y' = 1/(2\sqrt x)$, quindi $2xy' = \sqrt x = y$.
4. $y'' = -3 \cos x + \sin x = -y$, $y(0) = 3$ e $y'(0) = -3 \sin 0 - \cos 0 = -1$.
:::

::: solution exr:ode-separable-practice
1. $y y' = x^2$ dà $y^2 = 1 + \tfrac23 x^3$, quindi $y = \sqrt{1 + 2x^3/3}$, per $x > -(3/2)^{1/3} = -1.1447$.
2. $y'/(1 + y^2) = 1$ dà $\arctan y = x + \pi/4$, quindi $y = \tan(x + \pi/4)$, su $(-3\pi/4, \pi/4)$.
3. $y'/y = \cos x$ dà $\ln(y/2) = \sin x$, quindi $y = 2e^{\sin x}$, su $\mathbb{R}$.
:::

::: solution exr:ode-linear-practice
1. $(e^{3x} y)' = 6e^{3x}$, quindi $y = 2 - 2e^{-3x}$.
2. Con $P = -x^2$: $(e^{-x^2} y)' = x e^{-x^2}$, quindi $e^{-x^2} y = \tfrac12 - \tfrac12 e^{-x^2}$ e $y = \tfrac12 (e^{x^2} - 1)$.
3. $(xy)' = xy' + y = x^2$, quindi $xy = x^3/3 + C$, e $y(1) = 1$ dà $C = \tfrac23$. Quindi $y = x^2/3 + 2/(3x)$.
:::

::: solution exr:ode-euler-hand
I passi danno $y_1 = 1$, $y_2 = 0.875$, $y_3 = 0.65625$ e $y_4 = 0.41015625$. La soluzione vale $e^{-1} = 0.367879$ in $x = 1$, quindi l'errore è $0.0423$.
:::

::: solution exr:ode-cooling
1. $u = T - A$ soddisfa $u' = -ku$, quindi $T(t) = A + (T_0 - A) e^{-kt}$ per il @thm:exp-ode-unique.
2. $20 + 70 e^{-5k} = 80$ dà $k = \ln(7/6)/5 = 0.03083$ al minuto.
3. $70 e^{-kt} = 30$ dà $t = \ln(7/3)/k = 27.5$ minuti.
:::

::: solution exr:ode-logistic-solve
1. Sia $c = K/y_0 - 1$ e $D = 1 + ce^{-rt}$, quindi $y = K/D$. Allora $y' = Krce^{-rt}/D^2$, e $ry(1 - y/K) = r(K/D)(D - 1)/D = Krce^{-rt}/D^2$. Inoltre $y(0) = K/(1 + c) = y_0$. Per $y_0 > 0$ si ha $c > -1$, quindi $D > 0$ per $t \ge 0$.
2. $y = K/2$ se e solo se $ce^{-rt} = 1$, cioè $t = (\ln c)/r = t^*$, e $c > 1$ per $y_0 < K/2$. Poiché $ce^{-rt^*} = 1$, si ottiene $y(t^* \pm s) = K/(1 + e^{\mp rs})$, e $\dfrac{1}{1 + e^{-rs}} + \dfrac{1}{1 + e^{rs}} = 1$.
3. Per $y_0 < 0$ si ha $c < -1$, e $D$ è 0 in $t_1 = \ln(-c)/r > 0$. La soluzione decresce e tende a $-\infty$ per $t \to t_1$. Una popolazione non è mai negativa, quindi questo caso non ha significato per il modello.
:::

::: solution exr:ode-oscillator
1. Per la regola della catena $z'(x) = y'(x/\omega)/\omega$ e $z''(x) = y''(x/\omega)/\omega^2 = -y(x/\omega) = -z(x)$. Quindi $z = a \cos + b \sin$, e $y(x) = z(\omega x) = a \cos \omega x + b \sin \omega x$.
2. $\omega = \sqrt{50/0.5} = 10$ al secondo, quindi il periodo è $2\pi/10 = 0.628$ secondi.
:::

::: solution exr:ode-blow-up
1. $y'/y^3 = 1$ dà $\tfrac12(1 - y^{-2}) = x$, quindi $y = 1/\sqrt{1 - 2x}$ per $x < \tfrac12$. Tende all'infinito per $x \to \tfrac12$.
2. Allo stesso modo $y = c/\sqrt{1 - 2c^2 x}$, per $x < 1/(2c^2)$.
3. Per il @thm:linear-first-order la soluzione esiste su tutto $\mathbb{R}$. È continua, quindi è limitata su ogni intervallo chiuso per il @thm:extreme-value, e non può tendere all'infinito in un punto finito.
:::

::: solution exr:ode-picard-practice
1. $\varphi_1 = \int_0^x t\,dt = x^2/2$, $\varphi_2 = \int_0^x (t + t^2/2)\,dt = x^2/2 + x^3/6$, e $\varphi_3 = x^2/2 + x^3/6 + x^4/24$.
2. $\varphi_n = \sum_{k=2}^{n+1} x^k/k!$, per induzione. Il limite è $e^x - 1 - x$.
3. $(e^{-x} y)' = x e^{-x}$ dà $e^{-x} y = 1 - (x + 1) e^{-x}$, quindi $y = e^x - x - 1$, la stessa funzione.
:::

::: solution exr:ode-bernoulli
1. $v' = (1 - m) y^{-m} y' = (1 - m) y^{-m} (q y^m - p y) = (1 - m)(q - p v)$.
2. L'equazione logistica è $y' - ry = -(r/K) y^2$, con $m = 2$, $p = -r$ e $q = -r/K$. Quindi $v = 1/y$ soddisfa $v' + rv = r/K$, con soluzione $v = 1/K + (1/y_0 - 1/K)e^{-rt}$ per il @thm:linear-first-order. Allora $y = 1/v$ è l'@eq:ode-logistic-solution.
:::

::: hint exr:ode-continuous-dependence
Applica il @thm:gronwall a $u = |y - z|$ con $C = |y_0 - z_0|$. Per $y' = y$ la differenza è esattamente $(y_0 - z_0)e^{x - x_0}$. Nella parte 3 la distanza è $0.001\, e^{10} = 22.0$.
:::

::: hint exr:ode-lipschitz
Per $\sin(xy)$ e $xy^2$ usa la @prop:mvt-lipschitz con le derivate $x \cos(xy)$ e $2xy$ in $y$. Per $x|y|$ usa $\big| |y| - |z| \big| \le |y - z|$. Per $\sqrt{|y|}$ confronta con $z = 0$. Nella parte 2, prova con $y = x^2/4$ per $x \ge 0$.
:::

::: hint exr:ode-euler-stability
Nella parte 1, $|1 - \lambda h| < 1$ se e solo se $0 < \lambda h < 2$. Nella parte 2, con $s = \lambda h$, il numero $1 - s + s^2/2$ è almeno $\tfrac12$, ed è minore di 1 se e solo se $0 < s < 2$. Nella parte 3, risolvi $y_{k+1} = y_k - \lambda h y_{k+1}$ rispetto a $y_{k+1}$.
:::

::: hint exr:ode-heun-order
La soluzione in $x = 2$ è $e^{-4}$. Nella parte 2 l'errore locale è $\sum_{k \ge 3} h^k/k!$. Nella parte 3 il rapporto tende a 16: il metodo ha ordine 4.
:::

::: hint exr:ode-peano
Nel passo 2, scegli per ogni $\varepsilon > 0$ un numero finito di punti razionali di $J$ con intervalli minori di $\varepsilon/(3M)$; la stima del passo 1 controlla i valori negli altri punti. Nel passo 3, $\psi_n'$ è uguale a $f$ all'estremo sinistro di ogni passo, e la continuità uniforme di $f$ (@thm:heine-cantor, nella sua forma per un rettangolo) rende piccola la differenza rispetto a $f(t, \psi_n(t))$.
:::
