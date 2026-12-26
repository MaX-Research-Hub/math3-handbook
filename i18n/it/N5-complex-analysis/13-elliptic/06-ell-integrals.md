---
title: Gli integrali ellittici e la media aritmetico-geometrica
source: content/N5-complex-analysis/13-elliptic/06-ell-integrals.md
source_hash: "d2d7ada8"
translator: agent
reviewed_by: ""
---

Questa sezione mostra come $\wp$ invertisce un integrale ellittico e come la media aritmetico-geometrica di Gauss calcola i periodi.

## L'inversione di un integrale

::: definition def:ell-elliptic-integral (Integrale ellittico)
Un **integrale ellittico** è un integrale $\int R(t, \sqrt{p(t)}) \, dt$, dove $R$ è una funzione razionale di due variabili e $p$ è un polinomio di grado $3$ o $4$ a radici distinte.
:::

::: lean def:ell-elliptic-integral
:::

L'integrale $K$ dell'@eq:conf-k è un esempio, con $p(t) = (1 - t^2)(1 - k^2 t^2)$. Con $t = \sin \varphi$ diventa
$$ K(k) = \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad E(k) = \int_0^{\pi/2} \sqrt{1 - k^2 \sin^2 \varphi} \, d\varphi , $$ {#eq:ell-legendre-k}
gli integrali completi di prima e seconda specie, nella notazione di Legendre. L'ellisse $x = a \sin \varphi$, $y = b \cos \varphi$ con $a \ge b$ ed eccentricità $e = \sqrt{1 - b^2/a^2}$ ha lunghezza $4 \int_0^{\pi/2} \sqrt{a^2 \cos^2 \varphi + b^2 \sin^2 \varphi} \, d\varphi = 4 a E(e)$.

La funzione $\wp$ inverte l'integrale con $p(t) = 4t^3 - g_2 t - g_3$. Prendi un reticolo rettangolare con $\omega_1 > 0$ e $\omega_2 \in i \mathbb{R}$. Come mostra la @fig:ell-wp-real, $\wp$ è reale su $(0, \frac{\omega_1}{2}]$ e decresce da $+\infty$ a $e_1$, quindi qui $\wp' < 0$. Per l'@eq:ell-differential-equation, $\wp' = -\sqrt{4 \wp^3 - g_2 \wp - g_3}$ su questo intervallo. Per $0 < z \le \frac{\omega_1}{2}$, la sostituzione $t = \wp(s)$ dà
$$ z = \int_{\wp(z)}^{\infty} \frac{dt}{\sqrt{4t^3 - g_2 t - g_3}} , \qquad \frac{\omega_1}{2} = \int_{e_1}^{\infty} \frac{dt}{\sqrt{4t^3 - g_2 t - g_3}} . $$ {#eq:ell-inversion}
Quindi $z \mapsto \wp(z)$ è la funzione inversa dell'integrale, e il semiperiodo è un integrale ellittico completo.

## Il pendolo

Un pendolo di lunghezza $L$ soddisfa $\theta'' = -\frac{g}{L} \sin \theta$, dove $\theta$ è l'angolo dalla verticale e $g$ è l'accelerazione di gravità. Per angoli piccoli $\sin \theta \approx \theta$, e il periodo è $T_0 = 2\pi \sqrt{L/g}$, indipendente dall'ampiezza. Per angoli grandi questo non è vero.

Supponiamo che il pendolo oscilli tra $-\theta_0$ e $\theta_0$. Moltiplica l'equazione per $\theta'$ e integra. Poiché $\theta' = 0$ per $\theta = \theta_0$,
$$ \theta'^2 = \frac{2g}{L} (\cos \theta - \cos \theta_0) = \frac{4g}{L} \left( k^2 - \sin^2 \frac{\theta}{2} \right) , \qquad k = \sin \frac{\theta_0}{2} . $$
Un quarto di periodo è il tempo da $\theta = 0$ a $\theta = \theta_0$, cioè $\int_0^{\theta_0} d\theta / \theta'$. Sostituisci $\sin \frac{\theta}{2} = k \sin \varphi$. Allora $\frac12 \cos \frac{\theta}{2} \, d\theta = k \cos \varphi \, d\varphi$ e $k^2 - \sin^2 \frac{\theta}{2} = k^2 \cos^2 \varphi$, quindi
$$ \frac{d\theta}{\theta'} = \sqrt{\frac{L}{g}} \, \frac{d\varphi}{\sqrt{1 - k^2 \sin^2 \varphi}} , \qquad T = 4 \sqrt{\frac{L}{g}} \, K \left( \sin \frac{\theta_0}{2} \right) . $$ {#eq:ell-pendulum}
La @fig:ell-pendulum confronta $T$ con $T_0$.

::: figure fig:ell-pendulum {fig=n5-ell-pendulum width=0.65}
Il periodo $T$ di un pendolo che oscilla fino all'angolo $\theta_0$, diviso per il periodo $T_0$ delle oscillazioni piccole. Il rapporto è $\frac{2}{\pi} K(\sin \frac{\theta_0}{2})$. Vale $1.0174$ a $30^\circ$ e $1.1803$ a $90^\circ$, e cresce senza limite al tendere di $\theta_0$ a $180^\circ$.
:::

## La media aritmetico-geometrica

::: definition def:ell-agm (Media aritmetico-geometrica)
Per $a \ge b > 0$ poni $a_0 = a$, $b_0 = b$ e
$$ a_{n+1} = \frac{a_n + b_n}{2} , \qquad b_{n+1} = \sqrt{a_n b_n} . $$ {#eq:ell-agm}
Il limite comune $M(a, b)$ delle due successioni è la **media aritmetico-geometrica** di $a$ e $b$.
:::

::: lean def:ell-agm
:::

Il limite esiste. Per la disuguaglianza tra media aritmetica e media geometrica, $b_n \le b_{n+1} \le a_{n+1} \le a_n$. Quindi $(a_n)$ decresce, $(b_n)$ cresce, ed entrambe convergono. Inoltre
$$ a_{n+1} - b_{n+1} = \frac{(\sqrt{a_n} - \sqrt{b_n})^2}{2} = \frac{(a_n - b_n)^2}{2 (\sqrt{a_n} + \sqrt{b_n})^2} \le \frac{(a_n - b_n)^2}{8 b} , $$ {#eq:ell-agm-quadratic}
quindi i due limiti sono uguali, e il numero di cifre esatte raddoppia all'incirca a ogni passo. La @fig:ell-agm mostra i primi passi per $a = \sqrt 2$ e $b = 1$.

::: figure fig:ell-agm {fig=n5-ell-agm width=0.7}
La media aritmetico-geometrica di $\sqrt2$ e $1$. La riga $n$ mostra l'intervallo $[b_n, a_n]$. Le lunghezze degli intervalli sono $0.414$, $0.018$, $3.3 \cdot 10^{-5}$ e $1.2 \cdot 10^{-10}$, e l'ultima riga è il punto $M(\sqrt 2, 1) = 1.19814023$.
:::

::: theorem thm:ell-agm-period (Gauss) {lean="none: needs the substitution of Gauss in an elliptic integral and a limit under the integral; the proof is long"}
Per $a \ge b > 0$,
$$ \int_0^{\pi/2} \frac{d\varphi}{\sqrt{a^2 \cos^2 \varphi + b^2 \sin^2 \varphi}} = \int_0^{\infty} \frac{dt}{\sqrt{(t^2 + a^2)(t^2 + b^2)}} = \frac{\pi}{2 M(a, b)} . $$ {#eq:ell-agm-period}
:::

::: proof
La sostituzione $t = b \tan \varphi$ trasforma il primo integrale nel secondo. Chiamiamo il secondo $J(a, b)$. Mostriamo che $J(a, b) = J(a_1, b_1)$.

Sostituisci $t = \frac12 (s - \frac{ab}{s})$ in $J(a_1, b_1)$. Al variare di $s$ su $(0, \infty)$, $t$ percorre $\mathbb{R}$ una volta, e $dt = \frac{1}{2s} (s + \frac{ab}{s}) \, ds$. Un breve calcolo dà
$$ t^2 + a_1^2 = \frac{(s^2 + a^2)(s^2 + b^2)}{4 s^2} , \qquad t^2 + b_1^2 = \frac14 \left( s + \frac{ab}{s} \right)^2 . $$
Quindi
$$ \frac{dt}{\sqrt{(t^2 + a_1^2)(t^2 + b_1^2)}} = \frac{2 \, ds}{\sqrt{(s^2 + a^2)(s^2 + b^2)}} . $$
La funzione integranda di $J$ è pari in $t$, quindi $2 J(a_1, b_1) = \int_{-\infty}^{\infty} = 2 J(a, b)$.

Per induzione $J(a, b) = J(a_n, b_n)$ per ogni $n$. Poiché $b_n \le a_n$, la funzione integranda di $J(a_n, b_n)$ sta tra $(t^2 + a_n^2)^{-1}$ e $(t^2 + b_n^2)^{-1}$. Con $\int_0^\infty \frac{dt}{t^2 + c^2} = \frac{\pi}{2c}$ si ottiene $\frac{\pi}{2 a_n} \le J(a, b) \le \frac{\pi}{2 b_n}$. Al tendere di $n$ a $\infty$ entrambi gli estremi tendono a $\frac{\pi}{2 M(a, b)}$.
:::

Con $a = 1$ e $b = k' = \sqrt{1 - k^2}$, il primo integrale dell'@eq:ell-agm-period è $K(k)$ dell'@eq:ell-legendre-k, poiché $\cos^2 \varphi + k'^2 \sin^2 \varphi = 1 - k^2 \sin^2 \varphi$. Quindi
$$ K(k) = \frac{\pi}{2 M(1, \sqrt{1 - k^2})} . $$ {#eq:ell-k-agm}
Questo è il valore che l'@alg:conf-schwarz-christoffel usa come verifica. Per la costante della lemniscata $\varpi$ dell'@exr:conf-lemniscate, $\varpi = \sqrt2 \, K(\frac{1}{\sqrt 2}) = \pi / M(\sqrt 2, 1)$.

Il teorema dà anche i periodi di $\wp$. Nell'@eq:ell-inversion sostituisci $t = e_1 + s^2$. Per l'@eq:ell-roots, $4t^3 - g_2 t - g_3 = 4 s^2 (s^2 + e_1 - e_2)(s^2 + e_1 - e_3)$, e quindi
$$ \frac{\omega_1}{2} = \int_0^\infty \frac{ds}{\sqrt{(s^2 + e_1 - e_2)(s^2 + e_1 - e_3)}} = \frac{\pi}{2 M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})} . $$ {#eq:ell-half-period}
Per il reticolo quadrato, $e_2 = 0$ e $e_3 = -e_1$, quindi $\frac12 = \frac{\pi}{2 \sqrt{e_1} M(\sqrt2, 1)}$. Questo dà $e_1 = \varpi^2 \approx 6.875186$, il valore nella @fig:ell-wp-real.

## Calcolo

La somma sul reticolo dell'@eq:ell-wp converge lentamente, ma con una stima dell'errore. L'@eq:ell-wp-term limita i termini con $|\omega| \ge 2|z|$, e il ragionamento della @prop:ell-lattice-sum limita la coda.

::: algorithm alg:ell-wp (La funzione ℘ mediante una somma sul reticolo)
1. dati $\omega_1, \omega_2$, un punto $z \notin \Lambda$ e un taglio $n$ con $2|z| \le n h$
2. somma i termini dell'@eq:ell-wp e dell'@eq:ell-wp-prime su $\omega = m \omega_1 + k \omega_2$ con $\max(|m|, |k|) \le n$
3. limita il resto mediante i termini con $\max(|m|, |k|) > n$: lo strato $j$ ha $4j$ coppie $\pm \omega$, ciascuna con $|\omega| \ge j h$
4. restituisci le due somme e le due stime
:::

L'errore è dell'ordine di $n^{-2}$, quindi ogni cifra in più costa dieci volte il lavoro.

```go file=examples/N5/elliptic/elliptic.go region=wp
// Wp returns the values of the Weierstrass function and of its derivative at
// z, summed over the lattice points m W1 + k W2 with max(|m|, |k|) <= n, and
// a bound for the error of each sum. The point z must not be a lattice point.
func (L Lattice) Wp(z complex128, n int) (p, dp complex128, errP, errD float64, err error) {
    h := L.height()
    if h == 0 {
        return 0, 0, 0, 0, ErrDegenerate
    }
    if 2*cmplx.Abs(z) > float64(n)*h {
        return 0, 0, 0, 0, ErrTooLarge
    }
    p = 1 / (z * z)
    dp = -2 / (z * z * z)
    for m := -n; m <= n; m++ {
        for k := -n; k <= n; k++ {
            if m == 0 && k == 0 {
                continue
            }
            w := complex(float64(m), 0)*L.W1 + complex(float64(k), 0)*L.W2
            d := z - w
            p += 1/(d*d) - 1/(w*w)
            dp += -2 / (d * d * d)
        }
    }
    // The terms for w and -w together are at most 104/9 |z|^2/|w|^4 and
    // 832/27 |z|/|w|^4 when |w| >= 2|z|; ring j has 4j pairs, |w| >= j h.
    a := cmplx.Abs(z)
    tail := 1 / (2 * math.Pow(float64(n), 2) * math.Pow(h, 4))
    errP = 4 * 104.0 / 9 * a * a * tail
    errD = 4 * 832.0 / 27 * a * tail
    return p, dp, errP, errD, nil
}
```

La media aritmetico-geometrica è molto più veloce. L'@eq:ell-half-period richiede le radici $e_j$, e poi pochi passi dell'@eq:ell-agm.

::: algorithm alg:ell-agm (Periodi mediante la media aritmetico-geometrica)
1. date le radici reali $e_1 > e_2 > e_3$ di $4x^3 - g_2 x - g_3$
2. poni $a = \sqrt{e_1 - e_3}$ e $b = \sqrt{e_1 - e_2}$
3. ripeti $(a, b) \leftarrow (\frac{a + b}{2}, \sqrt{ab})$ finché $a$ e $b$ coincidono alla precisione di lavoro
4. restituisci $\frac{\omega_1}{2} = \frac{\pi}{2a}$
:::

```go file=examples/N5/elliptic/elliptic.go region=agm
// AGM returns the arithmetic-geometric mean of a > 0 and b > 0 and the
// number of steps until the two means agree to the precision of float64.
func AGM(a, b float64) (m float64, steps int) {
    for steps = 0; steps < 64; steps++ {
        if math.Abs(a-b) <= 4e-16*a {
            break
        }
        a, b = (a+b)/2, math.Sqrt(a*b)
    }
    return a, steps
}

// RealHalfPeriod returns the integral of 1/sqrt(4(x-e1)(x-e2)(x-e3)) over
// [e1, infinity), for real roots e1 > e2 > e3. It is the real half period
// of the lattice whose cubic has these roots.
func RealHalfPeriod(e1, e2, e3 float64) float64 {
    m, _ := AGM(math.Sqrt(e1-e3), math.Sqrt(e1-e2))
    return math.Pi / (2 * m)
}
```

Per $M(\sqrt2, 1)$ il ciclo si ferma dopo $4$ passi con $1.1981402347355923$. Per il reticolo quadrato e $n = 200$, la somma sul reticolo dà $e_1 = 6.875180$ con la stima dell'errore $1.5 \cdot 10^{-4}$; il valore esatto è $\varpi^2 = 6.875186$. Con questo $e_1$ il programma ottiene il semiperiodo $0.5000002$.

::: check chk:ell-integrals
(a) Calcola $a_1, b_1, a_2, b_2$ per $a = 2$, $b = 1$, e dai $M(2, 1)$ con tre decimali. (b) Quanto vale $T/T_0$ secondo l'@eq:ell-pendulum per $\theta_0 = 60^\circ$, sapendo che $K(\frac12) = 1.68575$? (c) Usa l'@eq:ell-agm-period per dimostrare che $M(ca, cb) = c M(a, b)$ per $c > 0$.
:::
