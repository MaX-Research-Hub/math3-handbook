---
title: Soluzioni
source: content/N8-fourier-analysis/01-fourier-series/solutions.md
source_hash: "0ea7931d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fser-examples
1. $2 \cos \theta = e^{i\theta} + e^{-i\theta}$ e $\sin 2\theta = (e^{2i\theta} - e^{-2i\theta})/(2i)$. Quindi $c_0 = 3$, $c_1 = c_{-1} = 1$, $c_2 = -1/(2i) = i/2$, $c_{-2} = -i/2$ e $c_n = 0$ per $|n| > 2$.
2. Ogni termine $\sin n\pi$ è $0$, quindi la somma è $0$. Il dente di sega periodica salta da $\pi$ a $-\pi$ in $\theta = \pi$, e la serie prende la media dei due valori. Il valore $\pi$ appartiene all'intervallo chiuso $[-\pi, \pi]$, non alla funzione sulla circonferenza.
3. Per l'@eq:fser-orthogonality la media di $u$ è il coefficiente $c_0 e^{0} = c_0$, che non dipende da $t$. In termini dell'equazione: $\frac{d}{dt} \int u \, d\theta = \int u_{\theta\theta} \, d\theta = u_\theta(\pi, t) - u_\theta(-\pi, t) = 0$ per periodicità.
:::

::: answer chk:fser-circle
1. $\theta^2$ e $|\sin \theta|$ hanno valori uguali in $\pm\pi$, quindi si estendono. $e^\theta$ ha $e^{-\pi} \ne e^{\pi}$. $\cos(\theta/2)$ vale $0$ a entrambi gli estremi, quindi si estende a una funzione continua, con un punto angoloso in $\pi$.
2. L'onda quadra ha $|f| = 1$ quasi ovunque, quindi tutte e tre le norme valgono $1$. Per $|\theta|$: $\lVert f \rVert_1 = \frac{1}{2\pi} \cdot \pi^2 = \frac{\pi}{2}$, $\lVert f \rVert_2^2 = \frac{1}{2\pi} \cdot \frac{2\pi^3}{3} = \frac{\pi^2}{3}$, quindi $\lVert f \rVert_2 = \pi/\sqrt3$, e $\lVert f \rVert_\infty = \pi$.
3. $f(\cdot - a)$ e $f$ differiscono su due archi di lunghezza $a$, vicino a $0$ e vicino a $\pi$, e lì $|f(\theta - a) - f(\theta)| = 2$. Quindi $\lVert f(\cdot - a) - f \rVert_1 = \frac{1}{2\pi} \cdot 2a \cdot 2 = 2a/\pi$, che tende a $0$.
:::

::: answer chk:fser-coefficients
1. $\cos \theta = (e_1 + e_{-1})/2$, quindi per la regola di modulazione $\hat g(n) = \frac12 \big( \hat f(n - 1) + \hat f(n + 1) \big)$.
2. $\hat f(0) = \frac{1}{2\pi} \int_0^{2\pi} \theta \, d\theta = \pi$. Per $n \ne 0$, l'integrazione per parti dà $\int_0^{2\pi} \theta e^{-i n \theta} \, d\theta = 2\pi / (-i n)$, quindi $\hat f(n) = i/n$. Il dente di sega di A2 è $(\pi - f)/2$, con coefficienti $0$ e $-i/(2n)$, come nell'@ex:cip-sawtooth.
3. $\theta^2$ è reale, quindi $\hat f(-n) = \overline{\hat f(n)}$, ed è pari, quindi $\hat f(-n) = \hat f(n)$ per la regola di riflessione. Quindi i coefficienti sono reali e $\hat f(-n) = \hat f(n)$. Valgono $2(-1)^n/n^2$ per $n \ne 0$.
:::

::: answer chk:fser-decay
1. $f(\pm\pi) = 0$ e $f'(\theta) = \pi^2 - 3\theta^2$ dà $f'(\pm\pi) = -2\pi^2$, quindi $f$ è di classe $C^1$ su $\mathbb{T}$. $f'$ è continua su $\mathbb{T}$ e di classe $C^1$ a tratti, con $f'' = -6\theta$, cioè $-6$ volte il dente di sega. Per la @prop:fser-decay con $k = 2$, $\hat f(n) = \widehat{f''}(n) / (i n)^2 = -6 (-1)^n i / (n \cdot (-n^2)) = 6 (-1)^n i / n^3$.
2. No. Per $f \in C^2(\mathbb{T})$, la @prop:fser-decay con $k = 2$ dà $\sum n^4 |\hat f(n)|^2 < \infty$. Ma $n^4 / (1 + n^2)^2 \to 1$, quindi questa somma diverge per $1/(1 + n^2)$. La disuguaglianza @eq:fser-decay da sola non decide.
3. $|\theta|$ cala da $\pi$ a $0$ e risale a $\pi$, quindi $V = 2\pi$ e la disuguaglianza è $2/|n|$. I moduli dei veri coefficienti sono $2/(\pi n^2)$ per $n$ dispari e $0$ per $n$ pari con $n \ne 0$. L'ordine della disuguaglianza è troppo grande, poiché l'onda triangolare non ha salti.
:::

::: answer chk:fser-riemann-lebesgue
1. $\hat f(0) = \frac14$, e per $n \ne 0$, $\hat f(n) = \frac{1}{2\pi} \int_0^{\pi/2} e^{-i n \theta} \, d\theta = \frac{1 - e^{-i n \pi/2}}{2\pi i n}$. Il suo modulo è al più $1/(\pi |n|)$, che tende a $0$.
2. Sì: $\int_{-\pi}^{\pi} |\theta|^{-1/2} \, d\theta = 4\sqrt\pi$, quindi $\lVert f \rVert_1 = 2/\sqrt\pi$. Il lemma dà $\hat f(n) \to 0$, anche se $f$ non è limitata e la @eq:fser-decay non si applica.
3. No. Il lemma dà $\hat f(n) \to 0$ per ogni $f \in L^1(\mathbb{T})$.
:::

::: answer chk:fser-convolution
1. $e_m * f = \hat f(m) e_m$. La quadra ha $\hat f(2) = 0$ e $\hat f(1) = 2/(\pi i)$, quindi $e_2 * f = 0$ e $e_1 * f = \frac{2}{\pi i} e_1$.
2. $S_M f$ è il polinomio trigonometrico con coefficienti $\hat f(n)$ per $|n| \le M$ e $0$ altrimenti, per l'@eq:fser-orthogonality. $S_N$ conserva i coefficienti con $|n| \le N$. Resta $\hat f(n)$ per $|n| \le \min(N, M)$, cioè $S_{\min(N, M)} f$.
3. $\widehat{f * f}(n) = \hat f(n)^2$, che vale $(2/(\pi i n))^2 = -4/(\pi^2 n^2)$ per $n$ dispari e $0$ per $n$ pari, incluso $n = 0$. La triangolare ha $\pi/2$ in $0$ e $-2/(\pi n^2)$ negli $n$ dispari. Quindi $f * f$ e $\frac{2}{\pi} |\theta| - 1$ hanno gli stessi coefficienti. Entrambi sono continui (per la parte 4 del @thm:fser-convolution per $f * f$), quindi per il @thm:fser-uniqueness $f * f = \frac{2}{\pi} |\theta| - 1$ ovunque. Per $\theta = 0$ entrambi i membri valgono $-1$.
:::

::: answer chk:fser-partial-sums
1. Per $x = \pi$, $\sum (-1)^k / k^2 = -\pi^2/12$. Quindi $\sum (-1)^{k+1} / k^2 = \pi^2/12$.
2. Dai valori: $|\hat f(n)| = 2/(\pi |n|)$ per $n$ dispari, e $\sum_{k \text{ dispari}} 1/k$ diverge. Dal salto: se i coefficienti fossero sommabili, il @thm:fser-absolute-convergence direbbe che $f$ è uguale quasi ovunque a una funzione continua. Una funzione uguale a $-1$ su $(-\pi, 0)$ e a $1$ su $(0, \pi)$ non lo è.
3. $\theta^2$ ha $2(-1)^n/n^2$, sommabile. $|\sin \theta|$ ha $-2/(\pi(n^2 - 1))$ per $n$ pari, sommabile (@exr:fser-abs-sine). Il dente di sega ha $(-1)^n i/n$, non sommabile, e ha un salto.
:::

## Esercizi

::: solution exr:fser-de-moivre
$\cos \theta = (e^{i\theta} + e^{-i\theta})/2$ e $\sin \theta = (e^{i\theta} - e^{-i\theta})/(2i)$. Allora $\cos^2 \theta = \frac14 e^{2i\theta} + \frac12 + \frac14 e^{-2i\theta}$, con coefficienti $\frac14$ in $\pm 2$ e $\frac12$ in $0$. Elevando al cubo,
$$ \sin^3 \theta = \frac{e^{3i\theta} - 3 e^{i\theta} + 3 e^{-i\theta} - e^{-3i\theta}}{(2i)^3} , $$
e $1/(2i)^3 = i/8$. I coefficienti sono $c_3 = i/8$, $c_1 = -3i/8$, $c_{-1} = 3i/8$ e $c_{-3} = -i/8$. La funzione $\frac34 \sin \theta - \frac14 \sin 3\theta$ ha $\frac34 \cdot \frac{1}{2i} = -\frac{3i}{8}$ in $1$ e $-\frac14 \cdot \frac{1}{2i} = \frac{i}{8}$ in $3$, e i coniugati in $-1$ e $-3$. I due polinomi trigonometrici hanno gli stessi coefficienti, quindi sono uguali.
:::

::: solution exr:fser-pulse
1. $\hat f(0) = \frac{1}{2\pi} \cdot 2a = a/\pi$. Per $n \ne 0$,
$$ \hat f(n) = \frac{1}{2\pi} \int_{-a}^{a} e^{-i n \theta} \, d\theta = \frac{1}{2\pi} \cdot \frac{e^{-i n a} - e^{i n a}}{-i n} = \frac{\sin n a}{\pi n} . $$
2. $\mathbf{1}_{[0, \pi]}(\theta) = p(\theta - \pi/2)$, dove $p$ è l'impulso con $a = \pi/2$. Per la regola di traslazione i suoi coefficienti sono $\frac12$ in $0$ e $e^{-i n \pi/2} \sin(n\pi/2)/(\pi n)$ per $n \ne 0$. L'onda quadra $2 \cdot \mathbf{1}_{[0, \pi]} - 1$ ha $2 \cdot \frac12 - 1 = 0$ in $0$ e $2 e^{-i n \pi/2} \sin(n\pi/2)/(\pi n)$ per $n \ne 0$. Questo vale $0$ per $n$ pari. Per $n = 2m + 1$ si ha $e^{-i n \pi/2} = (-i)^n = (-1)^m (-i)$ e $\sin(n\pi/2) = (-1)^m$, quindi il prodotto è $-i$. Il coefficiente è $-2i/(\pi n) = 2/(\pi i n)$, come nell'@ex:fser-three-waves.
:::

::: solution exr:fser-exponential
1. Poiché $e^{\pm i n \pi} = (-1)^n$,
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{(a - i n)\theta} \, d\theta = \frac{1}{2\pi} \cdot \frac{(-1)^n (e^{a\pi} - e^{-a\pi})}{a - i n} = \frac{(-1)^n \sinh(a\pi)}{\pi (a - i n)} . $$
2. $f$ è di classe $C^1$ su $[-\pi, \pi]$ con un salto in $t_1 = \pi$, $J = f(-\pi^+) - f(\pi^-) = e^{-a\pi} - e^{a\pi} = -2 \sinh(a\pi)$. Poiché $f' = a f$, l'integrale nell'@eq:fser-jumps vale $2\pi a \hat f(n)$. Quindi per $n \ne 0$
$$ 2\pi \hat f(n) = \frac{1}{i n} \big( -2 \sinh(a\pi) (-1)^n + 2\pi a \hat f(n) \big) . $$
Moltiplica per $i n$ e raccogli: $2\pi \hat f(n) (i n - a) = -2 (-1)^n \sinh(a\pi)$, che è la parte 1. Per $n = 0$ la parte 1 è un integrale diretto.
3. Nella parte 2 il termine integrale $2\pi a \hat f(n)$ tende a $0$, quindi $|n \hat f(n)| \to |J|/(2\pi) = \sinh(|a|\pi)/\pi \ne 0$. Il salto impone l'ordine $1/|n|$. Lo mostra anche la parte 1: $|\hat f(n)| = \sinh(|a|\pi) / (\pi \sqrt{a^2 + n^2})$.
:::

::: solution exr:fser-trig-poly
1. Per l'@eq:fser-orthogonality, $\hat P(n) = \sum_{|m| \le N} c_m \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m \theta} e^{-i n \theta} \, d\theta$, che vale $c_n$ se $|n| \le N$ e $0$ altrimenti. Per $M \ge N$, $S_M P = \sum_{|n| \le M} \hat P(n) e_n = \sum_{|n| \le N} c_n e_n = P$.
2. $\overline{P} = \sum \overline{c_n} e_{-n} = \sum \overline{c_{-n}} e_n$. Per la parte 1 due polinomi trigonometrici sono uguali se e solo se i loro coefficienti coincidono. Quindi $P = \overline{P}$ se e solo se $c_n = \overline{c_{-n}}$ per ogni $n$.
:::

::: solution exr:fser-lean
`fourierCoeff_fourier` enuncia la prima affermazione per ogni periodo $T > 0$ per cui esiste un'istanza `Fact (0 < T)`. Con questa importazione Lean non trova l'istanza per $T = 2\pi$, quindi il file la dà con `Real.two_pi_pos`. La seconda affermazione calcola `Pi.single n 1` in $m \ne n$ con `Pi.single_eq_of_ne`.

```lean
import Mathlib.Analysis.Fourier.AddCircle

open scoped Real

instance : Fact (0 < 2 * π) := ⟨Real.two_pi_pos⟩

example (n : ℤ) :
    fourierCoeff (T := 2 * π) (fourier n) = Pi.single n 1 :=
  fourierCoeff_fourier n

example (n m : ℤ) (h : m ≠ n) :
    fourierCoeff (T := 2 * π) (fourier n) m = 0 := by
  rw [fourierCoeff_fourier]
  exact Pi.single_eq_of_ne h 1
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:fser-translate-modulate
1. $f(\theta + a) = f(\theta - (-a))$, quindi i suoi coefficienti sono $e^{i n a} \hat f(n)$.
2. Per la parte 1, $g(\theta) = f(\theta + \pi)$ ha $\hat g(n) = (-1)^n \hat f(n)$. Se $g = -f$ quasi ovunque, allora $(-1)^n \hat f(n) = -\hat f(n)$, quindi $\hat f(n) = 0$ per $n$ pari. Viceversa, se $\hat f(n) = 0$ per $n$ pari, allora $\hat g(n) = -\hat f(n)$ per ogni $n$, e $g = -f$ quasi ovunque per il @thm:fser-uniqueness. Per l'onda quadra, $\operatorname{sign}(\theta + \pi) = 1 = -\operatorname{sign} \theta$ per $\theta \in (-\pi, 0)$, e lo stesso vale su $(0, \pi)$. I suoi coefficienti pari sono $0$.
3. $\cos k\theta = (e_k + e_{-k})/2$ e $\sin k\theta = (e_k - e_{-k})/(2i)$. Per la regola di modulazione, $f \cos k\theta$ ha $\frac12 \big( \hat f(n - k) + \hat f(n + k) \big)$ e $f \sin k\theta$ ha $\frac{1}{2i} \big( \hat f(n - k) - \hat f(n + k) \big)$.
:::

::: solution exr:fser-real-even
Se $f$ è reale quasi ovunque, allora $f = \overline{f}$, e la regola di coniugio dà $\hat f(n) = \overline{\hat f(-n)}$. Viceversa, se $\hat f(-n) = \overline{\hat f(n)}$ per ogni $n$, allora $\overline{f}$ ha i coefficienti $\overline{\hat f(-n)} = \hat f(n)$. Quindi $f - \overline{f}$ ha tutti i coefficienti nulli, e $f = \overline{f}$ quasi ovunque per il @thm:fser-uniqueness.

Se $f$ è pari, la regola di riflessione dà $\hat f(n) = \hat f(-n)$. Viceversa, se $\hat f(-n) = \hat f(n)$, allora $g(\theta) = f(-\theta)$ ha $\hat g(n) = \hat f(-n) = \hat f(n)$, e $g = f$ quasi ovunque per il @thm:fser-uniqueness. In entrambi gli enunciati la metà «se» richiede l'unicità; la metà «solo se» è un cambio di variabile.
:::

::: solution exr:fser-abs-sine
1. $f$ è pari, quindi $\hat f(n) = \frac{1}{\pi} \int_0^\pi \sin\theta \cos n\theta \, d\theta$, e $\sin \theta \cos n\theta = \frac12 \big( \sin(1 + n)\theta + \sin(1 - n)\theta \big)$. Per $k \ne 0$, $\int_0^\pi \sin k\theta \, d\theta = (1 - (-1)^k)/k$. Per $n$ pari entrambi $1 \pm n$ sono dispari, e
$$ \hat f(n) = \frac{1}{\pi} \Big( \frac{1}{1 + n} + \frac{1}{1 - n} \Big) = \frac{2}{\pi (1 - n^2)} = -\frac{2}{\pi (n^2 - 1)} . $$
Per $n = 0$ ottieni $2/\pi$. Per $n$ dispari entrambi $1 \pm n$ sono pari, e ogni integrale è $0$; per $n = \pm 1$ uno di essi è $\int_0^\pi \sin 0 = 0$.
2. $f$ è continua su $\mathbb{T}$, e $\sum_{n \text{ pari}} 2/(\pi |n^2 - 1|) < \infty$. Per il @thm:fser-absolute-convergence, $S_N f \to f$ uniformemente. I termini in $n = \pm 2m$ si combinano in $2 \hat f(2m) \cos 2m\theta = -\frac{4}{\pi} \frac{\cos 2m\theta}{4m^2 - 1}$.
3. Per $\theta = 0$: $0 = \frac{2}{\pi} - \frac{4}{\pi} \sum_{m \ge 1} \frac{1}{4m^2 - 1}$, quindi la somma è $\frac12$. Con una somma a cancellazione, $\frac{1}{4m^2 - 1} = \frac12 \big( \frac{1}{2m - 1} - \frac{1}{2m + 1} \big)$, e le somme parziali $\frac12 \big( 1 - \frac{1}{2M + 1} \big)$ tendono a $\frac12$.
:::

::: solution exr:fser-sawtooth-leibniz
1. I coefficienti $(-1)^n i/n$ hanno $\sum 1/|n| = \infty$. Infatti nessun teorema può dare la convergenza uniforme: le somme parziali sono continue, mentre il dente di sega su $\mathbb{T}$ presenta un salto in $\pi$.
2. In $\theta = \pi/2$ il termine $\sin(n\pi/2)$ vale $0$ per $n$ pari e $(-1)^m$ per $n = 2m + 1$, dove $(-1)^{n+1} = 1$. Quindi le somme parziali di $2 \sum (-1)^{n+1} \sin(n\pi/2)/n$ sono il doppio di quelle di $1 - \frac13 + \frac15 - \dots$ e tendono a $\pi/2$. La serie di Leibniz ha somma $\pi/4$.
:::

::: solution exr:fser-sine-cubes
1. La serie @eq:fser-cosine-series converge uniformemente su $[0, 2\pi]$ per il criterio di Weierstrass con $\sum 1/k^2$. Per il @thm:uniform-limit-integral possiamo integrarla termine a termine su $[0, x]$, e $\int_0^x \cos k t \, dt = \sin(k x)/k$. L'integrale del secondo membro è $\frac{\pi^2 x}{6} - \frac{\pi x^2}{4} + \frac{x^3}{12}$.
2. Per $x = \pi$ il primo membro è $0$, e il secondo è $\pi^3 \big( \frac16 - \frac14 + \frac{1}{12} \big) = 0$.
3. Per $x = \pi/2$, $\sin(k\pi/2)$ vale $0$ per $k$ pari e $(-1)^m$ per $k = 2m + 1$. Il secondo membro è $\frac{\pi^3}{12} - \frac{\pi^3}{16} + \frac{\pi^3}{96} = \frac{(8 - 6 + 1)\pi^3}{96} = \frac{\pi^3}{32} \approx 0.9689$.
:::

::: solution exr:fser-poisson-convolution
Per la parte 2 del @thm:fser-convolution e la @prop:fser-poisson-coefficients, $\widehat{P_r * P_s}(n) = r^{|n|} s^{|n|} = (rs)^{|n|} = \hat P_{rs}(n)$. Quindi $P_r * P_s = P_{rs}$ quasi ovunque per il @thm:fser-uniqueness. Entrambi i membri sono continui: $P_{rs}$ per la sua forma chiusa, e $P_r * P_s$ per la parte 4, poiché $P_s$ è limitata. Due funzioni continue diverse in un punto sono diverse su un arco aperto, che ha misura positiva. Quindi coincidono ovunque.

Per $g \in L^1(\mathbb{T})$ sia $P_s * (P_r * g)$ sia $P_{rs} * g$ hanno coefficienti $s^{|n|} r^{|n|} \hat g(n) = (rs)^{|n|} \hat g(n)$. Sono uguali quasi ovunque per il @thm:fser-uniqueness, e ovunque poiché entrambi sono continui per la parte 4 (con la parte 3, che permette di mettere il fattore limitato al secondo posto).
:::

::: solution exr:fser-dft-square
1. Con $\theta_j = 2\pi j/M$, i campioni sono $0$ per $j = 0$ e $j = M/2$, $1$ per $1 \le j < M/2$ e $-1$ per $M/2 < j < M$. Poni $z = e^{-2\pi i n/M}$, così $z^{M/2} = (-1)^n$. Traslando il secondo intervallo di $M/2$,
$$ c_n = \frac{1}{M} \big( 1 - (-1)^n \big) \sum_{j = 1}^{M/2 - 1} z^j . $$
Questo vale $0$ per $n$ pari. Per $n$ dispari, $z \ne 1$ e $z^{M/2} = -1$, quindi la somma geometrica è $(z - z^{M/2})/(1 - z) = (1 + z)/(1 - z)$. Con $z = e^{-i\alpha}$ e $\alpha = 2\pi n/M$,
$$ \frac{1 + z}{1 - z} = \frac{e^{i\alpha/2} + e^{-i\alpha/2}}{e^{i\alpha/2} - e^{-i\alpha/2}} = -i \cot \frac{\alpha}{2} , $$
quindi $c_n = -\frac{2i}{M} \cot \frac{\pi n}{M}$. L'onda quadra ha $\hat f(n) = 2/(\pi i n) = -2i/(\pi n)$.
2. Con $x = \pi n/M$, $\frac{2}{M} \cot x = \frac{2}{\pi n} - \frac{2\pi n}{3 M^2} + O(n^3/M^4)$. Quindi $c_n - \hat f(n) = \frac{2\pi i n}{3 M^2} + O(n^3/M^4)$, di ordine circa $2\pi |n| / (3 M^2)$.
3. Il test trova l'errore massimo $9.8 \cdot 10^{-5}$ in $n = \pm 49$, il più grande valore dispari di $|n| \le 50$. La parte 2 dà $2\pi \cdot 49 / (3 \cdot 1024^2) \approx 9.79 \cdot 10^{-5}$. L'errore cresce linearmente in $n$: è l'errore della formula dei trapezi in una discontinuità.
:::

::: solution exr:fser-riemann-lebesgue-translation
1. Per la regola di traslazione, $g(\theta) = f(\theta - \pi/n)$ ha $\hat g(n) = e^{-i n \pi/n} \hat f(n) = -\hat f(n)$. Quindi $\hat f(n) - \hat g(n) = 2 \hat f(n)$, e il primo membro è il coefficiente di $f - g$ in $n$, che è l'integrale indicato.
2. Per l'@eq:fser-coefficient-bound applicata a $f - g$, si ha $2 |\hat f(n)| \le \lVert f - f(\cdot - \pi/n) \rVert_1$. Quando $|n| \to \infty$, $\pi/n \to 0$, e per il @lem:fser-translation con $p = 1$ il secondo membro tende a $0$.
3. $|f(\theta) - f(\theta - \pi/n)| \le C (\pi/|n|)^\alpha$ per ogni $\theta$. Quindi $\lVert f - f(\cdot - \pi/n) \rVert_1 \le C (\pi/|n|)^\alpha$, e la parte 2 dà $|\hat f(n)| \le \frac{C}{2} (\pi/|n|)^\alpha$.
:::

::: solution exr:fser-convolution-proof
1. Fissa $\theta$ dove l'@eq:fser-convolution converge assolutamente e poni $\psi = \theta - \varphi$. Il nuovo intervallo $[\theta - \pi, \theta + \pi]$ ha lunghezza $2\pi$, quindi per l'@eq:fser-shift
$$ (f * g)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\psi) \, g(\theta - \psi) \, d\psi = (g * f)(\theta) . $$
2. Per il teorema di Tonelli e l'@eq:fser-shift,
$$ \frac{1}{(2\pi)^3} \int \int \int |f(\theta - \varphi - \psi)| \, |g(\psi)| \, |k(\varphi)| \, d\psi \, d\varphi \, d\theta = \lVert f \rVert_1 \lVert g \rVert_1 \lVert k \rVert_1 < \infty . $$
Quindi per quasi ogni $\theta$ la funzione $(\psi, \varphi) \mapsto f(\theta - \varphi - \psi) g(\psi) k(\varphi)$ è integrabile. Per questi $\theta$, la parte 1 del teorema dà $f * g \in L^1(\mathbb{T})$, e
$$ \big( (f * g) * k \big)(\theta) = \frac{1}{(2\pi)^2} \int \int f(\theta - \varphi - \psi) g(\psi) k(\varphi) \, d\psi \, d\varphi . $$
Nell'integrale interno poni $\chi = \psi + \varphi$ e usa l'@eq:fser-shift. Allora il teorema di Fubini scambia l'ordine:
$$ \frac{1}{(2\pi)^2} \int f(\theta - \chi) \int g(\chi - \varphi) k(\varphi) \, d\varphi \, d\chi = \frac{1}{2\pi} \int f(\theta - \chi) (g * k)(\chi) \, d\chi = \big( f * (g * k) \big)(\theta) . $$
3. Per ogni $\theta$, $|f(\theta - \varphi) g(\varphi)| \le \lVert g \rVert_\infty |f(\theta - \varphi)|$ per quasi ogni $\varphi$, e $\frac{1}{2\pi} \int |f(\theta - \varphi)| \, d\varphi = \lVert f \rVert_1$ per l'@eq:fser-shift. Quindi l'integrale converge e $|(f * g)(\theta)| \le \lVert f \rVert_1 \lVert g \rVert_\infty$. Inoltre,
$$ |(f * g)(\theta) - (f * g)(\theta')| \le \frac{\lVert g \rVert_\infty}{2\pi} \int_{-\pi}^{\pi} |f(\theta - \varphi) - f(\theta' - \varphi)| \, d\varphi . $$
Con $u = \theta' - \varphi$ la funzione integranda è $|f(u + (\theta - \theta')) - f(u)|$, quindi il secondo membro è $\lVert f(\cdot + (\theta - \theta')) - f \rVert_1 \lVert g \rVert_\infty$. Per $\theta' \to \theta$ tende a $0$ per il @lem:fser-translation.
4. Per $p = 1$ questa è la parte 1 e per $p = \infty$ è la parte 3. Sia $1 < p < \infty$ e sia $\mu$ la misura $|f(\varphi)| \, d\varphi / 2\pi$, di massa $\lVert f \rVert_1$. Per la parte 3 del teorema $|(f * g)(\theta)| \le \int |g(\theta - \varphi)| \, d\mu(\varphi)$, e per la disuguaglianza di Hölder con $1$ e $|g(\theta - \cdot)|$,
$$ |(f * g)(\theta)|^p \le \lVert f \rVert_1^{p - 1} \int |g(\theta - \varphi)|^p \, d\mu(\varphi) . $$
Integra in $\theta$ con $d\theta/2\pi$ e usa il teorema di Tonelli e l'@eq:fser-shift: $\lVert f * g \rVert_p^p \le \lVert f \rVert_1^{p - 1} \lVert g \rVert_p^p \lVert f \rVert_1$.
:::

::: solution exr:fser-bv-proof
1. Come nella dimostrazione, $R = \sum_{k = 1}^{K} f_k (E_k - E_{k-1})$ con $E_0 = E_K$. Allora
$$ R = \sum_{k = 1}^{K} f_k E_k - \sum_{k = 0}^{K - 1} f_{k+1} E_k = \sum_{k = 1}^{K} f_k E_k - \sum_{k = 1}^{K} f_{k+1} E_k , $$
poiché il termine $f_1 E_0$ è uguale a $f_{K+1} E_K$. Quindi $|R| \le \frac{1}{|n|} \sum_{k = 1}^{K} |f_k - f_{k+1}|$. L'ultimo termine è $|f(\pi) - f(\theta_1)| = |f(-\pi) - f(\theta_1)|$, quindi la somma è quella della partizione $-\pi < \theta_1 < \dots < \theta_K = \pi$ ed è al più $W$. La stima con la somma di Riemann della dimostrazione non cambia, e $2\pi |\hat f(n)| \le W/|n|$.
2. Con $f(0) = f(\pm\pi) = 0$, la variazione è $1 + 2 + 1 = 4$: da $0$ a $-1$ in $-\pi$, da $-1$ a $1$ passando per $0$, e da $1$ a $0$ in $\pi$. Quindi $W/(2\pi |n|) = 2/(\pi |n|)$, che è $|\hat f(n)|$ per $n$ dispari.
3. Sia $\tilde g = g$ su $[-\pi, \pi)$ e $\tilde g(\pi) = g(-\pi)$. Ha gli stessi coefficienti di $g$. In una somma di variazione di $\tilde g$ per una partizione di $[-\pi, \pi]$ cambia solo l'ultimo termine, al più di $|g(\pi) - g(-\pi)| \le V$. Quindi $\tilde g$ ha variazione $W \le 2V$, e la parte 1 dà $|\hat g(n)| \le 2V/(2\pi |n|) = V/(\pi |n|)$.
:::

::: solution exr:fser-odd-fourth
1. Con $u = x - \pi$, $g = \frac{u^2}{4} - \frac{\pi^2}{12}$ per $|u| \le \pi$. Allora
$$ \int_{-\pi}^{\pi} \Big( \frac{u^4}{16} - \frac{\pi^2 u^2}{24} + \frac{\pi^4}{144} \Big) du = 2\pi^5 \Big( \frac{1}{80} - \frac{1}{72} + \frac{1}{144} \Big) = \frac{2\pi^5}{180} , $$
quindi $\lVert g \rVert_2^2 = \pi^4/180$. I coefficienti sono $0$ in $0$ e $1/(2n^2)$ negli altri casi, e il @thm:hilb-parseval dà $\pi^4/180 = \sum_{n \ne 0} \frac{1}{4 n^4} = \frac12 \sum_{n \ge 1} \frac{1}{n^4}$. Quindi $\sum 1/n^4 = \pi^4/90$, il valore dell'@exr:hilb-basel-four.
2. I termini pari danno $\sum 1/(2m)^4 = \frac{1}{16} \cdot \frac{\pi^4}{90}$, quindi i termini dispari danno $\frac{15}{16} \cdot \frac{\pi^4}{90} = \frac{\pi^4}{96}$.
3. $\lVert |\theta| \rVert_2^2 = \pi^2/3$ (@chk:fser-circle). I coefficienti sono $\pi/2$ in $0$ e $-2/(\pi k^2)$ per $k$ dispari. L'identità di Parseval dà $\frac{\pi^2}{3} = \frac{\pi^2}{4} + 2 \sum_{k \text{ dispari}, k > 0} \frac{4}{\pi^2 k^4}$, quindi $\sum_{k \text{ dispari}} 1/k^4 = \frac{\pi^2}{12} \cdot \frac{\pi^2}{8} = \frac{\pi^4}{96}$.
:::

::: solution exr:fser-heat-ring
1. Una derivata di ordine $j$ in $\theta$ e $l$ in $t$ moltiplica il termine $n$ per $(i n)^j (-n^2)^l$. Per $t \ge t_0$ il suo modulo è al più $\lVert f \rVert_1 |n|^{j + 2l} e^{-n^2 t_0}$, per l'@eq:fser-coefficient-bound. Queste maggiorazioni sono sommabili, poiché $|n|^{m} e^{-n^2 t_0} \le C_m e^{-|n| t_0}$ per una costante $C_m$. Per il criterio di Weierstrass tutte queste serie convergono uniformemente e, per il @thm:uniform-limit-derivative, applicato alla parte reale e a quella immaginaria, sono le derivate di $u$. Ogni termine risolve l'@eq:fser-heat, quindi anche $u$.
2. $|u(\theta, t) - \hat f(0)| \le \sum_{n \ne 0} \lVert f \rVert_1 e^{-n^2 t} \le 2 \lVert f \rVert_1 \sum_{n \ge 1} e^{-n t} = 2 \lVert f \rVert_1 \frac{e^{-t}}{1 - e^{-t}}$, poiché $n^2 \ge n$. Questa quantità tende a $0$ per $t \to \infty$.
3. Per l'@eq:fser-three-waves, $\operatorname{sign}(y + \frac{\pi}{2}) \sim \frac{4}{\pi} \sum_{k \text{ dispari}} \frac{\sin(k y + k\pi/2)}{k}$. Per $k = 2m + 1$, $\sin(k y + k\pi/2) = (-1)^m \cos k y$. Quindi il primo membro di Fourier è $\frac{\pi}{4}$ volte la serie di $h(y) = \operatorname{sign}(y + \frac{\pi}{2})$, prolungata con periodo $2\pi$. Su $[-\pi, \pi]$, $h = 1$ per $|y| < \frac{\pi}{2}$ e $h = -1$ per $\frac{\pi}{2} < |y| \le \pi$. La serie rappresenta $\frac{\pi}{4}$ per $|y| < \frac{\pi}{2}$ e $-\frac{\pi}{4}$ per $\frac{\pi}{2} < |y| \le \pi$, ed è $0$ in $y = \pm\frac{\pi}{2}$.
:::

::: solution exr:fser-riemann-lemma
1. $I_j$ ha lunghezza $2\pi/n$, un periodo completo di $\cos n\theta$, quindi $\int_{I_j} \cos n\theta \, d\theta = 0$. Allora
$$ \Big| \int_{I_j} f(\theta) \cos n\theta \, d\theta \Big| = \Big| \int_{I_j} \big( f(\theta) - m_j \big) \cos n\theta \, d\theta \Big| \le \int_{I_j} (f - m_j) \le (M_j - m_j) \frac{2\pi}{n} . $$
Somma su $j$.
2. Sia $\varepsilon > 0$, $B = \sup |f|$ e per il @thm:riemann-criterion sia $P$ una partizione con $k$ punti tale che $U(f, P) - L(f, P) < \varepsilon$. Gli intervalli $I_j$ che non contengono alcun punto di $P$ nel loro interno sono contenuti in intervalli di $P$. Su ognuno di questi $I_j$ l'oscillazione $M_j - m_j$ è al più quella dell'intervallo di $P$ che lo contiene. Quindi questi $I_j$ contribuiscono al più con $\varepsilon$ alla somma della parte 1. Al più $k$ intervalli $I_j$ contengono un punto di $P$ nel loro interno, e contribuiscono al più con $k \cdot 2B \cdot 2\pi/n$. Quindi la somma è minore di $2\varepsilon$ per $n$ abbastanza grande. Lo stesso ragionamento vale per $\sin n\theta$, perché anche il suo integrale su $I_j$ è $0$.
3. $|\theta|^{-1/2}$ non è limitata intorno a $0$, quindi $M_j = \infty$ sull'intervallo contenente $0$ e la stima della parte 1 è infinita. La funzione non è integrabile secondo Riemann, ha solo un integrale improprio. La dimostrazione del @thm:fser-riemann-lebesgue richiede solo $f \in L^1(\mathbb{T})$: approssima $f$ in $L^1$ con funzioni a gradini, e $|\hat f(n) - \hat g(n)| \le \lVert f - g \rVert_1$ controlla il resto.
:::
