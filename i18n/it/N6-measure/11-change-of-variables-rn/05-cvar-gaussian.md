---
title: Gli integrali gaussiani e la sfera
source: content/N6-measure/11-change-of-variables-rn/05-cvar-gaussian.md
source_hash: "93704a17"
translator: agent
reviewed_by: ""
---

N2 ha trovato $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ con le coordinate polari (@prop:gaussian-integral-polar), l'integrale gaussiano in $\mathbb{R}^n$ (@prop:gaussian-integral-rn) e il volume $\omega_n$ della palla unitaria con una ricorsione (@thm:volume-ball). Lì l'area della sfera viene da gusci sottili (@rem:cov-sphere-area). Qui gli integrali sono integrali di Lebesgue, l'area è la misura $\sigma$ della @def:cvar-surface-measure, e l'integrale gaussiano dà direttamente $\sigma(S^{n-1})$.

::: proposition prop:cvar-gaussian (L'integrale gaussiano)
Per ogni $n \ge 1$, $\int_{\mathbb{R}^n} e^{-|x|^2} \, dm(x) = \pi^{n/2}$.
:::

::: proof
Nel Capitolo 7 si è trovato $\int_{\mathbb{R}} e^{-t^2} \, dm(t) = \sqrt{\pi}$ con il teorema di Tonelli (@ex:fub-gaussian). Poiché $e^{-|x|^2} = e^{-x_1^2} \cdots e^{-x_n^2}$, il teorema di Tonelli dà il prodotto di $n$ integrali di questo tipo, che è $\pi^{n/2}$.
:::

::: proposition prop:cvar-sphere-area (L'area della sfera)
Per ogni $n \ge 1$,
$$ \sigma(S^{n-1}) = n \omega_n = \frac{2 \pi^{n/2}}{\Gamma(n/2)} , \qquad \omega_n = \frac{\pi^{n/2}}{\Gamma(n/2 + 1)} . $$ {#eq:cvar-sphere-area}
:::

::: proof
La prima uguaglianza è nella @sec:cvar-polar. La funzione $e^{-|x|^2}$ è radiale, quindi l'@eq:cvar-radial e la @prop:cvar-gaussian danno $\pi^{n/2} = n \omega_n \int_0^\infty e^{-r^2} r^{n-1} \, dr$. Su ogni $[c, b]$ con $0 < c < b$, poni $t = r^2$. Per il @thm:lint-improper e il teorema della convergenza monotona, l'integrale è $\frac12 \int_0^\infty t^{n/2 - 1} e^{-t} \, dt = \frac12 \Gamma(\frac{n}{2})$, con la funzione gamma (@def:gamma-function). Quindi $n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$. Infine, $\Gamma(\frac n2 + 1) = \frac n2 \Gamma(\frac n2)$ per l'@exr:tech-gamma-recursion.
:::

Quindi $\sigma(S^1) = 2\pi$, $\sigma(S^2) = 4\pi$ e $\sigma(S^3) = 2\pi^2$. Per l'@eq:cov-ball-recursion, $(n + 2) \omega_{n+2} / (n \omega_n) = 2\pi / n$. Quindi l'area cresce da $n$ a $n + 2$ esattamente quando $n \le 6$. L'area massima si ha per $n = 7$, poiché $7 \omega_7 = \frac{16\pi^3}{15} \approx 33.07$ e $8 \omega_8 = \frac{\pi^4}{3} \approx 32.47$. Il volume è massimo per $n = 5$, come ha trovato N2. La @fig:cvar-ball-volume li mostra entrambi.

::: figure fig:cvar-ball-volume {fig=n6-cvar-ball-volume width=0.9}
Il volume $\omega_n$ della palla unitaria (la fila in basso) e l'area $\sigma(S^{n-1}) = n \omega_n$ della sfera unitaria (la fila in alto) per $n = 1, \dots, 20$. Il volume è massimo per $n = 5$, circa $5.26$, e l'area per $n = 7$, circa $33.07$. Entrambi tendono a $0$.
:::

L'@alg:cvar-ball-volume calcola $\omega_n$ con la ricorsione dell'@eq:cov-ball-recursion e fa una verifica con punti scelti a caso. Il suo errore decresce come $1 / \sqrt{N}$ per $N$ punti.

::: algorithm alg:cvar-ball-volume (Volume della palla unitaria e area della sfera)
1. dato $n \ge 0$
2. comincia con $\omega_0 = 1$ e $\omega_1 = 2$, e applica $\omega_k = 2\pi \omega_{k-2} / k$ per $k = 2, \dots, n$
3. restituisci $\omega_n$ e l'area $n \omega_n$
4. per la verifica, prendi $N$ punti a caso, uniformi, in $[-1, 1]^n$, conta i $c$ punti con $|x| < 1$, e confronta $2^n c / N$ con $\omega_n$
:::

```go file=examples/N6/jacobian/jacobian.go region=ball
w := [2]float64{1, 2} // omega_0 and omega_1
for k := 2; k <= n; k++ {
    w[k%2] = 2 * math.Pi * w[k%2] / float64(k)
}
```

N2 ha trovato che in dimensione elevata quasi tutto il volume di una palla sta vicino alla sua superficie. Un vettore gaussiano mostra un effetto simile. Sia $X$ di densità $(2\pi)^{-n/2} e^{-|x|^2/2}$ su $\mathbb{R}^n$. Per l'@eq:cvar-radial e l'@eq:cvar-sphere-area, per $0 \le a < b$,
$$ \mathbb{P}(a < |X| < b) = \int_a^b q_n(r) \, dr , \qquad q_n(r) = \frac{r^{n-1} e^{-r^2/2}}{2^{n/2 - 1} \, \Gamma(n/2)} . $$
La densità $q_n$ è massima in $r = \sqrt{n - 1}$, e la media di $|X|^2$ è $n$. Quindi $|X|$ è quasi sempre vicino a $\sqrt n$, benché la densità di $X$ sia massima in $0$. Per $n = 10$, $50$ e $100$ la probabilità di $\big| |X| - \sqrt n \big| < 1$ è circa $0.84$, e quella di $\big| |X| - \sqrt n \big| < 2$ è maggiore di $0.995$. La @fig:cvar-shell mostra $q_n$.

::: figure fig:cvar-shell {fig=n6-cvar-shell width=0.9}
La densità $q_n$ della lunghezza $|X|$ di un vettore gaussiano standard $X$ in $\mathbb{R}^n$, per $n = 2$, $10$, $50$ e $100$. I picchi sono in $r = \sqrt{n - 1}$, cioè in $1$, $3$, $7$ e circa $9.95$, e hanno quasi la stessa altezza. Le curve si spostano a destra, ma non si allargano.
:::

::: check chk:cvar-gaussian
1. Trova $\sigma(S^3)$ dall'@eq:cvar-sphere-area.
2. Trova $\int_{\mathbb{R}^3} e^{-|x|^2} \, dm(x)$.
3. In quale punto $q_3$ è massima?
:::
