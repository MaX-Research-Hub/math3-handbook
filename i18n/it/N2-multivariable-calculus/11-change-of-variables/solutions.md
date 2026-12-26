---
title: Soluzioni
source: content/N2-multivariable-calculus/11-change-of-variables/solutions.md
source_hash: "4b36ce18"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cov-linear
1. Sia $u = x - y$ e $v = x + 3y$. Il parallelogramma è l'insieme dei punti la cui immagine tramite la matrice $M = \begin{bmatrix} 1 & -1 \\ 1 & 3 \end{bmatrix}$ appartiene al rettangolo $R = [0, 2] \times [0, 4]$, quindi è $M^{-1}(R)$. Per l'@eq:cov-linear-volume la sua area è $|\det M^{-1}| \, v(R) = \frac{8}{4} = 2$.
2. Una rotazione attorno all'origine manda il disco $D$ in se stesso, e $|\det A| = |\cos^2\alpha + \sin^2\alpha| = 1$. Quindi l'@eq:cov-linear-integral diventa $\iint_D f = \iint_D f \circ A$.
:::

::: answer chk:cov-theorem
1. La matrice jacobiana è $\begin{bmatrix} 2u & -2v \\ 2v & 2u \end{bmatrix}$, quindi $\partial(x, y)/\partial(u, v) = 4u^2 + 4v^2$.
2. Nelle variabili dell'@ex:cov-hyperbolas, $y/x = v$, quindi l'integrale è $\int_1^2 \int_1^2 v \cdot \frac{1}{2v} \, du \, dv = \frac12$.
3. Il primo membro è $\int_0^1 1 \, du = 1$, mentre il secondo è $\int_{-1}^1 2|u| \, du = 2$. L'applicazione non è iniettiva sull'interno $(-1, 1)$, perché $u$ e $-u$ hanno la stessa immagine, e copre $[0, 1]$ due volte. La sua derivata è inoltre 0 in $u = 0$.
:::

::: answer chk:cov-polar
1. In coordinate polari $x^2 + y^2 = r^2$, quindi l'integrale è $\int_0^{2\pi} \int_0^2 r^3 \, dr \, d\theta = 2\pi \cdot 4 = 8\pi$.
2. L'area è $\int_{-\pi/4}^{\pi/4} \int_0^{\cos 2\theta} r \, dr \, d\theta = \frac12 \int_{-\pi/4}^{\pi/4} \cos^2 2\theta \, d\theta = \frac12 \cdot \frac{\pi}{4} = \frac{\pi}{8}$.
3. $\int_0^\pi \int_0^1 r\sin\theta \cdot r \, dr \, d\theta = \frac13 \cdot 2 = \frac23$, il valore dell'@ex:mult-half-disc. Qui l'integrale è il prodotto di due integrali in una variabile.
:::

::: answer chk:cov-spherical
1. Il solido è $r^2 \le z \le 1$ sul disco unitario, quindi il suo volume è $\int_0^{2\pi} \int_0^1 (1 - r^2) \, r \, dr \, d\theta = 2\pi \big( \frac12 - \frac14 \big) = \frac{\pi}{2}$.
2. $\int_0^{2\pi} \int_0^\pi \int_0^1 \rho^2 \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac15 = \frac{4\pi}{5}$.
3. $\int_0^{2\pi} \int_0^{\pi/2} \int_1^2 \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 1 \cdot \frac73 = \frac{14\pi}{3}$. È la metà della differenza dei volumi delle palle di raggio 2 e 1.
:::

::: answer chk:cov-ball
1. $\omega_4 = \frac{2\pi}{4} \omega_2 = \frac{\pi^2}{2} \approx 4.935$ e $\omega_5 = \frac{2\pi}{5} \omega_3 = \frac{8\pi^2}{15} \approx 5.264$.
2. Per l'@eq:cov-ball-scaling la palla di raggio $\frac12$ ha volume $2^{-10} \omega_{10}$, quindi la quota è $2^{-10} \approx 0.001$, circa un decimo di per cento. Quasi tutto il volume si trova vicino alla superficie.
:::

::: answer chk:cov-gaussian
1. Qui $A = \begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$, quindi per l'@eq:cov-gauss-rn l'integrale vale $\pi / \sqrt6 \approx 1.283$. È anche il prodotto dei due integrali $\sqrt{\pi/2}$ e $\sqrt{\pi/3}$ in una variabile.
2. L'esponente è $-\big( (x + y)^2 + z^2 \big)$ e la matrice della forma ha determinante 0, quindi la @prop:gaussian-integral-rn non si applica. L'integrale è infinito. Sulla retta $x = -y$, $z = 0$ l'integrando vale 1. Con le nuove variabili $u = x + y$, $w = x - y$ e $z$, il cui determinante jacobiano ha valore assoluto $\frac12$, l'integrale sulla regione $|w| \le L$ vale $\frac12 \cdot 2L \cdot \sqrt\pi \cdot \sqrt\pi = \pi L$, che tende a infinito al crescere di $L$.
:::

## Esercizi

::: solution exr:cov-polar-practice
1. $\int_0^{2\pi} \int_1^2 \frac{1}{r^2} \, r \, dr \, d\theta = 2\pi \ln 2 \approx 4.355$.
2. $\int_0^{2\pi} \int_0^1 r \cdot r \, dr \, d\theta = \frac{2\pi}{3}$.
3. La regione è $0 \le x \le 1$, $0 \le y \le \sqrt{1 - x^2}$, il quarto di disco unitario nel primo quadrante. In coordinate polari è $0 \le r \le 1$, $0 \le \theta \le \frac{\pi}{2}$, e l'integrando è $r^3$. Quindi l'integrale vale $\int_0^{\pi/2} \int_0^1 r^3 \cdot r \, dr \, d\theta = \frac{\pi}{2} \cdot \frac15 = \frac{\pi}{10}$.
:::

::: solution exr:cov-space-practice
1. Il solido è $r^2 \le z \le 4$ sopra il disco $r \le 2$. Il suo volume è $\int_0^{2\pi} \int_0^2 (4 - r^2) \, r \, dr \, d\theta = 2\pi (8 - 4) = 8\pi$.
2. $\int_0^{2\pi} \int_0^\pi \int_0^2 \rho^4 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac{32}{5} = \frac{128\pi}{5}$.
3. $\iiint_H z \, dV = \int_0^{2\pi} \int_0^{\pi/2} \int_0^1 \rho\cos\varphi \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot \frac12 \cdot \frac14 = \frac{\pi}{4}$. Il volume di $H$ è $\frac{2\pi}{3}$ e per simmetria il centro di massa sta sull'asse $z$, all'altezza $\frac{\pi/4}{2\pi/3} = \frac38$.
:::

::: solution exr:cov-linear-practice
La matrice $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ manda $(1, 0)$, $(0, 1)$ e $(1, 1)$ in $(2, 1)$, $(1, 2)$ e $(3, 3)$, quindi $T = A([0, 1]^2)$ e $\det A = 3$. Per $(x, y) = A(u, v)$ si ha $x + y = 3u + 3v$. Per l'@eq:cov-linear-integral,
$$ \iint_T (x + y) \, dA = 3 \int_0^1 \int_0^1 3(u + v) \, du \, dv = 9 \cdot 1 = 9 . $$
:::

::: solution exr:cov-jacobian-practice
1. La matrice jacobiana è $\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$, con determinante $-2$. L'applicazione moltiplica le aree per 2.
2. La matrice jacobiana è $\begin{pmatrix} a\cos\theta & -a r \sin\theta \\ b \sin\theta & b r \cos\theta \end{pmatrix}$, con determinante $ab r(\cos^2\theta + \sin^2\theta) = abr$.
3. La matrice jacobiana è $\begin{pmatrix} e^u \cos v & -e^u \sin v \\ e^u \sin v & e^u \cos v \end{pmatrix}$, con determinante $e^{2u} > 0$. L'applicazione non è iniettiva su $\mathbb{R}^2$, perché $(u, v)$ e $(u, v + 2\pi)$ hanno la stessa immagine. Sulla striscia è iniettiva: $e^u$ è la distanza dell'immagine dall'origine, quindi determina $u$, e $v$ è l'angolo dell'immagine, determinato in $(-\pi, \pi)$. Un determinante mai nullo dà un'applicazione iniettiva in un intorno di ogni punto, non su tutto l'insieme.
:::

::: solution exr:cov-triangle
L'inversa dell'applicazione lineare è $x = \frac{u + v}{2}$, $y = \frac{v - u}{2}$, con determinante $\frac12$. Le condizioni $x \ge 0$, $y \ge 0$ e $x + y \le 1$ diventano $u \ge -v$, $u \le v$ e $v \le 1$. Quindi la parte $T_\delta$ di $T$ con $x + y \ge \delta$ è l'immagine del trapezio $\delta \le v \le 1$, $-v \le u \le v$, sul quale l'integrando $e^{u/v}$ è continua. Per l'@eq:cov-linear-integral e il teorema di Fubini,
$$ \iint_{T_\delta} e^{(x - y)/(x + y)} \, dA = \frac12 \int_\delta^1 \int_{-v}^{v} e^{u/v} \, du \, dv = \frac12 \int_\delta^1 v \big( e - e^{-1} \big) \, dv = \frac{e - e^{-1}}{4} \big( 1 - \delta^2 \big) . $$
Sul resto di $T$, un triangolo di area $\delta^2/2$, l'integrando resta compresa tra $e^{-1}$ ed $e$, quindi il suo contributo tende a 0. La funzione è integrabile su $T$ per il @thm:mult-integrable-content-zero, poiché è limitata e continua tranne che in un punto. Quindi l'integrale vale $\frac{e - e^{-1}}{4} \approx 0.588$.
:::

::: solution exr:cov-rotated-square
L'applicazione inversa è $x = \frac{u + v}{2}$, $y = \frac{v - u}{2}$, con $\frac{\partial(x, y)}{\partial(u, v)} = \frac14 + \frac14 = \frac12$. I vertici vanno in $(u, v) = (\pi, \pi)$, $(\pi, 3\pi)$, $(-\pi, 3\pi)$ e $(-\pi, \pi)$, quindi $R$ è l'immagine del rettangolo $[-\pi, \pi] \times [\pi, 3\pi]$. Per il @thm:linear-change-volume,
$$ \iint_R (x - y)^2 \sin^2(x + y) \, dA = \frac12 \int_{-\pi}^{\pi} u^2 \, du \int_{\pi}^{3\pi} \sin^2 v \, dv = \frac12 \cdot \frac{2\pi^3}{3} \cdot \pi = \frac{\pi^4}{3} . $$
:::

::: solution exr:cov-ellipsoid
1. L'applicazione $\boldsymbol{\Phi}(r, \theta) = (ar\cos\theta, \, br\sin\theta)$ ha determinante jacobiano $abr$. Manda il rettangolo $[0, 1] \times [0, 2\pi]$ sull'ellisse e soddisfa le condizioni del @cor:cov-boundary, quindi l'area è $\int_0^{2\pi} \int_0^1 abr \, dr \, d\theta = \pi ab$, come nell'@ex:cov-ellipse.
2. La matrice diagonale con elementi $a, b, c$ manda la palla unitaria nell'ellissoide, perché $(au, bv, cw)$ soddisfa la disuguaglianza dell'ellissoide esattamente quando $u^2 + v^2 + w^2 \le 1$. Per il @thm:linear-change-volume il volume è $abc \cdot \frac43 \pi = \frac43 \pi abc$.
3. Scriviamo $A = Q \Lambda Q^{\mathsf T}$ con $Q$ ortogonale e $\Lambda$ diagonale con gli autovalori $\lambda_1, \lambda_2 > 0$, e poniamo $B = Q \Lambda^{-1/2}$. Per $\mathbf{x} = B\mathbf{u}$ si ha $\mathbf{x} \cdot A\mathbf{x} = \mathbf{u} \cdot \Lambda^{-1/2} \Lambda \Lambda^{-1/2} \mathbf{u} = \lVert \mathbf{u} \rVert^2$. Quindi $B$ manda il disco unitario nell'ellisse, e l'area è $|\det B| \, \pi = \pi / \sqrt{\lambda_1 \lambda_2} = \pi / \sqrt{\det A}$.
:::

::: solution exr:cov-ball-mass
1. $m = \int_0^{2\pi} \int_0^\pi \int_0^R \delta_0 \big( 1 - \frac{\rho}{R} \big) \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi\delta_0 \Big( \frac{R^3}{3} - \frac{R^3}{4} \Big) = \frac{\pi \delta_0 R^3}{3}$.
2. Il quadrato della distanza dall'asse $z$ è $x^2 + y^2 = \rho^2 \sin^2\varphi$ e $\int_0^\pi \sin^3\varphi \, d\varphi = \frac43$. Quindi
$$ I = 2\pi \cdot \frac43 \cdot \delta_0 \int_0^R \Big( 1 - \frac{\rho}{R} \Big) \rho^4 \, d\rho = \frac{8\pi\delta_0}{3} \Big( \frac{R^5}{5} - \frac{R^5}{6} \Big) = \frac{4\pi\delta_0 R^5}{45} , $$
e $k = I / (mR^2) = \frac{4}{45} \cdot 3 = \frac{4}{15} \approx 0.267$. Questo è minore di $\frac25$, perché una parte maggiore della massa si trova vicino al centro, quindi vicino all'asse. La Terra è più densa nel nucleo e il suo valore misurato di $k$ è circa $0.33$.
3. Per simmetria il centro di massa sta sull'asse $z$. Come nell'@exr:cov-space-practice, $\iiint z \, dV = 2\pi \cdot \frac12 \cdot \frac{R^4}{4} = \frac{\pi R^4}{4}$ e il volume è $\frac{2\pi R^3}{3}$. Quindi $\bar z = \frac38 R$.
:::

::: solution exr:cov-half-disc
1. Per simmetria $\bar x = 0$. L'area è $A = \frac{\pi R^2}{2}$ e in coordinate polari $\iint_H y \, dA = \int_0^\pi \int_0^R r \sin\theta \cdot r \, dr \, d\theta = \frac{R^3}{3} \cdot 2 = \frac{2R^3}{3}$. Quindi $\bar y = \frac{2R^3/3}{\pi R^2/2} = \frac{4R}{3\pi}$.
2. $2\pi \bar y A = 2\pi \cdot \frac{4R}{3\pi} \cdot \frac{\pi R^2}{2} = \frac43 \pi R^3$, il volume della palla (@ex:cov-ball-volume).
3. Usiamo le coordinate $(x, r, \theta) \mapsto (x, r\cos\theta, r\sin\theta)$, le coordinate cilindriche con asse $x$. Il loro determinante jacobiano è $r$, come per l'applicazione dell'@eq:cov-cylindrical con i ruoli degli assi scambiati. Il solido $S$ è l'immagine di $D \times [0, 2\pi]$, dove $(x, r)$ varia in $D$ e $r$ ha il ruolo di $y$. Quindi
$$ v(S) = \int_0^{2\pi} \iint_D r \, dA \, d\theta = 2\pi \iint_D y \, dA = 2\pi \bar y \, v(D) . $$
L'applicazione non è iniettiva dove $r = 0$ e dove $\theta \in \{0, 2\pi\}$, ma questi punti appartengono al bordo di $D \times [0, 2\pi]$, un insieme di contenuto nullo, quindi si può applicare il @cor:cov-boundary.
:::

::: solution exr:cov-ball-recursion
1. Per $-1 \le t \le 1$, la fetta della palla unitaria con $x_n = t$ è la palla di raggio $\sqrt{1 - t^2}$ in $\mathbb{R}^{n-1}$, di volume $\omega_{n-1} (1 - t^2)^{(n-1)/2}$ per l'@eq:cov-ball-scaling. Il teorema di Fubini con $x_n$ come variabile esterna dà $\omega_n = \omega_{n-1} W_n$.
2. Con $t = \sin s$, $W_n = \int_{-\pi/2}^{\pi/2} \cos^n s \, ds = 2 I_n$ con $I_n = \int_0^{\pi/2} \cos^n s \, ds$. Da $I_0 = \frac{\pi}{2}$, $I_1 = 1$ e $I_n = \frac{n-1}{n} I_{n-2}$ si ottiene $W_2 = \frac{\pi}{2}$, $W_3 = \frac43$, $W_4 = \frac{3\pi}{8}$ e $W_5 = \frac{16}{15}$. Quindi $\omega_2 = 2 \cdot \frac{\pi}{2} = \pi$, $\omega_3 = \frac43 \pi$, $\omega_4 = \frac43 \pi \cdot \frac{3\pi}{8} = \frac{\pi^2}{2}$ e $\omega_5 = \frac{\pi^2}{2} \cdot \frac{16}{15} = \frac{8\pi^2}{15}$, i valori del @thm:volume-ball.
3. Per $n = 1$: $\Gamma(\frac32) = \frac12 \Gamma(\frac12) = \frac{\sqrt\pi}{2}$, quindi la formula dà $\sqrt\pi / \frac{\sqrt\pi}{2} = 2$. Per $n = 2$: $\pi / \Gamma(2) = \pi$. Se la formula vale per $n - 2$, allora per l'@eq:cov-ball-recursion
$$ \omega_n = \frac{2\pi}{n} \cdot \frac{\pi^{(n-2)/2}}{\Gamma\big( \frac{n}{2} \big)} = \frac{\pi^{n/2}}{\frac{n}{2} \, \Gamma\big( \frac{n}{2} \big)} = \frac{\pi^{n/2}}{\Gamma\big( \frac{n}{2} + 1 \big)} . $$
Il valore $\Gamma(\frac12) = \int_0^\infty t^{-1/2} e^{-t} \, dt$ diventa $2\int_0^\infty e^{-s^2} \, ds = \sqrt\pi$ con $t = s^2$, per la @prop:gaussian-integral-polar.
4. Con $s = r^2$, $\int_0^\infty e^{-r^2} r^{n-1} \, dr = \frac12 \int_0^\infty e^{-s} s^{n/2 - 1} \, ds = \frac12 \Gamma\big( \frac{n}{2} \big)$. Quindi l'@eq:cov-gauss-standard dà $\pi^{n/2} = n\omega_n \cdot \frac12 \Gamma\big( \frac{n}{2} \big) = \omega_n \Gamma\big( \frac{n}{2} + 1 \big)$, la stessa formula.
:::

::: solution exr:cov-gaussian-matrix
1. L'esponente è $-\mathbf{x} \cdot A\mathbf{x}$ con $A = \begin{bmatrix} 2 & 1 \\ 1 & 5 \end{bmatrix}$. Questa matrice è definita positiva, poiché $2 > 0$ e $\det A = 9 > 0$. Per l'@eq:cov-gauss-rn l'integrale vale $\pi / \sqrt9 = \pi/3$.
2. Sia $\mathbf{c} = \frac12 A^{-1}\mathbf{b}$, così che $2A\mathbf{c} = \mathbf{b}$, e poniamo $\mathbf{x} = \mathbf{y} + \mathbf{c}$. Poiché $A$ è simmetrica,
$$ -\mathbf{x} \cdot A\mathbf{x} + \mathbf{b} \cdot \mathbf{x} = -\mathbf{y} \cdot A\mathbf{y} - 2\mathbf{c} \cdot A\mathbf{y} - \mathbf{c} \cdot A\mathbf{c} + \mathbf{b} \cdot \mathbf{y} + \mathbf{b} \cdot \mathbf{c} = -\mathbf{y} \cdot A\mathbf{y} + \tfrac12 \mathbf{b} \cdot \mathbf{c} , $$
perché $2\mathbf{c} \cdot A\mathbf{y} = \mathbf{b} \cdot \mathbf{y}$ e $\mathbf{c} \cdot A\mathbf{c} = \frac12 \mathbf{b} \cdot \mathbf{c}$. Qui $\frac12 \mathbf{b} \cdot \mathbf{c} = \frac14 \mathbf{b} \cdot A^{-1}\mathbf{b}$. La traslazione $\mathbf{y} \mapsto \mathbf{y} + \mathbf{c}$ non cambia l'integrale di una funzione positiva su $\mathbb{R}^n$. Infatti, la palla di raggio $R$ centrata in $\mathbf{c}$ è compresa tra le palle di raggio $R - \lVert \mathbf{c} \rVert$ e $R + \lVert \mathbf{c} \rVert$ centrate nell'origine, quindi i limiti sulle due famiglie di palle sono uguali. Ora l'@eq:cov-gauss-rn dà il risultato.
3. La densità è $\varphi(\mathbf{x}) = (2\pi)^{-n/2} (\det\Sigma)^{-1/2} e^{-\mathbf{x} \cdot \Sigma^{-1}\mathbf{x}/2}$. Applichiamo il punto 2 con $A = \frac12 \Sigma^{-1}$ e $\mathbf{b} = \mathbf{t}$. Allora $A^{-1} = 2\Sigma$ e $\sqrt{\det A} = 2^{-n/2} (\det\Sigma)^{-1/2}$, quindi
$$ \int e^{\mathbf{t} \cdot \mathbf{x}} \varphi(\mathbf{x}) \, d\mathbf{x} = \frac{1}{(2\pi)^{n/2} \sqrt{\det\Sigma}} \cdot \pi^{n/2} \, 2^{n/2} \sqrt{\det\Sigma} \cdot e^{\mathbf{t} \cdot 2\Sigma\mathbf{t}/4} = e^{\mathbf{t} \cdot \Sigma\mathbf{t}/2} . $$
:::

::: solution exr:cov-improper
1. L'integrando è positivo, quindi possiamo prendere il limite su dischi. Sul disco di raggio $R$ l'integrale è $2\pi \int_0^R \frac{r}{(1 + r^2)^p} \, dr = \pi \int_0^{R^2} (1 + s)^{-p} \, ds$. Per $R \to \infty$ questo resta finito esattamente quando $p > 1$, e in tal caso vale $\pi/(p - 1)$.
2. In coordinate sferiche l'integrale sulla palla di raggio $R$ è $4\pi \int_0^R \frac{\rho^2}{(1 + \rho^2)^p} \, d\rho$. Per $\rho$ grande l'integrando è vicino a $\rho^{2 - 2p}$, quindi l'integrale è finito esattamente quando $2p - 2 > 1$, cioè $p > \frac32$.
3. In coordinate polari $E$ è contenuta nel settore $r \ge 1$, $0 \le \theta \le \frac{\pi}{4}$, perché $x \ge 1$ implica $r \ge 1$. E contiene il settore $r \ge \sqrt2$, $0 \le \theta \le \frac{\pi}{4}$, perché lì $x = r\cos\theta \ge \sqrt2 \cdot \frac{\sqrt2}{2} = 1$ e $y \le x$. Su un settore $r \ge a$, $0 \le \theta \le \frac{\pi}{4}$, l'integrale di $r^{-2p}$ è $\frac{\pi}{4} \int_a^\infty r^{1 - 2p} \, dr$, che è finito esattamente quando $p > 1$. Quindi l'integrale su $E$ è finito esattamente quando $p > 1$.
:::

::: solution exr:cov-ball-monte-carlo
Il file `examples/N2/cubature/ball_test.go` calcola la tabella con $N = 10^6$ punti in ogni dimensione, e anche la dimensione 20. I valori esatti provengono dall'@eq:cov-ball-recursion:

```go file=examples/N2/cubature/ball_test.go region=ballvolume
w := 1.0 // omega_0
if n%2 == 1 {
    w = 2 // omega_1
}
for k := 2 + n%2; k <= n; k += 2 {
    w *= 2 * math.Pi / float64(k)
}
return w
```
Il risultato è riportato qui sotto. Le colonne sono $n$, la stima con il suo errore standard, il valore esatto, l'errore relativo e l'errore standard relativo.
```text
n=2   3.1413 +- 0.0016  exact 3.1416  error  -0.0%  se/exact  0.1%
n=4   4.9395 +- 0.0074  exact 4.9348  error  +0.1%  se/exact  0.1%
n=6   5.1301 +- 0.0174  exact 5.1677  error  -0.7%  se/exact  0.3%
n=8   4.0438 +- 0.0319  exact 4.0587  error  -0.4%  se/exact  0.8%
n=10  2.5887 +- 0.0514  exact 2.5502  error  +1.5%  se/exact  2.0%
n=12  1.3189 +- 0.0735  exact 1.3353  error  -1.2%  se/exact  5.5%
n=20  0.0000 +- 0.0000  exact 0.0258  error -100.0%  se/exact  0.0%
```
1. Fino a $n = 12$ gli errori restano entro circa due errori standard. L'errore standard relativo cresce dallo $0.1$ per cento nel piano al $5.5$ per cento in dimensione 12. In dimensione 20 nessuno dei $10^6$ punti cade nella palla e la stima è 0.
2. Ogni punto cade nella palla con probabilità $p = \omega_n / 2^n$. La funzione che vale 1 sulla palla ha media $p$ e varianza $p(1 - p)$ sul cubo, quindi l'errore standard della stima è $2^n \sqrt{p(1 - p)/N}$ e l'errore standard relativo è $\sqrt{(1 - p)/(pN)}$. Poiché $p$ decresce rapidamente con $n$, questo cresce. In dimensione 12, $p \approx 3.3 \cdot 10^{-4}$ e $\sqrt{1/(pN)} \approx 0.055$, come nella tabella. In dimensione 20, $p \approx 2.5 \cdot 10^{-8}$, e un errore relativo del 10 per cento richiede $N \approx 1/(0.01 \, p) \approx 4 \cdot 10^9$ punti. Un metodo migliore estrae i punti da una distribuzione normale, oppure usa la ricorsione.
:::

::: solution exr:cov-disc-lean
La dimostrazione passa alle coordinate polari con `integral_comp_polarCoord_symm`. Sull'immagine, la funzione $p.1 \cdot f(\mathbf{P}(p))$ è uguale al prodotto di $r \cdot \mathbf{1}_{r < 1}$ e della costante 1, perché $(r\cos\theta)^2 + (r\sin\theta)^2 = r^2$. Il teorema di Fubini per un prodotto, `setIntegral_prod_mul`, suddivide l'integrale in $\int_0^1 r \, dr = \frac12$ e la lunghezza $2\pi$ di $(-\pi, \pi)$. Questo file compila con Mathlib:
```lean
import Mathlib.Analysis.SpecialFunctions.PolarCoord
import Mathlib.MeasureTheory.Integral.Prod
import Mathlib.MeasureTheory.Integral.IntervalIntegral.Basic
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic

open MeasureTheory Set Real

/-- The open unit disc in `ℝ × ℝ`, given by `x ^ 2 + y ^ 2 < 1`. -/
def disc : Set (ℝ × ℝ) := {p | p.1 ^ 2 + p.2 ^ 2 < 1}

example : ∫ p : ℝ × ℝ, disc.indicator (fun _ => (1 : ℝ)) p = π := by
  rw [← integral_comp_polarCoord_symm, polarCoord_target]
  have key : ∀ p ∈ Ioi (0 : ℝ) ×ˢ Ioo (-π) π,
      p.1 • disc.indicator (fun _ => (1 : ℝ)) (polarCoord.symm p)
        = (Iio (1 : ℝ)).indicator id p.1 * 1 := by
    rintro ⟨r, θ⟩ ⟨hr, -⟩
    have hr : 0 < r := hr
    have h : (r * cos θ) ^ 2 + (r * sin θ) ^ 2 = r ^ 2 := by
      nlinarith [sin_sq_add_cos_sq θ]
    by_cases h1 : r < 1
    · have : (r * cos θ, r * sin θ) ∈ disc := by
        show (r * cos θ) ^ 2 + (r * sin θ) ^ 2 < 1
        rw [h]; nlinarith
      simp [polarCoord_symm_apply, indicator_of_mem this, h1]
    · have : (r * cos θ, r * sin θ) ∉ disc := by
        show ¬ (r * cos θ) ^ 2 + (r * sin θ) ^ 2 < 1
        rw [h]; nlinarith
      simp [polarCoord_symm_apply, indicator_of_notMem this, h1]
  rw [setIntegral_congr_fun (measurableSet_Ioi.prod measurableSet_Ioo) key,
    Measure.volume_eq_prod,
    setIntegral_prod_mul (fun r : ℝ => (Iio (1 : ℝ)).indicator id r) (fun _ : ℝ => (1 : ℝ))]
  rw [setIntegral_indicator measurableSet_Iio, Ioi_inter_Iio, ← integral_Ioc_eq_integral_Ioo,
    ← intervalIntegral.integral_of_le zero_le_one, integral_id]
  simp [volume_real_Ioo_of_le (by linarith [pi_pos] : -π ≤ π)]
  ring
```
Il passo `Measure.volume_eq_prod` è necessario perché la misura su `ℝ × ℝ` è scritta `volume`, mentre `setIntegral_prod_mul` è enunciato per la misura prodotto.
:::

::: solution exr:cov-full-proof
1. Sia $M$ una limitazione superiore di $|h|$ e sia $\varepsilon > 0$. Estendiamo $h$ per zero a una scatola $Q$ che contiene $D$ nel suo interno. Poiché $\partial D$ ha contenuto nullo, per $s$ piccolo i cubi della griglia che incontrano $\partial D$ hanno volume totale minore di $\varepsilon$. Per vederlo, ricopriamo $\partial D$ con un numero finito di scatole aperte di volume totale minore di $\varepsilon/2$ e prendiamo $s$ minore della distanza da $\partial D$ al complementare della loro unione, diviso per $\sqrt n$. Un cubo che incontra $D$ è contenuto nell'interno di $D$ oppure incontra $\partial D$. Sui cubi nell'interno, $h$ è uniformemente continua, quindi per $s$ piccolo si ha $\sup_C h - h \le \varepsilon$ su ciascuno di essi. Dunque $S_s$ differisce da $\int_D h$ al più di $\varepsilon \, v(Q)$ sui cubi interni e al più di $2M\varepsilon$ sugli altri.
2. Un diffeomorfismo è un omeomorfismo da $U$ sull'aperto $V$, quindi manda gli aperti di $U$ in aperti. Dunque manda l'interno di $D$ sull'interno di $\boldsymbol{\Phi}(D)$. L'insieme $\boldsymbol{\Phi}(D)$ è compatto, quindi è chiuso, e $\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(D) \setminus \operatorname{int} \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(D \setminus \operatorname{int} D) = \boldsymbol{\Phi}(\partial D)$, poiché $\boldsymbol{\Phi}$ è iniettiva.
3. Per l'@eq:cov-linear-volume, $v\big( T(C) \big) = |\det T| \, v(C)$. Una traslazione di vettore $\mathbf{p}$ manda ogni scatola in una scatola con gli stessi lati. Dunque manda una partizione di una scatola in una partizione della scatola traslata, con le stesse somme inferiori e superiori per la funzione indicatrice traslata, e il volume non cambia.
4. La dimostrazione del @thm:change-of-variables nella @sec:cov-theorem ha tre passi, e il punto 1 colma l'unica lacuna. Per $f \ge 0$, ricopriamo $D$ con i cubi $C$ della griglia di lato $s$. Per il @lem:cov-near-parallelogram, $\boldsymbol{\Phi}(C)$ è contenuto in $\boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(C' - \mathbf{c})$, dove $C'$ è il cubo con lo stesso centro $\mathbf{c}$ e lato $(1 + \varepsilon)s$. Per il punto 3 il suo volume è al più $(1 + \varepsilon)^n |\det J_{\boldsymbol{\Phi}}(\mathbf{c})| \, v(C)$. Sommiamo $\sup_{\boldsymbol{\Phi}(C)} f$ moltiplicato per questa limitazione sui cubi, e facciamo tendere $s \to 0$ e poi $\varepsilon \to 0$. Per il punto 1, applicato a $h = (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$ e per la continuità di $\det J_{\boldsymbol{\Phi}}$, si ottiene l'@eq:cov-half. La disuguaglianza inversa è l'@eq:cov-half per $\boldsymbol{\Phi}^{-1}$ e la funzione $(f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$, con la regola della catena $\det J_{\boldsymbol{\Phi}^{-1}}(\boldsymbol{\Phi}(\mathbf{u})) \det J_{\boldsymbol{\Phi}}(\mathbf{u}) = 1$. Il punto 2 e il @lem:cov-lipschitz-content-zero mostrano che $\boldsymbol{\Phi}(D)$ è di Jordan misurabile. Per $f$ di segno qualsiasi, aggiungiamo una costante.
5. L'immagine è $\boldsymbol{\Phi}(D) = [-1, 1]^2$, di area 4, e $\iint_D |3u^2| \, du \, dv = 2 \cdot 2 = 4$. Dividiamo $D$ in $D_1 = [-1, 0] \times [-1, 1]$ e $D_2 = [0, 1] \times [-1, 1]$. Nell'interno di ogni parte si ha $u \ne 0$, quindi $\boldsymbol{\Phi}$ è iniettiva con $\det J_{\boldsymbol{\Phi}} = 3u^2 \ne 0$, e il @cor:cov-boundary dà l'@eq:cov-formula su $D_1$ e su $D_2$. Le immagini $\boldsymbol{\Phi}(D_1)$ e $\boldsymbol{\Phi}(D_2)$ si incontrano in un segmento, che ha contenuto nullo, così le due formule si sommano dando la formula su $D$.
:::

::: hint exr:cov-ball-recursion
Nel punto 2, la ricorrenza $I_n = \frac{n-1}{n} I_{n-2}$ deriva dall'integrazione per parti, come in N1. Nel punto 3, verifica i primi due casi e usa l'induzione a passi di 2.
:::

::: hint exr:cov-gaussian-matrix
Nel punto 2, cerca una traslazione $\mathbf{x} = \mathbf{y} + \mathbf{c}$ che elimini il termine lineare in $\mathbf{y}$. Nel punto 3, la matrice $A$ è $\frac12 \Sigma^{-1}$.
:::

::: hint exr:cov-improper
Per una funzione positiva, il limite su dischi o palle dà l'integrale. Per il punto 3, trova due settori, uno contenuto in $E$ e uno che contiene $E$.
:::

::: hint exr:cov-full-proof
Nel punto 1, un cubo che incontra $D$ ma non è contenuto nell'interno di $D$ incontra $\partial D$. Nel punto 2, un diffeomorfismo manda insiemi aperti in insiemi aperti.
:::
