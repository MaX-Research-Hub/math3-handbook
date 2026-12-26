---
title: Soluzioni
source: content/N6-measure/08-lp-spaces/solutions.md
source_hash: "06c5cd32"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lsp-norms
1. $\lVert f \rVert_1 = \frac12$, $\lVert f \rVert_2 = (\frac13)^{1/2} \approx 0.577$ e $\lVert f \rVert_\infty = 1$.
2. $7$, $5$ e $4$.
3. L'insieme $\{|f| > 1\}$ è ora il punto $\frac12$, un insieme di misura nulla. Quindi $1$ è ancora il più piccolo $M$ tale che $|f| \le M$ quasi ovunque.
:::

::: answer chk:lsp-holder
1. $\frac43$ e $5$.
2. $ab = 3$ e $\frac{a^2}{2} + \frac{b^2}{2} = 5$, quindi $3 \le 5$. L'uguaglianza richiede $b = a^{p - 1} = 3$.
3. $\int_0^1 x^{-p/3} \, dx < \infty$ esattamente per $p < 3$. La funzione non è limitata, quindi non appartiene a $L^\infty$.
:::

::: answer chk:lsp-complete
1. $h_{k+1} - h_k = 2^{-k} \mathbf{1}_{[0, 2^{-k}]}$, quindi la sua norma è $4^{-k}$. L'inviluppo è $G = \sum_{j \ge 1} 2^{-j} \mathbf{1}_{[0, 2^{-j}]}$, che vale $1 - 2^{-m}$ su $(2^{-m-1}, 2^{-m}]$, con $\int G = \sum_j 4^{-j} = \frac13$.
2. Per la disuguaglianza di Minkowski, $\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + \sum_{j < K} \lVert h_{j+1} - h_j \rVert_p$, e ogni termine della somma è al più $2^{-j}$.
3. Sì, poiché $\lVert f_m - f_n \rVert_\infty \le \sup |f_m - f_n|$.
:::

::: answer chk:lsp-dense
1. $\frac{1}{2n} \le 0.01$ richiede $n \ge 50$.
2. Gli intervalli $[0, 2]$ e $[-h, 2 - h]$ differiscono per due pezzi di lunghezza $|h|$, quindi la norma è $2|h|$.
3. Poiché $a^+ - a^- = a$, la differenza è $t_1 + \sum_{j < k} (t_{j+1} - t_j) = t_k$.
:::

::: answer chk:lsp-modes
1. Quasi ovunque: sì, poiché $f_n(x) = 0$ per $n > 1/x$, quindi fa eccezione solo $x = 0$. In misura e in $L^1$: sì, poiché $\lVert f_n \rVert_1 = \frac1n$. In $L^\infty$: no, poiché $\lVert f_n \rVert_\infty = 1$.
2. L'insieme è $(0, \frac1n)$, di misura $\frac1n$.
3. L'ipotesi che la misura sia finita: qui $m(\mathbb{R}) = \infty$. I gradini tendono a $0$ ovunque, ma $m\{\mathbf{1}_{[n, n + 1]} > \frac12\} = 1$.
:::

::: answer chk:lsp-convolution
1. $f * g(x) = m([0, 1] \cap [x - 2, x])$ cresce da $0$ a $1$ su $[0, 1]$, vale $1$ su $[1, 2]$ e decresce a $0$ su $[2, 3]$. Per $p = \infty$: $1 \le 1 \cdot 1$. Per $p = 1$: $\int f * g = 2 = 1 \cdot 2$, un'uguaglianza.
2. Il valore è $\int_{x - 1}^{x} \varphi_\varepsilon$, che vale $1$ quando $[-\varepsilon, \varepsilon] \subseteq [x - 1, x]$, cioè per $\varepsilon \le x \le 1 - \varepsilon$.
3. La disuguaglianza di Hölder maggiora $\int |g(x - y)| \varphi_\varepsilon(y) \, dy$ con $\lVert g \rVert_p \lVert \varphi_\varepsilon \rVert_q$ in ogni $x$, quindi non si perde nessun punto.
:::

::: answer chk:lsp-hilbert
1. La costante è $\int_0^1 x^2 \, dx = \frac13$. Il quadrato della distanza è $\frac15 - \frac19 = \frac{4}{45}$, quindi la distanza è $\frac{2}{3 \sqrt 5} \approx 0.298$.
2. $\lVert x + y \rVert_\infty = \lVert x - y \rVert_\infty = 1$, quindi il primo membro è $2$. Il secondo membro è $4$.
3. $g(x) = x$. La migliore costante $A$ è $\lVert g \rVert_2 = \frac{1}{\sqrt 3}$, raggiunta per $f = g$.
:::

::: answer chk:lsp-compact
1. Sono limitati, e $\lVert \tau_h f - f \rVert_1 = 2|h|$ per $|h| \le 1$ per ciascuno. La condizione sulle code non vale: per $k > R$ tutta la massa $1$ sta in $|x| > R$.
2. Su $[0, 1 - h]$, $\sin(2 \pi k (x + h)) = -\sin(2 \pi k x)$, quindi lì la differenza è $-2 w_k$. Il quadrato della sua norma è circa $4 \cdot \frac12 = 2$, quindi la norma è circa $\sqrt 2$.
3. Sì. L'applicazione $t \mapsto \mathbf{1}_{[0, t]}$ è continua in $L^1$, poiché $\lVert \mathbf{1}_{[0, s]} - \mathbf{1}_{[0, t]} \rVert_1 = |s - t|$. Quindi l'insieme è l'immagine del compatto $[0, 1]$, ed è compatto.
:::

::: answer chk:lsp-link-p1
1. $\frac12$, $\frac{1}{\sqrt 3} \approx 0.577$ e $1$.
2. In probabilità, poiché $\mathbb{P}(X_n > \varepsilon) \le \frac1n$, e in $L^p$ per $p < \infty$, poiché $\lVert X_n \rVert_p = n^{-1/p}$. Non in $L^\infty$, e non sempre quasi certamente: metti intervalli di lunghezza $\frac1n$ uno dopo l'altro su $[0, 1)$, ricominciando da capo alla fine. Poiché $\sum \frac1n = \infty$, ricoprono ogni punto infinite volte.
3. $\sigma = \frac12$, quindi $\lVert \overline{X}_n - \frac12 \rVert_2 = \frac{1}{2 \sqrt n}$.
:::

## Esercizi

::: solution exr:lsp-indicator
Per $p < \infty$, $\int |c \mathbf{1}_A|^p = |c|^p \mu(A)$, quindi $\lVert c \mathbf{1}_A \rVert_p = |c| \mu(A)^{1/p}$. Poiché $\mu(A) > 0$, $\lVert c \mathbf{1}_A \rVert_\infty = |c|$. Se $\mu(A) = \infty$, allora $\mathbf{1}_A$ appartiene solo a $L^\infty$.
:::

::: solution exr:lsp-conjugate
I coniugati sono $3$, $2$ e $\frac32$. Da $\frac1p + \frac1q = 1$ si ottiene $p + q = pq$, quindi $(p - 1)(q - 1) = pq - p - q + 1 = 1$, e $q = 1 + \frac{1}{p - 1} = \frac{p}{p - 1}$.
:::

::: solution exr:lsp-inverse-sqrt
Su $(0, 1)$, $\int_0^1 x^{-ap} \, dx < \infty$ esattamente quando $ap < 1$. La funzione non è limitata vicino a $0$, quindi non appartiene a $L^\infty(0, 1)$. Su $(1, \infty)$, $\int_1^\infty x^{-ap} \, dx < \infty$ esattamente quando $ap > 1$, e $x^{-a} \le 1$ dà $L^\infty$. Su $(0, \infty)$ un $p$ finito richiederebbe $ap < 1$ e $ap > 1$, e per $p = \infty$ la funzione non è limitata vicino a $0$.
:::

::: solution exr:lsp-decay
Per $1 < s < \infty$, $\int_{\mathbb{R}} (1 + |x|)^{-s} \, dx = \frac{2}{s - 1}$, e per $s = 1$ l'integrale è $\infty$. La funzione è al più $1$. Questo dimostra la prima affermazione. Ora $(1 + |x|)^{-1/p}$ appartiene a $L^r$, poiché $\frac rp > 1$, ma non a $L^p$. E $x^{-1/r} \mathbf{1}_{(0, 1)}$ appartiene a $L^p$, poiché $\frac pr < 1$, ma non a $L^r$.
:::

::: solution exr:lsp-ell-p
$\sum_k k^{-r/p} < \infty$ per $r < \infty$, poiché $\frac rp > 1$, e $k^{-1/p} \le 1$ per $r = \infty$. Ma $\sum_k (k^{-1/p})^p = \sum_k \frac1k = \infty$.
:::

::: solution exr:lsp-typewriter
La funzione $f_n$ è l'indicatrice di un pezzo di lunghezza $2^{-k}$, con $2^k \le n + 1 < 2^{k+1}$. Quindi $\lVert f_n \rVert_p = 2^{-k/p} \to 0$, e $m\{f_n > \varepsilon\} \le 2^{-k} \to 0$. Ma $\lVert f_n \rVert_\infty = 1$. Il primo pezzo del passaggio con pezzi di lunghezza $2^{-k}$ è $[0, 2^{-k}]$, e queste indicatrici tendono a $0$ in ogni $x > 0$.
:::

::: solution exr:lsp-three-holder
Sia $\frac1s = \frac1q + \frac1r$, quindi $s > 1$ e $s$ è il coniugato di $p$. La disuguaglianza di Hölder dà $\int |f g h| \le \lVert f \rVert_p \lVert g h \rVert_s$. Gli esponenti $\frac qs$ e $\frac rs$ sono coniugati, quindi un'altra volta la disuguaglianza di Hölder dà
$$ \int |g|^s |h|^s \le \Big( \int |g|^q \Big)^{s/q} \Big( \int |h|^r \Big)^{s/r} , $$
cioè $\lVert g h \rVert_s \le \lVert g \rVert_q \lVert h \rVert_r$.
:::

::: solution exr:lsp-limit-infinity
Sia $M = \lVert f \rVert_\infty$, e sia $0 < t < M$. L'insieme $A = \{|f| > t\}$ ha $\mu(A) > 0$, e $\mu(A) \le t^{-r} \lVert f \rVert_r^r < \infty$ per la disuguaglianza di Markov. Allora $\lVert f \rVert_p \ge t \mu(A)^{1/p} \to t$, quindi $\liminf_p \lVert f \rVert_p \ge M$. Se $M < \infty$ e $p > r$, allora $|f|^p \le M^{p - r} |f|^r$ quasi ovunque, quindi $\lVert f \rVert_p \le M^{1 - r/p} \lVert f \rVert_r^{r/p} \to M$.
:::

::: solution exr:lsp-interpolation
Scrivi $|f|^p = |f|^{p \theta} |f|^{p (1 - \theta)}$, e usa la disuguaglianza di Hölder con gli esponenti $\frac{p_0}{p \theta}$ e $\frac{p_1}{p (1 - \theta)}$. Sono coniugati, poiché $\frac{p \theta}{p_0} + \frac{p (1 - \theta)}{p_1} = 1$. Quindi
$$ \int |f|^p \le \Big( \int |f|^{p_0} \Big)^{p \theta / p_0} \Big( \int |f|^{p_1} \Big)^{p (1 - \theta) / p_1} = \lVert f \rVert_{p_0}^{p \theta} \lVert f \rVert_{p_1}^{p (1 - \theta)} . $$
Prendi la radice di ordine $p$.
:::

::: solution exr:lsp-escape
Per ogni $x$, $f_k(x) = 0$ quando $k > x$. Ma $m\{f_k > \frac12\} = 1$ e $\lVert f_k \rVert_p = 1$ per ogni $k$ e $p$. La condizione $\mu(X) < \infty$ non è soddisfatta.
:::

::: solution exr:lsp-nearest-step
$V_n$ ha dimensione finita, quindi è chiuso. Sia $P f$ la funzione che vale $c_j = n \int_{I_j} f$ su $I_j = (\frac{j - 1}{n}, \frac jn)$. Allora $\int (f - Pf) \mathbf{1}_{I_j} = 0$ per ogni $j$, quindi $f - Pf \in V_n^\perp$, e si applica il punto 3 del @thm:lsp-projection. Per $f(x) = x$, su ogni $I_j$ l'errore $f - Pf$ è $x - c_j$ dove $c_j$ è il punto medio, quindi $\int_{I_j} (x - c_j)^2 \, dx = \frac{1}{12 n^3}$. Il quadrato della distanza è $\frac{1}{12 n^2}$, e la distanza è $\frac{1}{2 \sqrt 3 \, n}$.
:::

::: solution exr:lsp-mollify-error
Sia $u = \mathbf{1}_{[0, 1]} * \varphi_\varepsilon$, quindi $u(x) = \int_{x - 1}^x \varphi_\varepsilon$, e sia $\Phi(x) = \int_{-\infty}^x \varphi_\varepsilon$. Per $x \le 1 - \varepsilon$ si ha $u(x) = \Phi(x)$ e $\Phi = 1$ su $[\varepsilon, \infty)$. Quindi su $(-\infty, 1 - \varepsilon]$ l'errore è $\Phi$ per $x < 0$ e $1 - \Phi$ per $x \ge 0$. Per il teorema di Tonelli,
$$ \int_{-\infty}^0 \Phi + \int_0^\infty (1 - \Phi) = \int y^- \varphi_\varepsilon(y) \, dy + \int y^+ \varphi_\varepsilon(y) \, dy = \int |y| \varphi_\varepsilon(y) \, dy = \varepsilon \int |y| \varphi(y) \, dy . $$
Poiché $\varphi$ è pari, $u(1 - x) = u(x)$, e l'errore su $[\varepsilon, \infty)$ è lo stesso. I due pezzi $(-\infty, 1 - \varepsilon]$ e $[\varepsilon, \infty)$ ricoprono $\mathbb{R}$ e si sovrappongono su $[\varepsilon, 1 - \varepsilon]$, dove $u = 1$ e l'errore è $0$. Quindi l'errore totale è $2 \varepsilon \int |y| \varphi(y) \, dy$.
:::

::: solution exr:lsp-compute
Il pacchetto `examples/N6/lp` trova i due rapporti come segue. `Trials(p, 10, 10000, 1)` estrae i vettori con un seme fisso e restituisce i rapporti massimi.

```go file=examples/N6/lp/lp.go region=ratios
q := Conjugate(p)
prod := make([]float64, len(a))
sum := make([]float64, len(a))
for i := range a {
    prod[i] = a[i] * b[i]
    sum[i] = a[i] + b[i]
}
h = Norm(prod, 1) / (Norm(a, p) * Norm(b, q))
m = Norm(sum, p) / (Norm(a, p) + Norm(b, p))
```

Per $p = \frac32, 2, 3, 6$ i valori massimi di $H$ sono stati $0.979$, $0.989$, $0.984$ e $0.960$, e i valori massimi di $M$ sono stati $0.981$, $0.974$, $0.987$ e $0.998$. Tutti sono minori di $1$, come dicono le due disuguaglianze. $H$ resta sotto $0.99$, mentre $M$ si avvicina a $1$ per $p$ grandi. L'uguaglianza nella disuguaglianza di Hölder vale per $b_i = |a_i|^{p - 1} \operatorname{sign} a_i$, poiché allora $|b|^q = |a|^p$. L'uguaglianza nella disuguaglianza di Minkowski vale per $b = 2a$. I test del pacchetto verificano entrambi i casi.
:::

::: solution exr:lsp-lean
La funzione `eLpNorm` di Mathlib accetta $p \in [0, \infty]$, e la disuguaglianza triangolare non richiede misurabilità.

```lean
import Mathlib.MeasureTheory.Function.LpSeminorm.TriangleInequality

open MeasureTheory
open scoped ENNReal

theorem minkowski_eLpNorm {α : Type*} [MeasurableSpace α] (μ : Measure α) {p : ℝ≥0∞}
    (hp : 1 ≤ p) (f g : α → ℝ) :
    eLpNorm (f + g) p μ ≤ eLpNorm f p μ + eLpNorm g p μ :=
  eLpNorm_add_le hp
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:lsp-dominated-measure
Se non fosse così, esisterebbero $\delta > 0$ e una sottosuccessione con $\lVert f_k - f \rVert_p \ge \delta$. Converge ancora in misura, quindi per la @prop:lsp-riesz-subsequence un'altra sottosuccessione estratta da questa converge a $f$ quasi ovunque. Allora $|f| \le g$ quasi ovunque, e $|f_k - f|^p \le (2g)^p$, che è integrabile. Per il teorema della convergenza dominata, $\lVert f_k - f \rVert_p \to 0$ lungo questa sottosuccessione, e questo contraddice la scelta di $\delta$.
:::

::: solution exr:lsp-clarkson
1. Dalla parte 2 della @prop:lsp-inclusions per la coppia $(a + b, a - b)$, si ha $|a + b|^p + |a - b|^p \le \big( (a + b)^2 + (a - b)^2 \big)^{p/2} = 2^{p/2} (a^2 + b^2)^{p/2}$. Poiché $t \mapsto t^{p/2}$ è convessa, $\big( \frac{a^2 + b^2}{2} \big)^{p/2} \le \frac{|a|^p + |b|^p}{2}$. Insieme danno la maggiorazione $2^{p/2} \cdot 2^{p/2 - 1} = 2^{p - 1}$.
2. Poniamo $a = f(x)$ e $b = g(x)$, dividiamo per $2^p$ e integriamo.
3. Per la parte 2, $\lVert \frac{f + g}{2} \rVert_p^p \le 1 - \lVert \frac{f - g}{2} \rVert_p^p \le 1 - (\delta / 2)^p$.
:::

::: solution exr:lsp-riesz-dual
1. Per la @prop:lsp-inclusions con $\mu[0, 1] = 1$, $\lVert f \rVert_p \le \lVert f \rVert_2$. Quindi $\Lambda$ è limitato su $L^2$, e la @prop:lsp-l2-functional dà $g \in L^2$ con $\Lambda f = \int f g$ per $f \in L^2$.
2. Sia $g_N = g \mathbf{1}_{\{|g| \le N\}}$. La funzione test $f$ è limitata, quindi appartiene a $L^2$, e $f g = |g_N|^q$. Poiché $(q - 1) p = q$,
$$ \int |g_N|^q = \Lambda f \le C \lVert f \rVert_p = C \Big( \int |g_N|^q \Big)^{1/p} . $$
Quindi $\lVert g_N \rVert_q \le C$, e il teorema della convergenza monotona dà $\lVert g \rVert_q \le C$.
3. Per $f \in L^p$, i troncamenti $f \mathbf{1}_{\{|f| \le N\}}$ appartengono a $L^2$ e tendono a $f$ in $L^p$ per convergenza dominata. Sia $\Lambda f$ sia $\int f g$ variano al più di $C \lVert f - f' \rVert_p$ quando $f$ viene sostituita con $f'$, per la disuguaglianza di Hölder nel secondo caso. Quindi la formula passa al limite.
:::

::: solution exr:lsp-kr-converse
Sia $\delta > 0$, e siano $f_1, \dots, f_N$ i centri di palle di raggio $\delta$ che ricoprono $\mathcal{F}$. Per ogni $f \in \mathcal{F}$ esiste $i$ tale che $\lVert f - f_i \rVert_p < \delta$.

1. $\lVert f \rVert_p < \max_i \lVert f_i \rVert_p + \delta$.
2. Per la @prop:lsp-translation esiste $\eta > 0$ tale che $\lVert \tau_h f_i - f_i \rVert_p < \delta$ per tutti gli $i$ e $|h| < \eta$. Poiché $\tau_h$ conserva le norme, $\lVert \tau_h f - f \rVert_p \le \lVert \tau_h (f - f_i) \rVert_p + \lVert \tau_h f_i - f_i \rVert_p + \lVert f_i - f \rVert_p < 3 \delta$.
3. Per ogni $i$, $|f_i|^p \mathbf{1}_{\{|x| > R\}} \to 0$ al crescere di $R$, con la funzione dominante $|f_i|^p$. Quindi per la convergenza dominata esiste $R$ tale che $\lVert f_i \mathbf{1}_{\{|x| > R\}} \rVert_p < \delta$ per tutti gli $i$. Allora $\lVert f \mathbf{1}_{\{|x| > R\}} \rVert_p < 2 \delta$.
:::
