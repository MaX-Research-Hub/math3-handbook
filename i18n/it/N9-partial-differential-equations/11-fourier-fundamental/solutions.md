---
title: Soluzioni
source: content/N9-partial-differential-equations/11-fourier-fundamental/solutions.md
source_hash: "f1a64725"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pfs-opening
1. Il simbolo è $4\pi^2|\xi|^2 + q$. Non ha zeri reali se e solo se $q > 0$. Per $q = 0$ si annulla in $0$, e per $q < 0$ su una sfera.
2. $u(x) = \int_0^\pi \sin(x - y) \, dy = \cos(x - \pi) - \cos x = -2\cos x$.
3. $\frac13 E$, e la distribuzione riflessa $E(-x)$.
:::

::: answer chk:pfs-heat
1. $E(x, t) = K_{\kappa t}(x)$ per $t > 0$ e $0$ per $t \le 0$. La trasformata in $x$ è $e^{-4\pi^2\kappa t|\xi|^2}$.
2. $E(x, -t)$, poiché la riflessione in $t$ trasforma $\partial_t$ in $-\partial_t$.
3. Solo in $(0, 0)$. Vicino a $(x, 0)$ con $x \ne 0$ i valori $K_t(x)$ tendono a $0$ per $t \to 0$. In $(0, 0)$ vale $K_t(0) \to \infty$.
:::

::: answer chk:pfs-wave
1. Solo per $n = 1$. Per $n = 2$ la densità non è limitata sul bordo, e per $n = 3$ non esiste densità.
2. $\int_{\mathbb{R}^3} \frac{\varphi(x - y)}{4\pi|y|} \, dy = (\Phi * \varphi)(x)$. Questo è il potenziale newtoniano, la soluzione stazionaria di $-\Delta u = \varphi$.
3. $D = F(x - t)$ con $F = \mathbf{1}_{(0, \infty)}$. Con le variabili $p = x - t$ e $q = x + t$ vale $\Box\varphi = -4\varphi_{pq}$, e l'integrale di $\varphi_{pq}$ rispetto a $q$ è $0$ per ogni $p$. Quindi $\Box D = 0$. Ma $D$ non è $0$ su $\{ t < 0 \}$, e la proposizione non si applica.
:::

::: answer chk:pfs-helmholtz
1. Il segno. La funzione $\Phi$ appartiene a $-\Delta$, quindi $\Delta\Phi = -\delta$.
2. È la media di $E_k$ e $\overline{E_k}$, quindi $-\Delta u - k^2 u = \delta$. Non è uscente, poiché contiene l'onda entrante $\overline{E_k}$.
3. Per $k = 0$ l'integrale $J$ non dà più una maggiorazione di $I$. La condizione è $r\partial_r u \to 0$. La funzione $r\partial_r u = x \cdot \nabla u$ è armonica anche lei, quindi è $0$ per il principio del massimo, e $u$ è costante. Tutte le costanti soddisfano la condizione.
:::

::: answer chk:pfs-malgrange
1. Qui $a_0 = 1$, il prodotto vuoto, e il quoziente è la costante $\bar c/c$ con $T_0 = \frac{\bar c}{c} \delta$. Quindi $E = \frac{1}{\bar c} \cdot \frac{\bar c}{c} \, \delta = \frac1c \delta$.
2. No. La parte principale è $P_2(z, z_{n+1}) = z_{n+1}^2 - \sum_l z_l^2$, e $P_2(e_1, 1) = 0$. Puoi prendere $\eta = (0, 1)$.
3. Nel simbolo: per coefficienti che dipendono da $x$ la trasformata non trasforma $P$ in un prodotto. Inoltre $\overline P(2\lambda\eta - \partial)\delta$ avrebbe coefficienti che dipendono da $x$.
:::

::: answer chk:pfs-regularity
1. Sì. $H(x) \sin x$ è una soluzione fondamentale liscia lontano da $0$. Non è liscia in $0$, ma lì non è liscio nemmeno il secondo membro $\delta$.
2. Sì. $E_k$ è una soluzione fondamentale di $-\Delta - k^2$ ed è liscia lontano da $0$.
3. No. Su un aperto che interseca $t = 0$ la distribuzione $u_t - \Delta u$ non è $0$: è $\varphi \mapsto \int \varphi(x, 0) \, dx$.
:::

::: answer chk:pfs-dispersion
1. $(-i\omega)^2 + (ik)^4 = 0$, quindi $\omega = \pm k^2$. La velocità di fase è $\pm k$ e la velocità di gruppo $\pm 2k$.
2. Per $1 - 3k^2 < 0$, cioè $|k| > \frac{1}{\sqrt3}$.
3. $\frac{k}{\omega} \to 0$ per $k \to 0$, e $\big| \frac k\omega \big| \to 1$ per $|k| \to \infty$. Le onde corte si propagano quasi come la luce.
:::

::: answer chk:pfs-computing
1. $\alpha = e^{-ickt}$ e $\beta = 0$. Il fattore è un numero complesso, mentre il programma ha fattori reali.
2. $\ell \ge 20 + 1 + 3 = 24$.
3. Non fa nessun passo in $t$. Ogni coefficiente è moltiplicato per il fattore esatto al tempo $t$, quindi gli errori non si accumulano.
:::

## Esercizi

::: solution exr:pfs-symbols
$\frac{d}{dx} + 2$ ha simbolo $2\pi i\xi + 2$ senza zeri reali. $\Delta^2$ ha $16\pi^4|\xi|^4$ con lo zero $0$. $\partial_x\partial_y$ ha $-4\pi^2\xi_1\xi_2$, che si annulla sui due assi. $\partial_x + i\partial_y$ ha $2\pi i(\xi_1 + i\xi_2)$ con lo zero $0$. $i\partial_t + \Delta$ ha $-2\pi\tau - 4\pi^2|\xi|^2$, che si annulla sul paraboloide $\tau = -2\pi|\xi|^2$. $\partial_t^2 - \Delta + \mu^2$ ha $-4\pi^2\tau^2 + 4\pi^2|\xi|^2 + \mu^2$, che si annulla sull'iperboloide $\tau^2 = |\xi|^2 + \frac{\mu^2}{4\pi^2}$.
:::

::: solution exr:pfs-first-order
Sia $E = H(x)e^{-ax}$. Allora $E' = \delta - aE$, poiché $e^0 = 1$. L'altra è $E - e^{-ax} = -H(-x)e^{-ax}$. La prima è temperata se e solo se $a \ge 0$, e la seconda se e solo se $a \le 0$.
:::

::: solution exr:pfs-third-order
$-i\omega + (ik)^3 = 0$ dà $\omega = -k^3$. La velocità di fase è $-k^2$ e la velocità di gruppo $-3k^2$. Tutti i pacchetti si muovono verso sinistra, e le onde corte sono più veloci.
:::

::: solution exr:pfs-heat-semigroup
Per il @thm:ftr-gaussian $\hat K_t(\xi) = e^{-4\pi^2 t|\xi|^2}$. Per $\xi = 0$ ottieni $\int K_t \, dx = 1$. La trasformata di $K_s * K_t$ è $\hat K_s \hat K_t = e^{-4\pi^2(s + t)|\xi|^2} = \hat K_{s+t}$ (@thm:ftr-convolution). Entrambe le funzioni sono integrabili e continue, quindi sono uguali per inversione.
:::

::: solution exr:pfs-exponential
Per $E = -\frac{1}{2a} e^{-a|x|}$ vale $E' = \frac12 e^{-a|x|}$ per $x > 0$ e $E' = -\frac12 e^{-a|x|}$ per $x < 0$. Il salto di $E'$ in $0$ è $1$, quindi $E'' = \delta - \frac a2 e^{-a|x|} = \delta + a^2 E$. L'altra è $H(x) \frac{\sinh ax}{a}$, con valore $0$ e pendenza $1$ in $0+$. La seconda meno la prima è $\frac{e^{ax}}{2a}$ su entrambi i lati di $0$. Soddisfa $u'' = a^2 u$.

Non esiste un'altra soluzione che tenda a $0$ a entrambe le estremità, poiché $c_1 e^{ax} + c_2 e^{-ax}$ lo fa solo per $c_1 = c_2 = 0$.
:::

::: solution exr:pfs-heat-proof
Sia $\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ e sia $\hat\varphi(\xi, t)$ la sua trasformata in $x$. Insieme alla sua derivata in $t$ decresce più in fretta di ogni potenza di $|\xi|$, uniformemente in $t$. Scrivi $\varphi$ con la formula di inversione e usa $\hat K_t(-\xi) = \hat K_t(\xi)$. Ottieni $\int K_t(x) \varphi(x, t) \, dx = \int e^{-4\pi^2 t|\xi|^2} \hat\varphi(\xi, t) \, d\xi$ per $t > 0$. La funzione $-\varphi_t - \Delta\varphi$ ha trasformata $-\hat\varphi_t + 4\pi^2|\xi|^2 \hat\varphi$. Per il teorema di Fubini
$$ \langle E, -\varphi_t - \Delta\varphi \rangle = \int_{\mathbb{R}^n} \int_0^\infty e^{-4\pi^2 t|\xi|^2} \big( -\hat\varphi_t + 4\pi^2|\xi|^2 \hat\varphi \big) \, dt \, d\xi . $$
La funzione integranda interna è $-\frac{\partial}{\partial t} \big( e^{-4\pi^2 t|\xi|^2} \hat\varphi \big)$, e $\hat\varphi = 0$ per $t$ grande. Quindi l'integrale interno è $\hat\varphi(\xi, 0)$, e il risultato è $\int \hat\varphi(\xi, 0) \, d\xi = \varphi(0, 0)$.
:::

::: solution exr:pfs-complex
$E$ è localmente integrabile, poiché $|E| = \frac{1}{2\pi r}$. Sia $\varphi$ una funzione test. Il trasposto di $L = \partial_x + i\partial_y$ è $-L$. In coordinate polari $x + iy = re^{i\theta}$ e $L = e^{i\theta} \big( \partial_r + \frac ir \partial_\theta \big)$. Quindi
$$ \langle LE, \varphi \rangle = -\lim_{\varepsilon \to 0} \int_\varepsilon^\infty \int_0^{2\pi} \frac{e^{-i\theta}}{2\pi r} \, e^{i\theta} \Big( \varphi_r + \frac ir \varphi_\theta \Big) r \, d\theta \, dr . $$
L'integrale di $\varphi_\theta$ su una circonferenza è $0$. L'integrale di $\varphi_r$ su $r > \varepsilon$ è $-\varphi$ al raggio $\varepsilon$. Quindi ottieni la media di $\varphi$ sulla circonferenza di raggio $\varepsilon$, che tende a $\varphi(0)$.
:::

::: solution exr:pfs-difference
1. $P(\partial)(E_1 - E_2) = \delta - \delta = 0$, e $P(\partial)(E + u) = \delta$ se $P(\partial)u = 0$. La funzione $xH(x)$ è una soluzione fondamentale di $\frac{d^2}{dx^2}$, poiché la sua derivata è $H$. Una distribuzione con $u'' = 0$ è $a + bx$. Quindi tutte hanno la forma $xH(x) + a + bx$, e $\frac12|x|$ è quella con $a = 0$, $b = -\frac12$.
2. Sia $D$ la differenza di due soluzioni fondamentali in avanti temperate. Allora $(2\pi i\tau + 4\pi^2|\xi|^2)\hat D = 0$. Il fattore è regolare e si annulla solo in $(0, 0)$. Una funzione test $\chi$ con supporto lontano da $(0, 0)$ è questo fattore moltiplicato per un'altra funzione test, quindi $\hat D(\chi) = 0$. Quindi il supporto di $\hat D$ è vuoto oppure l'origine. Per la @prop:lcvx-point-support $\hat D$ è una somma finita di derivate di $\delta$, e $D$ è un polinomio. Poiché $D = 0$ per $t < 0$, è il polinomio nullo.
:::

::: solution exr:pfs-tensor
$E_1(x)E_2(y)$ è localmente integrabile. Per una funzione test $\varphi(x, y)$ e per $x$ fissato la funzione $y \mapsto P_1(-\partial_x)\varphi(x, y)$ è una funzione test. Quindi
$$ \int E_1(x) \int E_2(y) \, P_2(-\partial_y) P_1(-\partial_x) \varphi(x, y) \, dy \, dx = \int E_1(x) \, (P_1(-\partial_x)\varphi)(x, 0) \, dx = \varphi(0, 0) . $$
Per $\partial_x\partial_y$ ottieni $H(x)H(y)$, l'indicatrice di un quadrante.
:::

::: solution exr:pfs-laplace-proof
Sia $n \ge 3$ e sia $\varphi$ una funzione test. Per $t > 0$ sia $m(t) = \int K_t\varphi \, dx$, il valore di $K_t * \varphi$ in $0$ (con $K_t$ pari). Per il @thm:pht-cauchy $m(t) \to \varphi(0)$ per $t \to 0$. Poiché $K_t \le (4\pi t)^{-n/2}$, anche $m(t) \to 0$ per $t \to \infty$. Poiché $\partial_t K_t = \Delta K_t$, due integrazioni per parti danno $m'(t) = \int K_t \, \Delta\varphi \, dx$.

Per la parte 1 e il teorema di Tonelli $\int_0^\infty \int K_t|\Delta\varphi| \, dx \, dt = \int \Phi|\Delta\varphi| \, dx$. Questo valore è finito, poiché $\Phi$ è localmente integrabile. Quindi per il teorema di Fubini
$$ \langle -\Delta\Phi, \varphi \rangle = -\int \Phi \, \Delta\varphi \, dx = -\int_0^\infty m'(t) \, dt = \varphi(0) . $$
:::

::: solution exr:pfs-bilaplacian
Per $r = |x| > 0$ in $\mathbb{R}^n$ vale $\Delta r^p = p(p + n - 2) r^{p - 2}$. Per $n = 3$ questo dà $\Delta r = \frac2r$. Vale anche nel senso delle distribuzioni. Per una funzione test $\varphi$ applica la formula di Green a $\int_{|x| > \varepsilon} r\Delta\varphi \, dx$. I termini sulla sfera $|x| = \varepsilon$ contengono $r$ e $\partial_r r = 1$, e l'area è $4\pi\varepsilon^2$, quindi tendono a $0$. Quindi $\Delta^2\big( -\frac{r}{8\pi} \big) = -\Delta \frac{1}{4\pi r} = -\Delta\Phi = \delta$.

Per $n = 5$ vale $\Delta r^{-1} = -2r^{-3}$, ancora senza un termine in $0$, poiché i termini sulla sfera sono dell'ordine di $\varepsilon^4 \cdot \varepsilon^{-2}$. Per l'@eq:pfs-laplace $\Phi = \frac{\Gamma(3/2)}{4\pi^{5/2}} r^{-3} = \frac{1}{8\pi^2} r^{-3}$. Quindi $\Delta^2(cr^{-1}) = -2c\Delta r^{-3} = 16\pi^2 c \, \delta$ e $c = \frac{1}{16\pi^2}$.
:::

::: solution exr:pfs-three-weights
1. Sia $D = (\lambda_0 - \lambda_1)(\lambda_0 - \lambda_2)(\lambda_1 - \lambda_2)$. Allora $a_0 = \frac{\lambda_1 - \lambda_2}{D}$, $a_1 = -\frac{\lambda_0 - \lambda_2}{D}$ e $a_2 = \frac{\lambda_0 - \lambda_1}{D}$. I numeratori hanno somma $0$. Con i fattori $\lambda_j$ la somma è $\lambda_0\lambda_1 - \lambda_0\lambda_2 - \lambda_1\lambda_0 + \lambda_1\lambda_2 + \lambda_2\lambda_0 - \lambda_2\lambda_1 = 0$. Con i fattori $\lambda_j^2$ è $\lambda_0^2(\lambda_1 - \lambda_2) - \lambda_1^2(\lambda_0 - \lambda_2) + \lambda_2^2(\lambda_0 - \lambda_1)$, che è $D$ sviluppando $D$. Ogni $\lambda_j$ è radice di $\lambda^3 = \sigma_1\lambda^2 - \sigma_2\lambda + \sigma_3$ con $\sigma_1 = \lambda_0 + \lambda_1 + \lambda_2$ e le altre somme simmetriche $\sigma_2$, $\sigma_3$. Moltiplica per $a_j$ e somma. Le prime tre somme danno $\sigma_1$.
2. Per $s = 2\pi i\xi + \lambda$ il quoziente è $\frac{(2\lambda - s)^2}{s^2} = 1 - \frac{4\lambda}{s} + \frac{4\lambda^2}{s^2}$. Le funzioni $\frac1s$ e $\frac{1}{s^2}$ sono le trasformate di $H(x)e^{-\lambda x}$ e $xH(x)e^{-\lambda x}$. Quindi $e^{\lambda x}T = \delta - 4\lambda H(x) + 4\lambda^2 xH(x)$. I pesi conservano $4xH(x)$, e $P_2(2) = 4$. Quindi $E = xH(x)$.
:::

::: solution exr:pfs-plane-wave
La densità di $W_t$ dipende solo da $|x|$, quindi puoi prendere $\xi = (|\xi|, 0)$. Sia $|x_1| < t$ e $b = \sqrt{t^2 - x_1^2}$. Allora
$$ \int_{-b}^b \frac{dx_2}{2\pi\sqrt{b^2 - x_2^2}} = \frac{1}{2\pi} \Big[ \arcsin\frac{x_2}{b} \Big]_{-b}^b = \frac12 . $$
Quindi la trasformata è $\frac12 \int_{-t}^t e^{-2\pi i x_1|\xi|} \, dx_1 = S_t(\xi)$ per il Passo 1 della dimostrazione, e la massa è $S_t(0) = t$.

La soluzione ha $\hat u = \partial_t S_t \, \hat g + S_t \, \hat h$ (@thm:fpde-wave). Quindi
$$ u(x, t) = \frac{\partial}{\partial t} \int_{|y| < t} \frac{g(x - y)}{2\pi\sqrt{t^2 - |y|^2}} \, dy + \int_{|y| < t} \frac{h(x - y)}{2\pi\sqrt{t^2 - |y|^2}} \, dy , $$
che è la formula di Poisson (@eq:pwv-poisson).
:::

::: solution exr:pfs-liouville
1. $P(2\pi i\xi)\hat u = 0$. Se $\chi \in C_c^\infty(\mathbb{R}^n \setminus \{ 0 \})$, allora $\chi/P(2\pi i\xi)$ è ancora una funzione test, quindi $\hat u(\chi) = 0$. Quindi il supporto di $\hat u$ è vuoto o $\{ 0 \}$, e $\hat u$ è una somma finita di derivate di $\delta$ (@prop:lcvx-point-support). La trasformata inversa di una somma di questo tipo è un polinomio.
2. La maggiorazione dice che $u$ è temperata, e il simbolo $-4\pi^2|\xi|^2$ si annulla solo in $0$. Quindi $u$ è un polinomio, $u = \sum_j u_j$ con $u_j$ omogenea di grado $j$. Per $x$ fissato il polinomio $u(rx) = \sum_j r^j u_j(x)$ in $r$ è al più $C(1 + r|x|)^N$. Quindi $u_j(x) = 0$ per $j > N$.

La parte 1 si applica anche all'operatore del calore. Una soluzione temperata di $u_t = \Delta u$ su tutto $\mathbb{R}^n \times \mathbb{R}$ è un polinomio, per esempio $|x|^2 + 2nt$.
:::

::: solution exr:pfs-malgrange1956
1. Sia $p(z) = \sum_q c_q z^q$ con $c_m = a$, e $p^*(z) = z^m \, \overline{p(1/\bar z)} = \sum_q \overline{c_q} z^{m - q}$. Questo è un polinomio con $p^*(0) = \bar a$, e $|p^*| = |p|$ per $|z| = 1$. Per la proprietà del valor medio $\bar aF(0) = \frac{1}{2\pi} \int p^*(e^{i\theta})F(e^{i\theta}) \, d\theta$. Prendi il modulo.
2. Il coefficiente di $z^m$ in $p$ è $P_m(\eta)$, e $F(0) = \hat\varphi(\xi)$. Il prodotto $p(z)F(z)$ è la trasformata di $e^{-z\eta \cdot x} P(\partial)\varphi$ in $\xi$, per un'integrazione per parti. Quindi $|P_m(\eta)\hat\varphi(\xi)|$ è al più la media rispetto a $\theta$ dei moduli di queste trasformate con $z = e^{i\theta}$. Prendi la norma in $L^2$ rispetto a $\xi$, usa la disuguaglianza di Minkowski per gli integrali e il teorema di Plancherel, e osserva che $|e^{-z\eta \cdot x}| \le e^{|\eta|R}$ per $|x| \le R$ e $|z| = 1$.
3. $P(-\partial)$ ha parte principale $(-1)^m P_m$. Quindi $\lVert\varphi\rVert \le C\lVert P(-\partial)\varphi \rVert$ per ogni $\varphi \in C_c^\infty(U)$. Sul sottospazio di tutte le $P(-\partial)\varphi$ in $L^2(U)$ l'applicazione $P(-\partial)\varphi \mapsto \int f\varphi \, dx$ è ben definita, lineare e limitata, con norma al più $C\lVert f \rVert$. Per il teorema di Hahn-Banach e il teorema di Riesz esiste $u \in L^2(U)$ con $\int u \, P(-\partial)\varphi \, dx = \int f\varphi \, dx$ per ogni $\varphi$. Questa è $P(\partial)u = f$.
:::

::: solution exr:pfs-lewy1957
1. Per il teorema di Green $\int_{|z| = r} u \, dz = i \int_{|z| < r} (u_x + iu_y) \, dx \, dy$. La derivata in $r$ è $i \int_0^{2\pi} (u_x + iu_y) \, r \, d\theta = i \int_0^{2\pi} (\psi' + 2izu_t) \, r \, d\theta = 2\pi ir\psi' - 2r \int_0^{2\pi} zu_t \, d\theta$. Sulla circonferenza $dz = iz \, d\theta$, quindi l'ultimo integrale è $-iV_t$. La derivata in $r$ è $2\pi ir\psi' + 2irV_t$. Dividi per $\frac{ds}{dr} = 2r$.
2. Sia $U = V + \pi\psi$. Dalla parte 1 $U_s = i(\pi\psi' + V_t) = iU_t$, cioè $U_t + iU_s = 0$. Questa è l'equazione di Cauchy-Riemann per $t + is$. Per $s \to 0$ vale $V \to 0$ e $U \to \pi\psi$, che è reale. Per il principio di riflessione di Schwarz $U$ si prolunga a una funzione olomorfa in un intorno di $0$, e $\pi\psi$ è la sua restrizione all'asse reale.
3. Prendi $f = \psi'(t)$ con $\psi'(t) = e^{-1/t}$ per $t > 0$ e $0$ per $t \le 0$. Questa funzione è liscia e reale. Tutte le derivate in $0$ sono $0$, ma $\psi'$ non è identicamente $0$ in un intorno di $0$. Quindi $\psi$ non è analitica in un intorno di $0$ e non esiste nessuna soluzione $u$.
:::

::: solution exr:pfs-period
1. Gli errori maggiori sono alle estremità del periodo.

   | $\ell$ | $8$ | $12$ | $16$ | $20$ |
   | --- | --- | --- | --- | --- |
   | errore | $1.8 \cdot 10^{-2}$ | $3.3 \cdot 10^{-4}$ | $1.2 \cdot 10^{-6}$ | $9.2 \cdot 10^{-10}$ |

   L'@eq:pfs-period-error dà le stesse cifre.
2. L'errore è $2.5 \cdot 10^{-6}$. Viene dalle due copie più vicine, con centri $\pm 8$, e $\frac{2}{\sqrt5} e^{-64/5}$ è questo numero.
3. Serve $\frac{1}{\sqrt{17}} e^{-\ell^2/68} < 10^{-6}$, cioè $\ell > 29.04$. Con $\ell = 30$ il programma dà $4.3 \cdot 10^{-7}$.
:::

::: solution exr:pfs-lean
Le differenze non sono $0$ per `sub_ne_zero`, quindi la somma è un'identità di polinomi.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

example (x y z : ℝ) (hxy : x ≠ y) (hxz : x ≠ z) (hyz : y ≠ z) :
    1 / ((x - y) * (x - z)) + 1 / ((y - x) * (y - z))
      + 1 / ((z - x) * (z - y)) = 0 := by
  have h1 := sub_ne_zero.mpr hxy
  have h2 := sub_ne_zero.mpr hxz
  have h3 := sub_ne_zero.mpr hyz
  have h4 := sub_ne_zero.mpr hxy.symm
  have h5 := sub_ne_zero.mpr hxz.symm
  have h6 := sub_ne_zero.mpr hyz.symm
  field_simp
  ring
```
:::
