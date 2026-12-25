---
title: Esercizi
source: content/N4-ordinary-differential-equations/05-variable-coefficients/exercises.md
source_hash: "efb7811d"
translator: agent
reviewed_by: ""
---

::: exercise exr:lvar-check-fundamental {level=1}
Dimostra che $X(t) = \begin{bmatrix} t & t^2 \\ 1 & 2t \end{bmatrix}$ è una matrice fondamentale di $\mathbf{x}' = \begin{bmatrix} 0 & 1 \\ -2/t^2 & 2/t \end{bmatrix} \mathbf{x}$ su $(0, \infty)$. Trova $\Phi(t, 1)$ e verifica la formula di Abel per $\det X$.
:::

::: exercise exr:lvar-wronskian-exp {level=1}
Calcola il wronskiano $W(e^t, e^{2t})$. Trova un'equazione $y'' + p y' + q y = 0$ a coefficienti costanti che abbia queste due soluzioni, e verifica per essa l'@eq:lvar-abel-two.
:::

::: exercise exr:lvar-euler-cauchy-solve {level=1}
Trova un sistema fondamentale di $t^2 y'' - 3t y' + 13 y = 0$ su $(0, \infty)$, e la soluzione con $y(1) = 0$ e $y'(1) = 3$. Quanti zeri ha questa soluzione in $(0, 1]$?
:::

::: exercise exr:lvar-intervals {level=1}
Su quali intervalli il @thm:lvar-global fornisce soluzioni su tutto l'intervallo?

1. $(1 - t^2) y'' - 2t y' + 6 y = 0$. Dimostra che $y = 3t^2 - 1$ è una soluzione su tutto $\mathbb{R}$.
2. $x' = (\tan t) \, x$. Trova tutte le soluzioni e dimostra che nessuna soluzione tranne $0$ si estende oltre $t = \pi/2$.
:::

::: exercise exr:lvar-reduction {level=2}
La funzione $y_1 = t^2$ risolve $t^2 y'' - 2y = 0$ su $(0, \infty)$. Trova una seconda soluzione con la @prop:lvar-reduction, e confronta con la @prop:lvar-euler-cauchy. Risolvi poi $t^2 y'' - 2y = t^3$ con $y(1) = y'(1) = 0$ mediante l'@eq:lvar-green.
:::

::: exercise exr:lvar-sec {level=2}
Risolvi $y'' + y = \sec t$ su $(-\pi/2, \pi/2)$ con $y(0) = y'(0) = 0$ mediante il metodo di variazione delle costanti. Che cosa succede a $y$ e $y'$ per $t \to \pi/2$?
:::

::: exercise exr:lvar-constant-multipliers {level=2}
1. Una matrice costante $A$ ha ogni $T > 0$ come periodo. Trova la sua matrice di monodromia e i suoi moltiplicatori per il periodo $T$.
2. Sia $a \colon \mathbb{R} \to \mathbb{R}$ continua e di periodo $T$, e sia $\bar a = \frac1T \int_0^T a$. Trova il moltiplicatore di $x' = a(t) x$, e i fattori $P(t)$ e $B$ del @thm:lvar-floquet.
:::

::: exercise exr:lvar-step-hill {level=2}
Sia $Q(t) = \omega_1^2$ per $0 \le t < T/2$ e $Q(t) = \omega_2^2$ per $T/2 \le t < T$, estesa con periodo $T$, dove $\omega_1, \omega_2 > 0$. Questa $Q$ non è continua, ma la funzione $y$ di classe $C^1$ che risolve $y'' + Q y = 0$ su ogni tratto si comporta come nella @sec:lvar-hill. Dimostra che
$$ \Delta = 2 \cos\theta_1 \cos\theta_2 - \Big( \frac{\omega_1}{\omega_2} + \frac{\omega_2}{\omega_1} \Big) \sin\theta_1 \sin\theta_2 , \qquad \theta_j = \frac{\omega_j T}{2} . $$
Prendi $\omega_1 = 1$, $\omega_2 = 3$ e $T = \pi$. Dimostra che esistono soluzioni non limitate, benché $Q \ge 1$ ovunque.
:::

::: exercise exr:lvar-scalar-multiple {level=2}
Supponiamo che $A(t) A(s) = A(s) A(t)$ per ogni $s, t \in J$, e sia $B(t) = \int_s^t A(r) \, dr$ per un $s$ fissato.

1. Dimostra che $B(t)$ commuta con $A(t)$, e che $\frac{d}{dt} e^{B(t)} = A(t) e^{B(t)}$. Concludi che $\Phi(t, s) = e^{B(t)}$.
2. Applica il risultato ad $A(t) = a(t) C$ con una funzione continua $a$ e una matrice costante $C$.
:::

::: exercise exr:lvar-adjoint {level=2}
Dimostra che $\partial_s \Phi(t, s) = -\Phi(t, s) A(s)$. Dimostra che se $X$ è una matrice fondamentale dell'@eq:lvar-homogeneous, allora $(X^{-1})^{\mathsf T}$ è una matrice fondamentale del sistema aggiunto $\mathbf{y}' = -A(t)^{\mathsf T} \mathbf{y}$, e che $\mathbf{y}(t) \cdot \mathbf{x}(t)$ è costante per le soluzioni $\mathbf{x}$ e $\mathbf{y}$ dei due sistemi.
:::

::: exercise exr:lvar-mathieu-compute {level=2 compute=true}
Calcola $\Delta$ per l'equazione di Mathieu con $a = 1$ e $q = 0.05, 0.1, 0.2, 0.3, 0.5$, con `HillTrace` o un qualsiasi metodo di Runge-Kutta. Trova il moltiplicatore maggiore $\rho$ e la parte reale $\frac1\pi \ln |\rho|$ del suo esponente, e confrontala con $q/2$. Trova poi i due valori di $a$ vicino a $1$ con $\Delta = -2$ per $q = 0.1$ mediante bisezione.
:::

::: exercise exr:lvar-lean {level=2 lean=true}
Dimostra in Lean che $\det \begin{bmatrix} e^t & e^{2t} \\ e^t & 2e^{2t} \end{bmatrix} = e^{3t}$ per ogni $t$ reale, cioè il wronskiano dell'@exr:lvar-wronskian-exp.
:::

::: lean exr:lvar-lean
:::

::: exercise exr:lvar-normal-form {level=3}
Sia $p$ di classe $C^1$. Dimostra che la sostituzione $y = u \exp\big(-\frac12 \int p\big)$ trasforma $y'' + p y' + q y = 0$ in
$$ u'' + \Big( q - \frac{p'}{2} - \frac{p^2}{4} \Big) u = 0 . $$
Applicala all'equazione di Bessel $t^2 y'' + t y' + (t^2 - \nu^2) y = 0$ su $(0, \infty)$, e trova tutte le soluzioni per $\nu = \frac12$.
:::

::: exercise exr:lvar-abel-direct {level=3}
1. Siano $y_1$, $y_2$ soluzioni di $y'' + p y' + q y = 0$. Dimostra derivando che $W = y_1 y_2' - y_1' y_2$ soddisfa $W' = -pW$, e ricava l'@eq:lvar-abel-two senza matrici.
2. Siano $y_1, \dots, y_n$ soluzioni dell'@eq:lvar-order-n con $g = 0$. Deriva il wronskiano riga per riga, e dimostra che $W' = -p_{n-1} W$.
:::

::: exercise exr:lvar-lyapunov-change {level=3}
Sia $\Phi(t) = P(t) e^{tB}$ come nel @thm:lvar-floquet.

1. Dimostra che $\mathbf{y} = P(t)^{-1}\mathbf{x}$ trasforma l'@eq:lvar-homogeneous in $\mathbf{y}' = B\mathbf{y}$, e che $P' = AP - PB$.
2. Viceversa, sia $Q$ di classe $C^1$, di periodo $T$ e invertibile in ogni $t$, e sia $\mathbf{x} = Q(t)\mathbf{y}$ una trasformazione che porta l'@eq:lvar-homogeneous in $\mathbf{y}' = C\mathbf{y}$ con una matrice costante $C$. Dimostra che $e^{TC}$ è simile a $M$.
:::

::: exercise exr:lvar-multiplier-product {level=3}
Siano $p$ e $q$ continue e di periodo $T$.

1. Dimostra che i moltiplicatori di $y'' + p y' + q y = 0$ hanno prodotto $\exp\big(-\int_0^T p\big)$. Concludi che se $\int_0^T p < 0$, allora l'equazione ha una soluzione non limitata.
2. Dimostra che $y = e^{-\gamma t} u$ trasforma l'equazione di Mathieu smorzata $y'' + 2\gamma y' + (a - 2q \cos 2t) y = 0$ nell'equazione di Mathieu per $u$ con $a - \gamma^2$ al posto di $a$. Esprimi i moltiplicatori dell'equazione smorzata mediante quelli dell'equazione di Mathieu, e trova la condizione perché tutte le soluzioni tendano a $0$.
:::

::: exercise exr:lvar-floquet-paper {level=4 source=floquet1883}
Floquet considerò un'unica equazione di ordine $n$ i cui coefficienti hanno periodo $T$, e la sostituzione lineare che un periodo produce in un sistema fondamentale di soluzioni.

1. Dimostra che per ogni radice $\rho$ di $\det(M - \rho I) = 0$ esiste una soluzione con $y(t + T) = \rho \, y(t)$, e che se le $n$ radici sono distinte ogni soluzione è somma di $n$ soluzioni di questo tipo.
2. Sia $\rho = e^{\mu T}$ una radice doppia con un solo autovettore. Dimostra che esistono soluzioni $y_1$, $y_2$ con $y_1(t + T) = \rho y_1(t)$ e $y_2(t + T) = \rho y_2(t) + y_1(t)$, e che $y_1 = e^{\mu t} p_1(t)$ e $y_2 = e^{\mu t} \big( p_2(t) + \frac{t}{\rho T} p_1(t) \big)$ con funzioni $p_1$, $p_2$ di periodo $T$.
:::

::: exercise exr:lvar-hill-paper {level=4 source=hill1886}
Hill scrisse il coefficiente di $y'' + Q y = 0$ come serie di Fourier $Q(t) = \sum_k \theta_k e^{2kit}$ con $\theta_{-k} = \theta_k$, e cercò una soluzione $y = \sum_j b_j e^{i(c + 2j)t}$.

1. Dimostra che una soluzione formale deve soddisfare $(c + 2j)^2 b_j = \sum_k \theta_{j-k} b_k$ per ogni intero $j$. Questo sistema infinito di equazioni lineari ha una soluzione non nulla solo quando un determinante infinito si annulla.
2. Per l'equazione di Mathieu, $\theta_0 = a$, $\theta_{\pm 1} = -q$ e tutti gli altri $\theta_k = 0$. Prendi $c = 1$, mantieni solo le incognite $b_{-1}$ e $b_0$, e dimostra che il sistema troncato ha una soluzione non nulla esattamente quando $a = 1 \pm q$. Confronta con i valori dell'@exr:lvar-mathieu-compute, e spiega perché $c = 1$ appartiene al bordo della lingua di instabilità.
:::
