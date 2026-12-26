---
title: Soluzioni
source: content/N7-functional-analysis/05-baire-at-work/solutions.md
source_hash: "2057f47e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:omap-examples
1. $|\delta_k f| = |f(1/k)| \le \lVert f \rVert_\infty$, con uguaglianza per $f = 1$. Quindi $\lVert \delta_k \rVert = 1$, e la famiglia è limitata in ogni punto e in norma.
2. $T_k f = k \cdot \frac1k \sin k = \sin k$, che è limitato da $1$. Non converge. Se $\sin k \to L$, allora $2 \sin 1 \cos k = \sin(k + 1) - \sin(k - 1) \to 0$, quindi $\cos k \to 0$. Allora $\cos(k + 1) = \cos k \cos 1 - \sin k \sin 1 \to -L \sin 1$ deve essere $0$, quindi $L = 0$, contro $\sin^2 k + \cos^2 k = 1$. Quindi rapporti incrementali limitati possono non convergere, e $f$ non ha derivata in $0$.
3. La parte 2 non vale su $C[0, 1]$: per $f = \sqrt{x}$ i numeri $T_k f = \sqrt{k}$ non sono limitati. Il principio di limitatezza uniforme allora non dà contraddizione.
:::

::: answer chk:omap-banach-steinhaus
1. $\lVert T_n x \rVert = |x_n| \to 0$, quindi $T_n \to 0$ fortemente. Poiché $T_n e_n = e_1$, si ha $\lVert T_n \rVert = 1$, e non c'è convergenza in norma.
2. Sì. La condizione 1 della @prop:omap-quadrature vale con la costante $3$. Per un polinomio $p$ di grado $d$, $Q_n p = \int_0^1 p$ per ogni $n \ge d$, quindi la condizione 2 vale.
3. No. Le norme dei suoi elementi, $n$, non sono limitate, quindi la @prop:omap-weakly-bounded mostra che non è debolmente limitato. Direttamente, $y_n = n^{-3/4}$ definisce $y \in \ell^2$ con $\langle y, n e_n \rangle = n^{1/4}$.
:::

::: answer chk:omap-open-mapping
1. No. L'insieme $x y = 1$ è chiuso, e la sua immagine $\mathbb{R} \setminus \{0\}$ non è chiusa.
2. $\lVert x \rVert \le \sum_k \lVert x_k \rVert$, e la somma è minore di $\sum_k 2^{1-k} = 2$, poiché ogni termine è minore di $2^{1-k}$.
3. $T(B_X)$ è l'ellisse aperta $a^2 + (b/0.5)^2 < 1$. Contiene $B(0, 0.5)$ e nessuna palla più grande, quindi $\delta = 0.5$ e $c = 4/\delta = 8$. Ogni $y$ ha una sola controimmagine $T^{-1} y$, e $\lVert T^{-1} \rVert = 2$. Quindi la costante minima $c$ è $2$, e la dimostrazione perde un fattore $4$.
:::

::: answer chk:omap-bounded-inverse
1. $V$ non è suriettivo su $L^2[0, 1]$, e la sua immagine $R$ non è chiusa (@prop:bop-volterra-range). Quindi nessuna delle due parti del teorema si applica.
2. $x = e_1 + \dots + e_n$ ha $\lVert x \rVert_\infty = 1$ e $\lVert x \rVert_1 = n$. La norma $\lVert \cdot \rVert_1$ è completa su $\ell^1$, quindi per la @prop:omap-equivalent-norms lo spazio $(\ell^1, \lVert \cdot \rVert_\infty)$ non è completo.
3. $D x = 0$ dà $x = 0$. L'immagine contiene $c_{00}$, poiché $D (k y_k) = y$, quindi è densa. $D$ non è suriettivo: altrimenti $D^{-1} x = (k x_k)$ sarebbe limitato per il @thm:omap-bounded-inverse, ma $\lVert D^{-1} e_k \rVert = k$.
:::

::: answer chk:omap-closed-graph
1. Sia $x_n \in \ker T$ e $x_n \to x$. Allora $T x_n = 0 \to 0$, quindi $x \in \operatorname{dom} T$ e $T x = 0$. Il viceversa non vale. Sia $f$ un funzionale non limitato su $\ell^2$ (@exr:bop-unbounded-functional), e sostituiscilo con $f - f(e_1) \langle e_1, \cdot \rangle$, in modo che $f(e_1) = 0$. Sia $T x = x + f(x) e_1$. Se $T x = 0$, allora $x = c e_1$ e $f(x) = 0$, quindi $x = 0$. Ma $T$ è definito su tutto $\ell^2$ e non è limitato, quindi non è chiuso per il @thm:omap-closed-graph.
2. Sia $x^{(n)} \to x$ e $M x^{(n)} \to y$ in $\ell^2$. In ogni coordinata $k x^{(n)}_k \to k x_k$ e $k x^{(n)}_k \to y_k$. Quindi $y = (k x_k) \in \ell^2$, $x$ sta nel dominio, e $M x = y$. Poiché $M e_k = k e_k$, $M$ non è limitato.
3. Serve $T y$ per ogni $y \in H$, per spostare $T$ da un fattore all'altro del prodotto scalare, e il @thm:omap-closed-graph richiede che il dominio sia tutto $H$.
:::

::: answer chk:omap-complemented
1. $(x, y) = (x - y/2, 0) + (y/2, y)$, quindi $P(x, y) = (x - y/2, 0)$. Per $|x|, |y| \le 1$, $|x - y/2| \le \frac32$, con uguaglianza in $(1, -1)$. Quindi $\lVert P \rVert = \frac32$.
2. $(I - P)^2 = I - 2P + P^2 = I - P$, e $I - P$ è limitato. $P (I - P) = P - P^2 = 0$, quindi la sua immagine sta nel nucleo di $P$. Se $P x = 0$, allora $x = (I - P) x$ sta nell'immagine.
3. Solo attraverso il @thm:omap-closed-graph, che richiede che il grafico di $P$ sia uno spazio di Banach. La struttura algebrica e la chiusura del grafico valgono in uno spazio normato qualsiasi.
:::

::: answer chk:omap-inverse-function
1. $G(a + h) - G(a) = h + V(3 a^2 h + 3 a h^2 + h^3)$, quindi $D G(a) h = h + 3 V(a^2 h)$.
2. $A(x) = c x$, quindi $w(x) = c \int_0^x e^{-2c(x - t)} k(t) \, dt$ e $h(x) = k(x) - 2c \int_0^x e^{-2c(x - t)} k(t) \, dt$.
3. Nel @thm:omap-bounded-inverse, applicato a $D f(a) \colon X \to Y$.
:::

::: solution exr:omap-difference-norm
La stima $\lVert T_k \rVert \le 2k$ vale come nella @prop:omap-polynomials. Sia $g(0) = -1$, sia $g$ lineare su $[0, 1/k]$, e sia $g = 1$ su $[1/k, 1]$. Allora $\lVert g \rVert_\infty = 1$ e $T_k g = k (1 + 1) = 2k$. Quindi $\lVert T_k \rVert = 2k$ su $C[0, 1]$. Sui polinomi, sia $\varepsilon > 0$, e scegli un polinomio $p$ con $\lVert p - g \rVert_\infty < \varepsilon$ (@thm:sw-weierstrass). Allora $\lVert p \rVert_\infty < 1 + \varepsilon$ e $T_k p \ge T_k g - 2k \varepsilon = 2k (1 - \varepsilon)$. Quindi $\lVert T_k \rVert \ge 2k (1 - \varepsilon)/(1 + \varepsilon)$ per ogni $\varepsilon$, e $\lVert T_k \rVert = 2k$.
:::

::: solution exr:omap-projection-norms
$(x, y) = (x - y, 0) + (y, y)$, quindi $P(x, y) = (x - y, 0)$, e $\lVert P(x, y) \rVert = |x - y|$ in ogni norma.

- $\lVert \cdot \rVert_2$: $|x - y| \le \sqrt2 \, \lVert (x, y) \rVert_2$ per la disuguaglianza di Cauchy-Schwarz, con uguaglianza in $(1, -1)/\sqrt2$. Quindi $\lVert P \rVert = \sqrt2$.
- $\lVert \cdot \rVert_\infty$: $|x - y| \le 2$ per $|x|, |y| \le 1$, con uguaglianza in $(1, -1)$. Quindi $\lVert P \rVert = 2$.
- $\lVert \cdot \rVert_1$: $|x - y| \le |x| + |y|$, con uguaglianza in $(1, 0)$. Quindi $\lVert P \rVert = 1$.

La norma dipende dal nucleo, non solo dall'immagine. Per $\lVert \cdot \rVert_2$ la proiezione ortogonale sull'asse ha norma $1$, come prevede l'@exr:hahn-projection-norm, ma il suo nucleo è il secondo asse.
:::

::: solution exr:omap-c1-norms
$|f(0)| \le \lVert f \rVert_\infty$ dà $\lVert f \rVert_b \le \lVert f \rVert_a$. Da $f(x) = f(0) + \int_0^x f'$ si ottiene $\lVert f \rVert_\infty \le |f(0)| + \lVert f' \rVert_\infty = \lVert f \rVert_b$, quindi $\lVert f \rVert_a \le \lVert f \rVert_b + \lVert f' \rVert_\infty \le 2 \lVert f \rVert_b$. Poiché entrambe le norme sono complete, la @prop:omap-equivalent-norms dà l'equivalenza da $\lVert f \rVert_b \le \lVert f \rVert_a$.
:::

::: solution exr:omap-trapezoid
1. I pesi sono positivi con somma $1$, quindi la condizione 1 della @prop:omap-quadrature vale. La formula è la media delle somme di Riemann sinistre e destre con $n$ intervalli, quindi $Q_n p \to \int_0^1 p$ per ogni polinomio, e la condizione 2 vale.
2. Su un intervallo $I$ di lunghezza $\frac1n$ la formula a $9$ punti ha pesi $\frac1n w_j$, e la somma dei loro valori assoluti è $\frac1n \cdot 1.4512$. Quindi $\sum_j |w_{n, j}| \le 1.4512$ per ogni $n$. Per la condizione 2, sia $p$ un polinomio, sia $c \in I$, e sia $\omega$ il modulo di continuità di $p$. La formula integra esattamente la costante $p(c)$ su $I$, quindi il suo errore su $I$ è al più $(1.4512 + 1) \frac1n \, \omega(\frac1n)$. La somma sugli $n$ intervalli è al più $2.4512 \, \omega(\frac1n) \to 0$. La stessa stima vale per ogni $f$ continua.
:::

::: solution exr:omap-derivative-closed
Sia $x \in [0, 1]$. Allora $f_n(x) = f_n(0) + \int_0^x f_n'$, e $\big| \int_0^x f_n' - \int_0^x g \big| \le \lVert f_n' - g \rVert_\infty \to 0$. Nel limite, $f(x) = f(0) + \int_0^x g$. Poiché $g$ è continua, il teorema fondamentale del calcolo dà $f \in C^1[0, 1]$ e $f' = g$. Quindi il grafico di $D$ è chiuso.
:::

::: solution exr:omap-weakly-bounded
Ogni $J x$ è un funzionale limitato sul duale $X^*$, che è uno spazio di Banach per la @prop:bop-dual-complete. Per ogni $f \in X^*$, $\sup_{x \in A} |(J x)(f)| = \sup_{x \in A} |f(x)| < \infty$. Quindi il @thm:baire-uniform-boundedness su $X^*$ dà $\sup_{x \in A} \lVert J x \rVert < \infty$. Per la @prop:hahn-bidual-isometry, $\lVert J x \rVert = \lVert x \rVert$, quindi $A$ è limitato. Nella dimostrazione serve la completezza di $X^*$, che vale poiché $\mathbb{R}$ è completo. Il teorema di Baire si applica a $X^*$, quindi $X$ può non essere completo. I funzionali normanti del @thm:hahn-norming entrano con l'uguaglianza $\lVert J x \rVert = \lVert x \rVert$.
:::

::: solution exr:omap-inverse-closed
1. Il grafico di $T^{-1}$ è $\{ (T x, x) : x \in X \}$, l'immagine di $\Gamma_T$ tramite l'isometria $(x, y) \mapsto (y, x)$ da $X \times Y$ su $Y \times X$. Poiché $T$ è limitato, $\Gamma_T$ è chiuso, e lo è anche il grafico di $T^{-1}$.
2. $V$ è limitato e iniettivo, e $V^{-1} F = F'$ su $R$ per la @prop:bop-volterra-range. Quindi $D$ è chiuso per la parte 1. Per $f_n(x) = \sqrt2 \cos(n \pi x)$, $F_n = V f_n$ ha $\lVert F_n \rVert = 1/(n \pi)$ e $\lVert D F_n \rVert = 1$, quindi $D$ non è limitato.
:::

::: solution exr:omap-c0-multipliers
1. $f_N$ è un funzionale limitato su $c_0$ con $|f_N(x)| \le \sum_{n \le N} |a_n| \, \lVert x \rVert_\infty$, e vale l'uguaglianza per $x = (\operatorname{sign} a_1, \dots, \operatorname{sign} a_N, 0, \ldots)$. Quindi $\lVert f_N \rVert = \sum_{n \le N} |a_n|$. Per ipotesi $f_N(x)$ converge per ogni $x$, quindi il @thm:omap-banach-steinhaus dà $\sup_N \sum_{n \le N} |a_n| < \infty$, e $a \in \ell^1$.
2. Su $\ell^1$, $\lVert f_N \rVert = \max_{n \le N} |a_n|$, con uguaglianza nel vettore unitario $e_n$ corrispondente al più grande $|a_n|$. Lo stesso ragionamento dà $\sup_n |a_n| < \infty$.
:::

::: solution exr:omap-hamel-graph
Se il grafico fosse chiuso, il @thm:omap-closed-graph renderebbe $f$ limitato. Il grafico è il nucleo di $\varphi(x, t) = f(x) - t$, un funzionale lineare su $X \times \mathbb{R}$, che non è limitato poiché $f(x) = \varphi(x, 0)$. La chiusura del nucleo $K$ è un sottospazio che contiene $K$. Poiché $K$ ha codimensione $1$, la chiusura è $K$ oppure tutto $X \times \mathbb{R}$. Se fosse $K$, allora $K$ sarebbe chiuso. Scegli $z$ con $\varphi(z) = 1$ e sia $d > 0$ la distanza da $z$ a $K$. Ogni $w$ con $\varphi(w) \ne 0$ ha $z - w/\varphi(w) \in K$, quindi $\lVert w \rVert / |\varphi(w)| \ge d$, e $\varphi$ sarebbe limitato. Quindi il grafico è denso.
:::

::: solution exr:omap-bilinear-c00
Per un fissato $y \in c_{00}$ con $y_k = 0$ per $k > N$, $|b(x, y)| \le \big( \sum_{k \le N} k |y_k| \big) \lVert x \rVert_\infty$, e allo stesso modo per un fissato $x$. Quindi $b$ è limitato in ogni variabile. Ma $u_k = e_k / \sqrt{k}$ ha $\lVert u_k \rVert_\infty \to 0$ e $b(u_k, u_k) = 1$, quindi $b$ non è continua in $(0, 0)$. Lo spazio $c_{00}$ non è completo, quindi la @prop:omap-bilinear non si applica.
:::

::: solution exr:omap-partial-sums
1. $\lVert E_n x - x \rVert^2 = \sum_{k > n} x_k^2 \to 0$. Inoltre $\lVert (I - E_n) x \rVert \le \lVert x \rVert$, e $(I - E_n) e_{n+1} = e_{n+1}$, quindi $\lVert I - E_n \rVert = 1$.
2. In $c_0$, $\lVert E_n x - x \rVert_\infty = \sup_{k > n} |x_k| \to 0$, quindi sì. In $\ell^\infty$, $x = (1, 1, \ldots)$ ha $\lVert E_n x - x \rVert_\infty = 1$ per ogni $n$, quindi no.
:::

::: solution exr:omap-l1-incomplete
Se $\lVert \cdot \rVert_1$ fosse completa, allora $\lVert f \rVert_1 \le \lVert f \rVert_\infty$ e la @prop:omap-equivalent-norms renderebbe le norme equivalenti. Le funzioni $x^n$ hanno $\lVert x^n \rVert_\infty = 1$ e $\lVert x^n \rVert_1 = 1/(n + 1)$, quindi non lo sono. Per una successione esplicita, sia $f_n = 0$ su $[0, \frac12 - \frac1n]$, $f_n = 1$ su $[\frac12, 1]$, e $f_n$ lineare nel tratto in mezzo, per $n \ge 3$. Allora $\lVert f_n - f_m \rVert_1 \le 1/\min(m, n)$, quindi la successione è di Cauchy. Il suo limite in $L^1[0, 1]$ è la funzione indicatrice di $[\frac12, 1]$. Un limite continuo $f$ sarebbe uguale a questa funzione quasi ovunque, quindi $f = 0$ su $[0, \frac12)$ e $f = 1$ su $(\frac12, 1]$, e questo è impossibile.
:::

::: solution exr:omap-lebesgue-compute
1. $D_1(t) = 1 + 2 \cos t$ ha lo zero $\frac{2\pi}{3}$ in $[0, \pi]$. Quindi $\pi L_1 = \big[ t + 2 \sin t \big]_0^{2\pi/3} - \big[ t + 2 \sin t \big]_{2\pi/3}^{\pi} = \frac{\pi}{3} + 2\sqrt3$, e $L_1 = \frac13 + \frac{2 \sqrt3}{\pi} = 1.435991$. Il programma dà lo stesso valore.
2. $L_{10} = 2.223357$, $L_{100} = 3.138780$ e $L_{1000} = 4.070164$. Le differenze $L_n - \frac{4}{\pi^2} \log n$ sono $1.2902$, $1.2724$ e $1.2706$. Decrescono come $1/n$ verso un limite vicino a $1.2703$.
3. Per $n = 1000$ il programma dà $4.070187$ con $m = 16$, $4.070165$ con $m = 32$ e $4.070164$ con $m = 64$. Quindi $m = 32$ dà sei cifre esatte. L'errore diminuisce di un fattore vicino a $16$ quando $m$ raddoppia, come per la regola di Simpson.
:::

::: solution exr:omap-lean
```lean
import Mathlib.Analysis.Normed.Operator.Banach

variable {E F : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
  [NormedAddCommGroup F] [NormedSpace ℝ F] [CompleteSpace F]

example (T : E →L[ℝ] F) (h : Function.Surjective T) : IsOpenMap T :=
  T.isOpenMap h

example (T : E →L[ℝ] F) (hinj : Function.Injective T) (hsurj : Function.Surjective T) :
    ∃ S : F →L[ℝ] E, ∀ y, T (S y) = y :=
  ⟨(ContinuousLinearEquiv.ofBijective T (LinearMap.ker_eq_bot.mpr hinj)
      (LinearMap.range_eq_top.mpr hsurj)).symm.toContinuousLinearMap,
    fun y => ContinuousLinearEquiv.ofBijective_apply_symm_apply T _ _ y⟩
```

`ContinuousLinearMap.isOpenMap` è il teorema dell'applicazione aperta, e `ContinuousLinearEquiv.ofBijective` trasforma una biiezione limitata in un isomorfismo con inversa limitata.
:::

::: solution exr:omap-open-from-inverse
1. $\tilde T$ è ben definito, poiché $T$ è $0$ su $M$, ed è lineare. È suriettivo poiché $T$ lo è, e iniettivo poiché il suo nucleo è $\pi(M) = \{0\}$. È limitato: $\lVert T x \rVert = \lVert T(x - m) \rVert \le \lVert T \rVert \lVert x - m \rVert$ per ogni $m \in M$, quindi $\lVert \tilde T [x] \rVert \le \lVert T \rVert \lVert [x] \rVert$. Per il @thm:bsp-quotient-banach, $X/M$ è uno spazio di Banach.
2. $\lVert [x] \rVert \le \lVert x \rVert$, quindi $\pi$ manda $B_X$ nella palla unitaria aperta di $X/M$. Se $\lVert [x] \rVert < 1$, per qualche $m \in M$ vale $\lVert x - m \rVert < 1$, e $\pi(x - m) = [x]$. Quindi $\pi(B_X)$ è la palla unitaria aperta. Se $U$ è aperto e $x + \varepsilon B_X \subseteq U$, allora $\pi(U)$ contiene la palla di centro $[x]$ e raggio $\varepsilon$. Quindi $\pi$ è un'applicazione aperta.
3. Per la parte 1 del @thm:omap-bounded-inverse, $\tilde T^{-1}$ è limitato. Quindi $\tilde T$ manda insiemi aperti in insiemi aperti, e $T(U) = \tilde T(\pi(U))$ è aperto per ogni $U$ aperto.
:::

::: solution exr:omap-hellinger-ubp
$|f_x(y)| = |\langle x, T y \rangle| \le \lVert x \rVert \lVert T y \rVert \le \lVert T y \rVert$. Ogni $f_x$ è un funzionale limitato, con $\lVert f_x \rVert = \lVert T x \rVert$ per la disuguaglianza di Cauchy-Schwarz e la scelta $y = T x$. La famiglia $(f_x)_{\lVert x \rVert \le 1}$ è limitata in ogni punto $y$ dello spazio di Banach $H$, quindi il @thm:baire-uniform-boundedness dà $\sup_{\lVert x \rVert \le 1} \lVert T x \rVert < \infty$.
:::

::: solution exr:omap-fourier-injective
1. $G$ è l'integrale di una funzione integrabile, quindi è assolutamente continua con $G' = f$ quasi ovunque (@thm:ldiff-lebesgue-differentiation). $G(-\pi) = 0$ e $G(\pi) = \int f = \pi a_0(f) = 0$. Per $k \ge 1$, l'integrazione per parti dà
$$ a_k(G) = \frac{1}{\pi} \Big[ G(t) \frac{\sin k t}{k} \Big]_{-\pi}^{\pi} - \frac{1}{k \pi} \int_{-\pi}^{\pi} f(t) \sin k t \, dt = -\frac{b_k(f)}{k} = 0 , $$
e allo stesso modo $b_k(G) = a_k(f)/k = 0$, poiché i termini agli estremi si annullano per $G(\pm \pi) = 0$.
2. Per $n \ge 1$, $\int (G - c) e^{i n x} \, dx = \pi \big( a_n(G) + i b_n(G) \big) = 0$, e il caso $n \le -1$ è il coniugato complesso. Inoltre $\int (G - c) = \pi a_0 - 2 \pi c = 0$. Per il @thm:hilb-trig-complete, $G - c = 0$ in $L^2$, e poiché $G$ è continua, $G = c$ ovunque. Allora $c = G(-\pi) = 0$.
3. $f = G' = 0$ quasi ovunque.
:::

::: solution exr:omap-quotient-isometric
1. La dimostrazione ha mostrato che la chiusura di $T(B_{\ell^1})$ contiene $B_X$. Moltiplica per $t$, poiché $T$ è lineare.
2. Per la parte 1 esiste $b_1$ con $\lVert b_1 \rVert_1 < 1$ e $\lVert y - T b_1 \rVert < \eta$. Poi esiste $b_2$ con $\lVert b_2 \rVert_1 < \eta$ e $\lVert y - T b_1 - T b_2 \rVert < \eta/2$, e per induzione $b_k$ con $\lVert b_k \rVert_1 < \eta \, 2^{2-k}$ per $k \ge 2$ e errore minore di $\eta \, 2^{1-k}$. La somma $b = \sum_k b_k$ converge in $\ell^1$, $T b = y$, e $\lVert b \rVert_1 < 1 + 2 \eta$.
3. Sia $y = T a \ne 0$ e $s > \lVert y \rVert$. La parte 2 per $y/s$ dà $b$ con $T(s b) = y$ e $\lVert s b \rVert_1 < s (1 + 2\eta)$. Allora $s b - a \in M$, quindi $\lVert [a] \rVert \le \lVert s b \rVert_1$. Con $s \to \lVert y \rVert$ e $\eta \to 0$, $\lVert [a] \rVert \le \lVert T a \rVert$. La dimostrazione ha dato $\lVert T a \rVert \le \lVert [a] \rVert$, quindi $\lVert \tilde T [a] \rVert = \lVert [a] \rVert$.
:::

::: solution exr:omap-condensation-1927
1. Per ogni $m$, la parte 2 del @thm:baire-uniform-boundedness mostra che l'insieme $R_m$ degli $x$ con $\sup_n \lVert T_{m, n} x \rVert = \infty$ è residuale. Il complementare di $\bigcap_m R_m$ è l'unione dei complementari degli $R_m$, un'unione numerabile di insiemi magri, quindi è magro. Quindi $\bigcap_m R_m$ è residuale, ed è denso per il @cor:baire-category.
2. Sia $r_1, r_2, \ldots$ l'elenco dei multipli razionali di $\pi$ in $[-\pi, \pi]$, e sia $T_{m, n} f = S_n f(r_m)$ su $X = C_{2\pi}$. La traslazione $f \mapsto f(\cdot + r_m)$, presa con periodo $2\pi$, è un'isometria di $C_{2\pi}$, e $S_n f(r_m)$ è il valore in $0$ della somma parziale della traslata. Quindi $\lVert T_{m, n} \rVert = L_n$ per la @prop:baire-lebesgue-constants, e $\sup_n L_n = \infty$. La parte 1 dà un insieme residuale, in particolare non vuoto, di funzioni le cui somme parziali non sono limitate in ogni $r_m$.
:::

::: solution exr:omap-polya-1933
1. $\ell_j$ ha grado $n - 1$, quindi $\ell_j^2$ ha grado $2n - 2 < 2n$, e la formula è esatta per $\ell_j^2$. Poiché $\ell_j(x_i) = 1$ per $i = j$ e $0$ altrimenti, $\int_0^1 \ell_j^2 = \sum_i w_i \ell_j(x_i)^2 = w_j$. La funzione $\ell_j^2$ è continua, è almeno $0$ e non è $0$, quindi $w_j > 0$. La formula è esatta per $1$, quindi $\sum_j |w_j| = \sum_j w_j = 1$, e la condizione 1 della @prop:omap-quadrature vale. Un polinomio di grado $d$ è integrato esattamente quando $2n > d$, quindi la condizione 2 vale, e le formule di Gauss convergono.
2. Sia $|f| \le C$. Per la definizione di integrale di Riemann esistono funzioni a gradini $s \le f \le S$ con $\int_0^1 (S - s) < \varepsilon/2$. Vicino a ciascuno dei salti di $s$, che sono in numero finito, sostituisci $s$ su un intervallo di lunghezza $\eta$ con un tratto spezzato che scende fino a $-C$ e risale. Questo dà una funzione continua $g \le s$ con $\int (s - g) < \varepsilon/4$ per $\eta$ piccolo. Allo stesso modo esiste una funzione continua $h \ge S$ con $\int (h - S) < \varepsilon/4$. I pesi sono positivi, quindi $Q_n g \le Q_n f \le Q_n h$. Al crescere di $n$, $Q_n g \to \int g > \int f - \varepsilon$ e $Q_n h \to \int h < \int f + \varepsilon$. Quindi tutti i punti limite di $Q_n f$ distano al più $\varepsilon$ da $\int_0^1 f$, per ogni $\varepsilon > 0$.
:::
