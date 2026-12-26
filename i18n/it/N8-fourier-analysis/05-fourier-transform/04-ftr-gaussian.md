---
title: La gaussiana
source: content/N8-fourier-analysis/05-fourier-transform/04-ftr-gaussian.md
source_hash: "713ce88b"
translator: agent
reviewed_by: ""
---

La gaussiana $e^{-\pi x^2}$ ha integrale $1$: sostituisci $x = t / \sqrt{\pi}$ nel @thm:gaussian-integral. In $\mathbb{R}^n$, $\int e^{-\pi |x|^2} \, dx = 1$ per la @prop:cvar-gaussian, e per una matrice simmetrica definita positiva $A$, $\int e^{-x \cdot Ax} \, dx = \pi^{n/2} / \sqrt{\det A}$ per la @prop:gaussian-integral-rn. Il teorema seguente dice di più: la gaussiana è la propria trasformata. Ne diamo tre dimostrazioni, perché ogni metodo torna più avanti.

::: theorem thm:ftr-gaussian (La gaussiana è la propria trasformata)
1. La funzione $e^{-\pi x^2}$ su $\mathbb{R}$ ha trasformata $e^{-\pi \xi^2}$.
2. Sia $\delta > 0$. La funzione $e^{-\pi \delta |x|^2}$ su $\mathbb{R}^n$ ha trasformata $\delta^{-n/2} e^{-\pi |\xi|^2 / \delta}$. In particolare $e^{-\pi |x|^2}$ è la propria trasformata.
:::

::: proof
Parte 1, spostando la retta di integrazione. Fissa $\xi \in \mathbb{R}$. Completando il quadrato, $-\pi x^2 - 2\pi i x \xi = -\pi (x + i\xi)^2 - \pi \xi^2$, quindi
$$ \hat f(\xi) = e^{-\pi \xi^2} \int_{-\infty}^{\infty} e^{-\pi (x + i\xi)^2} \, dx . $$
La funzione $e^{-\pi z^2}$ è intera, quindi il suo integrale lungo il rettangolo con vertici $-R$, $R$, $R + i\xi$ e $-R + i\xi$ è $0$ per il teorema di Cauchy (@fig:ftr-gaussian). Su un lato verticale $z = \pm R + it$ con $t$ compreso tra $0$ e $\xi$, vale $|e^{-\pi z^2}| = e^{-\pi (R^2 - t^2)} \le e^{-\pi (R^2 - \xi^2)}$. Il lato ha lunghezza $|\xi|$, quindi il suo integrale tende a $0$ per $R \to \infty$. Quindi l'integrale lungo la retta $\operatorname{Im} z = \xi$ è uguale all'integrale lungo l'asse reale, che vale $1$.

Parte 2. La funzione $e^{-\pi |x|^2}$ è il prodotto delle $e^{-\pi x_j^2}$, e $e^{-2\pi i x \cdot \xi}$ è il prodotto delle $e^{-2\pi i x_j \xi_j}$. Per il @thm:fub-fubini e la parte 1, la trasformata è il prodotto delle $e^{-\pi \xi_j^2}$, cioè $e^{-\pi |\xi|^2}$. La parte 3 della @prop:ftr-rules con $A = \sqrt{\delta} \, I$ dà la trasformata di $e^{-\pi \delta |x|^2} = e^{-\pi |\sqrt{\delta} x|^2}$.
:::

::: lean thm:ftr-gaussian
:::

::: figure fig:ftr-gaussian {fig=n8-ftr-gaussian width=0.6}
Il rettangolo della prima dimostrazione, per $\xi > 0$. L'integrale di $e^{-\pi z^2}$ lungo la retta $\operatorname{Im} z = \xi$ da $-R + i\xi$ a $R + i\xi$ è uguale all'integrale lungo $[-R, R]$, a meno dei due lati verticali, i cui integrali tendono a $0$.
:::

La prima dimostrazione è quella della @prop:res-gaussian-fourier, scritta con le convenzioni di questo volume. Infatti la sostituzione $x = \sqrt{\pi} \, t$ in $\int e^{-x^2} e^{-i\eta x} \, dx = \sqrt{\pi} \, e^{-\eta^2/4}$ con $\eta = 2\sqrt{\pi} \, \xi$ dà la parte 1.

La seconda dimostrazione usa le serie di potenze e i momenti $M_{2m} = \int x^{2m} e^{-\pi x^2} \, dx$. L'integrazione per parti, con $x e^{-\pi x^2} = -\frac{1}{2\pi} (e^{-\pi x^2})'$, dà $M_{2m} = \frac{2m - 1}{2\pi} M_{2m - 2}$, quindi
$$ M_{2m} = \frac{(2m)!}{m! \, (4\pi)^m} , \qquad M_0 = 1 . $$
Sviluppa $e^{-2\pi i x \xi}$ in serie di potenze. La somma dei moduli dei termini moltiplicati per $e^{-\pi x^2}$ è $e^{2\pi |x \xi| - \pi x^2}$, che è integrabile, quindi puoi integrare termine a termine (@thm:mct-dominated). I momenti dispari sono $0$, e
$$ \hat f(\xi) = \sum_{m \ge 0} \frac{(-1)^m (2\pi \xi)^{2m}}{(2m)!} M_{2m} = \sum_{m \ge 0} \frac{(-1)^m (4\pi^2 \xi^2)^m}{m! \, (4\pi)^m} = \sum_{m \ge 0} \frac{(-\pi \xi^2)^m}{m!} = e^{-\pi \xi^2} . $$

La terza dimostrazione resta sull'asse reale. La gaussiana soddisfa $f' = -2\pi x f$, e la @prop:ftr-derivative trasforma questa equazione nella stessa equazione per $\hat f$, con $\hat f(0) = 1$ (@exr:ftr-gaussian-ode). L'unicità per l'equazione lineare dà $\hat f = f$.

Una matrice simmetrica definita positiva $A$ ha una radice quadrata simmetrica definita positiva $B$, e $x \cdot Ax = |Bx|^2$. La parte 3 della @prop:ftr-rules dà quindi la trasformata di $e^{-\pi x \cdot Ax}$:
$$ \int_{\mathbb{R}^n} e^{-\pi x \cdot Ax} \, e^{-2\pi i x \cdot \xi} \, dx = \frac{1}{\sqrt{\det A}} \, e^{-\pi \xi \cdot A^{-1} \xi} . $$ {#eq:ftr-gaussian-matrix}
Per $\xi = 0$ questa è la @prop:gaussian-integral-rn dopo la sostituzione $x \mapsto x / \sqrt{\pi}$.

Un computer non sa integrare fino all'infinito. Taglia la retta a un intervallo $[-A, A]$ e sostituisce l'integrale con una somma.

::: algorithm alg:ftr-quadrature (Trasformata con la formula dei trapezi)
1. in ingresso $f$, una frequenza $\xi$, una semiampiezza $A$ e un numero di passi $M$
2. poni $h = 2A / M$ e $x_j = -A + jh$ per $j = 0, \dots, M$
3. restituisci $h \sum_{j=0}^{M} w_j f(x_j) e^{-2\pi i x_j \xi}$, con $w_0 = w_M = \frac12$ e le altre $w_j = 1$
:::

```go file=examples/N8/ftrans/ftrans.go region=quadrature
h := 2 * A / float64(M)
var s complex128
for j := 0; j <= M; j++ {
    x := -A + float64(j)*h
    w := h
    if j == 0 || j == M {
        w = h / 2
    }
    s += complex(w*f(x), 0) * cmplx.Exp(complex(0, -2*math.Pi*x*xi))
}
return s
```

Per $e^{-\pi x^2}$ con $A = 40$ e $h = 0.001$ restituisce $0.0432139$ per $\xi = 1$, che è $e^{-\pi}$ con dodici decimali esatti. Il taglio non costa nulla, poiché $e^{-\pi \cdot 1600}$ è molto più piccolo della precisione di calcolo. La formula dei trapezi qui è molto più accurata del suo solito errore $O(h^2)$, perché la funzione integranda è liscia e piccola agli estremi. Il Capitolo 7 spiega questo fatto con la formula di somma di Poisson. Per $e^{-|x|}$ il punto angoloso in $0$ riporta l'errore a $O(h^2)$ (@exr:ftr-trapezoid).

::: check chk:ftr-gaussian
1. Trova la trasformata di $e^{-\pi (x - 1)^2 / 4}$ su $\mathbb{R}$ dalla parte 2 del @thm:ftr-gaussian e dalla parte 1 della @prop:ftr-rules.
2. Calcola $M_2$ e $M_4$, e controllali con la formula per $M_{2m}$.
3. Trova la trasformata di $e^{-\pi (x_1^2 + 4 x_2^2)}$ su $\mathbb{R}^2$ con l'@eq:ftr-gaussian-matrix.
:::
