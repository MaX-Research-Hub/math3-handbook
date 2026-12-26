---
title: Il fenomeno di Gibbs
source: content/N8-fourier-analysis/02-convergence-summability/07-fejr-gibbs.md
source_hash: "97afc350"
translator: agent
reviewed_by: ""
---

Vicino al salto in $0$ le somme parziali dell'onda quadra $w$ superano $1$ (@fig:fejr-opening). Il picco si sposta verso il salto e la sua altezza tende a un valore del seno integrale
$$ \operatorname{Si}(x) = \int_0^x \frac{\sin u}{u} \, du . $$
Poiché $\operatorname{Si}' (x) = \frac{\sin x}{x}$, $\operatorname{Si}$ cresce su $[0, \pi]$, decresce su $[\pi, 2\pi]$ e così via; il suo valore massimo su $[0, \infty)$ è $\operatorname{Si}(\pi) = 1.85194$, e $\operatorname{Si}(x) \to \frac{\pi}{2}$ per $x \to \infty$. Poiché $\hat w(n) = 0$ per $n$ pari, $S_{2m} w = S_{2m-1} w$, quindi prendi $N = 2m - 1$.

::: theorem thm:fejr-gibbs (Il fenomeno di Gibbs per l'onda quadra) {lean="none: an analysis of the partial sums of the square wave; Mathlib has no Gibbs phenomenon"}
Sia $m \ge 1$ e $N = 2m - 1$.

1. $S_N w(\theta) = \dfrac{2}{\pi} \displaystyle\int_0^\theta \frac{\sin 2mt}{\sin t} \, dt$ per $0 \le \theta \le \pi$.
2. Su $[0, \pi]$ il valore massimo di $S_N w$ si trova in $\theta = \frac{\pi}{2m} = \frac{\pi}{N + 1}$ e in $\pi - \frac{\pi}{N + 1}$.
3. $S_N w \big( \frac{\pi}{N + 1} \big) \to \frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$ per $N \to \infty$.
4. Per ogni $\delta \in (0, \frac{\pi}{2})$, $S_N w \to 1$ uniformemente su $[\delta, \pi - \delta]$.
:::

::: proof
Parte 1. Per l'@eq:fejr-square-sum, $\frac{d}{d\theta} S_N w(\theta) = \frac{4}{\pi} \sum_{j=1}^{m} \cos (2j - 1) \theta$. La formula di Werner dà $2 \sin \theta \cos (2j - 1)\theta = \sin 2j\theta - \sin (2j - 2)\theta$, e la somma su $j$ si cancella a catena:
$$ \sum_{j=1}^{m} \cos (2j - 1) \theta = \frac{\sin 2m\theta}{2 \sin \theta} , \qquad 0 < \theta < \pi . $$ {#eq:fejr-odd-cosines}
Poiché $S_N w(0) = 0$, integrando ottieni la parte 1.

Parte 2. Ogni $\sin k\theta$ con $k$ dispari è simmetrico rispetto a $\frac{\pi}{2}$, quindi $S_N w(\pi - \theta) = S_N w(\theta)$, ed è sufficiente esaminare $[0, \frac{\pi}{2}]$. Sia $\theta_k = \frac{k\pi}{2m}$. Per la parte 1, $S_N w$ cresce su $[\theta_k, \theta_{k+1}]$ per $k$ pari e decresce per $k$ dispari. Quindi il suo valore massimo su $[0, \frac{\pi}{2}]$ si trova in uno dei punti $\theta_k$ con $k$ dispari e $k \le m$. Sia $k$ dispari con $k + 2 \le m$. Per $t \in [\theta_k, \theta_{k+1}]$ poni $t' = t + \frac{\pi}{2m}$. Allora $\sin 2mt' = -\sin 2mt \ge 0$, e $\sin t' > \sin t > 0$ perché $t < t' \le \frac{\pi}{2}$. Quindi
$$ \int_{\theta_{k+1}}^{\theta_{k+2}} \frac{\sin 2mt'}{\sin t'} \, dt' = \int_{\theta_k}^{\theta_{k+1}} \frac{-\sin 2mt}{\sin (t + \frac{\pi}{2m})} \, dt < \int_{\theta_k}^{\theta_{k+1}} \frac{-\sin 2mt}{\sin t} \, dt , $$
e per la parte 1 questo significa $S_N w(\theta_{k+2}) < S_N w(\theta_k)$. I valori in $\theta_1, \theta_3, \dots$ decrescono, e il massimo è in $\theta_1 = \frac{\pi}{2m}$.

Parte 3. Poni $u = 2mt$ nella parte 1:
$$ S_N w \Big( \frac{\pi}{2m} \Big) = \frac{2}{\pi} \int_0^\pi \frac{\sin u}{2m \sin (u / 2m)} \, du . $$
Per $m \to \infty$, $2m \sin (u/2m) \to u$ per ogni $u$. Poiché $\sin x \ge \frac{2x}{\pi}$ su $[0, \frac{\pi}{2}]$ e $\frac{u}{2m} \le \frac{\pi}{2}$, il denominatore è almeno $\frac{2u}{\pi}$ e la funzione integranda è al più $\frac{\pi}{2}$. Per la convergenza dominata l'integrale tende a $\int_0^\pi \frac{\sin u}{u} \, du = \operatorname{Si}(\pi)$.

Parte 4. Per la simmetria è sufficiente prendere $\theta \in [\delta, \frac{\pi}{2}]$. Per la Sezione 2.3, $S_N w(\frac{\pi}{2}) \to 1$. Per la parte 1 e un'integrazione per parti,
$$ \int_\theta^{\pi/2} \frac{\sin 2mt}{\sin t} \, dt = \Big[ -\frac{\cos 2mt}{2m \sin t} \Big]_\theta^{\pi/2} - \int_\theta^{\pi/2} \frac{\cos 2mt \cos t}{2m \sin^2 t} \, dt . $$
I termini al bordo sono al più $\frac{1}{2m} + \frac{1}{2m \sin \delta}$. L'ultimo integrale è al più $\frac{1}{2m} \int_\theta^{\pi/2} \frac{\cos t}{\sin^2 t} \, dt = \frac{1}{2m} \big( \frac{1}{\sin \theta} - 1 \big)$. Quindi $|S_N w(\theta) - S_N w(\frac{\pi}{2})| \le \frac{2}{\pi} \cdot \frac{3}{2m \sin \delta}$ per ogni $\theta \in [\delta, \frac{\pi}{2}]$.
:::

Quindi le somme parziali convergono a $1$ su ogni $[\delta, \pi - \delta]$, ma i loro massimi su $(0, \pi)$ tendono a $1.17898$. Il salto di $w$ in $0$ è $2$ e l'eccesso $0.17898$ ne è l'$8.95$ percento. Questo è il **fenomeno di Gibbs**. La @fig:fejr-gibbs mostra il picco che si avvicina a $0$ mantenendo la stessa altezza. Nella variabile $u = \frac{(N + 1) \theta}{\pi}$ le curve tendono a $\frac{2}{\pi} \operatorname{Si}(\pi u)$, per la dimostrazione della parte 3 con $\pi u$ al posto di $\pi$.

::: figure fig:fejr-gibbs {fig=n8-fejr-gibbs width=0.95}
(a) $S_9 w$ (linea tratteggiata), $S_{99} w$ (linea punteggiata) e $S_{999} w$ (linea continua) su $[0, 0.8]$, con i picchi $1.18233$, $1.17901$ e $1.17898$ in $\frac{\pi}{N + 1}$ (punti). (b) Le stesse somme in funzione di $u = \frac{(N + 1) \theta}{\pi}$, con la curva limite $\frac{2}{\pi} \operatorname{Si}(\pi u)$ (linea tratteggiata). Il picco è in $u = 1$.
:::

Henry Wilbraham scoprì l'eccesso nel 1848 [@wilbraham1848], e J. Willard Gibbs lo descrisse di nuovo nel 1899 [@gibbs1899].

## Calcolo del picco

Il programma qui sotto trova il picco senza usare la parte 2.

::: algorithm alg:fejr-gibbs (Il picco della somma parziale)
1. in ingresso un $N$ dispari
2. poni $x = 3/(N + 1)$
3. ripeti: calcola $d_1 = \sum_{k \text{ dispari} \le N} \cos kx$ e $d_2 = -\sum_{k \text{ dispari} \le N} k \sin kx$, e sostituisci $x$ con $x - d_1/d_2$, finché il passo è inferiore a $10^{-15} x$
4. restituisci $x$ e $S_N w(x)$
:::

```go file=examples/N8/kernels/kernels.go region=gibbs
x = 3 / float64(n+1) // a first guess near pi/(N + 1)
for step := 0; step < 50; step++ {
    d1, d2 := 0.0, 0.0 // the first and second derivatives
    for k := 1; k <= n; k += 2 {
        d1 += math.Cos(float64(k) * x)
        d2 -= float64(k) * math.Sin(float64(k)*x)
    }
    dx := d1 / d2
    x -= dx
    if math.Abs(dx) < 1e-15*x {
        break
    }
}
return x, Square(n, x)
```

I test trovano i picchi $1.18233$, $1.17901$ e $1.17898$ per $N = 9$, $99$ e $999$, in punti entro $10^{-12}$ da $\frac{\pi}{N + 1}$, e $\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$ con la regola di Simpson.

## Altri salti, e le medie di Fejér

La stessa percentuale compare in ogni salto di una funzione liscia a tratti. A2, *Algebra lineare avanzata*, l'ha osservata per il dente di sega $\frac{\pi - x}{2}$ dell'@ex:cip-sawtooth, e l'@exr:fejr-gibbs-sawtooth dimostra che il suo eccesso è $(\operatorname{Si}(\pi) - \frac{\pi}{2})/\pi = 0.0895$ del salto $\pi$. Per una funzione $f$ liscia a tratti con salti $J_i$ in $x_i$, sottrai $\frac{J_i}{\pi}$ volte il dente di sega traslato in $x_i$. Quello che resta è una funzione $g$ continua e liscia a tratti, con $\hat g(n) = \widehat{g'}(n)/(in)$ per $n \ne 0$. Per le disuguaglianze di Cauchy-Schwarz e di Bessel, $\sum_n |\hat g(n)| < \infty$, quindi $S_N g \to g$ uniformemente, per il teorema di Fejér. Ogni dente di sega converge uniformemente lontano dal proprio salto, quindi vicino a $x_i$ le somme parziali di $f$ superano di $0.0895 \, |J_i|$ nel limite.

Le medie di Fejér si comportano diversamente. Se $m \le f \le M$, allora $m \le \sigma_N f \le M$, perché $\sigma_N f(\theta)$ è una media di $f(\theta - t)$ con il peso $F_N \ge 0$ di media $1$. Per l'onda quadra $-1 < \sigma_N w < 1$, poiché $F_N$ si annulla solo in un numero finito di punti. Le medie di Fejér non superano mai il valore limite. La @fig:fejr-fejer-means le confronta con le somme parziali.

::: figure fig:fejr-fejer-means {fig=n8-fejr-fejer-means width=0.95}
(a) Le medie di Fejér $\sigma_9 w$ e $\sigma_{99} w$ dell'onda quadra su $[-\pi, \pi]$. Restano strettamente comprese tra $-1$ e $1$. (b) Vicino al salto: $S_{99} w$, con il suo picco $1.17901$, e $\sigma_{99} w$, che sale fino a $1$ senza superarlo.
:::

::: check chk:fejr-gibbs
1. Dove sono i massimi locali di $S_3 w = \frac{4}{\pi} (\sin \theta + \frac13 \sin 3\theta)$ in $(0, \pi)$? Confronta con la parte 2 del @thm:fejr-gibbs.
2. Perché l'eccesso non si può eliminare aggiungendo una costante a $w$?
3. Per una funzione $f$ con $0 \le f \le 1$, che cosa si può dire di $\sigma_N f$ e di $S_N f$?
:::
