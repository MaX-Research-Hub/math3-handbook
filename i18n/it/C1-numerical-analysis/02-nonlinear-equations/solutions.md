---
title: Soluzioni
source: content/C1-numerical-analysis/02-nonlinear-equations/solutions.md
source_hash: "c1d6fd78"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nle-brackets
1. La corda per $(1, -1)$ e $(2, 2)$ incontra l'asse in $x = 2 - 2/3 = 4/3$. Poiché $f(4/3) = -2/9 < 0$, l'intervallo nuovo è $[4/3, 2]$.
2. La corda sta sopra il grafico convesso, quindi il suo zero si trova a sinistra della radice, dove $f < 0$. L'estremo sinistro si sposta e quello destro resta fisso.
3. Il test sull'intervallo: la radice appartiene all'intervallo, quindi la sua lunghezza limita l'errore.
:::

::: answer chk:nle-fixed-point
1. $g'(x) = -2/x^2$, quindi $g'(\sqrt{2}) = -1$. Da $x_0 = 1$ i punti sono $1, 2, 1, 2, \dots$, un ciclo.
2. $\Delta x_0 = -1/2$ e $\Delta^2 x_0 = 1/4$, quindi $\hat{x}_0 = 1 - (1/4)/(1/4) = 0$, il limite.
3. Sostituisce $f'$ con un rapporto incrementale attraverso punti la cui distanza da $p$ diminuisce con l'errore, quindi il rapporto diventa esatto abbastanza in fretta. L'@exr:nle-aitken-secant mostra il legame con il metodo delle secanti.
:::

::: answer chk:nle-newton
1. $x_1 = 2 - 2/4 = 1.5$ e $x_2 = 1.5 - 0.25/3 = 17/12 \approx 1.41667$.
2. $1 - a x_n (2 - a x_n) = 1 - 2 a x_n + a^2 x_n^2 = (1 - a x_n)^2$.
3. Il tasso $1/2$. Il passo $x - 2 f(x)/f'(x)$ ripristina l'ordine 2.
:::

::: answer chk:nle-secant
1. $f(1) = -1$ e $f(2) = 2$, quindi $x_2 = 2 - 2 \cdot 1/3 = 4/3$.
2. $F_{11} = 144$. Dopo undici passi il limite è $\delta^{144}$, per esempio $2^{-144}$ per $\delta = 1/2$.
3. Con $\theta = 1 > 0.44$ il metodo delle secanti.
:::

::: answer chk:nle-brent
1. Con $(a, f_a) = (0, -1)$, $(b, f_b) = (1, 1)$ e $(c, f_c) = (2, 5)$, l'@eq:nle-iqi dà $0 + 5/8 - 1/12 = 13/24 \approx 0.542$.
2. $a$ e $b$ possono trovarsi dalla stessa parte della radice. Il punto $c$ mantiene un cambio di segno, quindi un passo di bisezione è sempre possibile.
3. Quando $a = c$, quindi si conoscono solo due punti distinti: all'inizio e dopo un passo di bisezione.
:::

::: answer chk:nle-polynomials
1. $q = 1, 1, -1, -6$ e $d = 0, 1, 2, 1$, quindi $p(1) = -6$ e $p'(1) = 1$.
2. In avanti: $b_2 = 1$, $b_1 = -6 + 1 = -5$, $b_0 = 11 - 5 = 6$. All'indietro: $b_0 = 6$, $b_1 = (6 - 11)/1 = -5$, $b_2 = (-5 + 6)/1 = 1$. Entrambe danno $x^2 - 5x + 6$.
3. La matrice ha righe $(0, -2)$ e $(1, 3)$. Il suo polinomio caratteristico è $\lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$.
:::

::: answer chk:nle-systems
1. $J_{\mathbf{f}}$ ha righe $(y, x)$ e $(1, -1)$. In $(2, 1)$, $\mathbf{f} = (1, 1)$, e $s_1 + 2 s_2 = -1$, $s_1 - s_2 = -1$ danno $\mathbf{s} = (-1, 0)$. Il passo porta sulla radice $(1, 1)$.
2. Il raggio mantiene $J_{\mathbf{f}}$ invertibile su tutta la palla con $\lVert J_{\mathbf{f}}^{-1} \rVert \le 2\beta$ e fa sì che l'errore si riduca al primo passo.
3. Risparmia le jacobiane e le fattorizzazioni dopo il primo, ma perde la convergenza quadratica: è lineare.
:::

## Esercizi

::: solution exr:nle-by-hand
1. I punti medi sono $1.5$, $1.25$ e $1.375$, con errori $0.175$, $-0.075$ e $0.050$.
2. Entrambi danno $1.16667$ e $1.25311$, poiché il metodo delle secanti usa gli stessi due punti dell'intervallo per due passi. Poi la regula falsi dà $1.29344$, con errore $-0.031$, e il metodo delle secanti $1.33721$, con $0.012$.
3. $1.347826$, $1.325200$ e $1.3247182$, con errori $2.3 \cdot 10^{-2}$, $4.8 \cdot 10^{-4}$ e $2.2 \cdot 10^{-7}$.
:::

::: solution exr:nle-half-plus
Il punto fisso è $p = \sqrt{2}$. $g'(x) = 1/2 - 1/x^2$ si annulla lì e $g''(x) = 2/x^3$ no, quindi per il @thm:nle-fixed-point-order l'ordine è 2 con costante $g''(p)/2 = 1/(2\sqrt{2}) \approx 0.354$. È il metodo di Newton per $x^2 - 2$.
:::

::: solution exr:nle-reciprocal
1. $f'(x) = -1/x^2$, quindi $x - f/f' = x + x^2 (1/x - a) = x(2 - ax)$.
2. $r_n = r_0^{2^n}$ tende a 0 se e solo se $\lvert r_0 \rvert < 1$, cioè $0 < x_0 < 2/a$.
3. $r_0 = 0.1$, e $x_1 = 0.33$, $x_2 = 0.3333$, $x_3 = 0.33333333$, con $r_3 = 10^{-8}$.
:::

::: solution exr:nle-stopping
Il test sul residuo accetta ogni $x$ con $\lvert x - 1 \rvert < 10^{-1.2} \approx 0.063$. Il metodo di Newton è lineare con tasso $9/10$ per la @prop:nle-multiple-root, quindi l'errore è circa 9 volte il passo. Il test sull'intervallo non può partire, poiché $f \ge 0$ non ha cambio di segno.
:::

::: solution exr:nle-falsi-sqrt2
1. Da $[1, 2]$ la corda dà $4/3$ con $f = -2/9$, poi $2 - 2 (2/3)/(20/9) = 7/5$ con $f = -1/25$, poi $2 - 2 (3/5)/(51/25) = 24/17$.
2. $f'(p)(2 - p)/f(2) = 2\sqrt{2}(2 - \sqrt{2})/2 = 2\sqrt{2} - 2$, quindi il tasso è $3 - 2\sqrt{2}$. Gli errori $-0.0809$, $-0.0142$, $-0.00245$ hanno rapporti $0.176$ e $0.172$.
:::

::: solution exr:nle-aitken-secant
1. $f(x_n) = \Delta x_n$ e $f(x_{n + 1}) = \Delta x_{n + 1}$, quindi il passo della secante è $x_{n + 1} - \Delta x_{n + 1} \Delta x_n / \Delta^2 x_n$. La sua differenza da $\hat{x}_n$ è $\Delta x_n - \Delta x_n (\Delta x_{n + 1} - \Delta x_n)/\Delta^2 x_n = 0$.
2. $\Delta x_n = -1/((n + 1)(n + 2))$ e $\Delta^2 x_n = 2/((n + 1)(n + 2)(n + 3))$ danno $\hat{x}_n = 1/(2(n + 2))$. I rapporti $e_{n + 1}/e_n$ tendono a $C = 1$, che la proposizione esclude.
:::

::: solution exr:nle-triple
1. $f/f' = (x - 1)/3$, quindi $x - f/f' - 1 = \frac{2}{3}(x - 1)$, e $x - 3f/f' = 1$.
2. $(m - 1)/m = 0.75$ dà $m = 4$.
:::

::: solution exr:nle-cos-forms
$\lvert g_1'(p) \rvert = \sin p = 0.674$. Poiché $\sqrt{1 - p^2} = \sin p$, $\lvert g_2'(p) \rvert = 1/\sin p = 1.485 > 1$, quindi $g_2$ si allontana da $p$. $\lvert g_3'(p) \rvert = (1 - \sin p)/2 = 0.163$. Le forme $g_1$ e $g_3$ convergono, e $g_3$ è la più veloce.
:::

::: solution exr:nle-system-circle
In $(2, 0)$, $\mathbf{f} = (2, 2)$ e $J_{\mathbf{f}}$ ha righe $(4, 0)$ e $(1, -1)$, quindi $\mathbf{x}_1 = (1.5, 1.5)$. Sulla diagonale il metodo è il metodo di Newton per $2t^2 - 2$: $\mathbf{x}_2 = (13/12, 13/12)$ e $\mathbf{x}_3 = (1.003205, 1.003205)$. Gli errori $0.5$, $0.0833$, $0.0032$, $5.1 \cdot 10^{-6}$ hanno rapporti $e_{n + 1}/e_n^2$ pari a $0.33$, $0.46$, $0.50$.
:::

::: solution exr:nle-cost-digits
Il metodo di Newton raddoppia le cifre: $1, 2, 4, 8, 16$ in 4 passi, al costo $4(1 + \theta)$, cioè $5$ o $8$. Il metodo delle secanti somma le cifre degli ultimi due passi: $1, 1, 2, 3, 5, 8, 13, 21$ in 6 passi, al costo 6. Il metodo di Newton vince per $\theta = 0.25$ e perde per $\theta = 1$, come dice l'@eq:nle-cost.
:::

::: hint exr:nle-secant-full
Poni $\rho_n = \lvert e_{n + 1} \rvert / \lvert e_n \rvert^\phi$ e $c_n = e_{n + 1}/(e_n e_{n - 1}) \to C$. Usa $\phi^2 = \phi + 1$ per mostrare che $\rho_n = \lvert c_n \rvert \rho_{n - 1}^{-1/\phi}$. Allora $\log \rho_n$ soddisfa una ricorrenza lineare con fattore $-1/\phi$ e tende a $\log \lvert C \rvert / (1 + 1/\phi) = \log \lvert C \rvert / \phi$.
:::

::: hint exr:nle-halley
Dimostra che il passo di Halley è il passo di Newton per $h = f/\sqrt{\lvert f' \rvert}$, e che $h''(p) = 0$. La parte 1 del @thm:nle-newton-local applicata a $h$ dà allora $e_{n + 1} = O(e_n^3)$.
:::

::: hint exr:nle-convex-everywhere
La tangente sta sotto il grafico, quindi $f(x_1) \ge 0$ e $x_1 \ge p$ per ogni $x_0$. Da lì in poi vale la @prop:nle-newton-convex. Per $f(x) = e^x - 2$ e $x_0 = -5$ ottieni $x_1 = 2e^5 - 6 \approx 290.8$.
:::

::: hint exr:nle-double-condition
Il teorema di Taylor dà $p(x) - \varepsilon = \tfrac12 p''(r) (x - r)^2 + O(\lvert x - r \rvert^3) - \varepsilon$. Un errore relativo $u$ nei coefficienti agisce come $\varepsilon \approx u \sum \lvert a_i r^i \rvert$, quindi l'errore sulla radice è dell'ordine di $\sqrt{u}$, circa $10^{-8}$.
:::

::: hint exr:nle-basins-four
Per $z = t(1 + i)$ il passo di Newton dà $(1 + i)(12 t^4 - 1)/(16 t^3)$, di nuovo sulla diagonale, mentre nessuna quarta radice di 1 vi appartiene.
:::
