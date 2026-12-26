---
title: Soluzioni
source: content/N8-fourier-analysis/03-l2-theory/solutions.md
source_hash: "6894195b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ltwo-examples
1. I coefficienti sono $1$ in $3$, $2$ in $-1$ e $0$ altrove, quindi l'energia è $1 + 4 = 5$.
2. Sia $n = 1$ sia $n = -1$ hanno $|\hat f(n)|^2 = \frac{4}{\pi^2}$, e la coppia porta il doppio di questo valore.
3. L'onda quadra salta in $0$ e in $\pi$, quindi non è continua e la @prop:fser-derivative non si applica. La sua derivata è $0$ quasi ovunque, di energia $0$, mentre $\sum n^2 |\hat f(n)|^2 = \sum_{n \text{ dispari}} \frac{4}{\pi^2}$ diverge.
:::

::: answer chk:ltwo-completeness
1. Per l'@eq:ltwo-projection, $\lVert f - S_N f \rVert_2^2 = \sum_{|n| > N} |\hat f(n)|^2$, e la somma perde termini al crescere di $N$.
2. I coefficienti di $|\theta|$ sono reali e pari in $n$, mentre quelli di $\operatorname{sign} \theta$ sono $-\frac{2i}{\pi n}$ per $n$ dispari, dispari in $n$. I termini $n$ e $-n$ di $\sum \overline{\hat f(n)} \hat g(n)$ si cancellano, e la media è $0$. La funzione integranda è dispari, quindi il suo integrale è $0$.
3. La dimostrazione usa $\frac{1}{2\pi} \int |F_N| = 1$, che segue da $F_N \ge 0$. Le medie di $|D_N|$ sono le costanti di Lebesgue, che tendono all'infinito.
:::

::: answer chk:ltwo-riesz-fischer
1. No. L'identità di Parseval darebbe $\lVert f \rVert_2^2 = \sum_n 1 = \infty$.
2. $\sum_{n \ne 0} \frac{1}{n^2} = \frac{\pi^2}{3}$ è finito, quindi il @thm:ltwo-riesz-fischer dà $f$. La funzione $f(-\theta)$ ha coefficienti $\hat f(-n) = \hat f(n)$, quindi per l'unicità $f(-\theta) = f(\theta)$ quasi ovunque, e $f$ è pari. La funzione $\overline{f(-\theta)}$ ha coefficienti $\overline{\hat f(n)} = \hat f(n)$, quindi $f(\theta) = \overline{f(-\theta)}$ quasi ovunque. Poiché $f$ è pari, $f(\theta) = \overline{f(\theta)}$, quindi $f$ è reale.
3. Le somme parziali $\sum_{|n| \le N} c_n e_n$ formano una successione di Cauchy in $L^2(\mathbb{T})$. La completezza dà un limite, e il limite è la funzione $f$.
:::

::: answer chk:ltwo-sobolev
1. $\lVert e_n \rVert_{H^s} = (1 + n^2)^{s/2}$. Poiché $\lVert e_n \rVert_2 = 1$ e $\lVert e_n \rVert_{H^1} = (1 + n^2)^{1/2}$ non è limitato, nessuna costante $C$ funziona.
2. L'onda triangolare appartiene a $H^s$ per $s < \frac32$, quindi funziona qualsiasi $s$ con $\frac12 < s < \frac32$, per esempio $s = 1$.
3. $\lVert \cos \rVert_2^2 = \lVert \cos' \rVert_2^2 = \lVert \cos'' \rVert_2^2 = \frac12$, quindi l'@eq:ltwo-sobolev-norm dà $\frac12 (1 + 2 + 1) = 2$. Per la @def:ltwo-sobolev, $(1 + 1)^2 (\frac14 + \frac14) = 2$. Quindi $\lVert \cos \rVert_{H^2} = \sqrt 2$.
:::

::: answer chk:ltwo-absolute
1. $e_1$ ha coefficiente $1$ in $1$, e $1 + e_{-1}$ ha $1$ in $0$ e in $-1$. La convoluzione dà $1$ in $n = 1$ e in $n = 0$. Direttamente, $e_1 (1 + e_{-1}) = e_1 + 1$.
2. Il @thm:ltwo-bernstein con $\alpha = 1$ dà $\sum |\hat f(n)| < \infty$. La formula dà $\sum |\hat f(n)| = \frac{\pi}{2} + \frac{4}{\pi} \cdot \frac{\pi^2}{8} = \pi$, che è $f(\pi)$, poiché $\hat f(n) (-1)^n = |\hat f(n)|$ per $n \ne 0$.
3. L'onda quadra salta, quindi non è di Hölder di alcun ordine. I suoi coefficienti non sono sommabili, poiché $\sum_{n \text{ dispari}} \frac{2}{\pi |n|} = \infty$.
:::

::: answer chk:ltwo-measures
1. $\hat\delta_\pi(n) = e^{-in\pi} = (-1)^n$. È definita positiva per il @thm:ltwo-herglotz, oppure direttamente, poiché la forma è uguale a $|\sum_j (-1)^j z_j|^2$.
2. La forma è $\sum_{j,k} c_{j-k} z_j \overline{z_k} = 3 \cdot 1 + 4 \cdot (1 \cdot (-1)) = -1$: tre termini diagonali e quattro termini con $|j - k| = 1$. Quindi $c$ non è definita positiva e non è la successione dei coefficienti di una misura positiva.
3. $\delta_0$, per l'unicità (@prop:ltwo-measure-unique).
:::

::: answer chk:ltwo-sums
1. $\zeta(6) = (-1)^{4} \frac{2^5 \pi^6}{6!} \cdot \frac{1}{42} = \frac{32 \pi^6}{720 \cdot 42} = \frac{\pi^6}{945}$.
2. Per $k = 1$ la serie $\sum \frac{1}{|n|}$ diverge, e $g_1$ salta in $0$. Le somme parziali simmetriche di $g_1$ in $0$ valgono $0$, poiché i termini $\pm n$ si cancellano. Questo è il valore medio tra $g_1(0+) = B_1(0) = -\frac12$ e $g_1(0-) = B_1(1) = \frac12$, come prevede il @thm:fejr-jordan.
3. $B_2(\frac12) = -\frac{1}{12}$, e il secondo membro è $\frac{1}{2\pi^2} \sum_{n \ne 0} \frac{(-1)^n}{n^2} = \frac{1}{\pi^2} \sum_{n \ge 1} \frac{(-1)^n}{n^2}$. Quindi $\sum_{n \ge 1} \frac{(-1)^n}{n^2} = -\frac{\pi^2}{12}$.
:::

## Soluzioni

::: solution exr:ltwo-energy-wave
$\cos \theta = \frac12 (e_1 + e_{-1})$ e $2 \sin 3\theta = -i e_3 + i e_{-3}$. L'energia è $\frac14 + \frac14 + 1 + 1 = \frac52$. Direttamente, $\frac{1}{2\pi} \int \cos^2 = \frac12$, $\frac{1}{2\pi} \int 4 \sin^2 3\theta = 2$, e il termine misto $\frac{1}{2\pi} \int 4 \cos \theta \sin 3\theta = 0$ per ortogonalità.
:::

::: solution exr:ltwo-abs-sine
$\frac{1}{2\pi} \int \sin^2 = \frac12$. La media porta $\frac{4}{\pi^2}$, e la coppia $n = \pm 2m$ porta $\frac{8}{\pi^2 (4m^2 - 1)^2}$. Quindi $\frac12 = \frac{4}{\pi^2} + \frac{8}{\pi^2} \sum_{m \ge 1} \frac{1}{(4m^2 - 1)^2}$, e la somma è $\frac{\pi^2}{8} (\frac12 - \frac{4}{\pi^2}) = \frac{\pi^2 - 8}{16}$.
:::

::: solution exr:ltwo-sobolev-sine
$\hat{\sin}(\pm 1) = \mp \frac{i}{2}$, quindi $\lVert \sin \rVert_{H^1}^2 = 2 \cdot 2 \cdot \frac14 = 1$. Con l'@eq:ltwo-sobolev-norm, $\lVert \sin \rVert_2^2 + \lVert \cos \rVert_2^2 = \frac12 + \frac12 = 1$.
:::

::: solution exr:ltwo-lean
Il lemma è enunciato per ogni $T$ con un'istanza `Fact (0 < T)`, che il file dà per $T = 2\pi$. La misura `haarAddCircle` è una misura di probabilità, quindi l'integrale è già la media di $|f|^2$, e non compare alcun fattore $\frac{1}{2\pi}$. Su un intervallo, `tsum_sq_fourierCoeffOn` ha il fattore $(b - a)^{-1}$.

```lean
import Mathlib.Analysis.Fourier.AddCircle

open scoped Real
open MeasureTheory AddCircle

instance : Fact (0 < 2 * π) := ⟨Real.two_pi_pos⟩

example (f : Lp ℂ 2 (haarAddCircle (T := 2 * π))) :
    ∑' n : ℤ, ‖fourierCoeff f n‖ ^ 2 = ∫ t : AddCircle (2 * π), ‖f t‖ ^ 2 ∂haarAddCircle :=
  tsum_sq_fourierCoeff f

example : IsProbabilityMeasure (haarAddCircle (T := 2 * π)) := inferInstance

example (f : ℝ → ℂ) (hf : MemLp f 2 (volume.restrict (Set.Ioc (-π) π))) :
    ∑' n : ℤ, ‖fourierCoeffOn (by linarith [Real.pi_pos] : -π < π) f n‖ ^ 2
      = (π - -π)⁻¹ • ∫ x in -π..π, ‖f x‖ ^ 2 :=
  tsum_sq_fourierCoeffOn _ hf
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:ltwo-polarized
1. Applica l'@eq:ltwo-parseval a $i^k f + g$, i cui coefficienti sono $i^k \hat f(n) + \hat g(n)$. Per numeri complessi $a, b$ vale la stessa identità $4 \overline{a} b = \sum_k i^k |i^k a + b|^2$. Somma su $n$ e ottieni $4 \langle f, g \rangle = 4 \sum_n \overline{\hat f(n)} \hat g(n)$.
2. $fg \in L^1$ per la disuguaglianza di Cauchy-Schwarz. Sia $u = \overline{f} e_n$. Allora $\hat u(m) = \overline{\hat f(n - m)}$, e $\widehat{fg}(n) = \langle u, g \rangle = \sum_m \hat f(n - m) \hat g(m)$ per la parte 1. La serie converge assolutamente per la disuguaglianza di Cauchy-Schwarz per successioni.
:::

::: solution exr:ltwo-dirac-lebesgue
$|\hat\mu(n)|^2 = \iint e^{-in(\theta - \varphi)} \, d\mu(\theta) \, d\mu(\varphi)$ per il teorema di Fubini. Somma per $|n| \le N$ e ottieni $D_N(\theta - \varphi)$ sotto l'integrale, poiché $D_N$ è pari. Le funzioni $D_N(t)/(2N + 1)$ sono limitate da $1$ e tendono a $1$ per $t \in 2\pi\mathbb{Z}$ e a $0$ altrove, poiché $|D_N(t)| \le 1/|\sin(t/2)|$. La misura $\mu \times \mu$ è finita, quindi per la convergenza dominata il limite è $(\mu \times \mu)(\{\theta = \varphi\})$. Per il teorema di Fubini questo vale $\int \mu(\{\varphi\}) \, d\mu(\varphi) = \sum_a \mu(\{a\})^2$, una somma sugli atomi, che sono al più numerabili. Se $\hat\mu(n) \to 0$ le medie tendono a $0$, quindi non ci sono atomi.
:::

::: solution exr:ltwo-sawtooth-sobolev
$\hat f(n) = \frac{(-1)^n i}{n}$ per $n \ne 0$ e $\hat f(0) = 0$. Quindi $\lVert f \rVert_{H^s}^2 = 2 \sum_{n \ge 1} (1 + n^2)^s n^{-2}$, i cui termini sono dell'ordine di $n^{2s - 2}$. La serie converge esattamente per $2s - 2 < -1$, cioè $s < \frac12$. Direttamente, $\frac{1}{2\pi} \int_{-\pi}^{\pi} \theta^2 \, d\theta = \frac{\pi^2}{3}$, e per Parseval $\lVert f \rVert_2^2 = 2 \zeta(2) = \frac{\pi^2}{3}$.
:::

::: solution exr:ltwo-poisson-positive
Per la parte 1 della @prop:fejr-poisson-good, $P_r$ ha coefficienti $r^{|n|}$, con una serie assolutamente convergente. La misura $d\mu = P_r(\theta) \, d\theta / 2\pi$ è positiva, poiché $P_r(\theta) = \frac{1 - r^2}{1 - 2r \cos \theta + r^2} > 0$, e $\hat\mu(n) = \hat P_r(n) = r^{|n|}$. Per la direzione facile del @thm:ltwo-herglotz la successione è definita positiva. La sua massa totale è $\hat P_r(0) = 1 = c_0$.
:::

::: solution exr:ltwo-wiener-inverse
1. $(1 + q e^{i\theta})(1 + q e^{-i\theta}) = 1 + q^2 + 2q \cos \theta$, e $\frac{1 + q^2}{2q} = 2$ poiché $q^2 - 4q + 1 = 0$. Poiché $0 < q < 1$, $\frac{1}{1 + q e^{\pm i\theta}} = \sum_{j \ge 0} (-q)^j e^{\pm ij\theta}$. Per $n \ge 0$ il coefficiente di $e^{in\theta}$ nel prodotto è $2q \sum_{k \ge 0} (-q)^{n+k} (-q)^k = \frac{2q}{1 - q^2} (-q)^n$. Poiché $\frac{1}{q} = 2 + \sqrt 3$, $\frac{2q}{1 - q^2} = \frac{2}{1/q - q} = \frac{1}{\sqrt 3}$. Il caso $n < 0$ segue per simmetria.
2. $\sum_n |\widehat{1/f}(n)| = \frac{1}{\sqrt 3} \frac{1 + q}{1 - q} = \frac{1}{\sqrt 3} \cdot \frac{3 - \sqrt 3}{\sqrt 3 - 1} = 1$. Per $\theta = \pi$ i termini sono $\widehat{1/f}(n) (-1)^n = |\widehat{1/f}(n)|$, e la serie converge a $\frac{1}{2 + \cos \pi} = 1$.
:::

::: solution exr:ltwo-algebra
1. Per il @thm:fser-absolute-convergence, $f$ e $g$ sono quasi ovunque uguali a funzioni continue, quindi appartengono a $L^2(\mathbb{T})$. La parte 2 dell'@exr:ltwo-polarized dà $\widehat{fg}(n) = \sum_m \hat f(m) \hat g(n - m)$. Sommando i valori assoluti su $n$ e scambiando le somme di termini non negativi ottieni $\sum_n |\widehat{fg}(n)| \le \sum_m |\hat f(m)| \sum_k |\hat g(k)|$.
2. $\sum_n |\hat f(n)| = \sum_k k^{-2} < \infty$. Invece $\lVert f \rVert_{H^s}^2 = \sum_k (1 + 4^k)^s k^{-4} \ge \sum_k 4^{ks} k^{-4} = \infty$ per $s > 0$.
:::

::: solution exr:ltwo-bernoulli-parseval
$\lVert g_k \rVert_2^2 = \int_0^1 B_k^2$, e $\sum_{n \ne 0} \frac{(k!)^2}{(2\pi n)^{2k}} = \frac{2 (k!)^2 \zeta(2k)}{(2\pi)^{2k}}$. Per $k = 1$, $\int_0^1 (x - \frac12)^2 \, dx = \frac{1}{12}$ e $\frac{2 \zeta(2)}{4\pi^2} = \frac{1}{12}$. Per $k = 2$, scrivi $B_2^2 = (x^2 - x)^2 + \frac13 (x^2 - x) + \frac{1}{36}$. Poiché $\int_0^1 (x^2 - x)^2 \, dx = \frac{1}{30}$ e $\int_0^1 (x^2 - x) \, dx = -\frac16$, l'integrale vale $\frac{1}{30} - \frac{1}{18} + \frac{1}{36} = \frac{1}{180}$. La formula dà $\frac{8 \zeta(4)}{16 \pi^4} = \frac{1}{180}$.
:::

::: solution exr:ltwo-basel-compute
Il test del pacchetto dà $N (\frac{\pi^2}{6} - s_N) = 0.95166$, $0.99502$, $0.9995$ e $0.9999995$ per $N = 10, 100, 1000, 10^6$, vicini a $1 - \frac{1}{2N}$. Per le maggiorazioni, $\frac{1}{n^2}$ sta tra $\frac{1}{n(n+1)} = \frac1n - \frac{1}{n+1}$ e $\frac{1}{n(n-1)} = \frac{1}{n-1} - \frac1n$, e le somme per $n > N$ si cancellano a catena e valgono $\frac{1}{N+1}$ e $\frac{1}{N}$. Una somma in float64 vicino a $1.64$ ha un errore di circa $10^{-16}$ per ogni addizione. Sommando prima i termini grandi, ogni termine piccolo si somma, arrotondato, a un numero vicino a $1.64$, e $10^6$ arrotondamenti di questo tipo possono raggiungere $10^{-10}$, un errore relativo di $10^{-4}$ su una coda di grandezza $10^{-6}$. Sommando prima i termini piccoli eviti che si perdano dentro una somma già grande.
:::

::: hint exr:ltwo-abel-proof
$A_r f = P_r * f$, e il @cor:fejr-dirichlet-problem dà $A_r f \to f$ in $L^2$. Per $r < 1$ i coefficienti $r^{|n|} \hat f(n)$ sono sommabili, quindi l'energia di $A_r f$ si calcola termine per termine dalla serie uniformemente convergente. Le somme $\sum r^{2|n|} |\hat f(n)|^2$ crescono verso $\sum |\hat f(n)|^2$.
:::

::: hint exr:ltwo-sobolev-holder
Ponendo $A^2 = \lVert f \rVert_{H^s}^2$, la parte bassa è al più $h A (\sum_{|n| \le 1/h} n^2 (1 + n^2)^{-s})^{1/2}$, dell'ordine di $h \cdot h^{s - 3/2}$ poiché $2 - 2s > -1$. La parte alta è al più $2A (\sum_{|n| > 1/h} n^{-2s})^{1/2}$, dell'ordine di $h^{s - 1/2}$.
:::

::: hint exr:ltwo-zygmund
La maggiorazione per blocchi diventa $\sum_{n \in B_j} |\hat f(n)|^2 \le C' h^{1 + \alpha}$ con $h = \pi/2^{j+2}$. Il passaggio di Cauchy-Schwarz dà allora una somma per blocco dell'ordine di $2^{j/2} \cdot 2^{-j(1+\alpha)/2} = 2^{-j\alpha/2}$, una serie geometrica.
:::

::: hint exr:ltwo-herglotz-abel
Per $n = j - k \ge 0$, le coppie con $j - k = n$ danno $\sum_{k \ge 0} r^{n + 2k} = \frac{r^n}{1 - r^2}$. La positività viene dalla forma con $z_j = r^j e^{ij\theta}$, $j \le N$ per $N \to \infty$. Allora $\frac{1}{2\pi} \int f q_r$ definisce funzionali positivi con $\Lambda_r e_{-n} = r^{|n|} c_n$, e il resto della dimostrazione non cambia.
:::

::: hint exr:ltwo-bernstein-modulus
La maggiorazione per blocchi della dimostrazione diventa $\sum_{n \in B_j} |\hat f(n)|^2 \le \frac12 \omega_f(\pi / 2^{j+1})^2$, e $\omega_f(\pi \delta) \le 4 \omega_f(\delta)$.
:::

::: hint exr:ltwo-herglotz-harmonic
Per la parte 2, sviluppa $\frac{e^{i\theta} + z}{e^{i\theta} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-in\theta}$ e integra rispetto a $\mu$ termine per termine. Per la parte 3, una funzione armonica positiva sul disco è la parte reale di una funzione olomorfa, e la parte reale del nucleo è il nucleo di Poisson.
:::
