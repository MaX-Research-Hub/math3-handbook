---
title: Esercizi
source: content/N9-partial-differential-equations/05-heat-equation/exercises.md
source_hash: "d9c36046"
translator: agent
reviewed_by: ""
---

::: exercise exr:pht-kernel-solves {level=1}
Sia $n = 1$. Calcola $\partial_t K_t(x)$ e $\partial_x^2 K_t(x)$ a partire dall'@eq:pht-kernel e verifica che sono uguali. Per quali $x$ la temperatura in $x$ cresce al tempo $t$?
:::

::: exercise exr:pht-polynomial {level=1}
Trova le soluzioni per $n = 1$ con dati $x^2$, $x^3$ e $x^4$ che sono polinomi in $x$ e $t$. Perché il @cor:pht-well-posed dice che ciascuna è uguale all'@eq:pht-solution?
:::

::: exercise exr:pht-gaussian-width {level=1}
Sia $g(x) = e^{-|x|^2}$ su $\mathbb{R}^3$. Trova $u$ con il @lem:pht-gaussian-data. A quale istante il valore massimo è sceso a $\frac18$? Verifica che l'integrale su $\mathbb{R}^3$ resta invariato.
:::

::: exercise exr:pht-half-time {level=1}
Nello strato caldo dell'@eq:pht-layer, trova l'istante in cui la temperatura al centro è $\frac12$. Usa $\operatorname{erf}(0.47694) = 0.5$. Come cambia questo istante se lo strato è $|x| < b$?
:::

::: exercise exr:pht-semigroup {level=2}
Dimostra $K_s * K_t = K_{s+t}$ senza la trasformata di Fourier. Completa il quadrato in $y$ nell'esponente $-\frac{|x - y|^2}{4s} - \frac{|y|^2}{4t}$.
:::

::: exercise exr:pht-decay {level=2}
Dimostra la @prop:pht-decay. Per la parte 3 scrivi $t^{n/2}(u - mK_t)$ come un unico integrale in $y$ e usa il fatto che $e^{-|z|^2/4}$ ha gradiente limitato.
:::

::: exercise exr:pht-reaction {level=2}
Sia $c$ un numero reale.

1. Trova la soluzione di $u_t = u_{xx} + cu$ su $\mathbb{R}$ con dato continuo e limitato $g$. Usa un fattore che dipende da $t$.
2. I batteri crescono al tasso $c > 0$ e si diffondono con diffusività $1$ su un intervallo $0 < x < L$, e muoiono agli estremi. Per quali $L$ la popolazione $e^{\mu t} \sin \frac{\pi x}{L}$ cresce?
:::

::: exercise exr:pht-drift {level=2}
Risolvi $u_t = u_{xx} + bu_x$ su $\mathbb{R}$ con dato continuo e limitato, passando a un sistema di riferimento mobile, $u(x, t) = v(x + bt, t)$. Dove si trova il massimo all'istante $t$ se $g(x) = e^{-x^2}$?
:::

::: exercise exr:pht-odd {level=2}
Sia $g$ limitata e continua su $\mathbb{R}$ e sia $u = K_t * g$.

1. Dimostra che $u(\cdot, t)$ è dispari se $g$ è dispari, e pari se $g$ è pari.
2. Trova una formula come l'@eq:pht-half-line per la semiretta con estremità isolata, $u_x(0, t) = 0$, e dimostrala.
3. Una semiretta $x > 0$ con estremità isolata ha dato iniziale $1$ per $x < 1$ e $0$ per $x > 1$. Trova la temperatura all'estremità.
:::

::: exercise exr:pht-explicit {level=3}
Dimostra la @prop:pht-explicit.

1. Dimostra la parte 1. Poi mostra che per numeri $E_j^k$ con $E_0^k = E_N^k = 0$ e $E_j^{k+1} = \lambda E_{j-1}^k + (1 - 2\lambda)E_j^k + \lambda E_{j+1}^k + r_j^k$, $|r_j^k| \le r$, vale $\max_j |E_j^k| \le \max_j |E_j^0| + kr$.
2. Sostituisci la soluzione esatta nello schema e maggiora l'errore di un passo con la formula di Taylor. Deduci la parte 2.
3. Dimostra la parte 3.
:::

::: exercise exr:pht-ancient {level=3}
Sia $u$ una soluzione limitata di $u_t = u_{xx}$ su $\mathbb{R} \times (-\infty, 0]$, con derivate continue $u_t, u_x, u_{xx}$.

1. Usa il @thm:pht-growth per scrivere $u(\cdot, t)$ come $K_\tau * u(\cdot, t - \tau)$ per ogni $\tau > 0$.
2. Dimostra che $u$ è costante.
3. Trova una soluzione su $\mathbb{R} \times (-\infty, 0]$ che sia positiva e non costante.
:::

::: exercise exr:pht-periodic {level=3}
Sia $g$ continua su $\mathbb{R}$ con periodo $1$, sia $m = \int_0^1 g \, dy$ e sia $u = K_t * g$. Dimostra che
$$ |u(x, t) - m| \le \frac{1}{\sqrt{\pi t}} \max |g| . $$
Scrivi $u$ come integrale su un periodo con il nucleo $\sum_{j \in \mathbb{Z}} K_t(x - y + j)$ e confronta questa somma con $\int_{\mathbb{R}} K_t = 1$. La maggiorazione è ottimale per $t$ grande?
:::

::: exercise exr:pht-mean-value {level=3}
Sia $u$ una soluzione liscia di $u_t = \Delta u$ vicino all'origine di $\mathbb{R}^n \times \mathbb{R}$. Per $s < 0$ poni $k(y, s) = K_{-s}(y)$ e per $r > 0$ piccolo poni $E(r)$ l'insieme di tutti gli $(y, s)$ con $s < 0$ e $k(y, s) > r^{-n}$. Dimostra che
$$ u(0, 0) = \frac{1}{4r^n} \iint_{E(r)} u(y, s) \, \frac{|y|^2}{s^2} \, dy \, ds . $$ {#eq:pht-mean-value}

1. Descrivi $E(r)$ e mostra che è contenuto in $-\frac{r^2}{4\pi} < s < 0$.
2. Poni $w = \log k$ e $\psi = w + n\log r$. Dimostra che $w_s + \Delta w = -|\nabla w|^2$ e $|\nabla w|^2 = \frac{|y|^2}{4s^2}$.
3. Poni $I(r) = \iint_{E(r)} u |\nabla w|^2 \, dy \, ds$. Integra per parti, in $y$ e in $s$, per mostrare che $I(r) = \iint_{E(r)} u \, \psi \, |\nabla w|^2 \, dy \, ds$.
4. Deduci che $I'(r) = \frac nr I(r)$ e completa la dimostrazione.
:::

::: exercise exr:pht-slow {level=3}
Sia $g(x) = \cos \sqrt{\log(1 + x^2)}$ su $\mathbb{R}$ e sia $u = K_t * g$.

1. Dimostra che $u(0, t) = \int_{\mathbb{R}} K_1(y) \, g(\sqrt t \, y) \, dy$.
2. Dimostra che $u(0, t) - g(\sqrt t) \to 0$ per $t \to \infty$. Concludi che $u(0, t)$ non ha limite.
3. Perché questo non contraddice la @prop:pht-decay o l'@exr:pht-periodic?
:::

::: exercise exr:pht-widder {level=4 source=widder1944}
L'articolo di Widder del 1944 mostra che una temperatura mai negativa è determinata dal proprio dato iniziale. Sia $u \ge 0$ continua su $\mathbb{R} \times [0, T]$, con $u_t = u_{xx}$ e derivate continue $u_t, u_x, u_{xx}$ per $0 < t \le T$.

1. Sia $0 \le t < t + s \le T$. Dimostra che $\int_{\mathbb{R}} K_s(x - y) u(y, t) \, dy \le u(x, t + s)$. Tronca prima $u(\cdot, t)$ all'esterno di un intervallo grande e fai il confronto su un cilindro molto largo.
2. Deduci che $u - K_t * u(\cdot, 0)$ è una soluzione $\ge 0$ con dato iniziale $0$. Quindi basta dimostrare questo: se $u(\cdot, 0) = 0$, allora $u = 0$.
3. Poni $u(\cdot, 0) = 0$ e $w(x, t) = \int_0^t u(x, s) \, ds$. Dimostra che $w_t = w_{xx} = u$, quindi $w$ è convessa in $x$.
4. Usa la parte 1 per $w$ e la convessità per maggiorare $w(x, t)$ con $Ce^{(|x| + 1)^2/(4s)}$ per $t \le T - s$. Concludi che $u = 0$.
5. La soluzione di Tychonoff ha dato iniziale $0$ e non è identicamente nulla. Che cosa ne dice il teorema?
:::

::: exercise exr:pht-tychonoff-1935 {level=4 source=tychonoff1935b}
L'articolo di Tychonoff del 1935 cerca la classe più grande di funzioni in cui la soluzione è unica. Sia $p > 1$, $\varphi_p(t) = e^{-1/t^p}$ per $t > 0$ e $\varphi_p(t) = 0$ per $t \le 0$.

1. Dimostra che esiste un numero $\theta \in (0, 1)$ tale che $|\varphi_p^{(k)}(t)| \le k! (\theta t)^{-k} e^{-1/(2t^p)}$ per ogni $k \ge 0$ e $t > 0$.
2. Dimostra che l'@eq:pht-tychonoff con $\varphi_p$ è una soluzione su $\mathbb{R}^2$ con $|u(x, t)| \le \exp\big( C|x|^{2p/(p-1)} \big)$.
3. Sia $\varepsilon > 0$. Dimostra che l'unicità non vale nella classe delle soluzioni con $|u| \le Be^{b|x|^{2 + \varepsilon}}$.
4. L'articolo tratta anche la semiretta. Sia $u$ una soluzione per $x > 0$, $0 < t \le T$ con $u_t$ e $u_{xx}$ continue, continua anche per $x \ge 0$, $0 \le t \le T$, con $u(x, 0) = 0$, $u(0, t) = 0$ e $|u| \le Ae^{ax^2}$. Dimostra che $u = 0$.
:::

::: exercise exr:pht-orders {level=2 compute=true}
Usa l'@alg:pht-schemes su $(0, 1)$ con $N = 16, 32, 64, 128$ fino al tempo $t = \frac18$. Il dato iniziale $\sum_m b_m \sin m\pi x$ ha soluzione esatta $\sum_m b_m e^{-m^2 \pi^2 t} \sin m\pi x$.

1. Prendi il dato iniziale $x(1 - x)$. Trova l'ordine in $h$ dello schema esplicito con $\lambda = 0.4$ e $\lambda = \frac16$, e dello schema implicito con $\lambda = 0.4$ e con $\tau = h$.
2. Prendi il dato iniziale $1$ per $\frac14 \le x \le \frac34$ e $0$ altrove, prima con valore $1$ nei due punti della griglia agli salti, poi con valore $\frac12$ in quei punti. Che cosa succede all'ordine per $\lambda = 0.4$ e $\lambda = \frac16$?
:::

::: exercise exr:pht-lean-mass {level=1 lean=true}
In Lean con Mathlib, dimostra che il nucleo del calore in una dimensione ha integrale $1$ per ogni $t > 0$. Usa `integral_gaussian`.
:::

## Approfondimenti

- L'aritmetica di Kelvin era corretta, ma la sua risposta era sbagliata di un fattore quasi $50$. Quale delle sue ipotesi si poteva verificare nel 1862?
- Spiega a un compagno perché il doppio spessore di un muro richiede quattro volte il tempo. Quanto tempo serve per un arrosto, se uno con tutte le dimensioni dimezzate richiede un'ora?
- La barra di Tychonoff si scalda senza causa. È un fatto sul calore o sull'equazione?
- Progetto: misura la temperatura in una pentola con sabbia, in superficie e a due profondità, mentre una lampada si accende e si spegne ogni dieci minuti. Trova la diffusività della sabbia prima dall'attenuazione e poi dal ritardo.
