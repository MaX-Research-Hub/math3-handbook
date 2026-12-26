---
title: Soluzioni
source: content/N8-fourier-analysis/08-tempered-distributions/solutions.md
source_hash: "cb6a16d7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tdis-examples
1. Per l'@eq:tdis-one si ha $\varphi(0) = e^{-\pi}$.
2. $\cos 2\pi x = \frac12(e^{2\pi i x} + e^{-2\pi i x})$, quindi il funzionale è $\varphi \mapsto \frac12(\varphi(1) + \varphi(-1))$.
3. Per inversione $\hat \varphi$ può essere qualsiasi funzione in $\mathcal{S}(\mathbb{R})$, per esempio una positiva che vale $e^{-x/2}$ per $x \ge 0$. Allora l'integrale diverge.
:::

::: answer chk:tdis-definition
1. $|\varphi'(2)| \le \sup |\varphi'| \le q_1(\varphi)$, quindi $C = N = 1$.
2. Sì. La funzione $\frac{\log|x|}{1 + x^2}$ è integrabile, quindi la parte 1 della @prop:tdis-examples si applica con $m = 1$.
3. La funzione $e^{-x}$ no, perché nessun polinomio la maggiora per $x \to -\infty$. La funzione $e^{ix^3}$ sì, perché ogni derivata è un polinomio moltiplicato per $e^{ix^3}$.
:::

::: answer chk:tdis-operations
1. $(x^2 \delta'')(\varphi) = (x^2 \varphi)''(0) = 2\varphi(0)$, quindi $x^2 \delta'' = 2\delta$.
2. Qui $B = tI$ e $|\det B| = t^n$, quindi $\delta(t \, \cdot)(\varphi) = t^{-n} \varphi(0)$.
3. Per $T = 1$ è la costante $\int \varphi$. Per $T = x$ è $\int (x - y) \varphi(y) \, dy = x \int \varphi - \int y \varphi(y) \, dy$.
:::

::: answer chk:tdis-fourier
1. $e^{-2\pi i \xi} - e^{2\pi i \xi} = -2i \sin 2\pi \xi$.
2. $\hat x = \frac{i}{2\pi} \delta'$, e l'onda la trasla di $1$. La trasformata è $\frac{i}{2\pi} \delta_1'$.
3. $f = \frac12(1 + \operatorname{sgn})$ quasi ovunque, quindi $\hat f = \frac12 \delta + \frac{1}{2\pi i} \operatorname{pv} \frac1\xi$.
:::

::: answer chk:tdis-milestone
1. $\hat{\hat T}(\varphi) = T(\hat{\hat \varphi}) = T(\tilde \varphi) = -T(\varphi)$.
2. Passo 1. Se $\varphi \ne 0$ ha supporto compatto, allora $\hat \varphi$ non ha supporto compatto, quindi $T(\hat \varphi)$ non ha significato.
3. $T = 1 + \delta$ ha $\hat T = \delta + 1$.
:::

::: answer chk:tdis-comb
1. $e^{-\pi i \xi} \delta_{\mathbb{Z}} = \sum_k (-1)^k \delta_k$.
2. $c_n(\delta_{\mathbb{Z}}) = 1$, quindi $c_n(T) = 2\pi i n$.
3. No. Per la parte 1 della @prop:tdis-periodic i coefficienti avrebbero crescita polinomiale.
:::

::: answer chk:tdis-sobolev
1. La trasformata è $\frac{2}{1 + 4\pi^2 \xi^2}$. Il suo quadrato decade come $|\xi|^{-4}$, quindi la condizione è $2s - 4 < -1$, cioè $s < \frac32$.
2. No. La sua trasformata è $\delta$, che non è una funzione.
3. In $H^{s-2}(\mathbb{R}^n)$, poiché $\widehat{\Delta T} = -4\pi^2 |\xi|^2 \hat T$ e $|\xi|^4 (1 + |\xi|^2)^{s - 2} \le (1 + |\xi|^2)^s$.
:::

::: answer chk:tdis-fundamental
1. L'integrale è $\hat E_1(0) = 1$.
2. Sì, perché $\int_0^1 r^{-2} r^3 \, dr$ è finito.
3. $P(\xi) = 4\pi^2 \xi^2 - a^2$ ha zeri semplici in $\pm \frac{a}{2\pi}$. Vicino a questi punti $1/P$ si comporta come un multiplo di $\frac{1}{\xi \mp a/(2\pi)}$, che non è integrabile. Un valore principale in ogni zero dà una soluzione.
:::

## Soluzioni

::: solution exr:tdis-delta-pairs
Per la @prop:tdis-delta-transform il primo è $\frac12(e^{-2\pi i a \xi} + e^{2\pi i a \xi}) = \cos 2\pi a \xi$, e il secondo è $-2i \sin 2\pi a \xi$. Per la @prop:tdis-rules il terzo è $2\pi i \xi \, e^{-2\pi i a \xi}$.
:::

::: solution exr:tdis-square
$(x - 1)^2 = x^2 - 2x + 1$ ha trasformata $-\frac{1}{4\pi^2} \delta'' - \frac{i}{\pi} \delta' + \delta$. La gaussiana $\varphi$ è la propria trasformata, con $\varphi(0) = 1$, $\varphi'(0) = 0$ e $\varphi''(0) = -2\pi$. Quindi la trasformata dà $\frac{1}{2\pi} + 1 = 1.159155$. Calcolando direttamente, $\int (x - 1)^2 e^{-\pi x^2} \, dx = \frac{1}{2\pi} - 0 + 1$.
:::

::: solution exr:tdis-sign
L'integrazione per parti dà $\int_0^\infty x \varphi' = -\int_0^\infty \varphi$ e $\int_{-\infty}^0 (-x) \varphi' = \int_{-\infty}^0 \varphi$. Quindi $|x|'(\varphi) = -\int |x| \varphi' = \int_0^\infty \varphi - \int_{-\infty}^0 \varphi = \operatorname{sgn}(\varphi)$. Con l'@eq:tdis-sign-derivative, $|x|'' = \operatorname{sgn}' = 2\delta$. La trasformata di questa equazione è $(2\pi i \xi)^2 U = 2$, e poi si divide per $-4\pi^2$.
:::

::: solution exr:tdis-not-tempered
1. La funzione $\sin(e^x)$ è limitata, quindi è temperata, e lo è anche la sua derivata. Su $C_c^\infty(\mathbb{R})$ questa derivata è la funzione $e^x \cos(e^x)$.
2. Per l'@eq:tdis-weight, $k^5 |\varphi(k)| \le C_4 \, k^5 (1 + k^2)^{-4} q_8(\varphi)$, e la somma su $k$ converge. Per il secondo prendi $\psi \in C_c^\infty(\mathbb{R})$ con supporto in $(-\frac12, \frac12)$ e $\psi(0) = 1$. Le funzioni $\varphi_k(x) = e^{-k/2} \psi(x - k)$ tendono a $0$ in $\mathcal{S}(\mathbb{R})$, come nella Sezione 8.2. Il valore in $\varphi_k$ è $e^k e^{-k/2} = e^{k/2}$, che tende a $\infty$.
:::

::: solution exr:tdis-cos
Poiché $\cos 2\pi a x = \frac12(e^{2\pi i a x} + e^{-2\pi i a x})$, la prima trasformata è $\frac12(\delta_a + \delta_{-a})$. Inoltre, $\cos^2 2\pi a x = \frac12 + \frac12 \cos 4\pi a x$ dà $\frac12 \delta + \frac14(\delta_{2a} + \delta_{-2a})$. Per la parte 2 della @prop:tdis-rules il terzo è $\frac{1}{2\pi i} \big( \operatorname{pv} \frac{1}{\xi - a} + \operatorname{pv} \frac{1}{\xi + a} \big)$, dove i termini sono le traslate di $\operatorname{pv} \frac1\xi$ di $a$ e $-a$.
:::

::: solution exr:tdis-pv
Il teorema di Fubini dà $m_{\varepsilon, R}(\xi) = \int_{\varepsilon \le |x| \le R} \frac{e^{-2\pi i x \xi}}{x} \, dx$. La parte pari si annulla, e con $u = 2\pi x |\xi|$
$$ m_{\varepsilon, R}(\xi) = -2i \operatorname{sgn}(\xi) \int_{2\pi \varepsilon |\xi|}^{2\pi R |\xi|} \frac{\sin u}{u} \, du . $$
Per l'integrale di Dirichlet tende a $-2i \operatorname{sgn}(\xi) \cdot \frac\pi2$ per $\varepsilon \to 0$ e $R \to \infty$. Gli integrali $\int_0^t \frac{\sin u}{u} \, du$ sono limitati in $t$, quindi le $m_{\varepsilon, R}$ sono maggiorate in modulo da una sola costante. Per la convergenza dominata $\operatorname{pv} \frac1x(\hat \varphi) = -\pi i \int \operatorname{sgn}(\xi) \varphi(\xi) \, d\xi$.
:::

::: solution exr:tdis-delta-h
La trasformata di $\delta^{(m)}$ è $(2\pi i \xi)^m$. L'integrale di $(1 + \xi^2)^s \xi^{2m}$ è finito esattamente quando $2s + 2m < -1$, cioè $s < -m - \frac12$. La trasformata di $\operatorname{pv} \frac1x$ ha valore assoluto $\pi$ per $\xi \ne 0$, quindi la condizione è $s < -\frac12$, come per $\delta$. Se $\operatorname{sgn}$ fosse in $H^s(\mathbb{R})$, allora $\frac{1}{\pi i} \operatorname{pv} \frac1\xi$ sarebbe una funzione $g$ a quadrato integrabile su $[-1, 1]$. Le funzioni test con supporto lontano da $0$ mostrano che $g(\xi) = \frac{1}{\pi i \xi}$ quasi ovunque, e questa funzione non è a quadrato integrabile vicino a $0$.
:::

::: solution exr:tdis-division
1. Sia $\chi \in C_c^\infty(\mathbb{R})$ con $\chi(0) = 1$, e sia $\varphi \in \mathcal{S}(\mathbb{R})$. La funzione $\rho = \varphi - \varphi(0) \chi$ si annulla in $0$, quindi $\rho = x\theta$ con $\theta(x) = \int_0^1 \rho'(tx) \, dt$. Allora $\theta$ è liscia, e per $|x| \ge 1$ vale $\rho(x)/x$, quindi $\theta \in \mathcal{S}(\mathbb{R})$. Quindi $T(\rho) = (xT)(\theta) = 0$, e $T(\varphi) = \varphi(0) \, T(\chi)$.
2. Poiché $x \operatorname{pv} \frac1x = 1$, la parte 1 dà $T = \operatorname{pv} \frac1x + c \, \delta$. Il valore principale è dispari e $\delta$ è pari, quindi solo $c = 0$ dà una $T$ dispari.
3. Sia $U$ la trasformata di $\operatorname{sgn}$. Allora $2\pi i \xi \, U = 2$, quindi $\pi i U$ è una soluzione della parte 2. È dispari, perché $\operatorname{sgn}$ è dispari. Quindi $\pi i U = \operatorname{pv} \frac1\xi$.
:::

::: solution exr:tdis-chirp
Sia $\varphi \in \mathcal{S}(\mathbb{R})$. Per $z > 0$, il @thm:ftr-gaussian e la formula di moltiplicazione danno
$$ \int e^{-\pi z x^2} \, \hat \varphi(x) \, dx = z^{-1/2} \int e^{-\pi \xi^2 / z} \, \varphi(\xi) \, d\xi . $$
Entrambi i membri sono olomorfi per $\operatorname{Re} z > 0$, per derivazione sotto il segno di integrale. Quindi coincidono lì, per il teorema d'identità (@thm:cif-identity). Sia $z = \varepsilon - i$ con $\varepsilon \to 0$. Entrambi gli esponenziali hanno valore assoluto al più $1$, quindi si applica la convergenza dominata. Poiché $1/z \to i$ e $z^{-1/2} \to e^{i\pi/4}$, il limite è $\int e^{i\pi x^2} \hat \varphi = e^{i\pi/4} \int e^{-i\pi \xi^2} \varphi$.
:::

::: hint exr:tdis-isomorphism
Prendi un mollificatore pari $\rho_{1/j}$ e $f_j(x) = \chi(x/j) \, (T * \rho_{1/j})(x)$ con $\chi$ come nel @lem:tdis-dense. Allora $f_j(\varphi) = T\big( \rho_{1/j} * (\chi(\cdot/j) \varphi) \big)$ per la @prop:tdis-convolution-smooth. Il teorema del valor medio dà $q_N(\rho_{1/j} * \theta - \theta) \le \frac{C}{j} q_{N+1}(\theta)$. Per la parte 2, due applicazioni debolmente\* continue che coincidono sulle $f_j$ coincidono in $T$.
:::

::: hint exr:tdis-l2-restriction
Se la maggiorazione vale, $T$ si estende a un funzionale continuo su $L^2(\mathbb{R}^n)$, perché $\mathcal{S}(\mathbb{R}^n)$ è denso. Il teorema di Riesz-Fréchet (@thm:hilb-riesz-frechet) dà $T(\varphi) = \langle y, \varphi \rangle$, quindi la funzione è $\overline{y}$. Allora $|\hat T(\varphi)| \le C \lVert \hat \varphi \rVert_2 = C \lVert \varphi \rVert_2$ per il @thm:plch-schwartz. La trasformata inversa soddisfa la stessa maggiorazione, quindi le costanti minime di $T$ e $\hat T$ sono uguali. Un'isometria lineare di $L^2(\mathbb{R}^n)$ su se stesso è unitaria per polarizzazione.
:::

::: hint exr:tdis-comb
Se $\varphi \in C_c^\infty(\mathbb{R})$ si annulla in ogni intero, allora $\varphi = (e^{2\pi i x} - 1) \theta$ con $\theta \in C_c^\infty(\mathbb{R})$, quindi $T(\varphi) = 0$. Prendi $\chi \in C_c^\infty(\mathbb{R})$ con supporto in $(-1, 1)$ e $\chi(0) = 1$, e confronta $\varphi$ con $\sum_k \varphi(k) \chi(\cdot - k)$. Questo dà $T(\varphi) = T(\chi) \sum_k \varphi(k)$, e il @lem:tdis-dense si estende a $\mathcal{S}(\mathbb{R})$. Nella parte 2 le regole scambiano le due proprietà. La gaussiana è la propria trasformata e ha somma positiva su $\mathbb{Z}$, quindi $c = 1$.
:::

::: hint exr:tdis-sobolev-embedding
Per la parte 1 sia $h = |x - y|$. Per la disuguaglianza di Cauchy-Schwarz, $|f(x) - f(y)|^2 \le \lVert f \rVert_{H^s}^2 \int |\xi|^{-n - 2\sigma} \min(4, 4\pi^2 h^2 |\xi|^2) \, d\xi$. Spezza l'integrale in $|\xi| = \frac1h$; ogni parte è una costante moltiplicata per $h^{2\sigma}$. Per la parte 2, $\int_2^\infty \frac{dr}{r \log^2 r}$ è finito e $\int_2^\infty \frac{dr}{r \log r}$ non lo è. Se $|T| \le M$, allora $\int \hat T(\xi) e^{-\pi \delta |\xi|^2} \, d\xi = \int T(x) \, \delta^{-n/2} e^{-\pi |x|^2/\delta} \, dx \le M$. Fai tendere $\delta \to 0$ e usa $\hat T \ge 0$.
:::

::: hint exr:tdis-liouville
L'equazione dice $|\xi|^2 \hat T = 0$. Quindi $\hat T(\varphi) = 0$ per ogni $\varphi \in C_c^\infty(\mathbb{R}^n)$ con supporto lontano da $0$, poiché $\varphi / |\xi|^2$ è una funzione test. Per la @prop:lcvx-point-support una distribuzione con supporto $\{0\}$ è una somma finita $\sum_\alpha c_\alpha \partial^\alpha \delta$. Applica la trasformata inversa con la @prop:tdis-delta-transform. Una funzione limitata è temperata, e un polinomio limitato è costante.
:::

::: hint exr:tdis-schwartz-structure
1. Per $x \ge 0$ scrivi $(1 + x)^N \varphi^{(j)}(x)$ come l'opposto dell'integrale della sua derivata su $[x, \infty)$, e fai lo stesso per $x \le 0$.
2. L'applicazione $\varphi \mapsto \big( (1 + |x|)^N \varphi^{(j)} \big)_{j \le N + 1}$ manda $\mathcal{S}(\mathbb{R})$ iniettivamente in una somma di $N + 2$ copie di $L^1(\mathbb{R})$. Sull'immagine $T$ è un funzionale limitato. Estendilo con il teorema di Hahn-Banach (@thm:hahn-complex), e usa $(L^1)' = L^\infty$ (@thm:refl-l1-dual).
3. Una primitiva di $g_j$ è continua e ha crescita polinomiale. Calcola $N + 2 - j$ primitive successive di $g_j$, e somma i risultati.
:::

::: hint exr:tdis-bochner
Usa $|e^{-iu} - 1 + iu| \le \frac{u^2}{2}$ per $|x| \le 1$. Lì la funzione integranda è quindi al più $\frac{\xi^2}{2} |f(x)|$, e al più $\frac{|f(x)|}{4\pi^2 x^2}$ per $|x| > 1$. La convergenza dominata dà la continuità. Per $f_R = f \, \mathbf{1}_{[-R, R]}$ si può derivare due volte sotto il segno di integrale, e $\ell$ ha grado al più $1$ in $\xi$. Quindi $E_R'' = \hat f_R$. Fai tendere $R \to \infty$ in $\mathcal{S}'(\mathbb{R})$. Per $f = 1$, $E'' = \delta$, e $E(\xi) = \frac12 |\xi|$ a meno di un polinomio di grado $1$.
:::

::: solution exr:tdis-delta-compute
Per l'@eq:tdis-comb-series il limite è $\sum_k b(k) = b(0) = 1$. Il test del pacchetto trova gli errori $3.1 \cdot 10^{-3}$, $6.8 \cdot 10^{-4}$, $3.0 \cdot 10^{-5}$ e $4.0 \cdot 10^{-7}$. L'accoppiamento è $\sum_{|k| \le N} \hat b(k)$, quindi l'errore è $\sum_{|k| > N} \hat b(k)$. Poiché $b \in \mathcal{S}(\mathbb{R})$, $\hat b$ decade più in fretta di qualsiasi potenza di $\frac{1}{|k|}$, e così anche questa coda.
:::

::: solution exr:tdis-lean
Questa è $\hat \delta = 1$, la parte 1 della @prop:tdis-delta-transform per $a = 0$. La funzione costante $1$ compare come la misura che definisce.

```lean
import Mathlib.Analysis.Distribution.TemperedDistribution

open MeasureTheory FourierTransform TemperedDistribution

example : 𝓕 (delta (0 : ℝ)) =
    (volume : Measure ℝ).toTemperedDistribution :=
  fourier_delta_zero
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
