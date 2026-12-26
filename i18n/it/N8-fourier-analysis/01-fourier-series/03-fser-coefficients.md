---
title: Coefficienti di Fourier
source: content/N8-fourier-analysis/01-fourier-series/03-fser-coefficients.md
source_hash: "363f231b"
translator: agent
reviewed_by: ""
---

A1 ha definito i [[fourier-coefficient|coefficienti di Fourier]] di un vettore rispetto a un sistema ortonormale. Per il sistema $e_n(\theta) = e^{i n \theta}$ di $L^2(\mathbb{T})$, il coefficiente di $f$ è $\langle e_n, f \rangle$. L'integrale che lo definisce ha senso per ogni $f \in L^1(\mathbb{T})$.

## Coefficienti e serie

::: definition def:fser-fourier-coefficient (Coefficiente di Fourier)
Sia $f \in L^1(\mathbb{T})$ e $n \in \mathbb{Z}$. L'$n$-esimo coefficiente di Fourier di $f$ è
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta . $$ {#eq:fser-coefficient}
:::

::: lean def:fser-fourier-coefficient
:::

Poiché $|e^{-i n \theta}| = 1$, ogni coefficiente è limitato dalla norma:
$$ |\hat f(n)| \le \lVert f \rVert_1 \qquad (n \in \mathbb{Z}) . $$ {#eq:fser-coefficient-bound}
L'applicazione $f \mapsto \hat f(n)$ è lineare e, per l'@eq:fser-shift, l'integrale può essere esteso a qualunque intervallo di lunghezza $2\pi$.

::: definition def:fser-fourier-series (Serie di Fourier)
La **serie di Fourier** di $f \in L^1(\mathbb{T})$ è la serie formale $\sum_{n \in \mathbb{Z}} \hat f(n) e^{i n \theta}$. Scrivi
$$ f \sim \sum_{n \in \mathbb{Z}} \hat f(n) e^{i n \theta} . $$
:::

::: lean def:fser-fourier-series
:::

Per parlare di convergenza sommiamo in modo simmetrico.

::: definition def:fser-partial-sum (Somma parziale)
Sia $f \in L^1(\mathbb{T})$ e $N \ge 0$. La **somma parziale della serie di Fourier** di $f$ di ordine $N$ è il polinomio trigonometrico
$$ S_N f(\theta) = \sum_{n = -N}^{N} \hat f(n) e^{i n \theta} . $$ {#eq:fser-partial-sum}
La serie converge in $\theta$ quando $S_N f(\theta)$ converge per $N \to \infty$.
:::

::: lean def:fser-partial-sum
:::

Per il @thm:hilb-parseval e il @thm:hilb-trig-complete, $S_N f \to f$ in $L^2(\mathbb{T})$ per ogni $f \in L^2(\mathbb{T})$, e $\lVert f \rVert_2^2 = \sum |\hat f(n)|^2$.

Nella forma reale della serie si raggruppano i termini per $n$ e $-n$. Poni
$$ a_n = \hat f(n) + \hat f(-n) = \frac{1}{\pi} \int_{-\pi}^{\pi} f(\theta) \cos n \theta \, d\theta , \qquad b_n = i \big( \hat f(n) - \hat f(-n) \big) = \frac{1}{\pi} \int_{-\pi}^{\pi} f(\theta) \sin n \theta \, d\theta . $$ {#eq:fser-real-form}
Allora $\hat f(\pm n) = (a_n \mp i b_n)/2$ per $n \ge 1$, e $\hat f(n) e^{i n \theta} + \hat f(-n) e^{-i n \theta} = a_n \cos n\theta + b_n \sin n\theta$. Quindi
$$ S_N f(\theta) = \frac{a_0}{2} + \sum_{n = 1}^{N} \big( a_n \cos n \theta + b_n \sin n \theta \big) . $$
Per $f$ reale i numeri $a_n$ e $b_n$ sono reali e $\hat f(-n) = \overline{\hat f(n)}$.

::: example ex:fser-three-waves (I coefficienti delle tre onde)
Per l'onda quadra, $\hat f(0) = 0$, e per $n \ne 0$
$$ \hat f(n) = \frac{1}{2\pi} \Big( \int_0^{\pi} e^{-i n \theta} \, d\theta - \int_{-\pi}^{0} e^{-i n \theta} \, d\theta \Big) = \frac{1}{2\pi} \cdot \frac{2 \big( 1 - (-1)^n \big)}{i n} . $$
Quindi $\hat f(n) = 2/(\pi i n)$ per $n$ dispari e $0$ per $n$ pari, e $b_n = 4/(\pi n)$ per $n$ dispari. In particolare $|\hat f(\pm 1)| = 2/\pi \approx 0.63662$.

L'onda triangolare $|\theta|$ è pari, quindi $\hat f(n) = \frac{1}{\pi} \int_0^{\pi} \theta \cos n \theta \, d\theta$. Si trova $\hat f(0) = \pi/2$, e con l'integrazione per parti (@thm:integration-by-parts) si ottiene, per $n \ne 0$,
$$ \hat f(n) = \frac{1}{\pi} \Big[ \frac{\theta \sin n\theta}{n} + \frac{\cos n\theta}{n^2} \Big]_0^{\pi} = \frac{(-1)^n - 1}{\pi n^2} . $$
Quindi $\hat f(n) = -2/(\pi n^2)$ per $n$ dispari e $0$ per $n$ pari con $n \ne 0$, e $a_n = -4/(\pi n^2)$ per $n$ dispari.

Per il dente di sega, N7 ha trovato $\hat f(0) = 0$ e $\hat f(n) = (-1)^n i / n$ (@sec:hilb-fourier). Allora $b_n = i \cdot 2 (-1)^n i / n = 2 (-1)^{n+1} / n$. Questi tre risultati sono le serie @eq:fser-three-waves.
:::

## Calcolo dei coefficienti

Prendi $M$ punti $\theta_j = 2\pi j / M$, $j = 0, \dots, M - 1$, e sostituisci l'integrale su $[0, 2\pi]$ con la formula dei trapezi. Per una funzione periodica i valori agli estremi coincidono, e la regola diventa la media dei campioni:
$$ c_n = \frac{1}{M} \sum_{j = 0}^{M - 1} f(\theta_j) e^{-i n \theta_j} . $$ {#eq:fser-trapezoid}
Questa è la trasformata discreta di Fourier di A2. Con la sua normalizzazione, $X_k = \frac{1}{\sqrt M} \sum_j x_j e^{-2\pi i j k / M}$ (@alg:cip-dft), il vettore dei campioni $x_j = f(\theta_j)$ dà $c_n = X_n / \sqrt M$ e $c_{-n} = X_{M - n} / \sqrt M$ per $0 < n < M$.

::: algorithm alg:fser-coefficients (Coefficienti di Fourier da campioni)
1. in ingresso una funzione $f$ su $\mathbb{T}$, il numero $M$ di campioni, l'ordine $N < M/2$
2. per $j = 0, \dots, M - 1$:
3. | $x_j \leftarrow f(2\pi j / M)$
4. per $n = -N, \dots, N$:
5. | $c_n \leftarrow \frac{1}{M} \sum_{j} x_j e^{-2\pi i m / M}$, dove $m = n j \bmod M$
6. restituisci $c_{-N}, \dots, c_N$
:::

```go file=examples/N8/fseries/fseries.go region=coefficients
x := make([]float64, M)
for j := range x {
    x[j] = f(2 * math.Pi * float64(j) / float64(M))
}
c := make([]complex128, 2*N+1)
for n := -N; n <= N; n++ {
    var sum complex128
    for j := 0; j < M; j++ {
        // exp(-i n theta_j), with n j reduced modulo M
        m := ((n*j)%M + M) % M
        sum += complex(x[j], 0) * cmplx.Rect(1, -2*math.Pi*float64(m)/float64(M))
    }
    c[n+N] = sum / complex(float64(M), 0)
}
```

La formula è esatta per un polinomio trigonometrico $P = \sum_{|m| < M/2} p_m e_m$. Infatti $\frac{1}{M} \sum_j e^{i (m - n) \theta_j}$ vale $1$ quando $M$ divide $m - n$ e $0$ altrimenti, come mostra una serie geometrica finita. Per $|m|, |n| < M/2$ l'unico $m$ di questo tipo è $n$. Per altre funzioni la formula dà un errore. L'@exr:fser-dft-square calcola l'errore per $n \le 50$.

## Il nucleo di Poisson

N5 ha introdotto il [[poisson-kernel|nucleo di Poisson]] (@def:harm-poisson-kernel). Per $0 \le r < 1$ è
$$ P_r(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} e^{i n \theta} = \frac{1 - r^2}{1 - 2 r \cos \theta + r^2} , $$
per l'@eq:harm-kernel.

::: proposition prop:fser-poisson-coefficients (Coefficienti del nucleo di Poisson) {lean="none: Mathlib has no Poisson kernel on the circle"}
Per $0 \le r < 1$ e $n \in \mathbb{Z}$, $\hat P_r(n) = r^{|n|}$. In particolare $P_r > 0$ e $\frac{1}{2\pi} \int_{-\pi}^{\pi} P_r = 1$.
:::

::: proof
I termini della serie soddisfano $|r^{|m|} e^{i m \theta}| \le r^{|m|}$, e $\sum_m r^{|m|} = (1 + r)/(1 - r)$ è finito. Per il criterio di Weierstrass (@thm:weierstrass-m-test), applicato alla parte reale e a quella immaginaria, la serie converge uniformemente in $\theta$. Lo stesso vale per la serie di $P_r(\theta) e^{-i n \theta}$, e possiamo integrare termine a termine (@thm:uniform-limit-integral). Per l'@eq:fser-orthogonality,
$$ \hat P_r(n) = \sum_{m \in \mathbb{Z}} r^{|m|} \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i (m - n) \theta} \, d\theta = r^{|n|} . $$
Il caso $n = 0$ è la media. Nella forma chiusa il numeratore è $1 - r^2 > 0$ e il denominatore è $|1 - r e^{i\theta}|^2 > 0$.
:::

La @fig:fser-poisson mostra $P_r$ per tre valori di $r$, con il picco $P_r(0) = (1 + r)/(1 - r)$.

::: figure fig:fser-poisson {fig=n8-fser-poisson width=0.95}
A sinistra: il nucleo di Poisson $P_r$ su $[-\pi, \pi]$ per $r = 0.5$, $0.8$ e $0.95$, con i picchi $3$, $9$ e $39$ in $\theta = 0$. Ognuno ha media $1$. A destra: i suoi coefficienti $r^{|n|}$ per $|n| \le 10$. Al crescere di $r$, il nucleo si concentra in $0$ e i coefficienti si appiattiscono verso $1$.
:::

## Simmetrie

::: proposition prop:fser-symmetries (Traslazione, modulazione, coniugio, riflessione)
Sia $f \in L^1(\mathbb{T})$, $a \in \mathbb{R}$ e $k \in \mathbb{Z}$. Per ogni $n \in \mathbb{Z}$:

1. la traslazione $g(\theta) = f(\theta - a)$ ha $\hat g(n) = e^{-i n a} \hat f(n)$;
2. la modulazione $g(\theta) = e^{i k \theta} f(\theta)$ ha $\hat g(n) = \hat f(n - k)$;
3. il coniugato $g = \overline{f}$ ha $\hat g(n) = \overline{\hat f(-n)}$;
4. la riflessione $g(\theta) = f(-\theta)$ ha $\hat g(n) = \hat f(-n)$.
:::

::: proof
Per 1, poni $\theta = \varphi + a$ e usa l'@eq:fser-shift: $\hat g(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\varphi) e^{-i n (\varphi + a)} \, d\varphi = e^{-i n a} \hat f(n)$. Per 2, $e^{i k \theta} e^{-i n \theta} = e^{-i (n - k) \theta}$. Per 3, prendi il coniugato dell'integrale per $\hat f(-n)$. Per 4, poni $\theta = -\varphi$, che manda $[-\pi, \pi]$ in sé.
:::

::: lean prop:fser-symmetries
:::

Quindi una traslazione conserva i moduli $|\hat f(n)|$ e ruota le fasi, mentre una modulazione sposta i coefficienti lungo $\mathbb{Z}$. La @fig:fser-modulation mostra entrambe le cose per un nucleo di Poisson. Se $f$ è pari, allora $\hat f(-n) = \hat f(n)$, quindi $b_n = 0$ e la sua serie è una serie di coseni. Se $f$ è dispari, allora $\hat f(-n) = -\hat f(n)$, quindi $a_n = 0$ e la sua serie è una serie di seni. L'onda triangolare è reale e pari, e i suoi coefficienti sono reali. L'onda quadra e il dente di sega sono reali e dispari, e i loro coefficienti sono immaginari.

::: figure fig:fser-modulation {fig=n8-fser-modulation width=0.95}
A sinistra: $f = P_{0.6}$ e la sua traslata $f(\theta - \pi/2)$. A destra: i moduli dei coefficienti per $|n| \le 8$. La funzione e la sua traslata hanno gli stessi moduli $0.6^{|n|}$ (punti pieni). La funzione modulata $e^{4 i \theta} f$ ha i moduli $0.6^{|n - 4|}$ (punti vuoti), gli stessi valori spostati di $4$ posizioni verso destra.
:::

::: check chk:fser-coefficients
1. Sia $f \in L^1(\mathbb{T})$. Trova i coefficienti di $g(\theta) = f(\theta) \cos \theta$ in termini di quelli di $f$.
2. Trova i coefficienti della funzione uguale a $\theta$ su $(0, 2\pi)$, prolungata con periodo $2\pi$. Confronta con il dente di sega $(\pi - \theta)/2$ di A2 (@ex:cip-sawtooth).
3. Senza calcolare, stabilisci se i coefficienti di $\theta^2$ su $[-\pi, \pi]$ sono reali o immaginari, e se $\hat f(-n) = \hat f(n)$.
:::
