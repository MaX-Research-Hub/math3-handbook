---
title: Soluzioni
source: content/N6-measure/11-change-of-variables-rn/solutions.md
source_hash: "d63f4ca5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cvar-linear
1. $\det T = 3 \cdot 2 - 0 \cdot 1 = 6$, quindi l'area è $6\pi$.
2. $T(x, y) = (x + y)(1, 2)$, quindi l'immagine sta su una retta, che è un insieme di misura nulla. Qui $\det T = 0$.
3. $m(T(E)) = |{-1}| \, m(E) = m(E)$.
:::

::: answer chk:cvar-cubes
1. $D\varphi(x, y) = \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$, quindi $\det D\varphi(1, 0.5) = 5$, e il parallelogramma ha area $5 \cdot 0.16 = 0.8$.
2. No, poiché $|\psi(x) - \psi(0)| / |x| = |x|^{-1/2}$ non è limitato. Ma $\psi$ è di Lipschitz su ogni insieme $\{ |x| \ge \frac1k \}$, e questi insiemi ricoprono $\mathbb{R} \setminus \{0\}$. L'immagine $\psi(\{0\})$ è un punto, quindi anch'essa ha misura nulla. Quindi $\psi$ trasforma comunque insiemi di misura nulla in insiemi di misura nulla.
3. $\det D\varphi(x, y) = 4x^2 + 4y^2$, che vale $0$ solo in $(0, 0)$. Quindi $(0, 0)$ è l'unico punto critico, e $0 = \varphi(0, 0)$ è l'unico valore critico.
:::

::: answer chk:cvar-theorem
1. $\det D\varphi = 2^n$, quindi $\int f \, dm = 2^n \int f(2x) \, dx$, e $\int f(2x) \, dx = 2^{-n} \int f \, dm$.
2. Un insieme di misura nulla $E$ ha immagine di misura nulla $\varphi(E)$ per il @cor:cvar-c1-measurable.
3. No. È una biiezione di classe $C^1$, ma la sua inversa $y^{1/3}$ non ha derivata in $0$.
:::

::: answer chk:cvar-polar
1. $\int_0^R \int_0^{2\pi} d\theta \, r \, dr = \pi R^2$.
2. Per nessun $a$: vicino a $0$ serve $a < n$, e all'infinito $a > n$.
3. La riflessione $\xi_n \mapsto -\xi_n$ porta $A$ nella semisfera inferiore, e il cono sull'equatore sta in un iperpiano. Quindi $\sigma(A) = \frac{n \omega_n}{2}$.
:::

::: answer chk:cvar-gaussian
1. $\sigma(S^3) = 2\pi^2 / \Gamma(2) = 2\pi^2$.
2. $\pi^{3/2}$, per la @prop:cvar-gaussian.
3. $q_3(r)$ è una costante moltiplicata per $r^2 e^{-r^2/2}$, e la sua derivata è una costante moltiplicata per $(2r - r^3) e^{-r^2/2}$. Quindi $q_3$ è massima in $r = \sqrt2$.
:::

::: answer chk:cvar-link-p1
1. $\varphi(x) = e^x$ manda $(0, 1)$ su $(1, e)$, e $(\varphi^{-1})'(y) = \frac1y$. Quindi $Y$ ha densità $\frac1y$ su $(1, e)$.
2. $f_{X+Y}(s) = \int_0^1 \mathbf{1}_{(0, 1)}(s - y) \, dy$, che vale $s$ su $[0, 1]$, $2 - s$ su $[1, 2]$ e $0$ altrove.
3. $X^2 + Y^2 = -2 \ln U_1 \le 2 \ln 2$ esattamente quando $U_1 \ge \frac12$, quindi la probabilità è $\frac12$.
:::

## Esercizi

::: solution exr:cvar-three-matrices
I determinanti sono $3 \cdot 2 - 1 = 5$, $4 - 4 = 0$ e $0 + 6 = 6$, quindi per il @thm:cvar-linear le aree sono $5$, $0$ e $6$.
:::

::: solution exr:cvar-image-ball
Per il @thm:cvar-linear, $m(T(B(0, 1))) = 2 \omega_3 = \frac{8\pi}{3}$. Poiché $\det T^{-1} = -\frac12$, si ha $m(T^{-1}(B(0, 1))) = \frac{2\pi}{3}$.
:::

::: solution exr:cvar-ellipsoid
L'ellissoide è $T(\overline{B})$, dove $\overline{B}$ è la palla unitaria chiusa e $T(x, y, z) = (ax, by, cz)$. La sfera ha misura nulla, quindi per il @thm:cvar-linear il volume è $abc \, \omega_3 = \frac43 \pi abc$.
:::

::: solution exr:cvar-power-ball3
Per la @prop:cvar-power-integrable con $n = 3$ e $3 \omega_3 = 4\pi$: esattamente per $a < 3$, e l'integrale vale $\frac{4\pi}{3 - a}$.
:::

::: solution exr:cvar-normal-ratio
Poni $\varphi(x, y) = (x / y, y)$ su $\{ y \ne 0 \}$, con inversa $(z, y) \mapsto (zy, y)$ e $|\det D\varphi^{-1}| = |y|$. Per la @prop:cvar-density, $(X / Y, Y)$ ha densità $\frac{1}{2\pi} e^{-(z^2 + 1) y^2 / 2} |y|$. Integrando in $y$:
$$ f(z) = \frac{2}{2\pi} \int_0^\infty e^{-(1 + z^2) y^2 / 2} \, y \, dy = \frac{1}{\pi (1 + z^2)} , $$
la densità di Cauchy.
:::

::: solution exr:cvar-cantor-image
$c$ è continua e crescente con $c(0) = 0$ e $c(1) = 1$, quindi $c([0, 1]) = [0, 1]$. Un punto $x \notin K$ sta in un intervallo rimosso $(a, b)$ con $a \in K$, e $c$ è costante su $[a, b]$, quindi $c(x) = c(a)$. Quindi $c(K) = [0, 1]$, benché $m(K) = 0$. Questo non contraddice il @thm:cvar-lipschitz-null: mostra infatti che $c$ non è di Lipschitz.
:::

::: solution exr:cvar-gaussian-moments
La funzione è radiale, quindi per l'@eq:cvar-radial l'integrale è $n \omega_n \int_0^\infty r^{n - 1 + k} e^{-r^2} \, dr$. Vicino a $0$ il fattore $e^{-r^2}$ è vicino a $1$, quindi l'integrale è infinito quando $n - 1 + k \le -1$, cioè $k \le -n$. Per $k > -n$, poni $t = r^2$ come nella dimostrazione della @prop:cvar-sphere-area. L'integrale vale $\frac12 \Gamma(\frac{n + k}{2})$, e $n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$ dà la formula. Per $n = 3$ e $k = -1$ si ottiene $\pi^{3/2} \Gamma(1) / \Gamma(\frac32) = \pi^{3/2} / (\frac12 \sqrt\pi) = 2\pi$.
:::

::: solution exr:cvar-lower-dimension
Poni $\Phi(x, t) = \psi(x)$ per $x \in \mathbb{R}^k$ e $t \in \mathbb{R}^{n-k}$. È di classe $C^1$ su $\mathbb{R}^n$, e $\psi(\mathbb{R}^k)$ è l'immagine dell'insieme di misura nulla $\mathbb{R}^k \times \{0\}$. Quindi ha misura nulla per il @cor:cvar-c1-measurable.
:::

::: solution exr:cvar-compute
Il programma ha dato:

| $k$ | `ImageArea(k)` | `Quadrature(k)` |
| --- | --- | --- |
| $10$ | $5.850000$ | $5.660000$ |
| $100$ | $5.663700$ | $5.666600$ |
| $1000$ | $5.666625$ | $5.666666$ |

Entrambi i valori tendono a $\frac{17}{3} \approx 5.666667$. Per ciascuno dei quadrati $x^2$ e $y^2$ la regola dei punti medi dà un valore più piccolo del vero, e la differenza è $\frac{h^2}{12}$ volte l'area, quindi `Quadrature(k)` vale esattamente $\frac{17}{3} - \frac{2}{3k^2}$. Il conteggio sbaglia solo nei quadrati che incontrano il bordo di $\varphi(Q)$.
:::

::: solution exr:cvar-lean
`MeasureTheory.Measure.integral_comp_mul_left` afferma che $\int g(ax) \, dx = |a^{-1}| \int g$. L'abbiamo verificato con Lean 4.36.0 e Mathlib.

```lean
import Mathlib.MeasureTheory.Measure.Haar.NormedSpace
import Mathlib.MeasureTheory.Function.Jacobian

open MeasureTheory

theorem integral_comp_two_mul (f : ℝ → ℝ) :
    ∫ x : ℝ, f (2 * x) = (1 / 2) * ∫ x : ℝ, f x := by
  rw [Measure.integral_comp_mul_left, smul_eq_mul]
  norm_num

#check @MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul
```

Il comando `#check` stampa il teorema per un insieme misurabile `s` e un'applicazione `f` iniettiva su `s`, con derivata `f' x` in ogni punto di `s`, calcolata restando dentro `s`. Afferma che l'integrale di `g` su `f '' s` è l'integrale di `|(f' x).det| • g (f x)` su `s`. Non richiede alcuna continuità della derivata.
:::

::: solution exr:cvar-fold
$\varphi(E) = [0, 1]^2$ ha misura $1$, ma $\int_E 2|y| \, dm = 2$. Sia $E^+ = [0, 1] \times (0, 1]$ e $E^- = [0, 1] \times [-1, 0)$. Sull'insieme aperto $\{ y > 0 \}$ l'applicazione $\varphi$ è un diffeomorfismo di classe $C^1$ su $\{ v > 0 \}$, con inversa $(u, v) \mapsto (u, \sqrt v)$, e lo stesso vale su $\{ y < 0 \}$ con $-\sqrt v$. Per il @thm:cvar-change-of-variables, $m(\varphi(E^+)) = \int_{E^+} |\det D\varphi| \, dm = 1$, e lo stesso per $E^-$. Entrambe le immagini sono $[0, 1] \times (0, 1]$. Quindi $N = \mathbf{1}_{\varphi(E^+)} + \mathbf{1}_{\varphi(E^-)}$ fuori dalla retta di misura nulla $\{ v = 0 \}$, e $\int N \, dm = 2 = \int_E |\det D\varphi| \, dm$. L'integrale conta ogni punto di $\varphi(E)$ tante volte quante viene raggiunto.
:::

::: solution exr:cvar-injective
L'insieme $U' = \{ \det D\varphi \ne 0 \}$ è aperto. Per il teorema della funzione inversa (@thm:inverse-function) e poiché $\varphi$ è iniettiva, $\varphi(U')$ è aperto e $\varphi : U' \to \varphi(U')$ è un diffeomorfismo di classe $C^1$. Per il @thm:cvar-sard, $\varphi(U \setminus U')$ ha misura nulla. Quindi
$$ \int_{\varphi(U)} f \, dm = \int_{\varphi(U')} f \, dm = \int_{U'} (f \circ \varphi) |\det D\varphi| \, dm = \int_U (f \circ \varphi) |\det D\varphi| \, dm . $$
Per esempio, $\varphi(x) = x^3$ su $\mathbb{R}$ ha $\varphi'(0) = 0$.
:::

::: solution exr:cvar-sphere-uniform
Siano $I \subseteq (0, \infty)$ e $A \subseteq S^{n-1}$ insiemi di Borel. Per il @thm:cvar-polar,
$$ \mathbb{P}(|X| \in I, \ X / |X| \in A) = (2\pi)^{-n/2} \, \sigma(A) \int_I e^{-r^2/2} r^{n-1} \, dr . $$
Questo è un prodotto di una funzione di $A$ e una funzione di $I$, quindi $|X|$ e $X / |X|$ sono indipendenti. Con $I = (0, \infty)$ si ottiene $c \, \sigma(A)$, e con $A = S^{n-1}$ si ha $c = 1 / \sigma(S^{n-1})$.
:::

::: solution exr:cvar-sphere-moments
Per una trasformazione lineare $R$ che conserva le lunghezze, $\int g \circ R \, d\sigma = \int g \, d\sigma$ per le funzioni indicatrici $g$, e quindi per ogni $g$ integrabile. Per $i \ne j$, la riflessione che cambia il segno di $\xi_i$ trasforma $\xi_i \xi_j$ in $-\xi_i \xi_j$, quindi l'integrale vale $0$. Gli scambi di due coordinate mostrano che gli integrali dei $\xi_i^2$ sono tutti uguali. La loro somma è $\int_{S^{n-1}} |\xi|^2 \, d\sigma = \sigma(S^{n-1}) = n \omega_n$, quindi ciascuno vale $\omega_n$. Per l'@eq:cvar-polar,
$$ \int_{B(0, 1)} x_1^2 \, dm = \int_0^1 \Big( \int_{S^{n-1}} r^2 \xi_1^2 \, d\sigma \Big) r^{n-1} \, dr = \omega_n \int_0^1 r^{n+1} \, dr = \frac{\omega_n}{n + 2} . $$
Per $n = 1$ si ottiene $\frac23 = \int_{-1}^1 x^2 \, dx$, e per $n = 2$ si ottiene $\frac{\pi}{4} = \int_0^1 \int_0^{2\pi} r^2 \cos^2\theta \, d\theta \, r \, dr$.
:::

::: solution exr:cvar-jacobi1841
Per la regola della catena $D(\varphi \circ \psi)(x) = D\varphi(\psi(x)) \, D\psi(x)$, e il determinante di un prodotto è il prodotto dei determinanti (@thm:det-product).

Per $\varphi(x', t) = (x', h(x', t))$ con $x' \in \mathbb{R}^{n-1}$, $\det D\varphi = \partial_t h$. Fissa $x'$. L'applicazione $t \mapsto h(x', t)$ è un diffeomorfismo di classe $C^1$ della sezione $U_{x'}$ sulla sezione $V_{x'}$, poiché $\varphi$ è un diffeomorfismo. Per il caso $n = 1$,
$$ \int_{V_{x'}} f(x', y) \, dy = \int_{U_{x'}} f(x', h(x', t)) \, |\partial_t h(x', t)| \, dt . $$
Integra in $x'$ e usa il teorema di Tonelli su entrambi i membri.
:::

::: solution exr:cvar-lax1999
Sia $F(t) = \int_{-\infty}^t f$, e prendi $S \ge R$ con $f = 0$ fuori da $[-S, S]$. Allora $(F \circ \varphi)' = (f \circ \varphi) \varphi'$, e $f(\varphi(x)) = f(x) = 0$ per $|x| > S$. Quindi
$$ \int f(\varphi(x)) \varphi'(x) \, dx = F(\varphi(S)) - F(\varphi(-S)) = F(S) - F(-S) = \int f(y) \, dy . $$
Per la $\varphi$ data, $\varphi'(\pm 1) = 1$, quindi è di classe $C^1$. Ora $\varphi(x) = 0$ in $x = 0$ e dove $3(1 - x^2)^2 = 1$, cioè in $x = \pm \sqrt{1 - 1/\sqrt{3}} \approx \pm 0.650$. In questi punti $\varphi'(0) = -2$ e $\varphi'(\pm \sqrt{1 - 1/\sqrt{3}}) = 4\sqrt{3} - 4 \approx 2.93$. I segni $+$, $-$, $+$ danno somma $1$. Con $|\varphi'|$ al posto di $\varphi'$, ogni valore vicino a $0$ verrebbe contato $3$ volte. Quindi la formula con $|\det|$ richiede un'applicazione iniettiva, mentre la formula con $\det$ non la richiede.
:::
