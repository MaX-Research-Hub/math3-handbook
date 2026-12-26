---
title: Soluzioni
source: content/N7-functional-analysis/10-compact-spectral-theorem/solutions.md
source_hash: "5a904d15"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cst-examples
1. Per $\lambda = 0$ le soluzioni sono $u = c_0 + c_1 x$, e le condizioni danno $c_0 = 0$ e $c_1 = 0$. Per $\lambda = -\nu^2 < 0$, $u(0) = 0$ dà $u = c \sinh(\nu x)$, e $u'(1) = c \nu \cosh\nu = 0$ dà $c = 0$. Per $\lambda = \omega^2 > 0$, $u = c \sin(\omega x)$ e $u'(1) = c \omega \cos\omega = 0$. Quindi $\omega = (n - \frac12) \pi$, e gli autovalori sono $\lambda = (n - \frac12)^2 \pi^2$ con le soluzioni $\sin((n - \frac12) \pi x)$, $n \ge 1$.
2. No. Per la @prop:cst-string, $u = \lambda K u$ con $\lambda \ne 0$ vale esattamente quando $-u'' = \lambda u$. Qui $-u'' = \pi^2 \sin(\pi x) + 4 \pi^2 \sin(2 \pi x)$, che non è un multiplo di $u$. Inoltre $K u \ne 0$, poiché $-(K u)'' = u \ne 0$. Quindi $K u$ non è un multiplo di $u$.
3. $4/\pi^3 - \frac18 = 0.004006$. Per $x = \frac12$, $\sin(n \pi/2)$ vale $1, -1, 1, \ldots$ per $n = 1, 3, 5, \ldots$, quindi la serie è $\frac{4}{\pi^3} (1 - \frac{1}{27} + \frac{1}{125} - \cdots)$. I suoi termini si alternano di segno e decrescono in modulo, quindi la somma è compresa tra la prima e la seconda somma parziale. Così il primo termine è maggiore della somma $\frac18$.
:::

::: answer chk:cst-theorem
1. $T$ ha autovalori $1/n$ con autovettori $\delta_n$, i vettori della base canonica di $\ell^2$, e $\lVert T \rVert = 1$. Quindi $\mu_n = 1/n$ ed $e_n = \delta_n$, a meno di fattori di modulo $1$. Qui $\ker T = \{0\}$ e gli $e_n$ sono completi.
2. Per la @prop:cst-norm-eigenvalue, $1$ oppure $-1$ è un autovalore. Poiché $1$ non lo è, $-1$ è un autovalore e $\langle x, T x \rangle$ assume il valore $-1$ in un autovettore unitario.
3. $T x = 0$ esattamente quando $\langle u, x \rangle = \langle v, x \rangle = 0$, poiché $u$ e $v$ sono linearmente indipendenti. Quindi $\ker T = \{u, v\}^\perp$. Inoltre $T u = u$ e $T v = -v$, quindi $\mu_1 = 1$, $\mu_2 = -1$, $e_1 = u$, $e_2 = v$ (oppure nell'altro ordine, poiché $|\mu_1| = |\mu_2|$). Lo sviluppo è la formula per $T$ stessa.
:::

::: answer chk:cst-min-max
1. $K 1 = \frac12 x (1 - x)$, quindi $R_K(1) = \langle 1, K 1 \rangle / \langle 1, 1 \rangle = \int_0^1 \frac12 x (1 - x) \, dx = \frac{1}{12} = 0.083333$. Per la @prop:cst-rayleigh-bound è una minorazione di $\mu_1 = 1/\pi^2 = 0.101321$, ed è più bassa del $17.8$ per cento. La funzione di prova $1$ non si annulla agli estremi, quindi è lontana da $\sin(\pi x)$.
2. Gli autovalori positivi sono $1, \frac13, \frac15, \ldots$, quindi $\mu_1^+ = 1$ e $\mu_2^+ = \frac13$, con $e_1^+ = \delta_1$ ed $e_2^+ = \delta_3$.
3. Per $j = 1$ l'algoritmo dà $\rho_1 = \max \{ R_T(x) : x \in E_m, \, x \ne 0 \}$. Se $E_m \subseteq E_{m'}$, allora il massimo su $E_{m'}$ è preso su più vettori, quindi è almeno altrettanto grande.
:::

::: answer chk:cst-functions
1. Con $f(\mu) = \mu^2$ e $\ker K = \{0\}$, si ha $K^2 f = \sum_n \frac{1}{n^4 \pi^4} \langle e_n, f \rangle e_n$ con $e_n = \sqrt2 \sin(n \pi x)$. Gli autovalori sono $1/(n^4 \pi^4)$.
2. I moduli sono $1, \frac12, \frac13, \ldots$, quindi $s_1 = 1$, $s_2 = \frac12$ e $s_3 = \frac13$.
3. Sì: $V$ è compatto, quindi $V V^*$ è compatto per la @prop:fred-ideal. La sua norma è $\lVert V^* \rVert^2 = \lVert V \rVert^2 = 4/\pi^2$, per il @thm:sptr-adjoint e la @prop:cst-volterra-norm.
:::

::: answer chk:cst-hilbert-schmidt
1. No. Per i vettori unitari $\delta_n$, $\sum_n \lVert \delta_n \rVert^2 = \infty$. L'identità non è nemmeno compatta, poiché $\lVert \delta_n - \delta_m \rVert = \sqrt2$ per $n \ne m$, e quindi $(\delta_n)$ non ha sottosuccessioni convergenti.
2. $\lVert T \rVert_{\mathrm{HS}}^2 = \int_0^1 \!\! \int_0^1 x^2 y^2 \, dy \, dx = \frac19$, quindi $\lVert T \rVert_{\mathrm{HS}} = \frac13$. Inoltre $T f = \langle x, f \rangle \, x$ ha rango uno, con unico autovalore non nullo $\lVert x \rVert^2 = \frac13$, quindi anche $\lVert T \rVert = \frac13$. Per gli operatori di rango uno le due norme coincidono.
3. Per un sistema ortonormale completo $(u_n)$, $\sum_n \lVert S T u_n \rVert^2 \le \lVert S \rVert^2 \sum_n \lVert T u_n \rVert^2 = \lVert S \rVert^2 \lVert T \rVert_{\mathrm{HS}}^2$.
:::

::: answer chk:cst-mercer
1. $x - y$ non lo è, poiché $k(y, x) = -k(x, y)$, che differisce da $\overline{k(x, y)}$ per $x \ne y$. Inoltre $k(x, x) = 0$ per ogni $x$. Il nucleo $x y$ lo è, poiché $\sum_{i, j} \overline{c_i} x_i x_j c_j = |\sum_j c_j x_j|^2 \ge 0$.
2. Il nucleo è $e^x e^y$, un nucleo di Mercer con lo stesso ragionamento. La sua traccia è $\int_0^1 e^{2x} \, dx = (e^2 - 1)/2 = 3.194528$. L'operatore $T f = \langle e^x, f \rangle e^x$ ha rango uno, quindi il suo unico autovalore non nullo è la traccia, $\lVert e^x \rVert^2 = (e^2 - 1)/2$.
3. No. I suoi valori singolari sono $1/((n - \frac12) \pi)$ per la @prop:cst-volterra-norm, e $\sum_n 1/((n - \frac12) \pi) = \infty$, come per la serie armonica. È un operatore di Hilbert-Schmidt, con $\lVert V \rVert_{\mathrm{HS}}^2 = \frac12$.
:::

::: answer chk:cst-integral-equations
1. Qui $g = e_2/\sqrt2$, quindi $\langle e_n, g \rangle = 0$ per $n \ne 2$. Per il @thm:cst-hilbert-schmidt-solution esiste una soluzione esattamente quando $\lambda \ne 4 \pi^2$. È $f = 4 \pi^2 \sin(2 \pi x) / (4 \pi^2 - \lambda)$. Per $\lambda = n^2 \pi^2$ con $n \ne 2$, puoi aggiungere ogni multiplo di $\sin(n \pi x)$.
2. $N(100) = \lfloor 10/\pi \rfloor = \lfloor 3.183 \rfloor = 3$. Gli autovalori $\pi^2$, $4 \pi^2$ e $9 \pi^2 = 88.8$ sono minori di $100$, mentre $16 \pi^2 = 157.9$ no.
3. Il coefficiente $\langle e_1, x \rangle = \sqrt2/\pi$ non è $0$ e il fattore $\lambda \mu_1 / (1 - \lambda \mu_1) = \lambda/(\pi^2 - \lambda)$ tende all'infinito. Quindi $\lVert f \rVert \to \infty$ e $f$ è vicino a un multiplo grande di $\sin(\pi x)$. Nella forma chiusa, $\sin\sqrt\lambda \to 0$ al denominatore.
:::

::: answer chk:cst-link-n4
1. Gli autovalori del problema sono $\lambda_n = n^2 \pi^2 / 4$, con autofunzioni $\sin(n \pi t / 2)$. Quindi $T_G$ ha autovalori $4/(n^2 \pi^2)$, $n \ge 1$.
2. Per $y = t (1 - t)$, $D(y, y) = \int_0^1 (1 - 2t)^2 + t^2 (1 - t)^2 \, dt = \frac13 + \frac{1}{30} = \frac{11}{30}$, e $\langle y, y \rangle = \frac{1}{30}$. Quindi $R[y] = 11$ e $\lambda_1 \le 11$. Questa maggiorazione supera $1 + \pi^2 = 10.8696$ dell'$1.2$ per cento.
:::

## Soluzioni

::: solution exr:cst-kernel-quadratic
1. $T f(x) = x^2 \int_0^1 f + \int_0^1 y^2 f(y) \, dy$, quindi l'immagine è contenuta nello spazio generato da $x^2$ e $1$, e contiene tutte e due le funzioni. Per $u = a x^2 + b$,
$$ T u = \Big( \frac{a}{3} + b \Big) x^2 + \frac{a}{5} + \frac{b}{3} . $$
Nella base $(x^2, 1)$ la matrice è $\begin{pmatrix} 1/3 & 1 \\ 1/5 & 1/3 \end{pmatrix}$, con autovalori $\mu = \frac13 \pm \frac{1}{\sqrt5}$, cioè $0.780547$ e $-0.113880$. L'equazione $\frac{a}{3} + b = \mu a$ dà $b = \pm a/\sqrt5$, quindi le autofunzioni sono $x^2 \pm 1/\sqrt5$. Gli altri autovettori stanno in $\ker T$, che è il complemento ortogonale dell'immagine, poiché $T$ è autoaggiunto.
2. La somma è $\frac23 = \int_0^1 2 x^2 \, dx$. La somma dei quadrati è $2 (\frac19 + \frac15) = \frac{28}{45}$, e
$$ \lVert k \rVert_{L^2}^2 = \int_0^1 \!\! \int_0^1 (x^4 + 2 x^2 y^2 + y^4) \, dy \, dx = \frac15 + \frac29 + \frac15 = \frac{28}{45} , $$
come affermano la @prop:cst-hs-compact e il @thm:cst-hilbert-schmidt-kernel.
3. No. Un nucleo di Mercer dà un operatore positivo, e $T$ ha l'autovalore negativo $\frac13 - \frac{1}{\sqrt5}$. Direttamente, nei punti $0$ e $1$ la matrice $\begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix}$ ha determinante $-1$, quindi non è semidefinita positiva.
:::

::: solution exr:cst-hs-volterra
Per la @prop:cst-volterra-norm e il @thm:cst-hilbert-schmidt-kernel,
$$ \lVert V^* V \rVert_{\mathrm{HS}}^2 = \int_0^1 \!\! \int_0^1 \big( 1 - \max(x, y) \big)^2 \, dy \, dx = 2 \int_0^1 x (1 - x)^2 \, dx = 2 \cdot \frac{1}{12} = \frac16 , $$
poiché l'integrando è $(1 - x)^2$ per $y \le x$. Gli autovalori di $V^* V$ sono $4/((2n - 1)^2 \pi^2)$, quindi la @prop:cst-hs-compact dà $\sum_n 16/((2n - 1)^4 \pi^4) = \frac16$, e $\sum_n (2n - 1)^{-4} = \pi^4/96$.
:::

::: solution exr:cst-rayleigh-second
1. Sia $s = x - \frac12$. Allora $x (1 - x) = \frac14 - s^2$ e $1 - 2x = -2s$, quindi $f$ è una funzione dispari in $s$. Per $n$ dispari, $\sin(n \pi x) = \sin(n \pi/2 + n \pi s) = \pm \cos(n \pi s)$ è una funzione pari in $s$. Quindi il prodotto è dispari in $s$ e il suo integrale su $-\frac12 \le s \le \frac12$ è $0$.
2. $K f$ risolve $-u'' = f$ con $u(0) = u(1) = 0$, e questo dà
$$ K f(x) = \frac{x}{60} - \frac{x^3}{6} + \frac{x^4}{4} - \frac{x^5}{10} , \qquad \langle f, K f \rangle = \frac{1}{8400} , \qquad \langle f, f \rangle = \frac{1}{210} . $$
Quindi $R_K(f) = \frac{1}{40} = 0.025$. Per la parte 1 e per l'@eq:cst-string-expansion, $\langle f, K f \rangle = \sum_{n \text{ pari}} \mu_n |\langle e_n, f \rangle|^2 \le \mu_2 \lVert f \rVert^2$. Quindi $R_K(f) \le \mu_2 = 1/(4 \pi^2) = 0.0253303$ e la minorazione è più bassa dell'$1.3$ per cento. La funzione $f$ ha la forma di $\sin(2 \pi x)$: è positiva su $(0, \frac12)$ e negativa su $(\frac12, 1)$.
:::

::: solution exr:cst-volterra-square
1. $T^* = (V^*)^2$ per il @thm:sptr-adjoint. Sia $w = V^2 u$ e $z = (V^*)^2 w = T^* T u$. Allora $w'' = u$ e $w(0) = w'(0) = 0$. Poiché $V^* g(x) = \int_x^1 g$, si ha $(V^* g)' = -g$ e $V^* g(1) = 0$, quindi $z'' = w$ e $z(1) = z'(1) = 0$. Ora sia $T^* T u = \mu u$ con $u \ne 0$. Allora $\mu \lVert u \rVert^2 = \lVert T u \rVert^2 > 0$, poiché $V$ è iniettivo (@prop:bop-volterra-range). Quindi $u = z/\mu$ è continua, e poi di classe $C^4$. Da $\mu u = z$: $\mu u'''' = w'' = u$, $u(1) = u'(1) = 0$, $\mu u''(0) = w(0) = 0$ e $\mu u'''(0) = w'(0) = 0$.
2. Sia $\kappa = \mu^{-1/4}$. Le soluzioni di $u'''' = \kappa^4 u$ sono $u = A \cos\kappa x + B \sin\kappa x + C \cosh\kappa x + D \sinh\kappa x$. Le condizioni in $0$ danno $C = A$ e $D = B$. Le condizioni in $1$ sono
$$ A (\cos\kappa + \cosh\kappa) + B (\sin\kappa + \sinh\kappa) = 0 , \qquad A (\sinh\kappa - \sin\kappa) + B (\cos\kappa + \cosh\kappa) = 0 . $$
Il determinante è $(\cos\kappa + \cosh\kappa)^2 - (\sinh^2\kappa - \sin^2\kappa) = 2 + 2 \cos\kappa \cosh\kappa$. Quindi esiste una soluzione $u \ne 0$ esattamente quando $1 + \cos\kappa \cosh\kappa = 0$, e in tal caso è unica a meno di un fattore. Viceversa, per questa $u$ sia $d = \mu u - T^* T u$. Allora $d'''' = 0$ con le stesse quattro condizioni, quindi $d$ è un polinomio di grado al più $3$ con $d''(0) = d'''(0) = 0$, cioè una funzione lineare con $d(1) = d'(1) = 0$, e $d = 0$. Quindi gli autovalori di $T^* T$ sono $\kappa_n^{-4}$, tutti semplici, e $s_n(T) = \kappa_n^{-2}$.
3. Il metodo di bisezione dà $\kappa_1 = 1.875104$ e $\kappa_2 = 4.694091$, quindi $s_1(T) = 0.284413$ e $s_2(T) = 0.045383$. Dunque $\lVert V^2 \rVert = 0.284413$, minore di $\lVert V \rVert^2 = 4/\pi^2 = 0.405285$.
:::

::: solution exr:cst-exp-kernel
1. Scrivi $u = A + B$ con $A(x) = e^{-x} \int_0^x e^y f(y) \, dy$ e $B(x) = e^x \int_x^1 e^{-y} f(y) \, dy$. Allora $A' = -A + f$ e $B' = B - f$, quindi $u' = B - A$ e $u'' = B - f + A - f = u - 2 f$. Inoltre $A(0) = 0$ e $B(1) = 0$, quindi $u'(0) = B(0) = u(0)$ e $u'(1) = -A(1) = -u(1)$.
2. Sia $T u = \mu u$ con $u \ne 0$. Allora $\mu \ne 0$, perché $T u = 0$ dà $u = \frac12 (-(T u)'' + T u) = 0$ per $u$ continua, e le autofunzioni sono continue. Quindi $u = T u/\mu$ è di classe $C^2$, con $\mu (-u'' + u) = 2 u$ e le due condizioni. Così $u'' = (1 - 2/\mu) u$. Se $1 - 2/\mu = \nu^2 \ge 0$, allora $u = a \cosh\nu x + b \sinh\nu x$ (oppure $a + b x$ per $\nu = 0$). La condizione in $0$ dà $a = \nu b$ (oppure $b = a$), e allora $u'(1) + u(1)$ è $b$ volte un numero positivo, quindi $u = 0$. Dunque $1 - 2/\mu = -\omega^2$ con $\omega > 0$, e $\mu = 2/(1 + \omega^2)$. Allora $u = a \cos\omega x + b \sin\omega x$ con $a = \omega b$, e $u'(1) = -u(1)$ dà
$$ b \big( (1 - \omega^2) \sin\omega + 2 \omega \cos\omega \big) = 0 , \qquad \tan\omega = \frac{2 \omega}{\omega^2 - 1} . $$
Le autofunzioni sono $\omega \cos\omega x + \sin\omega x$. Viceversa, per questi $\omega$ sia $d = T u - \mu u$. Allora $-d'' + d = 0$ con $d'(0) = d(0)$ e $d'(1) = -d(1)$, e il caso $\nu = 1$ visto prima dà $d = 0$.
3. Le prime cinque radici sono $\omega = 1.306542$, $3.673194$, $6.584620$, $9.631685$, $12.723241$, con $\mu = 0.738811$, $0.138004$, $0.045088$, $0.021329$, $0.012279$. La loro somma è $0.955511$. Tutti gli autovalori sono positivi, quindi $T$ è positivo e $k$ è un nucleo di Mercer per l'@exr:cst-mercer-positive. Per l'@eq:cst-trace, la somma di tutti gli autovalori è $\int_0^1 1 \, dx = 1$. Il resto, $0.044489$, sta nella coda: le radici sono vicine a $(n - 1) \pi$, e $\mu_n$ decade come $2/((n - 1)^2 \pi^2)$.
:::

::: solution exr:cst-periodic-kernel
1. Per $n \ge 1$, $\int_0^1 t^2 \cos(2 \pi n t) \, dt = \frac{1}{2 \pi^2 n^2}$, mentre $t$ e $1$ danno $0$. Quindi $\int_0^1 g(t) \cos(2 \pi n t) \, dt = \frac{1}{4 \pi^2 n^2}$. Inoltre $\int_0^1 g = 0$ e $g(1 - t) = g(t)$ rende uguali a $0$ i coefficienti dei seni. Per il @thm:hilb-trig-complete, dopo il cambio di variabile $x = 2 \pi t - \pi$, $g$ è la somma della sua serie di Fourier in $L^2$. La serie $\sum_n \cos(2 \pi n t)/(2 \pi^2 n^2)$ converge uniformemente a una funzione continua, e $g$ è continua con $g(0) = g(1)$. Quindi le due coincidono in ogni punto.
2. Con $\cos(2 \pi n (x - y)) = \cos 2 \pi n x \cos 2 \pi n y + \sin 2 \pi n x \sin 2 \pi n y$,
$$ k(x, y) = \sum_{n \ge 1} \frac{1}{4 \pi^2 n^2} \big( c_n(x) c_n(y) + s_n(x) s_n(y) \big) , \qquad c_n = \sqrt2 \cos 2 \pi n x , \quad s_n = \sqrt2 \sin 2 \pi n x , $$
uniformemente su $[0, 1]^2$. Quindi $T_k c_n = c_n/(4 \pi^2 n^2)$, $T_k s_n = s_n/(4 \pi^2 n^2)$ e $T_k 1 = 0$. Il sistema $1, c_n, s_n$ è completo per il @thm:hilb-trig-complete. Quindi gli autovalori sono $1/(4 \pi^2 n^2)$, ciascuno di molteplicità $2$, e $\ker T_k$ è lo spazio generato da $1$.
3. Per periodicità, $\lVert k \rVert_{L^2}^2 = \int_0^1 \int_0^1 g(x - y)^2 \, dy \, dx = \int_0^1 g(t)^2 \, dt = \frac{1}{720}$. Per la @prop:cst-hs-compact, $\frac{1}{720} = 2 \sum_n \frac{1}{16 \pi^4 n^4}$, quindi $\sum_n 1/n^4 = 8 \pi^4/720 = \pi^4/90$.
:::

::: solution exr:cst-sqrt-k
1. Per la @prop:cst-square-root, $\sqrt{K}$ ha autovalori $1/(n \pi)$ con autofunzioni $\sqrt2 \sin(n \pi x)$, e $\ker \sqrt{K} = \ker K = \{0\}$.
2. Nella base delle autofunzioni, $\lVert \sqrt K \rVert_{\mathrm{HS}}^2 = \sum_n 1/(n^2 \pi^2) = \frac16$. Ma $\sum_n 1/(n \pi) = \infty$, quindi $\sqrt K$ non è di classe traccia.
3. Per il @thm:cst-hilbert-schmidt-kernel, $\sqrt K = T_h$ con $h = \sum_n \frac{2}{n \pi} \sin(n \pi x) \sin(n \pi y)$ in $L^2([0, 1]^2)$, come nell'@eq:cst-kernel-expansion. Ora $2 \sin a \sin b = \cos(a - b) - \cos(a + b)$, quindi
$$ h(x, y) = \frac1\pi \sum_n \frac{\cos(n \pi (x - y)) - \cos(n \pi (x + y))}{n} = \frac1\pi \Big( -\log \Big| 2 \sin \frac{\pi (x - y)}{2} \Big| + \log \Big| 2 \sin \frac{\pi (x + y)}{2} \Big| \Big) . $$
Le serie in $\theta$ convergono in $L^2[-\pi, \pi]$ e sono $2\pi$-periodiche. Una funzione $F(\pi (x \pm y))$ su $[0, 1]^2$ soddisfa $\int \!\! \int |F(\pi (x \pm y))|^2 \le \frac{1}{\pi} \int_{-\pi}^{\pi} |F|^2$, quindi la sostituzione conserva la convergenza in $L^2([0, 1]^2)$. I fattori $2$ si semplificano nel quoziente.
:::

::: solution exr:cst-weyl-square
1. $-\Delta$ applicato a $\sin(m \pi x) \sin(n \pi y)$ dà la stessa funzione moltiplicata per $\pi^2 (m^2 + n^2)$. Quindi gli autovalori sono $\pi^2 (m^2 + n^2)$, e $\pi^2 (m^2 + n^2) \le t$ esattamente quando $m^2 + n^2 \le r^2$ con $r = \sqrt t/\pi$.
2. Assegna a ogni punto contato $(m, n)$ il quadrato unitario $[m - 1, m] \times [n - 1, n]$. Questi quadrati non si sovrappongono e sono contenuti nel quarto di disco $Q_r = \{ u, v \ge 0, \, u^2 + v^2 \le r^2 \}$. Quindi $N(t) \le \pi r^2/4$. Ogni punto di $Q_{r - \sqrt2}$ appartiene a un quadrato di un punto con $m^2 + n^2 \le r^2$, quindi $N(t) \ge \pi (r - \sqrt2)^2/4$ per $r > \sqrt2$. Le due stime sono $\pi r^2/4 = t/(4 \pi)$ a meno di un fattore che tende a $1$.
3. $m^2 + n^2 = 5$ solo per $(1, 2)$ e $(2, 1)$, quindi $5 \pi^2$ è doppio. Poi $50 = 1 + 49 = 25 + 25 = 49 + 1$, quindi $50 \pi^2$ ha molteplicità $3$, con $(1, 7)$, $(5, 5)$ e $(7, 1)$. Inoltre $65 = 1 + 64 = 16 + 49$ dà la molteplicità $4$.
:::

::: solution exr:cst-resonance
1. Una soluzione $f$ è continua, poiché $f = 1 + \lambda K f$. Quindi $f$ è di classe $C^2$ con $-f'' = \lambda f$ e $f(0) = f(1) = 1$. La $f$ dell'enunciato risolve $-f'' = \lambda f$, e $f(0) = f(1) = \cos(\sqrt\lambda/2)/\cos(\sqrt\lambda/2) = 1$. Per la dimostrazione della @prop:cst-string, $f - 1 = \lambda K f$, quindi è una soluzione. È l'unica quando $\lambda \ne n^2 \pi^2$ per ogni $n$, per il @thm:cst-hilbert-schmidt-solution.
2. $\langle e_n, 1 \rangle = 2 \sqrt2/(n \pi)$ per $n$ dispari e $0$ per $n$ pari. Per $\lambda = 5$, l'@eq:cst-solution dà
$$ f(x) = 1 + \sum_{n \text{ dispari}} \frac{20 \sin(n \pi x)}{n \pi (n^2 \pi^2 - 5)} . $$
In $x = \frac12$, $f(\frac12) = 1/\cos(\sqrt5/2) = 2.285969$. Le somme parziali con $n \le 1, 3, 5, 7$ sono $2.307334$, $2.282019$, $2.287286$ e $2.285385$.
3. Per $\lambda = n^2 \pi^2$ l'equazione ha soluzione esattamente quando $\langle e_n, 1 \rangle = 0$, cioè per $n$ pari. Per $\lambda = 4 \pi^2$ la formula della parte 1 dà $f = \cos(2 \pi x - \pi)/\cos\pi = \cos(2 \pi x)$, e tutte le soluzioni sono $\cos(2 \pi x) + c \sin(2 \pi x)$, $c \in \mathbb{C}$.
:::

::: solution exr:cst-normal
$T^*$ è compatto per il @thm:fred-schauder, quindi $A$ e $B$ sono compatti. Sono autoaggiunti e $T = A + i B$. Inoltre
$$ 4 i (A B - B A) = (T + T^*)(T - T^*) - (T - T^*)(T + T^*) = 2 (T^* T - T T^*) = 0 . $$
Applica il @thm:cst-spectral ad $A$. Allora $H$ è la somma ortogonale di $\ker A$ e degli autospazi $E_j$ degli autovalori non nulli $\alpha_j$ di $A$, che sono al più numerabili e di dimensione finita. Poiché $A B = B A$, $B$ manda in se stessi ogni $E_j$ e $\ker A$. Su $E_j$, $B$ è un operatore autoaggiunto su uno spazio di dimensione finita, quindi $E_j$ ha una base ortonormale di autovettori di $B$ (@thm:spectral-real, @thm:spec-complex). Su $\ker A$, $B$ è compatto e autoaggiunto per la @prop:cst-invariant, quindi il @thm:cst-spectral dà $\ker A = (\ker A \cap \ker B) \oplus F$, con $F$ chiusura dello spazio generato dagli autovettori di $B$ con autovalori $\beta \ne 0$.

Mettendo insieme questi autovettori ottieni una successione ortonormale $(e_n)$ con $A e_n = \alpha_n e_n$, $B e_n = \beta_n e_n$ e $(\alpha_n, \beta_n) \ne (0, 0)$. Sia $\lambda_n = \alpha_n + i \beta_n \ne 0$, quindi $T e_n = \lambda_n e_n$. $H$ è la somma ortogonale di $\ker A \cap \ker B$ e della chiusura dello spazio generato dagli $e_n$, e $T = 0$ su $\ker A \cap \ker B$. Dunque $T x = \sum_n \lambda_n \langle e_n, x \rangle e_n$ per continuità. Se $|\lambda_n| \ge \varepsilon > 0$ per infiniti $n$, allora $\lVert T e_n - T e_m \rVert^2 = |\lambda_n|^2 + |\lambda_m|^2 \ge 2 \varepsilon^2$ per questi $n$ e $m$, e $(T e_n)$ ha una sottosuccessione senza sottosuccessioni convergenti. Questo contraddice la compattezza, quindi $|\lambda_n| \to 0$.
:::

::: solution exr:cst-min-max-proof
Scegli gli $e_j^+$ tra gli $e_m$ del @thm:cst-spectral. Per ogni $x$, l'@eq:cst-expansion dà $\langle x, T x \rangle = \sum_m \mu_m |\langle e_m, x \rangle|^2$.

1. L'applicazione lineare $x \mapsto (\langle e_1^+, x \rangle, \dots, \langle e_{n-1}^+, x \rangle)$ da $E$ a $\mathbb{K}^{n-1}$ ha nucleo diverso da $\{0\}$, poiché $\dim E = n$. Prendi un vettore unitario $x$ in questo nucleo. In $\langle x, T x \rangle$ elimina i termini con $\mu_m < 0$. I termini di $e_j^+$ con $j < n$ sono $0$, e gli altri hanno $\mu_j^+ \le \mu_n^+$, quindi $\langle x, T x \rangle \le \mu_n^+ \sum_m |\langle e_m, x \rangle|^2 \le \mu_n^+$ per la disuguaglianza di Bessel. Dunque il minimo di $R_T$ su $E$ è al più $\mu_n^+$.
2. Per $x = \sum_{j \le n} c_j e_j^+ \ne 0$, $\langle x, T x \rangle = \sum_{j \le n} \mu_j^+ |c_j|^2 \ge \mu_n^+ \sum_j |c_j|^2 = \mu_n^+ \lVert x \rVert^2$. Quindi su questo spazio il minimo di $R_T$ è $\mu_n^+$, raggiunto in $e_n^+$. Con la parte 1, il massimo nell'@eq:cst-min-max esiste ed è uguale a $\mu_n^+$.
3. Sia $T$ con $p < n$ autovalori positivi. Come nella parte 1, $E$ contiene un $x \ne 0$ ortogonale a $e_1^+, \dots, e_p^+$. Allora restano solo i termini con $\mu_m < 0$ in $\langle x, T x \rangle$, quindi $R_T(x) \le 0$. Così il secondo membro dell'@eq:cst-min-max è al più $0$, e nel teorema l'ipotesi serve.
:::

::: solution exr:cst-mercer-proof
L'operatore $T_k$ è positivo, quindi tutti i $\mu_n$ sono positivi.

1. Le $e_n$ sono continue, quindi $k_N$ è continua, e $k_N(y, x) = \overline{k_N(x, y)}$. Il nucleo $\mu_n e_n(x) \overline{e_n(y)}$ dà l'operatore $f \mapsto \mu_n \langle e_n, f \rangle e_n$. Così per l'@eq:cst-expansion, $\langle f, T_{k_N} f \rangle = \sum_{n > N} \mu_n |\langle e_n, f \rangle|^2 \ge 0$.
2. $k_N(x, x)$ è reale. Supponi che $k_N(x_0, x_0) < 0$. Per continuità esiste $\varepsilon > 0$ tale che $\operatorname{Re} k_N(x, y) < 0$ per $|x - x_0|, |y - x_0| < \varepsilon$. Sia $f \ge 0$ continua, non identicamente nulla, ma nulla fuori da questo intervallo. Allora $\langle f, T_{k_N} f \rangle = \int \!\! \int f(x) \operatorname{Re} k_N(x, y) f(y) \, dy \, dx < 0$, in contraddizione con la parte 1.
3. Per la parte 2, $\sum_{n \le N} \mu_n |e_n(x)|^2 \le k(x, x) \le C = \max_x k(x, x)$ per ogni $N$. Per la disuguaglianza di Cauchy-Schwarz, per $N < P$,
$$ \sum_{n = N+1}^{P} \mu_n |e_n(x)| \, |e_n(y)| \le \Big( \sum_{n > N} \mu_n |e_n(x)|^2 \Big)^{1/2} C^{1/2} . $$
4. Per $x$ fissato il secondo membro tende a $0$ al crescere di $N$, uniformemente in $y$. Quindi la serie converge assolutamente e uniformemente in $y$, a una funzione continua $h_x$. Per $f \in L^2[a, b]$, integra termine a termine: $\int h_x(y) f(y) \, dy = \sum_n \mu_n \langle e_n, f \rangle e_n(x) = T_k f(x)$, per la parte 1 del @thm:cst-hilbert-schmidt-solution. Quindi $\int (h_x(y) - k(x, y)) f(y) \, dy = 0$ per ogni $f$, e $h_x = k(x, \cdot)$, poiché entrambe sono continue.
5. Per la parte 4 con $y = x$, $\sum_n \mu_n |e_n(x)|^2 = k(x, x)$. Le somme parziali sono continue e crescono verso la funzione continua $k(x, x)$, quindi per la @prop:nsp-dini la convergenza è uniforme su $[a, b]$. Così $\sup_x \sum_{n > N} \mu_n |e_n(x)|^2 \to 0$, e per la parte 3 la serie dell'@eq:cst-mercer converge assolutamente e uniformemente su $[a, b]^2$. Integra la serie diagonale termine a termine, con $\int |e_n|^2 = 1$, per ottenere l'@eq:cst-trace.
:::

::: solution exr:cst-weak-compactness
1. Sia $s$ l'estremo superiore e sia $\lVert x_n \rVert \le 1$ con $\langle x_n, T x_n \rangle \to s$. Per la @prop:wtop-sequential e il @thm:hilb-riesz-frechet, una sottosuccessione converge debolmente a un $x$, con $\lVert x \rVert \le 1$. Tieni solo questa. Per la @prop:fred-weak-to-norm, $T x_n \to T x$ in norma. Allora
$$ \langle x_n, T x_n \rangle - \langle x, T x \rangle = \langle x_n, T x_n - T x \rangle + \langle x_n - x, T x \rangle \to 0 , $$
poiché il primo termine è al più $\lVert T x_n - T x \rVert$ e il secondo tende a $0$ per convergenza debole. Dunque $\langle x, T x \rangle = s$.
2. Sia $s > 0$. Allora $x \ne 0$ e $\langle x/\lVert x \rVert, T x / \lVert x \rVert \rangle = s/\lVert x \rVert^2 \le s$, quindi $\lVert x \rVert = 1$. Per ogni $y$ e ogni reale $t$, $\varphi(t) = \langle x + t y, T(x + t y) \rangle - s \lVert x + t y \rVert^2 \le 0$, con $\varphi(0) = 0$. Dunque $\varphi'(0) = 2 \operatorname{Re} \langle y, T x - s x \rangle = 0$. Con $y = T x - s x$ ottieni $T x = s x$.
3. Per la parte 2, $\langle x, T x \rangle \le 0$ sulla palla, e lo stesso vale per $-T$. Quindi $\langle x, T x \rangle = 0$ per ogni $x$, e $\lVert T \rVert = 0$ per la @prop:sptr-numerical-norm. Per $M$, $\langle f, M f \rangle = \int_0^1 x |f|^2 \le \lVert f \rVert^2 \le 1$. Per $f = \sqrt{n}$ su $[1 - 1/n, 1]$ e $0$ altrove, $\langle f, M f \rangle = 1 - 1/(2n)$, quindi l'estremo superiore è $1$. Se $\langle f, M f \rangle = 1$ con $\lVert f \rVert \le 1$, allora $\int_0^1 (1 - x) |f|^2 \le \lVert f \rVert^2 - 1 \le 0$, quindi $f = 0$ quasi ovunque, e questa è una contraddizione. Dunque l'estremo superiore non è raggiunto, e la parte 1 non vale poiché $M$ non è compatto.
:::

::: solution exr:cst-trace-basis
1. Sia $R = \sqrt T$ (@prop:cst-square-root). Allora $\langle u_n, T u_n \rangle = \langle R u_n, R u_n \rangle = \lVert R u_n \rVert^2$. In un sistema completo di autovettori (@cor:cst-eigenbasis), la somma è $\sum_n \mu_n = \operatorname{tr} T < \infty$, quindi $R$ è un operatore di Hilbert-Schmidt. La somma $\sum_n \lVert R u_n \rVert^2$ non dipende dal sistema, quindi è $\operatorname{tr} T$ per ogni $(u_n)$.
2. $\langle 1, K 1 \rangle = \frac{1}{12}$. Per $u_n = \sqrt2 \cos(n \pi x)$, $K u_n$ risolve $-w'' = u_n$ con $w(0) = w(1) = 0$, quindi
$$ K u_n = \frac{\sqrt2}{n^2 \pi^2} \big( \cos(n \pi x) - 1 + (1 - (-1)^n) \, x \big) . $$
Con $\int_0^1 x \cos(n \pi x) \, dx = ((-1)^n - 1)/(n^2 \pi^2)$, ottieni $\langle u_n, K u_n \rangle = 1/(n^2 \pi^2)$ per $n$ pari e $1/(n^2 \pi^2) - 8/(n^4 \pi^4)$ per $n$ dispari. La somma è $\frac{1}{12} + \frac16 - \frac{8}{\pi^4} \cdot \frac{\pi^4}{96} = \frac16$, per la @prop:cst-basel e l'@exr:cst-hs-volterra.
3. Come nella parte 1, $\sum_n \lVert R u_n \rVert^2 < \infty$, quindi $R$ è un operatore di Hilbert-Schmidt. In un sistema di autovettori la stessa somma è $\sum_n \mu_n$, quindi $\sum_n s_n(T) = \sum_n \mu_n < \infty$.
:::

::: solution exr:cst-schmidt-best
1. La restrizione di $F$ allo spazio generato da $e_1, \dots, e_{N+1}$ manda uno spazio di dimensione $N + 1$ in uno di dimensione al più $N$, quindi ha un nucleo diverso da $\{0\}$. Sia $x = \sum_{n \le N+1} c_n e_n$ un vettore unitario di questo nucleo. Allora $\lVert (T - F) x \rVert^2 = \lVert T x \rVert^2 = \sum_{n \le N+1} s_n^2 |c_n|^2 \ge s_{N+1}^2$. Se $T$ ha al più $N$ valori singolari, poni $s_{N+1} = 0$.
2. Per il @thm:cst-schmidt, i primi $N$ termini danno un operatore di rango $N$ alla distanza $s_{N+1}$ da $T$. Quindi $s_{N+1}(T)$ è la distanza minima da $T$ a un operatore di rango al più $N$.
3. Siano $A_{m-1}$ e $B_{n-1}$ le migliori approssimazioni di rango $m - 1$ e $n - 1$ dalla parte 2. La loro somma ha rango al più $m + n - 2$, quindi
$$ s_{m+n-1}(A + B) \le \lVert A - A_{m-1} \rVert + \lVert B - B_{n-1} \rVert = s_m(A) + s_n(B) . $$
Ora poni $A = T - F$ e $B = F$, con $m = j$ e $n = N + 1$. Poiché $s_{N+1}(F) = 0$, $s_{j+N}(T) \le s_j(T - F)$ per ogni $j$. L'operatore $T - F$ è un operatore di Hilbert-Schmidt, poiché $F$ ha rango finito, e la @prop:cst-hs-compact dà $\lVert T - F \rVert_{\mathrm{HS}}^2 = \sum_j s_j(T - F)^2 \ge \sum_{n > N} s_n(T)^2$.
4. Il nucleo $\sum_{j \le N} a_j(x) b_j(y)$ appartiene all'operatore $f \mapsto \sum_j \langle \overline{b_j}, f \rangle a_j$ di rango al più $N$. Per il @thm:cst-hilbert-schmidt-kernel e la parte 3, la sua distanza da $k$ in $L^2$ è almeno $(\sum_{n > N} s_n^2)^{1/2}$. I primi $N$ termini dell'@eq:cst-schmidt per $T_k$ hanno nucleo $\sum_{n \le N} s_n \tilde e_n(x) \overline{e_n(y)}$, e il resto ha norma di Hilbert-Schmidt $(\sum_{n > N} s_n^2)^{1/2}$. Quindi raggiungono la minorazione.
:::

::: solution exr:cst-mercer-positive
Le $\varphi_{\varepsilon, i}$ sono reali, e $\langle f, T_k f \rangle \ge 0$ dà
$$ \sum_{i, j} \overline{c_i} c_j \int \!\! \int \varphi_{\varepsilon, i}(x) \, k(x, y) \, \varphi_{\varepsilon, j}(y) \, dy \, dx \ge 0 . $$
Poiché $\varphi_{\varepsilon, i} \ge 0$ con integrale $1$, l'integrale doppio differisce da $k(x_i, x_j)$ al più del valore massimo di $|k(x, y) - k(x_i, x_j)|$ per $|x - x_i| \le \varepsilon$ e $|y - x_j| \le \varepsilon$. Questo tende a $0$ per $\varepsilon \to 0$, poiché $k$ è uniformemente continua. Nel limite, $\sum_{i, j} \overline{c_i} k(x_i, x_j) c_j \ge 0$. I punti ripetuti si possono riunire sommando i loro coefficienti, quindi la condizione vale per tutti i punti.
:::

::: solution exr:cst-compute
1. Il programma dell'@alg:cst-kernel dà questi valori. Per $n = 1000$ vengono dalla forma chiusa della parte 3, che coincide con il programma per $n = 10$ e $100$.

| $n$ | $\nu_1$ | $\nu_2$ | $\nu_3$ | somma |
|---|---|---|---|---|
| 10 | 0.10215865 | 0.02618034 | 0.01212960 | 0.165 |
| 100 | 0.10132952 | 0.02533863 | 0.01126625 | 0.16665 |
| 1000 | 0.10132127 | 0.02533038 | 0.01125799 | 0.1666665 |
| esatto | 0.10132118 | 0.02533030 | 0.01125791 | 0.1666667 |

Gli errori sono positivi, e $n^2$ volte l'errore è $0.08375$, $0.08334$ e $0.08333$ per $j = 1$. Quindi l'errore è vicino a $1/(12 n^2)$.
2. La somma di tutti gli autovalori è la traccia della matrice, $\frac1n \sum_{i=1}^{n-1} x_i (1 - x_i) = \frac16 - \frac{1}{6 n^2}$. Questa è la formula dei trapezi per $\int_0^1 x (1 - x) \, dx$, con il suo errore $-\frac{1}{6 n^2}$.
3. Nei nodi agli estremi il nucleo è $0$. Per i nodi interni, $a_{ij} = \frac1n k(x_i, x_j) = \frac{1}{n^3} \min(i, j) (n - \max(i, j))$. La matrice delle differenze seconde $D$ di ordine $n - 1$, con $2$ sulla diagonale e $-1$ ai lati, ha inversa $\min(i, j)(n - \max(i, j))/n$. Quindi $a = (n^2 D)^{-1}$. $D$ ha autovalori $4 \sin^2(j \pi/(2 n))$, quindi
$$ \nu_j = \frac{1}{4 n^2 \sin^2(j \pi / (2 n))} = \frac{1}{j^2 \pi^2} + \frac{1}{12 n^2} + O\Big( \frac{j^2}{n^4} \Big) . $$
Questo spiega la parte 1: ogni autovalore basso è troppo grande di circa $1/(12 n^2)$. Gli autovalori più grandi di $D$ sono vicini a $4$, quindi i $\nu_j$ con $j$ grande sono vicini a $1/(4 n^2)$, ben al di sotto di $1/(j^2 \pi^2)$. Per questo la somma è minore di $\frac16$.
:::

::: solution exr:cst-lean
Una soluzione, verificata con Mathlib, è

```lean
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [CompleteSpace E]
    (T : E →L[ℂ] E) (hT : IsCompactOperator T) (hs : (T : E →ₗ[ℂ] E).IsSymmetric) :
    (⨆ μ, Module.End.eigenspace (T : Module.End ℂ E) μ).topologicalClosure = ⊤ :=
  Submodule.topologicalClosure_eq_top_iff.mpr
    (ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot hT hs)

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [CompleteSpace E]
    (T : E →L[ℂ] E) (hT : IsCompactOperator T) (hs : (T : E →ₗ[ℂ] E).IsSymmetric)
    (h : ∀ μ, Module.End.HasEigenvalue (T : Module.End ℂ E) μ → μ = 0) : T = 0 :=
  (ContinuousLinearMap.eq_zero_of_forall_hasEigenvalue_eq_zero hT hs).mp h
```

Il primo enunciato è la parte 3 del @thm:cst-spectral: $\ker T$ è l'autospazio di $0$, quindi $H$ è la chiusura della somma di tutti gli autospazi. Il secondo è il caso del Passo 3 in cui il procedimento si ferma subito: se $\mu_1 = 0$, allora $\lVert T \rVert = |\mu_1| = 0$.
:::
