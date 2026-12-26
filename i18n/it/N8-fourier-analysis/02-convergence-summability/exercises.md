---
title: Esercizi
source: content/N8-fourier-analysis/02-convergence-summability/exercises.md
source_hash: "3717d1c0"
translator: agent
reviewed_by: ""
---

::: exercise exr:fejr-kernels-at-zero (Esercizio) {level=1}
Dimostra che $D_N(0) = 2N + 1$ e $F_N(0) = N + 1$ in due modi: dalle somme di esponenziali e come limiti delle forme chiuse della @prop:fejr-dirichlet-formula e della @prop:fejr-fejer-formula per $t \to 0$.
:::

::: exercise exr:fejr-grandi (Esercizio) {level=1}
Calcola le somme parziali $s_N$ e le medie di Cesàro $\sigma_0, \sigma_1, \sigma_2, \sigma_3$ della serie di Grandi $1 - 1 + 1 - 1 + \dots$. Trova forme chiuse per $\sigma_N$ con $N$ pari e $N$ dispari, e dimostra che $\sigma_N \to \frac12$.
:::

::: exercise exr:fejr-abel-sum (Esercizio) {level=1}
Deriva l'uguaglianza $\sum_{n \ge 0} (-1)^n r^n = \frac{1}{1 + r}$ per dimostrare che $\sum_{n \ge 0} (-1)^n n r^n = -\frac{r}{(1 + r)^2}$ per $0 \le r < 1$. Concludi che la serie $\sum (-1)^n n = 0 - 1 + 2 - 3 + \dots$ è sommabile secondo Abel a $-\frac14$.
:::

::: exercise exr:fejr-square-quarter (Esercizio) {level=1}
Usa l'@ex:fejr-pointwise-waves con $\theta = \frac{\pi}{4}$ per dimostrare che $1 + \frac13 - \frac15 - \frac17 + \frac19 + \frac{1}{11} - \dots = \frac{\pi}{2\sqrt2}$, dove i segni si ripetono secondo lo schema $+ + - -$.
:::

::: exercise exr:fejr-cesaro-trig (Esercizio) {level=1}
Sia $P(\theta) = \cos \theta + \cos 2\theta$. Calcola $\sigma_N P$ per ogni $N \ge 0$ usando l'@eq:fejr-fejer-mean, e trova $\lVert \sigma_N P - P \rVert_\infty$ per $N \ge 2$. Perché $S_N P = P$ per $N \ge 2$, mentre $\sigma_N P \ne P$ per ogni $N$?
:::

::: exercise exr:fejr-fejer-square (Esercizio) {level=2}
Dimostra che $\big| \sum_{k=0}^{N} e^{ikt} \big|^2 = \sum_{n=-N}^{N} (N + 1 - |n|) e^{int}$, e concludi che $F_N(t) = \frac{1}{N + 1} \big| \sum_{k=0}^{N} e^{ikt} \big|^2$. Ritrova così che $F_N \ge 0$ e che $F_N$ ha media $1$, e ricava la forma chiusa della parte 3 della @prop:fejr-fejer-formula dalla somma geometrica.
:::

::: exercise exr:fejr-poisson-lebesgue (Esercizio) {level=2}
1. Dimostra che $1 - \cos t \ge \frac{2t^2}{\pi^2}$ per $|t| \le \pi$, e deduci che $P_r(t) \le \min \big( \frac{2}{1 - r}, \frac{\pi^2 (1 - r)}{t^2} \big)$ per $\frac12 \le r < 1$ e $0 < |t| \le \pi$.
2. Dimostra come nel @cor:fejr-lebesgue-points, con $a = 1 - r$, che $A_r f(\theta) \to f(\theta)$ in ogni punto di Lebesgue $\theta$ di $f \in L^1(\mathbb{T})$.
:::

::: exercise exr:fejr-holder (Esercizio) {level=2}
Sia $f$ integrabile sulla circonferenza, e sia $|f(\theta + t) - f(\theta)| \le K |t|^\alpha$ per $|t| \le \eta$, con costanti $K$, $\eta > 0$ e $0 < \alpha \le 1$. Dimostra che il criterio di Dini (@thm:fejr-dini) vale in $\theta$ con $c = f(\theta)$, quindi $S_N f(\theta) \to f(\theta)$. Applica il risultato a $f(\theta) = \sqrt{|\theta|}$ su $[-\pi, \pi]$ in $\theta = 0$.
:::

::: exercise exr:fejr-abel-not-cesaro (Esercizio) {level=2}
Per la serie $\sum_{n \ge 0} (-1)^n n$ dimostra che $s_{2k} = k$ e $s_{2k+1} = -(k + 1)$, e che $\sigma_{2k} = 0$ e $\sigma_{2k+1} = -\frac12$. Quindi la serie non ha somma di Cesàro, benché la sua somma di Abel sia $-\frac14$ (@exr:fejr-abel-sum). Quale ipotesi della @prop:fejr-cesaro-abel non vale per il viceversa?
:::

::: exercise exr:fejr-vallee-poussin (Esercizio) {level=2}
Sia $T_N = 2 F_{2N+1} - F_N$, il nucleo di de la Vallée Poussin.

1. Dimostra che $\hat T_N(n) = 1$ per $|n| \le N + 1$, quindi $T_N * P = P$ per ogni polinomio trigonometrico $P$ di grado al più $N + 1$.
2. Dimostra che $(T_N)$ è una successione di buoni nuclei con la costante $A = 3$, benché $T_N$ assuma valori negativi.
3. Sia $f$ continua e $P$ di grado al più $N$. Dimostra che $\lVert T_N * f - f \rVert_\infty \le 4 \lVert f - P \rVert_\infty$.
:::

::: exercise exr:fejr-rate (Esercizio) {level=3}
Sia $f$ di Lipschitz sulla circonferenza: $|f(x) - f(y)| \le K |x - y|$ per $|x - y| \le \pi$, con la distanza calcolata sulla circonferenza.

1. Dimostra che $\lVert \sigma_N f - f \rVert_\infty \le \frac{K}{\pi} \int_0^\pi t F_N(t) \, dt$.
2. Spezza in $a = \frac{1}{N + 1}$ e usa la parte 4 della @prop:fejr-fejer-formula per ottenere
$$ \lVert \sigma_N f - f \rVert_\infty \le \frac{K}{\pi} \Big( \frac{1}{2(N + 1)} + \frac{\pi^2 \log (\pi (N + 1))}{N + 1} \Big) . $$
3. Per $f = \cos \theta$ dimostra che $\lVert \sigma_N f - f \rVert_\infty = \frac{1}{N + 1}$ per $N \ge 1$. Quindi l'ordine $\frac{1}{N}$ non può essere migliorato, qualunque sia la regolarità di $f$.
:::

::: exercise exr:fejr-jordan-tauber (Esercizio) {level=3}
Questo esercizio dà una seconda dimostrazione del @thm:fejr-jordan per una funzione $f$ a variazione limitata su $[-\pi, \pi]$, con variazione totale $V$.

1. Scrivi $f = f(-\pi) + p - q$ con $p$ e $q$ crescenti e $p(-\pi) = q(-\pi) = 0$ (@thm:bv-jordan). Usa la formula a strati della dimostrazione del @thm:fejr-jordan per dimostrare che $|\hat f(n)| \le \frac{V}{\pi |n|}$ per $n \ne 0$.
2. Teorema tauberiano di Hardy: sia $\sum a_n$ sommabile secondo Cesàro a $s$, con $n |a_n| \le C$ per ogni $n \ge 1$. Per $M > N$ dimostra
$$ s_N - \sigma_M = \frac{N + 1}{M - N} (\sigma_M - \sigma_N) - \frac{1}{M - N} \sum_{k=N+1}^{M} (s_k - s_N) , $$
e con $M = \lfloor (1 + \varepsilon) N \rfloor$ deduci $\limsup_N |s_N - s| \le C \varepsilon$. Quindi $s_N \to s$.
3. Combina le parti 1 e 2 con la parte 3 del @thm:fejr-fejer per dimostrare il @thm:fejr-jordan per questa $f$.
:::

::: exercise exr:fejr-gibbs-sawtooth (Esercizio) {level=3}
Sia $Q_N(x) = \sum_{k=1}^{N} \frac{\sin kx}{k}$, le somme parziali della funzione a dente di sega $\frac{\pi - x}{2}$ dell'@ex:cip-sawtooth.

1. Dimostra che $Q_N(x) = \frac12 \int_0^x D_N(t) \, dt - \frac{x}{2}$.
2. Con $h$ come nella dimostrazione del @lem:fejr-dirichlet-integrals, dimostra che $Q_N(x) = \operatorname{Si} \big( (N + \frac12) x \big) - \frac{x}{2} + R_N(x)$, dove $R_N(x) = \frac12 \int_0^x h(t) \sin \big( (N + \frac12) t \big) \, dt$. Integra per parti per dimostrare che $|R_N(x)| \le \frac{C}{N}$ per $0 \le x \le \pi$, con $C$ indipendente da $x$ e $N$.
3. Deduci che $\max_{[0, \pi]} Q_N \to \operatorname{Si}(\pi)$, che $Q_N \to \frac{\pi - x}{2}$ uniformemente su $[\delta, \pi]$ per ogni $\delta > 0$, e che l'eccesso è $(\operatorname{Si}(\pi) - \frac{\pi}{2})/\pi = 0.0895$ del salto $\pi$.
:::

::: exercise exr:fejr-tauber (Esercizio) {level=3 source=tauber1897}
Tauber dimostrò nel 1897 che una serie sommabile secondo Abel con termini piccoli converge. Sia $\sum a_n$ sommabile secondo Abel a $s$, con $n a_n \to 0$. Dimostra che
$$ \Big| s_N - \sum_n a_n r^n \Big| \le (1 - r) \sum_{n \le N} n |a_n| + \frac{1}{N (1 - r)} \sup_{n > N} n |a_n| , $$
prendi $r = 1 - \frac1N$, e concludi che $s_N \to s$. Poi usa l'@exr:fejr-abel-not-cesaro per dimostrare che l'ipotesi $n a_n \to 0$ non si può eliminare.
:::

::: exercise exr:fejr-lebesgue-fejer-1900 (Esercizio) {level=4 source=fejer1900}
Fejér dimostrò che le medie convergono a $\frac12 (f(\theta+) + f(\theta-))$ in ogni punto dove esistono i limiti laterali. Dimostra una forma più forte per funzioni non limitate. Sia $f \in L^1(\mathbb{T})$, sia $c$ un numero, e sia
$$ \int_0^h |f(\theta + t) + f(\theta - t) - 2c| \, dt = o(h) \qquad (h \to 0+) . $$

1. Dimostra che $\sigma_N f(\theta) \to c$, con la stessa suddivisione della dimostrazione del @cor:fejr-lebesgue-points.
2. Deduci il risultato di Fejér per $f$ integrabile con limiti laterali in $\theta$, limitata o meno lontano da $\theta$.
3. Sia $f(\theta) = \log |\theta|$ su $[-\pi, \pi]$ e $\theta_0 = \frac{\pi}{2}$. Quali tra il criterio di Dini, il criterio di Dirichlet-Jordan e la parte 1 si applicano in $\theta_0$? Quali si applicano in $0$?
:::

::: exercise exr:fejr-dense-divergence (Esercizio) {level=4 source=duboisreymond1876}
Du Bois-Reymond trovò una funzione continua la cui serie di Fourier diverge in un punto. Questo esercizio estende la divergenza a un insieme denso. Sia $x_1, x_2, \dots$ una successione di punti della circonferenza in cui ogni multiplo razionale di $\pi$ compare infinitamente spesso, e sia $f(\theta) = \sum_q \frac{1}{q^2} B_{m_q, n_q}(\theta - x_q)$, con i blocchi del @thm:fejr-divergent.

1. Dimostra che $f$ è continua, e che $S_N$ di una traslata è la traslata di $S_N$.
2. Dimostra che $S_{m_q} f(x_q) \ge q \log 2 - 2 (1 + \pi) \sum_{p \ge 1} \frac{1}{p^2}$.
3. Concludi che le somme parziali di $f$ sono non limitate in ogni multiplo razionale di $\pi$.
:::

::: exercise exr:fejr-gibbs-compute (Esercizio) {level=2 compute=true}
Usa l'@alg:fejr-gibbs per calcolare il valore massimo di $S_N w$ su $(0, \pi)$ per $N = 9$, $99$ e $999$, e il punto in cui viene raggiunto. Controlla i valori $1.18233$, $1.17901$ e $1.17898$ e i punti $\frac{\pi}{N + 1}$. Poi calcola $\frac{2}{\pi} \operatorname{Si}(\pi)$ con la regola di Simpson, e stima con quale velocità i massimi si avvicinano a questo valore.
:::

::: exercise exr:fejr-lean-summable (Esercizio) {level=2 lean=true}
In Lean con Mathlib, sia `f : C(AddCircle T, ℂ)` una funzione continua sulla circonferenza di lunghezza `T` i cui coefficienti di Fourier `fourierCoeff f` sono sommabili. Dimostra che la sua serie di Fourier converge a `f x` in ogni punto `x`, nella forma `HasSum (fun n : ℤ => fourierCoeff f n * fourier n x) (f x)`. Usa `has_pointwise_sum_fourier_series_of_summable`, e confronta con la seconda conseguenza del teorema di Fejér nella Sezione 2.5.
:::

## Approfondimenti

- Fourier affermò che una funzione arbitraria è la somma della sua serie di Fourier. Questo capitolo ha trovato che le funzioni continue possono smentirlo e che le medie lo rendono vero. Rifletti su che cosa dovrebbe significare «la somma di una serie» e se le somme di Cesàro e di Abel meritino questo nome.
- L'eccesso di Gibbs non diminuisce al crescere di $N$, eppure la serie converge in ogni punto. Spiega a un compagno come entrambe le cose possano essere vere, con la @fig:fejr-gibbs e la differenza tra convergenza puntuale e uniforme.
- Spiega l'idea di un buon nucleo a qualcuno che conosce solo le medie: perché una media pesata con pesi concentrati vicino a $0$ e di totale $1$ recupera il valore di una funzione continua? Usa la @fig:fejr-good-kernel e una formula.
- Progetto: scrivi un breve programma che disegni $S_N f$ e $\sigma_N f$ per una funzione a tua scelta con un salto e un punto angoloso, per $N$ fino a $200$. Misura l'errore massimo vicino al salto e lontano da esso, e presenta le due velocità di convergenza che trovi.
