---
title: Soluzioni
source: content/N4-ordinary-differential-equations/06-series-solutions/solutions.md
source_hash: "d951c671"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:frob-ordinary
1. Dividendo per $t(1 - t)$ i coefficienti sono $\frac{1 - 2t}{t(1 - t)}$ e $\frac{1}{t(1 - t)}$. Sono analitiche tranne in $0$ e $1$, che sono i punti singolari.
2. Qui $p = t$ e $q = 1$, quindi la somma nell'@eq:frob-recurrence ha solo i termini $k a_k$ e $a_k$, e $a_{k+2} = -\frac{a_k}{k + 2}$. Quindi $a_2 = -\frac{a_0}{2}$, $a_3 = -\frac{a_1}{3}$ e $a_4 = \frac{a_0}{8}$. Con $a_0 = 1$ e $a_1 = 0$ questi sono i coefficienti $1, -\frac12, \frac18$ di $e^{-t^2/2} = 1 - \frac{t^2}{2} + \frac{t^4}{8} - \cdots$, che è una soluzione.
3. Il coefficiente $\frac{1}{4 - t^2} = \frac14 \sum_m (t^2/4)^m$ ha raggio $2$, quindi le soluzioni convergono almeno per $|t| < 2$.
:::

::: answer chk:frob-legendre
1. Con $n = 3$, $a_3 = \frac{(1 - 3)(1 + 4)}{3 \cdot 2} a_1 = -\frac53$ e $a_5 = 0$. Quindi $y = t - \frac53 t^3$ con $y(1) = -\frac23$, e $P_3 = -\frac32 y = \frac12 (5t^3 - 3t)$.
2. $\int_{-1}^1 t \cdot \frac12 (5t^3 - 3t) \, dt = \frac12 \big( 5 \cdot \frac25 - 3 \cdot \frac23 \big) = 0$.
3. $P_2 = \frac32 t^2 - \frac12$ dà $t^2 = \frac13 P_0 + \frac23 P_2$.
:::

::: answer chk:frob-hermite-airy
1. Con $\mu = 4$, si ha $a_2 = \frac{2(0 - 4)}{2} a_0 = -4 a_0$ e $a_4 = \frac{2(2 - 4)}{12} a_2 = \frac43 a_0$, e $a_6 = 0$. Il polinomio è $a_0 (1 - 4t^2 + \frac43 t^4)$. Il coefficiente direttore $16$ richiede $a_0 = 12$, il che dà $H_4 = 16 t^4 - 48 t^2 + 12$.
2. $u' = -t u$ e $u'' = (t^2 - 1) u$, quindi $-u'' + t^2 u = u$. L'energia è $1$, il caso $n = 0$, $\mu = 0$.
3. Il primo zero di $\cos(\zeta - \frac{\pi}{4})$ è in $\zeta = \frac{3\pi}{4}$, cioè $\frac23 t^{3/2} = \frac{3\pi}{4}$ e $t = (\frac{9\pi}{8})^{2/3} = 2.3203$. Questo è lo $0.8$ per cento sotto $2.33811$.
:::

::: answer chk:frob-regular-singular
1. Per $t^3 y'' + y = 0$ l'unico punto singolare è $0$ e $t^2 q(t) = \frac1t$ non è analitica in esso, quindi $0$ è irregolare. Per la seconda equazione, $p = \frac{1}{t(1 - t)}$ e $q = -\frac{1}{t^2 (1 - t)}$, con i punti singolari $0$ e $1$. Entrambi sono regolari: $t p = \frac{1}{1 - t}$ e $t^2 q = -\frac{1}{1 - t}$ sono analitiche in $0$, e $(t - 1) p = -\frac1t$ e $(t - 1)^2 q = \frac{t - 1}{t^2}$ sono analitiche in $1$.
2. Qui $p_0 = 3$ e $q_0 = 1$, quindi $F(r) = r(r - 1) + 3r + 1 = (r + 1)^2$. L'esponente $-1$ è una radice doppia.
3. In un punto ordinario, @eq:frob-second-order moltiplicato per $t^2$ è $t^2 y'' + t \, (t p(t)) \, y' + t^2 q(t) \, y = 0$. I coefficienti $t p(t)$ e $t^2 q(t)$ si annullano in $0$, quindi $p_0 = q_0 = 0$ e $F(r) = r(r - 1)$, con le radici $0$ e $1$.
:::

::: answer chk:frob-method
1. Dividendo l'equazione per $2$ si ha $p = \frac12$ e $q = -\frac12 - \frac{t}{2}$. Quindi $F(r) = r^2 - \frac r2 - \frac12 = (r - 1)(r + \frac12)$, e l'@eq:frob-frobenius-recurrence è $a_k = \frac{a_{k-1}}{2F(r + k)}$ con $2F(r) = (r - 1)(2r + 1)$. Per $r = 1$, $2F(1 + k) = k(2k + 3)$, e $y_1 = t \big( 1 + \frac{t}{5} + \frac{t^2}{70} + \cdots \big)$. Per $r = -\frac12$, $2F(k - \frac12) = k(2k - 3)$, e $y_2 = t^{-1/2} \big( 1 - t - \frac{t^2}{2} - \cdots \big)$. La differenza $\frac32$ tra le radici non è un intero, quindi non c'è logaritmo.
2. $F(r) = r^2 - 1$, con radici $1$ e $-1$. Quindi $N = 2$, secondo caso.
3. La dimostrazione richiede $|F(r_2 + k)| \ge \delta k^2$ con $\delta > 0$ per ogni $k \ge 1$. Per $d = r_1 - r_2 = N$ il fattore $F(r_2 + k) = k(k - N)$ si annulla per $k = N$, quindi un tale $\delta$ non esiste, e in generale la ricorrenza non si può risolvere rispetto ad $a_N$.
:::

::: answer chk:frob-bessel
1. $J_2(x) = \frac{x^2}{8} - \frac{x^4}{96} + \frac{x^6}{3072} - \cdots$. Quindi $J_0 + J_2 = 1 - \frac{x^2}{4} + \frac{x^2}{8} + O(x^4) = 1 - \frac{x^2}{8} + O(x^4)$ e $\frac2x J_1 = 1 - \frac{x^2}{8} + O(x^4)$.
2. La prima relazione dell'@eq:frob-bessel-derivative con $\nu = 1$ è $(x J_1)' = x J_0$.
3. $J_{1/2}$ si annulla dove $\sin x = 0$, in $x = k\pi$, e $J_{-1/2}$ dove $\cos x = 0$, in $x = (k - \frac12)\pi$, per $k \ge 1$. Nell'ordine $\frac{\pi}{2} < \pi < \frac{3\pi}{2} < 2\pi < \cdots$ si alternano.
:::

::: answer chk:frob-bessel-zeros
1. Per $\nu = 1$ il coefficiente dell'@eq:frob-bessel-normal è $1 - \frac{3}{4x^2} < 1$, quindi per il ragionamento della @sec:frob-bessel-zeros zeri consecutivi distano almeno $\pi$. La tabella dà le distanze $3.18388$, $3.15788$ e $3.15022$, tutte maggiori di $\pi = 3.14159$.
2. $J_0(100) \approx \sqrt{\frac{2}{100\pi}} \cos(100 - \frac{\pi}{4}) = 0.0201$; il valore esatto è $0.0200$. L'approssimazione dà $j_{1,10} \approx 10.25 \pi = 32.201$; il valore esatto è $32.190$.
3. La frequenza è proporzionale a $j_{n,k}$. Il modo $(1, 1)$ ha frequenza $100 \cdot \frac{3.83171}{2.40483} = 159.3$ Hz, e il modo $(0, 2)$ ha $100 \cdot \frac{5.52008}{2.40483} = 229.5$ Hz.
:::

## Esercizi

::: solution exr:frob-airy-recurrence
1. La ricorrenza è $a_{k+3} = \frac{a_k}{(k + 2)(k + 3)}$ con $a_2 = 0$. Quindi i coefficienti con indice $2$ modulo $3$ sono $0$. Per $y_1$, $a_1 = 0$, e da $a_0 = 1$ ogni passo moltiplica per $\frac{1}{(3m - 1)(3m)}$ per $k = 3m - 3$. Per $y_2$, $a_0 = 0$, e da $a_1 = 1$ ogni passo moltiplica per $\frac{1}{(3m)(3m + 1)}$ per $k = 3m - 2$.
2. Il rapporto tra termini non nulli consecutivi è $\frac{|t|^3}{(3m - 1)(3m)}$ oppure $\frac{|t|^3}{(3m)(3m + 1)}$, che tende a $0$ per ogni $t$.
3. Le somme parziali sono $y_1 \approx 1 + \frac16 + \frac{1}{180} = 1.172222$ e $y_2 \approx 1 + \frac{1}{12} = 1.083333$. Con $c_1 = 0.355028$ e $c_2 = 0.258819$ la somma è $0.135784$, che supera di $4.9 \cdot 10^{-4}$ il valore $\mathrm{Ai}(1)$. I primi termini omessi sono $c_1/12960$ e $c_2/504$.
:::

::: solution exr:frob-rodrigues-small
1. $\frac{1}{8} \frac{d^2}{dt^2} (t^4 - 2t^2 + 1) = \frac18 (12 t^2 - 4) = \frac12 (3t^2 - 1)$. Inoltre $\frac{1}{48} \frac{d^3}{dt^3} (t^6 - 3t^4 + 3t^2 - 1) = \frac{1}{48} (120 t^3 - 72 t) = \frac12 (5t^3 - 3t)$.
2. La funzione $(t^2 - 1)^n$ è pari e la sua derivata $n$-esima ha la parità di $n$: se $g(-t) = g(t)$, allora $g^{(n)}(-t) = (-1)^n g^{(n)}(t)$. Il termine dominante $t^{2n}$ di $(t^2 - 1)^n$ ha derivata $n$-esima $\frac{(2n)!}{n!} t^n$, quindi il coefficiente dominante di $P_n$ è $\frac{(2n)!}{2^n n! \, n!}$.
:::

::: solution exr:frob-indicial-three
1. I punti singolari sono $0$ e $1$. In $0$, $t p = \frac{c - (a + b + 1) t}{1 - t}$ e $t^2 q = -\frac{ab \, t}{1 - t}$ sono analitiche, con $p_0 = c$ e $q_0 = 0$. Quindi $F(r) = r(r - 1 + c)$ e gli esponenti sono $0$ e $1 - c$. In $1$, $(t - 1) p = \frac{(a + b + 1) t - c}{t}$ e $(t - 1)^2 q = \frac{ab (t - 1)}{t}$ sono analitiche, con $p_0 = a + b + 1 - c$ e $q_0 = 0$. Quindi $F(r) = r(r + a + b - c)$ e gli esponenti sono $0$ e $c - a - b$.
2. L'unico punto singolare è $0$. Moltiplicando l'equazione per $t$ si ottiene $t^2 y'' + t (1 - t) y' + \lambda t \, y = 0$, con $p_0 = 1$ e $q_0 = 0$. Quindi $F(r) = r^2$ e $0$ è un esponente doppio.
:::

::: solution exr:frob-radius
1. In $0$: $\frac{t}{4 - t^2} = \frac{t}{4} \sum_m (t^2/4)^m$ ha raggio $2$. In $1$, con $s = t - 1$, $4 - t^2 = (1 - s)(3 + s)$, e con i fratti semplici $\frac{1}{4 - t^2} = \frac14 \big( \frac{1}{1 - s} + \frac{1}{3 + s} \big)$. Le serie dei due termini hanno raggi $1$ e $3$, quindi la minorazione è $1$.
2. $\frac{1}{1 + t^3} = \sum_m (-1)^m t^{3m}$ ha raggio $1$.
3. $e^{-t}$ ha raggio $\infty$, quindi le serie convergono per ogni $t$.
:::

::: solution exr:frob-bessel-half
1. Per $\nu = -\frac12$, $\Gamma(m + \frac12) = \frac{(2m)!}{4^m m!} \sqrt{\pi}$, con lo stesso prodotto della dimostrazione. Quindi $m! \, \Gamma(m + \frac12) = \frac{(2m)!}{4^m} \sqrt{\pi}$ e il termine $m$ dell'@eq:frob-bessel-series è
$$ \frac{(-1)^m \, 4^m}{(2m)! \sqrt{\pi}} \cdot \frac{x^{2m - 1/2}}{2^{2m - 1/2}} = \sqrt{\frac{2}{\pi x}} \cdot \frac{(-1)^m x^{2m}}{(2m)!} . $$
La somma è $\sqrt{2/(\pi x)} \cos x$.
2. Con $\nu = \frac12$ la prima relazione dell'@eq:frob-bessel-three-term è $J_{-1/2} + J_{3/2} = \frac1x J_{1/2}$, quindi $J_{3/2} = \frac1x J_{1/2} - J_{-1/2} = \sqrt{\frac{2}{\pi x}} \big( \frac{\sin x}{x} - \cos x \big)$.
3. Per $x > 0$, $J_{3/2}(x) = 0$ significa $\sin x = x \cos x$. In uno zero $\cos x \ne 0$, altrimenti sarebbe anche $\sin x = 0$. Quindi la condizione è $\tan x = x$.
:::

::: solution exr:frob-bessel-recurrence
1. $J_0' = -J_1$, e per l'@eq:frob-bessel-three-term con $\nu = 1$, si ha $J_1' = J_0 - \frac1x J_1$. Quindi $J_0'' = -J_0 + \frac1x J_1$. Inoltre $J_2 = \frac2x J_1 - J_0$ e $J_3 = \frac4x J_2 - J_1 = \big( \frac{8}{x^2} - 1 \big) J_1 - \frac4x J_0$.
2. Per l'@eq:frob-bessel-derivative, $x J_0 = (x J_1)'$ e $x^2 J_1 = (x^2 J_2)'$. L'integrazione per parti dà $\int x^2 \cdot x J_0 \, dx = x^3 J_1 - \int 2x \cdot x J_1 \, dx = x^3 J_1 - 2x^2 J_2 + C$.
:::

::: solution exr:frob-hermite-recurrence
Sia $E = e^{-t^2}$, così che $E^{(n)} = (-1)^n e^{-t^2} H_n$.

1. deriva: $E^{(n+1)} = (-1)^n e^{-t^2} (H_n' - 2t H_n)$, quindi $H_{n+1} = (-1)^{n+1} e^{t^2} E^{(n+1)} = 2t H_n - H_n'$. Poiché $H_0 = 1$, per induzione si dimostra che $H_n$ è un polinomio di grado $n$ con coefficiente direttore $2^n$: il termine $2t H_n$ alza il grado e raddoppia il coefficiente direttore, mentre $H_n'$ ha grado inferiore.
2. Per la regola di Leibniz, $E^{(n+1)} = \frac{d^n}{dt^n} (-2t E) = -2t E^{(n)} - 2n E^{(n-1)}$. Moltiplicato per $(-1)^{n+1} e^{t^2}$ si ottiene $H_{n+1} = 2t H_n - 2n H_{n-1}$. Confrontando con la parte 1 si ha $H_n' = 2n H_{n-1}$.
3. Deriva la parte 1: $H_{n+1}' = 2 H_n + 2t H_n' - H_n''$. Per la parte 2, $H_{n+1}' = 2(n + 1) H_n$. Quindi $H_n'' - 2t H_n' + 2n H_n = 0$. La soluzione polinomiale dell'@eq:frob-hermite con $\mu = n$ è unica a meno di un fattore, e i coefficienti direttori coincidono.
:::

::: solution exr:frob-irregular
1. $\ln y_1 = -\ln t - \frac1t$, quindi $y_1' = y_1 \frac{1 - t}{t^2}$ e $y_1'' = y_1 \frac{1 - 4t + 2t^2}{t^4}$. Allora
$$ t^2 y_1'' + (3t - 1) y_1' + y_1 = \frac{y_1}{t^2} \big( (1 - 4t + 2t^2) + (3t - 1)(1 - t) + t^2 \big) = 0 . $$
Con $s = 1/t$, $y_1/t^r = s^{r+1} e^{-s} \to 0$ quando $s \to \infty$, per ogni $r$.
2. Nella forma $y'' + p y' + q y = 0$, $p = \frac{3}{t} - \frac{1}{t^2}$. Quindi $w(t) = \exp\big( -\int_1^t p \big) = e \, t^{-3} e^{-1/t}$ e $w / y_1^2 = e \cdot \frac{e^{1/t}}{t}$. A meno del fattore costante,
$$ y_2(t) = \frac{e^{-1/t}}{t} \int_1^t \frac{e^{1/s}}{s} \, ds . $$
3. Per $0 < t < 1$ poni $X = 1/t$ e $u = 1/s$. Allora $\int_1^t \frac{e^{1/s}}{s} \, ds = -\int_1^X \frac{e^u}{u} \, du$ e $\frac{e^{-1/t}}{t} = X e^{-X}$, quindi
$$ y_2 = -\frac{\int_1^X e^u u^{-1} \, du}{e^X / X} . $$
Per $X \to \infty$ sia il numeratore sia il denominatore tendono a $\infty$. Il rapporto delle loro derivate è $\frac{e^X / X}{e^X (X - 1) / X^2} = \frac{X}{X - 1} \to 1$, quindi per la regola di l'Hôpital $y_2(t) \to -1$ quando $t \to 0^+$. La serie divergente $-\sum_k k! \, t^k$ della @sec:frob-regular-singular descrive questa soluzione vicino a $0$ come sviluppo asintotico, e N23 spiega come.
:::

::: solution exr:frob-legendre-second
Con $\lambda = 2$ la ricorrenza è $a_{k+2} = \frac{k(k + 1) - 2}{(k + 2)(k + 1)} a_k = \frac{k - 1}{k + 1} a_k$. Da $a_0 = 1$ si ottiene $a_2 = -1$, $a_4 = -\frac13$, $a_6 = -\frac15$, e in generale $a_{2m} = -\frac{1}{2m - 1}$ per $m \ge 1$, per induzione. Quindi per $|t| < 1$
$$ y = 1 - t \Big( t + \frac{t^3}{3} + \frac{t^5}{5} + \cdots \Big) = 1 - \frac{t}{2} \ln \frac{1 + t}{1 - t} , $$
con la serie dell'@ex:frob-legendre-zero. Questa è $-Q_1$. Tende a $-\infty$ a entrambi gli estremi, mentre $P_1 = t$ è limitata.
:::

::: solution exr:frob-analytic-direct
1. Se $A$ è costante, $A_0 = A$ e $A_m = 0$ per $m \ge 1$, quindi l'@eq:frob-system-recurrence diventa $(k + 1) \mathbf{x}_{k+1} = A \mathbf{x}_k$. Per induzione $\mathbf{x}_k = A^k \mathbf{x}_0 / k!$ e la serie è $e^{tA} \mathbf{x}_0$.
2. La condizione $\lVert A_m \rVert \le M r^{-m}$ è soddisfatta con $M = \lVert A \rVert$ per $m = 0$, e per $m \ge 1$ poiché $A_m = 0$, per ogni $r$. La dimostrazione dà $\lVert e^{tA} \mathbf{x}_0 \rVert \le \lVert \mathbf{x}_0 \rVert (1 - |t|/r)^{-\lVert A \rVert r}$ per $|t| < r$. Quando $r \to \infty$, $-r \ln(1 - |t|/r) \to |t|$, quindi la maggiorazione tende a $\lVert \mathbf{x}_0 \rVert e^{\lVert A \rVert |t|}$.
:::

::: solution exr:frob-j0-compute
1. Con $16$ cifre, $J_0(1) = 0.7651976865579666$, $J_0(5) = -0.1775967713143383$, $J_0(10) = -0.2459357644513483$ e $J_0(20) = 0.1670246643405832$. `BesselJ` coincide con questi valori a meno di $10^{-16}$ in tutti e quattro i punti. La serie in virgola mobile coincide a meno di $2 \cdot 10^{-16}$ per $x = 1$ e $x = 5$, ma il suo errore è $2.6 \cdot 10^{-14}$ per $x = 10$ e $2.6 \cdot 10^{-10}$ per $x = 20$, con una perdita di circa sette cifre. Il termine più grande per $x = 20$ è $7.6 \cdot 10^6$ e il suo errore di arrotondamento è circa $10^{-9}$.
2. Il metodo di bisezione su $[2, 3]$, $[5, 6]$ e $[8, 9]$ dà $j_{0,1} = 2.404825558$, $j_{0,2} = 5.520078110$ e $j_{0,3} = 8.653727913$, che coincidono con la tabella. L'approssimazione $(k - \frac14)\pi$ dà $2.356$, $5.498$ e $8.639$, con errori $0.049$, $0.022$ e $0.014$.
:::

::: solution exr:frob-lean
Il lemma `hasDerivAt_pow` insieme a `HasDerivAt.const_mul`, `HasDerivAt.sub_const` e `HasDerivAt.div_const` dà la derivata prima $3s$ in ogni punto, e `HasDerivAt.deriv` la trasforma in un enunciato su `deriv`. La derivata seconda $3$ segue per `simp`, e `ring` verifica l'identità $(1 - t^2) \cdot 3 - 2t \cdot 3t + 3(3t^2 - 1) = 0$. Il file è stato verificato con Mathlib.

```lean
open Real

theorem frob_legendre_p2 (t : ℝ) :
    (1 - t ^ 2) * deriv (deriv fun s : ℝ => (3 * s ^ 2 - 1) / 2) t
      - 2 * t * deriv (fun s : ℝ => (3 * s ^ 2 - 1) / 2) t
      + 6 * ((3 * t ^ 2 - 1) / 2) = 0 := by
  have h1 : deriv (fun s : ℝ => (3 * s ^ 2 - 1) / 2) = fun s => 3 * s := by
    funext s
    have h : HasDerivAt (fun s : ℝ => (3 * s ^ 2 - 1) / 2) (3 * s) s := by
      have h0 := (((hasDerivAt_pow 2 s).const_mul 3).sub_const 1).div_const 2
      convert h0 using 1
      ring
    exact h.deriv
  have h2 : deriv (fun s : ℝ => 3 * s) t = 3 := by
    simp
  rw [h1, h2]
  ring
```
:::

::: solution exr:frob-legendre-norm
1. $u = (t - 1)^n (t + 1)^n$ ha uno zero di ordine $n$ in $1$ e in $-1$. Per la regola di Leibniz ogni termine di $u^{(k)}$ con $k < n$ contiene un fattore $(t - 1)^{n - i}$ con $i \le k < n$, quindi $u^{(k)}(1) = 0$ e nello stesso modo $u^{(k)}(-1) = 0$.
2. Integriamo per parti, spostando una derivata dal primo fattore al secondo:
$$ \int_{-1}^1 u^{(n)} u^{(n)} \, dt = \Big[ u^{(n-1)} u^{(n)} \Big]_{-1}^1 - \int_{-1}^1 u^{(n-1)} u^{(n+1)} \, dt . $$
Il termine di bordo è $0$ per il punto 1. Dopo $n$ passi l'integrale diventa $(-1)^n \int_{-1}^1 u \, u^{(2n)} \, dt$. Il polinomio $u$ ha grado $2n$ e coefficiente direttore $1$, quindi $u^{(2n)} = (2n)!$. Poiché $(-1)^n u = (1 - t^2)^n$, il risultato è $(2n)! \, I_n$.
3. $I_n = \int (1 - t^2)(1 - t^2)^{n-1} \, dt = I_{n-1} - \int t \cdot t (1 - t^2)^{n-1} \, dt$. Nell'ultimo integrale, $t (1 - t^2)^{n-1}$ è la derivata di $-\frac{(1 - t^2)^n}{2n}$ e l'integrazione per parti dà $\frac{1}{2n} I_n$. Quindi $I_n (1 + \frac{1}{2n}) = I_{n-1}$, cioè $I_n = \frac{2n}{2n + 1} I_{n-1}$. Da $I_0 = 2$,
$$ I_n = 2 \cdot \frac{2n \cdot (2n - 2) \cdots 2}{(2n + 1)(2n - 1) \cdots 3} = \frac{2 \, (2^n n!)^2}{(2n + 1)!} . $$
Per la formula di Rodrigues $P_n = u^{(n)} / (2^n n!)$, quindi $\int_{-1}^1 P_n^2 \, dt = \frac{(2n)! \, I_n}{(2^n n!)^2} = \frac{2 \, (2n)!}{(2n + 1)!} = \frac{2}{2n + 1}$. Per $n = 0$ la formula vale direttamente.
:::

::: solution exr:frob-generating
1. Sia $G = \exp\big( \frac{x}{2} (z - \frac1z) \big)$. Allora $\partial G / \partial z = \frac{x}{2} (1 + z^{-2}) G$. Una serie di Laurent convergente per ogni $z \ne 0$ può essere derivata termine a termine, quindi
$$ \sum_n n J_n z^{n-1} = \frac{x}{2} \sum_n J_n (z^n + z^{n-2}) . $$
I coefficienti di $z^{n-1}$ danno $n J_n = \frac{x}{2} (J_{n-1} + J_{n+1})$.
2. Con $z = e^{i\theta}$, $z - 1/z = 2i \sin\theta$, quindi $e^{ix \sin\theta} = \sum_n J_n(x) e^{in\theta}$. Ciascun termine dell'@eq:frob-bessel-series ha valore assoluto al massimo $\frac{(x/2)^n}{n!} \frac{(x/2)^{2m}}{m!}$, il che dà la maggiorazione. Quindi $\sum_n |J_n(x)|$ converge e la serie converge uniformemente in $\theta$. Moltiplichiamo per $e^{-in\theta}$ e integriamo termine a termine su $[-\pi, \pi]$. Sopravvive solo il termine $n$:
$$ J_n(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i(x \sin\theta - n\theta)} \, d\theta = \frac{1}{\pi} \int_0^{\pi} \cos(n\theta - x \sin\theta) \, d\theta , $$
poiché la parte immaginaria è dispari in $\theta$ e la parte reale è pari.
3. L'integrando ha valore assoluto al massimo $1$, quindi $|J_n(x)| \le 1$ per $n \ge 0$, e $J_{-n} = \pm J_n$ copre i valori negativi di $n$.
:::

::: solution exr:frob-bessel-y0
1. Sia $L y = x^2 y'' + x y' + x^2 y$. Con $(J_0 \ln x)'' = J_0'' \ln x + \frac{2}{x} J_0' - \frac{1}{x^2} J_0$ si ottiene $L(J_0 \ln x) = \ln x \, L J_0 + 2x J_0' = 2x J_0'$. Inoltre $L x^k = k^2 x^k + x^{k+2}$. Quindi $L y_2 = 0$ significa
$$ \sum_{k \ge 1} (k^2 b_k + b_{k-2}) x^k = -2x J_0'(x) = \sum_{m \ge 1} \frac{(-1)^{m+1} \, 4m}{4^m (m!)^2} x^{2m} , $$
con $b_0 = b_{-1} = 0$. Il membro di destra contiene solo potenze pari. Per $k = 1$ si ottiene $b_1 = 0$, e allora tutti i $b_k$ dispari si annullano. Per $k = 2$, $4 b_2 = 1$; per $k = 4$, $16 b_4 + \frac14 = -\frac18$, quindi $b_4 = -\frac{3}{128}$. Per la formula generale, si procede per induzione su $m$: supponendo $b_{2m-2}$ come enunciato,
$$ (2m)^2 b_{2m} = \frac{(-1)^{m+1} 4m}{4^m (m!)^2} - b_{2m-2} = \frac{(-1)^{m+1}}{4^m (m!)^2} \big( 4m + 4m^2 H_{m-1} \big) = \frac{(-1)^{m+1} \, 4m^2 H_m}{4^m (m!)^2} , $$
poiché $4m + 4m^2 H_{m-1} = 4m^2 (H_{m-1} + \frac1m)$.
2. Per la parte 1, $\sum_{m \ge 1} \frac{(-1)^{m+1} H_m}{(m!)^2} (\frac{x}{2})^{2m} = y_2 - J_0 \ln x$. Quindi la parentesi quadra dell'@eq:frob-y0 è $(\ln x - \ln 2 + \gamma) J_0 + y_2 - J_0 \ln x = y_2 + (\gamma - \ln 2) J_0$.
:::

::: solution exr:frob-hermite-orthogonal
1. $(e^{-t^2} y')' = e^{-t^2} (y'' - 2t y')$, quindi l'equazione è $(e^{-t^2} H_n')' + 2n e^{-t^2} H_n = 0$. Come nella dimostrazione del @thm:frob-legendre-orthogonal,
$$ \big( e^{-t^2} (H_n' H_m - H_m' H_n) \big)' = 2(m - n) e^{-t^2} H_m H_n . $$
Integriamo su $[-T, T]$ e facciamo tendere $T \to \infty$. Il membro di sinistra dà $e^{-T^2}$ moltiplicato per un polinomio in $T$, che tende a $0$. Quindi $\int H_m H_n e^{-t^2} \, dt = 0$ per $m \ne n$.
2. $\int H_n^2 e^{-t^2} \, dt = (-1)^n \int H_n \, \frac{d^n}{dt^n} e^{-t^2} \, dt$. Integriamo per parti $n$ volte. I termini di bordo sono polinomi moltiplicati per $e^{-t^2}$ e si annullano a $\pm\infty$, e ogni passo cambia il segno. Il risultato è $\int H_n^{(n)} e^{-t^2} \, dt = 2^n n! \int e^{-t^2} \, dt = 2^n n! \sqrt{\pi}$, poiché $H_n^{(n)} = 2^n n!$ dal coefficiente direttore.
:::

::: solution exr:frob-frobenius-paper
1. Per l'equazione di Bessel di ordine $0$, $F(r) = r^2$ e la ricorrenza è $(r + k)^2 a_k = -a_{k-2}$ con $a_{-1} = 0$. Quindi $a_k = 0$ per $k$ dispari e $a_{2m}(r) = (-1)^m \prod_{j=1}^m (r + 2j)^{-2}$. La sua derivata logaritmica è $-\sum_{j=1}^m \frac{2}{r + 2j}$, che vale $-H_m$ in $r = 0$. Con $a_{2m}(0) = \frac{(-1)^m}{4^m (m!)^2}$,
$$ a_{2m}'(0) = \frac{(-1)^{m+1} H_m}{4^m (m!)^2} = b_{2m} . $$
Quindi $\partial Y / \partial r$ in $r = 0$ è la soluzione $y_2$ dell'@exr:frob-bessel-y0.
2. Qui $F(r) = r(r - 1)$ e $F(r + k) a_k = a_{k-1}$, quindi $a_k(r) = \prod_{j=1}^k \frac{1}{(r + j)(r + j - 1)}$. Come nella @sec:frob-method, $t^2 Y_{tt} - t Y = F(r) t^r$, e la moltiplicazione per $r$ dà $t^2 Z_{tt} - t Z = r^2 (r - 1) t^r$. Il fattore $r$ annulla il polo di $a_k$ in $r = 0$:
$$ Z(t, r) = r t^r + \sum_{k \ge 1} c_k(r) t^{r+k} , \qquad c_k(r) = \frac{1}{(r + 1)} \prod_{j=2}^k \frac{1}{(r + j)(r + j - 1)} . $$
In $r = 0$, $c_k(0) = \frac{1}{k! \, (k - 1)!}$, e $Z(t, 0) = \sum_{k \ge 1} \frac{t^k}{k! (k - 1)!} = y_1(t)$. La derivata di $r^2 (r - 1) t^r$ rispetto a $r$ si annulla in $r = 0$, quindi $\partial Z / \partial r$ in $r = 0$ è una soluzione:
$$ \frac{\partial Z}{\partial r}(t, 0) = 1 + y_1(t) \ln t + \sum_{k \ge 1} c_k'(0) t^k . $$
Da $c_1 = \frac{1}{r + 1}$ e $c_2 = \frac{1}{(r + 1)^2 (r + 2)}$ si ottiene $c_1'(0) = -1$ e $c_2'(0) = \frac12 \big( -2 - \frac12 \big) = -\frac54$. La soluzione ha la forma della @prop:frob-log-case con $b_0 = 1$ e $c = 1$, come nell'@ex:frob-log-needed.
:::

::: solution exr:frob-watson-paper
1. $\frac{dM}{dE} = 1 - e \cos E \ge 1 - e > 0$, quindi $M$ è una funzione crescente di $E$ che porta $\mathbb{R}$ su $\mathbb{R}$, e ha un'inversa crescente $E(M)$. Le identità valgono per $M(E)$: $M(E + 2\pi) = M(E) + 2\pi$, $M(-E) = -M(E)$, $M(0) = 0$ e $M(\pi) = \pi$. Quindi valgono anche per l'inversa.
2. I coefficienti sono $A_n = \frac{2}{\pi} \int_0^{\pi} (E - M) \sin(nM) \, dM$. Integriamo per parti con $-\frac{\cos(nM)}{n}$ come primitiva di $\sin(nM)$. Il termine di bordo si annulla, poiché $E - M = 0$ in $M = 0$ e in $M = \pi$. Quindi
$$ A_n = \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, \frac{d(E - M)}{dM} \, dM = \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, dE - \frac{2}{n\pi} \int_0^{\pi} \cos(nM) \, dM . $$
L'ultimo integrale è $0$. Nel primo prendiamo $E$ come variabile: $nM = nE - ne \sin E$, quindi per l'integrale di Bessel vale $\pi J_n(ne)$. Quindi $A_n = \frac{2}{n} J_n(ne)$. La funzione $E - M$ è continua e a tratti liscia, quindi la sua serie di Fourier converge ad essa.
3. Iterando $E = M + e \sin E$ a partire da $E = M$ si ottiene $E = 1.498701$. La somma dei primi $60$ termini della serie con `BesselJ` coincide con questo valore a meno di $10^{-14}$.
:::
