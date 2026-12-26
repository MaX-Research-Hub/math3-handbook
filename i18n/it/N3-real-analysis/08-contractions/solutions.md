---
title: Soluzioni
source: content/N3-real-analysis/08-contractions/solutions.md
source_hash: "def0c353"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cmap-banach
1. Sì, con $L = \tfrac12$, poiché $|f(x) - f(y)| = \tfrac12 |x - y|$. Il punto fisso è $2$ e $f^n(0) = 2 - 2^{1-n}$.
2. Su $[0, \tfrac13]$ l'applicazione assume valori in $[0, \tfrac19]$ e $|x^2 - y^2| = (x + y) |x - y| \le \tfrac23 |x - y|$. Quindi è una contrazione con $L = \tfrac23$. Su $[0, 1]$ non lo è, poiché ha i due punti fissi $0$ e $1$.
3. Per l'@eq:cmap-distance-bound la distanza è al più $10^{-3}/(1 - \tfrac12) = 2 \cdot 10^{-3}$.
:::

::: answer chk:cmap-linear
1. Qui $T^2 = 0$, quindi la serie è $I + T$, con le righe $(1, a)$ e $(0, 1)$. Converge per ogni $a$, e $(I - T)(I + T) = I - T^2 = I$.
2. Sì: in ogni riga l'elemento diagonale $3$ supera la somma $2$ degli altri elementi. La costante è $L = \tfrac23$.
3. La differenza è $\sum_{k \ge 2} T^k$, con norma al più $\sum_{k \ge 2} 2^{-k} = \tfrac12$.
:::

::: answer chk:cmap-integral-equations
1. Qui $\lambda = \tfrac12$ e $|k| \le 1$ su $[0, 1]^2$. Quindi $\lVert \lambda K \rVert \le \tfrac12$ e l'applicazione $f \mapsto x + \lambda K f$ è una contrazione dello spazio di Banach $C[0, 1]$ con costante $\tfrac12$.
2. Le iterate sono $f_1 = 1 + t$ e $f_2 = 1 + t + t^2/2$. Sono le somme parziali della serie esponenziale e la soluzione è $e^t$.
3. Per induzione $V^n 1 = t^n/n!$, quindi $\lVert V^n \rVert \ge 1/n!$. La disuguaglianza dell'@eq:cmap-volterra-bound con $M = 1$ dà $\lVert V^n \rVert \le 1/n!$, dunque $\lVert V^n \rVert = 1/n!$.
:::

::: answer chk:cmap-picard
1. Poiché $|\partial f/\partial y| = |t \cos y| \le 2$, il teorema di Lagrange dà $L = 2$. La funzione $f$ è continua, quindi il @thm:cmap-picard-lindelof garantisce esattamente una soluzione su $[0, 2]$.
2. Per la norma del massimo non è una contrazione: con $y = 1$ e $z = 0$, $\Phi y - \Phi z = t$, la cui norma è $3$. Per $\lVert \cdot \rVert_2$ è una contrazione con costante $\tfrac12$, poiché $K = 2 = 2L$.
3. Per $y = e^t$ su $[0, 1]$, $e^{-t} y(t) = 1$, quindi $\lVert y \rVert_1 = 1$. Per $y = t$ su $[0, 2]$, il massimo di $t e^{-t}$ è in $t = 1$, quindi $\lVert y \rVert_1 = 1/e$.
:::

::: answer chk:cmap-parameters
1. L'applicazione $f(x, \mu) = \tfrac12 \cos x + \mu$ è una contrazione in $x$ con $L = \tfrac12$, e $|f(x, \mu) - f(x, \nu)| = |\mu - \nu|$. Per la @prop:cmap-parameter con $M = 1$, $p$ è lipschitziana con costante $1/(1 - \tfrac12) = 2$.
2. Qui $f = g$, quindi $\varepsilon = 0$, e $L = 1$ poiché $|\cos| \le 1$. Il @thm:cmap-dependence dà $|y(t) - z(t)| \le 10^{-3} e^5 \approx 0.148$.
3. La condizione 1 non vale, poiché nessun $L < 1$ funziona per ogni $\mu$: per $\mu = 1$ l'applicazione è l'identità. Il punto fisso è $0$ per $\mu < 1$, mentre per $\mu = 1$ ogni punto è fisso.
:::

::: answer chk:cmap-fractals
1. Il punto $1$ ha distanza $1$ da $\{ 0 \}$, quindi $d_H(\{ 0 \}, [0, 1]) = 1$. Allo stesso modo il punto $2$ dà $d_H([0, 1], [0, 2]) = 1$.
2. L'intervallo $[0, 1]$, poiché $[0, \tfrac12] \cup [\tfrac12, 1] = [0, 1]$ e l'attrattore è unico.
3. L'applicazione $\tfrac12 (x + v_i)$ fissa il vertice $v_i$. Sia $x \in F$. Allora $f_i^n(x) \in F$ per ogni $n$, e $f_i^n(x) \to v_i$ per il @thm:cmap-banach. Poiché $F$ è chiuso, $v_i \in F$.
:::

::: answer chk:cmap-beyond
1. La condizione vale, poiché $|f'(x)| = x/\sqrt{x^2 + 1} < 1$. Ma $f(10) = \sqrt{101} > 10$, quindi $f$ non manda $[0, 10]$ in sé.
2. Sia $f(x) = 4x^3 - 6x^2 + 3x$. Allora $f'(x) = 3(2x - 1)^2 \ge 0$, $f(0) = 0$ e $f(1) = 1$, quindi $f$ manda $[0, 1]$ in sé. I suoi punti fissi sono le radici di $2x(2x - 1)(x - 1)$, cioè $0$, $\tfrac12$ e $1$.
3. No. Una rotazione della circonferenza di un angolo che non è multiplo di $2\pi$ non ha punti fissi.
:::

## Esercizi

::: solution exr:cmap-constants
1. Una contrazione con $L = \tfrac12$, poiché $|\sin x - \sin y| \le |x - y|$. Il punto fisso è $p \approx 1.4987$.
2. Su $[0, \infty)$, $|f(x) - f(y)| = |x - y|/((1 + x)(1 + y))$, e il rapporto tende a $1$ per $x, y \to 0$, quindi nessun $L < 1$ funziona. L'applicazione manda $[\tfrac12, 1]$ in $[\tfrac12, \tfrac23]$, e lì il rapporto è al più $\tfrac49$. Il punto fisso è $(\sqrt5 - 1)/2 \approx 0.618$.
3. Una contrazione con $L = \tfrac12$, poiché $|f(x, y) - f(x', y')| = \max(|y - y'|/2, \, |x - x'|/3)$. Il punto fisso soddisfa $x = y/2$ e $y = x/3 + 1$, quindi è $(\tfrac35, \tfrac65)$.
4. Su $[1, \infty)$, $|\sqrt x - \sqrt y| = |x - y|/(\sqrt x + \sqrt y) \le \tfrac12 |x - y|$, e il punto fisso è $1$. Su $[0, 1]$ l'applicazione ha i due punti fissi $0$ e $1$, quindi non è una contrazione.
:::

::: solution exr:cmap-cosine
1. I valori sono $x_1 = 1$, $x_2 = 0.5403$, $x_3 = 0.8576$, $x_4 = 0.6543$ e $x_5 = 0.7935$.
2. Qui $d(x_0, x_1) = 1$ e $L = \sin 1 \approx 0.8415$. La stima $L^n/(1 - L) \le 10^{-6}$ richiede $n \ge 90.7$, quindi $n = 91$.
3. La stima $L \, |x_{n-1} - x_n|/(1 - L) \le 10^{-6}$ vale per la prima volta per $n = 40$, con $x_{40} = 0.7390851$. La stima a posteriori richiede meno della metà dei passi.
:::

::: solution exr:cmap-neumann-matrix
1. Per $k = 1$ si ha $T$. Se vale per $k$, allora $T^{k+1} = T^k T$ ha elemento in alto a destra $a^k b + k a^{k-1} b \, a = (k + 1) a^k b$.
2. Le somme sono $\sum a^k = 1/(1 - a)$ e $\sum k a^{k-1} b = b/(1 - a)^2$. Quindi la somma ha righe $(1/(1 - a), \, b/(1 - a)^2)$ e $(0, 1/(1 - a))$. Il prodotto con $I - T$, che ha righe $(1 - a, -b)$ e $(0, 1 - a)$, è $I$.
3. La norma rispetto alla norma del massimo è la massima somma di riga, $\tfrac12 + 4 > 1$. Ma $\lVert T^k \rVert = 2^{-k} + 8k \, 2^{-k}$, e questa serie converge. Quindi vale la prima ipotesi $\sum \lVert T^k \rVert < \infty$, e $(I - T)^{-1}$ ha righe $(2, 16)$ e $(0, 2)$.
:::

::: solution exr:cmap-jacobi-practice
1. Le somme degli altri elementi di ogni riga, divise per gli elementi diagonali, sono $\tfrac24$, $\tfrac35$ e $\tfrac36$, quindi $L = \tfrac35$.
2. I passi danno $x_1 = (1.5, 1.6, 1.5)$, $x_2 = (0.725, 0.7, 0.7167)$ e $x_3 = (1.1458, 1.1683, 1.1458)$. La stima a priori è $L^3 \cdot 1.6/(1 - L) = 0.864$, la stima a posteriori è $1.5 \cdot 0.4683 = 0.702$ e l'errore vero è $0.168$.
3. I passi danno $(1.5, 1.3, 0.8167)$, $(0.9708, 1.0792, 0.9785)$ e $(0.9856, 1.0115, 0.9986)$, con errore $0.0144$.
4. Il passo mandi $x$ in $u$ e $x'$ in $u'$, e siano $e = x - x'$ ed $e' = u - u'$. Allora $a_{ii} e'_i = -\sum_{j < i} a_{ij} e'_j - \sum_{j > i} a_{ij} e_j$. Supponiamo $|e'_j| \le L \lVert e \rVert$ per $j < i$. Poiché $L < 1$, ogni termine è al più $|a_{ij}| \, \lVert e \rVert$, quindi $|e'_i| \le \lVert e \rVert \sum_{j \ne i} |a_{ij}|/|a_{ii}| \le L \lVert e \rVert$. Per induzione su $i$, $\lVert e' \rVert \le L \lVert e \rVert$.
:::

::: solution exr:cmap-a-posteriori
1. Per la disuguaglianza triangolare, $d(x_n, x_{n+1}) \le d(x_n, p) + d(p, f(x_n)) \le (1 + L) \, d(x_n, p)$.
2. Per induzione, $d(x_{n-1}, x_n) \le L^{n-1} d(x_0, x_1)$. Moltiplichiamo per $L/(1 - L)$.
3. Qui $p = 0$ e $d(x_n, p) = L^n$. La stima a priori è $L^n (1 - L)/(1 - L) = L^n$, e quella a posteriori è $L (L^{n-1} - L^n)/(1 - L) = L^n$. Entrambe sono esatte. La stima dal basso del punto 1 è $L^n (1 - L)/(1 + L)$, che è più piccolo.
:::

::: solution exr:cmap-volterra-sine
1. Sia $V f(t) = \int_0^t (t - s) f(s) \, ds$. Per $f(s) = s^k$, si ha $V f(t) = t^{k+2}/((k + 1)(k + 2))$. Quindi $f_1 = t$, $f_2 = t - t^3/6$ e $f_3 = t - t^3/6 + t^5/120$.
2. Le iterate sono le somme parziali della serie di $\sin t$. L'integrazione per parti dà $\int_0^t (t - s) \sin s \, ds = t - \sin t$, quindi $f = \sin$ risolve l'equazione. Per il @thm:cmap-volterra è l'unica soluzione.
3. La derivata di $\int_0^t (t - s) f(s) \, ds$ è $\int_0^t f(s) \, ds$, per il @thm:ftc-first. Quindi una soluzione soddisfa $f(0) = 0$, $f'(t) = 1 - \int_0^t f$ e $f'' = -f$. Viceversa, se $f'' = -f$ con queste condizioni iniziali, allora $f' = 1 - \int_0^t f$, e un'altra integrazione, con l'integrazione per parti qui sopra, dà l'equazione.
:::

::: solution exr:cmap-segment-square
1. Ciascun punto di $S$ appartiene a $Q$, e il punto $(x, 1)$ ha distanza $1$ da $S$, quindi $d_H(S, Q) = 1$. I vertici $(0, 1)$ e $(1, 1)$ hanno distanza $1$ da $S$, e ogni punto di $S$ dista al più $\tfrac12$ da un vertice, quindi $d_H(S, V) = 1$. Il centro di $Q$ ha distanza $\sqrt2/2$ da $V$, e nessun punto di $Q$ è più lontano, quindi $d_H(V, Q) = \sqrt2/2$.
2. Il centro ha distanza $\tfrac12$ dal bordo, e nessun punto è più lontano. Quindi la distanza è $\tfrac12$.
3. Sia $\delta = d_H(A, B)$. Allora $d(a, B) \le \delta$ per ogni $a \in A$, quindi $A \subseteq B_\delta$, e nello stesso modo $B \subseteq A_\delta$. Se $A \subseteq B_\varepsilon$ e $B \subseteq A_\varepsilon$, allora ogni $d(a, B)$ e ogni $d(b, A)$ è al più $\varepsilon$, quindi $\delta \le \varepsilon$.
:::

::: solution exr:cmap-no-fixed-point
1. Per $x \ge 1$, $f(x) > x \ge 1$. Inoltre $f(x) - f(y) = (x - y)(1 - 1/(xy))$. Per $x \ne y$ in $X$, $xy > 1$, quindi il fattore appartiene a $(0, 1)$.
2. Un punto fisso dovrebbe soddisfare $1/x = 0$. Il rapporto $1 - 1/(xy)$ tende a $1$ per $x, y \to \infty$, quindi $f$ non ha una costante di contrazione $L < 1$, come richiede il @thm:cmap-banach. Lo spazio $X$ è completo e non compatto, quindi neppure la @prop:cmap-edelstein si applica.
3. Qui $x_{n+1}^2 = x_n^2 + 2 + 1/x_n^2 \ge x_n^2 + 2$, e $x_0^2 = 1$. Per induzione $x_n^2 \ge 2n + 1$.
:::

::: solution exr:cmap-grid-constant
1. Sia $c = e^{K t_{j-1}}$ e $u = Kh$. La regola dei trapezi dà $\tfrac{h}{2} c (1 + e^u)$, e l'integrale è $c (e^u - 1)/K$. Il rapporto è $\tfrac{u}{2} (e^u + 1)/(e^u - 1) = \tfrac{u}{2} \coth(\tfrac{u}{2})$, e $u/2 = Lh$.
2. Sia $\delta = \lVert y - y' \rVert_K$, quindi $|y_j - y'_j| \le \delta e^{K(t_j - a)}$. Per l'@eq:cmap-lipschitz,
$$ |z_i - z'_i| \le L \delta \sum_{j=1}^{i} \tfrac{h}{2} \big( e^{K(t_{j-1} - a)} + e^{K(t_j - a)} \big) = L \delta \, Lh \coth(Lh) \, \frac{e^{K(t_i - a)} - 1}{K} , $$
per il punto 1 su ogni cella. Moltiplichiamo per $e^{-K(t_i - a)}$ e usiamo $L/K = \tfrac12$.
3. Per $x \to 0$, $x \coth x = x \cosh x/\sinh x \to 1$, quindi $q \to \tfrac12$. La funzione $x \coth x$ cresce su $(0, \infty)$, e $\tfrac12 \coth \tfrac12 \approx 1.082$. Quindi $q \le 0.541$ per $Lh \le \tfrac12$.
:::

::: solution exr:cmap-ode-dependence
1. L'insieme $[a, b] \times P$ è compatto e l'applicazione $(t, \mu) \mapsto f(t, y(t), \mu)$ è continua su di esso, quindi è uniformemente continua. Dunque per $\varepsilon > 0$ esiste un $\delta > 0$ tale che $|f(t, y(t), \mu) - f(t, y(t), \nu)| \le \varepsilon$ per ogni $t$ quando $d(\mu, \nu) < \delta$. Allora $\lVert \Phi_\mu y - \Phi_\nu y \rVert_\infty \le (b - a) \varepsilon$.
2. Sia $X = C([a, b], \mathbb{R}^n)$ con la norma $\lVert \cdot \rVert_K$ con $K = 2L$. Per la dimostrazione del @thm:cmap-picard-lindelof, ogni $\Phi_\mu$ è una contrazione con costante $\tfrac12$. Poiché $\lVert \cdot \rVert_K \le \lVert \cdot \rVert_\infty$, il punto 1 dà la condizione 2 della @prop:cmap-parameter. Dunque $\mu \mapsto y_\mu$ è continua rispetto a $\lVert \cdot \rVert_K$ e, per l'@eq:cmap-weighted-equivalent, anche rispetto alla norma del sup.
3. La differenza $f(t, x, \mu) - f(t, x, \nu) = (\mu - \nu) x$ non è limitata in $x$, quindi non esiste alcun $\varepsilon$. Le soluzioni sono $e^{\mu t}$ e, per il teorema di Lagrange in $\mu$, $|e^{\mu t} - e^{\nu t}| \le |\mu - \nu| \, t e^t$.
:::

::: solution exr:cmap-ifs-compute
1. Il pacchetto `examples/N3/ifs` contiene entrambi gli algoritmi, con il triangolo di Sierpiński e la felce di Barnsley.
2. Dalla griglia completa di $2^k \times 2^k$ pixel l'iterazione si ferma a $3^k$ pixel: $27$ dopo $4$ passi per $k = 3$, $729$ dopo $7$ passi per $k = 6$ e $6561$ dopo $9$ passi per $k = 8$. Da un singolo pixel in un angolo, sulla griglia con $k = 6$, si arriva agli stessi $729$ pixel.
3. Con $100000$ punti del gioco del caos, scartati i primi $20$, i punti segnano $8521$ pixel. L'iterazione di insiemi a partire da questi pixel si ferma dopo $17$ passi a $8980$ pixel. Il gioco del caos visita raramente le parti sottili della felce, mentre l'iterazione di insiemi le riempie.
:::

::: solution exr:cmap-lean
Le variabili dichiarano uno spazio metrico completo non vuoto $X$.

```lean
open Function

variable {X : Type*} [MetricSpace X] [CompleteSpace X] [Nonempty X]
  {K : NNReal} {f : X → X}

example (hf : ContractingWith K f) : IsFixedPt f (ContractingWith.fixedPoint f hf) :=
  hf.fixedPoint_isFixedPt

example (hf : ContractingWith K f) {x : X} (hx : IsFixedPt f x) :
    x = ContractingWith.fixedPoint f hf :=
  hf.fixedPoint_unique hx

example (hf : ContractingWith K f) (x : X) (n : ℕ) :
    dist (f^[n] x) (ContractingWith.fixedPoint f hf) ≤ dist x (f x) * (K : ℝ) ^ n / (1 - K) :=
  hf.apriori_dist_iterate_fixedPoint_le x n

example [CompleteSpace (Set.Icc (0 : ℝ) 1)] [Nonempty (Set.Icc (0 : ℝ) 1)]
    (g : Set.Icc (0 : ℝ) 1 → Set.Icc (0 : ℝ) 1) (hg : ∀ x, (g x : ℝ) = Real.cos x)
    (hc : ContractingWith K g) :
    ∃! p : Set.Icc (0 : ℝ) 1, Real.cos p = p := by
  refine ⟨ContractingWith.fixedPoint g hc, ?_, fun q hq => ?_⟩
  · rw [← hg]
    exact congrArg Subtype.val hc.fixedPoint_isFixedPt
  · exact hc.fixedPoint_unique (Subtype.ext ((hg q).trans hq))

example {R : Type*} [NormedRing R] [CompleteSpace R] (x : R) (h : ‖x‖ < 1) :
    (1 - x) * ∑' k : ℕ, x ^ k = 1 :=
  mul_neg_geom_series x h
```

L'insieme $[0, 1]$ è chiuso in $\mathbb{R}$, quindi il sottotipo è completo, ed è non vuoto. L'esempio prende questi due fatti come argomenti impliciti, e `isClosed_Icc.completeSpace_coe` dimostra il primo. La costante $K = \sin 1$ deriva dal teorema di Lagrange, come nell'@exr:cmap-cosine.
:::

::: solution exr:cmap-power-contraction
1. Sia $g = f^m$ e sia $p$ il suo punto fisso. Allora $g(f(p)) = f(g(p)) = f(p)$, quindi $f(p)$ è un punto fisso di $g$ e $f(p) = p$. Ogni punto fisso di $f$ è un punto fisso di $g$, quindi $p$ è l'unico.
2. Per $r = 0, \dots, m - 1$, la successione $f^{km + r}(x_0) = g^k(f^r(x_0))$ tende a $p$ per $k \to \infty$. Queste $m$ successioni contengono tutte le iterazioni, quindi $f^n(x_0) \to p$.
3. Per induzione su $k$, $|\Phi^k y(t) - \Phi^k z(t)| \le \dfrac{L^k (t - a)^k}{k!} \lVert y - z \rVert_\infty$. Il passo da $k$ a $k + 1$ inserisce questa stima nell'@eq:cmap-picard-difference e integra. Poiché $c^m/m! \to 0$, l'applicazione $\Phi^m$ è una contrazione per un opportuno $m$ e le parti 1 e 2 danno il teorema.
:::

::: solution exr:cmap-attractor-points
1. Una composizione di $k$ map con le costanti $L_i \le L$ ha costante $L^k$. La map $f_w$ manda $F$ in sé, e $F$ è completo, quindi $f_w$ ha un punto fisso in $F$. Per l'unicità, è il punto fisso $p_w$ in $X$.
2. Poiché $F = H^k(F)$, $F$ è l'unione degli insiemi $f_w(F)$ al variare delle parole di lunghezza $k$. Ciascuna $f_w$ moltiplica le distanze per al più $L^k$.
3. Tutti i $p_w$ appartengono all'insieme chiuso $F$, quindi anche la loro chiusura appartiene a $F$. Sia $x \in F$ e $k \ge 1$. Per il punto 2, $x \in f_w(F)$ per una parola $w$ di lunghezza $k$. Inoltre $p_w = f_w(p_w) \in f_w(F)$, dunque $d(x, p_w) \le L^k \operatorname{diam} F$. Questo tende a $0$.
4. Per la parola $d_1 \cdots d_k$ nelle cifre $0$ e $1$, $f_w(x) = 0.d_1 \cdots d_k + 2^{-k} x$ in base $2$. Quindi $p_w$ è il numero le cui cifre binarie ripetono all'infinito $d_1 \cdots d_k$. Questi numeri sono densi nell'attrattore $[0, 1]$.
:::

::: solution exr:cmap-cantor-ifs
1. La mappa $f_1$ sposta le cifre ternarie di una posizione a destra e mette $0$ davanti, e $f_2$ mette $2$ davanti. Quindi $f_1(C) \cup f_2(C)$ è l'insieme dei numeri con tutte le cifre $0$ o $2$, che è $C$ per la @prop:cpt-cantor-digits. Poiché l'attrattore è unico, è $C$.
2. Il passo @eq:cpt-cantor-step dice $C_{n+1} = H(C_n)$, e $C_0 = [0, 1]$. Il @thm:cmap-hutchinson dà $d_H(C_n, C) \le 3^{-n} d_H([0, 1], C)$, e $d_H([0, 1], C) = \tfrac16$. Questo dà $\tfrac16 3^{-n}$, migliore della stima $\tfrac12 3^{-n}$ dell'@ex:cmap-hausdorff-cantor.
3. L'attrattore è l'insieme dei numeri $\sum_k a_k 4^{-k}$ con ogni $a_k \in \{ 0, 3 \}$, come nella parte 1. È l'insieme $D$ dell'@exr:cpt-box-dimension, poiché il passo da $D_n$ a $D_{n+1}$ è l'operatore $H$ di questo sistema.
:::

::: solution exr:cmap-edelstein-iterates
1. Se $x_n \ne p$, allora $d(x_{n+1}, p) = d(f(x_n), f(p)) < d(x_n, p)$. Se $x_n = p$, tutti i termini successivi sono $0$.
2. Lo spazio è compatto, quindi una successione parziale $x_{n_k}$ converge a un qualche $q$. Allora $d(q, p) = \lim d(x_{n_k}, p) = r$. L'applicazione $f$ è continua, quindi $x_{n_k + 1} \to f(q)$ e $d(f(q), p) = \lim d(x_{n_k + 1}, p) = r$.
3. Se $r > 0$, allora $q \ne p$ e $d(f(q), p) = d(f(q), f(p)) < d(q, p) = r$. Questo contraddice il punto 2, quindi $r = 0$.
4. Per il teorema di Lagrange, $(\sin x - \sin y)/(x - y) = \cos \xi$ per un $\xi$ compreso tra $x$ e $y$. Al crescere di $x, y \to 0$ questo rapporto tende a $1$.
:::

::: solution exr:cmap-bielecki
1. Sia $|f| \le R$. La funzione $k$ è uniformemente continua sul compatto $\Delta \times [-R, R]$. Per $t < t'$,
$$ Ff(t') - Ff(t) = g(t') - g(t) + \int_a^t \big( k(t', s, f(s)) - k(t, s, f(s)) \big) ds + \int_t^{t'} k(t', s, f(s)) \, ds , $$
e ogni termine è piccolo quando $t' - t$ è piccolo.
2. Sia $\delta = \lVert f - h \rVert_K$. Allora
$$ |Ff(t) - Fh(t)| \le L \int_a^t |f(s) - h(s)| \, ds \le L \delta \int_a^t e^{K(s - a)} \, ds \le \frac{L}{K} \delta e^{K(t - a)} . $$
Quindi $\lVert Ff - Fh \rVert_K \le \tfrac12 \delta$. Lo spazio $C[a, b]$ con $\lVert \cdot \rVert_K$ è completo, e il @thm:cmap-banach dà esattamente una soluzione.
3. Qui $k(t, s, u) = e^{s - t} \arctan u$ e $g(t) = t$. Poiché $|\arctan u - \arctan v| \le |u - v|$ e $e^{s - t} \le 1$ su $\Delta$, la parte 2 si applica con $L = 1$.
4. Prendi $g = y_0$ e $k(t, s, u) = f(s, u)$, che non dipende da $t$. Allora l'equazione è @eq:cmap-ivp-integral.
:::

::: solution exr:cmap-self-similar
1. La funzione $\varphi(s) = \sum r_i^s$ è continua e strettamente decrescente su $[0, \infty)$, con $\varphi(0) = m \ge 1$ e $\varphi(s) \to 0$. Quindi assume il valore $1$ in un solo punto.
2. Per l'insieme di Cantor, $2 \cdot 3^{-s} = 1$ dà $s = \log 2/\log 3 \approx 0.631$. Per il triangolo di Sierpiński, $3 \cdot 2^{-s} = 1$ dà $s = \log 3/\log 2 \approx 1.585$. Per la curva di Koch, $s = \log 4/\log 3 \approx 1.262$. Per i rapporti $\tfrac12$ e $\tfrac14$, poni $u = 2^{-s}$. Allora $u + u^2 = 1$, quindi $u = (\sqrt5 - 1)/2$ e $s = \log((1 + \sqrt5)/2)/\log 2 \approx 0.694$.
3. I $3^k$ triangoli $f_w(T)$ per le parole di lunghezza $k$ ricoprono $F$, dove $T$ è il triangolo con i tre vertici. Ognuno è contenuto in un quadrato di lato $2^{-k}$, quindi $N(2^{-k}) \le 3^k$. I $3^k$ punti $f_w(0)$ appartengono a $F$ e sono punti distinti della griglia dei multipli di $2^{-k}$. Un quadrato di lato $2^{-k}$ contiene al massimo $4$ punti di questa griglia, quindi $N(2^{-k}) \ge 3^k/4$. Allora $\log N(2^{-k})/\log 2^k \to \log 3/\log 2$, e l'argomento dell'@exr:cpt-box-dimension estende questo a tutti gli $s \to 0$.
4. Qui $3 \cdot 2^{-s} = 1$, quindi $s = \log 3/\log 2 > 1$. L'attrattore è $[0, 1]$, poiché $H([0, 1]) = [0, \tfrac12] \cup [\tfrac14, \tfrac34] \cup [\tfrac12, 1] = [0, 1]$, e la sua dimensione di box-counting è $1$. Le immagini si sovrappongono, quindi le copie contano alcuni punti più di una volta. Hutchinson dimostrò che le due dimensioni coincidono quando esiste un insieme aperto $U$ le cui immagini $f_i(U)$ sono disgiunte e contenute in $U$ [@hutchinson1981].
:::
