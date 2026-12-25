---
title: Soluzioni
source: content/N4-ordinary-differential-equations/05-variable-coefficients/solutions.md
source_hash: "a7800224"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lvar-global
1. Nella forma $y'' + \frac1t y' + y = 0$ il coefficiente $\frac1t$ è continuo su $(-\infty, 0)$ e su $(0, \infty)$. Il teorema si applica su ciascuno di questi intervalli e su ogni intervallo contenuto in uno di essi.
2. La funzione $x^2$ non è della forma $a(t) x + b(t)$. La dimostrazione richiede la maggiorazione $\lVert A(t)\mathbf{x} + \mathbf{b}(t) \rVert \le \lVert A(t) \rVert \lVert \mathbf{x} \rVert + \lVert \mathbf{b}(t) \rVert$, che cresce al massimo linearmente in $\mathbf{x}$, mentre $x^2$ cresce più rapidamente. Infatti $x = 1/(1 - t)$ esplode in $t = 1$.
3. Qui $\lVert A(t) \rVert = |\sin t| \le 1$ e $\mathbf{b} = 0$, quindi $|x(t)| \le \exp \big| \int_0^t |\sin s| \, ds \big| \le e^{|t|}$. La soluzione esatta è $x = e^{1 - \cos t} \le e^2$, che è limitata.
:::

::: answer chk:lvar-solution-space
1. $A\mathbf{x}_1 = (e^t, 0) = \mathbf{x}_1'$ e $A\mathbf{x}_2 = (t e^t + e^t, e^t) = \mathbf{x}_2'$. Il determinante di $X(t) = \begin{bmatrix} e^t & t e^t \\ 0 & e^t \end{bmatrix}$ è $e^{2t} \ne 0$. Poiché $X(0) = I$, si ha $\Phi(t, 0) = X(t)$.
2. Sì per la prima coppia: $X(t) = \begin{bmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{bmatrix}$ è invertibile e risolve $X' = AX$ con $A = X' X^{-1} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$. No per la seconda coppia: i valori sono dipendenti in ogni $t$, ma le funzioni sono indipendenti, e per il @thm:lvar-dimension questo è impossibile per soluzioni di un unico sistema.
3. $\Phi(t, s) = \Phi(t, 0) \Phi(s, 0)^{-1}$, per il punto 1 della @prop:lvar-principal con $X = \Phi(\cdot, 0)$.
:::

::: answer chk:lvar-wronskian
1. La matrice $\begin{bmatrix} 1 & t & t^2 \\ 0 & 1 & 2t \\ 0 & 0 & 2 \end{bmatrix}$ è triangolare, quindi $W = 2$.
2. Per l'@eq:lvar-abel-two con $p = \frac1t$, $W(t) = 2 \exp\big( -\int_1^t \frac{dr}{r} \big) = \frac2t$.
3. No. $W(\sin t, t \sin t) = \sin t (\sin t + t \cos t) - \cos t \cdot t \sin t = \sin^2 t$. È $0$ in $t = 0$ ma non ovunque, il che per due soluzioni è escluso dalla @prop:lvar-wronskian-zero.
:::

::: answer chk:lvar-variation
1. Con $y_1 = 1$, $y_2 = t$ e $W = 1$ si ottiene $G(t, s) = t - s$ e $y = \int_0^t (t - s) g(s) \, ds$. Integrando due volte si ottiene $\int_0^t \int_0^r g(s) \, ds \, dr$, e scambiando l'ordine di integrazione questa diventa la stessa formula.
2. $W(y_1 + y_2, y_2) = W(y_1, y_2) + W(y_2, y_2) = W(y_1, y_2)$, e il numeratore è $(y_1 + y_2)(s) y_2(t) - (y_1 + y_2)(t) y_2(s) = y_1(s) y_2(t) - y_1(t) y_2(s)$.
3. Con $y_1 = \cosh t$, $y_2 = \sinh t$ e $W = 1$, $G(t, s) = \cosh s \sinh t - \cosh t \sinh s = \sinh(t - s)$, quindi $y(t) = \int_0^t \sinh(t - s) \, g(s) \, ds$.
:::

::: answer chk:lvar-second-order
1. L'@eq:lvar-indicial è $r^2 + 2r + 1 = 0$, con la radice doppia $-1$. Un sistema fondamentale è $\frac1t$, $\frac{\ln t}{t}$.
2. Qui $p = -2$, $w = e^{2t}$ e $y_1^2 = e^{2t}$, quindi $y_2 = e^t \int_0^t 1 \, ds = t e^t$.
3. Il polinomio indiciale deve essere $(r - 2)(r - 3) = r^2 - 5r + 6 = r(r - 1) + ar + b$. Quindi $a = -4$ e $b = 6$: solo $t^2 y'' - 4t y' + 6y = 0$.
:::

::: answer chk:lvar-floquet
1. Per $n = 1$, $M = \Phi(2\pi) = \exp \int_0^{2\pi} (1 + \cos t) \, dt = e^{2\pi} \approx 535.5$. Questo è l'unico moltiplicatore e l'esponente è $1$, a meno di multipli di $i$.
2. No: il moltiplicatore $3$ dà una soluzione con $\lVert \mathbf{x}(kT) \rVert = 3^k \lVert \mathbf{x}(0) \rVert$. Sì: la soluzione di Floquet della @prop:lvar-floquet-solution per il moltiplicatore $\frac12$ è $e^{\mu t}\mathbf{p}(t)$ con $\operatorname{Re} \mu = -\frac{\ln 2}{T} < 0$, quindi tende a $\mathbf{0}$.
3. Con il tempo iniziale $s$ la matrice di monodromia è $\Phi(s, 0) M \Phi(s, 0)^{-1}$ e matrici simili hanno la stessa traccia.
:::

::: answer chk:lvar-hill
1. Con $\omega = 2$ e $T = \pi$, $\Delta = 2\cos 2\pi = 2$. Qui $M = I$ e tutte le soluzioni $c_1 \cos 2t + c_2 \sin 2t$ hanno periodo $\pi$.
2. $\rho^2 - 3\rho + 1 = 0$ dà $\rho = \frac{3 \pm \sqrt5}{2}$, cioè $2.618$ e $0.382$. Le parti reali degli esponenti sono $\pm \frac1T \ln 2.618 = \pm \frac{0.962}{T}$.
3. Il loro prodotto è $\det M = 1$, per l'@eq:lvar-det-m con $\operatorname{tr} A = 0$.
:::

## Esercizi

::: solution exr:lvar-check-fundamental
$X' = \begin{bmatrix} 1 & 2t \\ 0 & 2 \end{bmatrix}$, e $AX = \begin{bmatrix} 1 & 2t \\ -\frac2t + \frac2t & -2 + 4 \end{bmatrix}$, la stessa matrice. Poiché $\det X = 2t^2 - t^2 = t^2 \ne 0$, $X$ è una matrice fondamentale. Con $X(1)^{-1} = \begin{bmatrix} 2 & -1 \\ -1 & 1 \end{bmatrix}$,
$$ \Phi(t, 1) = X(t) X(1)^{-1} = \begin{bmatrix} 2t - t^2 & t^2 - t \\ 2 - 2t & 2t - 1 \end{bmatrix} . $$
La formula di Abel dà $\det X(t) = \det X(1) \exp \int_1^t \frac2r \, dr = t^2$, d'accordo con il resto.
:::

::: solution exr:lvar-wronskian-exp
$W = e^t \cdot 2e^{2t} - e^t \cdot e^{2t} = e^{3t}$. Le radici caratteristiche devono essere $1$ e $2$, quindi l'equazione è $y'' - 3y' + 2y = 0$, con $p = -3$. Allora l'@eq:lvar-abel-two dà $W(t) = W(0) e^{3t} = e^{3t}$.
:::

::: solution exr:lvar-euler-cauchy-solve
L'@eq:lvar-indicial è $r^2 - 4r + 13 = 0$, con le radici $2 \pm 3i$. Per la @prop:lvar-euler-cauchy un sistema fondamentale è $t^2 \cos(3 \ln t)$, $t^2 \sin(3 \ln t)$. La condizione $y(1) = 0$ elimina la prima funzione, e la derivata di $t^2 \sin(3 \ln t)$ in $t = 1$ è $3$. Quindi $y = t^2 \sin(3 \ln t)$. I suoi zeri sono i punti $t = e^{-k\pi/3}$, $k = 0, 1, 2, \dots$, infiniti in $(0, 1]$, con limite $0$.
:::

::: solution exr:lvar-intervals
1. La forma standard ha $p = -\frac{2t}{1 - t^2}$ e $q = \frac{6}{1 - t^2}$, continue su $(-\infty, -1)$, $(-1, 1)$ e $(1, \infty)$. Per $y = 3t^2 - 1$ si ottiene $(1 - t^2) \cdot 6 - 2t \cdot 6t + 6(3t^2 - 1) = 0$. Quindi questa soluzione si estende oltre $\pm 1$, benché il teorema non lo dica.
2. $\tan t$ è continua sugli intervalli $(-\frac\pi2 + k\pi, \frac\pi2 + k\pi)$. Poiché $\int \tan t \, dt = -\ln |\cos t|$, le soluzioni sono $x = c / \cos t$. Per $c \ne 0$, $|x(t)| \to \infty$ per $t \to \frac\pi2$.
:::

::: solution exr:lvar-reduction
Nella forma $y'' - \frac{2}{t^2} y = 0$ si ha $p = 0$ e $w = 1$, quindi con $t_0 = 1$
$$ y_2 = t^2 \int_1^t s^{-4} \, ds = \frac13 \Big( t^2 - \frac1t \Big) . $$
Quindi $\frac1t$ è una seconda soluzione. L'@eq:lvar-indicial è $r^2 - r - 2 = 0$, con le radici $2$ e $-1$, d'accordo con il resto. Per l'equazione con termine noto, $g = t$ nella forma standard, $W(t^2, \frac1t) = -3$ e $G(t, s) = \frac13 \big( \frac{t^2}{s} - \frac{s^2}{t} \big)$. Allora
$$ y = \frac13 \int_1^t \Big( t^2 - \frac{s^3}{t} \Big) ds = \frac{t^3}{4} - \frac{t^2}{3} + \frac{1}{12 t} . $$
Si ha $y(1) = 0$ e $y'(1) = \frac34 - \frac23 - \frac1{12} = 0$.
:::

::: solution exr:lvar-sec
Con $y_1 = \cos t$, $y_2 = \sin t$ e $W = 1$, l'@eq:lvar-c-prime dà $c_1' = -\tan t$ e $c_2' = 1$, quindi $c_1 = \ln \cos t$ e $c_2 = t$ con $c_1(0) = c_2(0) = 0$. Allora
$$ y = \cos t \ln \cos t + t \sin t . $$
Per $t \to \frac\pi2$, $\cos t \ln \cos t \to 0$, quindi $y \to \frac\pi2$. Ma $y' = -\sin t \ln \cos t + t \cos t \to +\infty$. La soluzione non si estende oltre $\frac\pi2$, dove $g$ non è continua.
:::

::: solution exr:lvar-constant-multipliers
1. $\Phi(t) = e^{tA}$, quindi $M = e^{TA}$. Per la @prop:jor-power applicata alla forma di Jordan, i suoi autovalori sono $e^{T\lambda}$ per gli autovalori $\lambda$ di $A$, con le stesse molteplicità.
2. $\Phi(t) = \exp \int_0^t a$, quindi il moltiplicatore è $M = e^{T\bar a}$. Si può prendere $B = \bar a$ e $P(t) = \exp\big( \int_0^t a - t \bar a \big)$. Ha periodo $T$, poiché $\int_0^{t + T} a = \int_0^t a + T\bar a$.
:::

::: solution exr:lvar-step-hill
Su un tratto dove $Q = \omega^2$, la soluzione con valore $(y, y')$ all'inizio del tratto ha valore $R(y, y')$ alla sua fine, dove
$$ R = \begin{bmatrix} \cos\theta & \frac1\omega \sin\theta \\ -\omega \sin\theta & \cos\theta \end{bmatrix} $$
e $\theta$ è $\omega$ volte la lunghezza del tratto. Quindi $M = R_2 R_1$, e
$$ \operatorname{tr} M = \cos\theta_2 \cos\theta_1 - \frac{\omega_1}{\omega_2} \sin\theta_2 \sin\theta_1 - \frac{\omega_2}{\omega_1} \sin\theta_2 \sin\theta_1 + \cos\theta_2 \cos\theta_1 , $$
che è la formula. Ogni $R_j$ ha determinante $1$, quindi $\det M = 1$, e la dimostrazione del @thm:lvar-hill si applica. Per $\omega_1 = 1$, $\omega_2 = 3$ e $T = \pi$ si ha $\theta_1 = \frac\pi2$ e $\theta_2 = \frac{3\pi}2$, quindi $\Delta = -\frac{10}{3} \cdot 1 \cdot (-1) = \frac{10}3 > 2$. I moltiplicatori sono $3$ e $\frac13$, quindi esiste una soluzione con $|y(k\pi)| + |y'(k\pi)|$ che cresce come $3^k$.
:::

::: solution exr:lvar-scalar-multiple
1. $B(t) A(t) = \int_s^t A(r) A(t) \, dr = \int_s^t A(t) A(r) \, dr = A(t) B(t)$. Per la regola del prodotto, $\frac{d}{dt} B^k = \sum_{j=0}^{k-1} B^j A B^{k-1-j} = k A B^{k-1}$. La serie $\sum_k B^k/k!$ e la serie delle derivate $\sum_k A B^{k-1}/(k-1)!$ convergono uniformemente su intervalli compatti, quindi $\frac{d}{dt} e^{B} = A e^{B}$. Poiché $e^{B(s)} = I$, $e^{B(t)}$ è la matrice principale.
2. I valori $a(t) C$ commutano, quindi $\Phi(t, s) = \exp\big( (\int_s^t a) \, C \big)$.
:::

::: solution exr:lvar-adjoint
Da $X X^{-1} = I$ si ottiene $X' X^{-1} + X (X^{-1})' = 0$, quindi $(X^{-1})' = -X^{-1} X' X^{-1} = -X^{-1} A$. Allora $\partial_s \Phi(t, s) = X(t) (X^{-1})'(s) = -\Phi(t, s) A(s)$. Con $Z = X^{-1}$, $Z' = -ZA$, e la trasposta dà $(Z^{\mathsf T})' = -A^{\mathsf T} Z^{\mathsf T}$. La matrice $Z^{\mathsf T}$ è invertibile, quindi è una matrice fondamentale. Infine $(\mathbf{y}^{\mathsf T}\mathbf{x})' = -\mathbf{y}^{\mathsf T} A \mathbf{x} + \mathbf{y}^{\mathsf T} A \mathbf{x} = 0$.
:::

::: solution exr:lvar-mathieu-compute
Con $2000$ passi del metodo di Runge-Kutta su un periodo, il moltiplicatore maggiore è $|\rho| = \frac12 \big( |\Delta| + \sqrt{\Delta^2 - 4} \big)$:

| $q$ | $\Delta$ | $\frac1\pi \ln \lvert\rho\rvert$ | $q/2$ |
|---|---|---|---|
| $0.05$ | $-2.00617$ | $0.02499$ | $0.025$ |
| $0.1$ | $-2.02467$ | $0.04994$ | $0.05$ |
| $0.2$ | $-2.09858$ | $0.09954$ | $0.1$ |
| $0.3$ | $-2.22149$ | $0.14846$ | $0.15$ |
| $0.5$ | $-2.61242$ | $0.24315$ | $0.25$ |

Il tasso di crescita è vicino a $q/2$ per $q$ piccolo. I moltiplicatori sono negativi, quindi la soluzione crescente cambia segno in ogni periodo. Per $q = 0.1$, la bisezione su $\Delta(a) + 2$ dà $a = 0.89877$ e $a = 1.09873$. La lingua in $a = 1$ ha larghezza $0.19997$, vicina a $2q$.
:::

::: solution exr:lvar-lean
Il lemma `Matrix.det_fin_two_of` sviluppa il determinante in $e^t \cdot 2e^{2t} - e^{2t} e^t$, e `Real.exp_add` scrive $e^{3t}$ come $e^t e^{2t}$. Il file è stato verificato con Mathlib.

```lean
open Real

theorem lvar_wronskian_exp (t : ℝ) :
    !![exp t, exp (2 * t); exp t, 2 * exp (2 * t)].det = exp (3 * t) := by
  rw [Matrix.det_fin_two_of]
  have h : exp (3 * t) = exp t * exp (2 * t) := by
    rw [← Real.exp_add]
    ring_nf
  rw [h]
  ring
```
:::

::: solution exr:lvar-normal-form
Sia $w = \exp\big( -\frac12 \int p \big)$, quindi $w' = -\frac12 p w$ e $w'' = \big( \frac{p^2}{4} - \frac{p'}{2} \big) w$. Per $y = uw$,
$$ y'' + p y' + q y = w \Big( u'' - p u' + \Big( \frac{p^2}{4} - \frac{p'}{2} \Big) u + p u' - \frac{p^2}{2} u + q u \Big) = w \Big( u'' + \Big( q - \frac{p'}{2} - \frac{p^2}{4} \Big) u \Big) . $$
Poiché $w \ne 0$, $y$ risolve la prima equazione esattamente quando $u$ risolve la seconda. Per l'equazione di Bessel, $p = \frac1t$ e $q = 1 - \frac{\nu^2}{t^2}$, e $w = t^{-1/2}$. La nuova equazione è
$$ u'' + \Big( 1 + \frac{\frac14 - \nu^2}{t^2} \Big) u = 0 . $$
Per $\nu = \frac12$ diventa $u'' + u = 0$, quindi le soluzioni sono $y = t^{-1/2} (c_1 \cos t + c_2 \sin t)$.
:::

::: solution exr:lvar-abel-direct
1. $W' = y_1 y_2'' - y_1'' y_2 = y_1(-p y_2' - q y_2) - (-p y_1' - q y_1) y_2 = -p W$. Quindi $\big( W e^{\int_{t_0}^t p} \big)' = 0$, e $W = C \exp\big( -\int_{t_0}^t p \big)$.
2. Siano $\mathbf{r}_i = (y_1^{(i)}, \dots, y_n^{(i)})$ le righe della matrice del wronskiano, per $i = 0, \dots, n-1$. Il determinante è lineare in ogni riga, quindi $W'$ è la somma degli $n$ determinanti in cui una riga $\mathbf{r}_i$ è sostituita da $\mathbf{r}_i' = \mathbf{r}_{i+1}$. Per $i < n - 1$ questo determinante ha due righe uguali ed è $0$. Per $i = n - 1$ l'equazione dà $\mathbf{r}_n = -\sum_{k=0}^{n-1} p_k \mathbf{r}_k$. Per linearità nell'ultima riga, ogni termine con $k < n - 1$ ha di nuovo due righe uguali, e il termine con $k = n - 1$ è $-p_{n-1} W$.
:::

::: solution exr:lvar-lyapunov-change
1. Una soluzione è $\mathbf{x} = \Phi(t)\mathbf{c} = P(t) e^{tB} \mathbf{c}$, quindi $\mathbf{y} = P^{-1}\mathbf{x} = e^{tB}\mathbf{c}$, e $\mathbf{y}' = B\mathbf{y}$. Da $P = \Phi e^{-tB}$ si ottiene $P' = A\Phi e^{-tB} - \Phi e^{-tB} B = AP - PB$.
2. Le soluzioni sono $\mathbf{x} = Q(t) e^{tC} \mathbf{c}$, quindi $Q(t) e^{tC}$ è una matrice fondamentale, e $\Phi(t) = Q(t) e^{tC} Q(0)^{-1}$ per la @prop:lvar-principal. Con $Q(T) = Q(0)$ questo dà $M = \Phi(T) = Q(0) e^{TC} Q(0)^{-1}$.
:::

::: solution exr:lvar-multiplier-product
1. Il sistema per $(y, y')$ ha matrice $\begin{bmatrix} 0 & 1 \\ -q & -p \end{bmatrix}$ con traccia $-p$, quindi l'@eq:lvar-det-m dà $\det M = \exp\big( -\int_0^T p \big)$. Se $\int_0^T p < 0$, il prodotto dei due moltiplicatori è maggiore di $1$, quindi uno ha $|\rho| > 1$, e il punto 3 della @prop:lvar-multiplier-stability dà una soluzione non limitata.
2. Con $y = e^{-\gamma t} u$ si ha $y' = e^{-\gamma t}(u' - \gamma u)$ e $y'' = e^{-\gamma t}(u'' - 2\gamma u' + \gamma^2 u)$, quindi $y'' + 2\gamma y' = e^{-\gamma t}(u'' - \gamma^2 u)$. Quindi $y$ risolve l'equazione smorzata esattamente quando $u$ risolve l'equazione di Mathieu con $a - \gamma^2$. Una soluzione di Floquet $u$ con $u(t + \pi) = \rho u(t)$ dà $y(t + \pi) = e^{-\gamma\pi} \rho \, y(t)$, quindi i moltiplicatori sono $e^{-\gamma\pi}\rho$. Tutte le soluzioni tendono a $0$ quando per entrambi vale $|\rho| < e^{\gamma\pi}$. Per $\gamma > 0$, poiché $\rho_1 \rho_2 = 1$ e $|\Delta| = |\rho| + 1/|\rho|$ per $\rho$ reale, questo vale esattamente quando $|\Delta(a - \gamma^2, q)| < 2\cosh \gamma\pi$. Lo smorzamento rende le lingue di instabilità più strette e le solleva dall'asse $q = 0$.
:::

::: solution exr:lvar-floquet-paper
1. Siano $y_1, \dots, y_n$ un sistema fondamentale e $Y(t)$ la matrice del sistema associato con queste colonne. Allora $Y(t + T) = Y(t) M$ per una matrice invertibile $M$, come nell'@eq:lvar-shift. Se $M\mathbf{v} = \rho\mathbf{v}$, la soluzione $y = \sum_k v_k y_k$ soddisfa $y(t + T) = \rho\, y(t)$. Se le radici sono distinte, gli autovettori formano una base di $\mathbb{C}^n$, e le $n$ soluzioni corrispondenti formano un sistema fondamentale.
2. Prendiamo una catena di Jordan $M\mathbf{v}_1 = \rho \mathbf{v}_1$, $M\mathbf{v}_2 = \rho\mathbf{v}_2 + \mathbf{v}_1$, e siano $y_1$, $y_2$ le soluzioni corrispondenti. Allora $y_1(t + T) = \rho y_1(t)$ e $y_2(t + T) = \rho y_2(t) + y_1(t)$. Per la @prop:lvar-floquet-solution, $y_1 = e^{\mu t} p_1$ con $p_1$ di periodo $T$. Sia $p_2 = e^{-\mu t} y_2 - \frac{t}{\rho T} p_1$. Allora
$$ p_2(t + T) = \frac{1}{\rho} e^{-\mu t} \big( \rho y_2(t) + y_1(t) \big) - \frac{t + T}{\rho T} p_1(t) = e^{-\mu t} y_2(t) - \frac{t}{\rho T} p_1(t) = p_2(t) . $$
Quindi $y_2 = e^{\mu t}\big( p_2 + \frac{t}{\rho T} p_1 \big)$, una funzione periodica più $t$ per una funzione periodica, tutto moltiplicato per $e^{\mu t}$.
:::

::: solution exr:lvar-hill-paper
1. Termine per termine, $y'' = -\sum_j (c + 2j)^2 b_j e^{i(c + 2j)t}$, e in $Qy = \sum_{m, k} \theta_m b_k e^{i(c + 2m + 2k)t}$ i termini con $m + k = j$ danno il coefficiente $\sum_k \theta_{j-k} b_k$ di $e^{i(c + 2j)t}$. Confrontando i coefficienti in $y'' + Qy = 0$ si ottiene il sistema.
2. Poiché $-2q\cos 2t = -q e^{2it} - q e^{-2it}$, i coefficienti sono quelli enunciati. Per $c = 1$ le equazioni relative a $j = 0$ e $j = -1$, tenendo solo $b_{-1}$ e $b_0$, sono
$$ b_0 = a b_0 - q b_{-1} , \qquad b_{-1} = -q b_0 + a b_{-1} . $$
Hanno una soluzione non nulla esattamente quando $(a - 1)^2 - q^2 = 0$, cioè $a = 1 \pm q$. Per $q = 0.1$ questo dà $0.9$ e $1.1$, contro i valori calcolati $0.89877$ e $1.09873$; l'errore è vicino a $q^2/8$. Per $c = 1$ ogni termine $e^{i(1 + 2j)t}$ cambia segno con $t \mapsto t + \pi$, quindi $y(t + \pi) = -y(t)$. Allora $-1$ è un moltiplicatore e $\Delta = -2$, il che per il @thm:lvar-hill è il punto in cui cambia la stabilità.
:::
