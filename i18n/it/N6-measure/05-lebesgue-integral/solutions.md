---
title: Soluzioni
source: content/N6-measure/05-lebesgue-integral/solutions.md
source_hash: "6f93ede1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lint-simple
1. La forma standard è $4 \cdot \mathbf{1}_{[0, 1]} + \mathbf{1}_{(1, 4]}$, con integrale $4 + 3 = 7$. Con insiemi sovrapposti, $3 \cdot 1 + 1 \cdot 4 = 7$.
2. Gli integrali sono $3$ e $\infty$.
3. La forma standard vale $0$ su $\mathbb{R} \setminus [0, 1]$, un insieme di misura $\infty$. Il termine $0 \cdot \infty$ deve essere $0$ affinché l'integrale sia $1$.
:::

::: answer chk:lint-nonnegative
1. Per $n = 1$ il troncamento a $1$ entra in gioco: $\varphi_1$ assume i valori $0$, $\frac12$ e $1$ su $[0, \frac14)$, $[\frac14, \frac12)$ e $[\frac12, 1]$, quindi $\int \varphi_1 \, dm = \frac58$. Per $n \ge 2$ il troncamento a $n$ non ha alcun ruolo, e $\varphi_n = 2^{-n} k$ su $[k/2^{n+1}, (k + 1)/2^{n+1})$ per $k = 0, \dots, 2^{n+1} - 1$. Quindi $\int \varphi_n \, dm = 2^{-n} \cdot 2^{-n-1} \sum k = 1 - 2^{-n-1}$, e il limite è $1 = \int_0^1 2x \, dx$.
2. $0 \le \int g \le \int f = 0$, quindi $\int g \, d\mu = 0$.
3. Le $\varphi_n$ crescono verso $\mathbf{1}_{[0, \infty)}$, quindi $\int \mathbf{1}_{[0, \infty)} \, dm = \lim n = \infty$.
:::

::: answer chk:lint-examples
1. Per la @prop:lint-counting, $\sum \big( \frac1n - \frac{1}{n+1} \big) = 1$.
2. $(1 + 1) + (4 + 1) = 7$.
3. $\{f > 0\}$ è l'unione degli insiemi $\{f > 1/n\}$, quindi uno di essi è non numerabile e dunque infinito. Allora $\int f \, d\mu \ge \frac1n \mu\{f > 1/n\} = \infty$.
:::

::: answer chk:lint-integrable
1. $f = x(x - 1)(x + 1)$ è positiva su $(-1, 0) \cup (1, 2]$. Quindi $f^+ = x^3 - x$ su questo insieme e $0$ altrove, e $f^- = x - x^3$ su $[-2, -1) \cup (0, 1)$ e $0$ altrove.
2. No: $\int_1^b \frac{dx}{x} = \log b \to \infty$. Sì: $\int_1^\infty \frac{dx}{x^2} = 1$. Entrambi seguono dal @thm:lint-improper.
3. $m\{|f| \ge 10\} \le \frac{5}{10} = \frac12$.
:::

::: answer chk:lint-riemann
1. Non è integrabile secondo Riemann (@prop:ri-dirichlet). È una funzione semplice con integrale di Lebesgue $m(\mathbb{Q} \cap [0, 1]) = 0$.
2. Sì. $|\cos x / x^2| \le 1/x^2$, quindi l'integrale improprio del valore assoluto converge, e il @thm:lint-improper si applica.
3. Ciascun termine $k \, 2^{-n}$ con $k = \lfloor 2^n f(x_i) \rfloor$ è al più $f(x_i)$ e maggiore di $f(x_i) - 2^{-n}$. Quindi la somma di Lebesgue è minore della somma di Riemann, con uno scarto minore di $2^{-n}$.
:::

::: answer chk:lint-functional
1. $2$, per la parte 2 della @prop:lint-translation con $y = -5$.
2. Per la parte 1, $\int y \, d(T_*m) = \int_0^1 x^2 \, dx = \frac13$.
3. $\delta = 0.0025$. Se $m(A) = a$, allora $\int_A x^{-1/2} \, dx \le \int_0^a x^{-1/2} \, dx = 2\sqrt{a}$, perché $A \setminus (0, a)$ e $(0, a) \setminus A$ hanno la stessa misura e $f \le a^{-1/2}$ sul primo e $f \ge a^{-1/2}$ sul secondo. Per $a < 0.0025$ questo è minore di $0.1$.
:::

::: answer chk:lint-link-p1
1. $X = 1 \cdot \mathbf{1}_{\{X = 1\}} + 2 \cdot \mathbf{1}_{\{X = 2\}} + 3 \cdot \mathbf{1}_{\{X = 3\}}$, quindi $\mathbb{E}[X] = \frac12 + \frac23 + \frac12 = \frac53$.
2. $\mathbb{E}[X^2] = \int_0^1 x^2 \, dx = \frac13$.
3. $X^2 = 0$ quasi certamente per la @prop:lint-zero-ae, quindi $X = 0$ quasi certamente.
:::

## Esercizi

::: solution exr:lint-three-values
Per la misura di Lebesgue, $2 + 3 + \frac12 \cdot 4 = 7$. Per i punti interi, $[0, 2)$ ne contiene $2$, $[2, 3)$ ne contiene $1$ e $[3, 7)$ ne contiene $4$, quindi l'integrale è di nuovo $2 + 3 + 2 = 7$. Per $\delta_{5/2}$ è $\varphi(5/2) = 3$.
:::

::: solution exr:lint-counting-finite
$f$ assume al più $n$ valori, e ogni insieme è misurabile, quindi $f$ è semplice. La sua forma standard è $\sum_v v \, \mathbf{1}_{\{f = v\}}$, e $\mu\{f = v\}$ è il numero di $k$ tali che $f(k) = v$. Quindi $\int f \, d\mu = \sum_v v \, \#\{k : f(k) = v\} = \sum_k f(k)$. Per $f$ reale, $\int |f| \, d\mu = \sum_k |f(k)| < \infty$. Infine $\int k^2 \, d\mu(k) = \frac{n(n + 1)(2n + 1)}{6}$.
:::

::: solution exr:lint-parts-sine
Su $[0, 2\pi]$, $f^+ = \sin x$ su $[0, \pi]$ e $0$ dopo, e $f^- = -\sin x$ su $[\pi, 2\pi]$ e $0$ prima. Per il @thm:lint-riemann, $\int f^+ = 2$, $\int f^- = 2$, $\int f = 0$ e $\int |f| = 4$. Su $[0, \frac{3\pi}{2}]$, $\int f^+ = 2$ e $\int f^- = \int_\pi^{3\pi/2} (-\sin x) \, dx = 1$, quindi $\int f = 1$ e $\int |f| = 3$.
:::

::: solution exr:lint-form-independent
Gli insiemi $A_i \cap B_j$ sono disgiunti, e $A_i$ è l'unione di $A_i \cap B_1, \dots, A_i \cap B_l$. Quindi $\mu(A_i) = \sum_j \mu(A_i \cap B_j)$, e analogamente per i $B_j$. Se $A_i \cap B_j$ non è vuoto, un punto in esso dà $a_i = b_j$. Se è vuoto, la sua misura è $0$. In entrambi i casi $a_i \mu(A_i \cap B_j) = b_j \mu(A_i \cap B_j)$, quindi
$$ \sum_i a_i \mu(A_i) = \sum_{i, j} a_i \mu(A_i \cap B_j) = \sum_{i, j} b_j \mu(A_i \cap B_j) = \sum_j b_j \mu(B_j) . $$
:::

::: solution exr:lint-markov-square
1. $\int_0^2 x^2 \, dx = \frac83$, e $m\{x^2 \ge t\} = m([\sqrt t, 2]) = 2 - \sqrt t$ per $0 \le t \le 4$. Per $t = 1$ il valore esatto è $1$ e la stima è $\frac83$. Per $t = 3$ il valore esatto è $2 - \sqrt3 \approx 0.268$ e la stima è $\frac89 \approx 0.889$.
2. Sia $h = g - t \mathbf{1}_{\{g \ge t\}} \ge 0$. Per il @thm:lint-additive, $\int g = \int h + t \mu\{g \ge t\}$, e tutti i termini sono finiti. Quindi l'uguaglianza vale esattamente quando $\int h = 0$, cioè $h = 0$ quasi ovunque per la @prop:lint-zero-ae. Ora $h = 0$ in un punto esattamente quando $g = 0$ oppure $g = t$ in quel punto.
:::

::: solution exr:lint-inverse-sqrt
Ciascuna $s_n$ assume un numero finito di valori, ciascuno su un'unione finita di intervalli e punti, quindi $s_n$ è semplice. Le $s_n$ crescono verso $f$ in ogni punto, con $f(0) = 0$. Su $((k - 1)/2^n, k/2^n)$ il valore è $(k/2^n)^{-1/2}$, quindi con $N = 2^n$
$$ \int s_n \, dm = \sum_{k=1}^N 2^{-n} (k/2^n)^{-1/2} = 2^{-n/2} \sum_{k=1}^N k^{-1/2} . $$
Le stime seguono da $\int_k^{k+1} x^{-1/2} \, dx \le k^{-1/2} \le \int_{k-1}^k x^{-1/2} \, dx$, la seconda per $k \ge 2$. Danno $2\sqrt{1 + 2^{-n}} - 2^{1 - n/2} \le \int s_n \le 2 - 2^{-n/2}$. Entrambi i membri tendono a $2$, quindi $\int f \, dm = 2$ per il @thm:lint-simple-increasing.
:::

::: solution exr:lint-dirichlet
$f_n$ vale $0$ tranne in $n$ punti, quindi il suo integrale di Riemann è $0$. Inoltre $f_n \le f_{n+1}$. In $x = q_k$, $f_n(x) = 1$ per $n \ge k$, e in un $x$ irrazionale $f_n(x) = 0$. Quindi $f_n \to \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$, che non è integrabile secondo Riemann per la @prop:ri-dirichlet. Le $f_n$ sono semplici con integrale $0$, quindi il @thm:lint-simple-increasing dà l'integrale di Lebesgue $0$ per il limite, come deve essere poiché $m(\mathbb{Q}) = 0$. Per il @thm:lint-linear, $\int_0^1 \mathbf{1}_{[0, 1] \setminus \mathbb{Q}} \, dx = 1 - 0 = 1$.
:::

::: solution exr:lint-dirac-sum
La dimostrazione della @prop:lint-counting funziona anche sugli insiemi di Borel: per una $\varphi$ semplice, $\int \varphi \, d\mu = \sum_k 2^{-k} \varphi(1/k)$, e le funzioni a gradini danno lo stesso per ogni $f \ge 0$ misurabile. Quindi $\mu([0, 1]) = \sum 2^{-k} = 1$, $\int x \, d\mu = \sum_k \frac{2^{-k}}{k} = \log 2$, e $\int x^{-1} \, d\mu = \sum_k k \, 2^{-k} = 2$. Quindi $x^{-1}$ è integrabile, benché valga $\infty$ in $0$: il punto $0$ ha misura $0$. Ciascun $1/k$ è razionale, quindi gli irrazionali hanno misura $\mu$ nulla.
:::

::: solution exr:lint-dilation
Sia $g(x) = e^{-x^2/2}$. Allora $e^{-(x - a)^2/(2\sigma^2)} = g((x - a)/\sigma)$. Per la parte 2 della @prop:lint-translation la traslazione di $a$ non cambia l'integrale, e per la parte 3 con $r = 1/\sigma$, $\int g(x/\sigma) \, dx = \sigma \int g = \sigma \sqrt{2\pi}$. Il primo integrale è un integrale di Lebesgue per il @thm:lint-improper su $[0, \infty)$ e su $(-\infty, 0]$, poiché $g \ge 0$ è continua e il suo integrale improprio converge.
:::

::: solution exr:lint-finite-not-integrable
Sia $f(x) = 1/x$ per $x > 0$ e $f(0) = 0$. Per il @thm:lint-improper, $\int f \, dm = \lim_{c \to 0^+} \int_c^1 \frac{dx}{x} = \lim (-\log c) = \infty$. Per la misura di conteggio, $a_n = 1/n$ ha $\int a \, d\mu = \sum 1/n = \infty$.
:::

::: solution exr:lint-simple-increasing-egorov
Dobbiamo dimostrare $\lim \int \varphi_n \ge \int \psi$ per ogni funzione semplice $\psi \le f$, poiché la disuguaglianza inversa vale per la monotonia. Le $\varphi_n$ e $f$ hanno valori reali e $\mu(X) < \infty$, quindi per il teorema di Egorov esiste $E$ con $\mu(X \setminus E) < \varepsilon$ su cui $\varphi_n \to f$ uniformemente. Per $n$ abbastanza grande, $\varphi_n \ge f - \varepsilon \ge \psi - \varepsilon$ su $E$. Dunque $\varphi_n + \varepsilon \mathbf{1}_E \ge \psi \mathbf{1}_E$ ovunque, e $\psi \le \psi \mathbf{1}_E + M \mathbf{1}_{X \setminus E}$. Per la @prop:lint-well-defined,
$$ \int \varphi_n \, d\mu \ge \int \psi \mathbf{1}_E \, d\mu - \varepsilon \mu(E) \ge \int \psi \, d\mu - M\varepsilon - \varepsilon \mu(X) . $$
Fai tendere $n$ a $\infty$ e poi $\varepsilon$ a $0$, e prendi l'estremo superiore rispetto a $\psi$.
:::

::: solution exr:lint-linear-ae
Sia $N = \{|f| = \infty\} \cup \{|g| = \infty\}$. Per la @prop:lint-finite-ae, $\mu(N) = 0$. Le funzioni $f \mathbf{1}_{N^c}$ e $g \mathbf{1}_{N^c}$ sono reali, integrabili, e coincidono con $f$ e $g$ quasi ovunque, quindi hanno gli stessi integrali per la @prop:lint-zero-ae. Ora $h = f \mathbf{1}_{N^c} + g \mathbf{1}_{N^c}$, e il @thm:lint-linear dà $\int h = \int f + \int g$.
:::

::: solution exr:lint-riemann-upper
Un pezzo di $P_{n+1}$ è contenuto in un pezzo di $P_n$, e l'estremo superiore su un insieme più piccolo è minore. Quindi $S_1 \ge S_2 \ge \dots \ge f$, e $S_1 - S_n \ge 0$ sono semplici e crescenti. In ogni punto di continuità di $f$ che non appartiene ad alcuna $P_n$, $S_n \to f$. Quindi $S_1 - S_n \to S_1 - f$ tranne su un insieme di misura nulla $N$, come nella dimostrazione del @thm:lint-riemann. Allora il @thm:lint-simple-increasing, applicato con il fattore $\mathbf{1}_{N^c}$, dà
$$ \int (S_1 - f) \, dm = \lim_n \int (S_1 - S_n) \, dm = U(f, P_1) - \lim_n U(f, P_n) . $$
Tutti questi numeri sono finiti, e il @thm:lint-linear dà $\int f \, dm = \lim_n U(f, P_n)$, che è l'integrale di Riemann per il @cor:ri-sequence-of-partitions.
:::

::: solution exr:lint-absolute-continuity-sequences
1. Sia $\varepsilon > 0$ e prendi $\delta$ dal @thm:lint-absolute-continuity. Per la @prop:lint-markov, $\mu\{|f| > M\} \le \frac1M \int |f| \, d\mu < \delta$ quando $M > \int |f| / \delta$. Allora $\int_{\{|f| > M\}} |f| \, d\mu < \varepsilon$.
2. Per $x < y$, $F(y) - F(x) = \int_{(x, y]} f \, dt$, per il @thm:lint-linear in ciascun caso dei segni di $x$ e $y$. Quindi $|F(y) - F(x)| \le \int_{(x, y]} |f| \, dt < \varepsilon$ quando $y - x < \delta$.
3. $\int_{(0, \delta)} \frac{dx}{x} = \infty$ per ogni $\delta > 0$, e $\{1/x > M\} = (0, 1/M)$ per $M \ge 1$. Quindi entrambi gli enunciati non valgono.
:::

::: solution exr:lint-lebesgue-1904
Sia $\varphi = \sum_i y_{i-1} \mathbf{1}_{E_i}$ e $\psi = \sum_i y_i \mathbf{1}_{E_i}$. Gli $E_i$ sono misurabili, disgiunti e ricoprono $[a, b]$. Quindi $\varphi \le f < \psi$ e $\psi - \varphi \le \max_i (y_i - y_{i-1})$. Entrambe sono limitate su un insieme di misura finita, quindi sono integrabili, e per il @thm:lint-linear $\int \varphi = s$ e $\int \psi = S$. La monotonia dà $s \le \int f \le S$, e $S - s = \sum_i (y_i - y_{i-1}) m(E_i) \le (b - a) \max_i (y_i - y_{i-1})$. Lebesgue prese il limite comune di $s$ e $S$ come suo integrale. Qui $s$ e $S$ sono integrali di funzioni semplici sotto e sopra $f$. Per $f$ limitata su un insieme di misura finita i due limiti coincidono con l'estremo superiore della @def:lint-nonnegative. L'estremo superiore funziona anche quando $f$ non è limitata o $\mu(X) = \infty$, dove le somme superiori possono essere infinite.
:::

::: solution exr:lint-daniell-1918
1. Le funzioni a gradini sono semplici e integrabili su $[a, b]$. Le $s_1 - s_n \ge 0$ crescono e tendono a $s_1$ in ogni punto. Per il @thm:lint-simple-increasing, $\int (s_1 - s_n) \to \int s_1$, quindi $\int s_n = \int s_1 - \int (s_1 - s_n) \to 0$.
2. Per il teorema di Dini la convergenza è uniforme sul compatto $[a, b]$, quindi $\int_a^b h_n \le (b - a) \max h_n \to 0$.
3. Sia $h_n(x) = \max(0, 1 - nx)$. Allora le $h_n \ge 0$ sono continue e limitate, $h_n \downarrow 0$ in ogni $x \in (0, 1]$, e $I(h_n) = 1$ per ogni $n$. Quindi $I$ è lineare e positiva, ma non soddisfa la condizione di Daniell. Il Capitolo 6 mostra che un integrale rispetto a una misura soddisfa la condizione, quindi $I$ non è l'integrale rispetto ad alcuna misura su $(0, 1]$.
:::

::: solution exr:lint-level-compute
La somma di Riemann dista meno di $6 \times 10^{-9}$ dal valore esatto $0.378530$. Le somme di Lebesgue danno

| $n$ | esatto meno somma di Lebesgue | scarto diviso per $2^{-n}$ |
|---|---|---|
| $2$ | $0.1126$ | $0.450$ |
| $4$ | $0.0311$ | $0.497$ |
| $6$ | $7.70 \times 10^{-3}$ | $0.493$ |
| $8$ | $1.96 \times 10^{-3}$ | $0.501$ |
| $10$ | $4.89 \times 10^{-4}$ | $0.501$ |
| $12$ | $1.22 \times 10^{-4}$ | $0.500$ |
| $14$ | $3.05 \times 10^{-5}$ | $0.500$ |
| $16$ | $7.63 \times 10^{-6}$ | $0.500$ |

Lo scarto in una cella è $2^{-n}$ volte la parte frazionaria di $2^n f(x_i)$. Per $n$ grande queste parti frazionarie sono distribuite uniformemente su $[0, 1)$, quindi la loro media tende a $\frac12$, e l'errore della somma di Lebesgue è circa $2^{-n-1}$.
:::

::: solution exr:lint-lean
`lintegral_indicator_one` enuncia la prima affermazione per un insieme misurabile. Per l'intervallo, `Real.volume_Icc` dà la misura `ENNReal.ofReal (2 - 0)`, e `norm_num` conclude.

```lean
import Mathlib

open MeasureTheory

theorem lintegral_indicator_one_example {α : Type*} [MeasurableSpace α] (μ : Measure α)
    {s : Set α} (hs : MeasurableSet s) :
    ∫⁻ x, s.indicator 1 x ∂μ = μ s :=
  lintegral_indicator_one hs

example : ∫⁻ x, (Set.Icc (0 : ℝ) 2).indicator 1 x = 2 := by
  rw [lintegral_indicator_one measurableSet_Icc, Real.volume_Icc]
  norm_num
```
:::
