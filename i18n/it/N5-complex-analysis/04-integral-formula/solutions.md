---
title: Soluzioni
source: content/N5-complex-analysis/04-integral-formula/solutions.md
source_hash: "2758ec5f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cif-formula
1. Il punto $\pi$ sta all'interno della circonferenza $|\zeta| = 3$, quindi il primo integrale è $2\pi i \cos \pi = -2\pi i$. Il punto $4$ sta all'esterno, quindi il secondo integrale è $0$.
2. La funzione $z^2$ assume gli stessi valori sulla circonferenza unitaria. Per l'@eq:cif-formula, i valori all'interno della circonferenza dipendono solo da quelli su di essa, quindi $f(z) = z^2$ per $|z| < 1$. Dunque $f(0) = 0$ e $f(1/2) = 1/4$.
3. Per $z = e^{it}$, $\cos z = \cos(\cos t) \cosh(\sin t) - i \sin(\cos t) \sinh(\sin t)$. Per la @prop:cif-mean-value, la media di $\cos z$ sulla circonferenza unitaria è $\cos 0 = 1$. Prendi le parti reali.
:::

::: answer chk:cif-taylor
1. I poli sono $1$ e $2$. Rispetto a $0$ il raggio è $1$. Rispetto a $3i$ è $|3i - 1| = \sqrt{10}$. Rispetto a $1.5$ è $0.5$.
2. Per l'@eq:cif-derivatives con $n = 4$, l'integrale è $2\pi i \cos^{(4)}(0)/4! = \pi i/12$.
3. Una funzione olomorfa su $D(0, r)$ ha derivate di ogni ordine per il @cor:cif-smooth, e su $(-r, r)$ le sue derivate complesse coincidono con le derivate reali lungo l'asse. La funzione $|x|^3$ ha derivata terza $6$ per $x > 0$ e $-6$ per $x < 0$, quindi non ha derivata terza in $0$.
:::

::: answer chk:cif-liouville
1. Con $M = 5$ e $r = 2$, l'@eq:cif-estimates dà $|f'(0)| \le 5/2$, $|f''(0)| \le 2 \cdot 5/4 = 5/2$ e $|f^{(10)}(0)| \le 10! \cdot 5/2^{10} = 17718.75$.
2. Per la @prop:cif-polynomial-growth, $f$ è un polinomio di grado al più $2$. Le stime danno anche $|a_2| \le 1$ e $|a_0| \le 3$. Esempi: $f(z) = z^2$ e $f(z) = 1 + z^2$.
3. La funzione $1/f$ è intera, poiché $f$ non ha zeri, e $|1/f| \le 1$. Per il @thm:cif-liouville è costante, quindi $f$ è costante.
:::

::: answer chk:cif-morera
1. Su un compatto $K \subseteq \mathbb{D}$ si ha $|z| \le \rho < 1$ per un opportuno $\rho$, quindi $|z^n| \le \rho^n \to 0$ uniformemente su $K$. Il limite su $\mathbb{D}$ è $0$. Su $\bar{\mathbb{D}}$ la successione non converge nemmeno in $z = -1$.
2. Su $\bar{\mathbb{D}}$ i termini sono al più $1/n^2$, quindi la serie converge uniformemente lì per la @prop:cps-m-test. Per il @thm:cif-weierstrass la somma è olomorfa su $\mathbb{D}$, e per il @cor:cif-series la sua derivata è $\sum_{n \ge 1} z^{n - 1}/n$.
3. Il teorema riguarda le funzioni olomorfe su un insieme aperto di $\mathbb{C}$. La serie $\sum 2^{-n} \cos(4^n z)$ diverge in ogni $z$ con $\operatorname{Im} z \ne 0$, poiché $|\cos(4^n z)|$ cresce come $e^{4^n |\operatorname{Im} z|}/2$. La convergenza uniforme su $\mathbb{R}$ non dice nulla sulla derivata, e questa $f$ non ha derivata in nessun punto.
:::

::: answer chk:cif-zeros
1. Gli ordini sono $3$, $3$ e $4$, da $z^2 (e^z - 1) = z^3 + \dots$, $\sin z - z = -z^3/6 + \dots$ e $\cos(z^2) - 1 = -z^4/2 + \dots$.
2. No. Nei punti $1/n$ con $n$ pari, $f(1/n) = 1/n$, quindi $f(z) = z$ per il @thm:cif-identity. Ma allora $f(1/3) = 1/3 \ne -1/3$.
3. Le funzioni $f$ e $z^3$ coincidono su $[0, 1]$, un insieme con punti di accumulazione nella regione $\mathbb{C}$. Quindi $f(z) = z^3$ e $f(i) = -i$.
:::

::: answer chk:cif-maximum
1. $|e^{x + iy}| = e^x$, quindi il valore massimo è $e$, raggiunto in ogni punto $1 + iy$ del lato destro.
2. Per il @cor:cif-maximum-boundary, $|f| \le 1$ su $\bar{\mathbb{D}}$. Quindi $|f|$ ha un massimo nel punto interno $0$, e $f$ è costante per il @thm:cif-maximum-modulus, con valore $f(0) = 1$.
3. Prendi $f(z) = z$. Il suo modulo ha minimo $0$ in $0$. Il corollario richiede che $f$ non abbia zeri, mentre $f(0) = 0$.
:::

::: answer chk:cif-general
1. No. Il punto $1$ sta fuori da $U$, e $n(\Gamma', 1) = 1 - 0 = 1$. Per $f(z) = 1/(z - 1)$, che è olomorfa su $U$, $\oint_{\Gamma'} f = 2\pi i - 0 \ne 0$.
2. Prendi $U = \mathbb{C} \setminus \{0\}$ e $\Gamma = C(0, 5) - C(0, 1)$. L'unico punto fuori da $U$ è $0$, e $n(\Gamma, 0) = 1 - 1 = 0$. Quindi $\oint_\Gamma f = 0$, come si voleva dimostrare.
3. Nel Passo 2 serve per ottenere $U \cup V = \mathbb{C}$. Senza di esso, $\varphi$ non è definita su tutto il piano e il teorema di Liouville non si applica.
:::

::: answer chk:cif-computing
1. I punti sono $1$ e $-1$, e $f = 1$ in entrambi. Quindi $\tilde a_0 = (1 + 1)/2 = 1$ e $\tilde a_1 = (1 - 1)/2 = 0$. Il vero $a_0$ è $0$: il coefficiente $a_2 = 1$ si confonde con $a_0$, come dice l'@eq:cif-aliasing con $j = 1$.
2. Qui $a_m = 2^{-m-1}$, quindi per l'@eq:cif-aliasing l'errore su $a_0$ è $\sum_{j \ge 1} 2^{-jN - 1} = 1/(2(2^N - 1))$. È inferiore a $10^{-10}$ quando $2^N > 5 \cdot 10^9 + 1$, quindi a partire da $N = 33$.
3. Per l'@eq:cif-rounding, l'errore di arrotondamento rispetto a $a_{20} = 1/20!$ è circa $\varepsilon \, e^{0.1} \, 20!/0.1^{20} \approx 3 \cdot 10^{22}$. Il risultato è tutto rumore.
:::

## Esercizi

::: solution exr:cif-integrals
1. La funzione $\zeta e^\zeta$ è intera e $1$ sta all'interno della circonferenza. Per l'@eq:cif-formula l'integrale è $2\pi i \cdot 1 \cdot e = 2\pi i e$.
2. Per l'@eq:cif-derivatives con $f = \sin$, $z = 0$ e $n = 3$, l'integrale è $2\pi i \sin'''(0)/3! = -2\pi i/6 = -\pi i/3$.
3. Scrivi $\frac{1}{(\zeta - 1)(\zeta - 2)} = \frac{1}{\zeta - 2} - \frac{1}{\zeta - 1}$. Su $|\zeta| = 3$ entrambi i punti stanno all'interno, e l'integrale è $2\pi i - 2\pi i = 0$. Su $|\zeta| = 3/2$ la funzione $1/(\zeta - 2)$ è olomorfa su un disco che contiene la circonferenza, quindi il suo integrale è $0$, e l'integrale è $-2\pi i$.
:::

::: solution exr:cif-radii
In ogni caso il @thm:cif-analytic dà un raggio almeno pari alla distanza dal punto più vicino in cui la funzione non è olomorfa. Il raggio non è maggiore, perché la somma di una serie di potenze è continua sul suo disco aperto di convergenza, mentre la funzione tende a $\infty$ in quel punto.

1. $\cos(x + iy) = \cos x \cosh y - i \sin x \sinh y$. Uno zero richiede $\cos x = 0$, poiché $\cosh y > 0$. Allora $\sin x = \pm 1$, quindi $\sinh y = 0$ e $y = 0$. Dunque gli zeri di $\cos$ sono i punti reali $\pi/2 + k\pi$, e il raggio è $\pi/2$.
2. Gli zeri di $1 + z + z^2$ sono $-\frac12 \pm \frac{\sqrt 3}{2} i$, ed entrambi distano $\sqrt{9/4 + 3/4} = \sqrt 3$ da $1$. Il raggio è $\sqrt 3$.
3. I poli sono $\pm 2i$, con distanze $|1 - i| = \sqrt 2$ e $|1 + 3i| = \sqrt{10}$ da $1 + i$. Il raggio è $\sqrt 2$.
:::

::: solution exr:cif-estimates-examples
1. Per l'@eq:cif-estimates con $n = 3$, $r = 2$ e $M_r \le 10$: $|f'''(0)| \le 3! \cdot 10/8 = 7.5$.
2. Per ogni $r > 0$, $M_r \le e^r$, quindi $|f^{(n)}(0)| \le n! \, e^r/r^n$. La funzione $r - n \ln r$ ha minimo in $r = n$, e questa scelta dà $n! \, e^n/n^n$.
:::

::: solution exr:cif-growth
Per l'@eq:cif-estimates, $|a_n| \le (1 + r^{3/2})/r^n$ per ogni $r > 0$. Per $n \ge 2$ il secondo membro tende a $0$ al crescere di $r$, quindi $a_n = 0$. Per il @thm:cif-analytic la serie di Taylor in $0$ converge a $f$ su $\mathbb{C}$, quindi $f(z) = a_0 + a_1 z$. Infine, $|a_0| = |f(0)| \le 1$.
:::

::: solution exr:cif-uniqueness
1. La funzione $z^2$ ha la proprietà. È l'unica: due funzioni di questo tipo coincidono sull'insieme $\{1/n\}$, che ha il punto di accumulazione $0$ in $\mathbb{D}$, quindi coincidono su $\mathbb{D}$ per il @thm:cif-identity.
2. Non ce n'è alcuna. Nei punti $1/(2n)$ la funzione dovrebbe valere $2z$, quindi $f(z) = 2z$ per il @thm:cif-identity. Allora $f(1/(2n - 1)) = 2/(2n - 1)$, e questo non è $1/n$.
3. La funzione $f = 0$ ha la proprietà, ed è l'unica. Supponi $f \ne 0$. Per continuità $f(0) = \lim f(1/n) = 0$. Il disco è connesso, quindi per il @thm:cif-identity lo zero in $0$ ha un ordine finito $k \ge 1$, e $f(z) = z^k g(z)$ con $g$ olomorfa e $g(0) \ne 0$ (@prop:cif-factor). Allora $n^k |f(1/n)| = |g(1/n)| \to |g(0)| > 0$. Ma $n^k |f(1/n)| \le n^k e^{-n} \to 0$: una contraddizione.
:::

::: solution exr:cif-max-disc
Per $f(z) = z^2 - 1$, il massimo sta sulla circonferenza per il @cor:cif-maximum-boundary. Lì $|e^{2it} - 1| = |e^{it} - e^{-it}| = 2 |\sin t|$, con valore massimo $2$ per $t = \pm \pi/2$. Quindi il massimo è $2$, in $\pm i$ soltanto, poiché $f$ non è costante. Il minimo è $0$, negli zeri $\pm 1$.

Per $f(z) = e^{z^2}$, $|f(x + iy)| = e^{x^2 - y^2}$. Sulla circonferenza ciò vale $e^{\cos 2t}$. Il massimo è $e$, in $\pm 1$. La funzione non ha zeri, quindi per il @cor:cif-minimum-modulus anche il minimo sta sulla circonferenza. Vale $e^{-1}$, in $\pm i$.
:::

::: solution exr:cif-series
Da $\sin(x + iy) = \sin x \cosh y + i \cos x \sinh y$ si ricava $|\sin(x + iy)|^2 = \sin^2 x + \sinh^2 y \le \cosh^2 y$, e $\cosh y \le e^{|y|}$. Sia $0 < c < \ln 2$ e $|\operatorname{Im} z| \le c$. Allora $|2^{-n} \sin(nz)| \le (e^c/2)^n$, ed $e^c/2 < 1$. Per la @prop:cps-m-test la serie converge uniformemente sulla striscia chiusa $|\operatorname{Im} z| \le c$. Ogni compatto $K \subseteq S$ è contenuto in una striscia di questo tipo, poiché $|\operatorname{Im} z|$ ha un valore massimo su $K$, ed è minore di $\ln 2$. Quindi la serie converge localmente uniformemente su $S$, e $F$ è olomorfa per il @thm:cif-weierstrass. Per il @cor:cif-series, $F'(z) = \sum_{n \ge 1} n 2^{-n} \cos(nz)$.
:::

::: solution exr:cif-zeta-series
Ogni termine $n^{-z} = e^{-z \ln n}$ è una funzione intera, con $|n^{-z}| = n^{-\operatorname{Re} z}$. Sia $c > 1$. Sul semipiano $\operatorname{Re} z \ge c$ i termini sono al più $n^{-c}$, e $\sum n^{-c}$ converge, quindi la serie converge uniformemente lì per la @prop:cps-m-test. Ogni compatto contenuto in $\operatorname{Re} z > 1$ è contenuto in un semipiano di questo tipo, poiché $\operatorname{Re} z$ vi ha un valore minimo. Per il @thm:cif-weierstrass, $\zeta$ è olomorfa, e per il @cor:cif-series la sua derivata è la somma delle derivate $-(\ln n) \, n^{-z}$.
:::

::: solution exr:cif-real-part-bounded
1. La funzione $g = e^f$ è intera, e $|g| = e^{\operatorname{Re} f} \le 1$. Per il @thm:cif-liouville, $g$ è costante. Quindi $0 = g' = f' e^f$, e poiché $e^f$ non ha zeri, $f' = 0$. Per il @thm:hol-zero-derivative, $f$ è costante.
2. La funzione $g = 1/(f - w)$ è intera, poiché $f$ non assume mai il valore $w$, e $|g| \le 1/\delta$, poiché $|f - w| \ge \delta$. Quindi $g$ è costante, e lo è anche $f = w + 1/g$.
:::

::: solution exr:cif-periodic
La funzione $f$ è continua sul quadrato compatto $Q = [0, 1] \times [0, 1]$, quindi $|f| \le M$ su $Q$ per un opportuno $M$. Le due equazioni danno anche $f(z - 1) = f(z)$ e $f(z - i) = f(z)$. Per $z = x + iy$, il punto $z - \lfloor x \rfloor - i \lfloor y \rfloor$ appartiene a $Q$, e $f$ vi assume lo stesso valore che in $z$. Quindi $|f| \le M$ su $\mathbb{C}$, e $f$ è costante per il @thm:cif-liouville.
:::

::: solution exr:cif-coefficients-compute
Il programma in Go dà questi errori relativi. Sono identici per $a_{10}$ e $a_{20}$ a due cifre, tranne nella prima riga.

| $r$ | $N = 32$ | $N = 64$ | $N = 128$ |
|---|---|---|---|
| $0.3$ | $9.0 \cdot 10^{-11}$ | $1.2 \cdot 10^{-13}$ e $1.2 \cdot 10^{-10}$ | $8.6 \cdot 10^{-14}$ e $8.9 \cdot 10^{-11}$ |
| $0.5$ | $1.1 \cdot 10^{-3}$ | $1.3 \cdot 10^{-6}$ | $1.7 \cdot 10^{-12}$ |
| $0.6$ | $0.63$ | $0.18$ | $0.023$ |

Per $r = 0.3$ e $N \ge 64$, i due numeri riguardano $a_{10}$ e $a_{20}$.

Per l'@eq:cif-aliasing, $\tilde a_n - a_n = \sum_{j \ge 1} a_{n + jN} r^{jN}$. La formula di Binet dà $F_m \approx \varphi^m/\sqrt 5$, quindi $a_{n + jN}/a_n \approx \varphi^{jN}$, e l'errore relativo è circa
$$ \sum_{j \ge 1} (r\varphi)^{jN} = \frac{q^N}{1 - q^N}, \qquad q = r \varphi , $$
che non dipende da $n$. Per $r = 0.5$, $q \approx 0.809$ e $q^{64} \approx 1.3 \cdot 10^{-6}$. Per $r = 0.6$, $q \approx 0.971$, e l'errore diminuisce lentamente. Per $r = 0.3$ e $N \ge 64$, l'errore di aliasing è inferiore a $10^{-20}$, e resta l'errore di arrotondamento @eq:cif-rounding: circa $\varepsilon \cdot 1.6 \cdot 0.3^{-n}/a_n$, maggiore per $a_{20}$ che per $a_{10}$.
:::

::: solution exr:cif-lean
Il lemma `Differentiable.apply_eq_apply_of_bounded` è il teorema di Liouville in Mathlib: una funzione derivabile su $\mathbb{C}$ con immagine limitata assume lo stesso valore in due punti qualsiasi. La limitatezza dell'immagine si ottiene da `isBounded_iff_forall_norm_le`. Il teorema fondamentale dell'algebra è `Complex.exists_root`. Il codice è stato verificato con Lean e Mathlib.

```lean
import Mathlib

example (f : ℂ → ℂ) (hf : Differentiable ℂ f) (M : ℝ)
    (hM : ∀ z, ‖f z‖ ≤ M) : ∃ c, ∀ z, f z = c :=
  ⟨f 0, fun z => hf.apply_eq_apply_of_bounded
    (isBounded_iff_forall_norm_le.2 ⟨M, by rintro _ ⟨x, rfl⟩; exact hM x⟩) z 0⟩

example (p : Polynomial ℂ) (hp : 0 < p.degree) : ∃ z, p.IsRoot z :=
  Complex.exists_root hp
```
:::

::: solution exr:cif-mean-square
1. Sulla circonferenza, $f(r e^{it}) = \sum_n a_n r^n e^{int}$, e $\sum_n |a_n| r^n$ converge, poiché $r$ è minore del raggio di convergenza. Quindi la serie doppia
$$ |f(r e^{it})|^2 = \sum_{m, n} a_m \bar a_n r^{m + n} e^{i(m - n)t} $$
converge uniformemente in $t$, e si può integrare termine a termine. L'integrale di $e^{i(m - n)t}$ su $[0, 2\pi]$ vale $2\pi$ per $m = n$ e $0$ altrimenti.
2. Ciascun termine della somma è al più la somma, e la media di $|f|^2$ è al più $\max_{C(0, r)} |f|^2$.
3. Sia $M = |f(0)| = |a_0|$. Per ogni $r < R$, il punto 1 dà $\sum_n |a_n|^2 r^{2n} \le M^2 = |a_0|^2$. Quindi $a_n = 0$ per $n \ge 1$, e $f = a_0$ su $D(0, R)$.
:::

::: solution exr:cif-poisson
Sia $f$ olomorfa su $D(0, R)$ con $R > 1$. Poniamo $\zeta = e^{it}$, così $d\zeta = i \zeta \, dt$ e $\bar \zeta = 1/\zeta$. La formula di Cauchy diventa
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\zeta}{\zeta - z} \, dt . $$
La funzione $\zeta \mapsto f(\zeta) \bar z/(1 - \bar z \zeta)$ è olomorfa sul disco $|\zeta| < \min(R, 1/|z|)$, che contiene il disco unitario chiuso (per $z = 0$ vale $0$). Per il @thm:cint-cauchy-disc il suo integrale lungo la circonferenza è $0$:
$$ 0 = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\bar z \zeta}{1 - \bar z \zeta} \, dt = \frac{1}{2\pi} \int_0^{2\pi} f(\zeta) \, \frac{\bar z}{\bar \zeta - \bar z} \, dt . $$
Somma le due equazioni. Con $|\zeta| = 1$,
$$ \frac{\zeta}{\zeta - z} + \frac{\bar z}{\bar \zeta - \bar z} = \frac{\zeta (\bar \zeta - \bar z) + \bar z (\zeta - z)}{|\zeta - z|^2} = \frac{1 - |z|^2}{|\zeta - z|^2} . $$
:::

::: solution exr:cif-real-on-real
Per il @thm:cif-analytic, $f(z) = \sum_n a_n z^n$ per ogni $z$, con $a_n = f^{(n)}(0)/n!$. Sull'asse reale la derivata complessa è il limite dei rapporti incrementali reali, quindi le derivate di $f$ sono reali sull'asse, e ogni $a_n$ è reale. Lo stesso vale per i coefficienti in un punto reale qualsiasi $c$. Quindi $f(\bar z) = \sum_n a_n \bar z^n = \overline{\sum_n a_n z^n} = \overline{f(z)}$.

Una seconda dimostrazione usa il @thm:cif-identity: la funzione $g(z) = \overline{f(\bar z)}$ è intera, poiché il suo rapporto incrementale in $z$ è il coniugato di quello di $f$ in $\bar z$. Coincide con $f$ su $\mathbb{R}$, quindi $g = f$.
:::

::: solution exr:cif-polynomial-bound
Sia $p(z) = c_0 + c_1 z + \dots + c_n z^n$. Allora $q(z) = z^n p(1/z) = c_0 z^n + \dots + c_n$ è un polinomio. Per $|z| = 1$, $|q(z)| = |p(1/z)| \le M$, poiché $|1/z| = 1$. Per il @cor:cif-maximum-boundary, $|q(w)| \le M$ per $|w| \le 1$. Per $|z| \ge 1$ poni $w = 1/z$. Allora $|p(z)| = |q(w)|/|w|^n \le M |z|^n$.
:::

::: solution exr:cif-general-derivatives
Sia $F(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta$ per $z \notin \Gamma^*$. Fissa $z_0 \in U \setminus \Gamma^*$, e sia $d > 0$ abbastanza piccolo che $D(z_0, d) \subseteq U$ e $d \le \operatorname{dist}(z_0, \Gamma^*)$. Per $|z - z_0| \le d/2$ e $\zeta \in \Gamma^*$,
$$ \frac{1}{\zeta - z} = \sum_{k = 0}^{\infty} \frac{(z - z_0)^k}{(\zeta - z_0)^{k + 1}} , $$
e i termini sono al più $2^{-k}/d$, quindi la serie converge uniformemente su $\Gamma^*$. Per la @prop:cint-uniform-limit si può integrare termine a termine:
$$ F(z) = \sum_{k = 0}^{\infty} c_k (z - z_0)^k, \qquad c_k = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{(\zeta - z_0)^{k + 1}} \, d\zeta . $$
Quindi $F^{(k)}(z_0) = k! \, c_k$ per la @prop:cps-coefficients. D'altra parte, il @thm:cif-general-formula dà $F(z) = n(\Gamma, z) f(z)$ su $D(z_0, d)$, e l'indice è costante su questo disco. Quindi $F^{(k)}(z_0) = n(\Gamma, z_0) f^{(k)}(z_0)$.
:::

::: solution exr:cif-dixon-lemma
1. Sia $K \subseteq U$ compatto. L'insieme $\Gamma^* \times K$ è compatto e contenuto in $U \times U$, e $g$ è continua su questo insieme per il @lem:cif-difference-quotient. Per il @thm:mcont-heine-cantor è uniformemente continua. Sia $h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta$. Per $z, z_0$ in un disco chiuso $K \subseteq U$, il @thm:cint-estimate dà
$$ |h(z) - h(z_0)| \le \frac{L(\Gamma)}{2\pi} \max_{\zeta \in \Gamma^*} |g(\zeta, z) - g(\zeta, z_0)| , $$
che tende a $0$ per $z \to z_0$. Quindi $h$ è continua.
2. Sia $T \subseteq U$ un triangolo chiuso. Parametrizza i lati di $\partial T$ e i pezzi lisci di $\Gamma$ su intervalli compatti. La funzione integranda dell'integrale doppio è continua su ogni prodotto di due di questi intervalli. Per il @thm:fubini-box,
$$ \oint_{\partial T} h(z) \, dz = \frac{1}{2\pi i} \oint_\Gamma \Big( \oint_{\partial T} g(\zeta, z) \, dz \Big) d\zeta . $$
Per ogni $\zeta$, la funzione $z \mapsto g(\zeta, z)$ è continua su $U$ e olomorfa escluso $\zeta$, quindi l'integrale interno è $0$ per il @thm:cint-goursat. Per il @thm:cif-morera, $h$ è olomorfa.
3. Per il viceversa, sia $a \notin U$. La funzione $1/(z - a)$ è olomorfa su $U$, e il suo integrale lungo $\Gamma$ è $2\pi i \, n(\Gamma, a)$. Quindi se $\oint_\Gamma f = 0$ per ogni $f$ olomorfa su $U$, allora $n(\Gamma, a) = 0$.
:::
