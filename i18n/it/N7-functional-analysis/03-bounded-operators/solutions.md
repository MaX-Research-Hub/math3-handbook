---
title: Soluzioni
source: content/N7-functional-analysis/03-bounded-operators/solutions.md
source_hash: "769135f8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bop-examples
1. $V x^2 = x^3/3$ e $M x^2 = x^3$. Per $K x^2$, risolvi $-u'' = x^2$ con $u(0) = u(1) = 0$. Allora $u = -x^4/12 + a x + b$ con $b = 0$ e $a = \frac1{12}$, quindi $K x^2 = (x - x^4)/12$.
2. $S x = (0, 1, 2, 3, 0, \ldots)$, quindi $S^* S x = x$. $S^* x = (2, 3, 0, \ldots)$, quindi $S S^* x = (0, 2, 3, 0, \ldots)$.
3. Per $y < x$, $V f(x) - V f(y) = \int_y^x f = \int_0^1 \mathbb{1}_{[y, x]} f$. Per la disuguaglianza di Cauchy-Schwarz questo è al più $\lVert \mathbb{1}_{[y, x]} \rVert \, \lVert f \rVert = \sqrt{x - y} \, \lVert f \rVert$ in valore assoluto. Quindi $V f$ è uniformemente continua.
:::

::: answer chk:bop-norm
1. La matrice diagonale manda $(x_1, x_2)$ in $(3 x_1, -4 x_2)$, quindi la sua norma è al più $4$, e $e_2$ dà $4$. Per la riga, $|x_1 + 2 x_2 + 2 x_3| \le 3 \lVert x \rVert_2$ per la disuguaglianza di Cauchy-Schwarz, con uguaglianza in $x = (1, 2, 2)/3$. Quindi la sua norma è $3$, la norma euclidea della riga.
2. $|2 - x| \le 2$ su $[0, 1]$, e $|2 - x| > 2 - c$ su $[0, c)$ per ogni $c > 0$, quindi $\lVert g \rVert_\infty = 2$. Per la @prop:bop-mult-norm, $\lVert M_g \rVert = 2$. Se $f \ne 0$, $(2 - x)^2 f(x)^2 < 4 f(x)^2$ dove $x > 0$ e $f(x) \ne 0$, su un insieme di misura positiva. Quindi $\lVert M_g f \rVert < 2 \lVert f \rVert$.
3. $\lVert T_y x \rVert = |\varphi(x)| \, \lVert y \rVert$. Prendi l'estremo superiore per $\lVert x \rVert \le 1$.
:::

::: answer chk:bop-inverse
1. Con $\lambda = 1$ e $g = e^x$, $f(x) = e^x + \int_0^x e^{x - y} e^y \, dy = (1 + x) e^x$. Verifica: $V f(x) = \int_0^x (1 + y) e^y \, dy = x e^x$, e $f - V f = e^x$.
2. Sì. $M + 2 I = M_g$ con $g(x) = x + 2 \ge 2$. Per l'@exr:bop-mult-range il suo inverso è $M_{1/(x + 2)}$, e per la @prop:bop-mult-norm la sua norma è $\lVert 1/(x + 2) \rVert_\infty = \frac12$.
3. $\lVert \lambda V \rVert = 2 |\lambda|/\pi$ per l'@ex:bop-volterra-norm, ed è minore di $1$ esattamente quando $|\lambda| < \pi/2$. Per $|\lambda|$ più grande serve una stima sulle potenze $V^n$.
:::

::: answer chk:bop-dual
1. Il funzionale è $\varphi_b$ con $b = (1, -2, 3, 0, \ldots)$. La sua norma è $\lVert b \rVert_\infty = 3$ su $\ell^1$, $\lVert b \rVert_2 = \sqrt{14}$ su $\ell^2$ e $\lVert b \rVert_1 = 6$ su $c_0$.
2. Qui $b_k = 2^{-k}$. Su $\ell^1$ la norma è $\lVert b \rVert_\infty = \frac12$, raggiunta in $e_1$. Su $\ell^2$ è $(\sum_k 4^{-k})^{1/2} = 1/\sqrt3$, raggiunta in $x = b/\lVert b \rVert_2$. Su $c_0$ è $\lVert b \rVert_1 = 1$, ma non è raggiunta: $\sum_k 2^{-k} x_k = 1$ con $|x_k| \le 1$ impone $x_k = 1$ per ogni $k$.
3. Nell'ultimo passaggio: $c_{00}$ è denso in $\ell^p$ per $p < \infty$. In $\ell^\infty$ la successione $(1, 1, \ldots)$ ha distanza $1$ da $c_{00}$.
:::

::: answer chk:bop-measures
1. La misura è $\delta_0 + \delta_{1/2} + \delta_1$, di variazione totale $3$. Quindi la norma è $3$ e $u = 1$ la raggiunge.
2. La misura è $x \, dx - \delta_1$. Le due parti sono mutuamente singolari, quindi la norma è $\int_0^1 x \, dx + 1 = \frac32$. Non è raggiunta: una $u$ con $|u| \le 1$ e valore $\frac32$ richiede $u = 1$ quasi ovunque e $u(1) = -1$, e nessuna $u$ continua lo fa.
3. Da $-|u| \le u \le |u|$ e dalla positività, $|f(u)| \le f(|u|)$. Da $|u| \le \lVert u \rVert_\infty \cdot 1$, $f(|u|) \le \lVert u \rVert_\infty f(1)$. Quindi $\lVert f \rVert \le f(1)$, e $u = 1$ dà l'uguaglianza.
:::

::: answer chk:bop-kernel-range
1. $\ker S^* = \{ t e_1 : t \in \mathbb{R} \}$ e l'immagine è $\ell^2$, poiché $S^* (S x) = x$. Entrambi sono chiusi.
2. $F = x^{1/2}$ è assolutamente continua con $F(0) = 0$, ma $F'(x)^2 = 1/(4x)$ non è integrabile. Quindi $F' \notin L^2$ e $x^{1/2}$ non appartiene all'immagine. Per $x^{3/4}$, $F'(x)^2 = \frac{9}{16} x^{-1/2}$ è integrabile, quindi $x^{3/4} = V(\frac34 x^{-1/4})$ appartiene all'immagine.
3. $M + I = M_{x + 1}$ e $|x + 1| \ge 1$, quindi $\lVert (M + I) f \rVert \ge \lVert f \rVert$, con $c = 1$. $M - \frac12 I = M_{x - 1/2}$ non è limitato inferiormente: per $f_n = \sqrt{n} \, \mathbb{1}_{[1/2, 1/2 + 1/n]}$, $\lVert f_n \rVert = 1$ e $\lVert (M - \frac12 I) f_n \rVert^2 = n \int_0^{1/n} t^2 \, dt = 1/(3 n^2)$.
:::

::: answer chk:bop-isometry
1. L'applicazione $P$ è lineare e cambia solo l'ordine dei termini, quindi conserva la norma, e $P^2 = I$, quindi è suriettiva. Per polarizzazione conserva i prodotti scalari. Dunque $P$ è unitaria.
2. No. $S^* e_1 = 0$, mentre $\lVert e_1 \rVert = 1$.
3. $\langle f, u_1 \rangle = \frac12$. $\langle f, u_2 \rangle = \sqrt2 \int_0^{1/2} \cos(2\pi x) \, dx = 0$. $\langle f, u_3 \rangle = \sqrt2 \int_0^{1/2} \sin(2\pi x) \, dx = \sqrt2 \cdot 2/(2\pi) = \sqrt2/\pi$.
:::

## Esercizi

::: solution exr:bop-mult-square
$\lVert g \rVert_\infty = 1$, quindi $\lVert M_g \rVert = 1$ per la @prop:bop-mult-norm. Per $f \ne 0$, si ha $x^4 f(x)^2 < f(x)^2$ dove $0 < x < 1$ e $f(x) \ne 0$, dunque $\lVert M_g f \rVert < \lVert f \rVert$. Per $f = 1$, $\lVert M_g 1 \rVert^2 = \int_0^1 x^4 \, dx = \frac15$, quindi il rapporto è $1/\sqrt5 \approx 0.447$. Per $f_n$, $\lVert f_n \rVert = 1$ e
$$ \lVert M_g f_n \rVert^2 = n \int_{1 - 1/n}^1 x^4 \, dx = \frac{n}{5} \Big( 1 - \big( 1 - \tfrac1n \big)^5 \Big) \ge \big( 1 - \tfrac1n \big)^4 . $$
Quindi il rapporto è almeno $(1 - 1/n)^2$ e tende a $1$.
:::

::: solution exr:bop-volterra-small
$V^2 1 = x^2/2$, $V^3 1 = x^3/6$ e $V^2 x = V(x^2/2) = x^3/6$. Allora $\lVert V^3 1 \rVert^2 = \int_0^1 x^6/36 \, dx = \frac1{252}$, quindi $\lVert V^3 1 \rVert = 1/\sqrt{252} \approx 0.0630$. Poiché $\lVert 1 \rVert = 1$, il valore sta sotto la stima $1/3! \approx 0.167$. La stima più precisa $1/(2! \sqrt{30}) \approx 0.0913$ della @prop:bop-volterra-powers è più vicina.
:::

::: solution exr:bop-functional-norm
La misura è $\nu = \delta_0 + \delta_1 - 2 m$, con $m$ misura di Lebesgue. Le tre parti sono mutuamente singolari, quindi $\lVert f \rVert = |\nu|([0, 1]) = 1 + 1 + 2 = 4$. La norma non è raggiunta: il valore $4$ con $|u| \le 1$ richiede $u(0) = u(1) = 1$ e $u = -1$ quasi ovunque, e nessuna funzione continua $u$ lo fa. Sia $u = -1$ su $[\delta, 1 - \delta]$, $u(0) = u(1) = 1$, e $u$ lineare su $[0, \delta]$ e su $[1 - \delta, 1]$. I due tratti lineari hanno integrale $0$, quindi $\int_0^1 u = -(1 - 2\delta)$, e $f(u) = 2 + 2 (1 - 2\delta) = 4 - 4\delta$. Per $\delta = 0.02$ si ottiene $3.92$.
:::

::: solution exr:bop-matrix-norm
$A^{\mathsf{T}} A$ ha per righe $(1, 2)$ e $(2, 5)$, con autovalori $3 \pm 2\sqrt2 = (1 \pm \sqrt2)^2$. Quindi $\lVert A \rVert = 1 + \sqrt2 \approx 2.414$. Con la norma del massimo, $\lVert A x \rVert_\infty \le \max(|x_1| + 2|x_2|, |x_2|) \le 3 \lVert x \rVert_\infty$, e $x = (1, 1)$ dà $3$: la norma è la massima somma sulle righe, $3$. Con $\lVert \cdot \rVert_1$, $\lVert A x \rVert_1 \le |x_1| + 3 |x_2| \le 3 \lVert x \rVert_1$, e $x = e_2$ dà $3$: la norma è la massima somma sulle colonne, $3$.
:::

::: solution exr:bop-dual-c
1. $|f_a(x)| \le |a_0| \, |\lim x| + \sum_{k \ge 1} |a_k| |x_k| \le \lVert a \rVert_1 \lVert x \rVert_\infty$. Per la disuguaglianza opposta fissa $n$ e poni $x = (\operatorname{sgn} a_1, \dots, \operatorname{sgn} a_n, \operatorname{sgn} a_0, \operatorname{sgn} a_0, \ldots)$. Allora $\lim x = \operatorname{sgn} a_0$ e $f_a(x) \ge |a_0| + \sum_{k \le n} |a_k| - \sum_{k > n} |a_k|$, che tende a $\lVert a \rVert_1$.
2. La restrizione di $f$ a $c_0$ è $\varphi_b$ per un $b \in \ell^1$, con $b_k = f(e_k)$ (@thm:bop-dual-ell1, @exr:nsp-dual-c0). Poni $a_k = b_k$ per $k \ge 1$ e $a_0 = f(\mathbf{1}) - \sum_{k \ge 1} b_k$. Per $x = L \mathbf{1} + y$ con $L = \lim x$,
$$ f(x) = L f(\mathbf{1}) + \sum_{k \ge 1} b_k (x_k - L) = L a_0 + \sum_{k \ge 1} a_k x_k = f_a(x) . $$
Se $f = f_a$, allora $a_k = f(e_k)$ per $k \ge 1$ e $a_0 = f(\mathbf{1}) - \sum_{k \ge 1} a_k$, quindi $a$ è unico.
3. Due spazi non isometricamente isomorfi possono avere duali isometricamente isomorfi. Dunque il duale non determina lo spazio.
:::

::: solution exr:bop-resolvent-lambda
Per la @prop:bop-volterra-powers, $\lambda^n V^n$ ha nucleo $\lambda^n (x - y)^{n-1}/(n - 1)!$ per $y < x$. Una somma di operatori integrali ha come nucleo la somma dei nuclei, e un'induzione su $N$ dà la tesi. Per $f - 2 V f = x$, il @thm:bop-volterra-inverse con $\lambda = 2$ dà
$$ f(x) = x + 2 \int_0^x e^{2(x - y)} y \, dy = x + \Big( \frac{e^{2x} - 1}{2} - x \Big) = \frac{e^{2x} - 1}{2} . $$
Verifica: $F = V f = (e^{2x} - 1)/4 - x/2$ soddisfa $F(0) = 0$, e $F' = f$ si accorda con $x + 2 F = (e^{2x} - 1)/2$.
:::

::: solution exr:bop-schur-hilbert-kernel
Il nucleo $1/(x + y)$ è positivo e simmetrico. Per l'integrale dato, $\int_0^\infty y^{-1/2}/(x + y) \, dy = \pi x^{-1/2}$, quindi entrambe le condizioni della @prop:bop-schur sono soddisfatte con $\alpha = \beta = \pi$. Quindi $\lVert T \rVert \le \pi$. Questa è la forma continua della disuguaglianza di Hilbert, e $\pi$ è di nuovo la costante ottimale.
:::

::: solution exr:bop-mult-range
1. Se $|g| \ge c$, allora $1/g \in L^\infty$ e $M_{1/g} M_g = M_g M_{1/g} = I$. Viceversa, sia $R = M_g^{-1}$. Allora $\lVert f \rVert = \lVert R M_g f \rVert \le \lVert R \rVert \, \lVert M_g f \rVert$. Sia $0 < c < 1/\lVert R \rVert$ e $A = \{ |g| < c \}$. Se $m(A) > 0$, allora $f = \mathbb{1}_A$ dà $\lVert M_g f \rVert \le c \lVert f \rVert < \lVert f \rVert / \lVert R \rVert$, e questo è assurdo. Quindi $|g| \ge c$ quasi ovunque.
2. Se $g \ne 0$ quasi ovunque, $g f = 0$ impone $f = 0$ quasi ovunque. Se $Z = \{ g = 0 \}$ ha misura positiva, allora $M_g \mathbb{1}_Z = 0$. Per la densità, sia $A_n = \{ |g| \ge 1/n \}$ e $u \in L^2[0, 1]$. Allora $u \mathbb{1}_{A_n} = M_g (u \mathbb{1}_{A_n}/g)$ e $|u \mathbb{1}_{A_n}/g| \le n |u|$. Gli insiemi $A_n$ crescono verso un insieme il cui complementare ha misura nulla, quindi $\lVert u - u \mathbb{1}_{A_n} \rVert \to 0$ per la convergenza monotona.
3. L'immagine è $\{ u : u/(x - \frac12) \in L^2[0, 1] \}$. È densa per la parte 2. Non contiene $1$, poiché $1/(x - \frac12)^2$ non è integrabile vicino a $\frac12$. Un sottospazio denso che non è l'intero spazio non è chiuso.
:::

::: solution exr:bop-weighted-shift
1. $\lVert T x \rVert_2^2 = \sum_k w_k^2 x_k^2 \le \sup_k w_k^2 \lVert x \rVert_2^2$, e $T e_k = w_k e_{k+1}$ dà $\lVert T \rVert \ge |w_k|$. Inoltre $T^n e_k = w_k w_{k+1} \cdots w_{k+n-1} e_{k+n}$. Quindi $T^n$ è di nuovo uno shift pesato, di $n$ posti, con questi prodotti come pesi, e lo stesso ragionamento ne dà la norma.
2. Per $w_k = 1/k$ il prodotto è $1/(k (k + 1) \cdots (k + n - 1))$, massimo per $k = 1$, dove vale $1/n!$. Quindi $\sum_n \lVert \lambda^n T^n \rVert \le e^{|\lambda|}$, e la @prop:cmap-neumann dice che $I - \lambda T$ è invertibile.
3. $(I - \lambda T)^{-1} e_1 = \sum_n \lambda^n T^n e_1 = \sum_{n \ge 0} (\lambda^n/n!) e_{n+1}$, la successione $(1, \lambda, \lambda^2/2!, \lambda^3/3!, \ldots)$. Verifica: se $y_{n+1} = \lambda^n/n!$, allora $\lambda (T y)_{n+1} = \lambda \cdot \frac1n \cdot \lambda^{n-1}/(n - 1)! = y_{n+1}$ per $n \ge 1$, quindi $y - \lambda T y = e_1$.
:::

::: solution exr:bop-unbounded-functional
1. $|f(x_n)| = n$ mentre $\lVert x_n \rVert = 1$, quindi nessun $C$ soddisfa $|f(x)| \le C \lVert x \rVert$ per ogni $x$.
2. Sia $z \in X$ e sia $v_n = x_n/n$. Allora $f(v_n) = 1$ e $\lVert v_n \rVert = 1/n$. I vettori $z - f(z) v_n$ stanno in $\ker f$ e tendono a $z$. Dunque $\ker f$ è denso. Non è tutto $X$, poiché $f(x_1) = 1$, quindi non è chiuso.
:::

::: solution exr:bop-k-norm
La funzione $u = \sin(\pi x)/\pi^2$ risolve $-u'' = \sin(\pi x)$ con $u(0) = u(1) = 0$. La differenza di due soluzioni di questo problema è lineare e nulla a entrambi gli estremi, quindi è $0$. Poiché $K f$ risolve il problema per $f = \sin(\pi x)$ (Sezione 3.1), si ha $K \sin(\pi x) = \sin(\pi x)/\pi^2$. Il nucleo di $K$ è positivo e simmetrico, quindi la @prop:bop-schur si applica con $p = q = \sin(\pi x)$ e $\alpha = \beta = 1/\pi^2$. Dunque $\lVert K \rVert \le 1/\pi^2$, e $f = \sin(\pi x)$ dà l'uguaglianza. La stima $1/\sqrt{90} \approx 0.1054$ è superiore del $4\%$ a $1/\pi^2 \approx 0.1013$.
:::

::: solution exr:bop-hardy
1. Il nucleo è $1/x$ per $y < x$ e $0$ altrimenti. Allora $\int_0^x x^{-1} y^{-1/2} \, dy = 2 x^{-1/2}$ e $\int_y^\infty x^{-1} x^{-1/2} \, dx = 2 y^{-1/2}$. Quindi $\alpha = \beta = 2$ e $\lVert P \rVert \le 2$.
2. $\lVert f_\varepsilon \rVert^2 = \int_1^\infty x^{-1-2\varepsilon} \, dx = 1/(2\varepsilon)$. Per $x \ge 1$,
$$ P f_\varepsilon(x) = \frac1x \int_1^x y^{-1/2-\varepsilon} \, dy = \frac{x^{-1/2-\varepsilon} - x^{-1}}{\frac12 - \varepsilon} . $$
La funzione $x^{-1}$ su $[1, \infty)$ ha norma $1$. Per la disuguaglianza triangolare, $\lVert P f_\varepsilon \rVert \ge (1/\sqrt{2\varepsilon} - 1)/(\frac12 - \varepsilon)$. Quindi $\lVert P f_\varepsilon \rVert / \lVert f_\varepsilon \rVert \ge (1 - \sqrt{2\varepsilon})/(\frac12 - \varepsilon)$, che tende a $2$ per $\varepsilon \to 0$. Quindi $\lVert P \rVert = 2$.
:::

::: solution exr:bop-bounded-below-open
1. $\lVert A x \rVert \ge \lVert T x \rVert - \lVert (T - A) x \rVert \ge (c - \lVert A - T \rVert) \lVert x \rVert$. Quindi la palla di raggio $c$ attorno a $T$ è formata da operatori limitati inferiormente.
2. $\lVert (S - \lambda I) x \rVert \ge \lVert S x \rVert - |\lambda| \, \lVert x \rVert = (1 - |\lambda|) \lVert x \rVert$. Poiché $|\lambda| < 1$, $v \in \ell^2$ e $v \ne 0$. Sia $y = (S - \lambda I) x$, quindi $y_1 = -\lambda x_1$ e $y_{k + 1} = x_k - \lambda x_{k + 1}$. La serie $\sum_k y_k \lambda^{k - 1}$ converge assolutamente e, con le cancellazioni a catena, vale $-\lambda x_1 + \sum_{k \ge 1} (x_k \lambda^k - x_{k + 1} \lambda^{k + 1}) = 0$. Poiché $v_k = \overline{\lambda}^{k - 1}$, questa somma è il prodotto scalare di $y$ e $v$, quindi $y$ è ortogonale a $v$. Per il @thm:bop-closed-range l'immagine è chiusa. Non contiene $v$, poiché $\langle v, v \rangle \ne 0$.
3. $S - \lambda I = -\lambda (I - S/\lambda)$ e $\lVert S/\lambda \rVert = 1/|\lambda| < 1$. Quindi per la @prop:cmap-neumann è invertibile.
:::

::: solution exr:bop-dual-c0-attain
1. Se solo $a_1, \dots, a_n$ possono essere non nulli, i segni di $a_1, \dots, a_n$ seguiti da zeri danno $\lVert a \rVert_1$. Viceversa, sia $\lVert x \rVert_\infty \le 1$ e $\varphi_a(x) = \lVert a \rVert_1$. Allora $\sum_k (|a_k| - a_k x_k) = 0$ con tutti i termini $\ge 0$, quindi $|x_k| = 1$ ovunque $a_k \ne 0$. Poiché $x_k \to 0$, solo un numero finito di $a_k$ è non nullo.
2. Se $|b_k| = \lVert b \rVert_\infty$, allora in $x = (\operatorname{sgn} b_k) e_k$ la norma è raggiunta. Viceversa, sia $b \ne 0$, $\lVert x \rVert_1 \le 1$ e $\varphi_b(x) = \lVert b \rVert_\infty$. Allora $\lVert b \rVert_\infty \le \sum_k |b_k| |x_k| \le \lVert b \rVert_\infty \sum_k |x_k| \le \lVert b \rVert_\infty$. Quindi $|b_k| = \lVert b \rVert_\infty$ ovunque $x_k \ne 0$, e qualche $x_k \ne 0$.
3. Per $b \ne 0$, sia $x_k = \operatorname{sgn}(b_k) |b_k|^{q-1}/\lVert b \rVert_q^{q-1}$, il vettore di prova della dimostrazione del @thm:bop-dual-ellp. Poiché $(q - 1) p = q$, $\lVert x \rVert_p = \lVert b \rVert_q^{q/p - q + 1} = 1$, e $\varphi_b(x) = \lVert b \rVert_q^q/\lVert b \rVert_q^{q-1} = \lVert b \rVert_q$.
:::

::: solution exr:bop-riesz-1909
1. In una somma di Riemann-Stieltjes $\sum_i u(t_i) (\alpha(x_i) - \alpha(x_{i-1}))$ solo gli intervalli con estremo $\frac12$ danno termini diversi da $0$. Se $\frac12 = x_j$, questi termini danno $u(t_j) - u(t_{j+1})$. I punti $t_j$ e $t_{j+1}$ distano da $\frac12$ al più quanto l'ampiezza della partizione, quindi questa differenza tende a $0$ per la continuità di $u$. Se $\frac12$ non è punto della partizione, la somma è $0$. Dunque l'integrale è $0$. La partizione $0 < \frac12 < 1$ dà variazione $2$, e nessuna partizione dà di più. Quindi $\alpha$ non è determinato dal funzionale, e l'uguaglianza $V_a^b(\alpha) = \lVert f \rVert$ richiede la normalizzazione della Sezione 3.5.
2. Per la @prop:bv-smooth-integrator, $\int_0^1 u \, d\alpha = \int_0^1 u \, \alpha' = \int_0^1 u w$. Per la @prop:bv-lipschitz, $V_0^1(\alpha) = \int_0^1 |w|$. Il funzionale ha densità $w$, quindi la sua norma è $\int_0^1 |w|$ (@prop:radn-density-parts).
3. Per linearità i momenti determinano $\Lambda$ sui polinomi. Questi sono densi in $C[0, 1]$ per il teorema di Weierstrass (@thm:sw-weierstrass), e $\Lambda$ è continuo. Dunque due funzionali con gli stessi momenti sono uguali. Per $\Lambda(u) = \int_0^1 u - u(\frac12)$, i momenti sono $\Lambda(x^k) = 1/(k + 1) - 2^{-k}$. Il momento di ordine $0$ è $0$.
:::

::: solution exr:bop-schur-1911
1. $\lVert a \rVert_2^2 = \sum_k k^{-1-\varepsilon} \le 1 + \int_1^\infty x^{-1-\varepsilon} \, dx = 1 + 1/\varepsilon$.
2. Per $x \in [i, i + 1]$ e $y \in [j, j + 1]$, si ha $x^{-s} \le i^{-s}$, $y^{-s} \le j^{-s}$ e $x + y \ge i + j - 1$. Quindi ogni termine $a_i a_j/(i + j - 1)$ è almeno l'integrale di $x^{-s} y^{-s} (x + y)^{-1}$ sul quadrato unitario $[i, i + 1] \times [j, j + 1]$. Questi quadrati ricoprono $[1, \infty)^2$.
3. Con $y = x t$, l'integrale interno è $x^{-s} \int_{1/x}^\infty t^{-s}/(1 + t) \, dt$. Poiché $\int_0^{1/x} t^{-s}/(1 + t) \, dt \le \int_0^{1/x} t^{-s} \, dt = x^{s-1}/(1 - s)$, l'integrale doppio è almeno
$$ I(s) \int_1^\infty x^{-2s} \, dx - \frac{1}{1 - s} \int_1^\infty x^{-1-s} \, dx = \frac{I(s)}{\varepsilon} - \frac{1}{s (1 - s)} . $$
4. Per i punti da 1 a 3,
$$ \lVert H \rVert \ge \frac{\langle H a, a \rangle}{\lVert a \rVert_2^2} \ge \frac{I(s)/\varepsilon - 1/(s (1 - s))}{1 + 1/\varepsilon} = \frac{I(s) - \varepsilon/(s (1 - s))}{1 + \varepsilon} . $$
Per $\frac14 \le s \le \frac34$, l'integrando di $I$ è al più $(t^{-1/4} + t^{-3/4})/(1 + t)$, che è integrabile, quindi $I$ è continua in $\frac12$ per convergenza dominata. Con $t = r^2$, $I(\frac12) = 2 \int_0^\infty dr/(1 + r^2) = \pi$. Per $s \to \frac12$, $\varepsilon \to 0$ e il termine a destra tende a $\pi$. Per il @thm:bop-hilbert-inequality, $\lVert H \rVert = \pi$.
:::

::: solution exr:bop-compute
`Norm` con $\tau = 10^{-12}$ sulle sezioni di `Hilbert` ha dato questi valori.

| $n$ | $\lVert H_n \rVert$ | $\pi - \lVert H_n \rVert$ | $(\pi - \lVert H_n \rVert) \log n$ |
|---|---|---|---|
| 10 | $1.7519197$ | $1.38967$ | $3.200$ |
| 100 | $2.1826961$ | $0.95890$ | $4.416$ |
| 1000 | $2.4431516$ | $0.69844$ | $4.825$ |
| 2000 | $2.5013338$ | $0.64026$ | $4.867$ |

Lo scarto decresce più lentamente di qualsiasi potenza di $n$. In questo intervallo è vicino a $5/\log n$. Se questa tendenza proseguisse, uno scarto di $0.1$ richiederebbe $n$ vicino a $e^{50}$. Il metodo delle potenze continua comunque a convergere rapidamente, poiché il rapporto $(\sigma_2/\sigma_1)^2$ vale $0.04$ per $n = 10$ e $0.26$ per $n = 1000$.

Per le matrici dell'@alg:bop-discretize i valori sono questi.

| $n$ | $V$ | $K$ |
|---|---|---|
| 10 | $0.6353102$ | $0.1021586$ |
| 100 | $0.6366067$ | $0.1013295$ |
| 1000 | $0.6366196$ | $0.1013213$ |
| limite | $2/\pi = 0.6366198$ | $1/\pi^2 = 0.1013212$ |

I valori di $V$ crescono verso $2/\pi$ dal basso, come richiede la disuguaglianza $\lVert P V P \rVert \le \lVert V \rVert$. I valori di $K$ decrescono verso $1/\pi^2$ dall'alto, con errori $8.4 \cdot 10^{-4}$, $8.3 \cdot 10^{-6}$ e $8.3 \cdot 10^{-8}$. Ogni errore è circa $1/100$ dell'errore precedente, quindi è dell'ordine di $h^2$.
:::

::: solution exr:bop-lean
In Mathlib, `E →L[ℝ] F` è lo spazio delle applicazioni lineari limitate, con la norma operatore `ContinuousLinearMap.opNorm`. Il lemma `le_opNorm` è la maggiorazione che la definisce. Un funzionale `f : StrongDual ℝ E` è un'applicazione `E →L[ℝ] ℝ`, quindi lo stesso lemma si applica.

```lean
import Mathlib.Analysis.Normed.Operator.Basic

variable {E F : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]
  [NormedAddCommGroup F] [NormedSpace ℝ F]

example (T : E →L[ℝ] F) (x : E) : ‖T x‖ ≤ ‖T‖ * ‖x‖ :=
  T.le_opNorm x

example (f : StrongDual ℝ E) (x : E) : ‖f x‖ ≤ ‖f‖ * ‖x‖ :=
  f.le_opNorm x
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
