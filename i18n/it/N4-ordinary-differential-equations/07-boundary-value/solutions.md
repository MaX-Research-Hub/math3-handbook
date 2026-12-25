---
title: Soluzioni
source: content/N4-ordinary-differential-equations/07-boundary-value/solutions.md
source_hash: "cb3b744f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bvp-problems
1. Le soluzioni di $y'' = 0$ sono $y = c_1 t + c_2$. La condizione $y(0) = 1$ dà $c_2 = 1$, e $y'(1) = c_1 = 2$. Quindi $y = 2t + 1$.
2. La condizione $y(0) = 0$ lascia $y = c \sin 2t$, e $y(b) = c \sin 2b = 1$ ha esattamente una soluzione $c$ quando $\sin 2b \ne 0$, cioè quando $b$ non è un multiplo di $\frac{\pi}{2}$. Per quei multipli non esiste soluzione.
3. Non sono separate, poiché ciascuna coinvolge entrambi gli estremi: $B_1 y = y(0) - y(1)$ e $B_2 y = y'(0) + y'(1)$.
:::

::: answer chk:bvp-alternative
1. Il problema omogeneo ha come soluzioni $c \sin \omega t$ con $\sin \omega \pi = 0$, quindi il secondo caso vale esattamente quando $\omega$ è un numero intero positivo.
2. Per la @prop:bvp-solvability con $z = \sin t$, una soluzione esiste solo se $\int_0^\pi t \sin t \, dt = 0$. Questo integrale vale $\big[ -t \cos t + \sin t \big]_0^\pi = \pi$, quindi non esiste alcuna soluzione.
3. Le soluzioni di $y'' = 0$ sono $c_1 t + c_2$, e $y' = c_1 = 0$ a entrambi gli estremi, quindi sono le costanti. Se $y$ risolve $y'' = g$ con queste condizioni, allora $\int_0^1 g \, dt = y'(1) - y'(0) = 0$.
:::

::: answer chk:bvp-green
1. Per $g(s) = s$,
$$ y(t) = (1 - t) \int_0^t s^2 \, ds + t \int_t^1 (1 - s) s \, ds = \frac{(1 - t) t^3}{3} + t \Big( \frac16 - \frac{t^2}{2} + \frac{t^3}{3} \Big) = \frac{t - t^3}{6} , $$
e $y(\frac12) = \frac{1}{16}$.
2. Dalla formula dell'@ex:bvp-green-tent con $a = 0$, $b = 2$: $G_0(t, s) = \frac12 t (2 - s)$ per $t \le s$ e $\frac12 s (2 - t)$ per $s \le t$. La pendenza in $t$ è $\frac12 (2 - s)$ a sinistra di $s$ e $-\frac{s}{2}$ a destra, e la differenza è $-1$.
3. Non in generale. Per la formula di Abel il wronskiano di $y'' + t y' = 0$ è $W(s) = W(0) e^{-s^2/2}$, e $G(t, s) = u(\min) v(\max) / W(s)$ cambia quando si scambiano $t$ e $s$, poiché $W(s) \ne W(t)$ per $s \ne t$ in $[0, 1]$. Moltiplicando per $P = e^{t^2/2}$ si ottiene la forma autoaggiunta $(e^{t^2/2} y')' = e^{t^2/2} g$, e il nucleo della @prop:bvp-green-symmetric per essa è simmetrico.
:::

::: answer chk:bvp-maximum
1. $y = t^2$ ha $y'' = 2 \ge 0$ e il suo minimo in $0$. Il teorema riguarda i massimi. Applicato a $-y$ richiederebbe $y'' \le 0$.
2. Qui $q = e^t \ge 0$ e $g = 1 \ge 0$, quindi $y \ge 0$ per la @prop:bvp-green-sign. La maggiorazione @eq:bvp-max-bound con $K = 1$ e $b - a = 1$ dà $y \le \frac18$.
3. Dà $\gamma + p > 0$, quindi $z'' + p z' = \gamma (\gamma + p) e^{\gamma(t - c)} > 0$, che è la disuguaglianza stretta di cui si ha bisogno nella contraddizione in $t_1$.
:::

::: answer chk:bvp-eigen
1. Per la @prop:bvp-dirichlet-eigen con $L = 2$: $\lambda_n = \frac{n^2 \pi^2}{4}$ per $n \ge 1$, con autofunzioni $\sin \frac{n\pi t}{2}$.
2. L'integrazione per parti della dimostrazione funziona, poiché $y y'$ si annulla a entrambi gli estremi, quindi $\lambda > 0$. Allora $y = \sin \mu t$ con $\lambda = \mu^2$, e $y'(1) = \mu \cos \mu = 0$ dà $\mu = (n - \frac12)\pi$. Quindi $\lambda_n = (n - \frac12)^2 \pi^2$ per $n \ge 1$, con autofunzioni $\sin (n - \frac12)\pi t$.
3. $b_1 = 2 \int_0^1 \sin \pi t \, dt = \frac{4}{\pi}$.
:::

::: answer chk:bvp-nonlinear
1. $f(t, y) = \frac12 \sin y + t$ ha $|f_y| \le \frac12$, quindi $L = \frac12$ e $\kappa = \frac{1}{2 \cdot 8} = \frac{1}{16} < 1$. Il @thm:bvp-nonlinear garantisce esattamente una soluzione per ogni valore agli estremi.
2. La derivata di $2 \arctan y$ è $\frac{2}{1 + y^2} \le 2$, quindi $L = 2$ e la condizione è $\frac{2 b^2}{8} < 1$, cioè $b < 2$. Poiché $2 \arctan y$ è crescente, la monotonia garantisce l'unicità su ogni intervallo, ma non l'esistenza.
3. Con $\ell = 0$ e $f(s, 1) = 1$, $T y_0(t) = -\int_0^1 G_0(t, s) \, ds = -\frac12 t (1 - t)$.
:::

::: answer chk:bvp-numerics
1. $y(t; m) = m \sinh t$, quindi $F(m) = m \sinh 1 - 1$. Con $F(0) = -1$ e $F(1) = \sinh 1 - 1$, il passo della secante dà $m_2 = 1 - \frac{\sinh 1 - 1}{\sinh 1} = \frac{1}{\sinh 1} = 0.85092$, la pendenza esatta.
2. Le equazioni sono $2 y_1 - y_2 = \frac{1}{16}$, $-y_1 + 2 y_2 - y_3 = \frac{1}{16}$ e $-y_2 + 2 y_3 = \frac{1}{16}$, con soluzione $y_1 = y_3 = \frac{3}{32}$, $y_2 = \frac18$. Questi sono i valori esatti di $\frac12 t(1 - t)$, poiché $y'''' = 0$.
3. È diviso per $100$.
:::

## Esercizi

::: solution exr:bvp-simple
1. $y = \frac12 t^2 + c_1 t + c_2$ con $c_2 = 0$ e $\frac12 + c_1 = 0$, quindi $y = \frac12 t (t - 1)$. Questa è $-1$ volte $\int_0^1 G_0(t, s) \, ds = \frac12 t(1 - t)$, come deve essere, poiché $-y = \frac12 t(1-t)$ risolve $-y'' = 1$.
2. $y(0) = 0$ dà $c_2 = 0$, e $y'(1) = 1 + c_1 = 0$ dà $y = \frac12 t^2 - t$.
3. $y'(0) = c_1 = 0$, e allora $y'(1) = 1 \ne 0$. Il problema omogeneo ha le soluzioni costanti, quindi il problema è nel secondo caso del @thm:bvp-alternative, e la condizione del @chk:bvp-alternative, $\int_0^1 1 \, dt = 0$, non è soddisfatta.
:::

::: solution exr:bvp-which
1. $y(0) = 0$ lascia $y = c \sin t$, e $y'(\pi) = -c = 1$. Esattamente una soluzione, $y = -\sin t$.
2. $y'(0) = 0$ lascia $y = c \cos t$, e $y'(\pi) = -c \sin \pi = 0 \ne 1$. Nessuna soluzione.
3. $y(0) = 1$ dà $y = \cos t + c \sin t$, e $y(\frac{\pi}{2}) = c = 0$. Esattamente una soluzione, $y = \cos t$.
4. $y(0) = 0$ lascia $y = c \sin 2t$, che si annulla in $\pi$ per ogni $c$. Infinite soluzioni.
:::

::: solution exr:bvp-neumann
1. Le soluzioni sono $y = c_1 \cosh \mu t + c_2 \sinh \mu t$. Allora $y'(0) = c_2 \mu = 0$ dà $c_2 = 0$, e $y'(\pi) = c_1 \mu \sinh \mu\pi = 0$ dà $c_1 = 0$, poiché $\sinh \mu \pi > 0$.
2. Per $\lambda = 0$ le soluzioni $c_1 t + c_2$ con $y' = 0$ agli estremi sono le costanti. Per $\lambda = \mu^2 > 0$, $y'(0) = 0$ lascia $y = c \cos \mu t$, e $y'(\pi) = -c \mu \sin \mu \pi = 0$ richiede $\mu = n$. Quindi gli autovalori sono $n^2$ per $n \ge 0$, con le autofunzioni $\cos nt$, come nella @prop:bvp-dirichlet-eigen con $L = \pi$.
:::

::: solution exr:bvp-cable
1. $y' = \sinh\big( k(t - t_0) \big)$ e $y'' = k \cosh\big( k(t - t_0) \big)$. Poiché $1 + \sinh^2 = \cosh^2$ e $\cosh > 0$, si ha $k \sqrt{1 + y'^2} = k \cosh\big( k(t - t_0) \big) = y''$.
2. Per simmetria $t_0 = 0$, e $\cosh 1 + c = 2$ dà $c = 2 - \cosh 1 = 0.45692$. Il punto più basso è $(0, 1 + c) = (0, 1.45692)$.
3. Le equazioni sono $\cosh(1 + t_0) + c = 0$ e $\cosh(1 - t_0) + c = 1$. La loro differenza è $\cosh(1 - t_0) - \cosh(1 + t_0) = -2 \sinh 1 \sinh t_0 = 1$, quindi $\sinh t_0 = -\frac{1}{2 \sinh 1}$ e $t_0 = -0.41357$. Allora $c = -\cosh(1 + t_0) = -1.17694$. Il punto più basso si trova in $t_0$, dal lato del palo più basso.
:::

::: solution exr:bvp-green-mixed
1. $y = c_1 t + c_2$ con $y(0) = c_2 = 0$ e $y'(1) = c_1 = 0$.
2. Per $L y = y''$ la costruzione dà $u = -t$ e $v = 1$; prendiamo $u = t$. Allora $W = u v' - u' v = -1$, e l'@eq:bvp-green-formula dà $-t$ per $t \le s$ e $-s$ per $s \le t$, cioè $-\min(t, s)$. La funzione di Green di $-y''$ è $\min(t, s)$.
3. $y(t) = \int_0^t s \, ds + \int_t^1 t \, ds = \frac{t^2}{2} + t(1 - t) = t - \frac{t^2}{2}$. Questo è $-1$ volte la risposta della seconda parte dell'@exr:bvp-simple, poiché lì l'equazione era $y'' = 1$.
:::

::: solution exr:bvp-green-helmholtz
1. Per $L y = y'' - y$ prendiamo $u = \sinh t$ con $u(0) = 0$ e $v = \sinh(1 - t)$ con $v(1) = 0$. Allora
$$ W = u v' - u' v = -\sinh t \cosh(1 - t) - \cosh t \sinh(1 - t) = -\sinh 1 . $$
L'@eq:bvp-green-formula dà $-\frac{\sinh t \sinh(1 - s)}{\sinh 1}$ per $t \le s$, e la funzione di Green di $-y'' + y$ è $-1$ volte questa, che è la formula data.
2. Per $0 \le t, s \le 1$ entrambi i fattori $\sinh \min(t, s)$ e $\sinh(1 - \max(t, s))$ sono almeno $0$, quindi $G \ge 0$. La formula non cambia quando si scambiano $t$ e $s$.
3. La costante $1$ è una soluzione particolare, e la soluzione è $1 + c_1 \cosh(t - \frac12) + c_2 \sinh(t - \frac12)$. La simmetria rispetto a $\frac12$ dà $c_2 = 0$, e $y(0) = 0$ dà $c_1 = -1/\cosh \frac12$. La stessa funzione si ottiene da $\int_0^1 G(t, s) \, ds$.
:::

::: solution exr:bvp-shooting-linear
1. La funzione $t$ risolve l'equazione, quindi $y(t; m) = t + (m - 1) \sin t$, che soddisfa $y(0) = 0$ e $y'(0) = m$. Allora $F(m) = 1 + (m - 1) \sin 1 - 2 = (m - 1) \sin 1 - 1$.
2. $F(m) = 0$ dà $m = 1 + \frac{1}{\sin 1} = 1 + 1.18840 = 2.18840$.
3. $F(0) = -\sin 1 - 1$ e $F(1) = -1$, quindi $m_2 = 1 - (-1) \frac{1 - 0}{-1 + \sin 1 + 1} = 1 + \frac{1}{\sin 1}$. L'equazione è lineare, quindi $F$ è affine per la @prop:bvp-shooting, e la secante è il grafico di $F$.
:::

::: solution exr:bvp-tridiagonal-small
1. Con $h^2 = \frac{1}{16}$ e $g(t_i) = \frac{i}{4}$ le equazioni sono
$$ 2 y_1 - y_2 = \tfrac{1}{64} , \qquad -y_1 + 2 y_2 - y_3 = \tfrac{2}{64} , \qquad -y_2 + 2 y_3 = \tfrac{3}{64} . $$
L'eliminazione dà $m_1 = 2$, $x_1 = \frac{1}{128}$; $c_1 = -\frac12$, $m_2 = \frac32$, $x_2 = \frac{5}{192}$; $c_2 = -\frac23$, $m_3 = \frac43$, $x_3 = \frac{7}{128}$. La sostituzione all'indietro dà $y_3 = \frac{7}{128}$, $y_2 = \frac{5}{192} + \frac23 \cdot \frac{7}{128} = \frac{1}{16}$ e $y_1 = \frac{1}{128} + \frac12 \cdot \frac{1}{16} = \frac{5}{128}$.
2. La soluzione esatta è $y = \frac16 (t - t^3)$, dal @chk:bvp-green, con $y(\frac14) = \frac{5}{128}$, $y(\frac12) = \frac{8}{128}$ e $y(\frac34) = \frac{7}{128}$. La dimostrazione del @thm:bvp-finite-difference maggiora l'errore con $M_4 = \max |y''''|$ e qui $y'''' = 0$. Il rapporto incrementale dell'@eq:bvp-central-difference è esatto per i polinomi di terzo grado, quindi i valori esatti risolvono il sistema.
:::

::: solution exr:bvp-solvability
1. $\int_0^\pi \sin 2t \sin t \, dt = \int_0^\pi 2 \sin^2 t \cos t \, dt = \big[ \frac23 \sin^3 t \big]_0^\pi = 0$. La funzione $-\frac13 \sin 2t$ soddisfa $y'' + y = \frac43 \sin 2t - \frac13 \sin 2t = \sin 2t$ e si annulla in $0$ e $\pi$, e le soluzioni sono questa funzione più i multipli di $\sin t$.
2. $\int_0^\pi \sin^2 t \, dt = \frac{\pi}{2} \ne 0$.
3. $\int_0^\pi (t - \frac{\pi}{2}) \sin t \, dt = \pi - \frac{\pi}{2} \cdot 2 = 0$, quindi esiste una soluzione. La funzione $t - \frac{\pi}{2} + A \cos t$ risolve l'equazione, e $y(0) = 0$ dà $A = \frac{\pi}{2}$; allora $y(\pi) = \frac{\pi}{2} - \frac{\pi}{2} = 0$. Le soluzioni sono $t - \frac{\pi}{2} + \frac{\pi}{2} \cos t + c \sin t$.
:::

::: solution exr:bvp-compute
1. Con $4000$ passi di Runge-Kutta, $F$ cambia segno tra $-36$ e $-35$ e tra $-9$ e $-8$, e il metodo della secante dà le pendenze $-8.0000000$ e $-35.858549$. La prima coincide con $y'(0) = -8$ della soluzione esatta.
2. Con $M_4 = \max |y''''| = 1$ la maggiorazione è $\frac{h^2}{96}$. Gli errori maggiori sono $8.53 \cdot 10^{-5}$, $2.13 \cdot 10^{-5}$, $5.34 \cdot 10^{-6}$ e $1.33 \cdot 10^{-6}$ per $n = 10, 20, 40, 80$, inferiori alle maggiorazioni $1.04 \cdot 10^{-4}$, $2.60 \cdot 10^{-5}$, $6.51 \cdot 10^{-6}$ e $1.63 \cdot 10^{-6}$, con rapporto $4.0$ tra valori consecutivi.
3. Il metodo di tiro con $100$ passi di Runge-Kutta dà $y(\frac12) = 0.1131811$, vicino al valore esatto $1 - 1/\cosh\frac12 = 0.11318112$, con un errore di circa $2 \cdot 10^{-11}$ dovuto al quarto ordine del metodo. Le differenze finite con $n = 80$ hanno un errore di circa $10^{-6}$ in questo punto. Per questo problema il tiro è più accurato a parità di lavoro, mentre le differenze finite si estendono a problemi in cui il tiro è instabile, come nel @pit:bvp-shooting-unstable.
:::

::: solution exr:bvp-lean
I due integrali valgono ciascuno $\frac{1}{16}$. Per il primo, `intervalIntegral.integral_div` estrae il fattore $\frac12$ e `integral_id` dà $\int_0^{1/2} s \, ds = \frac18$. Per il secondo, `intervalIntegral.integral_sub` spezza $1 - s$, il che richiede che entrambe le funzioni siano integrabili, per continuità, e `intervalIntegral.integral_const` gestisce la costante. Poi `norm_num` svolge l'aritmetica. Il file è stato verificato rispetto a Mathlib.

```lean
theorem bvp_tent :
    (∫ s in (0:ℝ)..(1/2), s / 2) + (∫ s in (1/2:ℝ)..1, (1 - s) / 2) = 1 / 8 := by
  have h1 : ∫ s in (0:ℝ)..(1/2), s / 2 = 1 / 16 := by
    rw [intervalIntegral.integral_div, integral_id]
    norm_num
  have h2 : ∫ s in (1/2:ℝ)..1, (1 - s) / 2 = 1 / 16 := by
    rw [intervalIntegral.integral_div, intervalIntegral.integral_sub, integral_id,
      intervalIntegral.integral_const]
    · norm_num
    · exact continuous_const.intervalIntegrable _ _
    · exact continuous_id.intervalIntegrable _ _
  rw [h1, h2]
  norm_num
```
:::

::: solution exr:bvp-periodic
1. Tutte le soluzioni $c_1 \cos t + c_2 \sin t$ di $y'' + y = 0$ hanno periodo $2\pi$, quindi soddisfano entrambe le condizioni.
2. Se $y$ è una soluzione e $z$ è $\cos t$ oppure $\sin t$, allora $\int_0^{2\pi} g z \, dt = \big[ y' z - y z' \big]_0^{2\pi} = 0$, poiché $y$, $y'$, $z$ e $z'$ assumono gli stessi valori in $0$ e in $2\pi$. Viceversa, le soluzioni dell'equazione sono $y_p + c_1 \cos t + c_2 \sin t$. Il termine con $c_1$ e $c_2$ soddisfa le condizioni, quindi una soluzione esiste esattamente quando $y_p(2\pi) = y_p(0) = 0$ e $y_p'(2\pi) = y_p'(0) = 0$. Qui
$$ y_p(2\pi) = \int_0^{2\pi} \sin(2\pi - s) g(s) \, ds = -\int_0^{2\pi} g \sin s \, ds , \qquad y_p'(2\pi) = \int_0^{2\pi} g \cos s \, ds , $$
il che dà la condizione richiesta.
3. Entrambi gli integrali si annullano per $g = \cos 2t$, e $-\frac13 \cos 2t$ è una soluzione periodica. Le soluzioni sono $-\frac13 \cos 2t + c_1 \cos t + c_2 \sin t$.
:::

::: solution exr:bvp-maximum-q
1. $y'' + y = 0 \ge 0$, e $\sin t$ raggiunge il suo valore massimo $1$ in $\frac{\pi}{2} \in (0, \pi)$ senza essere costante.
2. Sia $C = \cos \frac{\omega\pi}{2} = \cos \frac{3\pi}{4} = -\frac{1}{\sqrt 2}$. Allora $-y'' = \frac{1}{C} \cos\big( \omega(t - \frac{\pi}{2}) \big)$ e $-\omega^2 y = -\frac{1}{C} \cos\big( \omega(t - \frac{\pi}{2}) \big) + 1$, con somma $1$. In $t = 0$ e in $t = \pi$ il coseno vale $\cos(\mp \frac{\omega\pi}{2}) = C$, quindi $y = 0$. Nel punto medio $y(\frac{\pi}{2}) = \frac49 (-\sqrt2 - 1) = -1.073 < 0$, benché $g = 1 \ge 0$.
3. Nella prima parte della dimostrazione, su $(\alpha, \beta)$ si ha $e'' \ge q e$, e con $q < 0$ e $e > 0$ il membro di destra è negativo. Quindi $e'' \ge 0$ non vale, e il @thm:bvp-maximum non può essere applicato.
:::

::: solution exr:bvp-monotone
1. Siano $y$ e $z$ soluzioni e sia $e = y - z$, quindi $e(a) = e(b) = 0$ e $e'' = f(t, y) - f(t, z)$. Dove $e > 0$ si ha $y > z$, dunque $e'' \ge 0$. Se $e$ assumesse un valore positivo, allora sul più grande intervallo $(\alpha, \beta)$ contenente quel punto in cui $e > 0$, la funzione $e$ sarebbe convessa con $e(\alpha) = e(\beta) = 0$, quindi lì $e \le 0$, una contraddizione. Allo stesso modo $e$ non assume valori negativi, dunque $y = z$.
2. Sia $y^3$ sia $2 \arctan y$ sono crescenti, quindi ogni problema ha al massimo una soluzione su ogni intervallo.
3. Qui $f = \frac32 y^2$ è decrescente per $y < 0$. La differenza $e$ delle due soluzioni è positiva su $(0, 1)$, poiché la seconda soluzione sta sotto la prima. Dove la seconda soluzione è negativa e $|z| > |y|$, si ottiene $y^2 < z^2$, quindi $e'' = \frac32 (y^2 - z^2) < 0$, e la convessità non vale.
:::

::: solution exr:bvp-green-trace
1. $\int_0^1 t (1 - t) \, dt = \frac12 - \frac13 = \frac16$.
2. Per l'@eq:bvp-sine-coefficient e per la simmetria di $G_0$, il coefficiente è $2 \int_0^1 G_0(t, s) \sin (n\pi s) \, ds = \frac{2 \sin n\pi t}{n^2 \pi^2}$, per l'@eq:bvp-green-eigen.
3. Ponendo $s = t$, la convergenza uniforme consente di integrare termine a termine, e $\int_0^1 2 \sin^2 n\pi t \, dt = 1$. Quindi $\frac16 = \sum_{n \ge 1} \frac{1}{n^2 \pi^2}$, da cui $\sum_n \frac{1}{n^2} = \frac{\pi^2}{6}$.
:::

::: solution exr:bvp-fourier-tent
1. Con $c = n\pi$, una integrazione per parti dà $\int_0^1 t(1 - t) \sin ct \, dt = \frac1c \int_0^1 (1 - 2t) \cos ct \, dt$, poiché il termine di bordo si annulla. Una seconda dà $\frac{1}{c^2} \big[ (1 - 2t) \sin ct \big]_0^1 + \frac{2}{c^2} \int_0^1 \sin ct \, dt = \frac{2 (1 - \cos c)}{c^3}$. Con $\cos n\pi = (-1)^n$, si ha $b_n = \frac{4 (1 - (-1)^n)}{n^3 \pi^3}$.
2. Per $t = \frac12$, $\sin \frac{n\pi}{2}$ vale $1, -1, 1, \dots$ per $n = 1, 3, 5, \dots$, quindi $\frac14 = \frac{8}{\pi^3} \big( 1 - \frac{1}{3^3} + \frac{1}{5^3} - \cdots \big)$.
3. La somma dei primi $10$ termini è $0.968885$, mentre $\frac{\pi^3}{32} = 0.968946$. L'errore è minore del primo termine omesso $\frac{1}{21^3} = 0.000108$, come per ogni serie a segni alterni con termini decrescenti.
:::

::: solution exr:bvp-green-paper
1. Nell'Articolo 5 Green considera la superficie conduttrice «in comunicazione con la terra», quindi il suo potenziale è $0$, e una carica unitaria in $p$. La carica induce una densità elettrica sulla superficie. $U$ è il potenziale totale, della carica puntuale e della carica indotta: si comporta come $\frac1r$ vicino a $p$ e si annulla sulla superficie. Dal suo teorema su due funzioni ottiene $V$ in $p$ come integrale sulla superficie di $\bar V$ moltiplicato per la densità indotta, con il segno della sua formula (6). La densità è un multiplo della derivata normale di $U$.
2. Sia $z = G_0(\cdot, s)$. Su $[0, s]$ e su $[s, 1]$ si ha $z'' = 0$, quindi l'integrale di $y'' z - y z'' = (y' z - y z')'$ sui due intervalli è
$$ -\int_0^1 g z \, dt = \big[ y' z - y z' \big]_0^{s^-} + \big[ y' z - y z' \big]_{s^+}^1 . $$
Con $z(0) = z(1) = 0$, $z$ continua in $s$ e il salto $z'(s^+) - z'(s^-) = -1$, il membro di destra è $-y(s) + \alpha z'(0) - \beta z'(1)$. Quindi $y(s) = \int_0^1 G_0(t, s) g(t) \, dt + \alpha z'(0) - \beta z'(1)$, con $z'(0) = 1 - s$ e $z'(1) = -s$.
3. $G_0(\cdot, s)$ svolge il ruolo di $U$: si annulla al bordo $\{0, 1\}$ e ha la singolarità del problema unidimensionale in $s$, un angolo con il salto $-1$ al posto di $\frac1r$. Le derivate $z'(0)$ e $-z'(1)$ sono le derivate lungo la normale interna nei due punti del bordo. I valori al bordo $\alpha$, $\beta$ vi entrano pesati da queste derivate, come $\bar V$ entra pesato dalla derivata normale di $U$.
:::

::: solution exr:bvp-bratu-paper
1. Sia $c = \cosh \frac{\theta}{4}$ e $x = (t - \frac12) \frac{\theta}{2}$. Allora $u = -2 \ln \cosh x + 2 \ln c$, $u' = -\theta \tanh x$ e $u'' = -\frac{\theta^2}{2} \cosh^{-2} x$. Inoltre $e^u = c^2 \cosh^{-2} x$, quindi $u'' + \lambda e^u = \cosh^{-2} x \big( \lambda c^2 - \frac{\theta^2}{2} \big)$, che è $0$ quando $\theta^2 = 2 \lambda c^2$. Per $t = 0$ e $t = 1$ si ha $\cosh x = c$, dunque $u = 0$.
2. La retta $\frac{\theta}{\sqrt{2\lambda}}$ passante per $0$ tocca la curva convessa $\cosh \frac{\theta}{4}$ quando coincidono i valori e le pendenze: $\frac{\theta}{\sqrt{2\lambda}} = \cosh \frac{\theta}{4}$ e $\frac{1}{\sqrt{2\lambda}} = \frac14 \sinh \frac{\theta}{4}$. Dividendo si ottiene $\frac{\theta}{4} \tanh \frac{\theta}{4} = 1$. Il metodo di Newton dà $x = 1.199679$, quindi $\theta_c = 4.798715$ e $\lambda_c = \frac{\theta_c^2}{2 \cosh^2 x} = 3.513831$.
3. $\sqrt{\lambda_c} = 1.874521$, che è il $1.8745$ di Bratu. Se $u$ risolve $u'' + \lambda e^u = 0$ su $[0, b]$, allora $w(\tau) = u(b\tau)$ soddisfa $w'' = b^2 u''$, quindi $w'' + \lambda b^2 e^w = 0$ su $[0, 1]$. Esistono soluzioni su $[0, b]$ per $\lambda b^2 \le \lambda_c$, cioè $\lambda \le \frac{1.8745^2}{b^2}$.
4. Con $400$ passi, il metodo di Newton converge da $y = 0$ alla soluzione inferiore con $u(\frac12) = 0.14054$, e da $4 \sin \pi t$ alla soluzione superiore con $u(\frac12) = 4.091$, in accordo con la tabella entro l'accuratezza della griglia.
:::
