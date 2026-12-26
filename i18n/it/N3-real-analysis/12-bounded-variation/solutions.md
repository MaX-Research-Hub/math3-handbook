---
title: Soluzioni
source: content/N3-real-analysis/12-bounded-variation/solutions.md
source_hash: "b863bf85"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bv-variation
1. La funzione decresce da $1$ a $0$ su $[-1, 0]$ e cresce da $0$ a $4$ su $[0, 2]$. Per la @prop:bv-additive, $V_{-1}^{2}(f) = 1 + 4 = 5$.
2. Ogni partizione dà $V(f, P) = 1$, quindi $V_0^2(f) = 1$. Per $g$, una partizione che contiene $1$ dà $|3 - 0| + |1 - 3| = 5$. Aggiungere il punto $1$ non rende $V(g, P)$ più piccola, quindi $V_0^2(g) = 5$.
3. Se $f$ è costante, ogni somma è $0$. Se $V_a^b(f) = 0$, la partizione $\{a, x, b\}$ dà $|f(x) - f(a)| \le 0$ per ogni $x$.
:::

::: answer chk:bv-jordan
1. La funzione cala di $2$ su $[0, \pi]$ e cresce di $2$ su $[\pi, 2\pi]$. Quindi $v = 1 - \cos x$ su $[0, \pi]$ e $v = 3 + \cos x$ su $[\pi, 2\pi]$. Allora l'@eq:bv-jordan dà $p = 0$ e $n = 1 - \cos x$ su $[0, \pi]$, e $p = 1 + \cos x$ e $n = 2$ su $[\pi, 2\pi]$.
2. Un modo è $g = x^2$ e $h = 2x$, entrambi crescenti su $[0, 3]$. La decomposizione di Jordan è un'altra: $p = 0$ su $[0, 1]$ e $p = (x - 1)^2$ su $[1, 3]$, e $n = 2x - x^2$ su $[0, 1]$ e $n = 1$ su $[1, 3]$.
3. La funzione variazione è $v = 0$ su $[0, 1)$ e $v = 1$ su $[1, 2]$. Sia $v$ sia $f$ hanno un salto in $1$, come afferma la @prop:bv-variation-continuous.
:::

::: answer chk:bv-jumps
1. La funzione salta di $1$ in $1$, in $2$ e in $3$, dove $f(3^+) = f(3) = 6$ e $f(3^-) = 5$. La funzione dei salti è $J = \lfloor x \rfloor$ e la parte continua è $x$.
2. Le cifre di $\frac14$ sono $0, 2, 0, 2, \dots$, quindi il punto 3 della @prop:bv-cantor-function dà $c(\frac14) = \sum_{k \ge 1} 2^{-2k} = \frac13$.
3. Sia $d(x) = 1 - c(1 - x)$. Allora $d \in F$. Per $x \le \frac13$ si ha $1 - x \ge \frac23$, e l'@eq:bv-cantor-equation dà $d(x) = 1 - \frac12 - \frac12 c(1 - 3x) = \frac12 d(3x)$. Gli altri due casi sono analoghi, quindi $T d = d$, e $d = c$ poiché il punto fisso è unico.
:::

::: answer chk:bv-stieltjes
1. Per la @prop:bv-step-integrator l'integrale è $1 \cdot 1 = 1$.
2. Per la @prop:bv-smooth-integrator, $\int_0^{\pi/2} \cos^2 x \, dx = \frac{\pi}{4}$.
3. Ogni somma è $\sum \Delta \alpha_i = \alpha(b) - \alpha(a)$. Questo vale per ogni $\alpha$, crescente o no.
:::

::: answer chk:bv-existence
1. Per l'@eq:bv-parts si ha $\int_0^3 \lfloor x \rfloor \, dx = 3 \cdot 3 - 0 - \int_0^3 x \, d\lfloor x \rfloor = 9 - 6 = 3$, che è $0 + 1 + 2$.
2. Per il punto 1 della @prop:bv-rs-bound, l'integrale è al più $\lVert \sin(e^x) \rVert_\infty V_0^1(\alpha) \le 1 \cdot 2$.
3. Su $[-1, 0]$ l'integratore è $-x$, e su $[0, 1]$ è $x$. Quindi l'integrale è $\int_{-1}^0 (-x) \, dx + \int_0^1 x \, dx = 1$. Per parti, è $1 \cdot 1 - (-1) \cdot 1 - \int_{-1}^1 |x| \, dx = 2 - 1 = 1$.
:::

::: answer chk:bv-uses
1. $F(x) = 0$ per $x < 1$, $F(x) = k/6$ per $k \le x < k + 1$ con $k = 1, \dots, 5$, e $F(x) = 1$ per $x \ge 6$. Per la @prop:bv-step-integrator, $\int_0^6 x \, dF = (1 + 2 + \dots + 6)/6 = \frac72$.
2. Qui $A(x) = 1$ quando $\lfloor x \rfloor$ è dispari e $A(x) = 0$ quando è pari, e $f'(x) = -1/x^2$. Quindi l'@eq:bv-abel dà $\sum_{n = 1}^N (-1)^{n+1}/n = A(N)/N + \int_1^N A(x)/x^2 \, dx$, e $0 \le A(N)/N \le 1/N$.
3. Il primo membro è $\frac12$, mentre il secondo è $0 \cdot \xi + 1 \cdot (1 - \xi)$. Quindi $\xi = \frac12$.
:::

::: answer chk:bv-riesz
1. Prendiamo $\alpha(0) = 0$, $\alpha(t) = 1 + t$ per $0 < t < 1$ e $\alpha(t) = t - 1$ per $1 \le t \le 2$. Il salto di $1$ in $0$ dà $f(0)$, il salto di $-2$ in $1$ dà $-2 f(1)$ e la pendenza $1$ dà $\int_0^2 f$. Quindi $\lVert \Lambda \rVert \le V_0^2(\alpha) = 1 + 2 + 2 = 5$. Sia $f_k = 1$ tranne che su $[1 - 1/k, 1 + 1/k]$, dove cala linearmente a $-1$ in $1$ e risale. Allora $\lVert f_k \rVert_\infty = 1$ e $\Lambda(f_k) \ge 5 - 2/k$. Quindi $\lVert \Lambda \rVert = 5$.
2. Per $t > a$ si ha $h_{t, n}(a) = 1$. Quindi $\alpha(a) = 0$ e $\alpha(t) = 1$ per $a < t \le b$: un salto di ampiezza $1$ in $a$.
3. La linearità è la linearità della derivata. Sia $f_n(x) = \sin(n x)/n$. Allora $\lVert f_n \rVert_\infty \le 1/n$ e $f_n'(0) = 1$, quindi non vale nessuna disuguaglianza del tipo $|f'(0)| \le C \lVert f \rVert_\infty$.
:::

## Esercizi

::: solution exr:bv-variations
1. La derivata $\cos x - \sin x$ si annulla in $\frac{\pi}{4}$ e $\frac{5\pi}{4}$. La funzione cresce da $1$ a $\sqrt2$, decresce fino a $-\sqrt2$ e cresce fino a $1$. Quindi $V = (\sqrt2 - 1) + 2\sqrt2 + (1 + \sqrt2) = 4\sqrt2$.
2. Su ogni $[k, k + 1)$ cresce di $1$, e in $1$, $2$ e $3$ cala di $1$. Quindi $V = 6$.
3. La partizione $\{-1, 0, 1\}$ dà $2$, e la funzione è crescente con $f(1) - f(-1) = 2$. Quindi $V = 2$.
4. Scegliamo una partizione in $m$ pezzi con estremi alternativamente razionali e irrazionali. Allora $V(f, P) = m$, quindi $V = \infty$.
5. Poiché $f \ge 0$, ogni termine soddisfa $|f(x_i) - f(x_{i-1})| \le f(x_i) + f(x_{i-1})$. Quindi $V(f, P) \le f(0) + f(1) + 2 \sum_{0 < i < m} f(x_i) \le 1 + 2 \sum_{n \ge 2} n^{-2}$. Le partizioni che pongono un punto irrazionale tra $\frac1{n+1}$ e $\frac1n$ per ogni $n < N$, e $0$ prima di $\frac1N$, danno $V(f, P) = 1 + 2 \sum_{n = 2}^{N} n^{-2}$. Quindi $V = 1 + 2 \sum_{n \ge 2} n^{-2} = \frac{\pi^2}{3} - 1$, per la somma di Eulero $\sum n^{-2} = \frac{\pi^2}{6}$.
:::

::: solution exr:bv-rs-examples
1. $\int_0^2 x^2 \cdot 3x^2 \, dx = \frac{96}{5}$.
2. La parte a gradini ha salti di $1$ in $1$, $2$ e $3$, e dà $1 + 2 + 3 = 6$. La parte continua dà $\int_0^3 x \, dx = \frac92$. L'integrale è $\frac{21}{2}$.
3. Dividiamo in $0$ con la @prop:bv-rs-additive: $-\int_{-1}^0 e^x \, dx + \int_0^1 e^x \, dx = -(1 - e^{-1}) + (e - 1) = e + e^{-1} - 2$.
4. L'integratore è $x$ meno una funzione a gradini con salti di $1$ in $1$ e in $2$. Quindi l'integrale è $\int_0^2 x^2 \, dx - (1 + 4) = \frac83 - 5 = -\frac73$.
:::

::: solution exr:bv-jumps-example
1. Qui $f(1^-) = 1$, $f(1) = 2$ e $f(1^+) = 3$, quindi l'unico salto è $\sigma(1) = 2$. La funzione dei salti è $J = 0$ su $[0, 1)$, $J(1) = f(1) - f(1^-) = 1$ e $J = 2$ su $(1, 2]$. La parte continua è $f - J = x$.
2. Per $y < x$, $f(x) - f(y) = \sum_{k \colon y < r_k \le x} 2^{-k} \ge 0$. Fissiamo un punto $z$ e un $N$. I punti $r_1, \dots, r_N$ sono in numero finito, quindi per $y < z < x$ vicini a $z$ l'intervallo $(y, x]$ in $[0, 1]$ non ne contiene nessuno, tranne $z$ stesso se $z = r_k$ con $k \le N$. Allora $f(x) - f(y)$ è al più $2^{-N}$, più $2^{-k}$ se $z = r_k$. Per $N \to \infty$ si ottiene $\sigma(r_k) = 2^{-k}$ e $\sigma(z) = 0$ per $z$ irrazionale. Poiché $f(0) = 0$, la funzione dei salti è $J(x) = \sum_{r_k \le x} 2^{-k} = f(x)$ e $f - J = 0$. La funzione è tutta fatta di salti, con un salto in ogni razionale di $(0, 1]$.
:::

::: solution exr:bv-algebra
1. $|f(x) g(x) - f(y) g(y)| \le |f(x)| \, |g(x) - g(y)| + |g(y)| \, |f(x) - f(y)|$. Sommiamo sui pezzi di $P$ e prendiamo l'estremo superiore.
2. $|1/g(x) - 1/g(y)| = |g(y) - g(x)| / |g(x) g(y)| \le |g(x) - g(y)|/m^2$.
3. Per l'@exr:bv-lipschitz-composition, $|f - g|$ ha variazione limitata e $BV[a, b]$ è uno spazio vettoriale.
4. Sia $f_n = f$ su $[1/n, 1]$ e $f_n = f(1/n)$ su $[0, 1/n]$. Allora $f_n$ è costante su $[0, 1/n]$ e ha derivata continua su $[1/n, 1]$, quindi $f_n \in BV[0, 1]$. Poiché $|f(x)| \le x$, si ottiene $\lVert f - f_n \rVert_\infty \le 2/n$.
:::

::: solution exr:bv-lipschitz-composition
1. $|\varphi(f(x_i)) - \varphi(f(x_{i-1}))| \le L |f(x_i) - f(x_{i-1})|$. Sommiamo e prendiamo l'estremo superiore. Le funzioni $|y|$ e $y^2$ sono lipschitziane sull'intervallo limitato $[-B, B]$ che contiene i valori di $f$, con costanti $1$ e $2B$.
2. Per $x > 0$ le regole di N1 danno la derivata. In $0$ il rapporto $f(h)/h = h \sin(1/h^2)$ tende a $0$. Nei punti $y_k = ((k + \frac12)\pi)^{-1/2}$ si ha $f(y_k) = (-1)^k/((k + \frac12)\pi)$, quindi come nell'@ex:bv-xsin la variazione è almeno $\sum_k 1/((k + \frac12)\pi) = \infty$.
3. Si ha $g'(x) = 2x \sin^2(1/x) - \sin(2/x)$ per $x \ne 0$ e $g'(0) = 0$, quindi $|g'| \le 3$ e $g$ è lipschitziana. La radice quadrata è crescente. Ma $(h \circ g)(x) = x |\sin(1/x)|$ assume il valore $x_k = 1/((k + \frac12)\pi)$ in $x_k$ e il valore $0$ in $1/(k\pi)$, quindi la sua variazione è almeno $\sum_k x_k = \infty$.
:::

::: solution exr:bv-jordan-examples
1. $v(x) = x + 1$. Allora $p = \frac12 (x + 1 + |x| - 1) = \max(x, 0)$ e $n = \frac12 (x + 1 - |x| + 1) = 1 + \min(x, 0)$.
2. La funzione cresce da $-2$ a $2$ su $[-2, -1]$, decresce fino a $-2$ su $[-1, 1]$ e cresce fino a $2$ su $[1, 2]$. Quindi $v = f + 2$, $6 - f$ e $10 + f$ sui tre intervalli. Allora $p = f + 2$, $4$, $f + 6$ e $n = 0$, $2 - f$, $4$.
3. Qui $v = 0$ su $[-1, 0)$, $v(0) = 1$ e $v = 2$ su $(0, 1]$. Quindi $p = 0$ su $[-1, 0)$ e $p = 1$ su $[0, 1]$, mentre $n = 0$ su $[-1, 0]$ e $n = 1$ su $(0, 1]$. Entrambe sono discontinue in $0$, da lati diversi, e $p - n = f$.
:::

::: solution exr:bv-power-sine
1. Nei punti $x_k = 1/((k + \frac12)\pi)$ si ha $|f_a(x_k)| = x_k^a \ge x_k$, con segni alterni. Come nell'@ex:bv-xsin, la variazione è almeno $\sum_k x_k = \infty$.
2. Su $[\varepsilon, 1]$, $f_a'(x) = a x^{a-1} \sin(1/x) - x^{a-2} \cos(1/x)$, quindi $|f_a'(x)| \le a x^{a-1} + x^{a-2}$. Per l'@eq:bv-variation-integral, $V_\varepsilon^1(f_a) \le \int_0^1 (a x^{a-1} + x^{a-2}) \, dx = 1 + 1/(a - 1)$. Una partizione con primo punto interno $\varepsilon$ dà al più $|f_a(\varepsilon)| + V_\varepsilon^1(f_a) \le 2 + 1/(a - 1)$.
3. Nei punti $1/(2k\pi)$ la derivata è $-(2k\pi)^{2-a}$, che non è limitata per $a < 2$. Una funzione lipschitziana con costante $L$ soddisfa $|f'| \le L$ ovunque sia derivabile.
:::

::: solution exr:bv-floor-integral
1. L'integratore salta di $1$ in $1, \dots, n$, e la @prop:bv-step-integrator dà $1 + 2 + \dots + n$.
2. L'@eq:bv-parts dà $\int_0^n \lfloor x \rfloor \, dx = n \cdot n - \frac{n (n + 1)}{2} = \frac{n (n - 1)}{2}$, e il calcolo diretto $\sum_{k = 0}^{n - 1} k$ dà lo stesso risultato.
3. Con $S = \sum_{k = 1}^{n} k^2$, la formula per gli integratori a gradini dà $S$. Per parti, si ha $n^3 - \int_0^n \lfloor x \rfloor \, 2x \, dx = n^3 - \sum_{k = 0}^{n - 1} k (2k + 1) = n^3 - 2 (S - n^2) - \frac{n(n - 1)}{2}$. Quindi $3S = n^3 + \frac32 n^2 + \frac12 n$, e $S = n (n + 1)(2n + 1)/6$.
:::

::: solution exr:bv-cantor-integrals
1. Per parti, $m_1 = 1 \cdot c(1) - 0 - \int_0^1 c \, dx$. La simmetria dà $\int_0^1 c(x) \, dx = \int_0^1 (1 - c(x)) \, dx$, quindi $\int_0^1 c = \frac12$ e $m_1 = \frac12$.
2. Questi sono il primo e il terzo caso dell'@eq:bv-cantor-equation per il punto fisso $c = Tc$.
3. Su $[\frac13, \frac23]$ l'integratore è costante. L'applicazione $\varphi(u) = u/3$ e il punto 2 danno $\int_0^{1/3} x^2 \, dc = \int_0^1 \frac{u^2}{9} \, d\big( \tfrac12 c(u) \big) = \frac{1}{18} m_2$. L'applicazione $\varphi(u) = \frac{2 + u}{3}$ dà $\int_{2/3}^1 x^2 \, dc = \frac{1}{18} \int_0^1 (2 + u)^2 \, dc = \frac{1}{18} (4 + 4 m_1 + m_2)$. Sommiamo e poniamo $m_1 = \frac12$: $\frac{16}{18} m_2 = \frac{6}{18}$, quindi $m_2 = \frac38$.
:::

::: solution exr:bv-compute
1. Gli errori sono i seguenti.

| $n$ | $\theta = 0$ | $\theta = \frac12$ | $\theta = 1$ |
|---|---|---|---|
| $300$ | $-0.0075$ | $-0.0025$ | $0.0025$ |
| $3000$ | $-0.00075$ | $-0.00025$ | $0.00025$ |
| $30000$ | $-0.000075$ | $-0.000025$ | $0.000025$ |

Il punto $0$ è un punto della griglia. Il salto $\frac12$ in $0$ ricade nel pezzo $[-h, 0]$, il cui punto scelto $-(1 - \theta) h$ contribuisce con l'errore $-\frac12 (1 - \theta) h$. La parte con densità è una somma di Riemann di $\frac12 x$ su $[0, 1]$, con errore $\frac12 (\theta - \frac12) h$. Il totale è $(\theta - \frac34) h$.

2. I punti medi danno $m_1 = 0.5$ entro gli arrotondamenti per ogni $n = 3^k$, per la simmetria di $c$. Per $m_2$ le somme con i punti medi sono $0.374981$, $0.3749998$ e $0.374999997$. Con i punti a sinistra o a destra l'errore su $m_1$ è $0.0062$, $0.00069$ e $0.000076$, valori vicini a $\frac12 h$.
3. Le differenze sono $0.049167$, $0.0049917$ e $0.00049992$. Sono minori di $1/N$, vicine a $1/(2N)$.
:::

::: solution exr:bv-lean
La definizione di `LocallyBoundedVariationOn f s` è una funzione di `a`, `b` e delle dimostrazioni di `a ∈ s` e `b ∈ s`. Per `s = Icc a b` l'insieme `s ∩ Icc a b` è `Icc a b`, e `Set.inter_self` elimina l'intersezione.

```lean
import Mathlib

open Set

theorem monotone_bv (f : ℝ → ℝ) {a b : ℝ} (hab : a ≤ b)
    (hf : MonotoneOn f (Icc a b)) : BoundedVariationOn f (Icc a b) := by
  have h := hf.locallyBoundedVariationOn a b ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h

theorem monotone_variation (f : ℝ → ℝ) {a b : ℝ} (hab : a ≤ b)
    (hf : MonotoneOn f (Icc a b)) :
    eVariationOn f (Icc a b) = ENNReal.ofReal (f b - f a) := by
  have h := hf.eVariationOn_eq (a := a) (b := b) ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h

theorem lipschitz_bv (f : ℝ → ℝ) {C : NNReal} {a b : ℝ} (hab : a ≤ b)
    (hf : LipschitzOnWith C f (Icc a b)) : BoundedVariationOn f (Icc a b) := by
  have h := hf.locallyBoundedVariationOn a b ⟨le_rfl, hab⟩ ⟨hab, le_rfl⟩
  rwa [inter_self] at h
```
:::

::: solution exr:bv-jordan-minimal
1. Sia $x < y$. Per ogni partizione di $[x, y]$, $|\Delta f_i| \le \Delta g_i + \Delta h_i$, quindi $V_x^y(f) \le (g(y) - g(x)) + (h(y) - h(x))$. Con $v(y) - v(x) = V_x^y(f)$ (@prop:bv-additive) e @eq:bv-jordan,
$$ \begin{aligned} p(y) - p(x) &= \tfrac12 \big( V_x^y(f) + f(y) - f(x) \big) \\ &\le \tfrac12 \big( (g(y) - g(x)) + (h(y) - h(x)) + (g(y) - g(x)) - (h(y) - h(x)) \big) , \end{aligned} $$
cioè $g(y) - g(x)$. Dunque $g - p$ è crescente, e anche $h - n = g - p - f(a)$ è crescente.
2. Il punto 1 con $x = a$ e $y = b$ dà $V_a^b(f) \le (g(b) - g(a)) + (h(b) - h(a))$. La coppia $(p, n)$ realizza l'uguaglianza, poiché $p(b) + n(b) = v(b)$ e $p(a) = n(a) = 0$.
:::

::: solution exr:bv-common-discontinuity
1. Sia $1$ interno a un pezzo $[x_{j-1}, x_j]$, con $x_{j-1} < 1 < x_j$. Allora $\Delta \alpha_j = 1$, gli altri pezzi hanno $\Delta \alpha_i = 0$ e $S = f(t_j)$. La scelta $t_j = x_{j-1}$ dà $0$, mentre $t_j = x_j$ dà $1$. Esistono partizioni con maglia arbitrariamente piccola, quindi le somme non hanno limite.
2. Se $1 = x_j$, l'unico pezzo con $\Delta \alpha_i \ne 0$ è $[x_{j-1}, 1]$, dove $f = 0$. Quindi ogni somma vale $0$.
3. Sia $\delta$ associato a $\varepsilon$ nella @def:bv-rs-integral, e sia $P_\varepsilon$ una partizione di maglia minore di $\delta$. Ogni raffinamento di $P_\varepsilon$ ha maglia minore di $\delta$, quindi le sue somme distano dall'integrale meno di $\varepsilon$.
:::

::: solution exr:bv-cantor-holder
1. Per induzione dall'@eq:bv-cantor-equation, $c$ cresce di $2^{-n}$ su ogni intervallo di $C_n$, e per il punto 2 della @prop:bv-cantor-function è costante sui buchi. Un intervallo $I$ di lunghezza $3^{-n}$ incontra al più due intervalli di $C_n$, poiché i buchi tra questi hanno lunghezza almeno $3^{-n}$. Quindi $c$ varia al più di $2 \cdot 2^{-n}$ su $I$.
2. Sia $0 < |x - y| \le 1$ e scegliamo $n \ge 0$ con $3^{-n-1} < |x - y| \le 3^{-n}$. Poiché $3^s = 2$, il punto 1 dà $|c(x) - c(y)| \le 2 \cdot 2^{-n} = 2 \cdot 2 \cdot (3^{-n-1})^s < 4 |x - y|^s$.
3. Il numero $3^{-n}$ ha cifre ternarie $0$ nelle prime $n$ posizioni e $2$ in tutte le successive, quindi $c(3^{-n}) = 2^{-n} = (3^{-n})^s$. Una maggiorazione $K 3^{-nr}$ con $r > s$ è minore di $3^{-ns}$ per $n$ abbastanza grande.
:::

::: solution exr:bv-helly-convergence
1. Per una partizione $P$ fissata, $V(\alpha, P) = \lim_n V(\alpha_n, P) \le M$.
2. Per la @prop:bv-rs-additive, $\int_a^b f \, d\beta - S(f, \beta, P, t) = \sum_i \int_{x_{i-1}}^{x_i} (f - f(t_i)) \, d\beta$. Sul $i$-esimo tratto $|f - f(t_i)| \le \omega(\delta)$, quindi per il punto 1 della @prop:bv-rs-bound l'$i$-esimo termine è al più $\omega(\delta) V_{x_{i-1}}^{x_i}(\beta)$. Sommiamo usando la @prop:bv-additive.
3. Sia $\varepsilon > 0$ e scegliamo $P$ tale che $\omega(\delta) M < \varepsilon$. Per il punto 2 e il punto 1, $\int f \, d\alpha_n$ e $\int f \, d\alpha$ distano al più $\varepsilon$ da $S(f, \alpha_n, P, t)$ e da $S(f, \alpha, P, t)$. Le somme finite convergono per $n \to \infty$, quindi $\limsup_n \big| \int f \, d\alpha_n - \int f \, d\alpha \big| \le 2 \varepsilon$.
4. Sia $\alpha_n(x) = -n^2 x$ su $[0, \frac1n]$, $\alpha_n(x) = -n^2 (\frac2n - x)$ su $[\frac1n, \frac2n]$ e $\alpha_n = 0$ su $[\frac2n, 1]$. Allora $\alpha_n(x) \to 0$ per ogni $x$. Con $f(x) = x$, spezzando in $\frac1n$ e $\frac2n$ si ottiene $\int_0^1 x \, d\alpha_n = -n^2 \cdot \frac{1}{2n^2} + n^2 \cdot \frac{3}{2n^2} = 1$. Qui $V_0^1(\alpha_n) = 2n$.
:::

::: solution exr:bv-helly
1. I valori $g_n(d)$ appartengono a $[0, M]$, quindi la @prop:asc-diagonal si applica all'insieme numerabile $D$. I limiti di funzioni crescenti sono crescenti, dunque $\varphi$ è crescente su $D$.
2. Indichiamo con $(g_k)$ la sottosuccessione. Sia $x \in (a, b)$ un punto di continuità di $G$, e sia $d < x < d'$ con $d, d' \in D$. Allora $g_k(d) \le g_k(x) \le g_k(d')$, quindi $\varphi(d) \le \liminf g_k(x) \le \limsup g_k(x) \le \varphi(d')$. Qui $\varphi(d) = G(d)$ e $\varphi(d') \le G(d')$. Quando $d \uparrow x$ e $d' \downarrow x$ attraverso $D$, entrambi gli estremi tendono a $G(x)$. Gli estremi $a$ e $b$ appartengono a $D$.
3. La funzione $G$ è crescente, quindi ha al più una quantità numerabile di punti di discontinuità. In questi punti i valori $g_k(x)$ sono limitati, e la @prop:asc-diagonal dà un'ulteriore sottosuccessione che converge anche in quei punti.
4. Per il @thm:bv-jordan, $f_n = f_n(a) + p_n - n_n$ con $p_n$ e $n_n$ crescenti e $0 \le p_n, n_n \le v_n(b) \le M$. Scegliamo una sottosuccessione lungo la quale $f_n(a)$ converge, poi una lungo la quale $p_n$ converge ovunque, poi una lungo la quale $n_n$ converge ovunque. Lungo quest'ultima $f_n$ converge in ogni punto, e il limite $f$ soddisfa $V_a^b(f) \le M$ come nel punto 1 dell'@exr:bv-helly-convergence.
:::

::: solution exr:bv-riesz
1. La scelta $f = 1$ dà $\gamma(b) - \gamma(a) = 0$. Sia $t \in [a, b)$ e $t + 1/n \le b$, e poniamo $h = h_{t, n}$. L'integrale $\int h \, d\gamma$ esiste per il @thm:bv-rs-exists, quindi $\int \gamma \, dh$ esiste per il @thm:bv-parts, e possiamo calcolarlo lungo partizioni che contengono $t$ e $t + 1/n$. I pezzi esterni a $[t, t + 1/n]$ danno contributo $0$, poiché lì $h$ è costante. All'interno, $\Delta h_i = -n \Delta x_i$, quindi la somma è $-n$ volte una somma di Riemann di $\gamma$. La funzione $\gamma$ è la differenza di due funzioni crescenti, quindi è integrabile secondo Riemann (@thm:monotone-integrable), e $\int_a^b \gamma \, dh = -n \int_t^{t + 1/n} \gamma \, dx$. Con $h(a) = 1$ e $h(b) = 0$, l'@eq:bv-parts dà
$$ 0 = \int_a^b h \, d\gamma = -\gamma(a) + n \int_t^{t + 1/n} \gamma \, dx . $$
Quando $n \to \infty$, la media di $\gamma$ su $[t, t + 1/n]$ tende a $\gamma(t^+)$. Quindi $\gamma(t^+) = \gamma(a)$.
2. Sia $\gamma = \alpha - \beta$. Allora $\gamma(a) = 0$ e $\gamma$ è continua a destra su $(a, b)$, quindi il punto 1 dà $\gamma(t) = \gamma(t^+) = 0$ per $a < t < b$, e $\gamma(b) = \gamma(a) = 0$.
3. Sia $a < t < b$. La disuguaglianza $|h_{s, n} - h_{t, n}| \le n |s - t|$ dà $\Lambda(h_{s, n}) \le \Lambda(h_{t, n}) + n |s - t| \Lambda(1)$. Poiché $\alpha(s) \le \Lambda(h_{s, n})$, facendo tendere $s \downarrow t$ si ottiene $\alpha(t^+) \le \Lambda(h_{t, n})$ per ogni $n$, quindi $\alpha(t^+) \le \alpha(t)$. La funzione è crescente, quindi $\alpha(t^+) = \alpha(t)$.
4. Nella dimostrazione del @thm:bv-riesz sia $\alpha^+$ sia $\alpha^-$ sono normalizzate per il punto 3, quindi $\alpha = \alpha^+ - \alpha^-$ è normalizzata, con $V_a^b(\alpha) = \lVert \Lambda \rVert$. Per il punto 2 è l'unico integratore normalizzato.
:::

::: solution exr:bv-young
1. Su un intervallo $[x, y]$ con punto medio $u$, la somma $S_{n+1}$ ha i termini $f(x)(g(u) - g(x)) + f(u)(g(y) - g(u))$, mentre $S_n$ ha il termine $f(x)(g(y) - g(x))$. La differenza è $(f(u) - f(x))(g(y) - g(u))$.
2. Ciascuno dei $2^n$ termini è al più $K 2^{-(n+1)\beta} \cdot K 2^{-(n+1)\eta} \le K^2 2^{-n(\beta + \eta)}$. Quindi $|S_{n+1} - S_n| \le K^2 2^{-n(\beta + \eta - 1)}$. Questa è una maggiorante geometrica con ragione minore di $1$, dunque $(S_n)$ è una successione di Cauchy.
3. Da $f(x_{i-1}) \Delta f_i = \frac12 \big( f(x_i)^2 - f(x_{i-1})^2 \big) - \frac12 (\Delta f_i)^2$ si ricava
$$ S_n = \tfrac12 \big( f(1)^2 - f(0)^2 \big) - \tfrac12 \sum_i (\Delta f_i)^2 , $$
e $\sum_i (\Delta f_i)^2 \le 2^n K^2 2^{-2n\beta} \to 0$ per $\beta > \frac12$.
4. Per l'@exr:fs-takagi-modulus con $m = n$, ogni $|\Delta T_i| \le (n + 1) 2^{-n}$. Quindi $\sum_i (\Delta T_i)^2 \le (n + 1)^2 2^{-n} \to 0$, e l'identità del punto 3 dà $S_n \to \frac12 (T(1)^2 - T(0)^2) = 0$, poiché $T(0) = T(1) = 0$.
:::
