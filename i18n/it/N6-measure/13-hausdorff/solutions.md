---
title: Soluzioni
source: content/N6-measure/13-hausdorff/solutions.md
source_hash: "a900b85b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:haus-thin
1. $\sum_j d_j = 2^k 3^{-k} = (2/3)^k \to 0$. Questo è coerente con $m(C) = 0$ (@prop:omeas-cantor).
2. $\sum_j d_j^{\,s} = k \cdot k^{-s} = k^{1 - s}$. Per $s = \frac12$ si ottiene $\sqrt k \to \infty$, per $s = 1$ si ottiene $1$, e per $s = 2$ si ottiene $1/k \to 0$.
3. Ogni calcolo ha usato un ricoprimento per ogni $k$. Un altro ricoprimento potrebbe dare somme più piccole, e la misura prende l'estremo inferiore su tutti i ricoprimenti.
:::

::: answer chk:haus-metric-outer
1. Il diametro è $\sqrt2$, la distanza tra due vertici opposti. La distanza è $1$.
2. No. La loro distanza è $0$, quindi la definizione non chiede nulla su di loro.
3. Nel passo $\operatorname{dist}(x, A) > 0$ per $x \notin A$. Questo rende $E \setminus A$ l'unione degli $E_k$ e degli anelli $R_j$ con $j \ge k$.
:::

::: answer chk:haus-measure
1. $\mathcal{H}^0 = 3$ per la @prop:haus-counting. $\mathcal{H}^1 = 0$, poiché i tre punti formano un δ-ricoprimento con somma $0$ per ogni $\delta$.
2. Ogni lato è un segmento con $\mathcal{H}^1 = 1$ (@ex:haus-segment), e i vertici hanno $\mathcal{H}^1 = 0$. Quindi i quattro lati privi dei loro vertici sono insiemi di Borel disgiunti, e $\mathcal{H}^1 = 4$ per il @thm:haus-properties.
3. $\mathcal{H}^2 = \kappa_2 m_2 = \frac4\pi \cdot \pi = 4$.
:::

::: answer chk:haus-dimension
1. $\mathcal{H}^{1/2}(E) = \infty$ e $\mathcal{H}^2(E) = 0$ per il @thm:haus-jump, e $\dim_H E = 1$.
2. Il segmento ha dimensione $1$ e $\mathbb{Q}^2$ è numerabile, quindi l'unione ha dimensione $\max(1, 0) = 1$ per la @prop:haus-countable-stability.
3. L'applicazione $(x, y) \mapsto (x, 0)$ è di Lipschitz con $L = 1$ e manda il quadrato, di dimensione $2$, su un segmento di dimensione $1$.
:::

::: answer chk:haus-self-similar
1. $5 \cdot 3^{-s} = 1$ dà $s = \log 5/\log 3 \approx 1.4650$.
2. $\operatorname{diam} U = 0.07$ e $3^{-3} \le 0.07 < 3^{-2}$, quindi $k = 2$ e $\mu_c(U) \le 2^{-2} = \frac14$.
3. Con $V = (0, 1)$ le immagini $(0, \frac12)$ e $(\frac12, 1)$ sono contenute in $V$ e sono disgiunte. L'attrattore è $[0, 1] = [0, \frac12] \cup [\frac12, 1]$, di dimensione $1$, e $2 \cdot 2^{-1} = 1$ dà $s = 1$.
:::

::: answer chk:haus-box
1. $5$: i quadrati $[\frac j4, \frac{j+1}4) \times [0, \frac14)$ per $j = 0, \dots, 4$. L'ultimo incontra il segmento solo in $(1, 0)$.
2. $0$. Un insieme di $k$ punti ha $N_\delta \le k$, quindi $\log N_\delta / \log(1/\delta) \to 0$.
3. $P$ punti incontrano al massimo $P$ scatole, quindi $N_\delta \le P$. Per $\delta$ piccolo il conteggio smette di crescere e la pendenza tende a $0$.
:::

::: answer chk:haus-next
1. Il criterio di Carathéodory (@thm:omeas-caratheodory), nella dimostrazione del @thm:haus-metric-borel. L'unicità delle misure invarianti per traslazioni (@thm:omeas-translation-unique) è tornata anche nella @prop:haus-lebesgue-line.
2. La misura $\frac{\alpha_n}{2^n} \mathcal{H}^n$, per la costante esatta $\kappa_n = 2^n/\alpha_n$.
:::

## Esercizi

::: solution exr:haus-middle-half
$2 \cdot 4^{-s} = 1$ dà $s = \log 2/\log 4 = \frac12$. Con $V = (0, 1)$ le immagini $(0, \frac14)$ e $(\frac34, 1)$ sono contenute in $V$ e sono disgiunte. Quindi la condizione dell'insieme aperto è verificata, e il @thm:haus-self-similar dà $\dim_H = \frac12$.
:::

::: solution exr:haus-finite
$\mathcal{H}^0(E) = k$ per la @prop:haus-counting. Per $s > 0$ i $k$ insiemi di un punto formano un δ-ricoprimento per ogni $\delta$, con somma $k \cdot 0^s = 0$. Quindi $\mathcal{H}^s(E) = 0$ e $\dim_H E = 0$.
:::

::: solution exr:haus-delta-not-metric
$\operatorname{dist}(A, B) = \frac12 > 0$. L'insieme $\{0, \frac12\}$ ha diametro $\frac12 \le 1$ e ricopre $A \cup B$, quindi $\mathcal{H}^0_1(A \cup B) = 1$. Ma $\mathcal{H}^0_1(A) + \mathcal{H}^0_1(B) = 2$.
:::

::: solution exr:haus-heuristic
Ogni $f_i(F)$ è compatto, quindi è un insieme di Borel. Per il @thm:haus-properties e la @prop:haus-scaling,
$$ \mathcal{H}^t(F) = \sum_i \mathcal{H}^t(f_i(F)) = \sum_i r_i^t \, \mathcal{H}^t(F) . $$
Dividiamo per $\mathcal{H}^t(F) \in (0, \infty)$. Allora $\varphi(t) = 1$, e $\varphi$ ha una sola radice.
:::

::: solution exr:haus-even-digits
Sia $f_a(x) = (x + a)/10$ per $a \in \{0, 2, 4, 6, 8\}$, una similitudine di rapporto $\frac1{10}$. L'insieme $E$ è compatto, come immagine dello spazio compatto $\{0, 2, 4, 6, 8\}^{\mathbb{N}}$ tramite l'applicazione continua $(a_k) \mapsto \sum_k a_k 10^{-k}$. Un numero sta in $E$ esattamente quando è della forma $(a_1 + y)/10$ con $y \in E$, quindi $E = \bigcup_a f_a(E)$, e $E$ è l'attrattore per il @thm:cmap-hutchinson. Con $V = (0, 1)$ le immagini $(\frac{a}{10}, \frac{a + 1}{10})$ sono disgiunte, quindi la condizione dell'insieme aperto è verificata. Allora $5 \cdot 10^{-s} = 1$ e $\dim_H E = \log 5/\log 10 \approx 0.6990$. I test Go trovano $0.698970004336$ con la bisezione.
:::

::: solution exr:haus-carpet
Il tappeto è l'attrattore delle $8$ applicazioni $x/3 + a$ con $a \in \{0, \frac13, \frac23\}^2$ e $a \ne (\frac13, \frac13)$. Infatti gli stadi sono le immagini di $[0, 1]^2$ tramite le potenze dell'operatore di Hutchinson del @thm:cmap-hutchinson. Decrescono, quindi convergono alla loro intersezione. Con $V = (0, 1)^2$ le immagini sono quadrati aperti disgiunti in $V$. Quindi $8 \cdot 3^{-s} = 1$ dà $\dim_H = \log 8/\log 3 \approx 1.8928$.
:::

::: solution exr:haus-one-over-n
$E$ è numerabile, quindi $\dim_H E = 0$. Sia $M = \lfloor \delta^{-1/2} \rfloor$. Per $1 \le n < n' \le M$,
$$ \frac1n - \frac1{n'} \ge \frac{1}{n(n+1)} > \frac{1}{M^2} \ge \delta , $$
e due punti nello stesso intervallo della griglia differiscono di meno di $\delta$. Quindi i punti $1/n$ con $n \le M$ stanno in $M$ intervalli distinti, e $N_\delta(E) \ge M$. Gli altri punti stanno in $[0, \frac{1}{M+1}] \subseteq [0, \delta^{1/2}]$, che incontra al massimo $\delta^{1/2}/\delta + 1$ intervalli della griglia. Quindi $N_\delta(E) \le 2\delta^{-1/2} + 1$. Entrambe le stime danno $\log N_\delta(E)/\log(1/\delta) \to \frac12$. I test Go contano $N_\delta = 2^{k/2 + 1}$ per $\delta = 2^{-k}$ e $k = 10, 12, \dots, 24$, con pendenza $0.5000$.
:::

::: solution exr:haus-cantor-box
Gli intervalli di $C_k$ sono $[a, a + 3^{-k}]$, dove $a = \sum_{j \le k} e_j 3^{-j}$ con $e_j \in \{0, 2\}$ è un multiplo di $3^{-k}$. Entrambi gli estremi stanno in $C$. Quindi ciascuno dei $2^k$ intervalli mette il proprio punto $a$ nel proprio intervallo della griglia $[a, a + 3^{-k})$, e $N_{3^{-k}}(C) \ge 2^k$. Ogni intervallo incontra solo gli intervalli della griglia che iniziano in $a$ e in $a + 3^{-k}$, quindi $N_{3^{-k}}(C) \le 2^{k+1}$. Allora
$$ \frac{k \log 2}{k \log 3} \le \frac{\log N_{3^{-k}}(C)}{\log 3^k} \le \frac{(k + 1) \log 2}{k \log 3} , $$
e per la @sec:haus-box le potenze $\delta = 3^{-k}$ bastano. I test Go verificano le due stime per $k = 1, \dots, 7$ su punti del gioco del caos.
:::

::: solution exr:haus-unequal
Poniamo $u = 2^{-s}$. Allora $2^{-s} + 4^{-s} = u + u^2 = 1$, quindi $u = (\sqrt5 - 1)/2$ e $2^s = 1/u = (1 + \sqrt5)/2$. Con $V = (0, 1)$ le immagini $(0, \frac12)$ e $(\frac34, 1)$ sono disgiunte, quindi il @thm:haus-self-similar dà $\dim_H F = \log\frac{1 + \sqrt5}{2}/\log 2 \approx 0.6942$.
:::

::: solution exr:haus-graph
L'applicazione $g(x) = (x, f(x))$ soddisfa $|g(x) - g(y)| \le \sqrt{1 + L^2} \, |x - y|$. Quindi $\mathcal{H}^1(G) \le \sqrt{1 + L^2} \, \mathcal{H}^1([0, 1]) = \sqrt{1 + L^2}$ per la @prop:haus-lipschitz e la @prop:haus-lebesgue-line. La proiezione $(x, y) \mapsto x$ è di Lipschitz con $L = 1$ e manda $G$ su $[0, 1]$, quindi $1 \le \mathcal{H}^1(G)$. Allora $\dim_H G = 1$.
:::

::: solution exr:haus-metric-converse
Sia $\operatorname{dist}(A, B) > 0$ e sia $K = \overline{A}$, un insieme chiuso. Ogni punto di $K$ ha distanza $0$ da $A$, quindi $K \cap B = \varnothing$. Usiamo $E = A \cup B$ come insieme di prova per $K$: $E \cap K = A$ e $E \setminus K = B$. Quindi $\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$.
:::

::: solution exr:haus-content
Poiché $\mathcal{H}^s_\infty \le \mathcal{H}^s_\delta \le \mathcal{H}^s$, un'implicazione è chiara. Per $s = 0$, entrambe le quantità valgono $0$ solo se $E = \varnothing$. Sia $s > 0$ e $\mathcal{H}^s_\infty(E) = 0$, e sia $\varepsilon > 0$. Esiste un ricoprimento con $\sum_j (\operatorname{diam} U_j)^s < \varepsilon$. Allora ogni termine soddisfa $(\operatorname{diam} U_j)^s < \varepsilon$, quindi è un $\varepsilon^{1/s}$-ricoprimento, e $\mathcal{H}^s_{\varepsilon^{1/s}}(E) < \varepsilon$. Per un $\delta$ fissato e $\varepsilon \le \delta^s$ questo dà $\mathcal{H}^s_\delta(E) \le \mathcal{H}^s_{\varepsilon^{1/s}}(E) < \varepsilon$. Quindi $\mathcal{H}^s_\delta(E) = 0$ per ogni $\delta$, e $\mathcal{H}^s(E) = 0$.
:::

::: solution exr:haus-hausdorff
La funzione di Cantor soddisfa $c(x/3) = c(x)/2$ e $c(\frac23 + \frac{x}{3}) = \frac12 + c(x)/2$ per $x \in [0, 1]$, e $3^s = 2$.

1. Per $k = 0$ gli estremi sono $0$ e $1$, e $c(1) - c(0) = 1 = 1^s$. Gli estremi di $C_{k+1}$ sono $x'/3$ e $\frac23 + x'/3$ per gli estremi $x'$ di $C_k$. Se $x = x'/3$ e $y = y'/3$, allora $c(y) - c(x) = \frac12 (c(y') - c(x')) \le \frac12 (3(y - x))^s = (y - x)^s$. Il caso $x, y \ge \frac23$ è analogo. Se $x = x'/3$ e $y = \frac23 + y'/3$, allora, allo stesso modo, $c(\frac13) - c(x) = \frac12 (c(1) - c(x')) \le u^s$ e $c(y) - c(\frac23) = \frac12 (c(y') - c(0)) \le v^s$, con $u = \frac13 - x$ e $v = y - \frac23$ in $[0, \frac13]$. Poiché $c(\frac13) = c(\frac23)$ e $t^s$ è concava,
$$ c(y) - c(x) \le u^s + v^s \le 2 \Big( \frac{u + v}{2} \Big)^s = \Big( \frac{3 (u + v)}{2} \Big)^s \le \Big( u + v + \frac13 \Big)^s = (y - x)^s , $$
dove si è usato $2 = 3^s$, e $\frac32 (u + v) \le u + v + \frac13$ perché $u + v \le \frac23$.
2. Gli estremi sono densi in $C$ e $c$ è continua, quindi la stima vale per $x \le y$ in $C$. Per $0 \le x \le y \le 1$, se $[x, y]$ non incontra $C$, allora $c(x) = c(y)$. Altrimenti siano $x^*$ e $y^*$ il punto minore e il punto maggiore di $C \cap [x, y]$. Allora $c(x) = c(x^*)$, $c(y) = c(y^*)$ e $y^* - x^* \le y - x$.

Ora sia $U \subseteq \mathbb{R}$ chiuso e $[x_0, x_1] = [\inf U, \sup U] \cap [0, 1]$. Allora $\mu_c(U) \le \mu_c([x_0, x_1]) = c(x_1) - c(x_0) \le (\operatorname{diam} U)^s$, e $\mu_c(U) = 0$ se $U$ non incontra $[0, 1]$. Il @thm:haus-mass-distribution con $b = 1$ dà $\mathcal{H}^s(C) \ge 1$, e la @prop:haus-cantor dà $\mathcal{H}^s(C) \le 1$.
:::

::: solution exr:haus-hutchinson
$3 \cdot 2^{-s} = 1$ dà $s = \log 3/\log 2 \approx 1.585$. Poiché $[0, 1] = [0, \frac12] \cup [\frac14, \frac34] \cup [\frac12, 1]$, l'attrattore è $[0, 1]$, di dimensione $1 < s$. Se valesse la condizione dell'insieme aperto, la parte (2) del @thm:haus-self-similar darebbe $\dim_H [0, 1] = s > 1$. Quindi la condizione non vale. Ecco una verifica diretta: se $V$ fosse un aperto non vuoto e limitato con immagini disgiunte $f_i(V) \subseteq V$, allora l'@eq:omeas-dilation darebbe $m(V) \ge 3 \cdot \frac12 m(V)$, il che è falso poiché $0 < m(V) < \infty$.
:::

::: solution exr:haus-compute
Il test Go esegue `ChaosGame` con seme $1$, $10^6$ punti dopo $100$ passi iniziali, e `BoxDim` con base $2$. I conteggi per $k = 4, \dots, 14$ sono $8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987$, i numeri di Fibonacci. La pendenza trovata è $0.6944$, contro $\log\frac{1 + \sqrt5}{2}/\log 2 \approx 0.6942$. I numeri di Fibonacci non sono un caso. Poiché $F = f_1(F) \cup f_2(F)$ con copie di rapporti $\frac12$ e $\frac14$, ci si aspetta $N_{2^{-k}} = N_{2^{-k+1}} + N_{2^{-k+2}}$. I rapporti tra questi conteggi tendono a $\frac{1 + \sqrt5}{2}$, quindi la pendenza tende alla dimensione.
:::

::: solution exr:haus-lean
La dimostrazione usa il fatto che l'immagine di un'applicazione da un tipo numerabile è numerabile.

```lean
import Mathlib.Topology.MetricSpace.HausdorffDimension

theorem dimH_rationals : dimH (Set.range ((↑) : ℚ → ℝ)) = 0 :=
  (Set.countable_range _).dimH_zero
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
