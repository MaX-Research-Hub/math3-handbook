---
title: Soluzioni
source: content/N7-functional-analysis/04-hahn-banach/solutions.md
source_hash: "7c166fa5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hahn-examples
1. $\lVert (t, t) \rVert_\infty = |t|$, quindi $\lVert f \rVert = 1$. Un'estensione è $F(x, y) = a x + b y$ con $a + b = 1$, e la sua norma è $|a| + |b|$. Questa vale $1$ esattamente quando $a, b \ge 0$. Quindi le estensioni sono $F = (a, 1 - a)$ con $0 \le a \le 1$, un segmento intero.
2. $\lVert (t, t) \rVert_1 = 2 |t|$, quindi $\lVert f \rVert = \frac12$. Un'estensione $F = (a, b)$ con $a + b = 1$ ha norma $\max(|a|, |b|) \ge \frac12 (a + b) = \frac12$, con uguaglianza solo per $a = b = \frac12$. Quindi l'estensione è unica.
3. Sia $L = \lim x$. Se $L \ge 0$, allora $|x_k - y_k| = |x_k + 1| \to L + 1 \ge 1$ lungo gli indici $k$ pari. Se $L < 0$, allora $|x_k - y_k| = |x_k - 1| \to 1 - L > 1$ lungo gli indici $k$ dispari. In entrambi i casi $\lVert x - y \rVert_\infty \ge 1$.
:::

::: answer chk:hahn-analytic
1. $|x| + 2|y|$ è una norma, quindi è sublineare. $\max(x, 0)$ è sublineare, come massimo di due applicazioni lineari. $x^2 + y^2$ non lo è, poiché raddoppiare $(x, y)$ lo moltiplica per $4$. $|x - y| - x$ è sublineare, come somma di una seminorma e di un'applicazione lineare.
2. $p(t, 0) = \max(t, 0)$. La disuguaglianza $\varphi t \le \max(t, 0)$ per $t > 0$ dà $\varphi \le 1$, e per $t < 0$ dà $\varphi \ge 0$. Quindi $0 \le \varphi \le 1$. Per $\varphi = \frac12$, $b = \inf_t (\max(t, 1) - \frac{t}{2}) = \frac12$, in $t = 1$, e $a = \sup_t (\frac{t}{2} - \max(t, -1)) = \frac12$, in $t = -1$. Quindi $c = \frac12$ è l'unico valore possibile, e $F(x, y) = \frac12 (x + y)$.
3. Per dimostrare che l'unione $N_1$ è un sottospazio e che $g_1$ è ben definita. Due coppie di una catena sono confrontabili, quindi due vettori di $N_1$ appartengono a un sottospazio della catena, e due coppie danno lo stesso valore in un punto comune.
:::

::: answer chk:hahn-normed
1. La norma duale è $\lVert \cdot \rVert_1$. Per $x_0 = (1, 1)$ servono $|a| + |b| = 1$ e $a + b = 1$, quindi i funzionali normanti sono $(a, 1 - a)$ con $0 \le a \le 1$. Per $x_0 = (1, 0)$ serve $a = 1$, quindi $b = 0$, e $(1, 0)$ è l'unico.
2. Esattamente per gli $a$ con un numero finito di termini $a_k \ne 0$. Per questi $a$, i segni degli $a_k$ formano un $x \in c_0$ con $\varphi_a(x) = \lVert a \rVert_1$. Se gli $a_k \ne 0$ sono infiniti, il valore $\pm \lVert a \rVert_1$ richiede $x_k = \pm \operatorname{sgn} a_k$ per tutti quei $k$, con lo stesso segno, e questo $x$ non appartiene a $c_0$.
3. $M \subseteq \overline{M}$ dà $(\overline{M})^0 \subseteq M^0$. Un funzionale limitato $f$ che è $0$ su $M$ è $0$ anche su $\overline{M}$, per continuità. Quindi $M^0 \subseteq (\overline{M})^0$.
:::

::: answer chk:hahn-bidual
1. $J$ è l'identità. Il funzionale $J x$ manda $a \in X^*$ in $\langle a, x \rangle$, quindi è dato dal vettore $x$ nell'accoppiamento, e la sua norma è $\lVert x \rVert_1$.
2. $\Phi(\varphi_a) = \sum_k a_k k/(k + 1)$. Se $\Phi = J x$ con $x \in c_0$, allora $x_k = \Phi(\varphi_{e_k}) = k/(k + 1)$. Questa successione tende a $1$, quindi non appartiene a $c_0$.
3. Il duale $X^*$ è completo, quindi $X^{**}$ è uno spazio di Banach (@prop:bop-dual-complete). Per la @prop:hahn-bidual-isometry, $J$ è un'isometria da $X$ su $J(X)$. Se $X$ è completo, allora $J(X)$ è completo, quindi è chiuso in $X^{**}$. Se $J(X)$ è chiuso, allora è completo come sottoinsieme chiuso di uno spazio di Banach. Una successione di Cauchy $(x_n)$ in $X$ dà la successione di Cauchy $(J x_n)$, che converge a un $J x$. Allora $\lVert x_n - x \rVert = \lVert J x_n - J x \rVert \to 0$, quindi $X$ è completo.
:::

::: answer chk:hahn-minkowski
1. Per il disco, $x \in t C$ esattamente quando $\lVert x \rVert_2 \le 2 t$, quindi $p_C(x) = \lVert x \rVert_2/2$. Per il semipiano, $(x, y) \in t C$ esattamente quando $x < t$, quindi $p_C(x, y) = \max(x, 0)$. Questa $p_C$ vale $0$ sul semipiano $x \le 0$.
2. $p_C(-2, 3) = \max(2, -3, 1) = 2$. La semiretta lascia $C$ in $(-2, 3)/2 = (-1, \frac32)$, sul lato $x = -1$.
3. Contiene il disco di raggio $\frac12$ centrato in $0$, quindi è assorbente. Non è bilanciato: $(1.2, 0)$ gli appartiene, ma $(-1.2, 0)$ no.
:::

::: answer chk:hahn-separation
1. Sul disco unitario aperto, $2 x + y < \sqrt5$, e $\sqrt5$ è l'estremo superiore. In $(2, 1)$ il valore è $5$. Quindi la retta separa per $\sqrt5 \le c \le 5$.
2. Gli insiemi chiusi e convessi non vuoti di $\mathbb{R}$ sono intervalli chiusi. Se $A$ e $B$ sono disgiunti, uno sta a sinistra dell'altro, diciamo $A \subseteq (-\infty, \alpha]$ e $B \subseteq [\beta, \infty)$ con $\alpha = \sup A$ e $\beta = \inf B$. Allora $\alpha \in A$ e $\beta \in B$, quindi $\alpha < \beta$, e $c = \frac12 (\alpha + \beta)$ separa strettamente. In $\mathbb{R}^2$ i due insiemi nel riquadro destro della @fig:hahn-strict non possono essere separati strettamente: l'insieme dove $x y \ge 1$ e $x > 0$, e il semipiano $y \le 0$.
3. Per trovare un minimo $2 \delta > 0$ della distanza da $A$ su $B$. Senza compattezza l'estremo inferiore può essere $0$, come nel riquadro destro della @fig:hahn-strict.
:::

::: answer chk:hahn-banach-limit
1. Supponi che una finestra di $n$ termini contenga le potenze $2^i < 2^{i+1} < \dots < 2^{i+m-1}$. Allora $2^i (2^{m-1} - 1) \le n - 1$, quindi $2^{m-1} \le n$ e $m \le 1 + \log_2 n$. Come nell'@ex:hahn-squares, $0 \le L(x) \le (1 + \log_2 n)/n$ per ogni $n$, quindi $L(x) = 0$.
2. No. Sia $x$ la successione dell'@ex:hahn-squares e $y = -x$. Allora $\limsup x_k = 1$ e $\limsup y_k = 0$, poiché $y \le 0$ e $y_k = 0$ per ogni $k$ che non è un quadrato. Ma $x + y = 0$, quindi $\limsup (x_k + y_k) = 0 \ne 1$.
3. $x - y$ ha solo un numero finito di termini $\ne 0$, quindi appartiene a $c_0$, e $L(x - y) = 0$ per il @thm:hahn-banach-limit-exists.
:::

::: answer chk:hahn-link-c4
1. Il cono $K = \{ A x : x \ge 0 \}$ è chiuso e convesso, e $b \notin K$. Il @cor:hahn-closed-convex dà un $y$ tale che $\sup_{z \in K} \langle y, z \rangle < \langle y, b \rangle$. Poiché $K$ è un cono che contiene $0$, l'estremo superiore è $0$. Quindi $\langle A^T y, x \rangle \le 0$ per ogni $x \ge 0$, cioè $A^T y \le 0$, e $\langle y, b \rangle > 0$. Il vettore $-y$ risolve l'altro sistema del lemma di Farkas.
2. L'immagine di $T$ contiene ogni successione con solo un numero finito di termini $\ne 0$, quindi è densa in $\ell^2$. Ma non contiene $b = (1/k)_k$, poiché $T x = b$ impone $x = \mathbf{1}$. Quindi l'immagine non è chiusa.
3. In $\mathbb{R}^n$ no. Un insieme convesso non vuoto ha punti interni rispetto al suo inviluppo affine, e C4 separa due insiemi convessi non vuoti e disgiunti (@prop:cvxs-disjoint-separation). In dimensione infinita la condizione è necessaria, come mostra l'@ex:hahn-dense-subspace.
:::

## Esercizi

::: solution exr:hahn-extensions-r3
Per $\lVert \cdot \rVert_1$, $\lVert (t, t, 0) \rVert_1 = 2 |t|$, quindi $\lVert f \rVert = \frac12$. Un'estensione $F = (\alpha, \beta, \gamma)$ soddisfa $\alpha + \beta = 1$ e la norma $\max(|\alpha|, |\beta|, |\gamma|) \ge \frac12 (\alpha + \beta) = \frac12$. L'uguaglianza vale esattamente quando $\alpha = \beta = \frac12$ e $|\gamma| \le \frac12$. Con $p = \frac12 \lVert \cdot \rVert_1$ e $x_0 = (0, 0, 1)$, la @prop:hahn-one-step dà $b = \inf_t (|t| + \frac12 - t) = \frac12$ e $a = \sup_t (t - |t| - \frac12) = -\frac12$. Quindi l'intervallo $[-\frac12, \frac12]$ è l'insieme dei valori ammissibili $c = F(x_0) = \gamma$.

Per $\lVert \cdot \rVert_2$, $\lVert f \rVert = 1/\sqrt2$. Un'estensione $F = (\alpha, \beta, \gamma)$ soddisfa $\alpha + \beta = 1$ e $\alpha^2 + \beta^2 + \gamma^2 \ge \frac12 (\alpha + \beta)^2 = \frac12$, con uguaglianza solo per $\alpha = \beta = \frac12$ e $\gamma = 0$. Quindi l'estensione $(\frac12, \frac12, 0)$ è unica.
:::

::: solution exr:hahn-gauge-square
Il quadrato è la palla unitaria chiusa di $\lVert \cdot \rVert_\infty$, quindi il suo funzionale di Minkowski è $\lVert \cdot \rVert_\infty$ per la parte 5 della @prop:hahn-gauge. Per la scatola, $t C$ è dato da $-t \le x \le 2 t$ e $-3 t \le y \le t$. Dunque $p_C(x, y) = \max(-x, x/2, -y/3, y)$. I valori sono $p_C(4, 0) = 2$, $p_C(-1, -1) = 1$ e $p_C(1, 2) = 2$. Non è una seminorma, poiché $p_C(-4, 0) = 4 \ne p_C(4, 0)$.
:::

::: solution exr:hahn-banach-limit-alternating
$x + S^* x = \mathbf{1}$, quindi $L(x) + L(S^* x) = 1$, e $L(S^* x) = L(x)$ dà $L(x) = \frac12$. Per $y$, $S^* y = -y$, quindi $L(y) = L(S^* y) = -L(y)$, e $L(y) = 0$.
:::

::: solution exr:hahn-sublinear-check
1. Sublineare: $\sup_k (x_k + y_k) \le \sup_k x_k + \sup_k y_k$, e $\sup_k t x_k = t \sup_k x_k$ per $t \ge 0$.
2. Non sublineare. Per $x = (0, 1, 1, 1, \ldots)$ e $y = (1, 0, 1, 1, \ldots)$, $p(x) = p(y) = 0$ ma $p(x + y) = 1$.
3. Sublineare, essendo la somma della seminorma $\limsup_k |x_k|$ e dell'applicazione lineare $x_1$.
4. Non sublineare. Ogni $p$ sublineare soddisfa $p(x) + p(-x) \ge p(0) = 0$, ma qui $p(e_2) + p(-e_2) = -2$.
5. Sublineare, poiché è una seminorma. È finita, poiché è al più $\lVert x \rVert_\infty$.
:::

::: solution exr:hahn-complex-real
1. $(2 + i)(x + i y) = (2x - y) + i (x + 2y)$, quindi $u(x, y) = 2x - y$. Poiché $i z = -y + i x$, si ha $u(i z) = -2y - x$ e $u(z) - i u(i z) = (2x - y) + i (x + 2y) = f(z)$.
2. $|u(x)| \le |f(x)|$ dà $\lVert u \rVert \le \lVert f \rVert$. Scrivi $f(x) = |f(x)| e^{i \theta}$. Come nella dimostrazione del @thm:hahn-complex, $|f(x)| = f(e^{-i \theta} x) = u(e^{-i \theta} x) \le \lVert u \rVert \lVert x \rVert$. Quindi $\lVert f \rVert \le \lVert u \rVert$. Nella parte 1, $\lVert f \rVert = |2 + i| = \sqrt5$, e $u$ su $\mathbb{R}^2$ con la norma euclidea ha norma $\lVert (2, -1) \rVert_2 = \sqrt5$.
3. Sia $X$ uno spazio normato complesso. Se $M$ è un sottospazio e $f \in M^*$, applica il @thm:hahn-complex con la seminorma $p(x) = \lVert f \rVert \lVert x \rVert$. Dà $F$ con $|F| \le p$, quindi $\lVert F \rVert = \lVert f \rVert$. Per $x_0 \ne 0$, poni $g(\lambda x_0) = \lambda \lVert x_0 \rVert$ su $\mathbb{C} x_0$. Allora $|g(\lambda x_0)| = \lVert \lambda x_0 \rVert$, quindi $\lVert g \rVert = 1$, e la sua estensione $f$ soddisfa $\lVert f \rVert = 1$ e $f(x_0) = \lVert x_0 \rVert$.
:::

::: solution exr:hahn-dual-separable-apps
1. Se $(\ell^\infty)^*$ fosse separabile, allora $\ell^\infty$ sarebbe separabile per la @prop:hahn-dual-separable. Questo contraddice la @prop:bsp-ellinfty-nonseparable.
2. $|u(s) - u(t)| \le 2 \lVert u \rVert_\infty$, quindi $\lVert \delta_s - \delta_t \rVert \le 2$. Una funzione continua $u$ con $\lVert u \rVert_\infty = 1$, $u(s) = 1$ e $u(t) = -1$ dà l'uguaglianza. Le palle aperte di raggio $1$ centrate nei $\delta_t$ sono disgiunte, e sono un'infinità non numerabile. Un sottoinsieme denso di $C[0, 1]^*$ incontra ogni palla, quindi non è numerabile. Ma $C[0, 1]$ è separabile, per i polinomi a coefficienti razionali. Anche qui, quindi, il viceversa della @prop:hahn-dual-separable non vale.
3. $(\ell^1)^* = \ell^\infty$ isometricamente, quindi $(\ell^1)^{**}$ è isometrico a $(\ell^\infty)^*$, che non è separabile per il punto 1. L'immagine $J(\ell^1)$ è isometrica a $\ell^1$, quindi è separabile. Dunque $J(\ell^1) \ne (\ell^1)^{**}$.
:::

::: solution exr:hahn-distance-plane
1. Sia $M = \ker f$ e scegli $x_1$ con $f(x_1) = 1$. Per $g \in M^0$ e $x \in X$, $x - f(x) x_1 \in M$, quindi $g(x) = g(x_1) f(x)$. Dunque $M^0 = \{ \lambda f \}$ e $\lVert \lambda f \rVert \le 1$ significa $|\lambda| \le 1/\lVert f \rVert$. Per la @prop:hahn-distance, $\operatorname{dist}(x_0, M) = \max \lambda f(x_0) = |f(x_0)|/\lVert f \rVert$.
2. $f(x_0) = 5$. Per $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ e $\lVert \cdot \rVert_\infty$, le norme duali di $f = (1, 2)$ sono $\lVert (1, 2) \rVert_\infty = 2$, $\lVert (1, 2) \rVert_2 = \sqrt5$ e $\lVert (1, 2) \rVert_1 = 3$. Quindi le distanze sono $\frac52$, $\sqrt5$ e $\frac53$.
3. Per $\lVert \cdot \rVert_1$: $(3, -\frac32)$, poiché $x_0 - (3, -\frac32) = (0, \frac52)$. Per $\lVert \cdot \rVert_2$: $(2, -1)$, poiché $x_0 - (2, -1) = (1, 2)$ ha lunghezza $\sqrt5$. Per $\lVert \cdot \rVert_\infty$: $(\frac43, -\frac23)$, poiché $x_0 - (\frac43, -\frac23) = (\frac53, \frac53)$. Ciascuno dei tre punti appartiene alla retta.
:::

::: solution exr:hahn-banach-limit-periodic
1. $x + S^* x + (S^*)^2 x = 3 \cdot \mathbf{1}$, poiché ogni blocco $0, 1, 2$ si permuta ciclicamente. Quindi $3 L(x) = 3$ e $L(x) = 1$.
2. $\sum_{j < n} (S^*)^j x = (x_1 + \dots + x_n) \mathbf{1}$, quindi $n L(x) = x_1 + \dots + x_n$.
3. Sia $x = (1, 0, 1, 0, \ldots)$ e $y = S^* x = (0, 1, 0, 1, \ldots)$. Allora $x y = 0$, quindi $L(x y) = 0$, mentre $L(x) L(y) = \frac14$ per la parte 2.
:::

::: solution exr:hahn-unique-strictly-convex
1. Sia $f$ un funzionale limitato su un sottospazio $M$. Se $f = 0$, l'unica estensione di norma $0$ è $0$. Altrimenti possiamo supporre $\lVert f \rVert = 1$. Siano $F_1 \ne F_2$ estensioni di norma $1$. Allora $G = \frac12 (F_1 + F_2)$ estende $f$, quindi $\lVert G \rVert \ge 1$. Ma $X^*$ è strettamente convesso, quindi $\lVert G \rVert < 1$. Questa è una contraddizione.
2. $(\ell^p)^*$ è isometrico a $\ell^q$ con $1 < q < \infty$ (@thm:bop-dual-ellp). Per la @prop:bsp-clarkson, $\ell^q$ è uniformemente convesso, quindi è strettamente convesso. Si applica la parte 1.
3. Le estensioni sono $\varphi_b$ con $b \in \ell^\infty$, $b_1 = 1$ e $|b_k| \le 1$ per $k \ge 2$, poiché $\lVert \varphi_b \rVert = \lVert b \rVert_\infty$ (@thm:bop-dual-ell1). Sono infinite.
:::

::: solution exr:hahn-projection-norm
1. Sia $f$ un funzionale normante per $x_0$ (@thm:hahn-norming) e sia $P x = f(x) x_0/\lVert x_0 \rVert$. Allora $P x_0 = x_0$, quindi $P^2 = P$, con immagine $\mathbb{R} x_0$. Inoltre $\lVert P x \rVert = |f(x)| \le \lVert x \rVert$ e $\lVert P x_0 \rVert = \lVert x_0 \rVert$. Dunque $\lVert P \rVert = 1$.
2. $\lVert x_0 \rVert_\infty = 1$ e $\delta_1(u) = u(1)$ ha $\lVert \delta_1 \rVert = 1$ e $\delta_1(x_0) = 1$. Quindi $P u = u(1) \, t$ è una proiezione di norma $1$.
3. $g(u) = 2 \int_0^1 u$ soddisfa $g(x_0) = 1$, quindi $P^2 = P$ con immagine $\mathbb{R} x_0$. Inoltre $\lVert P u \rVert_\infty = 2 |\int_0^1 u| \le 2 \lVert u \rVert_\infty$, con uguaglianza per $u = 1$. Dunque $\lVert P \rVert = 2$.
:::

::: solution exr:hahn-compute
1. `Gauge` ha dato $p_C(3, 3) = 2.25$, $p_C(-2, 0) = 2$, $p_C(1, 1) = 0.75$ e $p_C(0, -3) = 2$. A mano, in $(1, 1)$: i cinque lati danno $(a_i, b_i) = ((2, 1), 4)$, $((-1, 2), 3)$, $((-2, 0), 2)$, $((-1, -2), 3)$ e $((2, -1), 4)$. I quozienti in $(1, 1)$ sono $\frac34$, $\frac13$, $-1$, $-1$ e $\frac14$, e il maggiore è $\frac34$.
2. Con i sei vettori $\pm e_i$, `OneStep` ha dato l'intervallo $[0, 0]$ per $x_0 = e_3$ e $[0, 1]$ per $x_0 = e_1$. Un'estensione $F = (a, b, c)$ di norma $1$ soddisfa $a + b = 1$ e $|a| + |b| + |c| = 1$. Quindi $c = 0$ e $a, b \ge 0$: le estensioni sono $(a, 1 - a, 0)$ con $0 \le a \le 1$, che si accorda con entrambi gli intervalli.
3. `Separate` ha dato $z = (-2, -1)$ e $c = -8.5$. Quindi $f(x, y) = -2x - y$ e la retta è $2x + y = 8.5$. Su $P$ i valori di $2x + y$ sono al più $6$, e su $Q$ sono almeno $11$. La distanza tra gli inviluppi convessi è $\lvert z \rvert = \sqrt5 = 5/\lVert (2, 1) \rVert_2$. Dopo aver aggiunto $(2, 1)$ a $Q$, il programma segnala che gli inviluppi convessi si intersecano. Infatti $(2, 1) = \frac13 (3, 0) + \frac12 (2, 2) + \frac16 (0, 0)$ appartiene all'inviluppo convesso di $P$.
:::

::: solution exr:hahn-lean
In Mathlib, `exists_dual_vector` è la parte 2 del @thm:hahn-norming. La sua dimostrazione usa `exists_extension_norm_eq`, l'estensione con la stessa norma. Per due punti, applicala a `x - y`.

```lean
import Mathlib.Analysis.Normed.Module.HahnBanach

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example (x : E) (hx : x ≠ 0) : ∃ g : StrongDual ℝ E, ‖g‖ = 1 ∧ g x = ‖x‖ :=
  exists_dual_vector ℝ x (norm_ne_zero_iff.mpr hx)

example (x y : E) (h : x ≠ y) : ∃ g : StrongDual ℝ E, g x ≠ g y := by
  obtain ⟨g, -, hg⟩ := exists_dual_vector ℝ (x - y) (norm_ne_zero_iff.mpr (sub_ne_zero.mpr h))
  refine ⟨g, fun hxy => ?_⟩
  have h0 : g (x - y) = 0 := by rw [map_sub, hxy, sub_self]
  rw [hg] at h0
  exact h (sub_eq_zero.mp (norm_eq_zero.mp h0))
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:hahn-minimal-sublinear
1. Da $f(m) \ge -p(-m)$ e $p(-m) \le p(-x) + p(x - m)$ si ottiene $p(x - m) + f(m) \ge -p(-x)$, quindi $p'$ è reale. Per $s > 0$, la sostituzione $m = s m'$ dà $p'(s x) = s \, p'(x)$, e $p'(0) = 0$. Per $m_1, m_2 \in M$,
$$ p(x + y - m_1 - m_2) + f(m_1 + m_2) \le \big( p(x - m_1) + f(m_1) \big) + \big( p(y - m_2) + f(m_2) \big) , $$
e l'estremo inferiore dà $p'(x + y) \le p'(x) + p'(y)$. La scelta $m = 0$ dà $p' \le p$. Per $m' \in M$, $p(m' - m) + f(m) \ge f(m' - m) + f(m) = f(m')$, e con $m = m'$ si ottiene il valore $f(m')$. Quindi $p' = f$ su $M$. Un funzionale lineare $F \le p'$ soddisfa $F \le f$ su $M$, e $F(-m) \le f(-m)$ dà $F \ge f$. Quindi $F = f$ su $M$.
2. Sia $\mathcal{C}$ una catena di funzionali sublineari $q \le p'$, e $q_0 = \inf_{\mathcal{C}} q$. Ogni $q$ ha $q(x) \ge -q(-x) \ge -p'(-x)$, quindi $q_0$ è reale. È positivamente omogenea. Per $x, y$ e $\varepsilon > 0$ scegli $q_1, q_2 \in \mathcal{C}$ con $q_1(x) < q_0(x) + \varepsilon$ e $q_2(y) < q_0(y) + \varepsilon$, e sia $q$ il più piccolo dei due. Allora $q_0(x + y) \le q(x) + q(y) < q_0(x) + q_0(y) + 2 \varepsilon$. Quindi $q_0$ è un minorante nella famiglia, e il lemma di Zorn dà un $q$ minimale.
3. Da $q(y + t x_0) \ge t q(x_0) - q(-y)$, $q_1$ è reale. L'omogeneità positiva si ottiene con $t = s t'$. Per $y, z$ e $t, u \ge 0$,
$$ q(y + z + (t + u) x_0) - (t + u) q(x_0) \le \big( q(y + t x_0) - t q(x_0) \big) + \big( q(z + u x_0) - u q(x_0) \big) , $$
quindi $q_1$ è subadditivo. La scelta $t = 0$ dà $q_1 \le q$. Per minimalità $q_1 = q$. La scelta $t = 1$ dà $q(-x_0) = q_1(-x_0) \le q(0) - q(x_0) = -q(x_0)$. Con $q(x_0) + q(-x_0) \ge q(0) = 0$, vale l'uguaglianza.
4. Per la parte 3, $q(-x) = -q(x)$ per ogni $x$. Quindi $q(x + y) = -q(-x - y) \ge -q(-x) - q(-y) = q(x) + q(y)$, e $q$ è additivo. Con $q(t x) = t q(x)$ per $t \ge 0$ e $q(-x) = -q(x)$, $q$ è lineare. Allora $F = q$ è lineare con $F \le p' \le p$, ed estende $f$ per la parte 1.
:::

::: solution exr:hahn-hilbert-strict
1. $K$ è convesso, poiché $B$ e $A$ sono convessi. Sia $b_n - a_n \to k$. Una sottosuccessione di $(b_n)$ converge a un $b \in B$, poiché $B$ è compatto. Lungo questa sottosuccessione $a_n \to b - k$, e $b - k \in A$, poiché $A$ è chiuso. Quindi $k = b - (b - k) \in K$. Poiché $A \cap B = \emptyset$, si ha $0 \notin K$.
2. Per $k \in K$ e $0 < \lambda \le 1$, il punto $z + \lambda (k - z)$ appartiene a $K$. Quindi $\lVert z + \lambda (k - z) \rVert^2 \ge \lVert z \rVert^2$, cioè $2 \lambda \langle z, k - z \rangle + \lambda^2 \lVert k - z \rVert^2 \ge 0$. Dividi per $\lambda$ e fai tendere $\lambda$ a $0$: ottieni $\langle z, k \rangle \ge \lVert z \rVert^2$.
3. Per $a \in A$ e $b \in B$, si ha $f(b) - f(a) = \langle z, b - a \rangle \ge \lVert z \rVert^2 > 0$. Quindi $\inf_B f - \sup_A f \ge \lVert z \rVert^2$. Se $z = b_0 - a_0$, allora $f(b_0) - f(a_0) = \lVert z \rVert^2$, quindi vale l'uguaglianza. La dimostrazione usa la completezza di $H$ tramite il @thm:bsp-nearest-point, e non usa il teorema di Hahn-Banach.
:::

::: solution exr:hahn-ellinfty-annihilator
1. $c_0$ è chiuso e $\operatorname{dist}(\mathbf{1}, c_0) = 1$, per l'@ex:hahn-dist-c0. Per la @prop:hahn-distance esiste $g \in c_0^0$ con $\lVert g \rVert \le 1$ e $g(\mathbf{1}) = 1$. Allora $\lVert g \rVert \ge g(\mathbf{1})/\lVert \mathbf{1} \rVert_\infty = 1$.
2. $g(e_k) = 0$ per ogni $k$. Se $g = \varphi_b$, allora $b_k = 0$ per ogni $k$, quindi $g = 0$, e questo contraddice $g(\mathbf{1}) = 1$.
3. Per ogni $n$, la successione $x$ formata dai segni di $b_1, \dots, b_n$, seguita da zeri, ha $\lVert x \rVert_\infty \le 1$ e $f(x) = \sum_{k \le n} |b_k|$. Quindi $\sum_{k \le n} |b_k| \le \lVert f \rVert$ e $b \in \ell^1$. Il funzionale $h = f - \varphi_b$ vale $0$ in ogni $e_k$, quindi su $c_{00}$, e dunque sulla sua chiusura $c_0$. Se $\varphi_b + h = \varphi_{b'} + h'$, i valori negli $e_k$ danno $b = b'$, e allora $h = h'$.
:::

::: solution exr:hahn-separable-dominated
1. $p(x) \le p(y) + p(x - y) \le p(y) + C \lVert x - y \rVert$, e lo stesso con $x$ e $y$ scambiati.
2. Sia $(x_n)$ densa ed estendi $f$ passo per passo a $M_n = M_{n-1} + \mathbb{R} x_n$ come nella dimostrazione della @prop:hahn-separable-case, con $c = b$ a ogni passo. L'unione $D$ è un sottospazio denso con un funzionale lineare $F_0 \le p$. Allora $|F_0(x)| \le \max(p(x), p(-x)) \le C \lVert x \rVert$, quindi $F_0$ ha un'estensione limitata $F$ a $X$ per la Sezione 4.1. Per $x \in X$ scegli $d_j \in D$ con $d_j \to x$. Allora $F(d_j) \le p(d_j)$, ed entrambi i membri sono continui, per la parte 1. Quindi $F(x) \le p(x)$.
3. La risposta è l'insieme dei $\varphi_a$ con $a_k \ge 0$ per ogni $k$ e $\sum_k a_k \le 1$. Infatti $F = \varphi_a \le p$ con $x = -e_k$ dà $-a_k \le 0$, e con $x = e_1 + \dots + e_n$ dà $\sum_{k \le n} a_k \le 1$. Viceversa, ogni $x \in c_0$ ha $\sup_k x_k \ge 0$, poiché $x_k \to 0$. Quindi $\sum_k a_k x_k \le (\sum_k a_k) \sup_k x_k \le \sup_k x_k$.
:::

::: solution exr:hahn-moments-1927
1. $|\sum_i a_i c_i| = |f(\sum_i a_i x_i)| \le K \lVert \sum_i a_i x_i \rVert$.
2. Sia $N$ lo spazio generato dagli $x_i$ e sia $g(\sum_i a_i x_i) = \sum_i a_i c_i$. Se $\sum_i a_i x_i = \sum_i a'_i x_i$, la condizione con $a_i - a'_i$ dà $\sum_i a_i c_i = \sum_i a'_i c_i$. Quindi $g$ è ben definito. È lineare, con $|g(y)| \le K \lVert y \rVert$. Per il @thm:hahn-norming ha un'estensione $f \in X^*$ con $\lVert f \rVert \le K$, tale che $f(x_i) = c_i$.
3. La condizione dice che $|a + b c| \le \max_t |a + b t| = \max(|a|, |a + b|)$ per ogni $a$ e $b$. Il caso $(a, b) = (0, 1)$ dà $|c| \le 1$, e $(1, -1)$ dà $|1 - c| \le 1$. Quindi $0 \le c \le 1$. Viceversa, per $0 \le c \le 1$, $f = \delta_c$ ha $\lVert f \rVert = 1$, $f(1) = 1$ e $f(t) = c$. Quindi la risposta è $[0, 1]$.
4. Prendi $a = (0, 1, -1)$, quindi $\sum_i a_i x_i = t - t^2$, con $\lVert t - t^2 \rVert_\infty = \frac14$. La condizione richiede $|\frac12 - 0| \le \frac14$, e questo è falso. Per la parte 1, un $f$ di questo tipo non esiste.
:::

::: solution exr:hahn-invariant-mean-1923
1. Ogni media è almeno $\inf f$, quindi $p(f)$ è reale, e $n = 1$, $a_1 = 0$ dà $p(f) \le \sup f$. L'omogeneità per $t \ge 0$ è chiara. Sia $\varepsilon > 0$ e scegli $a_1, \dots, a_n$ per $f$ e $b_1, \dots, b_m$ per $g$ con valori che distano meno di $\varepsilon$ da $p(f)$ e $p(g)$. Sia $F(y) = \frac1n \sum_i f(y + a_i)$ e $G(y) = \frac1m \sum_j g(y + b_j)$. Allora
$$ \frac{1}{n m} \sum_{i, j} (f + g)(x + a_i + b_j) = \frac1m \sum_j F(x + b_j) + \frac1n \sum_i G(x + a_i) \le \sup F + \sup G . $$
Quindi $p(f + g) < p(f) + p(g) + 2 \varepsilon$.
2. Con $a_i = i a$ per $i = 1, \dots, n$, la media di $f(x + i a) - f(x + (i + 1) a)$ si riduce, con le cancellazioni a catena, a $(f(x + a) - f(x + (n + 1) a))/n \le 2 \lVert f \rVert_\infty/n$. Quindi $p(f - \tau_a f) \le 0$.
3. Il @thm:hahn-dominated con $M = \{0\}$ dà un funzionale lineare $L \le p$. Allora $L(f) \le \sup f$ e $L(f) = -L(-f) \ge \inf f$. Per la parte 2, $L(f - \tau_a f) \le 0$. Inoltre $\tau_a f - f = g - \tau_{-a} g$ con $g = \tau_a f$, quindi $L(\tau_a f - f) \le 0$. Dunque $L(\tau_a f) = L(f)$.
4. $1_{A \cup B} = 1_A + 1_B$ per $A, B$ disgiunti, quindi $\mu$ è finitamente additiva. La rotazione di $A$ di $a$ ha come indicatrice $\tau_{-a} 1_A$, quindi $\mu$ è invariante. Gli $n$ archi $[j/n, (j + 1)/n)$ sono rotazioni di $[0, 1/n)$ e formano una partizione di $[0, 1)$, quindi $n \, \mu([0, 1/n)) = L(\mathbf{1}) = 1$. L'arco $[0, r/n)$ è l'unione di $r$ di questi archi, quindi la sua misura è $r/n$.
:::
