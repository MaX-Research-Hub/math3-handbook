---
title: Soluzioni
source: content/N3-real-analysis/11-banach-derivatives/solutions.md
source_hash: "78097674"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bder-frechet
1. Sviluppiamo: $\lVert a + h \rVert^2 - \lVert a \rVert^2 - 2 a \cdot h = \lVert h \rVert^2$, che è $o(\lVert h \rVert)$. L'applicazione $h \mapsto 2 a \cdot h$ è lineare, quindi è $Df(a)$.
2. L'applicazione $\delta$ è lineare e $|\delta(f)| \le \lVert f \rVert_\infty$, quindi è limitata. Per il punto 2 dell'@ex:bder-linear-bilinear, $D\delta(f) = \delta$ per ogni $f$.
3. Per l'@eq:bder-inverse-derivative con $A = I$, la derivata è $H \mapsto -H$. La serie di Neumann $(I + H)^{-1} = I - H + H^2 - \cdots$ ha lo stesso termine lineare, e il resto della serie ha norma al più $\lVert H \rVert^2 / (1 - \lVert H \rVert)$.
:::

::: answer chk:bder-examples
1. Sviluppiamo $(f + h)^3 = f^3 + 3 f^2 h + 3 f h^2 + h^3$. Quindi $DF(f) h = 3 \int_0^1 f^2 h$ e il resto è al più $(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$.
2. Per la @prop:bder-superposition con $g = \exp$, $DN(0) h = e^0 h = h$. Quindi $DN(0)$ è l'identità di $C[0, 1]$.
3. Sia $q(\gamma, \eta) = \frac12 \int_0^1 \gamma' \cdot \eta' \, dt$. È bilineare e $|q(\gamma, \eta)| \le \frac12 \lVert \gamma' \rVert_\infty \lVert \eta' \rVert_\infty \le \frac12 \lVert \gamma \rVert_{C^1} \lVert \eta \rVert_{C^1}$. Per l'@eq:bder-bilinear e la regola della catena, $DE(\gamma) h = q(h, \gamma) + q(\gamma, h) = \int_0^1 \gamma' \cdot h'$.
:::

::: answer chk:bder-gateaux
1. Per $t \ne 0$, $f(tu, tw)/t = u w^2 / (u^2 + w^2)$, quindi $\partial_v f(0) = u w^2 / (u^2 + w^2)$. Non è lineare: le direzioni $(1, 0)$ e $(0, 1)$ danno $0$, ma la loro somma $(1, 1)$ dà $\frac12$.
2. Per $v \ne 0$ il rapporto $\lVert t v \rVert / t = (|t|/t) \lVert v \rVert$ vale $\lVert v \rVert$ per $t > 0$ e $-\lVert v \rVert$ per $t < 0$. Quindi il limite non esiste, e la norma non ha derivata direzionale in $0$ in nessuna direzione $v \ne 0$.
3. Il rapporto è $\big( (f(0) + t h(0))^2 - f(0)^2 \big)/t = 2 f(0) h(0) + t h(0)^2$, quindi $\partial_h \delta(f) = 2 f(0) h(0)$.
:::

::: answer chk:bder-rules
1. Sia $b(x, y) = x \cdot y$ su $\mathbb{R}^n$. Per il @cor:bder-product-rule la funzione $\gamma \cdot \gamma$ ha derivata $2 \gamma \cdot \gamma'$. La funzione è costante e vale $1$, quindi la sua derivata è $0$.
2. Applicando due volte la regola del prodotto, $Df(A) H = H A^2 + A H A + A^2 H$.
3. Il segmento da $0$ a $x$ è contenuto nella palla, che è convessa. Per il @thm:bder-mean-value, $\lVert f(x) - f(0) \rVert \le 2 \lVert x \rVert < 2$.
:::

::: answer chk:bder-c1
1. Per $x \ne 0$, $f'(x) = 2|x|$, e in $0$ il rapporto $f(h)/h = |h|$ tende a $0$. Quindi $f' = 2|x|$ è continua e $f$ è di classe $C^1$. Per la @prop:bder-c1-strict, la derivata stretta in $0$ è $f'(0) = 0$.
2. Si ha $(DF(f) - DF(g)) h = 2 \int_0^1 (f - g) h$, di valore assoluto al più $2 \lVert f - g \rVert_1 \lVert h \rVert_\infty$. Per la disuguaglianza inversa sia $h_n = \max(-1, \min(1, n(f - g)))$. Allora $\lVert h_n \rVert_\infty \le 1$ e $|(f - g) h_n - |f - g|| \le 1/n$, quindi $2 \int (f - g) h_n \to 2 \lVert f - g \rVert_1$.
3. Per l'@eq:bder-strict con $A = 0$, per $\varepsilon > 0$ esiste $\delta > 0$ tale che $\lVert f(x) - f(x') \rVert \le \varepsilon \lVert x - x' \rVert$ per $x, x' \in B(a, \delta)$, $x \ne x'$.
:::

::: answer chk:bder-inverse
1. Per l'@eq:bder-inverse-derivative-g, $g'(2) = 1/f'(g(2)) = 1/f'(1) = \frac14$.
2. Per $a \ne 0$ la derivata $2a$ è invertibile, e l'inversa locale è $\sqrt{y}$ per $a > 0$ e $-\sqrt{y}$ per $a < 0$. In $0$ non esiste nessuna inversa locale, poiché $f(x) = f(-x)$ e $f$ non è iniettiva su alcun intorno di $0$.
3. Poiché $F(0) = 0$, l'inversa locale soddisfa $G(0) = 0$ e $DG(0) = DF(0)^{-1}$. Quindi $DG(0) c = \int_0^x c(s) \, ds$.
:::

::: answer chk:bder-implicit
1. Per ogni $x$ l'applicazione $y \mapsto y^3 + y$ è crescente e suriettiva su $\mathbb{R}$, quindi esiste esattamente un $y = g(x)$. Poiché $D_2 F = 3 y^2 + 1 > 0$, il @thm:bder-implicit-function in ogni punto mostra che $g$ è di classe $C^1$, con $g'(x) = 1/(3 g(x)^2 + 1)$. Dunque $g'(0) = 1$.
2. Qui $D_2 F(0, 0) = 2y = 0$, che non è invertibile. L'insieme delle soluzioni è $y = \pm x^{3/2}$ per $x \ge 0$. Ha due punti sopra ogni $x > 0$, quindi non è un grafico sull'asse $x$ vicino a $(0, 0)$.
3. Con $x = 0.3473$ si ottiene $3 x^2 - 3 = -2.638$, quindi $dx/dc = -1/(3x^2 - 3) = 0.379$.
:::

::: answer chk:bder-newton
1. Qui $Df(A) S = AS + SA$. Il passo $S$ risolve l'equazione di Sylvester $AS + SA = C - A^2$, e l'iterata successiva è $A + S$.
2. Qui $r = \min(\rho, \frac18)$, e $0.1 < \frac18$. Con $2\beta L = 4$ si ottiene $\lVert x_1 - p \rVert \le 0.04$, $\lVert x_2 - p \rVert \le 0.0064$ e $\lVert x_3 - p \rVert \le 1.7 \cdot 10^{-4}$.
3. Per $\lambda = 0$ l'applicazione $F(u) = Tu$ è lineare con $DF(u) = T$. Il passo risolve $T s = -T u$, quindi $s = -u$ e $u + s = 0$.
:::

## Esercizi

::: solution exr:bder-linear-bilinear-maps
1. L'applicazione $L$ è lineare e $|L(f)| \le \lVert f \rVert_\infty \int_0^1 x \, dx = \frac12 \lVert f \rVert_\infty$. Dunque $DL(f) = L$ con resto $0$.
2. Sviluppiamo: $Q(f + h) - Q(f) = f(0) h(1) + h(0) f(1) + h(0) h(1)$. Dunque $DQ(f) h = f(0) h(1) + h(0) f(1)$, e il resto $h(0) h(1)$ è al più $\lVert h \rVert_\infty^2$.
3. L'applicazione $P$ è bilineare con $|P(f, g)| \le \lVert f \rVert_\infty \lVert g \rVert_\infty$. Per l'@eq:bder-bilinear, $DP(f, g)(h, k) = \int_0^1 (h g + f k)$, e il resto $\int_0^1 h k$ è al più $\lVert (h, k) \rVert^2$.
:::

::: solution exr:bder-cube-integral
1. Da $(f + h)^3 - f^3 - 3 f^2 h = 3 f h^2 + h^3$ il resto è al più $(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$. L'applicazione $h \mapsto 3 \int f^2 h$ è lineare con norma al più $3 \lVert f \rVert_\infty^2$.
2. Si ha $(DF(f) - DF(g)) h = 3 \int_0^1 (f^2 - g^2) h$, e $|f^2 - g^2| = |f + g| \, |f - g| \le (\lVert f \rVert_\infty + \lVert g \rVert_\infty) \lVert f - g \rVert_\infty$.
3. Se $\int_0^1 f^2 h = 0$ per ogni $h$, allora scegliendo $h = f^2$ si ottiene $\int_0^1 f^4 = 0$, quindi $f = 0$. Viceversa $DF(0) = 0$. Dunque $f = 0$ è l'unico punto critico.
:::

::: solution exr:bder-gateaux-examples
1. Per $w \ne 0$, $f(tu, tw)/t = u^2 w / (t^2 u^4 + w^2) \to u^2 / w$. Per $w = 0$, $f(tu, 0) = 0$. L'applicazione $v \mapsto \partial_v f(0)$ non è lineare: $(1, 1)$ dà $1$, mentre $(1, 0)$ e $(0, 1)$ danno $0$. Sulla parabola $y = x^2$ con $x \ne 0$ si ha $f = x^4 / (2 x^4) = \frac12$, quindi $f$ non è continua in $0$.
2. Vicino ad $a = (1, 0)$, $|1 + t v_1| > |t v_2|$ e $1 + t v_1 > 0$ per $t$ piccolo, quindi $f(a + t v) = 1 + t v_1$ e il rapporto è $v_1$. L'applicazione $v \mapsto v_1$ è lineare e limitata. In $a = (1, 1)$ e per $t$ piccolo, $f(a + tv) = \max(1 + t v_1, 1 + t v_2)$. Ciò vale $1 + t \max(v_1, v_2)$ per $t > 0$ e $1 + t \min(v_1, v_2)$ per $t < 0$. Quindi $\partial_v f(1, 1)$ esiste solo quando $v_1 = v_2$, e $f$ non ha derivata di Gâteaux in $(1, 1)$.
:::

::: solution exr:bder-chain-examples
1. L'applicazione è $\sin \circ F$ con $F(f) = \int_0^1 f^2$. Per la regola della catena e per l'@ex:bder-square-integral la sua derivata è $h \mapsto 2 \cos\big( \int_0^1 f^2 \big) \int_0^1 f h$.
2. L'applicazione è $s \mapsto s^2$ dopo l'applicazione lineare $f \mapsto \int_0^1 f$. La sua derivata è $h \mapsto 2 \big( \int_0^1 f \big) \big( \int_0^1 h \big)$.
3. L'applicazione è l'integrale dopo $N(f) = e^f$. Per la @prop:bder-superposition, $DN(f) h = e^f h$, quindi la derivata è $h \mapsto \int_0^1 e^{f(x)} h(x) \, dx$.
:::

::: solution exr:bder-square-inverse
1. $(A + H)^2 - A^2 - (AH + HA) = H^2$, e $\lVert H^2 \rVert \le \lVert H \rVert^2$. La derivata è $2AH$ per le direzioni $H$ che commutano con $A$. È $2AH$ per ogni $H$ quando $A$ commuta con tutti gli operatori, per esempio quando $A = cI$.
2. Per induzione. Il caso $n = 1$ è $H \mapsto H$. Per $n \ge 2$ scriviamo $A^n = A \cdot A^{n-1}$ e usiamo la regola del prodotto per la composizione: la derivata è $H A^{n-1} + A \sum_{k = 0}^{n - 2} A^k H A^{n - 2 - k}$, che è la somma richiesta.
3. Se $\operatorname{inv}$ è differenziabile, la regola del prodotto applicata ad $A \operatorname{inv}(A) = I$ dà $H A^{-1} + A \, D\operatorname{inv}(A) H = 0$, quindi $D\operatorname{inv}(A) H = -A^{-1} H A^{-1}$. Il calcolo suppone che la derivata esista. Troviamo l'unico candidato, ma l'esistenza richiede la stima del resto della @prop:bder-inverse-operators.
:::

::: solution exr:bder-gateaux-discontinuous
1. Una retta per l'origine è $x = 0$ oppure $y = mx$. La retta $x = 0$ incontra la parabola solo nell'origine. La retta $y = m x$ la incontra dove $x^2 = m x$, cioè in $x = 0$ e $x = m$.
2. Sia $v \ne 0$. Per il punto 1, si ha $f(t v) = 1$ al più per un solo valore $t = t_1 \ne 0$. Per $0 < |t| < |t_1|$ si ha $f(tv) = 0$, quindi $f(tv)/t \to 0$. L'applicazione nulla è lineare e limitata.
3. I punti $(1/n, 1/n^2)$ tendono all'origine e lì $f = 1$, mentre $f(0) = 0$.
:::

::: solution exr:bder-mean-value-bound
1. Sia $c = \cos(x + y)$ e $s = \sin(x - y)$. Allora $Df(x, y) h = \frac12 \big( c (h_1 + h_2), \, -s (h_1 - h_2) \big)$ e
$$ |Df(x, y) h|^2 = \tfrac14 \big( c^2 (h_1 + h_2)^2 + s^2 (h_1 - h_2)^2 \big) \le \tfrac14 \big( (h_1 + h_2)^2 + (h_1 - h_2)^2 \big) = \tfrac12 |h|^2 . $$
Quindi $\lVert Df \rVert \le 1/\sqrt2$. Il piano è convesso, quindi il @thm:bder-mean-value dà $|f(p) - f(q)| \le |p - q|/\sqrt2$.
2. Abbiamo $f(1) - f(0) = (1, 1)$ e $f'(\xi) = (2\xi, 3\xi^2)$. La prima coordinata impone $\xi = \frac12$, e allora $3\xi^2 = \frac34 \ne 1$. La disuguaglianza vale: $|(1, 1)| = \sqrt2 \le \max_{[0, 1]} |f'| = \sqrt{13}$.
3. Per l'@eq:bder-mean-value con $T = I$, $\lVert f(x) - f(x') - (x - x') \rVert \le \frac12 \lVert x - x' \rVert$. La disuguaglianza triangolare dà entrambe le stime.
:::

::: solution exr:bder-superposition-l1
1. Se $N$ è derivabile in $0$, allora $DN(0) h = \partial_h N(0)$ per la @prop:bder-frechet-gateaux. Poiché $|\sin s - s| \le |s|^3/6$, si ottiene $\lVert \sin(th)/t - h \rVert_1 \le t^2 \lVert h \rVert_\infty^3 / 6 \to 0$. Dunque $\partial_h N(0) = h$.
2. La tenda ha base $2/n$ e altezza $\pi$, quindi $\lVert h_n \rVert_1 = \pi/n$. Poiché $s \ge \sin s$ per $s \ge 0$, l'integrando $|\sin h_n - h_n|$ è $h_n - \sin h_n$. Su ciascuna metà della tenda si sostituisce $s = h_n(x)$, con $|dx| = ds/(n\pi)$:
$$ \lVert \sin \circ h_n - h_n \rVert_1 = \frac{2}{n\pi} \int_0^\pi (s - \sin s) \, ds = \frac{2}{n\pi} \Big( \frac{\pi^2}{2} - 2 \Big) = \frac{\pi^2 - 4}{n\pi} . $$
3. Il resto di $N$ in $0$ nella direzione $h_n$ è $\sin \circ h_n - h_n$. Il suo rapporto con $\lVert h_n \rVert_1$ è $(\pi^2 - 4)/\pi^2 \approx 0.59$ per ogni $n$, mentre $\lVert h_n \rVert_1 \to 0$. Dunque l'@eq:bder-frechet non vale.
:::

::: solution exr:bder-strict-needed
1. $|f(x) - x| \le 2 x^2$, quindi $(f(x) - f(0))/x \to 1$.
2. Per $x \ne 0$, $f'(x) = 1 + 4x \sin(1/x) - 2 \cos(1/x)$. In $x = 1/(2\pi n)$ vale $-1$, e in $x = 1/(2\pi n + \pi)$ vale $3$. Una funzione iniettiva e derivabile su un intervallo è monotona, quindi la sua derivata ha un solo segno. Ogni intorno di $0$ contiene punti di entrambi i tipi, quindi $f$ non vi è iniettiva.
3. Se $f$ avesse derivata stretta $1$ in $0$, allora $|f(x) - f(x') - (x - x')| \le \frac12 |x - x'|$ vicino a $0$, quindi $|f(x) - f(x')| \ge \frac12 |x - x'|$ e $f$ sarebbe iniettiva vicino a $0$. Questo contraddice il punto 2. L'ipotesi che non vale è quella di classe $C^1$: $f'$ non è continua in $0$, poiché assume i valori $-1$ e $3$ arbitrariamente vicino a $0$.
:::

::: solution exr:bder-newton-compute
Il programma `newtonbvp` fornisce i valori seguenti; un altro programma con la stessa griglia dà le stesse cifre.

1. I passi sono $0.1395$, $1.045 \cdot 10^{-3}$, $6.02 \cdot 10^{-8}$ e circa $10^{-16}$. I rapporti $\lVert s_{k+1} \rVert / \lVert s_k \rVert^2$ valgono $0.054$ e $0.055$. Il rapporto successivo è privo di significato, poiché il passo è al livello dell'arrotondamento.
2. I valori di $u(\tfrac12)$ sono $0.1405449$ per $n = 49$, $0.1405406$ per $n = 99$ e $0.1405396$ per $n = 199$. Gli errori massimi nei punti della griglia sono $5.69 \cdot 10^{-6}$, $1.42 \cdot 10^{-6}$ e $3.56 \cdot 10^{-7}$. Dimezzando $h$ l'errore si divide per $4$, quindi l'errore è dell'ordine di $h^2$.
3. Sulla griglia con $n = 99$ la soluzione superiore ha $u(\tfrac12) = 4.0914$ per $\lambda = 1$, $2.8954$ per $\lambda = 2$ e $1.9751$ per $\lambda = 3$. Per $\lambda = 1$ i dati iniziali $c x(1 - x)$ con $c \le 10$ portano alla soluzione inferiore, mentre quelle con $12 \le c \le 26$ portano a quella superiore. Per $c$ più grande il metodo a volte fallisce, per esempio con $c = 28$. Per $\lambda = 3$ il passaggio avviene tra $c = 4$ e $c = 6$. Al crescere di $\lambda$ le due soluzioni si avvicinano e i dati iniziali che portano a quella superiore si abbassano.
4. Per $\lambda = 4$ le iterate non si stabilizzano e alcune crescono molto. Partendo da $u = 0$ il metodo converge per $\lambda = 3.513$, con $u(\tfrac12) = 1.164$, e fallisce per $\lambda = 3.514$. Le due soluzioni si incontrano vicino a $\lambda = 3.5138$, dove $DF$ non è invertibile. Per l'equazione differenziale il valore è la soluzione di $\frac{\theta}{4} \tanh \frac{\theta}{4} = 1$ sostituita in $\lambda = \theta^2 / (2 \cosh^2(\theta/4))$, che dà $\lambda = 3.5138$.
:::

::: solution exr:bder-lean
Il lemma `IsBoundedBilinearMap.hasFDerivAt` dà la derivata, e `IsBoundedBilinearMap.deriv_apply` afferma che `h.deriv p q = b (p.1, q.2) + b (q.1, p.2)`, che è l'@eq:bder-bilinear.

```lean
import Mathlib

theorem bilinear_hasFDerivAt {𝕜 E F G : Type*} [NontriviallyNormedField 𝕜]
    [NormedAddCommGroup E] [NormedSpace 𝕜 E] [NormedAddCommGroup F] [NormedSpace 𝕜 F]
    [NormedAddCommGroup G] [NormedSpace 𝕜 G] {b : E × F → G}
    (h : IsBoundedBilinearMap 𝕜 b) (p : E × F) :
    HasFDerivAt b (h.deriv p) p :=
  h.hasFDerivAt p

example (p : ℝ × ℝ) :
    HasFDerivAt (fun q : ℝ × ℝ => q.1 * q.2)
      ((isBoundedBilinearMap_mul (𝕜 := ℝ) (A := ℝ)).deriv p) p :=
  bilinear_hasFDerivAt isBoundedBilinearMap_mul p
```
:::

::: solution exr:bder-global-inverse
1. Come nel passo 2 della dimostrazione del @thm:bder-inverse-function, $\lVert D\varphi_y(x) \rVert = \lVert A^{-1}(A - Df(x)) \rVert \le \frac12$ per ogni $x$. Lo spazio $X$ è convesso, quindi $\varphi_y$ è una contrazione con costante $\frac12$ per il @thm:bder-mean-value.
2. Lo spazio $X$ è completo, quindi per il @thm:cmap-banach ogni $\varphi_y$ ha esattamente un punto fisso, cioè $f(x) = y$ ha esattamente una soluzione. Dunque $f$ è una biiezione. Il passo 3 della dimostrazione dà $\lVert x - x' \rVert \le 2\beta \lVert f(x) - f(x') \rVert$ per ogni $x, x'$, quindi $g$ è lipschitziana con costante $2\beta$.
3. I passi 5 e 6 della dimostrazione valgono in ogni punto, poiché $Df(x)$ è invertibile con $\lVert Df(x)^{-1} \rVert \le 2\beta$ per la @prop:bder-inverse-operators.
4. Per $f(x) = 2x + \sin x$ prendiamo $A = 2$, quindi $\beta = \frac12$ e $|f'(x) - 2| = |\cos x| \le 1 = 1/(2\beta)$. Dunque $f$ è una biiezione di $\mathbb{R}$. Per $F(u) = u' + \frac14 \sin u$ prendiamo $A u = u'$, con $\beta \le 2$ come nell'@ex:bder-riccati. Per la @prop:bder-superposition, $DF(u) h - A h = \frac14 \cos(u) h$, e $\lVert \frac14 \cos(u) h \rVert_\infty \le \frac14 \lVert h \rVert_{C^1}$. Quindi $\lVert DF(u) - A \rVert \le \frac14 \le 1/(2\beta)$. Perciò $u' + \frac14 \sin u = c$, $u(0) = 0$ ha esattamente una soluzione per ogni $c \in C[0, 1]$.
:::

::: solution exr:bder-inverse-from-implicit
Sia $F(y, x) = f(x) - y$ sull'insieme aperto $Y \times U$. È di classe $C^1$, $F(f(a), a) = 0$ e $D_2 F(f(a), a) = Df(a)$ è invertibile. Il @thm:bder-implicit-function, con i ruoli di $X$ e $Y$ scambiati, dà gli insiemi aperti $V_0 \ni f(a)$ e $W_0 \ni (f(a), a)$ e un'applicazione $g \colon V_0 \to X$ di classe $C^1$ con $g(f(a)) = a$. Per $(y, x) \in W_0$, l'uguaglianza $f(x) = y$ vale esattamente quando $y \in V_0$ e $x = g(y)$.

Scegliamo insiemi aperti $V_1 \ni f(a)$ e $U_1 \ni a$ con $V_1 \times U_1 \subseteq W_0$. Sia $V_2 = V_1 \cap V_0 \cap g^{-1}(U_1)$ e $U_2 = U_1 \cap f^{-1}(V_2)$. Entrambi sono aperti, poiché $f$ e $g$ sono continue, e contengono $f(a)$ e $a$. Per $y \in V_2$ la coppia $(y, g(y))$ appartiene a $W_0$, quindi $f(g(y)) = y$, e $g(y) \in U_2$. Per $x \in U_2$ la coppia $(f(x), x)$ appartiene a $W_0$, quindi $x = g(f(x))$. Dunque $f$ è una biiezione di $U_2$ su $V_2$, con inversa $g$. Qui $D_1 F = -I$ e $D_2 F = Df$, quindi per l'@eq:bder-implicit-derivative si ha $Dg(y) = Df(g(y))^{-1}$.
:::

::: solution exr:bder-newton-schulz
1. Per l'@eq:bder-inverse-derivative, $Df(B) S = -B^{-1} S B^{-1}$. L'equazione $Df(B) S = -f(B)$ diventa $B^{-1} S B^{-1} = B^{-1} - A$, quindi $S = B - BAB$ e $N(B) = B + S = 2B - BAB$.
2. $I - A(2 B_k - B_k A B_k) = I - 2 A B_k + (A B_k)^2 = (I - A B_k)^2$.
3. Sia $q = \lVert I - A B_0 \rVert < 1$. Per il punto 2, $\lVert I - A B_k \rVert \le q^{2^k}$. Allora $B_k - A^{-1} = -A^{-1}(I - A B_k)$ ha norma al più $\lVert A^{-1} \rVert q^{2^k} \to 0$. Ogni passo usa solo prodotti e somme di operatori, senza inversa.
:::

::: solution exr:bder-bratu-contraction
1. Sia $v = e^u$, che è continua. La funzione $K v$ è di classe $C^2$ con $-(Kv)'' = v$ e valori nulli agli estremi, come si verifica scrivendo $Kv(x) = (1 - x) \int_0^x s v(s) \, ds + x \int_x^1 (1 - s) v(s) \, ds$ e derivando due volte.
2. Per $u \in E$, $\lVert T u \rVert_\infty \le \frac18 \lVert e^u \rVert_\infty \le e^{0.15}/8 = 0.1452 \le 0.15$. Per $u, v \in E$, il teorema di Lagrange dà $|e^{u(x)} - e^{v(x)}| \le e^{0.15} |u(x) - v(x)|$, quindi $\lVert T u - T v \rVert_\infty \le \frac{e^{0.15}}{8} \lVert u - v \rVert_\infty$.
3. L'insieme $E$ è chiuso nello spazio di Banach $C[0, 1]$, quindi per il @thm:cmap-banach esiste esattamente un punto fisso in $E$. La soluzione su griglia con $u(\tfrac12) = 0.1405$ è coerente con ciò, e la soluzione esatta ha $u(\tfrac12) = 0.140539$.
4. Il nucleo $G$ non è negativo, e $e^u \ge 1$ per $u \ge 0$. Quindi $u = K(e^u) \ge K(1) = x(1 - x)/2$.
:::

::: solution exr:bder-operator-exp
1. $\sum \lVert A^k \rVert / k! \le \sum \lVert A \rVert^k / k! = e^{\lVert A \rVert}$, e $L(X)$ è completo (@thm:nsp-bounded-continuous), quindi la serie converge per il @thm:nsp-absolute-series.
2. La potenza $(A + H)^k$ è la somma dei $2^k$ prodotti di $k$ fattori, ciascuno dei quali è $A$ o $H$. I prodotti senza alcun $H$ danno $A^k$, quelli con un solo $H$ danno $P_k(A) H$, e gli altri hanno norma al più il termine corrispondente di $(a + t)^k$. Sommando su $k$ con i pesi $1/k!$ si ottiene un resto di norma al più $e^{a + t} - e^a - t e^a$, che è $o(t)$. La serie $\sum P_k(A)/k!$ converge in $L(L(X))$, poiché $\lVert P_k(A) \rVert \le k a^{k - 1}$.
3. Ciascun termine $A^j H A^m - B^j H B^m$ con $j + m = k - 1$ è una somma telescopica di $j + m$ termini, ciascuno con un fattore $A - B$, quindi la sua norma è al più $(k - 1) R^{k - 2} \lVert A - B \rVert \lVert H \rVert$. Ci sono $k$ termini di questo tipo. Allora $\lVert D\exp(A) - D\exp(B) \rVert \le \sum_k \frac{k(k - 1)}{k!} R^{k - 2} \lVert A - B \rVert = e^R \lVert A - B \rVert$.
4. Per il punto 2, $D\exp(0) = P_1(0) = I$, che è invertibile. Applichiamo il @thm:bder-inverse-function in $0$.
5. Se $AH = HA$, allora $P_k(A) H = k A^{k - 1} H$, e $\sum_{k \ge 1} k A^{k - 1} H / k! = \exp(A) H$. Sia $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ e $H = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$. Poiché $A^2 = 0$, contribuiscono solo $P_1$, $P_2$ e $P_3$, e $D\exp(A) H = H + \frac12 (AH + HA) + \frac16 AHA$. Qui $AH + HA = I$ e $AHA = A$, quindi
$$ D\exp(A) H = \begin{pmatrix} \frac12 & \frac16 \\ 1 & \frac12 \end{pmatrix} \ne \begin{pmatrix} 1 & 0 \\ 1 & 0 \end{pmatrix} = (I + A) H = \exp(A) H . $$
:::

::: solution exr:bder-lyusternik-graves
1. Un $r$ di questo tipo esiste poiché $Df$ è continua in $a$. Notiamo che $\lVert R \rVert > 0$.
2. Per la definizione dell'iterazione, $Df(a)(x_{k+1} - x_k) = Df(a) R (y - f(x_k)) = y - f(x_k)$. Quindi
$$ y - f(x_{k+1}) = y - f(x_k) - (f(x_{k+1}) - f(x_k)) = -\big( f(x_{k+1}) - f(x_k) - Df(a)(x_{k+1} - x_k) \big) . $$
Se $x_k$ e $x_{k+1}$ appartengono a $\bar B(a, r)$, allora l'@eq:bder-mean-value con $T = Df(a)$ dà $\lVert y - f(x_{k+1}) \rVert \le \frac{1}{2 \lVert R \rVert} \lVert x_{k+1} - x_k \rVert \le \frac12 \lVert y - f(x_k) \rVert$.
3. Sia $d = \lVert y - f(a) \rVert$. Per induzione, $\lVert y - f(x_k) \rVert \le 2^{-k} d$ e $\lVert x_{k+1} - x_k \rVert \le \lVert R \rVert 2^{-k} d$. Quindi $\lVert x_k - a \rVert \le 2 \lVert R \rVert d < r$, e tutti gli $x_k$ appartengono alla palla, il che giustifica l'induzione. La successione è di Cauchy, il suo limite $x$ appartiene a $\bar B(a, r)$, e $f(x) = \lim f(x_k) = y$ per continuità.
4. $Df(0) h = -h_3$, con l'inversa destra $R s = (0, 0, -s)$. Quindi l'immagine di ogni palla intorno a $0$ contiene un intervallo intorno a $0$, come mostra anche il fatto che $f(0, 0, -s) = s$. L'applicazione non è iniettiva vicino a $0$: $f$ vale $0$ su tutta la superficie $x_3 = x_1^2 + x_2^2$.
:::

::: solution exr:bder-kantorovich
1. Qui $q'(t) = \gamma t - 1 < 0$ per $t < 1/\gamma$, $q(0) = \eta \ge 0$, e $t^* \le 1/\gamma$. Sia $0 \le t_k \le t^*$, con $t_k < 1/\gamma$. Allora $q(t_k) \ge 0$, quindi $t_{k+1} \ge t_k$. Per la convessità $0 = q(t^*) \ge q(t_k) + q'(t_k)(t^* - t_k)$, e dividendo per $q'(t_k) < 0$ si ottiene $t_{k+1} \le t^*$. Dunque $(t_k)$ cresce ed è limitata da $t^*$. Il suo limite $s$ soddisfa $q(s) = 0$ per continuità e $s \le t^*$, quindi $s = t^*$. (Per $h = \frac12$ la disuguaglianza $t_k < 1/\gamma$ vale poiché $t_k < t^*$, per il punto 4.)
2. Per $k = 0$ valgono entrambe le stime, poiché $\lVert x_1 - x_0 \rVert = \eta = t_1$. Supponiamo che valgano fino a $k$. Allora $\lVert x_{k+1} - x_0 \rVert \le t_{k+1} < t^*$ e $\lVert Df(x_{k+1}) - Df(x_0) \rVert \le L t_{k+1}$, quindi per la @prop:bder-inverse-operators si ha $\lVert Df(x_{k+1})^{-1} \rVert \le \beta/(1 - \gamma t_{k+1})$. Poiché $f(x_k) + Df(x_k)(x_{k+1} - x_k) = 0$, la forma più forte della disuguaglianza del valor medio dà $\lVert f(x_{k+1}) \rVert \le \frac12 L (t_{k+1} - t_k)^2$. Per il polinomio $q$, di secondo grado, lo stesso passaggio di Taylor è esatto: $q(t_{k+1}) = \frac12 \gamma (t_{k+1} - t_k)^2$. Dunque
$$ \lVert x_{k+2} - x_{k+1} \rVert \le \frac{\beta}{1 - \gamma t_{k+1}} \cdot \frac{L}{2} (t_{k+1} - t_k)^2 = \frac{q(t_{k+1})}{-q'(t_{k+1})} = t_{k+2} - t_{k+1} . $$
Per la forma più forte della disuguaglianza del valor medio, applichiamo il ragionamento del @lem:bder-mean-value-curve all'insieme dei $t$ tali che $\lVert \varphi(s) - \varphi(0) \rVert \le \psi(s) - \psi(0) + \varepsilon s + \varepsilon$ per $s \le t$, con $\varphi(t) = f(x + t d) - t Df(x) d$ e $\psi(t) = \frac12 L t^2 \lVert d \rVert^2$.
3. La stima $\lVert x_{k+1} - x_k \rVert \le t_{k+1} - t_k$ fa di $(x_k)$ una successione di Cauchy, poiché $(t_k)$ converge. Il suo limite $p$ soddisfa $\lVert p - x_0 \rVert \le t^*$, e $\lVert f(x_{k+1}) \rVert \le \frac12 L (t_{k+1} - t_k)^2 \to 0$ dà $f(p) = 0$.
4. Per $h = \frac12$, $q(t) = \frac{\gamma}{2} (t - 1/\gamma)^2$, con la radice doppia $t^* = 1/\gamma$. Il passo di Newton per questo polinomio è $t_{k+1} - t^* = \frac12 (t_k - t^*)$, quindi $t^* - t_k = 2^{-k} t^*$.
:::
