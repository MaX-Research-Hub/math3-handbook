---
title: Soluzioni
source: content/N6-measure/12-riesz-representation/solutions.md
source_hash: "8ca5ca4a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rmk-radon
1. $\mu((0, 1]) = 1$, dal punto $1$. L'insieme aperto $U = (0, 2)$ contiene $(0, 1]$ e ha $\mu(U) = 1$.
2. Ogni insieme è l'unione dei suoi sottoinsiemi finiti, che sono compatti, e le misure dei sottoinsiemi finiti di un insieme infinito non sono limitate.
3. Nel passo $\mu(U \setminus E) = \mu(U) - \mu(E)$. Se $\mu(E) = \infty$, questa differenza non ha significato.
:::

::: answer chk:rmk-cc
1. No. Non è mai $0$, quindi il suo supporto è $\mathbb{R}$, che non è compatto.
2. Sia $f$ uguale a $1$ su $[0, 1]$, $0$ fuori da $(-\frac12, \frac32)$ e lineare nel resto. Il suo supporto è $[-\frac12, \frac32]$.
3. $K \subseteq \{f = 1\} \subseteq \operatorname{supp} f$, e $\operatorname{supp} f \subseteq U$ per la definizione di $f \prec U$.
:::

::: answer chk:rmk-functionals
1. No. Una funzione $f \ge 0$ in $C_c(\mathbb{R})$ con $f(0) = 0$ e $f(1) = 1$ dà $\Lambda f = -1$.
2. $\Lambda 1 = \int_0^1 2x \, dx + \frac12 = \frac32$ e $\Lambda g = \int_0^1 2x^2 \, dx + \frac14 = \frac{11}{12}$.
3. Sia $\varphi$ uguale a $1$ su $[0, 2]$, $0$ fuori da $(-\frac12, \frac52)$ e lineare nel resto. Allora $\Lambda \varphi = \varphi(0) + \varphi(1) + \varphi(2) = 3$, quindi $|\Lambda f| \le 3 \lVert f \rVert_X$ quando $\operatorname{supp} f \subseteq [0, 2]$.
:::

::: answer chk:rmk-theorem
1. $\mu((-1, 1)) = 1$: esiste una funzione $f \prec (-1, 1)$ con $f(0) = 1$. $\mu((0, 1)) = 0$: ogni $f \prec (0, 1)$ ha $f(0) = 0$. Quindi $\mu = \delta_0$ su questi insiemi.
2. Entrambe le funzioni sono minori o uguali a $1$, e in ogni punto uno dei due è $0$, poiché $\operatorname{supp} g \subseteq U \setminus \operatorname{supp} f$.
3. $K_0 = [-1, 1]$, $K_1 = [-\frac12, \frac12]$ e $K_2 = \{0\}$, di misure $2$, $1$, $0$. Le stime sono $\frac12 (1 + 0) = \frac12$ e $\frac12 (2 + 1) = \frac32$, e $\Lambda f = 1$ è compreso tra le due.
:::

::: answer chk:rmk-regularity
1. $U$ è l'unione degli insiemi $[\frac1k, 1 - \frac1k]$ per $k \ge 3$.
2. Dà al compatto $[0, 1]$ misura $\infty$.
3. $\lVert \mathbf{1}_{U \setminus K} \rVert_\infty = 1$ ogni volta che $\mu(U \setminus K) > 0$, quindi la stima non diventa piccola.
:::

::: answer chk:rmk-dual
1. $\{|f| \ge \varepsilon\}$ è un intervallo chiuso e limitato oppure vuoto, quindi $f \in C_0(\mathbb{R})$. La funzione $\sin x$ invece non appartiene a $C_0(\mathbb{R})$: $\{|\sin x| \ge \frac12\}$ non è limitato.
2. $\mu = 2 \delta_0$ e $\lVert \Lambda \rVert = \mu(\mathbb{R}) = 2$.
3. $\delta_0$, poiché $\frac12 (f(-1/n) + f(1/n)) \to f(0)$ per ogni $f$ continua.
:::

::: answer chk:rmk-haar
1. $\int_1^e dx/x = 1$, e anche $3E = [3, 3e]$ ha $\int_3^{3e} dx/x = 1$.
2. Sì. È una misura di Radon (@ex:rmk-radon-examples), e $\#(k + E) = \#E$.
3. $\mu(E) = \int_E dx/|x|$ su $\mathbb{R} \setminus \{0\}$.
:::

## Esercizi

::: solution exr:rmk-which-radon
Ogni insieme aperto di $\mathbb{R}$ è σ-compatto, quindi per il @thm:rmk-regular una misura di Borel è una misura di Radon esattamente quando è finita sugli insiemi compatti. (a) Sì: $\delta_0(K) + m(K) \le 1 + m(K) < \infty$. (b) Sì: un compatto contiene un numero finito di interi. (c) No: $\mu([-1, 1]) = 2 \int_0^1 x^{-2} \, dx = \infty$.
:::

::: solution exr:rmk-urysohn-explicit
La funzione è $0$ per $x \le -\frac12$ e per $x \ge 2$, e $1$ su $[0, 1]$. Per $-\frac12 \le x \le 0$, $d(x, \mathbb{R} \setminus V) = x + \frac12$ e $d(x, K) = -x$, quindi $f(x) = 2x + 1$. Per $1 \le x \le 2$, $d(x, \mathbb{R} \setminus V) = 2 - x$ e $d(x, K) = x - 1$, quindi $f(x) = 2 - x$. Quindi $0 \le f \le 1$, $f = 1$ su $K$, e $\operatorname{supp} f = [-\frac12, 2]$ è compatto e contenuto in $(-1, 3)$.
:::

::: solution exr:rmk-not-positive
(a) Positiva. (b) Non positiva: una funzione $f \ge 0$ con supporto in $(-1, 0)$ e $f \ne 0$ dà un valore negativo. (c) Non positiva: $f(x) = \max(0, 1 - |x|/r)$ dà $r - 1 < 0$ per $r < 1$.
:::

::: solution exr:rmk-sum-measure
Sia $\nu = \mu_1 + c \mu_2$. È finita sugli insiemi compatti, e $\int f \, d\nu = \int f \, d\mu_1 + c \int f \, d\mu_2$, prima per funzioni semplici, poi per convergenza monotona per $f \ge 0$, poi per $f \in C_c(X)$ per linearità. Quindi $\nu$ rappresenta $\Lambda_1 + c \Lambda_2$. È esternamente regolare su $E$: se $\nu(E) < \infty$ e $c > 0$, prendi gli aperti $U_i \supseteq E$ con $\mu_i(U_i) < \mu_i(E) + \varepsilon$, e $U = U_1 \cap U_2$. Allora $\nu(U) < \nu(E) + (1 + c) \varepsilon$. È internamente regolare su un aperto $U$: insiemi compatti $K_i \subseteq U$ con $\mu_i(K_i)$ vicino a $\mu_i(U)$, oppure grandi se $\mu_i(U) = \infty$, danno il compatto $K_1 \cup K_2$. Quindi $\nu$ è una misura di Radon, ed è la misura di $\Lambda_1 + c \Lambda_2$ per l'unicità nel @thm:rmk-riesz.
:::

::: solution exr:rmk-compact-space
Ogni sottoinsieme chiuso di $X$ è compatto, quindi $C_c(X)$ contiene ogni funzione continua, tra cui la funzione $1$. Da $-\lVert f \rVert_X \le f \le \lVert f \rVert_X$ si ottiene $|\Lambda f| \le \lVert f \rVert_X \Lambda 1$, con uguaglianza per $f = 1$. Quindi $\lVert \Lambda \rVert = \Lambda 1$. Infine $\mu(X) = \int 1 \, d\mu = \Lambda 1$.
:::

::: solution exr:rmk-haar-positive-reals
Sia $f = 0$ fuori da $[a, b] \subseteq (0, \infty)$. La sostituzione $x = e^t$, $dx/x = dt$ nell'integrale di Riemann dà
$$ \int_0^\infty f(cx) \, \frac{dx}{x} = \int_{\mathbb{R}} f(c e^t) \, dt = \int_{\mathbb{R}} f(e^{t + \log c}) \, dt = \int_{\mathbb{R}} f(e^u) \, du = \int_0^\infty f(x) \, \frac{dx}{x} , $$
con $u = t + \log c$. La misura di Lebesgue non è invariante: $m([1, 2]) = 1$, ma $m(2 \cdot [1, 2]) = m([2, 4]) = 2$.
:::

::: solution exr:rmk-weak-riemann
Sia $f$ di Lipschitz con costante $L$. Per $\nu_n$, ogni cella contribuisce al più $\int_{(k-1)/n}^{k/n} L (x - \frac{k-1}{n}) \, dx = \frac{L}{2n^2}$, quindi l'errore è al più $\frac{L}{2n}$. Per $\rho_n$, la distanza dal punto medio dà $\frac{L}{4n^2}$ per cella e $\frac{L}{4n}$ in tutto. I limiti deboli seguono come nella dimostrazione della @prop:rmk-riemann-sums. Per $f(x) = x^2$,
$$ \int f \, d\nu_n = \frac{(n - 1)(2n - 1)}{6 n^2} = \frac13 - \frac1{2n} + \frac1{6n^2} , \qquad \int f \, d\rho_n = \frac1{n^3} \sum_{k=1}^{n} \Big( k - \frac12 \Big)^2 = \frac13 - \frac1{12 n^2} . $$
Gli errori sono $\frac1{2n} - \frac1{6n^2}$ e $\frac1{12 n^2}$.
:::

::: solution exr:rmk-dirac-limit
Per una funzione continua e limitata $f$, $\int f \, d\delta_{1/n} = f(1/n) \to f(0)$. Se $f \in C_c(\mathbb{R})$, allora $f(n) = 0$ per $n$ abbastanza grande. Supponiamo che $\delta_n$ converga debolmente a una misura di Radon finita $\mu$. Allora $\int f \, d\mu = 0$ per ogni $f \in C_c(\mathbb{R})$, quindi $\mu = 0$ per l'unicità nel @thm:rmk-riesz. Ma $f = 1$ dà $\mu(\mathbb{R}) = \lim_n 1 = 1$.
:::

::: solution exr:rmk-cc-dense-l1
Poiché $m(\mathbb{Q}) = 0$, si ha $f = 0$ quasi ovunque rispetto a $m$, ma $f(0) = 1$ conta per $\delta_0$. Sia $g(x) = \max(0, 1 - |x|/r)$. Allora $\int |f - g| \, d\mu = |1 - g(0)| + \int |f - g| \, dm = 0 + \int g \, dm = r$. Scegli $r < \varepsilon$.
:::

::: solution exr:rmk-cc-not-dense-linf
Supponiamo che $d = \lVert \mathbf{1}_{[0, \infty)} - g \rVert_\infty < \frac12$. L'insieme $A$ dei punti $x > 0$ tali che $|1 - g(x)| \le d$ è chiuso in $(0, \infty)$, poiché $g$ è continua, e il suo complementare in $(0, \infty)$ è un insieme di misura nulla, quindi $A$ è denso. Dunque $A = (0, \infty)$, e per continuità $|1 - g(0)| \le d$. Allo stesso modo si ha $|g(0)| \le d$. Allora $1 \le |1 - g(0)| + |g(0)| \le 2d < 1$, il che è assurdo. In particolare questo vale per ogni $g \in C_c(\mathbb{R})$.
:::

::: solution exr:rmk-dual-signed
$\nu = \delta_0 - \delta_1$, con $\nu^+ = \delta_0$ e $\nu^- = \delta_1$, quindi $|\nu| = \delta_0 + \delta_1$ e $|\nu|(\mathbb{R}) = 2$. La misura $|\nu|$ è una misura di Radon per il @thm:rmk-regular. Poiché $|\Lambda f| \le 2 \lVert f \rVert_X$, $\lVert \Lambda \rVert \le 2$. La funzione $f(x) = \max(0, 1 - 2|x|) - \max(0, 1 - 2|x - 1|)$ ha $\lVert f \rVert_X = 1$ e $\Lambda f = 2$. Quindi $\lVert \Lambda \rVert = 2 = |\nu|(\mathbb{R})$.
:::

::: solution exr:rmk-support
Un punto $x$ non appartiene a $S$ esattamente quando esiste un aperto $U \ni x$ con $\mu(U) = 0$. Quindi $X \setminus S$ è l'unione $W$ degli aperti di misura $0$, ed è aperto. Un compatto $K \subseteq W$ è ricoperto da un numero finito di aperti di misura $0$, quindi $\mu(K) = 0$. La regolarità interna su $W$ dà $\mu(W) = 0$. Per $m$ su $\mathbb{R}$, ogni insieme aperto non vuoto ha misura positiva, quindi $S = \mathbb{R}$. Per $\delta_x$, $S = \{x\}$. Per $\mu_n$ su $[0, 1]$, $S = \{\frac1n, \frac2n, \dots, 1\}$.
:::

::: solution exr:rmk-lusin
*Passo 1.* Sia $0 \le f < 1$, con $f = 0$ fuori da un compatto $C$. Sia $s_0 = 0$ e $s_k = \lfloor 2^k f \rfloor / 2^k$. Allora $s_k - s_{k-1}$ assume solo i valori $0$ e $2^{-k}$, quindi è $2^{-k} \mathbf{1}_{T_k}$ per un insieme di Borel $T_k \subseteq C$, e $f = \sum_k 2^{-k} \mathbf{1}_{T_k}$, poiché $0 \le f - s_k < 2^{-k}$. Per il @thm:rmk-urysohn-lch esiste un aperto $V \supseteq C$ con chiusura compatta. La @prop:rmk-inner-finite e la regolarità esterna danno insiemi compatti $C_k$ e aperti $V_k$ con $C_k \subseteq T_k \subseteq V_k \subseteq V$ e $\mu(V_k \setminus C_k) < 2^{-k} \varepsilon$. Prendi $h_k$ con $C_k \prec h_k \prec V_k$, e sia $g = \sum_k 2^{-k} h_k$. La serie converge uniformemente, quindi $g$ è continua, e $g = 0$ fuori da $V$, quindi $g \in C_c(X)$. Fuori da $V_k \setminus C_k$ si ha $h_k = \mathbf{1}_{T_k}$. Quindi $g = f$ fuori da $\bigcup_k (V_k \setminus C_k)$, un insieme di misura minore di $\varepsilon$.

*Passo 2.* Sia $f = 0$ fuori da $A$ con $\mu(A) < \infty$. Gli insiemi $A \cap \{|f| > M\}$ decrescono a $\varnothing$ per $M \to \infty$, quindi uno di essi ha misura minore di $\varepsilon/3$. Per la @prop:rmk-inner-finite esiste un compatto $C \subseteq A$ con $\mu(A \setminus C) < \varepsilon/3$. Sia $f_1 = f \mathbf{1}_{C \cap \{|f| \le M\}}$, che coincide con $f$ fuori da un insieme di misura minore di $2 \varepsilon/3$. Applichiamo il passo 1 con $\varepsilon/6$ a $f_1^+/(2M)$ e $f_1^-/(2M)$, che assumono valori in $[0, \frac12]$. Otteniamo così $g^+$ e $g^-$, e $g = 2M (g^+ - g^-)$ coincide con $f_1$ fuori da un insieme di misura minore di $\varepsilon/3$.
:::

::: solution exr:rmk-weak-cdf
Fissa $x$ e $h > 0$. Sia $g$ uguale a $1$ su $(-\infty, x]$, a $0$ su $[x + h, \infty)$ e lineare nel resto, e sia $G(y) = g(y + h)$. Entrambe sono limitate e continue, e $G \le \mathbf{1}_{(-\infty, x]} \le g$. Quindi
$$ F(x - h) \le \int G \, d\mu = \lim_n \int G \, d\mu_n \le \liminf_n F_n(x) \le \limsup_n F_n(x) \le \lim_n \int g \, d\mu_n = \int g \, d\mu \le F(x + h) . $$
Facciamo tendere $h$ a $0$: se $F$ è continua in $x$, entrambi gli estremi tendono a $F(x)$.
:::

::: solution exr:rmk-riesz1909
Per $a < t < b$ le rampe $h_{t, n}$ dell'@eq:bv-riesz-ramp decrescono a $\mathbf{1}_{[a, t]}$ per $n \to \infty$, e $0 \le h_{t, n} \le 1$, che è integrabile poiché $\mu([a, b]) < \infty$. Per il teorema della convergenza dominata, $\alpha(t) = \lim_n \Lambda h_{t, n} = \lim_n \int h_{t, n} \, d\mu = \mu([a, t])$. Inoltre $\alpha(b) = \Lambda 1 = \mu([a, b])$. Poiché $\alpha(a) = 0$, una massa puntuale in $a$ si vede come salto di $\alpha$ subito a destra di $a$: $\lim_{t \downarrow a} \alpha(t) = \mu(\{a\})$, per il @thm:salg-continuity.
:::

::: solution exr:rmk-haar1933
Siano $k$ traslazioni di $V_N$ che ricoprono $[0, a]$. La loro unione è un insieme aperto che contiene $[0, a]$, quindi contiene $[-\eta, a + \eta]$ per qualche $\eta > 0$, e $k/N \ge a + 2\eta > a$. Quindi $k \ge \lfloor aN \rfloor + 1$. Viceversa, sia $k = \lfloor aN \rfloor + 1$, quindi $k/N > a$. Per $\eta > 0$ abbastanza piccolo, le traslazioni per $-\eta + j (\frac1N - \eta)$, $j = 0, \dots, k - 1$, si sovrappongono e ricoprono $(-\eta, k/N - k \eta)$, che contiene $[0, a]$. Sia $K$ l'unione di intervalli chiusi disgiunti $[a_i, b_i]$, $i = 1, \dots, q$. Quando $1/N$ è minore di ogni intervallo tra essi, una traslazione di $V_N$ incontra al più uno di essi. Quindi $(K : V_N) = \sum_i (\lfloor (b_i - a_i) N \rfloor + 1)$, e
$$ \frac{(K : V_N)}{([0, 1] : V_N)} = \frac{\sum_i (\lfloor (b_i - a_i) N \rfloor + 1)}{N + 1} \to \sum_i (b_i - a_i) = m(K) . $$
:::

::: solution exr:rmk-compute
Il programma Go dà le stime $0.375$ e $2.875$ per $k = 2$, e $1.49890137$ e $2.50036621$ per $k = 12$. Sono $\frac32 (1 - 3h)$ e $\frac32 (1 + h) + 1$. Le tende sono simmetriche rispetto a $\frac32$, quindi $\int x \, t_h(x) \, dx = \frac32 \int t_h \, dx$, e $t_h(1) = 0$ mentre $T_h(1) = 1$. I limiti sono $\mu((1, 2)) = \int_1^2 x \, dx = \frac32$ e $\mu([1, 2]) = \frac32 + 1 = \frac52$. La massa puntuale in $1$ appartiene a $[1, 2]$ ma non a $(1, 2)$. Per $\Lambda f = f(1)$ le stime sono $0$ e $1$ per ogni $h$: la misura è $\delta_1$.
:::

::: solution exr:rmk-lean
Una misura di Dirac è finita, quindi è finita sugli insiemi compatti.

```lean
import Mathlib.MeasureTheory.Integral.RieszMarkovKakutani.Real

open MeasureTheory

#check @RealRMK.rieszMeasure
#check @RealRMK.integral_rieszMeasure

example {X : Type*} [TopologicalSpace X] [MeasurableSpace X] (x : X) :
    IsFiniteMeasureOnCompacts (Measure.dirac x) :=
  ⟨fun K _ => measure_lt_top (Measure.dirac x) K⟩
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
