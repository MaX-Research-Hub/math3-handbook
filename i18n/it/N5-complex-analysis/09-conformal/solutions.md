---
title: Soluzioni
source: content/N5-complex-analysis/09-conformal/solutions.md
source_hash: "aee493f5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:conf-conformal
1. Qui $f'(z) = 3z^2 - 3$, quindi $f$ è conforme tranne in $\pm 1$. In questi punti $f''(\pm 1) = \pm 6 \ne 0$, quindi $f(z) - f(\pm 1)$ ha uno zero di ordine $2$, e gli angoli vengono raddoppiati.
2. Con $u = x^3 + xy^2$ e $v = x^2 y + y^3$, la matrice jacobiana in $1$ è $\operatorname{diag}(3, 1)$. Non è una moltiplicazione per un numero complesso, quindi $f$ non è conforme in $1$: l'angolo $\frac{\pi}{4}$ da $1$ a $1 + i$ diventa l'angolo da $3$ a $3 + i$.
3. Per $0 < y < \pi$, $e^{x + iy}$ ha argomento $y \in (0, \pi)$, e ogni punto di $\mathbb{H}$ si ottiene una sola volta per la @prop:cps-exp-strip. La derivata $e^z$ non ha zeri.
:::

::: answer chk:conf-mobius
1. Le matrici sono $A = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ e $B = \begin{pmatrix} 2 & -1 \\ 0 & 1 \end{pmatrix}$. Allora $BA = \begin{pmatrix} 1 & 2 \\ 1 & 0 \end{pmatrix}$ dà $\frac{z + 2}{z}$, e $AB = \begin{pmatrix} 2 & 0 \\ 2 & -1 \end{pmatrix}$ dà $\frac{2z}{2z - 1}$.
2. Per il punto 2 del @thm:conf-mobius-group l'inversa è $\frac{-iw - i}{-w + 2} = \frac{i(w + 1)}{w - 2}$.
3. La circonferenza passa per $0$, quindi la sua immagine è una retta. Contiene $2$ e $1 + i$, le cui immagini sono $\frac12$ e $\frac{1 - i}{2}$, quindi l'immagine è la retta $\operatorname{Re} w = \frac12$.
:::

::: answer chk:conf-cross-ratio
1. L'applicazione $\frac{1 - z}{1 + z}$ manda $1, 0, -1$ in $0, 1, \infty$, e $w \mapsto iw$ manda $0, 1, \infty$ in $0, i, \infty$. Quindi $T(z) = i \frac{1 - z}{1 + z}$.
2. $(i, 1, -1, -i) = \frac{(i - 1)(-1 + i)}{(2i)(-2)} = \frac{-2i}{-4i} = \frac12$. È reale, quindi i punti stanno su una circonferenza, la circonferenza unitaria.
3. Per l'@eq:conf-symmetric-circle, $3^* = 1 + \frac{1}{2} = \frac32$.
:::

::: answer chk:conf-disc
1. Funziona la rotazione $z \mapsto -iz$. In generale $\varphi_{-b} \circ \varphi_a$ manda $a$ in $b$.
2. L'applicazione $z \mapsto 3z + 2$, con la matrice $\begin{pmatrix} \sqrt3 & 2/\sqrt3 \\ 0 & 1/\sqrt3 \end{pmatrix}$.
3. La matrice è reale con determinante $2 - 1 = 1$, quindi si applica la @prop:conf-half-plane-automorphisms.
:::

::: answer chk:conf-schwarz
1. L'uguaglianza nel lemma di Schwarz vale in $z_0 = \frac12$, quindi $f(z) = e^{i\theta} z$, e $f(\frac12) = \frac12$ dà $f(z) = z$.
2. Per il @thm:conf-schwarz-pick in $z = 0$, $|f'(0)| \le 1 - \frac14 = \frac34$. L'applicazione $\varphi_{-1/2}$ ha $\varphi_{-1/2}(0) = \frac12$ e la derivata $\frac34$ in $0$.
3. $d(0, \frac12) = \log 3$. Per la seconda coppia $\rho = \frac{1}{5/4} = \frac45$, quindi $d = \log 9$.
:::

::: answer chk:conf-types
1. L'applicazione $\frac1z$ fissa $\pm 1$, e la sua matrice moltiplicata per $i$ ha determinante $1$ e traccia $0$, quindi è ellittica con $k = -1$. L'applicazione $-\frac1z$ fissa $\pm i$ ed è ellittica con $k = -1$ per lo stesso motivo.
2. La matrice $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ ha traccia $2$, quindi l'applicazione è parabolica con punto fisso $0$. La sua $n$-esima potenza è $\begin{pmatrix} 1 & 0 \\ n & 1 \end{pmatrix}$, quindi $T^n(z) = \frac{z}{nz + 1}$.
3. Fissa $\infty$ e $\frac{1}{1 - 2i}$, e il moltiplicatore lì è $2i$. Poiché $|2i| \ne 1$ e $2i$ non è positivo, l'applicazione è lossodromica.
:::

::: answer chk:conf-catalogue
1. L'applicazione $z^3$ manda il settore su $\mathbb{H}$, quindi funziona $\frac{z^3 - i}{z^3 + i}$.
2. Il primo quadrante.
3. L'ellisse $\frac{u^2}{(10/3)^2} + \frac{v^2}{(8/3)^2} = 1$.
:::

::: answer chk:conf-schwarz-christoffel
1. Gli angoli in $f(0)$ e $f(1)$ sono angoli retti, e il vertice $f(\infty)$ ha angolo $0$. Su $(0, 1)$ la funzione integranda è $\frac{-i}{\sqrt{t(1 - t)}}$, quindi $f(1) = -i\pi$. L'immagine è la semistriscia $\{ \operatorname{Re} w > 0, \ -\pi < \operatorname{Im} w < 0 \}$.
2. $\alpha_k = 1 - \frac{\text{angolo}}{\pi}$ dà $\frac12, \frac34, \frac34$, con somma $2$.
3. Su $(1, \frac1k)$ il fattore $\sqrt{1 - \zeta^2}$ è $-i\sqrt{\zeta^2 - 1}$, e l'altro fattore è positivo, quindi $f'$ è $i$ volte un numero positivo.
:::

::: answer chk:conf-transfer
1. $z^2$ manda il quadrante su $\mathbb{H}$, quindi $u = \frac{1}{\pi} \arg z^2 = \frac{2}{\pi} \arg z$.
2. $u \circ f = |z|^4 = (x^2 + y^2)^2$ ha laplaciano $16 |z|^2$, e $|f'|^2 \Delta u = |2z|^2 \cdot 4 = 16 |z|^2$.
3. $\operatorname{Im} F = y (1 - \frac{1}{x^2 + y^2})$ si annulla sull'asse reale. In $\pm i$, $F'(z) = 1 - \frac{1}{z^2} = 2$, quindi la velocità è doppia rispetto alla velocità in $\infty$.
:::

## Esercizi

::: solution exr:conf-images
1. Nell'@eq:conf-circle la retta ha $A = 0$, $\beta = \frac{i}{2}$ e $D = -1$. La dimostrazione del @thm:conf-circles dà $-w\bar w + \frac{i}{2} (w - \bar w) = 0$, cioè $|w|^2 + \operatorname{Im} w = 0$, la circonferenza $|w + \frac{i}{2}| = \frac12$.
2. $T(1) = -2$, $T(-1) = 0$ e $T(i) = \frac{-1 - 3i}{5}$. Questi stanno sulla circonferenza $|w + 1| = 1$, che è l'immagine. Poiché $T(0) = -\frac12$, il disco viene mandato su $|w + 1| < 1$.
3. $|T(iy)| = \frac{|iy - 1|}{|iy + 1|} = 1$, quindi l'immagine è la circonferenza unitaria.
:::

::: solution exr:conf-zero-one-inf
Scrivi $T(0) = \frac{b}{d}$, $T(\infty) = \frac{a}{c}$ e $T(1) = \frac{a + b}{c + d}$.

1. $T(z) = -\frac{iz + 1}{z + i}$, con la matrice $\frac{1}{\sqrt2} \begin{pmatrix} i & 1 \\ -1 & -i \end{pmatrix}$.
2. $T(z) = \frac{z - 1}{z}$, con la matrice $\begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}$.
3. $T(z) = \frac{3z + 1}{z + 1}$, con la matrice $\frac{1}{\sqrt2} \begin{pmatrix} 3 & 1 \\ 1 & 1 \end{pmatrix}$.
:::

::: solution exr:conf-fixed-types
1. Traccia $2$ e determinante $1$: parabolica, con punto fisso $0$ e $\frac{1}{T(z)} = \frac1z + 2$.
2. Determinante $4$, quindi il quadrato della traccia normalizzata è $\frac{16}{4} = 4$: parabolica, con punto fisso $1$.
3. Determinante $-2$ e traccia $2i$, quindi $\tau^2 = \frac{-4}{-2} = 2$: ellittica. I punti fissi sono $\pm 1$, e $T'(1) = \frac{-2}{(1 + i)^2} = i$.
4. I punti fissi sono $\infty$ e $-3$, e $T'(-3) = 2$: iperbolica.
:::

::: solution exr:conf-concyclic
1. L'argomento di un prodotto è la somma degli argomenti modulo $2\pi$.
2. Supponi che i punti stiano su una circonferenza. Siano $z$ e $z_2$ sullo stesso arco tra $z_1$ e $z_3$. Allora gli angoli in $z$ e in $z_2$ che insistono sulla corda $z_1 z_3$ sono uguali per il teorema dell'angolo alla circonferenza, quindi la differenza nel punto 1 è $0$. Se stanno su archi diversi, gli angoli hanno somma $\pi$, e la differenza è $\pi$ modulo $2\pi$. In entrambi i casi il birapporto è reale.
3. Tutte le differenze sono multipli reali di una stessa direzione $e^{i\theta}$, quindi ogni rapporto è reale.
:::

::: solution exr:conf-half-plane-disc
1. Se $f$ è un'applicazione di questo tipo, $f \circ C^{-1}$ è un automorfismo di $\mathbb{D}$ che fissa $0$, quindi è una rotazione per il @thm:conf-disc-automorphisms.
2. $C'(i) = \frac{2i}{(2i)^2} = -\frac{i}{2}$, quindi $e^{i\theta} = i$, e $f(z) = i \frac{z - i}{z + i}$.
3. $z \mapsto iz$ manda il semipiano destro su $\mathbb{H}$ e $1$ in $i$, quindi funziona $C(iz) = \frac{z - 1}{z + 1}$.
:::

::: solution exr:conf-sector-power
1. Il settore $0 < \arg w < \frac{3\pi}{4}$, e lo stesso settore privato di $\overline{\mathbb{D}}$.
2. $z^4$ manda il settore su $\mathbb{H}$ e $e^{i\pi/8}$ in $i$, quindi funziona $\frac{z^4 - i}{z^4 + i}$.
3. Con $\arg z \in (0, 2\pi)$, la radice $\sqrt z = |z|^{1/2} e^{i \arg z / 2}$ manda la regione su $\mathbb{H}$, e $\frac{\sqrt z - i}{\sqrt z + i}$ la manda su $\mathbb{D}$.
:::

::: solution exr:conf-distance-zero-r
1. $\frac{2}{1 - t^2} = \frac{1}{1 - t} + \frac{1}{1 + t}$ ha primitiva $\log \frac{1 + t}{1 - t}$, e $\rho(0, r) = r$.
2. $\rho(0, z) = |z|$. Quindi $d(0, \frac{i}{2}) = \log 3$. Per la seconda coppia $\rho = \frac{|i - 1|/2}{|1 - i/4|} = 0.6860$ e $d = 1.6807$.
3. Qui $\rho(r, s) = \frac{s - r}{1 - rs}$, e la regola di addizione per $\tanh$ dà $\operatorname{artanh} s - \operatorname{artanh} r = \operatorname{artanh} \frac{s - r}{1 - rs}$.
:::

::: solution exr:conf-finite-order
1. $S \circ T^n \circ S^{-1}$ è $w \mapsto e^{in\alpha} w$, che è l'identità esattamente quando $e^{in\alpha} = 1$.
2. $T^2(z) = \frac{z - 1}{z}$ e $T^3(z) = z$. La matrice $\begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$ ha determinante $1$ e traccia $1$, e i punti fissi sono $e^{\pm i\pi/3}$.
3. I punti fissi sono le radici di un'equazione di secondo grado reale con discriminante $\tau^2 - 4 < 0$, quindi sono $p$ e $\bar p$. L'applicazione è ellittica per il @thm:conf-types, e $S(z) = \frac{z - p}{z - \bar p}$ la coniuga a una rotazione.
:::

::: solution exr:conf-sine-rectangle
1. $\sin(x + iy) = \sin x \cosh y + i \cos x \sinh y$, e $(\frac{u}{\cosh y})^2 + (\frac{v}{\sinh y})^2 = 1$ con $v \ge 0$. I fuochi sono $\pm \sqrt{\cosh^2 y - \sinh^2 y} = \pm 1$.
2. L'unione di queste semiellissi per $0 < y < 1$: la metà superiore dell'interno dell'ellisse con semiassi $\cosh 1 = 1.543$ e $\sinh 1 = 1.175$.
3. Per la @prop:conf-joukowski le circonferenze $|z| = r$, $1 < r < 2$, riempiono l'interno dell'ellisse con semiassi $\frac52$ e $\frac32$ all'esterno di $[-2, 2]$, e $J$ è iniettiva lì.
:::

::: solution exr:conf-harmonic-measure
1. Ciascun argomento è la parte immaginaria di un logaritmo olomorfo su $\mathbb{H}$, quindi $u$ è armonica. Per $x$ reale tra $-1$ e $1$ gli argomenti tendono a $\pi$ e $0$, e per $|x| > 1$ tendono a valori uguali.
2. $\pi u = \arg \frac{z - 1}{z + 1}$, che è costante sugli archi di circonferenze per $\pm 1$ per il punto 2 del @thm:conf-cross-ratio.
:::

::: solution exr:conf-schwarz-general
1. $g(z) = f(z)/z^m$ è olomorfa e $|g| < r^{-m}$ su $|z| = r$. Fai tendere $r$ a $1$ come nella dimostrazione del lemma.
2. Per $|z| = r < R$, $|f(z)/z| \le \frac{M}{r}$. Il principio del modulo massimo e $r \to R$ danno $|f(z)| \le \frac{M |z|}{R}$, e $|f'(0)| = |g(0)| \le \frac{M}{R}$.
3. Sia $|f| \le M$ su $\mathbb{C}$. Il punto 2 per $f - f(0)$, con la maggiorazione $2M$ su ogni disco, dà $|f(z) - f(0)| \le \frac{2M |z|}{R}$ per ogni $R$, quindi $f$ è costante.
:::

::: solution exr:conf-automorphisms-proof
1. Per la @prop:conf-inverse, $(g^{-1})'(0) = \frac{1}{g'(0)}$. Entrambe hanno modulo al più $1$, quindi $|g'(0)| = 1$.
2. Il caso di uguaglianza rende $g$ una rotazione, e $f = g \circ \varphi_a$.
3. Se $f(a) = a$, allora $\varphi_a \circ f \circ \varphi_{-a}$ fissa $0$, quindi è una rotazione $e^{i\theta} z$, e $f = \varphi_{-a} \circ (e^{i\theta} \varphi_a)$.
:::

::: solution exr:conf-schwarz-pick-proof
1. L'applicazione $g$ della dimostrazione nel testo è olomorfa da $\mathbb{D}$ a $\mathbb{D}$ come composizione. L'uguaglianza in $\zeta_0 = \varphi_w(z_0) \ne 0$, oppure per $g'(0)$, rende $g$ una rotazione per il lemma di Schwarz.
2. Da $1 - |C(z)|^2 = \frac{4 \operatorname{Im} z}{|z + i|^2}$ e $|C'(z)| = \frac{2}{|z + i|^2}$ si ottiene $\frac{|C'(z)|}{1 - |C(z)|^2} = \frac{1}{2 \operatorname{Im} z}$. Applica il @thm:conf-schwarz-pick a $F = C \circ f \circ C^{-1}$ in $C(z)$ e usa la regola della catena.
3. Per la prima disuguaglianza $\zeta = \varphi_{1/2}(f(z))$ ha $|\zeta| \le |z|$, e $f(z) = \varphi_{-1/2}(\zeta)$. Per l'@eq:conf-phi-identity e $|1 + \frac12 \zeta| \le 1 + \frac12 |\zeta|$, $|\varphi_{-1/2}(\zeta)| \le \frac{|\zeta| + \frac12}{1 + \frac12 |\zeta|}$, che cresce con $|\zeta|$.
:::

::: solution exr:conf-symmetry-orthogonal
1. In un punto comune $P$ le circonferenze si intersecano ad angolo retto esattamente quando i raggi $P - c$ e $P - m$ sono ortogonali. Per il teorema di Pitagora questo significa $|m - c|^2 = R^2 + \rho^2$.
2. Prendi $c = 0$ e $R = 1$, quindi $z^* = z/|z|^2$. La retta per $z$ e $z^*$ passa per $0$. Per una circonferenza di centro $m$ e raggio $\rho$ passante per $z$ e $z^*$, la potenza $|m|^2 - \rho^2$ di $0$ è $|z| \, |z^*| = 1$, e il punto 1 si applica. Viceversa, lo stesso ragionamento sulla potenza dà $|w| = 1/|z|$ sulla semiretta per $z$, quindi $w = z^*$.
3. $T$ manda le circonferenze per $z$ e $z^*$ nelle circonferenze per $Tz$ e $Tz^*$, e mantiene gli angoli retti nei punti di $C$ diversi dal polo. Quindi $Tz$ e $Tz^*$ hanno la proprietà del punto 2 rispetto a $T(C)$.
:::

::: solution exr:conf-lorentz
1. $(AXA^*)^* = AXA^*$, e $\det (AXA^*) = |\det A|^2 \det X = \det X$. L'applicazione è lineare in $X$.
2. $A v v^* A^* = (Av)(Av)^*$, e $Av$ rappresenta $T_A(\xi/\eta)$. Con $\zeta = \xi/\eta$, la direzione del raggio è $\frac{(x, y, w)}{t} = \big( \frac{2\zeta}{1 + |\zeta|^2}, \frac{|\zeta|^2 - 1}{|\zeta|^2 + 1} \big)$, la proiezione stereografica di $\zeta$.
:::

::: solution exr:conf-lemniscate
1. Su $[0, 1]$ la funzione integranda è positiva, e $f(1) = \frac{\varpi}{2}$. La sostituzione $\zeta = i\eta$ dà $f(iz) = i f(z)$, e con $z = 1$ il segmento $[0, i]$ viene mandato su $[0, \frac{i\varpi}{2}]$.
2. Con i prevertici $1, i, -1, -i$ e tutti $\alpha_k = \frac12$, il prodotto è $(1 - z^4)^{-1/2}$. I vertici sono $f(i^k) = i^k \frac{\varpi}{2}$, e $f(iz) = i f(z)$ rende l'immagine simmetrica rispetto alla rotazione di $\frac{\pi}{2}$.
3. $t = \sin u$ dà $\frac{\varpi}{2} = \int_0^{\pi/2} \frac{du}{\sqrt{1 + \sin^2 u}}$, e $K(\frac{1}{\sqrt2}) = \int_0^{\pi/2} \frac{du}{\sqrt{1 - \frac12 \sin^2 u}} = \sqrt2 \int_0^{\pi/2} \frac{du}{\sqrt{1 + \cos^2 u}}$. La sostituzione $u \mapsto \frac{\pi}{2} - u$ mostra che i due integrali coincidono. Il programma dà $K(\frac{1}{\sqrt2}) = 1.854075$, quindi $\varpi = 2.622057$.
:::

::: solution exr:conf-three-points-compute
1. La matrice è $\begin{pmatrix} -i & i \\ 1 & 1 \end{pmatrix}$ a meno di un fattore, cioè $S(z) = -i \frac{z - 1}{z + 1}$, con $S(1) = 0$, $S(i) = 1$, $S(-1) = \infty$.
2. $S(-i) = -1$ è reale, quindi $-i$ sta sulla circonferenza. $S(2) = -\frac{i}{3}$ e $S(\frac{1 + i}{2}) = \frac{2 + i}{5}$ non sono reali.
3. I due birapporti coincidono entro circa $10^{-15}$ volte la loro grandezza, l'errore di arrotondamento di alcuni prodotti e quozienti.
:::

::: solution exr:conf-lean
1. e 3. I lemmi danno gli enunciati direttamente.

```lean
import Mathlib

open Metric Set

example (f : ℂ → ℂ) (hd : DifferentiableOn ℂ f (ball 0 1))
    (h_maps : MapsTo f (ball 0 1) (closedBall 0 1)) (h₀ : f 0 = 0) (z : ℂ) (hz : ‖z‖ < 1) :
    ‖f z‖ ≤ ‖z‖ :=
  Complex.norm_le_norm_of_mapsTo_ball hd h_maps h₀ hz

example (f : ℂ → ℂ) (hd : DifferentiableOn ℂ f (ball 0 1))
    (h_maps : MapsTo f (ball 0 1) (closedBall 0 1)) (h₀ : f 0 = 0) :
    ‖deriv f 0‖ ≤ 1 :=
  Complex.norm_deriv_le_one_of_mapsTo_ball hd (by simpa [h₀] using h_maps) one_pos
```

2. La dimostrazione usa solo $|f| \le 1$ sulle circonferenze $|z| = r$, il che dà $|f(z)/z| \le \frac1r$. Se $f$ manda $\mathbb{D}$ in $\mathbb{D}$, allora lo manda anche nel disco chiuso, quindi l'enunciato in Lean è un po' più generale.
:::
