---
title: Soluzioni
source: content/N4-ordinary-differential-equations/09-linearization/solutions.md
source_hash: "79ab2537"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lzn-equilibria
1. Gli equilibri soddisfano $y = 0$ e $x - x^3 = 0$. Sono $(0, 0)$, $(1, 0)$ e $(-1, 0)$.
2. $E' = x_2 x_2' + \sin x_1 \, x_1' = x_2 (-\sin x_1) + \sin x_1 \, x_2 = 0$.
3. $I' = \beta I (S - \rho)$ con $\rho = 0.2 / 0.5 = 0.4$. Quindi $I$ cresce finché $S > 0.4$.
:::

::: answer chk:lzn-linearization
1. La matrice jacobiana di $(\sin x + y, x y - y)$ è $\begin{pmatrix} \cos x & 1 \\ y & x - 1 \end{pmatrix}$, che nell'origine è $\begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$. La linearizzazione è $y_1' = y_1 + y_2$, $y_2' = -y_2$, un punto di sella.
2. In $(0, 0)$ la matrice è $\begin{pmatrix} 0 & 1 \\ -1 & -3 \end{pmatrix}$, con $T = -3$, $D = 1$ e $T^2 - 4D = 5 > 0$. È un nodo stabile.
3. $A = \operatorname{diag}(-1, 1)$, quindi $D\varphi_t(\mathbf{0}) = e^{tA} = \operatorname{diag}(e^{-t}, e^t)$.
:::

::: answer chk:lzn-attracting
1. Sì. La matrice jacobiana nell'origine è $\operatorname{diag}(-1, -2)$, quindi $\alpha = -1$ e il teorema dà ogni tasso $\mu < 1$.
2. $e^{tA}(0, 1) = (4t e^{-t}, e^{-t})$, con lunghezza al quadrato $g(t) = (16 t^2 + 1) e^{-2t}$. Da $g'(t) = -2 e^{-2t} (16 t^2 - 16 t + 1)$ il massimo per $t \ge 0$ è in $t = \frac12 + \frac{\sqrt3}{4} \approx 0.933$, dove la lunghezza è $1.520$.
3. La matrice jacobiana in $(1, 1)$ è $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, con autovalori $\pm i$. Le loro parti reali sono $0$, non negative.
:::

::: answer chk:lzn-hartman-grobman
1. In $(2k\pi, 0)$ gli autovalori sono $\pm i$, quindi questi non sono iperbolici. In $((2k + 1)\pi, 0)$ sono $\pm 1$, e questi punti di sella sono iperbolici.
2. Sì per la prima coppia: la dimostrazione della @prop:lzn-one-dimension vale per $f(x) = -x^3$, poiché $T(x) = \frac{1}{2x^2} - \frac{1}{2\delta^2}$ tende comunque a $\infty$ per $x \to 0$. No per la seconda coppia: una coniugazione manda soluzioni che tendono all'equilibrio in soluzioni che vi tendono, e per $x' = x$ non ce ne sono, a parte $0$.
3. Gli autovalori sono $3$, con autovettore $(1, 1)$, e $-1$, con $(1, -1)$. Quindi $E^u$ è la retta per $(1, 1)$ e $E^s$ la retta per $(1, -1)$.
:::

::: answer chk:lzn-stable-manifold
1. Ogni soluzione tende a $\mathbf{0}$, quindi $W^s(\mathbf{0}) = \mathbb{R}^2$. Ogni soluzione diversa da $\mathbf{0}$ non è limitata per $t \to -\infty$, quindi $W^u(\mathbf{0}) = \{ \mathbf{0} \}$.
2. Esattamente quelle con $y_0 = -x_0^2/3$, per la formula della soluzione della @sec:lzn-hartman-grobman.
3. La varietà stabile di $\mathbf{f}$ è la varietà instabile di $-\mathbf{f}$. Seguendo il tempo in avanti per $\mathbf{f}$ le soluzioni vicine alla varietà stabile se ne allontanano, quindi un piccolo errore cresce. Seguendo il tempo in avanti per $-\mathbf{f}$ vi si avvicinano, quindi l'errore resta piccolo.
:::

::: answer chk:lzn-nonhyperbolic
1. Sì. $V' = 2x(-y - x^3) + 2y(x - y^3) = -2(x^4 + y^4) \le -(x^2 + y^2)^2$, quindi $V' \le -V^2$ e $V(t) \le V_0 / (1 + V_0 t) \to 0$. La linearizzazione è un centro, il che non permette di decidere.
2. Per $t = 1/(2 \varepsilon r_0^2) = \frac12$.
3. Per esempio $x' = -x^3$, $y' = -y$.
:::

::: answer chk:lzn-bifurcations
1. Per $r < 0$ ci sono i due equilibri $(\pm\sqrt{-r}, 0)$, con matrici jacobiane $\operatorname{diag}(\pm 2\sqrt{-r}, -1)$: $(\sqrt{-r}, 0)$ è un punto di sella e $(-\sqrt{-r}, 0)$ un nodo stabile. Per $r = 0$ ce n'è uno, $\mathbf{0}$, che non è iperbolico. Per $r > 0$ non ce ne sono.
2. Il raggio è $\sqrt{0.25} = 0.5$ e il periodo è $2\pi$, poiché $\theta' = 1$.
3. L'equilibrio resta iperbolico, e per il @thm:lzn-hartman-grobman lì vicino il flusso è coniugato a un fuoco stabile lineare. Un'orbita periodica vicino all'equilibrio verrebbe mandata in un'orbita periodica del fuoco lineare, e non ce n'è nessuna.
:::

## Esercizi

::: solution exr:lzn-jacobians
1. Gli equilibri sono $(0, 0)$ e $(\pm 1, 0)$ e la matrice jacobiana è $\begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & 0 \end{pmatrix}$. In $(0, 0)$ ha autovalori $\pm 1$, un punto di sella. In $(\pm 1, 0)$ è $\begin{pmatrix} 0 & 1 \\ -2 & 0 \end{pmatrix}$, con autovalori $\pm i\sqrt2$, un centro.
2. Se $x = 0$, allora $y = 0$. Se $x \ne 0$, allora $y = 2 - x$ e $y(x - 1) = 0$, da cui $(2, 0)$ e $(1, 1)$. La matrice jacobiana è $\begin{pmatrix} 2 - 2x - y & -x \\ y & x - 1 \end{pmatrix}$. In $(0, 0)$ è $\operatorname{diag}(2, -1)$, un punto di sella. In $(2, 0)$ è $\begin{pmatrix} -2 & -2 \\ 0 & 1 \end{pmatrix}$, con autovalori $-2$ e $1$, un punto di sella. In $(1, 1)$ è $\begin{pmatrix} -1 & -1 \\ 1 & 0 \end{pmatrix}$, con autovalori $(-1 \pm i\sqrt3)/2$, un fuoco stabile.
3. Gli equilibri soddisfano $y = x$ e $x = x^2$, quindi sono $(0, 0)$ e $(1, 1)$. La matrice jacobiana è $\begin{pmatrix} -2x & 1 \\ 1 & -1 \end{pmatrix}$. In $(0, 0)$ si ha $D = -1$ e gli autovalori $(-1 \pm \sqrt5)/2$, un punto di sella. In $(1, 1)$ si ha $T = -3$, $D = 1$ e gli autovalori $(-3 \pm \sqrt5)/2$, un nodo stabile.
:::

::: solution exr:lzn-damped-pendulum
La matrice jacobiana in $(k\pi, 0)$ è $\begin{pmatrix} 0 & 1 \\ -\cos k\pi & -c \end{pmatrix}$. Per $k$ dispari vale $\begin{pmatrix} 0 & 1 \\ 1 & -c \end{pmatrix}$ con $D = -1$, un punto di sella per ogni $c \ge 0$, quindi iperbolico. Per $k$ pari vale $\begin{pmatrix} 0 & 1 \\ -1 & -c \end{pmatrix}$ con $T = -c$, $D = 1$ e $T^2 - 4D = c^2 - 4$. Per $c = 0$ si ha un centro, non iperbolico. Per $0 < c < 2$ si ha un fuoco stabile, per $c = 2$ un nodo stabile degenere con autovalore doppio $-1$, e per $c > 2$ un nodo stabile; questi sono iperbolici.
:::

::: solution exr:lzn-hyperbolic
1. La matrice jacobiana in $\mathbf{0}$ è $\operatorname{diag}(-1, -2)$. È iperbolica e l'origine è coniugata a un nodo stabile; attrae tutte le soluzioni vicine.
2. La matrice è $\begin{pmatrix} 0 & 1 \\ 0 & -1 \end{pmatrix}$, con autovalori $0$ e $-1$. Non è iperbolica.
3. La matrice in $(1, 1)$ è $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, con autovalori $\pm i$. Non è iperbolica.
4. La matrice è $\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$, con $D = -1$, quindi un punto di sella con autovalori $(1 \pm \sqrt5)/2$. È iperbolica: vicino a $\mathbf{0}$ il flusso è coniugato a una sella lineare, e il @thm:lzn-stable-manifold dà una curva stabile e una curva instabile per $\mathbf{0}$.
:::

::: solution exr:lzn-lotka-volterra
1. Gli equilibri sono $(0, 0)$ e $(c/d, a/b)$. La matrice jacobiana è $\begin{pmatrix} a - b y & -b x \\ d y & -c + d x \end{pmatrix}$, che in $(0, 0)$ è $\operatorname{diag}(a, -c)$, un punto di sella, e in $(c/d, a/b)$ è $\begin{pmatrix} 0 & -bc/d \\ ad/b & 0 \end{pmatrix}$.
2. La seconda matrice ha traccia $0$ e determinante $ac > 0$, quindi gli autovalori sono $\pm i\sqrt{ac}$.
3. $H' = \big( d - \frac{c}{x} \big) x (a - by) + \big( b - \frac{a}{y} \big) y (-c + dx) = (dx - c)(a - by) + (by - a)(dx - c) = 0$.
:::

::: solution exr:lzn-competition-rates
1. La matrice jacobiana è $\begin{pmatrix} 1 - 2x - ay & -ax \\ -by & 1 - bx - 2y \end{pmatrix}$. In $(0, 0)$ è l'identità, un nodo instabile. In $(1, 0)$ è $\begin{pmatrix} -1 & -a \\ 0 & 1 - b \end{pmatrix}$, un nodo stabile per $b > 1$ e un punto di sella per $b < 1$. In $(0, 1)$ è $\begin{pmatrix} 1 - a & 0 \\ -b & -1 \end{pmatrix}$, un nodo stabile per $a > 1$ e un punto di sella per $a < 1$.
2. Un equilibrio interno soddisfa $x + ay = 1$, $bx + y = 1$, quindi $x^* = (1 - a)/(1 - ab)$ e $y^* = (1 - b)/(1 - ab)$. Entrambi sono positivi esattamente quando $1 - a$ e $1 - b$ hanno il segno di $1 - ab$.
3. Con $1 - x^* - a y^* = 0$ e $1 - b x^* - y^* = 0$ la matrice è $\begin{pmatrix} -x^* & -a x^* \\ -b y^* & -y^* \end{pmatrix}$, con traccia $-(x^* + y^*)$ e determinante $x^* y^* (1 - ab)$.
4. Per $a = b = \frac12$, $(x^*, y^*) = (\frac23, \frac23)$ con $T = -\frac43$ e $D = \frac13$, e $T^2 - 4D = \frac49 > 0$: un nodo stabile, quindi le due specie possono coesistere. Per $a = b = 2$, $(x^*, y^*) = (\frac13, \frac13)$ con $D = -\frac13$: un punto di sella. Allora $(1, 0)$ e $(0, 1)$ sono nodi stabili e una specie scompare, come nella @fig:lzn-competition.
:::

::: solution exr:lzn-sir-threshold
1. Come nell'@ex:lzn-sir, $I + S - \rho \ln S = C$ con $C = I_0 + S_0 - \rho \ln S_0$. Poiché $S$ decresce e $I' = \beta I (S - \rho)$, $I$ è massimo dove $S = \rho$, quindi $I_{\max} = C - \rho + \rho \ln \rho$.
2. $S$ decresce ed è positiva, quindi ha un limite $S_\infty \ge 0$. $R = 1 - S - I$ cresce ed è limitata, quindi anche $I$ ha un limite e $R' = \gamma I$ è integrabile, dunque $I(t) \to 0$. Se $S_\infty$ fosse $0$, allora $-\rho \ln S \to \infty$ contraddirebbe $I + S - \rho \ln S = C$ con $I \ge 0$. Quindi $S_\infty > 0$ e il primo integrale dà $S_\infty - \rho \ln S_\infty = C$.
3. Qui $\rho = 0.4$ e $C = 1 - 0.4 \ln 0.99 = 1.00402$. Allora $I_{\max} = C - 0.4 + 0.4 \ln 0.4 = 0.2375$. Il metodo di Newton su $s - 0.4 \ln s - C$ partendo da $s = 0.05$ dà $S_\infty = 0.1059$.
:::

::: solution exr:lzn-stable-manifold
1. $x = x_0 e^t$, e $y' = -y + x_0^2 e^{2t}$ dà $y = \big( y_0 - \frac{x_0^2}{3} \big) e^{-t} + \frac{x_0^2}{3} e^{2t}$.
2. La soluzione tende a $\mathbf{0}$ per $t \to \infty$ esattamente quando $x_0 = 0$: l'insieme stabile è l'asse $y$. Tende a $\mathbf{0}$ per $t \to -\infty$ esattamente quando $y_0 = x_0^2/3$: l'insieme instabile è la parabola $y = x^2/3$. Le rette degli autovettori di $\operatorname{diag}(1, -1)$ sono gli assi. L'asse $y$ è proprio $E^s$, e la parabola è tangente in $\mathbf{0}$ all'asse $x$, cioè a $E^u$.
3. Con $v = y + c x^2$, $v' = -y + x^2 + 2c x^2$, che è $-v = -y - c x^2$ per $c = -\frac13$. Quindi $\mathbf{h}(x, y) = (x, y - x^2/3)$.
:::

::: solution exr:lzn-hopf-polar
1. $w = r^{-2}$ soddisfa $w' = -2 r^{-3} r' = -2\mu w + 2$, quindi $w = \frac1\mu + \big( r_0^{-2} - \frac1\mu \big) e^{-2\mu t}$ e
$$ r(t)^2 = \frac{\mu}{1 + (\mu / r_0^2 - 1) e^{-2\mu t}} \to \mu . $$
2. La circonferenza $r = \sqrt{-\mu}$ è un'orbita periodica. Con $r' = r(\mu + r^2)$, $r$ decresce per $r < \sqrt{-\mu}$ e cresce per $r > \sqrt{-\mu}$. All'interno, $r \to 0$ per il @thm:foe-phase-line. All'esterno, $w = r^{-2}$ soddisfa $w' = -2\mu w - 2$, che raggiunge $0$ in tempo finito, quindi $r$ esplode.
3. Per $\mu > 0$, $r' > 0$ per ogni $r > 0$, e ogni soluzione diversa da $\mathbf{0}$ esplode in tempo finito. Non esiste un'orbita periodica vicino a $\mathbf{0}$, e le soluzioni vicine si allontanano.
:::

::: solution exr:lzn-saddle-node
1. $y = y_0 e^{-t}$, e $x = x_0 / (1 + x_0 t)$.
2. Per $x_0 \ge 0$ la soluzione esiste per ogni $t \ge 0$ e tende a $\mathbf{0}$. Per $x_0 < 0$ va a $-\infty$ in $t = 1/|x_0|$. Quindi l'insieme stabile è il semipiano chiuso $x \ge 0$, e i punti $(x_0, 0)$ con $x_0 < 0$ piccolo hanno soluzioni non limitate.
3. Tutte le orbite si avvicinano all'asse $x$. A destra si muovono verso $\mathbf{0}$, a sinistra se ne allontanano. Per $r > 0$ il nodo $(\sqrt r, 0)$ attrae da destra e il punto di sella $(-\sqrt r, 0)$ separa; per $r < 0$ ogni soluzione si muove verso sinistra.
:::

::: solution exr:lzn-flow-derivative
Da $\varphi_t(x_0, y_0) = \big( x_0 e^{-t}, (y_0 + \frac{x_0^2}{3}) e^t - \frac{x_0^2}{3} e^{-2t} \big)$,
$$ D\varphi_t(x_0, y_0) = \begin{pmatrix} e^{-t} & 0 \\ \frac{2x_0}{3} (e^t - e^{-2t}) & e^t \end{pmatrix} . $$
Per $x_0 = 0$ si ottiene $\operatorname{diag}(e^{-t}, e^t) = e^{tA}$. In $(1, 0)$ la soluzione ha $x(t) = e^{-t}$ e $D\mathbf{f}(\varphi_t(1, 0)) = \begin{pmatrix} -1 & 0 \\ 2e^{-t} & 1 \end{pmatrix}$. Gli elementi diagonali di $X$ soddisfano $X_{11}' = -X_{11}$ e $X_{22}' = X_{22}$. L'elemento $c(t) = \frac23 (e^t - e^{-2t})$ deve soddisfare $c' = 2e^{-t} X_{11} + c = 2e^{-2t} + c$: infatti $c' = \frac23 e^t + \frac43 e^{-2t} = 2e^{-2t} + c$ e $c(0) = 0$.
:::

::: solution exr:lzn-compute
1. La matrice jacobiana è $\begin{pmatrix} 0 & 1 \\ 1 & -0.1 \end{pmatrix}$, con autovalori $\lambda_{u,s} = (-0.1 \pm \sqrt{4.01})/2$, cioè $\lambda_u = 0.951249$ e $\lambda_s = -1.051249$. Gli autovettori $(1, \lambda)$ normalizzati sono $\mathbf{v}_u = (0.72455, 0.68923)$ e $\mathbf{v}_s = (0.68923, -0.72455)$.
2. Con $\varepsilon = 10^{-6}$ e $h = 0.001$ il ramo raggiunge il suo primo massimo in $x = 1.3688$, dove $H = -0.0592$, poi torna indietro fino a un minimo in $x = 0.4730$ ed entra a spirale nel pozzo $(1, 0)$. Il valore di $H$ decresce lungo il ramo, poiché $H' = -0.1 y^2$.
3. Il ramo attraversa $y = 0$ in $x = -1.4631$, poi in $x = 1.5784$, poi in $x = -1.7007$. In tempo inverso va a spirale verso l'esterno attorno a entrambi i pozzi.
4. Per $\delta = 0$ il ramo calcolato ritorna alla sella, e il suo massimo $x$ coincide con $\sqrt2 = 1.41421$. I test del pacchetto lo verificano entro $10^{-4}$, e $H = 0$ lungo il ramo entro $10^{-9}$.
:::

::: solution exr:lzn-lean
Il primo teorema costruisce la derivata pezzo per pezzo: `hasFDerivAt_snd` per la prima componente, e la regola della catena `HasDerivAt.comp_hasFDerivAt` con `Real.hasDerivAt_sin` e `hasFDerivAt_fst` per la seconda, dove $\cos 0 = 1$ elimina il fattore. `HasFDerivAt.prodMk` mette insieme le due componenti. Il secondo teorema valuta `fderiv` con `HasFDerivAt.fderiv` e `simp`. Il file è stato verificato con Mathlib.

```lean
open ContinuousLinearMap

/-- The pendulum field (x1, x2) ↦ (x2, -sin x1) has at the origin the derivative
(y1, y2) ↦ (y2, -y1), the linear field with matrix [[0, 1], [-1, 0]]. -/
theorem pendulum_hasFDerivAt :
    HasFDerivAt (fun p : ℝ × ℝ => (p.2, -Real.sin p.1))
      ((snd ℝ ℝ ℝ).prod (-(fst ℝ ℝ ℝ))) ((0 : ℝ), (0 : ℝ)) := by
  have h1 : HasFDerivAt (fun p : ℝ × ℝ => Real.sin p.1)
      (Real.cos ((0 : ℝ), (0 : ℝ)).1 • fst ℝ ℝ ℝ) ((0 : ℝ), (0 : ℝ)) :=
    (Real.hasDerivAt_sin _).comp_hasFDerivAt _ hasFDerivAt_fst
  simp only [Real.cos_zero, one_smul] at h1
  exact HasFDerivAt.prodMk hasFDerivAt_snd h1.neg

theorem pendulum_jacobian (y : ℝ × ℝ) :
    fderiv ℝ (fun p : ℝ × ℝ => (p.2, -Real.sin p.1)) ((0 : ℝ), (0 : ℝ)) y = (y.2, -y.1) := by
  rw [pendulum_hasFDerivAt.fderiv]
  simp
```
:::

::: solution exr:lzn-quadratic-form
1. Per il @lem:lzn-adapted con $\varepsilon = -\alpha/2$ e l'equivalenza delle norme, $|e^{tA}| \le C e^{\alpha t / 2}$, e lo stesso vale per $e^{tA^\mathsf{T}} = (e^{tA})^\mathsf{T}$. Quindi la funzione integranda è limitata da $C^2 e^{\alpha t}$ e l'integrale converge. $P$ è simmetrica e $\mathbf{y}^\mathsf{T} P \mathbf{y} = \int_0^\infty |e^{tA}\mathbf{y}|^2 \, dt > 0$ per $\mathbf{y} \ne \mathbf{0}$. Infine
$$ A^\mathsf{T} P + P A = \int_0^\infty \frac{d}{dt} \big( e^{tA^\mathsf{T}} e^{tA} \big) dt = \Big[ e^{tA^\mathsf{T}} e^{tA} \Big]_0^\infty = -I . $$
2. $\frac{d}{dt} V = \mathbf{y}^\mathsf{T}(A^\mathsf{T} P + PA)\mathbf{y} + 2 \mathbf{y}^\mathsf{T} P \mathbf{r}(\mathbf{y}) \le -|\mathbf{y}|^2 + 2 \lVert P \rVert \, |\mathbf{y}| \, |\mathbf{r}(\mathbf{y})|$, che è al massimo $-\frac12 |\mathbf{y}|^2$ dove $|\mathbf{r}(\mathbf{y})| \le |\mathbf{y}| / (4 \lVert P \rVert)$. Con $p_1 |\mathbf{y}|^2 \le V \le p_2 |\mathbf{y}|^2$, dove $p_1, p_2 > 0$ sono gli autovalori estremi di $P$, si ottiene $V' \le -V/(2p_2)$, quindi $V(t) \le e^{-t/(2p_2)} V(0)$ finché la soluzione resta nella regione. Il ragionamento sulla prima uscita del @thm:lzn-attracting si applica a un insieme di livello di $V$ interno alla regione e dà il teorema con $\mu = 1/(4 p_2)$ e $C = \sqrt{p_2/p_1}$.
3. Con $P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$, $A^\mathsf{T} P + PA = \begin{pmatrix} -2a & 4a - 2b \\ 4a - 2b & 8b - 2c \end{pmatrix} = -I$ dà $a = \frac12$, $b = 1$, $c = \frac92$. Il suo determinante è $\frac54 > 0$.
:::

::: solution exr:lzn-unstable-not-stable
Sia $E_+$ la somma degli autospazi generalizzati degli autovalori con parte reale positiva e $E_-$ quella degli altri, sottospazi reali invarianti per $A$ con $\mathbb{R}^n = E_+ \oplus E_-$ (@thm:jor-decomposition). Sia $\beta > 0$ la minima parte reale positiva. Per il @lem:lzn-adapted, applicato a $-A$ su $E_+$ e ad $A$ su $E_-$, esistono prodotti interni con $(A\mathbf{u}, \mathbf{u})_* \ge \frac34 \beta |\mathbf{u}|_*^2$ su $E_+$ e $(A\mathbf{v}, \mathbf{v})_* \le \frac14 \beta |\mathbf{v}|_*^2$ su $E_-$. Usiamo $|\mathbf{u} + \mathbf{v}|_*^2 = |\mathbf{u}|_*^2 + |\mathbf{v}|_*^2$ su $\mathbb{R}^n$. Scriviamo $\mathbf{y} = \mathbf{x} - \mathbf{p} = \mathbf{u} + \mathbf{v}$ e scegliamo $\delta$ tale che le componenti di $\mathbf{r}(\mathbf{y})$ abbiano $|\cdot|_* \le \frac{\beta}{8} |\mathbf{y}|_*$ per $|\mathbf{y}|_* \le \delta$. Per $V = |\mathbf{u}|_*^2 - |\mathbf{v}|_*^2$,
$$ V' \ge \tfrac32 \beta |\mathbf{u}|_*^2 - \tfrac12 \beta |\mathbf{v}|_*^2 - \tfrac{\beta}{2} |\mathbf{y}|_*^2 = \beta |\mathbf{u}|_*^2 - \beta |\mathbf{v}|_*^2 = \beta V $$
finché $|\mathbf{y}|_* \le \delta$. Prendiamo una condizione iniziale $\mathbf{y}_0 \in E_+$, arbitrariamente piccola. Allora $V > 0$ all'inizio, e $V(t) \ge e^{\beta t} V(0)$ finché $|\mathbf{y}|_* \le \delta$. Poiché lì $V \le |\mathbf{y}|_*^2 \le \delta^2$, la soluzione deve lasciare l'insieme $|\mathbf{y}|_* \le \delta$.
:::

::: solution exr:lzn-sinks-conjugate
1. $B = -I + 4J$ con $J = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, e $-I$ commuta con $J$. Quindi $e^{tB} = e^{-t} e^{4tJ} = e^{-t} R(4t)$.
2. $|\mathbf{h}(\mathbf{y})| = |\mathbf{y}|$, quindi $\mathbf{h}$ è continua in $\mathbf{0}$, ed è continua altrove. La sua inversa è $\mathbf{z} \mapsto R(4 \ln |\mathbf{z}|)\mathbf{z}$, anch'essa continua. Inoltre $\mathbf{h}(e^{-t}\mathbf{y}) = R(-4\ln|\mathbf{y}| + 4t) e^{-t} \mathbf{y} = e^{-t} R(4t) \mathbf{h}(\mathbf{y})$.
3. Se $\mathbf{h}$ fosse derivabile in $\mathbf{0}$, allora $\mathbf{h}(s\mathbf{e}_1)/s$ convergerebbe per $s \to 0^+$. Ma $\mathbf{h}(s\mathbf{e}_1)/s = R(-4 \ln s)\mathbf{e}_1$ fa infiniti giri sulla circonferenza goniometrica.
:::

::: solution exr:lzn-unstable-manifold
1. $y = y_0 e^t$ e $x = \big( x_0 - \frac{y_0^2}{3} \big) e^{-t} + \frac{y_0^2}{3} e^{2t}$. Per $t \to -\infty$ la soluzione tende a $\mathbf{0}$ esattamente quando $x_0 = y_0^2/3$: l'insieme instabile è $x = y^2/3$. Per $t \to \infty$ tende a $\mathbf{0}$ esattamente quando $y_0 = 0$: l'insieme stabile è l'asse $x$.
2. Invertendo il tempo si ottiene $x' = x - y^2$, $y' = -y$, e con i nuovi nomi $X = y$, $Y = x$ si ha $X' = -X$, $Y' = Y - X^2$. Questa è l'@eq:lzn-planar-saddle con $\lambda = \mu = 1$, $g = 0$ e $h = -X^2$. La funzione $h$ non è globalmente lipschitziana, quindi la proposizione richiede il taglio $h \circ \boldsymbol{\pi}$ su un quadrato $|\mathbf{z}| \le r$ con $4r \le \frac14$, dove la costante di Lipschitz di $h$ è $2r$. La formula per $\psi$ dà $\psi(\xi) = \int_0^\infty e^{-s} \xi^2 e^{-2s} \, ds = \xi^2/3$.
3. $\mathbf{h}(x, y) = (x - y^2/3, y)$: con $u = x - y^2/3$, $u' = -x + y^2 - \frac23 y^2 = -u$.
:::

::: solution exr:lzn-hartman-paper
1. Il lemma richiede che $A$ sia invertibile senza autovalori di modulo $1$, e che $\mathbf{F}$ sia limitata, continua e lipschitziana con una costante piccola. Se $\lambda$ è un autovalore di $A$, allora $e^\lambda$ è un autovalore di $e^A$ (@thm:jor-decomposition porta $A$ in blocchi triangolari), con $|e^\lambda| = e^{\operatorname{Re} \lambda} \ne 1$ quando $\operatorname{Re}\lambda \ne 0$.
2. Sostituiamo $\mathbf{r}$ con $\mathbf{r} \circ \boldsymbol{\pi}$ , dove $\boldsymbol{\pi}$ è la proiezione radiale su una palla piccola. Il nuovo campo è globalmente lipschitziano con una costante vicina a quella di $A$, e la sua applicazione al tempo $1$ è $e^A \mathbf{x} + \mathbf{F}(\mathbf{x})$, dove $\mathbf{F}(\mathbf{x}) = \int_0^1 e^{(1 - s)A} \mathbf{r}(\boldsymbol{\pi}(\varphi_s(\mathbf{x}))) \, ds$ per la variazione delle costanti. $\mathbf{F}$ è limitata, e la sua costante di Lipschitz è piccola quando la palla è piccola, per il @thm:cmap-dependence.
3. $\mathbf{H}(\varphi_t(\mathbf{x})) = \int_0^1 e^{-sA} \mathbf{h}(\varphi_{s + t}(\mathbf{x})) \, ds = e^{tA} \int_t^{t + 1} \mathbf{g}(u) \, du$ con $\mathbf{g}(u) = e^{-uA} \mathbf{h}(\varphi_u(\mathbf{x}))$. Poiché $\mathbf{h}(\varphi_{u + 1}(\mathbf{x})) = e^A \mathbf{h}(\varphi_u(\mathbf{x}))$, $\mathbf{g}$ ha periodo $1$, e l'integrale su $[t, t + 1]$ è uguale all'integrale su $[0, 1]$, che è $\mathbf{H}(\mathbf{x})$. Se $\mathbf{h} = I + \mathbf{u}$ con $\mathbf{u}$ limitata, allora $\mathbf{H} = I + \mathbf{U}$ con $\mathbf{U}(\mathbf{x}) = \int_0^1 e^{-sA} \big( \varphi_s(\mathbf{x}) - e^{sA}\mathbf{x} + \mathbf{u}(\varphi_s(\mathbf{x})) \big) ds$, che è limitato poiché $\varphi_s(\mathbf{x}) - e^{sA}\mathbf{x}$ è limitato per $0 \le s \le 1$ per la variazione delle costanti. $\mathbf{H}$ coniuga anche le applicazioni al tempo $1$, quindi $\mathbf{H} = \mathbf{h}$ per unicità.
4. No. Una coniugazione $\mathbf{h}$ derivabile in $\mathbf{0}$ con derivata invertibile $M$ darebbe $M e^{-t} = e^{tB} M$ derivando $\mathbf{h}(e^{-t}\mathbf{y}) = e^{tB}\mathbf{h}(\mathbf{y})$ in $\mathbf{y} = \mathbf{0}$. Allora $e^{tB} = e^{-t} I$, il che è falso. Quindi gli autovalori della linearizzazione sono invarianti della coniugazione liscia, e solo la coniugazione topologica può identificare un nodo con un fuoco.
:::

::: solution exr:lzn-kermack-paper
1. Con tassi costanti le loro equazioni sono $\frac{dx}{dt} = -\kappa x y$, $\frac{dy}{dt} = \kappa x y - l y$ e $\frac{dz}{dt} = l y$. È l'@eq:lzn-sir con numeri al posto di frazioni, con $\beta = \kappa$ volte la popolazione e $\gamma = l$. La densità di soglia è $l / \kappa$, che corrisponde a $\rho = \gamma/\beta$.
2. Per $I_0 \to 0$ l'equazione è $S_\infty - \rho \ln S_\infty = S_0 - \rho \ln S_0$. Scriviamo $S = \rho(1 + u)$. Allora $S - \rho \ln S = \rho \big( 1 + u - \ln(1 + u) \big) - \rho \ln \rho = \rho \big( 1 + \frac{u^2}{2} - \frac{u^3}{3} + \dots \big) - \rho\ln\rho$. Al secondo ordine questa è pari in $u$, quindi $u_\infty \approx -u_0$, cioè $S_\infty \approx \rho - n$ per $S_0 = \rho + n$ con $n$ piccolo.
3. $\int_0^\infty 890 \operatorname{sech}^2(0.2 t - 3.4) \, dt = \frac{890}{0.2} \big[ \tanh(0.2t - 3.4) \big]_0^\infty = 4450 (1 + \tanh 3.4) \approx 8890$.
:::
