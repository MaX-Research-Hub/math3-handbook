---
title: Esercizi
source: content/N4-ordinary-differential-equations/06-series-solutions/exercises.md
source_hash: "5c05289a"
translator: agent
reviewed_by: ""
---

::: exercise exr:frob-airy-recurrence {level=1}
1. Dimostra che i coefficienti delle serie $y_1$ e $y_2$ dell'@eq:frob-airy-series sono
$$ a_{3m} = \frac{1}{2 \cdot 3 \cdot 5 \cdot 6 \cdots (3m - 1)(3m)} , \qquad a_{3m+1} = \frac{1}{3 \cdot 4 \cdot 6 \cdot 7 \cdots (3m)(3m + 1)} , $$
e che tutti gli altri coefficienti sono $0$.
2. Dimostra con il criterio del rapporto che entrambe le serie convergono per ogni $t$.
3. Calcola la somma parziale di grado $6$ di $\mathrm{Ai} = c_1 y_1 - c_2 y_2$ in $t = 1$ e confrontala con $\mathrm{Ai}(1) = 0.135292$.
:::

::: exercise exr:frob-rodrigues-small {level=1}
1. Calcola $P_2$ e $P_3$ dalla formula di Rodrigues @eq:frob-rodrigues e confronta con l'elenco nella @sec:frob-legendre.
2. Dimostra dall'@eq:frob-rodrigues che $P_n(-t) = (-1)^n P_n(t)$ e che il coefficiente direttore di $P_n$ è $\frac{(2n)!}{2^n (n!)^2}$.
:::

::: exercise exr:frob-indicial-three {level=1}
Trova i punti singolari in $\mathbb{R}$, mostra che sono regolari e trova gli esponenti in ciascuno di essi.

1. L'equazione ipergeometrica $t(1 - t) y'' + \big( c - (a + b + 1) t \big) y' - ab \, y = 0$ con costanti reali $a$, $b$, $c$.
2. L'equazione di Laguerre $t y'' + (1 - t) y' + \lambda y = 0$.
:::

::: exercise exr:frob-radius {level=1}
Senza risolvere l'equazione, trova una minorazione del raggio di convergenza delle soluzioni in serie nel punto dato, con il @thm:frob-analytic.

1. $(4 - t^2) y'' + t y = 0$ in $0$ e in $1$.
2. $(1 + t^3) y'' + y = 0$ in $0$.
3. $e^t y'' + y = 0$ in $0$.
:::

::: exercise exr:frob-bessel-half {level=1}
1. Dimostra la formula per $J_{-1/2}$ nella @prop:frob-bessel-half.
2. Usa l'@eq:frob-bessel-three-term per dimostrare che $J_{3/2}(x) = \sqrt{\frac{2}{\pi x}} \big( \frac{\sin x}{x} - \cos x \big)$.
3. Dimostra che gli zeri positivi di $J_{3/2}$ sono le soluzioni positive di $\tan x = x$.
:::

::: exercise exr:frob-bessel-recurrence {level=2}
1. Esprimi $J_0''$ in termini di $J_0$ e $J_1$, e $J_3$ in termini di $J_0$ e $J_1$.
2. Dimostra che $\int x^3 J_0(x) \, dx = x^3 J_1(x) - 2x^2 J_2(x) + C$.
:::

::: exercise exr:frob-hermite-recurrence {level=2}
Sia $H_n(t) = (-1)^n e^{t^2} \frac{d^n}{dt^n} e^{-t^2}$ per $n \ge 0$.

1. Dimostra che $H_{n+1} = 2t H_n - H_n'$ e concludi che $H_n$ è un polinomio di grado $n$ con coefficiente direttore $2^n$.
2. Deriva $n$ volte l'identità $\frac{d}{dt} e^{-t^2} = -2t e^{-t^2}$ e mostra che $H_{n+1} = 2t H_n - 2n H_{n-1}$ per $n \ge 1$. Concludi che $H_n' = 2n H_{n-1}$.
3. Dimostra che $H_n$ risolve l'equazione di Hermite @eq:frob-hermite con $\mu = n$, quindi questa $H_n$ è il polinomio di Hermite della @sec:frob-hermite-airy.
:::

::: exercise exr:frob-irregular {level=2}
Riconsidera l'equazione $t^2 y'' + (3t - 1) y' + y = 0$ dell'@ex:frob-singular-kinds, che ha un punto singolare irregolare in $0$.

1. Dimostra che $y_1(t) = t^{-1} e^{-1/t}$ è una soluzione su $(0, \infty)$ e che $y_1(t)/t^r \to 0$ per $t \to 0^+$ per ogni $r$ reale.
2. Trova una seconda soluzione $y_2$ con la @prop:lvar-reduction e $t_0 = 1$, come integrale.
3. Dimostra che $y_2(t)$ tende a un limite non nullo per $t \to 0^+$.
:::

::: exercise exr:frob-legendre-second {level=2}
Per $\lambda = 2$, cioè $n = 1$, l'equazione di Legendre ha la soluzione $P_1 = t$. Trova la soluzione in serie pari con $a_0 = 1$ dall'@eq:frob-legendre-recurrence, sommala in forma chiusa e confronta con $Q_1$ dell'@ex:lvar-legendre-q.
:::

::: exercise exr:frob-analytic-direct {level=2}
Sia $A$ una matrice costante $n \times n$.

1. Dimostra che l'@eq:frob-system-recurrence dà $\mathbf{x}_k = A^k \mathbf{x}_0 / k!$.
2. Nella dimostrazione del @thm:frob-analytic, mostra che $M = \lVert A \rVert$ funziona per ogni $r > 0$. Fai tendere $r \to \infty$ nella stima $\lVert \mathbf{x}(t) \rVert \le C(|t|)$ e concludi che $\lVert e^{tA} \mathbf{x}_0 \rVert \le e^{\lVert A \rVert |t|} \lVert \mathbf{x}_0 \rVert$.
:::

::: exercise exr:frob-j0-compute {level=2 compute=true}
1. Calcola $J_0(x)$ per $x = 1, 5, 10, 20$ sommando l'@eq:frob-bessel-series in virgola mobile, oppure con `BesselJ` o una tua versione dell'@alg:frob-bessel. Di quante cifre perde la serie in $x = 20$?
2. Trova i primi tre zeri positivi di $J_0$ con il metodo di bisezione fino a $10$ cifre e confrontali con la tabella nella @sec:frob-bessel-zeros e con l'approssimazione $(k - \frac14)\pi$.
:::

::: exercise exr:frob-lean {level=2 lean=true}
Dimostra in Lean che $P_2(t) = \frac12 (3t^2 - 1)$ risolve l'equazione di Legendre $(1 - t^2) y'' - 2t y' + 6 y = 0$ per ogni $t$ reale, con le derivate scritte come `deriv`.
:::

::: lean exr:frob-lean
:::

::: exercise exr:frob-legendre-norm {level=3}
Sia $u = (t^2 - 1)^n$ con $n \ge 1$.

1. Dimostra che $u^{(k)}(\pm 1) = 0$ per $0 \le k < n$.
2. Integra per parti $n$ volte e mostra che $\int_{-1}^1 \big( u^{(n)} \big)^2 \, dt = (2n)! \int_{-1}^1 (1 - t^2)^n \, dt$.
3. Sia $I_n = \int_{-1}^1 (1 - t^2)^n \, dt$. Dimostra che $I_n = \frac{2n}{2n + 1} I_{n-1}$ e concludi che $I_n = \frac{2^{2n+1} (n!)^2}{(2n + 1)!}$ e che l'@eq:frob-legendre-norm è verificata.
:::

::: exercise exr:frob-generating {level=3}
Sia $x > 0$.

1. Deriva l'@eq:frob-generating rispetto a $z$ e ricava la prima relazione dell'@eq:frob-bessel-three-term per $\nu$ intero.
2. Poni $z = e^{i\theta}$ nell'@eq:frob-generating e mostra l'integrale di Bessel
$$ J_n(x) = \frac{1}{\pi} \int_0^{\pi} \cos(n\theta - x \sin\theta) \, d\theta , \qquad n \ge 0 . $$
Giustifica lo scambio tra somma e integrale con la stima $|J_n(x)| \le \frac{(x/2)^n}{n!} e^{x^2/4}$.
3. Concludi che $|J_n(x)| \le 1$ per ogni $n$ e $x$.
:::

::: exercise exr:frob-bessel-y0 {level=3}
1. Sostituisci $y_2 = J_0(x) \ln x + \sum_{k \ge 1} b_k x^k$ nell'equazione di Bessel di ordine $0$. Mostra che $b_k = 0$ per $k$ dispari, che $b_2 = \frac14$ e $b_4 = -\frac{3}{128}$, e che
$$ b_{2m} = \frac{(-1)^{m+1} H_m}{4^m (m!)^2} , \qquad H_m = 1 + \frac12 + \cdots + \frac1m . $$
2. Mostra che $Y_0 = \frac{2}{\pi} \big( y_2 + (\gamma - \ln 2) J_0 \big)$, con $Y_0$ come nell'@eq:frob-y0.
:::

::: exercise exr:frob-hermite-orthogonal {level=3}
1. Scrivi l'equazione di Hermite con $\mu = n$ nella forma $\big( e^{-t^2} H_n' \big)' + 2n e^{-t^2} H_n = 0$ e mostra che $\int_{-\infty}^{\infty} H_m H_n e^{-t^2} \, dt = 0$ per $m \ne n$.
2. Usa la formula dell'@exr:frob-hermite-recurrence e l'integrazione per parti per mostrare che $\int_{-\infty}^{\infty} H_n^2 e^{-t^2} \, dt = 2^n n! \sqrt{\pi}$.
:::

::: exercise exr:frob-frobenius-paper {level=4 source=frobenius1873}
[@frobenius1873] tratta $r$ come variabile. Per una radice doppia deriva $Y(t, r)$ rispetto a $r$, come alla fine della @sec:frob-method. Per radici che differiscono di un intero positivo $N$ moltiplica prima per un fattore che si annulla nella radice inferiore e così elimina i denominatori $F(r + k)$.

1. Per l'equazione di Bessel di ordine $0$, mostra che la ricorrenza con $a_0 = 1$ dà $a_{2m}(r) = (-1)^m \prod_{j=1}^m (r + 2j)^{-2}$ e $a_k(r) = 0$ per $k$ dispari. Calcola $a_{2m}'(0)$ e confronta con i $b_{2m}$ dell'@exr:frob-bessel-y0.
2. Per l'equazione $t^2 y'' - t y = 0$ dell'@ex:frob-log-needed, sia $a_k(r)$ dato dall'@eq:frob-frobenius-recurrence con $a_0 = 1$, e sia $Z(t, r) = r \, Y(t, r)$. Mostra che $t^2 Z_{tt} - t Z = r^2 (r - 1) t^r$, che $Z(t, 0) = y_1(t)$ e che $\frac{\partial Z}{\partial r}(t, 0) = y_1(t) \ln t + 1 - t - \frac54 t^2 + \cdots$. Verifica che questa soluzione ha $c = 1$, come nell'esempio.
:::

::: exercise exr:frob-watson-paper {level=4 source=watson1922}
Bessel incontrò le funzioni $J_n$ nel problema di Keplero del moto planetario [@watson1922, S17.2]. Un pianeta su un'ellisse di eccentricità $0 < e < 1$ ha l'anomalia eccentrica $E$ e l'anomalia media $M$, che cresce proporzionalmente al tempo, e queste sono legate dall'equazione di Keplero $M = E - e \sin E$.

1. Mostra che $E$ è una funzione crescente di $M$, con $E(M + 2\pi) = E(M) + 2\pi$, $E(-M) = -E(M)$, $E(0) = 0$ e $E(\pi) = \pi$.
2. La funzione $E - M = e \sin E$ è dispari e ha periodo $2\pi$ in $M$. Mostra con l'integrazione per parti e l'integrale di Bessel dell'@exr:frob-generating che i suoi coefficienti di Fourier in seno sono $\frac{2}{n} J_n(ne)$, quindi
$$ E = M + \sum_{n \ge 1} \frac{2}{n} J_n(ne) \sin(nM) . $$
3. Verifica numericamente per $e = \frac12$ e $M = 1$, dove $E = 1.49870$.
:::
