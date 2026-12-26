---
title: Esercizi
source: content/N7-functional-analysis/10-compact-spectral-theorem/exercises.md
source_hash: "6dcabae9"
translator: agent
reviewed_by: ""
---

::: exercise exr:cst-kernel-quadratic {level=1}
Sia $T$ l'operatore integrale su $L^2[0, 1]$ con nucleo $x^2 + y^2$.

1. Dimostra che l'immagine di $T$ è generata da $1$ e $x^2$, e trova i due autovalori non nulli di $T$ e le loro autofunzioni.
2. Verifica che la somma degli autovalori è $\int_0^1 k(x, x) \, dx$, e che la somma dei loro quadrati è $\lVert k \rVert_{L^2}^2$.
3. $k$ è un nucleo di Mercer?
:::

::: exercise exr:cst-hs-volterra {level=1}
Calcola $\lVert V^* V \rVert_{\mathrm{HS}}$ a partire dal nucleo $1 - \max(x, y)$ e deduci $\sum_{n \ge 1} (2n - 1)^{-4} = \pi^4/96$.
:::

::: exercise exr:cst-rayleigh-second {level=1}
Sia $f(x) = x (1 - x)(1 - 2x)$.

1. Dimostra che $f$ è ortogonale a ogni $\sin(n \pi x)$ con $n$ dispari.
2. Calcola $R_K(f)$ e dimostra che è una minorazione di $\mu_2 = 1/(4 \pi^2)$. Quanto è vicina?
:::

::: exercise exr:cst-volterra-square {level=2}
Sia $T = V^2$, quindi $T f(x) = \int_0^x (x - t) f(t) \, dt$.

1. Dimostra che $T^* T u = \mu u$ con $\mu > 0$ porta a $u'''' = u/\mu$ con $u(1) = u'(1) = 0$ e $u''(0) = u'''(0) = 0$.
2. Deduci che $s_n(T) = 1/\kappa_n^2$, dove $\kappa_1 < \kappa_2 < \cdots$ sono le radici positive di $1 + \cos\kappa \cosh\kappa = 0$.
3. Calcola numericamente $\kappa_1$, $s_1(T)$ e $s_2(T)$, e confronta $\lVert V^2 \rVert$ con $\lVert V \rVert^2$.
:::

::: exercise exr:cst-exp-kernel {level=2}
Sia $k(x, y) = e^{-|x - y|}$ su $[0, 1]^2$.

1. Dimostra che $u = T_k f$ soddisfa $-u'' + u = 2 f$, $u'(0) = u(0)$ e $u'(1) = -u(1)$, per $f$ continua.
2. Deduci che gli autovalori sono $\mu = 2/(1 + \omega^2)$, dove $\omega > 0$ risolve $\tan\omega = 2\omega/(\omega^2 - 1)$, e trova le autofunzioni.
3. Calcola i primi cinque autovalori e confronta la loro somma con la traccia $\int_0^1 k(x, x) \, dx$.
:::

::: exercise exr:cst-periodic-kernel {level=2}
Sia $g(t) = \frac12 (t^2 - t + \frac16)$ per $0 \le t \le 1$, prolungata con periodo $1$, e sia $k(x, y) = g(x - y)$ su $[0, 1]^2$.

1. Dimostra che $g(t) = \sum_{n \ge 1} \cos(2 \pi n t)/(2 \pi^2 n^2)$.
2. Trova gli autovalori e le autofunzioni di $T_k$, con le loro molteplicità.
3. Calcola $\lVert k \rVert_{L^2}$ e deduci di nuovo $\sum_n 1/n^4 = \pi^4/90$.
:::

::: exercise exr:cst-sqrt-k {level=2}
1. Trova gli autovalori e le autofunzioni di $\sqrt{K}$.
2. Dimostra che $\sqrt{K}$ è un operatore di Hilbert-Schmidt, ma non di classe traccia.
3. Usa $\sum_{n \ge 1} \cos(n\theta)/n = -\log|2 \sin(\theta/2)|$ in $L^2[-\pi, \pi]$ per dimostrare che $\sqrt{K}$ è l'operatore integrale con nucleo $\frac1\pi \log \big| \sin(\frac{\pi (x + y)}{2}) / \sin(\frac{\pi (x - y)}{2}) \big|$.
:::

::: exercise exr:cst-weyl-square {level=2}
Sul quadrato unitario $Q = [0, 1]^2$, le funzioni $2 \sin(m \pi x) \sin(n \pi y)$, $m, n \ge 1$, formano un sistema ortonormale completo di $L^2(Q)$, come nella dimostrazione del @thm:cst-hilbert-schmidt-kernel. Sono le autofunzioni di $-\Delta u = \lambda u$ con $u = 0$ sul bordo.

1. Trova gli autovalori e dimostra che $N(t)$ è il numero di punti $(m, n)$ con $m, n \ge 1$ nel disco di raggio $\sqrt t/\pi$.
2. Dimostra che $N(t) \sim t/(4 \pi)$, che è l'@eq:cst-weyl per $|Q| = 1$.
3. Dimostra che l'autovalore $5 \pi^2$ è doppio, e trova un autovalore di molteplicità $3$ o superiore.
:::

::: exercise exr:cst-resonance {level=2}
Considera $f - \lambda K f = 1$.

1. Se $\sqrt\lambda/2$ non è un multiplo dispari di $\pi/2$, dimostra che $f(x) = \cos(\sqrt\lambda (x - \frac12)) / \cos(\sqrt\lambda/2)$.
2. Scrivi la soluzione @eq:cst-solution per $\lambda = 5$ e calcola le sue somme parziali in $x = \frac12$ confrontandole con $f(\frac12)$.
3. Per quali $\lambda = n^2 \pi^2$ l'equazione ha soluzione? Trova tutte le soluzioni per $\lambda = 4 \pi^2$.
:::

::: exercise exr:cst-normal {level=3}
Sia $H$ uno spazio di Hilbert complesso e sia $T \in B(H)$ compatto e normale. Dimostra che esistono una successione ortonormale $(e_n)$ e numeri complessi $\lambda_n \ne 0$ con $|\lambda_n| \to 0$ quando la successione è infinita, tali che $T x = \sum_n \lambda_n \langle e_n, x \rangle e_n$ per ogni $x$. Usa gli operatori compatti autoaggiunti $A = \frac12 (T + T^*)$ e $B = \frac{1}{2i} (T - T^*)$, che commutano, e gli autospazi di $A$.
:::

::: exercise exr:cst-min-max-proof {level=3}
Dimostra il @thm:cst-min-max.

1. Sia $E$ di dimensione $n$. Dimostra che $E$ contiene un vettore unitario ortogonale a $e_1^+, \dots, e_{n-1}^+$, e che $R_T \le \mu_n^+$ in questo vettore.
2. Dimostra che $R_T \ge \mu_n^+$ sullo spazio generato da $e_1^+, \dots, e_n^+$.
3. Dimostra che se $T$ ha meno di $n$ autovalori positivi, allora ogni $E$ di dimensione $n$ contiene un vettore $x \ne 0$ con $R_T(x) \le 0$.
:::

::: exercise exr:cst-mercer-proof {level=3}
Dimostra il @thm:cst-mercer. Sia $k_N(x, y) = k(x, y) - \sum_{n \le N} \mu_n e_n(x) \overline{e_n(y)}$.

1. Dimostra che $k_N$ è continua e che $T_{k_N}$ è positivo.
2. Dimostra che $k_N(x, x) \ge 0$. Se $k_N(x_0, x_0) < 0$, integra $k_N$ con una funzione a campana vicino a $x_0$.
3. Deduci che $\sum_n \mu_n |e_n(x)|^2 \le k(x, x)$ e maggiora le code dell'@eq:cst-mercer con la disuguaglianza di Cauchy-Schwarz.
4. Per $x$ fissato, dimostra che la serie converge uniformemente in $y$ e che la sua somma è $k(x, y)$.
5. Concludi con il teorema di Dini (@prop:nsp-dini) sulla diagonale.
:::

::: exercise exr:cst-weak-compactness {level=3}
Sia $T \in B(H)$ compatto e autoaggiunto, con $H$ separabile.

1. Dimostra che $x \mapsto \langle x, T x \rangle$ raggiunge il suo estremo superiore sulla palla unitaria chiusa. Usa la @prop:fred-weak-to-norm e la compattezza debole sequenziale della palla (Capitolo 7).
2. Se l'estremo superiore è positivo, dimostra che è raggiunto in un vettore unitario e che questo vettore è un autovettore.
3. Deduci che un operatore compatto autoaggiunto senza autovalori diversi da $0$ è l'operatore nullo. L'operatore $M f(x) = x f(x)$ su $L^2[0, 1]$ è autoaggiunto (@sec:sptr-self-adjoint) e non ha autovalori (@ex:sptr-multiplication-no-eigenvalue). Dimostra che $\sup \{ \langle f, M f \rangle : \lVert f \rVert \le 1 \} = 1$ non è raggiunto, quindi la parte 1 non vale per $M$.
:::

::: exercise exr:cst-trace-basis {level=3}
Sia $T \in B(H)$ compatto, autoaggiunto, positivo e di classe traccia, con $H$ separabile.

1. Dimostra che $\sum_n \langle u_n, T u_n \rangle = \lVert \sqrt T \rVert_{\mathrm{HS}}^2 = \operatorname{tr} T$ per ogni sistema ortonormale completo numerabile $(u_n)$.
2. Per $K$ e il sistema $1$, $\sqrt2 \cos(n \pi x)$, calcola $\langle u_n, K u_n \rangle$ e verifica che la somma sia $\frac16$.
3. Dimostra che un operatore compatto positivo $T$ con $\sum_n \langle u_n, T u_n \rangle < \infty$ per un sistema ortonormale completo è di classe traccia.
:::

::: exercise exr:cst-schmidt-best {level=4 source=schmidt1907}
Sia $T \colon H_1 \to H_2$ compatto con valori singolari $s_n$.

1. Sia $F$ di rango al più $N$. Dimostra che un vettore unitario nello spazio generato da $e_1, \dots, e_{N+1}$ appartiene a $\ker F$ e deduci $\lVert T - F \rVert \ge s_{N+1}$.
2. Dimostra che i primi $N$ termini dell'@eq:cst-schmidt raggiungono questa minorazione.
3. Per un operatore di Hilbert-Schmidt $T$, dimostra che $\lVert T - F \rVert_{\mathrm{HS}}^2 \ge \sum_{n > N} s_n^2$. Usa $s_{m+n-1}(A + B) \le s_m(A) + s_n(B)$, che segue dalla parte 1.
4. Deduci che per $k \in L^2([0, 1]^2)$, la migliore approssimazione in $L^2$ con $\sum_{j \le N} a_j(x) b_j(y)$ è la somma dei primi $N$ termini dello sviluppo di Schmidt di $T_k$.
:::

::: exercise exr:cst-mercer-positive {level=4 source=mercer1909}
Sia $k$ continua su $[a, b]^2$ con $k(y, x) = \overline{k(x, y)}$ e supponi che $T_k$ sia positivo. Dimostra che $k$ è un nucleo di Mercer. Per punti distinti $x_i$ e numeri $c_i$, prendi $f = \sum_i c_i \varphi_{\varepsilon, i}$, dove $\varphi_{\varepsilon, i} \ge 0$ ha integrale $1$ e è nulla a distanza maggiore di $\varepsilon$ da $x_i$, e fai tendere $\varepsilon$ a $0$.
:::

::: exercise exr:cst-compute {level=2 compute=true}
Discretizza $K$ con l'@alg:cst-kernel usando $n = 10$, $100$ e $1000$ intervalli.

1. Confronta i tre autovalori più grandi con $1/(k^2 \pi^2)$. Come dipende l'errore da $n$?
2. Confronta la somma di tutti gli autovalori con $\frac16$.
3. Dimostra che la matrice dei nodi interni è l'inversa di $n^2$ volte la matrice delle differenze seconde, e trova i suoi autovalori in forma chiusa. Spiega i risultati delle parti 1 e 2.
:::

::: exercise exr:cst-lean {level=1 lean=true}
In Lean con Mathlib, sia `T : E →L[ℂ] E` compatto su uno spazio di Hilbert complesso `E`, con `(T : E →ₗ[ℂ] E).IsSymmetric`. Dimostra che la chiusura della somma degli autospazi di `T` è l'intero spazio. Usa `ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot` e `Submodule.topologicalClosure_eq_top_iff`. Poi dimostra che `T = 0` se ogni autovalore di `T` è $0$, con `ContinuousLinearMap.eq_zero_of_forall_hasEigenvalue_eq_zero`. Quale parte del @thm:cst-spectral enunciano questi risultati?
:::
