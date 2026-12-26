---
title: Soluzioni
source: content/N8-fourier-analysis/12-applications-to-differential-equations/solutions.md
source_hash: "6d4e8dc0"
translator: agent
reviewed_by: ""
---

## Controlla se hai capito

::: answer chk:fpde-examples
1. Il fattore è $e^{t (2\pi i \xi)^3} = e^{-8\pi^3 i \xi^3 t}$, con valore assoluto $1$.
2. Il fattore dell'equazione di Schrödinger ha valore assoluto $1$ per ogni $\xi$. I fattori del calore e del semipiano tendono a $0$. Per il coseno non vale né l'una né l'altra cosa.
3. $\hat u_t = -(1 + 4\pi^2 |\xi|^2) \hat u$, quindi $\hat u = e^{-t} e^{-4\pi^2 t|\xi|^2} \hat f$ e $u(\cdot, t) = e^{-t} K_t * f$.
:::

::: answer chk:fpde-heat
1. $K_t * K_1 = K_{t + 1}$ per la @prop:fpde-heat-good-kernel.
2. $u_t = 2 = u_{xx}$ e $u(x, 0) = x^2$. La crescita è polinomiale in $x$, uniformemente per $0 \le t \le T$, quindi la @prop:fpde-heat-uniqueness dà $u(\cdot, t) = K_t * f$.
3. $K_t = K_t * \delta \to \delta$ in $\mathcal{S}'(\mathbb{R}^n)$. Non è convergenza in $L^1$. Un limite $h$ in $L^1$ sarebbe $0$ quasi ovunque, poiché $K_t(x) \to 0$ per $x \ne 0$, ma $\lVert K_t \rVert_1 = 1$.
:::

::: answer chk:fpde-wave
1. $u(0, t) = \frac12 \int_{-t}^t g$, che vale $t$ per $t \le 1$ e $1$ per $t \ge 1$.
2. Intorno a $\xi = 0$ è vicina a $2\pi t|\xi|$, che non ha derivata in $0$. Una funzione a crescita temperata ha derivate di ogni ordine.
3. $\lVert \hat u(t) \rVert_2 = \lVert C_t \hat f \rVert_2 \le \lVert \hat f \rVert_2$. Per $t \ne 0$ vale $|C_t| < 1$ quasi ovunque, quindi l'uguaglianza vale solo per $f = 0$.
:::

::: answer chk:fpde-half-plane
1. $u(x, y) = e^{-y} \cos x$. È armonica, limitata e ha i valori giusti, ed esiste una sola funzione con queste proprietà.
2. Sia $u$ estesa ponendo $u(x, -y) = -u(x, y)$. L'estensione è armonica su $\mathbb{R}^2$ e $|u| \le |y|$. Quindi è un polinomio (@exr:tdis-liouville) di grado al più $1$ che si annulla per $y = 0$. Quindi $u = cy$ con $0 \le c \le 1$.
3. Sono uguali, perché le trasformate $e^{-2\pi y|\xi|} \mathcal{F} f$ e $-i \operatorname{sgn}(\xi) e^{-2\pi y|\xi|} \mathcal{F} f$ hanno lo stesso valore assoluto quasi ovunque.
:::

::: answer chk:fpde-multipliers
1. La traslazione $u \mapsto u(\cdot + h)$.
2. Il fattore $1 - 4\pi^2|\xi|^2$ si annulla sulla sfera $|\xi| = \frac{1}{2\pi}$. Per esempio $u(x) = \cos x_1$.
3. $\hat \delta = 1$, e $\int (1 + |\xi|^2)^s \, d\xi < \infty$ su $\mathbb{R}^3$ esattamente per $s < -\frac32$. Quindi $\delta \in H^s$ per questi valori di $s$, e la soluzione $\frac{e^{-|x|}}{4\pi|x|}$ di $u - \Delta u = \delta$ sta in $H^s$ per $s < \frac12$.
:::

::: answer chk:fpde-schrodinger
1. $u(x, t) = e^{2\pi i k x - 4\pi^2 i k^2 t} = e^{2\pi i k (x - 2\pi k t)}$. La velocità è $2\pi k$, la metà della velocità $4\pi k$ del pacchetto.
2. La stessa equazione. Per $v(x, t) = \overline{u(x, -t)}$ vale $i v_t(x, t) = -i \, \overline{u_t(x, -t)} = \overline{(i u_t)(x, -t)} = -\overline{\Delta u(x, -t)} = -\Delta v(x, t)$.
3. No, poiché $\lVert u(t) \rVert_2 = \lVert f \rVert_2 > 0$ per ogni $t$.
:::

::: answer chk:fpde-link-n4
1. I termini sono $(a_k \cos k\pi t + b_k \sin k\pi t) \sin k\pi x$, e ciascuno ha periodo $2$ in $t$.
2. $e^{-4\pi^2 t \xi^2}$, letta in $\xi = \frac k2$ per $k = 1, 2, \dots$.
:::

## Soluzioni

::: solution exr:fpde-gaussian
La trasformata di $e^{-\pi x^2}$ è $e^{-\pi \xi^2}$, quindi $\hat u(\xi, t) = e^{-\pi(1 + 4\pi t) \xi^2}$ e
$$ u(x, t) = \frac{1}{\sqrt{1 + 4\pi t}} \, e^{-\pi x^2/(1 + 4\pi t)} . $$
L'altezza è $(1 + 4\pi t)^{-1/2}$ e l'area è $\hat u(0, t) = 1$.
:::

::: solution exr:fpde-standing
$u(x, t) = \frac12 \big( \sin(x + t) + \sin(x - t) \big) = \sin x \cos t$. I punti $x = k\pi$ con $k \in \mathbb{Z}$ non si muovono mai. Due onde in versi opposti formano un'onda stazionaria.
:::

::: solution exr:fpde-hyperbolic
Il moltiplicatore è $(2\pi i \xi_1)^2 - (2\pi i \xi_2)^2 = -4\pi^2 (\xi_1^2 - \xi_2^2)$. Si annulla sulle due rette $\xi_1 = \pm \xi_2$. Quindi non si può dividere senza problemi, e l'operatore non è ellittico.
:::

::: solution exr:fpde-moments
La funzione $x_j K_t$ è dispari in $x_j$ ed integrabile, quindi il suo integrale è $0$. Per l'@eq:ftr-gauss-kernel, $\hat K_t(\xi) = e^{-4\pi^2 t|\xi|^2}$, e $\int (-2\pi i x_j)^2 K_t(x) \, dx = \partial_j^2 \hat K_t(0) = -8\pi^2 t$. Quindi $\int x_j^2 K_t = 2t$, e la somma su $j$ è $2nt$. La radice quadrata del quadrato medio della distanza è $\sqrt{2nt}$, che cresce come $\sqrt t$.
:::

::: solution exr:fpde-one-wave
La formula di d'Alembert dà $\frac12 \big( f(x + t) + f(x - t) \big) + \frac12 \big( f(x + t) - f(x - t) \big) = f(x + t)$. Qui $u_t = u_x = f'(x + t)$. Quindi $\frac12 \int |u_t|^2 = \frac12 \int |u_x|^2$, e le due parti sono uguali e costanti.
:::

::: solution exr:fpde-plane-box
1. Vale $u(x, y) = \frac1\pi \int_{-1}^{1} \frac{y \, ds}{(x - s)^2 + y^2} = \frac1\pi \Big( \arctan \frac{x + 1}{y} - \arctan \frac{x - 1}{y} \Big)$. Quindi $u(0, 1) = \frac2\pi \arctan 1 = \frac12$.
2. $u(1, y) = \frac1\pi \arctan \frac2y \to \frac12$, la media dei due lati del salto.
:::

::: solution exr:fpde-double-pole
La trasformata di $e^{-|x|}$ è $\frac{2}{1 + 4\pi^2 \xi^2}$, quindi $\hat u = \frac12 \big( \frac{2}{1 + 4\pi^2 \xi^2} \big)^2$. Quindi $u$ è la metà della convoluzione di $e^{-|x|}$ con se stessa. Per $x \ge 0$ l'integrale di $e^{-|x - y| - |y|}$ su $y < 0$, su $0 \le y \le x$ e su $y > x$ vale $\frac12 e^{-x}$, $x e^{-x}$ e $\frac12 e^{-x}$. Quindi
$$ u(x) = \frac12 (1 + |x|) \, e^{-|x|} . $$
È l'unica soluzione in $\mathcal{S}'(\mathbb{R})$ per il @thm:fpde-elliptic. Per $x > 0$ vale $u' = -\frac12 x e^{-x}$ e $u'' = \frac12 (x - 1) e^{-x}$, e $u'' = u - e^{-|x|}$ è continua. Ma $u'''$ ha un salto in $0$, quindi $u$ è di classe $C^2$ ma non di classe $C^3$.
:::

::: solution exr:fpde-multiplier-norm
Il teorema di Plancherel dà $\lVert T_m f \rVert_2 = \lVert m \mathcal{F} f \rVert_2 \le \lVert m \rVert_\infty \lVert f \rVert_2$. Sia $0 \le c < \lVert m \rVert_\infty$. L'insieme dove $|m| > c$ ha misura positiva, quindi contiene un insieme $A$ con $0 < |A| < \infty$. Per $f = \mathcal{F}^{-1} \mathbf{1}_A$ ottieni $\lVert T_m f \rVert_2 \ge c \lVert f \rVert_2$. Quindi la norma è $\lVert m \rVert_\infty$.

Se $|m| = 1$ quasi ovunque, allora $T_m$ conserva la norma e ha inversa $T_{\bar m}$, quindi è unitario. Viceversa, sia $T_m$ unitario. Allora $\int (|m|^2 - 1) |\mathcal{F} f|^2 = 0$ per ogni $f$. Con $\mathcal{F} f = \mathbf{1}_A$ per ogni $A$ di misura finita ottieni $|m| = 1$ quasi ovunque.
:::

::: solution exr:fpde-backward
$u_k(x, t) = e^{-k} e^{-4\pi^2 k^2 t} \cos(2\pi k x)$ risolve l'equazione e per $t = 0$ vale $f_k$. È l'unica soluzione limitata. Per la @prop:fpde-heat-uniqueness, a partire dal tempo $-1$, una soluzione $u$ di questo tipo soddisfa $f_k = K_1 * u(\cdot, -1)$. Quindi $\hat f_k = e^{-4\pi^2 \xi^2} \hat u(\cdot, -1)$ determina $u(\cdot, -1)$, e quindi tutti i valori successivi.

La derivata di ordine $j$ di $f_k$ è in modulo al più $(2\pi k)^j e^{-k} \to 0$. Per $t < 0$ vale $\sup_x |u_k(x, t)| = e^{4\pi^2 k^2 |t| - k} \to \infty$. Quindi la soluzione all'indietro nel tempo non dipende in modo continuo dai dati.
:::

::: solution exr:fpde-large-time
Vale $(K_t * f - M K_t)(x) = \int \big( K_t(x - y) - K_t(x) \big) f(y) \, dy$. Il teorema di Tonelli e il cambio di scala $x = \sqrt t \, z$ danno
$$ \lVert K_t * f - M K_t \rVert_1 \le \int |f(y)| \, \big\lVert K_1( \cdot - y/\sqrt t) - K_1 \big\rVert_1 \, dy . $$
Per $t \to \infty$ la norma nell'integrale tende a $0$ per ogni $y$ (@prop:lsp-translation), ed è al più $2$. La convergenza dominata dà la tesi. Se due dati hanno lo stesso integrale, allora la differenza delle loro soluzioni tende a $0$ in $L^1$: resta solo il ricordo della quantità totale $M$.
:::

::: solution exr:fpde-plane-growth
Possiamo supporre $u$ reale e $a \ge 0$. Per il @thm:harm-schwarz-reflection la funzione $u$ si estende a una funzione armonica su $\mathbb{R}^2$ con $u(x, -y) = -u(x, y)$. Soddisfa $|u(x, y)| \le C (1 + |x| + |y|)^a$, quindi è una distribuzione temperata con $\Delta u = 0$. Per l'@exr:tdis-liouville è un polinomio. Un polinomio che cresce più lentamente della potenza $1$ su ogni retta è costante. La costante è $u(0, 0) = 0$. La funzione $u = y$ mostra che $a = 1$ non è ammesso.
:::

::: solution exr:fpde-poisson-regularity
Sia $f = -\Delta u$, quindi $4\pi^2|\xi|^2 \hat u = \hat f$. Per $|\xi| \ge 1$ vale $1 + |\xi|^2 \le 2|\xi|^2$, quindi
$$ (1 + |\xi|^2)^{s + 2} |\hat u|^2 \le 4 |\xi|^4 (1 + |\xi|^2)^s |\hat u|^2 = \frac{4}{(2\pi)^4} (1 + |\xi|^2)^s |\hat f|^2 , $$
che è integrabile. Per $|\xi| \le 1$ il peso $(1 + |\xi|^2)^{s + 2}$ è limitato, e $|\hat u|^2$ è integrabile. Quindi $u \in H^{s + 2}(\mathbb{R}^n)$.

Per $u = 1$ vale $\Delta u = 0$, che sta in ogni $H^s$, ma $\hat u = \delta$ non è una funzione. Quindi $u$ non sta in nessun $H^s$.
:::

::: solution exr:fpde-decay
1. Per $p = \infty$ è la @prop:fpde-dispersion, e per $p = 2$ è il @thm:fpde-schrodinger. Per $2 < p < \infty$,
$$ \lVert u(t) \rVert_p^p = \int |u|^{p - 2} |u|^2 \, dx \le \lVert u(t) \rVert_\infty^{p - 2} \, \lVert u(t) \rVert_2^2 \le \big( (4\pi|t|)^{-n/2} \lVert f \rVert_1 \big)^{p - 2} \, \lVert f \rVert_2^2 . $$
La radice $p$-esima dà la tesi, poiché $\frac n2 \cdot \frac{p - 2}{p} = n \big( \frac12 - \frac1p \big)$.
2. Sia $\varepsilon > 0$, e scegli $h \in \mathcal{S}(\mathbb{R}^n)$ con $\lVert f - h \rVert_2 \le \varepsilon$. Sia $v$ la soluzione con dati $h$. L'integrale di $|v(\cdot, t)|^2$ sulla palla di raggio $R$ è al più il suo volume moltiplicato per $(4\pi|t|)^{-n} \lVert h \rVert_1^2$, e questo tende a $0$. Per la parte 3 del @thm:fpde-schrodinger, $\lVert u(t) - v(t) \rVert_2 = \lVert f - h \rVert_2 \le \varepsilon$. Quindi la norma di $u(t)$ in $L^2$ sulla palla è al più $2\varepsilon$ per $|t|$ grande.
:::

::: solution exr:fpde-kirchhoff
Sia $\rho = |\xi|$. La media non cambia per rotazioni, quindi possiamo prendere $\xi = \rho e_3$. Per un punto della sfera con angolo $\theta$ rispetto all'asse $x_3$, $y \cdot \xi = t\rho \cos\theta$. La media è
$$ \frac12 \int_0^\pi e^{2\pi i t \rho \cos\theta} \sin\theta \, d\theta = \frac12 \int_{-1}^1 e^{2\pi i t \rho s} \, ds = \frac{\sin(2\pi t \rho)}{2\pi t \rho} . $$
Per inversione $g(x + y) = \int \hat g(\xi) \, e^{2\pi i x \cdot \xi} e^{2\pi i y \cdot \xi} \, d\xi$. Prendi la media su $|y| = t$ e usa il teorema di Fubini:
$$ t \, M_t g(x) = \int \hat g(\xi) \, \frac{\sin(2\pi t|\xi|)}{2\pi|\xi|} \, e^{2\pi i x \cdot \xi} \, d\xi = \int S_t \, \hat g \, e^{2\pi i x \cdot \xi} \, d\xi . $$
Questa è la parte della soluzione del @thm:fpde-wave dovuta a $g$. La stessa formula vale per $f$. Poiché $\partial_t S_t = C_t$, derivando in $t$ sotto il segno di integrale ottieni $\partial_t \big( t \, M_t f(x) \big) = \int C_t \hat f \, e^{2\pi i x \cdot \xi} \, d\xi$, la parte dovuta a $f$.
:::

::: solution exr:fpde-fourier-line
La sostituzione $y = x + 2\sqrt t \, q$ trasforma l'integrale in $\int K_t(x - y) f(y) \, dy$, dove $K_t(x - y) |f(y)| \le \frac{A}{\sqrt{4\pi t}} e^{ay^2 - (x - y)^2/(4t)}$. Per $\tau \le t \le b$ con $0 < \tau < b < \frac{1}{4a}$ e per $|x| \le R$, l'esponente è al più $-cy^2 + \frac{R}{2\tau} |y|$ con $c = \frac{1}{4b} - a > 0$. Quindi l'integrale converge.

Sia $(x, t)$ contenuto in un compatto di $\mathbb{R} \times (0, \frac{1}{4a})$. Ogni derivata di $K_t(x - y)$ rispetto a $x$ e $t$ è $K_t(x - y)$ moltiplicato per un polinomio in $y$ a coefficienti limitati. Quindi tutte le derivate possono essere portate sotto il segno di integrale, e $u_t = u_{xx}$ segue dall'equazione soddisfatta da $K_t$.

Per il limite si usa la prima forma. Se $|x - x_0| \le 1$ e $t \le \frac{1}{32a}$, allora $(x + 2\sqrt t \, q)^2 \le 2x^2 + 8tq^2$. Quindi la funzione integranda è al più $A e^{2ax^2} e^{8atq^2 - q^2} \le C e^{-3q^2/4}$. Tende a $f(x_0) e^{-q^2}$ per ogni $q$ per $(x, t) \to (x_0, 0)$. La convergenza dominata dà $u(x, t) \to f(x_0) \frac{1}{\sqrt\pi} \int e^{-q^2} \, dq = f(x_0)$.

La limitazione sul tempo è la migliore possibile. Per $f(x) = e^{ax^2}$ l'integrale in $x = 0$ è $\frac{1}{\sqrt\pi} \int e^{(4at - 1)q^2} \, dq = (1 - 4at)^{-1/2}$. Tende a $\infty$ per $t \to \frac{1}{4a}$, e diverge per $t \ge \frac{1}{4a}$.
:::

::: solution exr:fpde-tychonoff
Stimiamo $g^{(k)}$, mostriamo che tutte le serie derivate convergono uniformemente sui compatti, e confrontiamo i termini.

*La stima.* La funzione $e^{-1/z^2}$ è olomorfa per $z \ne 0$. Per $|\zeta| \le \theta$ con $\theta \in (0, 1)$ piccolo e fissato vale $\operatorname{Re} (1 + \zeta)^{-2} \ge \frac12$ per continuità. Quindi per $t > 0$ e $|z - t| \le \theta t$ ottieni $|e^{-1/z^2}| \le e^{-1/(2t^2)}$. La stima di Cauchy sulla circonferenza di raggio $\theta t$ dà $|g^{(k)}(t)| \le \frac{k!}{(\theta t)^k} e^{-1/(2t^2)}$. In particolare ogni $g^{(k)}(t)$ tende a $0$ per $t \to 0$ da destra. Quindi $g$ ha derivate di ogni ordine su $\mathbb{R}$, e sono $0$ per $t \le 0$.

*Convergenza.* Poiché $k! \, k! \le (2k)!$, per $t > 0$
$$ \sum_{k \ge 0} \frac{|g^{(k)}(t)|}{(2k)!} \, x^{2k} \le e^{-1/(2t^2)} \sum_{k \ge 0} \frac{1}{k!} \Big( \frac{x^2}{\theta t} \Big)^k = \exp\Big( \frac{x^2}{\theta t} - \frac{1}{2t^2} \Big) . $$
Sia $|x| \le R$. Il secondo membro tende a $0$ per $t \to 0$, quindi i termini con $t$ piccolo danno un contributo trascurabile. Per $t \ge \tau > 0$ i termini sono al più $\frac{1}{k!} \big( \frac{R^2}{\theta \tau} \big)^k$. Quindi la serie converge uniformemente per $|x| \le R$, $t \in \mathbb{R}$. Una derivata di ordine $j$ in $t$ e $i$ in $x$ ha termini $\frac{g^{(k + j)}(t)}{(2k - i)!} x^{2k - i}$. Vale $(k + j)! \le j! \, 2^{k + j} k!$, e $\frac{(2k)!}{(2k - i)!} \le (2k)^i \le C_i 2^k$. Quindi sostituendo $x^2$ con $R_1^2$, dove $R_1 = \max(R, 1)$, questi termini sono al più
$$ C \, \frac{1}{(\theta t)^j} \, \frac{1}{k!} \Big( \frac{4 R_1^2}{\theta t} \Big)^k e^{-1/(2t^2)} , $$
e vale lo stesso ragionamento. Quindi $u$ ha derivate di ogni ordine su $\mathbb{R}^2$, e sono le somme dei termini derivati.

*L'equazione.* Ottieni
$$ u_{xx} = \sum_{k \ge 1} \frac{g^{(k)}(t)}{(2k - 2)!} \, x^{2k - 2} = \sum_{k \ge 0} \frac{g^{(k + 1)}(t)}{(2k)!} \, x^{2k} = u_t . $$
Per $t \le 0$ tutti i termini sono $0$. Per $t > 0$ vale $u(0, t) = g(t) = e^{-1/t^2} \ne 0$.
:::

::: solution exr:fpde-heat-compute
La soluzione esatta in $t = 1$ è $u(x) = w^{-1/2} e^{-\pi x^2/w}$ con $w = 1 + 4\pi$. Gli errori massimi sono $6.7 \cdot 10^{-3}$ per $L = 8$, $9.9 \cdot 10^{-8}$ per $L = 16$ e circa $10^{-15}$ per $L = 24$, pari alla grandezza degli errori di arrotondamento.

Il programma trova la soluzione i cui dati hanno periodo $L$ e coincidono con $f$ sull'intervallo. Qui $f$ è al più $e^{-16\pi} < 10^{-21}$ fuori dall'intervallo, quindi questi dati sono $\sum_m f(x + mL)$ a meno degli arrotondamenti, e la soluzione è $\sum_m u(x + mL)$. Quindi l'errore in $x$ è la somma su $m \ne 0$. È massimo all'estremo $x = -\frac L2$, dove la copia vicina aggiunge $u(\frac L2)$. Per $L = 8$ questo vale $w^{-1/2} e^{-16\pi/w} = 6.7 \cdot 10^{-3}$, e per $L = 16$ vale $w^{-1/2} e^{-64\pi/w} = 9.9 \cdot 10^{-8}$. Più campioni con lo stesso $L$ non aiutano.
:::

::: solution exr:fpde-lean
```lean
import Mathlib.Analysis.Distribution.FourierMultiplier

open SchwartzMap Laplacian Real

example (n : ℕ) (f : 𝓢(EuclideanSpace ℝ (Fin n), ℂ)) :
    Δ f = -(2 * π) ^ 2 • fourierMultiplierCLM ℂ (‖·‖ ^ 2) f :=
  laplacian_eq_fourierMultiplierCLM f
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
