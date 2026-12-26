---
title: Soluzioni
source: content/N6-measure/06-convergence-theorems/solutions.md
source_hash: "2b7e80b3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mct-escape
1. Ciascun $x$ appartiene a $[n, 2n]$ solo per $\frac{x}{2} \le n \le x$, quindi $f_n(x) = 0$ per $n > x$ e $\int \lim_n f_n = 0$. Ma $\int f_n = n \to \infty$. L'inviluppo più piccolo è $\sup_n f_n = \mathbf{1}_{[1, \infty)}$, poiché ogni $x \ge 1$ appartiene a $[n, 2n]$ per $n = \lfloor x \rfloor$.
2. No. Per ogni $n$, $\sup_{(0, 1]} |t_n - 0| = n$, che non tende a $0$.
3. $\int f_n = n^2 \cdot \frac1n = n \to \infty$, mentre $f_n \to 0$ in ogni punto. La massa va verso l'alto, come per i picchi, e cresce senza limite.
:::

::: answer chk:mct-monotone
1. $x^{-1/3} > n$ esattamente quando $x < n^{-3}$. Quindi l'integrale è $n \cdot n^{-3} + \int_{n^{-3}}^1 x^{-1/3} \, dx = n^{-2} + \frac32 (1 - n^{-2}) = \frac32 - \frac{1}{2n^2}$, e il limite è $\frac32 = \int_0^1 x^{-1/3} \, dx$.
2. Dà $\psi_k \le \psi_{k + 1}$: ogni termine $\varphi_{n, k}$ del massimo $\psi_k$ è al più il termine $\varphi_{n, k + 1}$ di $\psi_{k + 1}$. Senza questa condizione le $\psi_k$ possono non crescere, e il @thm:lint-simple-increasing non si applica.
3. $\nu([\frac12, 3]) = \int_{[1/2, 3]} 2 \cdot \mathbf{1}_{[0, 1]} \, dm = 2 \cdot \frac12 = 1$, e $\int x \, d\nu = \int_0^1 2x \, dx = 1$ per l'@eq:mct-density.
:::

::: answer chk:mct-fatou
1. $\liminf_n f_n = \min(\mathbf{1}_{[0, 1]}, 2 \cdot \mathbf{1}_{[0, 1/2]}) = \mathbf{1}_{[0, 1/2]}$, con integrale $\frac12$. Ogni $\int f_n = 1$. Quindi l'@eq:mct-fatou dà $\frac12 \le 1$.
2. $g_k = \inf_{n \ge k} f_n$ è l'estremo inferiore di una successione di funzioni misurabili, e il @thm:mfn-limits la rende misurabile. Il limite di $f_n$ può non esistere, ma l'estremo inferiore esiste sempre.
3. $f_n = n^2 \mathbf{1}_{(0, 1/n)}$ su $\mathbb{R}$. Per $x \le 0$ ogni $f_n(x) = 0$, e per $x > 0$ si ha $f_n(x) = 0$ appena $\frac1n \le x$. Il suo integrale è $n$.
:::

::: answer chk:mct-dominated
1. Poiché $2nx \le 1 + n^2 x^2$, le funzioni sono al più $\frac12$, un inviluppo integrabile su $[0, 1]$. Per $x > 0$ tendono a $0$. Quindi il limite è $0$. Una verifica: l'integrale è $\frac{\ln(1 + n^2)}{2n} \to 0$.
2. Se $\int 2g = \infty$, la disuguaglianza dà $\infty \le \infty - \limsup_n \int |f_n - f|$, che non dice nulla, e $\infty - \infty$ non ha significato.
3. Sì: $m([0, 1]) = 1$, $|x^n| \le 1$, e $x^n \to 0$ per $x < 1$, quindi quasi ovunque. Il limite di $\int_0^1 x^n \, dx = \frac{1}{n + 1}$ è $0$.
:::

::: answer chk:mct-parameter
1. $\partial_t e^{tx} = x e^{tx}$, e per $|t| < 1$ ha come inviluppo la costante $e$ su $[0, 1]$. Quindi $F'(0) = \int_0^1 x \, dx = \frac12$. Dalla formula, $F(t) = \frac{e^t - 1}{t} = 1 + \frac{t}{2} + \frac{t^2}{6} + \cdots$, quindi $F'(0) = \frac12$.
2. Un inviluppo per ogni $t > 0$ deve essere almeno $\sup_{t > 0} e^{-tx} |\sin x| = |\sin x|$, che non è integrabile su $(0, \infty)$.
3. $F(t) = t$ per $t \in [0, 1]$, che è continua. Per $t_0 = \frac12$, l'applicazione $t \mapsto \mathbf{1}_{[0, t]}(x)$ è continua per ogni $x \ne \frac12$, quindi quasi ovunque, e la costante $1$ è un inviluppo integrabile su $[0, 1]$. Quindi il teorema si applica.
:::

::: answer chk:mct-uniform-integrability
1. Per $M < 1$, $\tau(M) = \sup_A \mu(A) = \mu(X)$. Per $M \ge 1$, $\{\mathbf{1}_A > M\} = \varnothing$, quindi $\tau(M) = 0$. La famiglia è uniformemente integrabile.
2. Sì. $\int (n \mathbf{1}_{(0, 1/n^2)})^2 = n^2 \cdot \frac{1}{n^2} = 1$ per ogni $n$, quindi $\tau(M) \le \frac1M$ per il secondo fatto.
3. Qui $m([0, \infty)) = \infty$, quindi la costante $2M$ non è un inviluppo integrabile. Infatti, per $M \ge 1$, $\varphi_M(w_n) = w_n$ e $\int |\varphi_M(w_n) - 0| = 1$ per ogni $n$.
:::

::: answer chk:mct-series
1. Qui $\int_0^1 \frac{x^k}{k^2} \, dx = \frac{1}{k^2 (k + 1)}$, e queste hanno una somma finita. Quindi l'integrale è $\sum_{k \ge 1} \frac{(-1)^k}{k^2 (k + 1)}$.
2. La stima $\frac{1}{N (N + 1)^N}$ è circa $2.9 \cdot 10^{-9}$ per $N = 8$ e $1.1 \cdot 10^{-10}$ per $N = 9$. Quindi servono $N = 9$ termini.
3. $\sum_n \frac1n = \infty$. Un punto $x > 0$ appartiene a $[0, \frac1n]$ solo per $n \le \frac1x$, e $0$ appartiene a tutti. Quindi $\limsup_n A_n = \{0\}$, con misura $0$. Una somma divergente non costringe $\limsup_n A_n$ a essere grande.
:::

::: answer chk:mct-link-p1
1. Convergenza dominata, con inviluppo $|X|$: $|X_n| \le |X|$, e $X_n \to X$ in ogni esito.
2. $\mathbb{E}[N] = 6$ e $m = \frac72$, quindi la media della somma è $21$. I lanci del dado sono indipendenti e $N$ è un tempo di arresto.
3. In quel caso $\{N \ge 2\} = \{X_2 = 1\}$. Questo evento non è indipendente da $X_2$.
:::

## Esercizi

::: solution exr:mct-hypotheses
1. Le funzioni crescono verso $\mathbf{1}_{[0, \infty)}$, e $\int f_n = n \to \infty = \int f$. Il teorema della convergenza monotona si applica. Il teorema della convergenza dominata non si applica: l'inviluppo più piccolo è $\mathbf{1}_{[0, \infty)}$, che non è integrabile.
2. $x^n \to 0$ per $x < 1$, quindi $f = 0$ quasi ovunque, e $\int_0^1 x^n \, dx = \frac{1}{n + 1} \to 0$. La costante $1$ è un inviluppo integrabile su $[0, 1]$, quindi il teorema della convergenza dominata si applica. La successione decresce, quindi il teorema della convergenza monotona non si applica come enunciato, ma si applica l'@exr:mct-decreasing.
3. $e^{-nx} \to 0$ per $x > 0$, quindi $f = 0$ quasi ovunque, e $\int_0^\infty e^{-nx} \, dx = \frac1n \to 0$. L'inviluppo $e^{-x}$ è integrabile, quindi il teorema della convergenza dominata si applica. Anche qui la successione decresce.
:::

::: solution exr:mct-nxn
$\int_0^1 n x^n \, dx = \frac{n}{n + 1} \to 1$. Per $x < 1$, $n x^n \to 0$, quindi il limite è $0$ quasi ovunque. La massa si sposta verso il punto $1$, come un picco. Per $x$ vicino a $1$, con $n = \lfloor \frac{1}{1 - x} \rfloor$, si ottiene $n x^n \ge \frac{c}{1 - x}$ per una costante $c > 0$, poiché $x^n \ge x^{1/(1-x)} \to e^{-1}$. Quindi $\sup_n n x^n \ge \frac{c}{1 - x}$ vicino a $1$, e il suo integrale è infinito.
:::

::: solution exr:mct-decreasing
Poiché $\int f_1 < \infty$, $f_1$ è finita quasi ovunque (@prop:lint-finite-ae). Fuori da questo insieme di misura nulla, $g_n = f_1 - f_n$ è definita, $0 \le g_1 \le g_2 \le \cdots$, e $g_n \to f_1 - f$. Per il @thm:mct-monotone, $\int (f_1 - f_n) \to \int (f_1 - f)$. Tutti questi integrali sono finiti, e $\int (f_1 - f_n) = \int f_1 - \int f_n$ per il @thm:lint-additive, e analogamente per $f$. Sottraendo da $\int f_1$: $\int f_n \to \int f$. Per $f_n = \mathbf{1}_{[n, \infty)}$ il limite è $0$, ma ogni $\int f_n = \infty$.
:::

::: solution exr:mct-dct-example
Sia $f_n(x) = (1 + \frac{x}{n})^{-n} \sin \frac{x}{n}$ su $[0, \infty)$. Per $n \ge 2$, $(1 + \frac{x}{n})^n \ge (1 + \frac{x}{2})^2$, quindi $|f_n(x)| \le (1 + \frac{x}{2})^{-2}$, il cui integrale è $2$. Per ogni $x$, $\sin \frac{x}{n} \to 0$ e il primo fattore è al più $1$, quindi $f_n(x) \to 0$. Per il @thm:mct-dominated il limite è $0$.
:::

::: solution exr:mct-gaussian-derivative
$\partial_t e^{-t x^2} = -x^2 e^{-t x^2}$, e per $t > \delta$ si ha l'inviluppo $x^2 e^{-\delta x^2}$, che è integrabile su $[0, \infty)$. Per il @thm:mct-parameter-derivative su $(\delta, \infty)$, per ogni $\delta > 0$,
$$ -\int_0^\infty x^2 e^{-t x^2} \, dx = F'(t) = -\frac{\sqrt \pi}{4} t^{-3/2} . $$
Per $t = 1$, $\int_0^\infty x^2 e^{-x^2} \, dx = \frac{\sqrt \pi}{4} \approx 0.4431$. Derivando ancora una volta, con inviluppo $x^4 e^{-\delta x^2}$: $\int_0^\infty x^4 e^{-t x^2} \, dx = \frac{3 \sqrt \pi}{8} t^{-5/2}$, quindi per $t = 1$ è $\frac{3 \sqrt \pi}{8} \approx 0.6647$.
:::

::: solution exr:mct-fatou-strict
Per ogni $x$, $f_n(x)$ assume il valore $1$ per infiniti $n$, e mai meno. Quindi $\liminf_n f_n = 1$, con integrale $1$, mentre ogni $\int f_n = \frac32$. Quindi $1 < \frac32$. Per la seconda domanda, prendi $f_n = 1 + n^2 \mathbf{1}_{(0, 1/n)}$ su $[0, 1]$. Allora $\liminf_n f_n = 1$ in ogni punto, e $\int f_n = 1 + n \to \infty$.
:::

::: solution exr:mct-density-chain
Per $A$ misurabile, l'@eq:mct-density per $\nu$ con $f = h \mathbf{1}_A \ge 0$ dà $\rho(A) = \int_A h \, d\nu = \int h \mathbf{1}_A g \, d\mu = \int_A hg \, d\mu$. Quindi $\rho = (hg) \cdot \mu$. Nell'esempio, $\rho([0, \frac12]) = \int_0^{1/2} 2x \, dx = \frac14$.
:::

::: solution exr:mct-series-limit
Su $\mathbb{N}$ con la misura di conteggio, una funzione è una successione e il suo integrale è la sua somma (@prop:lint-counting). Le funzioni $k \mapsto a_{n, k}$ tendono a $k \mapsto a_k$ in ogni punto, con inviluppo $k \mapsto b_k$, che è integrabile poiché $\sum_k b_k < \infty$. Quindi il @thm:mct-dominated dà $\sum_k a_{n, k} \to \sum_k a_k$.

Per l'esempio, sia $a_{n, k} = \binom{n}{k} n^{-k}$ per $k \le n$ e $0$ per $k > n$. Allora
$$ a_{n, k} = \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n - 1}{n} \cdots \frac{n - k + 1}{n} , $$
quindi $0 \le a_{n, k} \le \frac{1}{k!}$ e $a_{n, k} \to \frac{1}{k!}$. Con $b_k = \frac{1}{k!}$, le somme $\sum_k a_{n, k} = (1 + \frac1n)^n$ tendono a $\sum_k \frac{1}{k!} = e$.
:::

::: solution exr:mct-second-dream
Su $(0, 1]$, $x^x = e^{x \ln x} = \sum_{k \ge 0} \frac{(x \ln x)^k}{k!}$. Come nella dimostrazione della @prop:mct-sophomore, $\int_0^1 \frac{|x \ln x|^k}{k!} \, dx = \frac{1}{(k + 1)^{k + 1}}$, e queste hanno una somma finita. Per il @cor:mct-series-signed, poiché $(x \ln x)^k = (-1)^k |x \ln x|^k$,
$$ \int_0^1 x^x \, dx = \sum_{k \ge 0} \frac{(-1)^k}{(k + 1)^{k + 1}} = \sum_{n \ge 1} \frac{(-1)^{n + 1}}{n^n} . $$
I termini decrescono a $0$ in valore assoluto, quindi l'errore dopo $N$ termini è al più il termine successivo $(N + 1)^{-(N + 1)}$. Per $N = 8$ è $9^{-9} \approx 2.6 \cdot 10^{-9}$, e per $N = 9$ è $10^{-10}$. La somma parziale è $0.7834305082$ per $N = 8$ e $0.7834305108$ per $N = 9$, quindi $\int_0^1 x^x \, dx = 0.78343051$ con otto cifre decimali.
:::

::: solution exr:mct-lean
Mathlib enuncia il lemma per una qualsiasi misura, con la somma delle misure in $[0, \infty]$.

```lean
import Mathlib.MeasureTheory.Measure.Basic
import Mathlib.MeasureTheory.OuterMeasure.BorelCantelli

open MeasureTheory Filter ENNReal

theorem borel_cantelli_one {α : Type*} [MeasurableSpace α] (μ : Measure α)
    (s : ℕ → Set α) (hs : ∑' i, μ (s i) ≠ ∞) :
    μ (limsup s atTop) = 0 :=
  measure_limsup_atTop_eq_zero hs
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:mct-sinc-limit
1. L'integrazione per parti dà
$$ \int_R^S h(x) \sin x \, dx = h(R) \cos R - h(S) \cos S + \int_R^S h'(x) \cos x \, dx . $$
Poiché $h' \le 0$, l'ultimo integrale è in valore assoluto al più $\int_R^S |h'| = h(R) - h(S)$. Quindi tutto è al più $h(R) + h(S) + h(R) - h(S) = 2 h(R)$.
2. Con $h(x) = \frac1x$, la parte 1 dà $\big| \int_R^S \frac{\sin x}{x} \, dx \big| \le \frac2R$ per $S > R$. Quindi gli integrali su $(0, R]$ formano una famiglia di Cauchy al crescere di $R$, e $I$ esiste, con $\big| I - \int_0^R \frac{\sin x}{x} \, dx \big| \le \frac2R$. Con $h(x) = \frac{e^{-tx}}{x}$, che decresce e soddisfa $h(R) \le \frac1R$, la parte 1 dà $\big| \int_R^S e^{-tx} \frac{\sin x}{x} \, dx \big| \le \frac2R$. Fai tendere $S$ a $\infty$. L'integrale dell'@eq:mct-sinc-laplace converge assolutamente, quindi gli integrali su $(0, S]$ tendono a $F(t)$, e si ottiene la stima.
3. Su $(0, R]$, le funzioni $e^{-tx} \frac{\sin x}{x}$ tendono a $\frac{\sin x}{x}$ per $t \to 0$, con inviluppo $1$ su un insieme di misura finita. Per il @cor:mct-bounded, applicato lungo ogni successione $t_n \to 0$, gli integrali convergono. Quindi, per ogni $R$,
$$ \limsup_{t \to 0} |F(t) - I| \le \frac2R + 0 + \frac2R . $$
Dunque $F(t) \to I$. Ma $F(t) = \frac{\pi}{2} - \arctan t \to \frac{\pi}{2}$. Quindi $I = \frac{\pi}{2}$.
:::

::: solution exr:mct-vitali-converse
Sia $\varepsilon > 0$. Scegli $N$ tale che $\int |f_n - f| < \varepsilon$ per $n > N$. Le funzioni $f, f_1, \dots, f_N$ sono in numero finito e integrabili. Per il @thm:lint-absolute-continuity esiste $\delta > 0$ tale che $\int_A |g| < \varepsilon$ ogni volta che $\mu(A) < \delta$, per ciascuna di queste $N + 1$ funzioni $g$. Gli integrali $\int |f_n|$ sono limitati da una costante $C$, poiché $\int |f_n| \le \int |f| + \int |f_n - f|$. Per la @prop:lint-markov, $\mu(\{|f_n| > M\}) \le \frac{C}{M} < \delta$ per $M > \frac{C}{\delta}$. Allora, per $n \le N$, $\int_{\{|f_n| > M\}} |f_n| < \varepsilon$. Per $n > N$, con $A = \{|f_n| > M\}$,
$$ \int_A |f_n| \le \int_A |f_n - f| + \int_A |f| < \varepsilon + \varepsilon . $$
Quindi $\tau(M) \le 2\varepsilon$ per ogni $M > \frac{C}{\delta}$.
:::

::: solution exr:mct-ui-equivalent
Sia $\mathcal{F}$ uniformemente integrabile. La parte 1 è il terzo fatto della @sec:mct-uniform-integrability. Per la parte 2, scegli $M$ tale che $\tau(M) < \frac{\varepsilon}{2}$ e poni $\delta = \frac{\varepsilon}{2M}$. Se $\mu(A) < \delta$, allora
$$ \int_A |f| \le \int_{A \cap \{|f| \le M\}} |f| + \int_{\{|f| > M\}} |f| \le M \mu(A) + \tau(M) < \varepsilon . $$
Viceversa, supponi che valgano le parti 1 e 2, con $\int |f| \le C$ per ogni $f \in \mathcal{F}$. Dato $\varepsilon$, prendi $\delta$ dalla parte 2. Per la @prop:lint-markov, $\mu(\{|f| > M\}) \le \frac{C}{M} < \delta$ per $M > \frac{C}{\delta}$ e per ogni $f$. Quindi $\int_{\{|f| > M\}} |f| < \varepsilon$ per ogni $f$, e $\tau(M) \le \varepsilon$.
:::

::: solution exr:mct-densities-converge
Poiché $(f - f_n)^+ \le f$, $f$ è integrabile, e $(f - f_n)^+ \to 0$ quasi ovunque, il @thm:mct-dominated dà $\int (f - f_n)^+ \to 0$. Per un numero reale $y$, $|y| = 2 y^+ - y$, quindi $|f_n - f| = 2 (f - f_n)^+ - (f - f_n)$, e
$$ \int |f_n - f| = 2 \int (f - f_n)^+ + \int f_n - \int f \to 0 + 0 . $$
I picchi hanno $\int t_n = 1$ ma il limite $0$ ha integrale $0$, quindi in quel caso $\int f_n \to \int f$ non vale. La condizione $\int f_n \to \int f$ è esattamente ciò che impedisce alla massa di sfuggire.
:::

::: solution exr:mct-levi
Sia $G = \sum_k g_k$. Per la @prop:mct-series, $\int G = \sum_k \int g_k < \infty$. Quindi $G$ è integrabile, ed è finita quasi ovunque per la @prop:lint-finite-ae.

Per la seconda parte, sia $g_k = \frac1k \mathbf{1}_{[0, 1]}$. Allora $\int g_k = \frac1k \to 0$, ma $\sum_k g_k = \infty$ in ogni punto di $[0, 1]$.
:::
