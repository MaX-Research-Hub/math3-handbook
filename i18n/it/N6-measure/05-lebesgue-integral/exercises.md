---
title: Esercizi
source: content/N6-measure/05-lebesgue-integral/exercises.md
source_hash: "5ced607c"
translator: agent
reviewed_by: ""
---

::: exercise exr:lint-three-values {level=1}
Sia $\varphi = \mathbf{1}_{[0, 2)} + 3 \cdot \mathbf{1}_{[2, 3)} + \frac12 \mathbf{1}_{[3, 7)}$ su $\mathbb{R}$. Calcola $\int \varphi \, d\mu$ per la misura di Lebesgue, per la misura $\mu(E) = \#(E \cap \mathbb{Z})$ sugli insiemi di Borel, e per $\delta_{5/2}$.
:::

::: exercise exr:lint-counting-finite {level=1}
Sia $X = \{1, \dots, n\}$ con la misura di conteggio. Dimostra a partire dalla @def:lint-simple-integral che ogni $f : X \to [0, \infty)$ è semplice con $\int f \, d\mu = \sum_{k=1}^n f(k)$, e che ogni $f : X \to \mathbb{R}$ è integrabile. Calcola $\int k^2 \, d\mu(k)$.
:::

::: exercise exr:lint-parts-sine {level=1}
Trova $f^+$ e $f^-$ per $f(x) = \sin x$ su $[0, 2\pi]$, e calcola $\int f^+$, $\int f^-$, $\int f$ e $\int |f|$. Ripeti su $[0, \frac{3\pi}{2}]$.
:::

::: exercise exr:lint-form-independent {level=2}
Sia $\sum_{i=1}^k a_i \mathbf{1}_{A_i} = \sum_{j=1}^l b_j \mathbf{1}_{B_j}$, dove gli $A_i$ sono disgiunti con unione $X$, i $B_j$ sono disgiunti con unione $X$, e tutti $a_i, b_j \ge 0$. Dimostra che $\sum_i a_i \mu(A_i) = \sum_j b_j \mu(B_j)$ senza usare la @prop:lint-well-defined.
:::

::: exercise exr:lint-markov-square {level=2}
Sia $f(x) = x^2$ su $[0, 2]$ con la misura di Lebesgue.

1. Confronta la stima della @prop:lint-markov con il valore esatto di $m\{f \ge t\}$ per $t = 1$ e $t = 3$.
2. Sia $g \ge 0$ misurabile con $\int g \, d\mu < \infty$, e sia $t > 0$. Dimostra che nella disuguaglianza di Markov per $g$ vale l'uguaglianza esattamente quando $g \in \{0, t\}$ quasi ovunque.
:::

::: exercise exr:lint-inverse-sqrt {level=2}
Siano $s_n$ le funzioni a gradini dell'@ex:leb-unbounded in N3, che crescono verso $f(x) = x^{-1/2}$ su $(0, 1]$. Dimostra che le $s_n$ sono semplici, e usa il @thm:lint-simple-increasing e le stime $2\sqrt{N + 1} - 2 \le \sum_{k=1}^N k^{-1/2} \le 2\sqrt{N} - 1$ per dimostrare che $\int_{(0, 1]} f \, dm = 2$.
:::

::: exercise exr:lint-dirichlet {level=2}
Sia $q_1, q_2, \dots$ un elenco dei razionali in $[0, 1]$, e sia $f_n = \mathbf{1}_{\{q_1, \dots, q_n\}}$. Dimostra che ogni $f_n$ è integrabile secondo Riemann con integrale $0$, che le $f_n$ crescono verso $\mathbf{1}_{\mathbb{Q} \cap [0, 1]}$, che non è integrabile secondo Riemann, e che gli integrali di Lebesgue si comportano bene. Quanto vale $\int_0^1 \mathbf{1}_{[0, 1] \setminus \mathbb{Q}} \, dx$?
:::

::: exercise exr:lint-dirac-sum {level=2}
Sia $\mu = \sum_{k=1}^\infty 2^{-k} \delta_{1/k}$ sugli insiemi di Borel di $[0, 1]$. Calcola $\mu([0, 1])$, $\int x \, d\mu$ e $\int x^{-1} \, d\mu$, con $x^{-1} = \infty$ in $0$. La funzione $x^{-1}$ è integrabile rispetto a $\mu$? L'insieme degli irrazionali ha misura $\mu$ nulla?
:::

::: exercise exr:lint-dilation {level=2}
Usa $\int_{\mathbb{R}} e^{-x^2/2} \, dx = \sqrt{2\pi}$ e la @prop:lint-translation per calcolare $\int_{\mathbb{R}} e^{-(x - a)^2/(2\sigma^2)} \, dx$ per $a \in \mathbb{R}$ e $\sigma > 0$. Perché il primo integrale è un integrale di Lebesgue?
:::

::: exercise exr:lint-finite-not-integrable {level=2}
Dimostra che il viceversa della @prop:lint-finite-ae non vale: trova una $f : [0, 1] \to [0, \infty)$ misurabile con $\int f \, dm = \infty$. Trova una successione $a$ con $a_n \to 0$ che non è integrabile rispetto alla misura di conteggio su $\mathbb{N}$.
:::

::: exercise exr:lint-simple-increasing-egorov {level=3}
Dai una seconda dimostrazione del @thm:lint-simple-increasing quando $\mu(X) < \infty$ e $f$ ha valori finiti. Sia $\psi \le f$ semplice e $\varepsilon > 0$, e usa il teorema di Egorov (@thm:mfn-egorov) per dimostrare che $\lim_n \int \varphi_n \, d\mu \ge \int \psi \, d\mu - \varepsilon (M + \mu(X))$, dove $M = \max \psi$.
:::

::: exercise exr:lint-linear-ae {level=3}
Siano $f$ e $g$ integrabili con valori in $\overline{\mathbb{R}}$. Allora $f + g$ può non essere definita in alcuni punti. Sia $h = f + g$ dove $f$ e $g$ sono entrambe finite, e $h = 0$ altrove. Dimostra che $h$ è integrabile e che $\int h \, d\mu = \int f \, d\mu + \int g \, d\mu$.
:::

::: exercise exr:lint-riemann-upper {level=3}
Dai una seconda dimostrazione della formula del @thm:lint-riemann con funzioni a gradini superiori. Sia $S_n$ l'estremo superiore di $f$ su ogni pezzo aperto di $P_n$, e $f$ nei punti di $P_n$. Dimostra che le funzioni semplici $S_1 - S_n$ crescono verso $S_1 - f$ quasi ovunque, e deduci $\int f \, dm = \lim_n U(f, P_n)$.
:::

::: exercise exr:lint-absolute-continuity-sequences {level=3}
Sia $f$ integrabile.

1. Dimostra che $\int_{\{|f| > M\}} |f| \, d\mu \to 0$ per $M \to \infty$. Usa la @prop:lint-markov e il @thm:lint-absolute-continuity.
2. Dimostra che $F(x) = \int_0^x f(t) \, dt$ è uniformemente continua su $\mathbb{R}$ quando $f$ è integrabile su $\mathbb{R}$.
3. Per $f(x) = 1/x$ su $(0, 1]$, mostra che la parte 1 e il @thm:lint-absolute-continuity non valgono.
:::

::: exercise exr:lint-lebesgue-1904 {level=4 source=lebesgue1904}
Le lezioni di Lebesgue del 1904 suddividono l'immagine di una funzione limitata in pezzi [@lebesgue1904]. Sia $f$ misurabile su $[a, b]$ con $l \le f < L$. Per $l = y_0 < y_1 < \dots < y_n = L$ poni $E_i = \{y_{i-1} \le f < y_i\}$ e sia
$$ s = \sum_{i=1}^n y_{i-1} \, m(E_i), \qquad S = \sum_{i=1}^n y_i \, m(E_i) . $$
Dimostra che $s \le \int_a^b f \, dx \le S$ e che $S - s \le (b - a) \max_i (y_i - y_{i-1})$. Entrambe le somme tendono quindi all'integrale al diminuire dei pezzi, come nella definizione data da Lebesgue. Confrontala con la @def:lint-nonnegative.
:::

::: exercise exr:lint-daniell-1918 {level=4 source=daniell1918}
Daniell costruì un integrale a partire da un'applicazione lineare $I$ su uno spazio di funzioni con una sola condizione: se $h_n \ge 0$ e $h_n \downarrow 0$ in ogni punto, allora $I(h_n) \to 0$ [@daniell1918].

1. Siano $s_n \ge 0$ funzioni a gradini su $[a, b]$ con $s_n \downarrow 0$ in ogni punto. Usa il @thm:lint-simple-increasing per dimostrare che $\int_a^b s_n \to 0$.
2. Dimostra lo stesso per funzioni continue $h_n \ge 0$ su $[a, b]$ con $h_n \downarrow 0$, con il teorema di Dini.
3. Spiega perché la condizione non vale per l'applicazione $I(h) = \lim_{x \to 0^+} h(x)$ sulle funzioni continue limitate su $(0, 1]$ per le quali il limite esiste.
:::

::: exercise exr:lint-level-compute {level=2 compute=true}
Esegui l'@alg:lint-level-sum per $f(x) = x \sin(1/x)$ su $[0, 1]$ con $M = 2^{20}$ celle e $n = 2, 4, \dots, 16$. Riporta in una tabella l'errore della somma di Lebesgue e il rapporto tra lo scarto delle due somme e $2^{-n}$. Spiega il limite del rapporto.
:::

::: exercise exr:lint-lean {level=2 lean=true}
In Lean con Mathlib, l'integrale di una funzione $X \to [0, \infty]$ è `∫⁻ x, f x ∂μ`. Dimostra che l'integrale dell'indicatrice di un insieme misurabile `s` è `μ s`, con `lintegral_indicator_one`. Poi dimostra `∫⁻ x, (Set.Icc (0 : ℝ) 2).indicator 1 x = 2` per la misura di Lebesgue `volume`.
:::
