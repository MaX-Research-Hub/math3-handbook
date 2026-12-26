---
title: Soluzioni
source: content/N8-fourier-analysis/02-convergence-summability/solutions.md
source_hash: "d88feae4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fejr-examples
1. $\sin \frac{k\pi}{2} = (-1)^{(k-1)/2}$ per $k$ dispari, quindi $S_N w(\frac{\pi}{2}) = \frac{4}{\pi} (1 - \frac13 + \frac15 - \dots)$, una somma parziale della serie di Leibniz. La regola prevede $w(\frac{\pi}{2}) = 1$, quindi la serie dovrebbe valere $\frac{\pi}{4}$.
2. $\sin \frac{k\pi}{2}$ vale $0$ per $k$ pari, quindi $S_N v(\frac{\pi}{2}) = 2 (1 - \frac13 + \frac15 - \dots)$ ancora, ma con la somma prevista $\frac{\pi}{2}$.
3. Intorno a $\pi$, $w$ passa da $1$ a $-1$ e $v$ da $\pi$ a $-\pi$. Quindi $f$ passa da $1 + \pi$ a $-1 - \pi$ e la media dei due lati è $0$.
:::

::: answer chk:fejr-dirichlet
1. $1 + 2 \cos t = 0$ dà $t = \pm \frac{2\pi}{3}$. La forma chiusa si annulla dove $\frac{3t}{2}$ è un multiplo non nullo di $\pi$, cioè in $t = \frac{2\pi j}{3}$, e in $[-\pi, \pi]$ restano solo $j = \pm 1$.
2. $D_N * f(\theta) = \frac{1}{2\pi} \int D_N(t) e^{ik(\theta - t)} \, dt = e^{ik\theta} \sum_{|n| \le N} \frac{1}{2\pi} \int e^{i(n - k)t} \, dt$. La media di $e^{i(n-k)t}$ è $1$ per $n = k$ e $0$ altrimenti.
3. $L_N = \frac{1}{2\pi} \int |D_N| \ge \big| \frac{1}{2\pi} \int D_N \big| = 1$.
:::

::: answer chk:fejr-pointwise
1. $0$. Per la @prop:fejr-localization, $S_N f(0)$ ha lo stesso comportamento limite di $S_N 0(0) = 0$.
2. L'ipotesi rende integrabile $G = \varphi \cot \frac{t}{2}$. Il termine con $\cos Nt$ richiede solo che $\varphi$ sia integrabile, e lo è, poiché lo è $f$.
3. In $0$ i limiti laterali sono $1$ e $0$, quindi il limite è $\frac12$. In $\frac{\pi}{2}$ la funzione è continua, e il limite è $1$. In $\pi$ il limite sinistro è $1$ e quello destro è $f(-\pi+) = 0$, quindi il limite è $\frac12$.
:::

::: answer chk:fejr-good-kernels
1. $K_n \ge 0$ e $\frac{1}{2\pi} (n + 1) \frac{2\pi}{n + 1} = 1$, quindi le proprietà 1 e 2 valgono con $A = 1$. Per un dato $\delta$, $K_n = 0$ su $\delta \le |t| \le \pi$ appena $\frac{2\pi}{n + 1} < \delta$. La convoluzione $K_n * f(\theta)$ è la media di $f$ su $[\theta - \frac{2\pi}{n+1}, \theta]$, che in generale non è un polinomio trigonometrico.
2. Se $K_n \ge 0$, allora $|K_n| = K_n$ e la media di $|K_n|$ è $1$.
3. La proprietà 3. L'integrale di $|1 + 2 \cos nt|$ su $\delta \le |t| \le \pi$ non tende a $0$: con $u = nt$ tende a $2(\pi - \delta)$ volte la media di $|1 + 2 \cos u|$ su un periodo.
:::

::: answer chk:fejr-fejer
1. La parte 2 dà $F_1(t) = \frac12 e^{-it} + 1 + \frac12 e^{it} = 1 + \cos t$. La parte 3 dà $\frac12 \sin^2 t / \sin^2 \frac{t}{2} = \frac12 \cdot 4 \cos^2 \frac{t}{2} = 1 + \cos t$.
2. Per l'@eq:fejr-fejer-mean, $\sigma_N f = 0$ per $N = 0, 1, 2$, $\sigma_3 f = \frac14 \cos 3\theta$ e $\sigma_4 f = \frac25 \cos 3\theta$. In generale $\sigma_N f = (1 - \frac{3}{N + 1}) \cos 3\theta$ per $N \ge 3$, con errore $\frac{3}{N + 1}$ nella norma del sup.
3. $f - g$ è continua con tutti i coefficienti uguali a $0$, quindi le sue medie di Fejér sono $0$. Per la parte 1 del @thm:fejr-fejer queste convergono a $f - g$ uniformemente, quindi $f - g = 0$ in ogni punto.
:::

::: answer chk:fejr-abel
1. $\cos 2\theta = \frac12 (e^{2i\theta} + e^{-2i\theta})$, quindi $A_r f(\theta) = r^2 \cos 2\theta$. Con $z = re^{i\theta} = x + iy$ questa è $\operatorname{Re} z^2 = x^2 - y^2$, la funzione armonica di N5.
2. $P_{0.8}(\pi) = \frac{0.36}{1 + 1.6 + 0.64} = \frac{1}{9}$, che è $\frac{1 - r}{1 + r}$, il valore minimo di $P_r$. La disuguaglianza @eq:fejr-poisson-bound con $\delta = \pi$ dà $\frac{0.36}{1.6 \cdot 2} = \frac{9}{80}$, che è maggiore di $\frac19$.
3. La media di Abel è $\frac{1 - r^2}{1 - r^3} = \frac{1 + r}{1 + r + r^2}$, che tende a $\frac23$.
:::

::: answer chk:fejr-gibbs
1. La derivata è $\frac{4}{\pi} (\cos \theta + \cos 3\theta) = \frac{8}{\pi} \cos 2\theta \cos \theta$, con gli zeri $\frac{\pi}{4}$, $\frac{\pi}{2}$ e $\frac{3\pi}{4}$ in $(0, \pi)$. I massimi sono in $\frac{\pi}{4}$ e $\frac{3\pi}{4}$, con valore $\frac{8\sqrt2}{3\pi}$, e $\frac{\pi}{2}$ è un minimo con valore $\frac{8}{3\pi}$. Qui $m = 2$, e $\frac{\pi}{4} = \frac{\pi}{N + 1}$, come dice la parte 2.
2. Una costante $c$ cambia solo il coefficiente $\hat f(0)$, quindi aggiunge $c$ a ogni somma parziale e alla funzione. Il salto e l'eccesso restano gli stessi.
3. $0 \le \sigma_N f \le 1$ per ogni $N$, poiché $F_N \ge 0$ ha media $1$. Le somme parziali possono uscire da $[0, 1]$: per l'indicatrice di $(0, \pi)$, che è $\frac12 (1 + w)$, superano $1$ vicino a $0+$, dell'$8.95$ percento del salto $1$, come nel @thm:fejr-gibbs.
:::

::: answer chk:fejr-divergence
1. $B_{3,1} = \cos 2\theta - \cos 4\theta$, e $S_3 B_{3,1}(0) = 1$. $B_{4,2} = \cos 3\theta - \cos 5\theta + \frac12 (\cos 2\theta - \cos 6\theta)$, e $S_4 B_{4,2}(0) = 1 + \frac12 = \frac32$.
2. Se due strisce si sovrappongessero, $S_{m_q}$ taglierebbe un altro blocco a metà della sua striscia. La parte conservata potrebbe essere grande quanto il termine principale, con segno qualsiasi, e la minorazione si perderebbe.
3. Il teorema di Carleson richiede $f \in L^2(\mathbb{T})$. La funzione di Kolmogorov è integrabile ma non a quadrato integrabile.
:::

## Soluzioni

::: solution exr:fejr-kernels-at-zero
In $t = 0$ ogni termine $e^{int}$ vale $1$. Quindi $D_N(0) = 2N + 1$, e $F_N(0) = \sum_{|n| \le N} (1 - \frac{|n|}{N + 1}) = 2N + 1 - \frac{N(N + 1)}{N + 1} = N + 1$. Per i limiti, $\sin ((N + \frac12) t) / \sin \frac{t}{2} \to (N + \frac12)/\frac12 = 2N + 1$, e $\sin^2 (\frac{(N + 1) t}{2}) / \sin^2 \frac{t}{2} \to (N + 1)^2$, che diviso $N + 1$ dà $N + 1$.
:::

::: solution exr:fejr-grandi
$s_N = 1$ per $N$ pari e $0$ per $N$ dispari. Quindi $\sigma_0 = 1$, $\sigma_1 = \frac12$, $\sigma_2 = \frac23$ e $\sigma_3 = \frac12$. Per $N = 2k$ ci sono $k + 1$ uni tra $s_0, \dots, s_N$, quindi $\sigma_{2k} = \frac{k + 1}{2k + 1}$. Per $N = 2k + 1$ ci sono $k + 1$ uni su $2k + 2$ termini, quindi $\sigma_{2k+1} = \frac12$. Entrambi tendono a $\frac12$.
:::

::: solution exr:fejr-abel-sum
La serie di potenze $\sum (-1)^n r^n$ ha raggio $1$ e può essere derivata termine a termine al suo interno: $\sum_{n \ge 1} (-1)^n n r^{n-1} = -\frac{1}{(1 + r)^2}$. Moltiplica per $r$. Per $r \to 1-$, $-\frac{r}{(1 + r)^2} \to -\frac14$.
:::

::: solution exr:fejr-square-quarter
$w$ è continua in $\frac{\pi}{4}$ con valore $1$, quindi $S_N w(\frac{\pi}{4}) \to 1$. Per $k$ dispari, $\sin \frac{k\pi}{4} = \frac{\sqrt2}{2}$ per $k \equiv 1, 3$ e $-\frac{\sqrt2}{2}$ per $k \equiv 5, 7 \pmod 8$. Quindi $\frac{4}{\pi} \cdot \frac{\sqrt2}{2} (1 + \frac13 - \frac15 - \frac17 + \dots) = 1$, e la serie vale $\frac{\pi}{2\sqrt2}$. Le somme parziali $S_N$ con $N$ dispari danno tutte le somme parziali di questa serie, quindi la serie converge nell'ordine dato.
:::

::: solution exr:fejr-cesaro-trig
$\hat P(\pm 1) = \hat P(\pm 2) = \frac12$, e gli altri coefficienti sono $0$. Quindi $\sigma_0 P = 0$, $\sigma_1 P = \frac12 \cos \theta$ e $\sigma_N P = \frac{N}{N + 1} \cos \theta + \frac{N - 1}{N + 1} \cos 2\theta$ per $N \ge 2$. Allora $P - \sigma_N P = \frac{1}{N + 1} (\cos \theta + 2 \cos 2\theta)$, il cui valore assoluto massimo è $\frac{3}{N + 1}$, in $\theta = 0$. La somma parziale $S_N P$ conserva ogni termine di grado al più $N$ con peso $1$, mentre $\sigma_N$ assegna il peso $1 - \frac{|n|}{N + 1} < 1$ a ogni termine con $n \ne 0$.
:::

::: solution exr:fejr-fejer-square
$\big| \sum_{k=0}^{N} e^{ikt} \big|^2 = \sum_{j,k=0}^{N} e^{i(k - j)t}$, e le coppie $(j, k)$ con $k - j = n$ sono in numero $N + 1 - |n|$. Per la parte 2 della @prop:fejr-fejer-formula questo è $(N + 1) F_N(t)$. Quindi $F_N \ge 0$ e la sua media è il coefficiente di $e^{i0t}$, che è $1$. Per $t \notin 2\pi\mathbb{Z}$, $\sum_{k=0}^N e^{ikt} = \frac{e^{i(N+1)t} - 1}{e^{it} - 1}$, e $|e^{is} - 1| = 2 |\sin \frac{s}{2}|$ dà $\big| \sum e^{ikt} \big|^2 = \frac{\sin^2 ((N+1) t/2)}{\sin^2 (t/2)}$.
:::

::: solution exr:fejr-poisson-lebesgue
1. Vale $1 - \cos t = 2 \sin^2 \frac{t}{2}$ e $|\sin \frac{t}{2}| \ge \frac{|t|}{\pi}$ per $|t| \le \pi$. Quindi $1 - \cos t \ge \frac{2t^2}{\pi^2}$. Il denominatore di $P_r$ è $(1 - r)^2 + 2r (1 - \cos t) \ge 2r \cdot \frac{2t^2}{\pi^2} \ge \frac{2 t^2}{\pi^2}$ per $r \ge \frac12$, e il numeratore è $1 - r^2 \le 2(1 - r)$. Questo dà $P_r(t) \le \frac{\pi^2 (1 - r)}{t^2}$. Inoltre $P_r \le P_r(0) = \frac{1 + r}{1 - r} \le \frac{2}{1 - r}$.
2. Sia $a = 1 - r$ e siano $\Phi$, $\varepsilon$, $\eta$ e $J$ come nella dimostrazione del @cor:fejr-lebesgue-points, con $a \le \eta$. Per $|t| \le a$ si usa $P_r \le \frac{2}{a}$; questa parte è al più $\frac{2}{2\pi a} \cdot 2\varepsilon a = \frac{2\varepsilon}{\pi}$. Sulla corona $2^j a < |t| \le 2^{j+1} a$ si usa $P_r \le \frac{\pi^2 a}{4^j a^2}$; questa parte è al più $\frac{\pi}{2 \cdot 4^j a} \cdot 2\varepsilon \, 2^{j+1} a = \frac{2\pi\varepsilon}{2^j}$, con la somma al più $4\pi\varepsilon$. Per $|t| > \frac{\eta}{2}$, $P_r \le \frac{4\pi^2 a}{\eta^2}$, e questa parte tende a $0$ con $a$. Poiché $P_r \ge 0$ ha media $1$, $\limsup_{r \to 1} |A_r f(\theta) - f(\theta)| \le (\frac{2}{\pi} + 4\pi) \varepsilon$.
:::

::: solution exr:fejr-holder
Ponendo $c = f(\theta)$, si ha $|\varphi(t)| \le |f(\theta + t) - f(\theta)| + |f(\theta - t) - f(\theta)| \le 2K t^\alpha$ per $0 < t \le \eta$. Quindi $\int_0^\eta \frac{|\varphi(t)|}{t} \, dt \le 2K \int_0^\eta t^{\alpha - 1} \, dt = \frac{2K \eta^\alpha}{\alpha}$. Su $[\eta, \pi]$ si ha $\frac{|\varphi(t)|}{t} \le \frac{|\varphi(t)|}{\eta}$, che è integrabile. Quindi si applica il @thm:fejr-dini. Per $f = \sqrt{|\theta|}$ in $0$, si ha $|f(t) - f(0)| = |t|^{1/2}$, quindi $\alpha = \frac12$ e $K = 1$, e $S_N f(0) \to 0$.
:::

::: solution exr:fejr-abel-not-cesaro
Le somme parziali sono $0, -1, 1, -2, 2, \dots$; per induzione $s_{2k} = k$ e $s_{2k+1} = s_{2k} - (2k + 1) = -(k + 1)$, e $s_{2k+2} = -(k + 1) + (2k + 2) = k + 1$. Le coppie danno $s_{2j} + s_{2j+1} = -1$, quindi $s_0 + \dots + s_{2k+1} = -(k + 1)$ e $\sigma_{2k+1} = -\frac12$. Aggiungendo $s_{2k+2} = k + 1$ si ottiene il totale $0$ per $N = 2k + 2$, quindi $\sigma_{2k} = 0$ per ogni $k$. Le medie oscillano tra $0$ e $-\frac12$. Manca proprio l'ipotesi della @prop:fejr-cesaro-abel, la convergenza delle medie di Cesàro; la media di Abel $-\frac{r}{(1 + r)^2}$ tende comunque a $-\frac14$.
:::

::: solution exr:fejr-vallee-poussin
1. Per la parte 2 della @prop:fejr-fejer-formula, per $|n| \le N + 1$, $\hat T_N(n) = 2 \big( 1 - \frac{|n|}{2N + 2} \big) - \big( 1 - \frac{|n|}{N + 1} \big)^+ = 1$, dove $x^+ = \max(x, 0)$. Allora $T_N * e^{ik\theta} = \hat T_N(k) e^{ik\theta} = e^{ik\theta}$ per $|k| \le N + 1$.
2. La media di $T_N$ è $2 - 1 = 1$, la media di $|T_N|$ è al più $2 + 1 = 3$, e $\int_{\delta \le |t| \le \pi} |T_N| \le 2 \int_{\delta \le |t|} F_{2N+1} + \int_{\delta \le |t|} F_N \to 0$. Per $t = \frac{\pi}{N + 1}$, la parte 3 della @prop:fejr-fejer-formula dà $F_{2N+1}(t) = 0$, poiché $\sin \big( (N + 1) t \big) = \sin \pi = 0$. Inoltre $F_N(t) = \frac{1}{(N + 1) \sin^2 (\pi / (2N + 2))} > 0$. Quindi $T_N \big( \frac{\pi}{N + 1} \big) < 0$ per ogni $N$.
3. $T_N * P = P$, quindi $T_N * f - f = T_N * (f - P) - (f - P)$, e la sua norma del sup è al più $3 \lVert f - P \rVert_\infty + \lVert f - P \rVert_\infty$.
:::

::: solution exr:fejr-rate
1. Per la parte 1 della @prop:fejr-fejer-formula, $|\sigma_N f(\theta) - f(\theta)| \le \frac{1}{2\pi} \int_{-\pi}^{\pi} F_N(t) K |t| \, dt = \frac{K}{\pi} \int_0^\pi t F_N(t) \, dt$, poiché $F_N$ è pari.
2. Su $[0, a]$, $t F_N(t) \le (N + 1) t$, con integrale $\frac{(N + 1) a^2}{2} = \frac{1}{2(N + 1)}$. Su $[a, \pi]$, $t F_N(t) \le \frac{\pi^2}{(N + 1) t}$, con integrale $\frac{\pi^2}{N + 1} \log \frac{\pi}{a} = \frac{\pi^2 \log (\pi (N + 1))}{N + 1}$.
3. $\hat f(\pm 1) = \frac12$, quindi $\sigma_N \cos = \frac{N}{N + 1} \cos$ per $N \ge 1$, e $\lVert \sigma_N f - f \rVert_\infty = \frac{1}{N + 1}$. Questa funzione è la più liscia possibile ma l'errore è dell'ordine di $\frac1N$.
:::

::: solution exr:fejr-jordan-tauber
1. Per $n \ne 0$ la costante $f(-\pi)$ ha coefficiente $0$. Per $p \ge 0$ crescente si scrive $p(\theta) = \int_0^{p(\pi)} \mathbf{1}_{E_s}(\theta) \, ds$, dove $E_s = \{ p > s \}$ è un intervallo con estremo destro $\pi$. Il teorema di Fubini dà $\int p(\theta) e^{-in\theta} \, d\theta = \int_0^{p(\pi)} \int_{E_s} e^{-in\theta} \, d\theta \, ds$. L'integrale interno su un intervallo è al più $\frac{2}{|n|}$, quindi $|\hat p(n)| \le \frac{p(\pi)}{\pi |n|}$. Lo stesso vale per $q$, e $p(\pi) + q(\pi) = V$ per il @thm:bv-jordan.
2. $(M + 1) \sigma_M - (N + 1) \sigma_N = \sum_{k=N+1}^{M} s_k = (M - N) s_N + \sum_{k=N+1}^{M} (s_k - s_N)$. Ricava $s_N$ e sottrai $\sigma_M$: ottieni l'identità. Per $N < k \le M$, $|s_k - s_N| \le \sum_{j=N+1}^{k} \frac{C}{j} \le \frac{C (M - N)}{N}$. Con $M = \lfloor (1 + \varepsilon) N \rfloor$ e $N$ grande, $M - N \ge \frac{\varepsilon N}{2}$ e $\frac{M - N}{N} \le \varepsilon$. Quindi $|s_N - \sigma_M| \le \frac{2(N + 1)}{\varepsilon N} |\sigma_M - \sigma_N| + C \varepsilon$. Il primo termine tende a $0$ poiché $\sigma_M$ e $\sigma_N$ tendono a $s$. Quindi $\limsup |s_N - s| \le C\varepsilon$ per ogni $\varepsilon > 0$.
3. In un punto $\theta$, la serie ha termini $a_0 = \hat f(0)$ e $a_n = \hat f(n) e^{in\theta} + \hat f(-n) e^{-in\theta}$, con $n |a_n| \le \frac{2V}{\pi}$ per la parte 1. Le sue medie di Cesàro sono i $\sigma_N f(\theta)$, che convergono a $\frac12 (f(\theta+) + f(\theta-))$ per la parte 3 del @thm:fejr-fejer, poiché $f$ è limitata con limiti laterali. Per la parte 2 le somme parziali $S_N f(\theta)$ convergono allo stesso valore.
:::

::: solution exr:fejr-gibbs-sawtooth
1. $Q_N'(x) = \sum_{k=1}^N \cos kx = \frac12 (D_N(x) - 1)$ e $Q_N(0) = 0$.
2. $\frac12 D_N(t) = \frac{\sin ((N + \frac12) t)}{t} + \frac12 h(t) \sin ((N + \frac12) t)$ e $\int_0^x \frac{\sin ((N + \frac12) t)}{t} \, dt = \operatorname{Si}((N + \frac12) x)$. La funzione $h$ si prolunga a una funzione con derivata continua su $[0, \pi]$, con la sua serie di potenze $h(t) = \frac{t}{12} + \dots$ vicino a $0$. Con $M = N + \frac12$, $\int_0^x h(t) \sin Mt \, dt = \big[ -\frac{h(t) \cos Mt}{M} \big]_0^x + \frac{1}{M} \int_0^x h'(t) \cos Mt \, dt$, il cui valore assoluto è al più $\frac{1}{M} \big( \max |h| + \pi \max |h'| \big)$.
3. Su $[0, \pi]$, $Q_N(x) = \operatorname{Si}(Mx) - \frac{x}{2} + O(\frac1N)$. In $x = \frac{\pi}{M}$ questo dà $\operatorname{Si}(\pi) + O(\frac1N)$. Ovunque è al più $\operatorname{Si}(\pi) + O(\frac1N)$, poiché $\operatorname{Si} \le \operatorname{Si}(\pi)$ e $x \ge 0$. Quindi il massimo tende a $\operatorname{Si}(\pi)$. Su $[\delta, \pi]$, $Mx \ge M\delta \to \infty$ e $\operatorname{Si}(Mx) \to \frac{\pi}{2}$ uniformemente, quindi $Q_N \to \frac{\pi - x}{2}$ uniformemente. Il limite a destra della funzione a dente di sega in $0$ è $\frac{\pi}{2}$ e il salto è $\pi$, quindi l'eccesso è $\frac{\operatorname{Si}(\pi) - \pi/2}{\pi} = 0.0895$ del salto.
:::

::: solution exr:fejr-tauber
$s_N - \sum_n a_n r^n = \sum_{n \le N} a_n (1 - r^n) - \sum_{n > N} a_n r^n$. Poiché $1 - r^n = (1 - r)(1 + r + \dots + r^{n-1}) \le n(1 - r)$, la prima somma è al più $(1 - r) \sum_{n \le N} n |a_n|$. Nella seconda, $|a_n| \le \frac{1}{N} \sup_{n > N} n |a_n|$ e $\sum r^n \le \frac{1}{1 - r}$. Con $r = 1 - \frac1N$ la maggiorazione è $\frac1N \sum_{n \le N} n |a_n| + \sup_{n > N} n |a_n|$. Il secondo termine tende a $0$ poiché $n a_n \to 0$, e il primo è una media di Cesàro di una successione che tende a $0$, quindi tende anch'esso a $0$. Poiché $\sum a_n r^n \to s$ per $r = 1 - \frac1N \to 1$, si ha $s_N \to s$. Per $\sum (-1)^n n$, $n a_n = \pm n^2$ non tende a $0$, e la serie è sommabile secondo Abel ma diverge.
:::

::: solution exr:fejr-lebesgue-fejer-1900
1. Per l'@eq:fejr-symmetric con $F_N$ al posto di $D_N$, si ha $\sigma_N f(\theta) - c = \frac{1}{2\pi} \int_0^\pi F_N(t) \varphi(t) \, dt$, con $\varphi(t) = f(\theta + t) + f(\theta - t) - 2c$. Sia $\Psi(r) = \int_0^r |\varphi|$, quindi $\Psi(r) \le \varepsilon r$ per $r \le \eta$. Le tre parti della dimostrazione del @cor:fejr-lebesgue-points, su $[0, a]$, sulle corone e su $[\frac{\eta}{2}, \pi]$, danno le maggiorazioni $\frac{\varepsilon}{2\pi}$, $2\pi\varepsilon$ e $\frac{4\pi^2}{(N + 1)\eta^2} \cdot \frac{1}{2\pi} \int_0^\pi |\varphi|$.
2. Se esistono $f(\theta\pm)$ e $c = \frac12 (f(\theta+) + f(\theta-))$, allora $\varphi(t) \to 0$ per $t \to 0+$, quindi $\Psi(h) = o(h)$. Non si usa nessuna maggiorazione su $f$ lontano da $\theta$.
3. In $\frac{\pi}{2}$, $f$ è regolare in un intorno del punto, quindi si applicano tutti e tre i risultati. In $0$, $\varphi(t) = 2 \log t - 2c$ per ogni $c$, e $\int_0^h |\varphi| \ge h \log \frac1h$ per $h$ piccolo, quindi la parte 1 non si applica. Non si applicano nemmeno il criterio di Dini e il criterio di Dirichlet-Jordan, poiché $f$ ha variazione non limitata intorno a $0$. Quindi in $0$ non si applica nessuno dei tre; del resto $f(0\pm) = -\infty$.
:::

::: solution exr:fejr-dense-divergence
1. Ogni termine è al più $\frac{2(1 + \pi)}{q^2}$, quindi la serie converge uniformemente. Il coefficiente di $g(\theta - x)$ in $n$ è $\hat g(n) e^{-inx}$, quindi $S_N$ commuta con le traslazioni.
2. La striscia del $q$-esimo blocco è ancora $n_q \le |j| \le 3 n_q$, poiché una traslazione non sposta le frequenze. Come nella dimostrazione del @thm:fejr-divergent, $S_{m_q} f = \sum_{p < q} \frac{1}{p^2} B_p(\theta - x_p) + \frac{1}{q^2} S_{m_q} B_q(\theta - x_q)$. In $\theta = x_q$ l'ultimo termine è $\frac{1}{q^2} \sum_{k \le n_q} \frac1k \ge q \log 2$, e gli altri sono in valore assoluto al più $\frac{2(1 + \pi)}{p^2}$.
3. Un multiplo razionale $x$ di $\pi$ è uguale a $x_q$ per infiniti $q$, e per questi $S_{m_q} f(x) \ge q \log 2 - 2(1 + \pi) \frac{\pi^2}{6}$, che non è limitato.
:::

::: solution exr:fejr-gibbs-compute
Il programma dell'@alg:fejr-gibbs dà i picchi $1.18233$, $1.17901$ e $1.17898$, in punti entro $10^{-12}$ da $\frac{\pi}{N + 1}$, come prevede la parte 2 del @thm:fejr-gibbs. La regola di Simpson dà $\operatorname{Si}(\pi) = 1.85194$ e $\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$. Le differenze tra i picchi e il limite, moltiplicate per $(N + 1)^2$, sono vicine a $\frac13$ per $N = 99$ e $999$. Quindi i picchi si avvicinano al limite come $\frac{1}{3 (N + 1)^2}$, e $N = 999$ dà già cinque cifre esatte.
:::

::: solution exr:fejr-lean-summable
Il lemma di Mathlib enuncia il risultato con una moltiplicazione scalare, e `smul_eq_mul` lo trasforma in un prodotto.

```lean
import Mathlib.Analysis.Fourier.AddCircle

example {T : ℝ} [Fact (0 < T)] (f : C(AddCircle T, ℂ)) (h : Summable (fourierCoeff f))
    (x : AddCircle T) :
    HasSum (fun n : ℤ => fourierCoeff f n * fourier n x) (f x) := by
  simpa [smul_eq_mul] using has_pointwise_sum_fourier_series_of_summable h x
```

La dimostrazione in Mathlib usa lo stesso ragionamento di unicità, ma ricava l'unicità dalla completezza della base di Fourier in $L^2$ (`hasSum_fourier_series_L2`), non dal teorema di Fejér.
:::
