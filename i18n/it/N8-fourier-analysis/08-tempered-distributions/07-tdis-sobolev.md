---
title: Spazi di Sobolev su $\mathbb{R}^n$
source: content/N8-fourier-analysis/08-tempered-distributions/07-tdis-sobolev.md
source_hash: "7b8a26aa"
translator: agent
reviewed_by: ""
---

Per la @prop:tdis-rules una derivata di $T$ moltiplica $\hat T$ per una potenza di $\xi$. Quindi $T$ e le sue derivate fino all'ordine $m$ appartengono a $L^2$ quando $(1 + |\xi|^2)^{m/2} \hat T$ appartiene a $L^2$. Questo ha senso per ogni $m$ reale.

::: definition def:tdis-sobolev (Spazio di Sobolev)
Sia $s \in \mathbb{R}$. Lo **spazio di Sobolev** $H^s(\mathbb{R}^n)$ è l'insieme delle distribuzioni $T \in \mathcal{S}'(\mathbb{R}^n)$ per cui $\hat T$ è una funzione misurabile con
$$ \lVert T \rVert_{H^s}^2 = \int_{\mathbb{R}^n} (1 + |\xi|^2)^s \, |\hat T(\xi)|^2 \, d\xi < \infty . $$ {#eq:tdis-sobolev}
:::

::: lean def:tdis-sobolev
:::

Per il @thm:tdis-l2-restriction, $H^0(\mathbb{R}^n) = L^2(\mathbb{R}^n)$ con la stessa norma. Il peso cresce con $s$, quindi $H^t \subset H^s$ per $t > s$ (@fig:tdis-sobolev). Per $s \ge 0$ gli elementi sono funzioni in $L^2$. Per $s < 0$ non è detto che siano funzioni, ma le loro trasformate lo sono sempre. La definizione è quella di $H^s(\mathbb{T})$ (@def:ltwo-sobolev), con l'integrale sulle frequenze $\xi \in \mathbb{R}^n$ al posto della somma su $n \in \mathbb{Z}$, e qui $s$ può essere anche negativo.

Il moltiplicatore $(1 + |\xi|^2)^{s/2}$ ha crescita temperata. Quindi $J_s T$, la trasformata inversa di $(1 + |\xi|^2)^{s/2} \hat T$, è definita per ogni $T \in \mathcal{S}'(\mathbb{R}^n)$, e $J_s$ è una biiezione di $\mathcal{S}'(\mathbb{R}^n)$ con inversa $J_{-s}$. Gli operatori $J_{-s}$ con $s > 0$ sono i potenziali di Bessel. Per definizione $J_s$ manda $H^s(\mathbb{R}^n)$ su $L^2(\mathbb{R}^n)$ e conserva la norma. Quindi $H^s(\mathbb{R}^n)$ è uno spazio di Hilbert.

::: figure fig:tdis-sobolev {fig=n8-tdis-sobolev width=0.85}
I pesi $(1 + \xi^2)^s$ su $[-2, 2]$ per $s = -1, 0, 1, 2$. In $\xi = 1$ valgono $\frac12, 1, 2, 4$.
:::

::: proposition prop:tdis-sobolev-integer (Ordine intero) {lean="none: Mathlib has Sobolev spaces by the Bessel potential and the derivatives of Sobolev functions, but not the characterization of integer order by derivatives in L2"}
Sia $m \ge 0$ un intero e $T \in \mathcal{S}'(\mathbb{R}^n)$. Allora $T \in H^m(\mathbb{R}^n)$ se e solo se $\partial^\beta T \in L^2(\mathbb{R}^n)$ per ogni $|\beta| \le m$.
:::

::: proof
Per il @thm:tdis-l2-restriction e la @prop:tdis-rules, $\partial^\beta T \in L^2$ esattamente quando $(2\pi \xi)^\beta \hat T \in L^2$. Il polinomio $\sum_{|\beta| \le m} (2\pi \xi)^{2\beta}$ contiene i termini $1$ e $(2\pi \xi_j)^{2m}$, quindi è compreso tra $c (1 + |\xi|^2)^m$ e $C (1 + |\xi|^2)^m$ con costanti $c, C > 0$.
:::

::: proposition prop:tdis-delta-sobolev (La delta) {lean="none: Mathlib has no computation of the Sobolev order of the delta"}
Sia $a \in \mathbb{R}^n$. Allora $\delta_a \in H^s(\mathbb{R}^n)$ se e solo se $s < -\frac n2$.
:::

::: proof
$|\hat \delta_a| = |e^{-2\pi i a \cdot \xi}| = 1$. In coordinate polari (@thm:cvar-polar) $\int (1 + |\xi|^2)^s \, d\xi$ è una costante moltiplicata per $\int_0^\infty (1 + r^2)^s r^{n-1} \, dr$. Per $r \ge 1$ la funzione integranda è compresa tra due multipli di $r^{2s + n - 1}$. Quindi l'integrale è finito esattamente quando $2s + n < 0$.
:::

Il rettangolo $\mathbf{1}_{[-1/2, 1/2]}$ su $\mathbb{R}$ ha $|\hat f(\xi)|^2 = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$, quindi appartiene a $H^s(\mathbb{R})$ esattamente per $s < \frac12$. Questa è la soglia dell'onda quadra nella Sezione 3.4. La sua derivata $\delta_{-1/2} - \delta_{1/2}$ appartiene a $H^{s-1}$, un ordine inferiore.

::: theorem thm:tdis-sobolev-embedding (Immersione di Sobolev) {lean="none: Mathlib proves that the transform of a Sobolev function of order s greater than n/2 is in L1, but not that the function is of class Ck with these bounds"}
Sia $s > \frac n2 + k$ con $k \ge 0$ intero, e sia $T \in H^s(\mathbb{R}^n)$. Allora $T$ è una funzione $f$ di classe $C^k$. Per $|\beta| \le k$, $\partial^\beta f(x) \to 0$ per $|x| \to \infty$, e
$$ \sup_x |\partial^\beta f(x)| \le C \lVert f \rVert_{H^s} , \qquad C^2 = (2\pi)^{2|\beta|} \int_{\mathbb{R}^n} (1 + |\xi|^2)^{|\beta| - s} \, d\xi < \infty . $$ {#eq:tdis-embedding}
:::

::: proof
Sia $|\beta| \le k$. Per la disuguaglianza di Cauchy-Schwarz,
$$ \int |(2\pi \xi)^\beta \hat T(\xi)| \, d\xi \le (2\pi)^{|\beta|} \int (1 + |\xi|^2)^{\frac{|\beta| - s}{2}} \, (1 + |\xi|^2)^{\frac s2} |\hat T(\xi)| \, d\xi \le C \lVert T \rVert_{H^s} . $$
Poiché $2(|\beta| - s) + n < 0$, $C$ è finita, come nella dimostrazione precedente. Per $\beta = 0$ questo dà $\hat T \in L^1(\mathbb{R}^n)$. Per il @thm:tdis-isomorphism, $T$ è la trasformata inversa di $\hat T$, cioè la funzione
$$ f(x) = \int \hat T(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi . $$
È continua e tende a $0$ all'infinito, per il lemma di Riemann-Lebesgue (@thm:ftr-riemann-lebesgue). Poiché $(2\pi \xi)^\beta \hat T$ è integrabile per $|\beta| \le k$, puoi derivare sotto il segno di integrale (@thm:mct-parameter-derivative). Quindi $\partial^\beta f$ è la trasformata inversa di $(2\pi i \xi)^\beta \hat T$, e questo dà la maggiorazione e il limite $0$.
:::

La dimostrazione è quella del @thm:ltwo-sobolev-embedding, con un integrale al posto della serie. La condizione $s > \frac n2$ non si può eliminare: l'@exr:tdis-sobolev-embedding tratta il caso limite.

## Calcolo della norma

::: algorithm alg:tdis-sobolev (Norma di Sobolev di una funzione campionata)
1. in ingresso $f$ su $\mathbb{R}$, trascurabile fuori da $[-A, A]$, un ordine $s$ e un numero pari $N$
2. poni $h = \frac{2A}{N}$ e $x_j = -A + jh$ per $j = 0, \dots, N - 1$; poni $\sigma = 0$
3. per $k = -\frac N2, \dots, \frac N2 - 1$, poni $\xi_k = \frac{k}{2A}$, calcola $F_k = h \sum_j f(x_j) \, e^{-2\pi i x_j \xi_k}$, e aggiungi a $\sigma$ il valore $\frac{1}{2A} (1 + \xi_k^2)^s |F_k|^2$
4. restituisci $\sqrt\sigma$
:::

```go file=examples/N8/tempered/tempered.go region=sobolev
for k := -n / 2; k < n/2; k++ {
    xi := float64(k) / (2 * a)
    var c complex128
    for j, v := range y {
        x := -a + float64(j)*h
        c += complex(h*v, 0) * cmplx.Exp(complex(0, -2*math.Pi*x*xi))
    }
    r := cmplx.Abs(c)
    total += math.Pow(1+xi*xi, s) * r * r / (2 * a)
}
return math.Sqrt(total)
```

Per $f(x) = e^{-\pi x^2}$ il valore esatto è $\lVert f \rVert_{H^1}^2 = \int (1 + \xi^2) e^{-2\pi \xi^2} \, d\xi = \frac{1}{\sqrt2} \big( 1 + \frac{1}{4\pi} \big)$. Con $A = 8$ e $N = 256$ l'algoritmo restituisce la radice $0.873714$. Per $n = s = 1$ e $\beta = 0$ la costante nell'@eq:tdis-embedding è $C = \sqrt\pi$, quindi l'immersione dà $\sup |f| \le 1.5486$. Il valore esatto è $1$.

Per il rettangolo con $A = 4$, campionato con il valore $\frac12$ in $\pm\frac12$, l'output per $s = 1$ cresce da $1.38$ a $2.16$ quando $N$ passa da $256$ a $1024$. Per $s = \frac14$ cambia solo da $1.03$ a $1.05$. È quello che ci aspettiamo, perché il rettangolo appartiene a $H^{1/4}$ ma non a $H^1$.

::: check chk:tdis-sobolev
1. Per quali $s$ la funzione $e^{-|x|}$ appartiene a $H^s(\mathbb{R})$?
2. La costante $1$ appartiene a qualche $H^s(\mathbb{R})$?
3. Sia $T \in H^s(\mathbb{R}^n)$. In quale spazio sta $\Delta T$?
:::
