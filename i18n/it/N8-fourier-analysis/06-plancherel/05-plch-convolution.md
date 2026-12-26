---
title: Prodotti, convoluzione e autocorrelazione
source: content/N8-fourier-analysis/06-plancherel/05-plch-convolution.md
source_hash: "47016d1b"
translator: agent
reviewed_by: ""
---

Per funzioni integrabili la trasformata trasforma la convoluzione in un prodotto. Su $L^2$ i ruoli si invertono: il prodotto di due funzioni di $L^2$ è integrabile e la sua trasformata è la convoluzione delle due trasformate.

Le regole della @prop:ftr-rules per traslazione, modulazione e coniugazione valgono su $L^2(\mathbb{R}^n)$. Per $f \in L^2$ e $h, \eta \in \mathbb{R}^n$,
$$ \mathcal{F}\big(f(\cdot - h)\big)(\xi) = e^{-2\pi i h \cdot \xi} \mathcal{F} f(\xi) , \quad \mathcal{F}\big(e^{2\pi i x \cdot \eta} f\big)(\xi) = \mathcal{F} f(\xi - \eta) , \quad \mathcal{F} \overline{f}(\xi) = \overline{\mathcal{F} f(-\xi)} , $$ {#eq:plch-rules}
quasi ovunque. Infatti, per la parte 2 del @thm:plch-plancherel valgono su $L^1 \cap L^2$, che contiene l'insieme denso $\mathcal{S}(\mathbb{R}^n)$. Ciascun membro è una funzione continua di $f$ a valori in $L^2$, per la parte 1. Quindi ogni regola si estende a $L^2$.

::: proposition prop:plch-product (Trasformata di un prodotto) {lean="none: Mathlib has no transform of a product of two L2 functions as a convolution"}
Siano $f, g \in L^2(\mathbb{R}^n)$. Allora $f g \in L^1(\mathbb{R}^n)$, l'integrale
$$ (\mathcal{F} f * \mathcal{F} g)(\xi) = \int \mathcal{F} f(\zeta) \, \mathcal{F} g(\xi - \zeta) \, d\zeta $$
converge assolutamente per ogni $\xi$, e $\widehat{f g}(\xi) = (\mathcal{F} f * \mathcal{F} g)(\xi)$ per ogni $\xi$.
:::

::: proof
Entrambe le affermazioni di integrabilità seguono dalla disuguaglianza di Cauchy-Schwarz. Fissa $\xi$ e poni $u = \overline{f}$ e $v(x) = g(x) e^{-2\pi i x \cdot \xi}$. Allora $\widehat{f g}(\xi) = \int \overline{u} \, v = \langle u, v \rangle$, che è uguale a $\langle \mathcal{F} u, \mathcal{F} v \rangle$ per il @thm:plch-plancherel. Per l'@eq:plch-rules si ha $\mathcal{F} u(\eta) = \overline{\mathcal{F} f(-\eta)}$ e $\mathcal{F} v(\eta) = \mathcal{F} g(\eta + \xi)$. Quindi
$$ \widehat{f g}(\xi) = \int \mathcal{F} f(-\eta) \, \mathcal{F} g(\eta + \xi) \, d\eta , $$
e la sostituzione $\zeta = -\eta$ dà la convoluzione.
:::

## L'autocorrelazione

Per $f \in L^2(\mathbb{R}^n)$, l'autocorrelazione di $f$ è
$$ A_f(x) = \int \overline{f(y)} \, f(y + x) \, dy = \langle f, f(\cdot + x) \rangle . $$ {#eq:plch-autocorrelation}
Misura quanto $f$ somiglia a una sua traslata. Per la disuguaglianza di Cauchy-Schwarz è definita per ogni $x$, con $|A_f(x)| \le A_f(0) = \lVert f \rVert_2^2$. È continua, per la continuità della traslazione in $L^2$ (@prop:lsp-translation).

::: proposition prop:plch-autocorrelation (L'autocorrelazione e $|\hat f|^2$) {lean="none: Mathlib has no autocorrelation of a function"}
Sia $f \in L^2(\mathbb{R}^n)$. Allora $|\mathcal{F} f|^2 \in L^1(\mathbb{R}^n)$ e per ogni $x$
$$ A_f(x) = \int |\mathcal{F} f(\xi)|^2 \, e^{2\pi i x \cdot \xi} \, d\xi . $$ {#eq:plch-autocorrelation-transform}
Inoltre, se $A_f \in L^1(\mathbb{R}^n)$, allora $\hat A_f = |\mathcal{F} f|^2$ quasi ovunque.
:::

::: proof
La prima affermazione è la parte 1 del @thm:plch-plancherel. Per l'@eq:plch-rules con $h = -x$, la trasformata di $f(\cdot + x)$ è $e^{2\pi i x \cdot \xi} \mathcal{F} f$. Quindi il teorema di Plancherel dà $A_f(x) = \langle \mathcal{F} f, e^{2\pi i x \cdot \xi} \mathcal{F} f \rangle$, che è l'@eq:plch-autocorrelation-transform. Sia $\Phi = |\mathcal{F} f|^2$. Allora l'@eq:plch-autocorrelation-transform dice $\hat \Phi(x) = A_f(-x)$. Se $A_f$ è integrabile, la parte 2 dell'inversione di Fourier (@thm:ftr-inversion) dà $\Phi(\xi) = \int A_f(-x) e^{2\pi i x \cdot \xi} \, dx = \hat A_f(\xi)$ quasi ovunque.
:::

Per $x = 0$, l'@eq:plch-autocorrelation-transform è di nuovo $\lVert f \rVert_2^2 = \lVert \mathcal{F} f \rVert_2^2$. La quantità $|\mathcal{F} f(\xi)|^2$ è l'energia di $f$ alla frequenza $\xi$. La proposizione dice che l'autocorrelazione è la trasformata inversa dello spettro di energia.

Sia $f(x) = e^{-x}$ per $x \ge 0$ e $f(x) = 0$ per $x < 0$. Allora $\hat f(\xi) = \frac{1}{1 + 2\pi i \xi}$, quindi $|\hat f(\xi)|^2 = \frac{1}{1 + 4\pi^2 \xi^2}$. Per $x \ge 0$, $A_f(x) = \int_0^\infty e^{-y} e^{-y - x} \, dy = \frac12 e^{-x}$, e $A_f$ è pari poiché $f$ è reale. Quindi $A_f(x) = \frac12 e^{-|x|}$ (@fig:plch-autocorrelation), la cui trasformata è infatti $\frac{1}{1 + 4\pi^2 \xi^2}$ per la Sezione 6.1.

::: figure fig:plch-autocorrelation {fig=n8-plch-autocorrelation width=0.95}
A sinistra: $f(x) = e^{-x}$ per $x \ge 0$. Al centro: la sua autocorrelazione $A_f(x) = \frac12 e^{-|x|}$, con $A_f(0) = \lVert f \rVert_2^2 = \frac12$. A destra: $|\hat f(\xi)|^2 = \frac{1}{1 + 4\pi^2 \xi^2}$, con area totale $\frac12$.
:::

## L'integrale di $(\sin x / x)^4$

La funzione rettangolo $\chi$ è reale e pari, quindi $A_\chi(x) = \int \chi(y) \chi(y + x) \, dy$ è la lunghezza di $[-\frac12, \frac12] \cap [-\frac12 - x, \frac12 - x]$. Questo è il triangolo $\Lambda(x) = \max(1 - |x|, 0)$, che è integrabile. Per la @prop:plch-autocorrelation, $\hat \Lambda(\xi) = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$, come la @sec:ftr-table ha ottenuto con il teorema della convoluzione (@thm:ftr-convolution). Il teorema di Plancherel per $\Lambda$ e la sostituzione $x = \pi \xi$ danno
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin x}{x} \Big)^4 dx = \pi \int_{-\infty}^{\infty} \hat \Lambda(\xi)^2 \, d\xi = \pi \lVert \Lambda \rVert_2^2 = 2\pi \int_0^1 (1 - x)^2 \, dx = \frac{2\pi}{3} . $$ {#eq:plch-sinc-fourth}

L'algoritmo seguente controlla identità di questo tipo con la formula dei trapezi.

::: algorithm alg:plch-check (Le norme di una funzione e della sua trasformata)
1. in ingresso una funzione $f$ trascurabile fuori da $[-A, A]$, una finestra di frequenze $[-B, B]$ e i numeri $M$ e $K$ di passi
2. calcola $N$, cioè la formula dei trapezi con $M$ passi per $\int_{-A}^{A} |f|^2$
3. per $\xi_j = -B + 2Bj/K$, $j = 0, \dots, K$, calcola $T_j$, la formula dei trapezi con $M$ passi per $\int_{-A}^{A} f(x) e^{-2\pi i x \xi_j} \, dx$
4. calcola $\hat N$, la formula dei trapezi per $\int_{-B}^{B} |\hat f|^2$ a partire dai valori $|T_j|^2$
5. restituisci $\sqrt{N}$ e $\sqrt{\hat N}$
:::

Il codice mostra i passi da 3 a 5, dopo che $N$ è stato calcolato nello stesso modo.

```go file=examples/N8/plancherel/plancherel.go region=check
g := 2 * b / float64(k)
for j := 0; j <= k; j++ {
    w := g
    if j == 0 || j == k {
        w = g / 2
    }
    v := cmplx.Abs(Transform(f, -b+float64(j)*g, a, m))
    nhat += w * v * v
}
nf, nhat = math.Sqrt(nf), math.Sqrt(nhat)
```

Per $\Lambda$ con $A = 1$, $M = 4000$, $B = 50$ e $K = 10000$, $\pi \hat N$ vale $2.094395$, contro $\frac{2\pi}{3} = 2.0943951$. Per $e^{-|x|}$ con $A = 30$, $M = 30000$, $B = 10$ e $K = 2000$, $\hat N / 4$ vale $0.25000$, il valore di $\int \frac{d\xi}{(1 + 4\pi^2 \xi^2)^2}$ dalla Sezione 6.1.

::: check chk:plch-convolution
1. Perché $f g$ è integrabile per $f, g \in L^2(\mathbb{R}^n)$?
2. Calcola l'autocorrelazione di $\mathbf{1}_{[0, 2]}$.
3. Per $f \in L^2$, dimostra che $A_f(-x) = \overline{A_f(x)}$.
:::
