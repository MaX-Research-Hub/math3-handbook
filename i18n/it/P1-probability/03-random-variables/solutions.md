---
title: Soluzioni
source: content/P1-probability/03-random-variables/solutions.md
source_hash: "3d76035a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rv-random-variables
1. $\{X = 1\} = \{\mathrm{HTT}, \mathrm{THT}, \mathrm{TTH}\}$ e $\{Y = 2\} = \{\mathrm{THH}, \mathrm{THT}\}$. L'evento $\{X = Y\}$ è $\{\mathrm{TTT}, \mathrm{HTT}, \mathrm{THH}\}$, con valori comuni 0, 1 e 2, quindi $\mathbb{P}(X = Y) = \frac38$.
2. $X$ non è una variabile aleatoria, perché $\{X \le 1\} = \{1\}$ non appartiene a $\mathcal{F}$. $Y$ assume il valore 1 su $\{1, 2\}$ e 2 su $\{3, 4\}$, quindi ogni insieme $\{Y \le y\}$ è $\varnothing$, $\{1, 2\}$ oppure $\Omega$, e $Y$ è una variabile aleatoria. La costante $Z$ è una variabile aleatoria, poiché $\{Z \le z\}$ è $\varnothing$ oppure $\Omega$.
3. L'insieme di un punto $\{x\} = [x, x]$ è un intervallo chiuso, quindi un boreliano, e $\{X = x\} = X^{-1}(\{x\})$. Senza boreliani: $\{X = x\} = \{X \le x\} \setminus \bigcup_n \{X \le x - \frac1n\}$.
:::

::: answer chk:rv-distributions
1. $\mu_S(\{2, 3, 12\}) = \frac{1 + 2 + 1}{36} = \frac19$, e $\mu_S([0, 4.5]) = \mathbb{P}(S \le 4) = \frac{1 + 2 + 3}{36} = \frac16$.
2. $\mu_X([0.5, 1]) = \mathbb{P}(\frac14 \le \omega \le \frac12) = \frac14$ e $\mu_X([1, 5]) = \mathbb{P}(\omega \ge \frac12) = \frac12$. Sì: per ogni intervallo $I$, $\mu_X(I)$ è la metà della lunghezza di $I \cap [0, 2]$. Quindi $\mu_X$ e la probabilità uniforme su $[0, 2]$ hanno la stessa funzione di ripartizione, e per il @thm:cdf-determines-distribution sono uguali.
3. Per esempio $X(\omega) = \omega$ e $Y(\omega) = 7 - \omega$. Tutte e due sono uniformi su $\{1, \ldots, 6\}$, ma $X(1) = 1$ e $Y(1) = 6$.
:::

::: answer chk:rv-distribution-functions
1. $F$ vale 0 su $(-\infty, 1)$, $\frac12$ su $[1, 2)$, $\frac56$ su $[2, 4)$ e 1 su $[4, \infty)$. Quindi $F(3) = \frac56$, $F(4) = 1$ e $F(4-) = \frac56$.
2. $\mathbb{P}(1 < T \le 2) = F(2) - F(1) = e^{-1} - e^{-2} \approx 0.233$. Da $e^{-t} = \frac12$ si ricava $t = \ln 2 \approx 0.693$.
3. $G$ lo è: è continua e crescente, con limiti 0 e 1. $H$ non lo è, perché decresce su $[\frac{\pi}{2}, \frac{3\pi}{2}]$ e non ha limite per $\pm \infty$.
:::

::: answer chk:rv-discrete
1. $\sum_{k \ge 0} 3^{-k} = \frac32$, quindi $c = \frac23$. Poi $\mathbb{P}(X \ge 2) = \frac23 \sum_{k \ge 2} 3^{-k} = \frac23 \cdot \frac19 \cdot \frac32 = \frac19$.
2. $\mathbb{P}(X \in \{0, 2, 4\}) = \frac{1 + 6 + 1}{16} = \frac12$.
3. $\max(X, \frac12)$ non è discreta. Assume il valore $\frac12$ con probabilità $\frac12$, ma ogni insieme numerabile $S$ soddisfa $\mathbb{P}(X \in S \cap (\frac12, 1]) = 0$, quindi $\mathbb{P}(\max(X, \frac12) \in S) \le \frac12$. La parte intera $\lfloor 10X \rfloor$ è discreta, con valori $0, 1, \ldots, 10$.
:::

::: answer chk:rv-densities
1. $\int_{-\infty}^{\infty} e^{-2\lvert x \rvert} \, dx = 2 \cdot \frac12 = 1$, quindi $c = 1$. Poi $\mathbb{P}(X > 1) = \int_1^\infty e^{-2x} \, dx = \frac{e^{-2}}{2} \approx 0.068$.
2. $f(x) = 3x^2$ su $[0, 1]$ e $f = 0$ altrove. $\mathbb{P}(\frac12 < X < 1) = 1 - \frac18 = \frac78$.
3. No. $\mathbb{P}(\min(T, 1) = 1) = \mathbb{P}(T \ge 1) = e^{-1} > 0$, mentre una variabile aleatoria con densità assegna probabilità 0 a ogni punto.
:::

::: answer chk:rv-transformations
1. $Y$ è uniforme su $[2, 5]$, con densità $\frac13$ su questo intervallo e 0 altrove.
2. Per $y \ge 0$, $\mathbb{P}(\sqrt{X} \le y) = \mathbb{P}(X \le y^2) = 1 - e^{-y^2}$. Per $y < 0$ vale 0.
3. $p(0) = 0.2$, $p(1) = 0.1 + 0.3 = 0.4$ e $p(2) = 0.4$.
:::

::: answer chk:rv-quantiles
1. $F^{-1}(u) = a + (b - a) u$ per $0 < u < 1$.
2. $F_X^{-1}(u) = 1$ per $0 < u \le \frac12$, $F_X^{-1}(u) = 2$ per $\frac12 < u \le \frac56$ e $F_X^{-1}(u) = 4$ per $\frac56 < u < 1$. Ogni $m \in [1, 2]$ è una mediana: $\mathbb{P}(X \le m) \ge \frac12$ e $\mathbb{P}(X \ge m) \ge \frac12$. Un numero maggiore di 2 ha $\mathbb{P}(X \ge m) \le \frac16$.
3. I $2n = 8$ numeri sono $0.25 - 0.1$ e $0.1 - 0$ in $0.1$, $0.5 - 0.5$ e $0.5 - 0.25$ in $0.5$, $0.75 - 0.6$ e $0.6 - 0.5$ in $0.6$, $1 - 0.9$ e $0.9 - 0.75$ in $0.9$. Il più grande è $D_4 = 0.25$, subito a sinistra di $0.5$.
:::

## Esercizi

::: solution exr:rv-cdf-die
1. $F_X(x) = 0$ per $x < 1$, $F_X(x) = \frac{\lfloor x \rfloor}{6}$ per $1 \le x < 6$ e $F_X(x) = 1$ per $x \ge 6$. Il grafico è una scala a sei gradini di altezza $\frac16$.
2. $\mathbb{P}(2 < X \le 4) = F(4) - F(2) = \frac13$. $\mathbb{P}(X < 3.5) = F(3.5) = \frac12$, poiché non c'è salto in 3.5. $\mathbb{P}(X \ge 5) = 1 - F(5-) = 1 - \frac46 = \frac13$.
3. $Y$ assume i valori 2, 1, 0, 1, 2, 3 per $X = 1, \ldots, 6$. Quindi $p_Y(0) = \frac16$, $p_Y(1) = \frac26$, $p_Y(2) = \frac26$ e $p_Y(3) = \frac16$. $F_Y$ vale 0 su $(-\infty, 0)$, $\frac16$ su $[0, 1)$, $\frac12$ su $[1, 2)$, $\frac56$ su $[2, 3)$ e 1 su $[3, \infty)$.
:::

::: solution exr:rv-density-constant
1. $\int_0^2 x^2 \, dx = \frac83$, quindi $c = \frac38$.
2. $F(x) = 0$ per $x < 0$, $F(x) = \frac{x^3}{8}$ per $0 \le x \le 2$ e $F(x) = 1$ per $x > 2$.
3. $\mathbb{P}(X > 1) = 1 - \frac18 = \frac78$. $\mathbb{P}(X = 1) = 0$, come in ogni punto. La mediana risolve $\frac{m^3}{8} = \frac12$, quindi $m = 4^{1/3} \approx 1.587$.
:::

::: solution exr:rv-events-preimage
1. Per $\omega = 1, \ldots, 6$ i valori sono 4, 1, 0, 1, 4, 9. Quindi $p_X(0) = \frac16$, $p_X(1) = \frac13$, $p_X(4) = \frac13$ e $p_X(9) = \frac16$.
2. $\{X \le 1\} = \{2, 3, 4\}$, con probabilità $\frac12$. $\{X = 4\} = \{1, 5\}$, con probabilità $\frac13$. $\{X \in (0.5, 5)\} = \{1, 2, 4, 5\}$, con probabilità $\frac23$.
3. Va bene $B = \{4\}$. Non esiste un boreliano, né un insieme qualsiasi, tale che $\{X \in B\} = \{1\}$: se $\{X \in B\}$ contiene 1, allora $4 \in B$, e quindi contiene anche 5. Un insieme della forma $\{X \in B\}$ è un'unione degli insiemi $\{3\}$, $\{2, 4\}$, $\{1, 5\}$ e $\{6\}$.
:::

::: solution exr:rv-cdf-check
1. Sì. È continua e crescente, con limiti 0 e 1. Non ha salti e la sua derivata $\frac{e^{-x}}{(1 + e^{-x})^2}$ è una densità.
2. No. In 0 non è continua a destra: $F(0) = 0$ ma $F(x) = 1$ per ogni $x > 0$. Con $F(0) = 1$ sarebbe la funzione di ripartizione della costante 0.
3. Sì. Non ha salti e $\frac{1}{\pi(1 + x^2)}$ è una densità.
4. Sì. È non decrescente e continua a destra, con limiti 0 e 1. Salta di $\frac14$ in 0 e di $1 - \frac12 = \frac12$ in 1. A causa dei salti non ha densità.
5. Sì. Per $x \to -\infty$ si ha $e^{-x} \to \infty$ e $F(x) \to 0$; per $x \to \infty$ si ha $F(x) \to e^0 = 1$. È crescente e continua, e $e^{-x} e^{-e^{-x}}$ è una densità.
:::

::: solution exr:rv-pmf-constant
1. Le somme parziali sono telescopiche: $\sum_{k=1}^{n} \big(\frac1k - \frac{1}{k+1}\big) = 1 - \frac{1}{n+1} \to 1$. Quindi $c = 1$.
2. Allo stesso modo $\mathbb{P}(X \ge n) = \sum_{k \ge n} \big(\frac1k - \frac{1}{k+1}\big) = \frac1n$.
3. $\mathbb{P}(X \le n) = 1 - \frac{1}{n+1} \ge 0.99$ vale quando $n + 1 \ge 100$, quindi $n = 99$.
:::

::: solution exr:rv-linear-density
1. Poiché $a < 0$, dividere per $a$ inverte la disuguaglianza: $\{aX + b \le y\} = \{X \ge \frac{y - b}{a}\}$. Quindi $F_Y(y) = 1 - \mathbb{P}(X < \frac{y - b}{a}) = 1 - F_X\big(\frac{y - b}{a} -\big)$, per la parte 4 del @thm:cdf-properties.
2. Per $a > 0$ questo è l'@ex:rv-linear. Per $a < 0$, $F_X$ è continua, quindi $F_Y(y) = 1 - F_X(\frac{y - b}{a})$. Per la parte 3 della @prop:rv-density-facts e la regola della catena, $F_Y$ ha derivata continua $-\frac1a f_X(\frac{y - b}{a}) = \frac{1}{\lvert a \rvert} f_X(\frac{y - b}{a})$ ovunque, e per il viceversa della @prop:rv-density-facts questa è una densità.
3. Per la parte 1 con $a = -1$ e $b = 0$, e poiché $F$ è continua, $F_{-X}(y) = 1 - F(-y) = \int_{-y}^{\infty} f(t) \, dt$. La sostituzione $t = -s$ la trasforma in $\int_{-\infty}^{y} f(-s) \, ds = \int_{-\infty}^{y} f(s) \, ds = F(y)$. Quindi $-X$ ha funzione di ripartizione $F$ e, per il @thm:cdf-determines-distribution, la stessa distribuzione di $X$.
:::

::: solution exr:rv-square-density
1. Per $y \ge 0$, $\{X^2 \le y\} = \{-\sqrt y \le X \le \sqrt y\}$, e $\mathbb{P}(-\sqrt y \le X \le \sqrt y) = F_X(\sqrt y) - F_X(-\sqrt y)$, perché $\mathbb{P}(X = -\sqrt y) = 0$.
2. Per $y > 0$ la regola della catena e la parte 3 della @prop:rv-density-facts danno
$$ F_Y'(y) = f_X(\sqrt y) \cdot \frac{1}{2\sqrt y} - f_X(-\sqrt y) \cdot \Big( -\frac{1}{2\sqrt y} \Big) = \frac{f_X(\sqrt y) + f_X(-\sqrt y)}{2\sqrt y} , $$
e questa è continua su $(0, \infty)$. $F_Y$ è continua, e vale 0 su $(-\infty, 0]$. Per il viceversa della @prop:rv-density-facts, con il singolo punto eccezionale 0, la formula è una densità. Per $X$ uniforme su $[-1, 1]$, con $f_X = \frac12$ su questo intervallo, ottieni $\frac{1}{2\sqrt y}$ per $0 < y < 1$ e 0 per $y > 1$, come nell'@ex:rv-square. Il fatto che $f_X$ abbia salti solo in $\pm 1$ aggiunge soltanto il punto eccezionale $y = 1$.
3. Per $y > 0$, $f_T(\sqrt y) = e^{-\sqrt y}$ e $f_T(-\sqrt y) = 0$, quindi $f_{T^2}(y) = \frac{e^{-\sqrt y}}{2\sqrt y}$. La derivata di $F_Y$ per $y > 0$ usa $f_T$ solo vicino a $\pm \sqrt y$, che non sono 0, e lì $f_T$ è continua.
:::

::: solution exr:rv-max-uniforms
1. Il massimo è al più $x$ esattamente quando ogni $U_i$ è al più $x$. Per indipendenza, $F_M(x) = \mathbb{P}(U_1 \le x) \cdots \mathbb{P}(U_n \le x) = x^n$ per $0 \le x \le 1$, con $F_M = 0$ a sinistra e $F_M = 1$ a destra. Una densità è $n x^{n-1}$ su $[0, 1]$.
2. $\{L > x\} = \{U_1 > x\} \cap \cdots \cap \{U_n > x\}$. I complementari di eventi indipendenti sono indipendenti (@prop:cp-independent-complements), quindi $\mathbb{P}(L > x) = (1 - x)^n$ e $F_L(x) = 1 - (1 - x)^n$ su $[0, 1]$. Una densità è $n (1 - x)^{n-1}$ su $[0, 1]$.
3. $\mathbb{P}(M > 0.9) = 1 - 0.9^{10} \approx 0.651$ e $\mathbb{P}(L > 0.1) = 0.9^{10} \approx 0.349$.
4. Le densità $1$, $2x$ e $5x^4$ concentrano una quota sempre maggiore della probabilità vicino a 1. Il massimo di molti punti uniformi è vicino a 1 con probabilità elevata.
:::

::: solution exr:rv-products
1. Per $y < 0$, $\{X^2 \le y\} = \varnothing$. Per $y \ge 0$, $\{X^2 \le y\} = \{X \le \sqrt y\} \setminus \{X < -\sqrt y\}$, e $\{X < x\} = \bigcup_n \{X \le x - \frac1n\}$ è un evento. Quindi $X^2$ è una variabile aleatoria per la @prop:rv-halflines.
2. Per la @prop:rv-sums, $X + Y$ e $X - Y = X + (-1) Y$ sono variabili aleatorie. Per la parte 1, anche i loro quadrati lo sono, e la @prop:rv-sums dà di nuovo la variabile aleatoria $\frac14 \big( (X + Y)^2 - (X - Y)^2 \big) = XY$.
3. Sia $g(t) = \frac1t$ per $t \ne 0$ e $g(0) = 0$. È continua tranne che in un punto, quindi $g(Y)$ è una variabile aleatoria, come osservato dopo la @prop:rv-function-of-rv. Allora $X / Y = X \cdot g(Y)$ è una variabile aleatoria per la parte 2.
:::

::: solution exr:rv-broken-stick
1. Il pezzo più corto è $S = \min(U, 1 - U)$. Per $0 \le s \le \frac12$, $\{S \le s\} = \{U \le s\} \cup \{U \ge 1 - s\}$, con probabilità $2s$. Quindi $S$ è uniforme su $[0, \frac12]$. Per $\frac12 \le x \le 1$, $\mathbb{P}(L \le x) = \mathbb{P}(S \ge 1 - x) = 1 - 2(1 - x) = 2x - 1$, quindi $L$ è uniforme su $[\frac12, 1]$.
2. La funzione $s \mapsto \frac{s}{1 - s}$ è crescente su $[0, \frac12]$, e $\frac{s}{1 - s} \le r$ significa $s \le \frac{r}{1 + r}$. Quindi per $0 \le r \le 1$,
$$ F_R(r) = \mathbb{P}\Big(S \le \frac{r}{1 + r}\Big) = \frac{2r}{1 + r} , $$
con $F_R = 0$ per $r < 0$ e $F_R = 1$ per $r > 1$. Una densità è $\frac{2}{(1 + r)^2}$ su $[0, 1]$.
3. $\frac{2r}{1 + r} = \frac12$ dà $r = \frac13$. Le mediane di $S$ e $L$ sono $\frac14$ e $\frac34$, e anche il loro rapporto è $\frac13$. Il motivo è che $R$, $S$ e $L$ sono funzioni monotone di un'unica variabile aleatoria $S$. In generale la mediana di un rapporto non è il rapporto delle mediane.
:::

::: solution exr:rv-lean-cdf-limits
Il primo enunciato è l'unione dei due teoremi di Mathlib. Nel file `Mathlib/Probability/CDF.lean` la misura è un argomento esplicito. Per il secondo, il limite per $\infty$ dice che $\frac12 < F(x)$ vale per ogni $x$ sufficientemente grande, poiché $(\frac12, \infty)$ è un intorno di 1, e una proprietà che vale per ogni $x$ sufficientemente grande vale per qualche $x$.

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    Tendsto (cdf μ) atTop (𝓝 1) ∧ Tendsto (cdf μ) atBot (𝓝 0) :=
  ⟨tendsto_cdf_atTop μ, tendsto_cdf_atBot μ⟩

example (μ : Measure ℝ) [IsProbabilityMeasure μ] :
    ∃ x : ℝ, 1 / 2 < cdf μ x :=
  ((tendsto_cdf_atTop μ).eventually (lt_mem_nhds (by norm_num : (1 / 2 : ℝ) < 1))).exists
```

Qui `lt_mem_nhds` dice che i punti maggiori di $\frac12$ formano un intorno di 1, e `Filter.Eventually.exists` estrae un punto da «per ogni $x$ sufficientemente grande». Per la @prop:rv-quantile-switch con $u = \frac12$, ogni $x$ con $\frac12 \le F(x)$ soddisfa $F^{-1}(\frac12) \le x$.
:::

::: solution exr:rv-ecdf-compute
Bastano le due funzioni del pacchetto della @sec:rv-quantiles.

1. I test danno la tabella della @sec:rv-quantiles: $D_n$ tende a 0 con una velocità di circa $\frac{1}{\sqrt n}$. Semi diversi danno altri numeri della stessa grandezza.
2. Con $-\frac12 \ln(1 - u)$ i punti hanno funzione di ripartizione $G(x) = 1 - e^{-2x}$, per il @thm:quantile-transform. Allora $F_n$ si avvicina a $G$ e non a $F$, e $D_n$ tende a $\sup_x (G(x) - F(x)) = \sup_x (e^{-x} - e^{-2x})$. Con $t = e^{-x}$ questo è il valore massimo di $t - t^2$, che è $\frac14$ per $t = \frac12$. Il test `TestWrongQuantile` ha misurato $D_n = 0.2762$ per $n = 1000$ e $D_n = 0.2502$ per $n = 10^5$.
3. Tra due punti consecutivi del campione ordinato, $F_n$ è costante e $F$ è non decrescente. Quindi $F_n - F$ è massimo all'estremo sinistro, dove $F_n$ ha fatto un salto, e $F - F_n$ è massimo all'estremo destro, subito prima del salto successivo. A sinistra del primo punto e a destra dell'ultimo vale lo stesso con $F_n = 0$ e $F_n = 1$.
:::

::: hint exr:rv-cdf-determines
1. Ogni probabilità di intervallo è $F(b) - F(a)$, $F(b) - F(a-)$, $F(b-) - F(a)$ oppure $F(b-) - F(a-)$, ammettendo $a = -\infty$ o $b = \infty$, e tutti questi numeri dipendono solo da $F$.
2. Un'unione finita di intervalli è un'unione finita disgiunta di intervalli. Usa l'additività.
3. Un insieme aperto è un'unione numerabile di intervalli aperti con estremi razionali. Elencali come $I_1, I_2, \ldots$, poni $A_n = I_1 \cup \cdots \cup I_n$ e usa la continuità dal basso.
:::

::: hint exr:rv-probability-integral
1. L'insieme $\{F = u\}$ non è vuoto per il teorema dei valori intermedi, è chiuso perché $F$ è continua e limitato superiormente perché $F \to 1$. Sia $x$ il suo punto più grande. Allora $F(X) \le u$ esattamente quando $X \le x$, perché $F$ è non decrescente e $F > u$ a destra di $x$.
2. Inoltre $\mathbb{P}(F(X) \le 0) = \mathbb{P}(F(X) = 0) = 0$ con lo stesso argomento con $u$ piccolo, e $F(X) \le 1$ sempre.
3. $F(0) = \frac12$ e $F(1) = 1$, quindi $F(X)$ assume i valori $\frac12$ e 1, ognuno con probabilità $\frac12$.
:::

::: hint exr:rv-jumps-countable
1. Se $x_1 < \cdots < x_m$ sono salti di grandezza maggiore di $\frac1n$, allora la somma dei salti è al più $F(x_m) - F(x_1 -) \le 1$, quindi $\frac{m}{n} < 1$.
2. L'insieme di tutti i salti è l'unione, al variare di $n$, degli insiemi finiti della parte 1.
3. Elenca i razionali come $q_1, q_2, \ldots$ e poni $F(x) = \sum_{n \,:\, q_n \le x} 2^{-n}$. Questa è la funzione di ripartizione di una variabile aleatoria con $\mathbb{P}(X = q_n) = 2^{-n}$.
:::

::: hint exr:rv-halflines-other
1. Nella dimostrazione della @prop:rv-halflines, sostituisci la famiglia di semirette. Da $\{X < x\}$ ottieni $\{X \le x\} = \bigcap_n \{X < x + \frac1n\}$.
2. $\{X > x\}$ è il complementare di $\{X \le x\}$.
3. Per ogni reale $x$, $\{X \le x\} = \bigcap_n \{X \le q_n\}$ per razionali $q_n \downarrow x$.
:::

::: hint exr:rv-quantile-properties
1. Per $u \le v$ l'insieme $\{F \ge v\}$ è contenuto in $\{F \ge u\}$. Per la continuità a sinistra, sia $u_n \uparrow u$ e $q = \lim F^{-1}(u_n)$. Per la regola di scambio $u_n \le F(q)$ per ogni $n$, quindi $u \le F(q)$ e $F^{-1}(u) \le q$.
2. Applica la @prop:rv-quantile-switch con $u = F(x)$. Per una disuguaglianza stretta, prendi $x = 3$ nella @fig:rv-quantile: $F^{-1}(F(3)) = F^{-1}(0.8) = 2$.
3. Se $F$ salta in $x$ da $a$ a $b$, ogni $u \in (a, b)$ ha $F^{-1}(u) = x$ e $F(F^{-1}(u)) = b > u$. Se $F$ è continua, $q = F^{-1}(u)$ soddisfa $F(y) < u$ per $y < q$, quindi $F(q) = F(q -) \le u$.
4. $F^{-1}(F(x)) < x$ accade solo quando $F$ è costante su un intervallo $[y, x]$ con $y < x$. Questi intervalli, scelti il più possibile grandi, sono disgiunti, quindi sono numerabili e ognuno ha probabilità 0.
:::

::: hint exr:rv-cantor
1. Le somme parziali $X_n$ sono variabili aleatorie, crescono verso $X$, e $\{X \le x\} = \bigcap_n \{X_n \le x\}$.
2. Fissati i primi $n$ lanci, $X$ appartiene a un intervallo $[x, x + 3^{-n}]$ con $x = \sum_{k \le n} 2 B_k 3^{-k}$, poiché il resto della somma è al più $\sum_{k > n} 2 \cdot 3^{-k} = 3^{-n}$. Questi sono i $2^n$ intervalli di $C_n$.
3. $X = x$ determina i primi $n$ lanci, che hanno probabilità $2^{-n}$, per ogni $n$.
4. Se $f$ fosse una densità, limitata da $K$ vicino a $C_n$, allora $1 = \mathbb{P}(X \in C_n) = \int_{C_n} f \le K (\frac23)^n \to 0$. Per una $f$ non limitata in un numero finito di punti, prima togli piccoli intervalli attorno a questi punti.
5. $X \le x$ vale quando la successione di lanci precede $(b_k)$ nell'ordine lessicografico, a meno di un insieme di probabilità 0. Conta con il @thm:cp-coin-tossing. La fonte è la costruzione di Cantor [@cantor1884], e la visione probabilistica dell'insieme di Cantor risale a Lebesgue [@lebesgue1904].
:::
