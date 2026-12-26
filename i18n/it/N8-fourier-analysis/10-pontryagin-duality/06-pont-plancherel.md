---
title: Plancherel e inversione
source: content/N8-fourier-analysis/10-pontryagin-duality/06-pont-plancherel.md
source_hash: "47e0450f"
translator: agent
reviewed_by: ""
---

Per la @prop:pont-gelfand il gruppo $\hat G$ ha una misura di Haar, a meno di un fattore. La formula di inversione determina il fattore.

::: theorem thm:pont-inversion (Inversione su $G$) {lean="none: Mathlib has no Fourier inversion on a locally compact abelian group"}
Sia $G$ un gruppo LCA con misura di Haar $dx$. Esiste una sola misura di Haar $d\chi$ su $\hat G$ tale che ogni $f \in L^1(G)$ con $\hat f \in L^1(\hat G)$ soddisfa
$$ f(x) = \int_{\hat G} \hat f(\chi) \, \chi(x) \, d\chi $$ {#eq:pont-inversion}
per quasi ogni $x \in G$, e per ogni $x$ se $f$ è continua.
:::

La misura $d\chi$ è la misura duale di $dx$. Se sostituisci $dx$ con $c \, dx$, allora $\hat f$ viene moltiplicata per $c$, quindi al posto di $d\chi$ c'è $c^{-1} d\chi$.

::: theorem thm:pont-plancherel (Teorema di Plancherel su $G$) {lean="none: Mathlib has no Plancherel theorem on a locally compact abelian group"}
Sia $G$ un gruppo LCA, e dai a $\hat G$ la misura duale. Se $f \in L^1(G) \cap L^2(G)$, allora $\hat f \in L^2(\hat G)$ e
$$ \int_G |f(x)|^2 \, dx = \int_{\hat G} |\hat f(\chi)|^2 \, d\chi . $$ {#eq:pont-plancherel}
L'applicazione $f \mapsto \hat f$ si estende in un unico modo a un operatore unitario da $L^2(G)$ su $L^2(\hat G)$.
:::

Dimostriamo entrambi i teoremi per i quattro gruppi della Sezione 10.1. Per un $G$ qualsiasi li enunciamo soltanto, con la fonte [@weil1940].

::: proof (I quattro gruppi)
Dimostriamo prima l'esistenza e il teorema di Plancherel.

- $G = \mathbb{R}^n$ con $dx$. La misura duale è $d\xi$, per il @thm:ftr-inversion e il @thm:plch-plancherel.
- $G = \mathbb{T}$ con $\frac{d\theta}{2\pi}$. La misura duale è la misura di conteggio su $\mathbb{Z}$. Se $\sum |\hat f(n)| < \infty$, allora $f(\theta) = \sum_n \hat f(n) e^{in\theta}$ per il @thm:fser-absolute-convergence. Il teorema di Plancherel è l'identità di Parseval con il teorema di Riesz-Fischer (@thm:ltwo-riesz-fischer).
- $G = \mathbb{Z}$ con la misura di conteggio. La misura duale è $\frac{d\theta}{2\pi}$. Per $f \in \ell^1(\mathbb{Z})$ la serie $\hat f(\theta) = \sum_n f(n) e^{-in\theta}$ converge uniformemente, e integrando termine per termine ottieni $f(m) = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat f(\theta) e^{im\theta} \, d\theta$. La funzione $\hat f(-\theta)$ ha coefficienti $f(n)$, quindi $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ per l'identità di Parseval. L'operatore $f \mapsto \hat f$ su $\ell^2(\mathbb{Z})$ è l'inverso dell'operatore unitario del @thm:ltwo-riesz-fischer, seguito da $\theta \mapsto -\theta$. Quindi è unitario e suriettivo.
- $G = \mathbb{Z}/N\mathbb{Z}$ con la misura di conteggio. La misura duale ha massa $\frac1N$ in ogni punto. Infatti $\sum_{k=0}^{N-1} e^{2\pi i (j - l) k/N}$ vale $N$ per $j = l$ e $0$ altrimenti, quindi $\frac1N \sum_k \hat f(k) e^{2\pi i jk/N} = f(j)$. La stessa relazione dà $\frac1N \sum_k |\hat f(k)|^2 = \sum_j |f(j)|^2$.

La misura duale è unica. Ogni altra misura di Haar su $\hat G$ è $c \, d\chi$, e l'@eq:pont-inversion per questa misura e per una $f \ne 0$ con $\hat f$ integrabile dà $c = 1$. L'estensione è unica poiché $L^1(G) \cap L^2(G)$ è denso in $L^2(G)$.
:::

In generale si parte dal teorema di Bochner su $G$. Per $f \in C_c(G)$ il teorema dà una misura finita $\nu_f$ su $\hat G$ per la funzione definita positiva $f * f^*$, la cui trasformata è $|\hat f|^2$. Si dimostra che $d\nu_f = |\hat f|^2 \, d\chi$ con un'unica misura di Haar $d\chi$ per ogni $f$. Allora l'@eq:pont-measure in $x = 0$ è l'@eq:pont-plancherel.

## I fattori nei quattro casi

La @fig:pont-scalings mostra le coppie di misure. Per $\mathbb{R}$ con i caratteri scritti come $e^{ix\xi}$ la misura duale è $\frac{d\xi}{2\pi}$, poiché $\xi$ è allora $2\pi$ volte la nostra coordinata. Se $\mathbb{Z}/N\mathbb{Z}$ ha massa totale $1$, allora $\hat f$ è la media (@eq:fagr-transform) e la misura duale è la misura di conteggio. Così l'@eq:fagr-inversion, cioè la formula di inversione, non ha nessun fattore.

::: figure fig:pont-scalings {fig=n8-pont-scalings width=0.95}
Misure di Haar e loro duali. Ogni barra dà la massa di un punto di un gruppo discreto, oppure la densità rispetto a $dx$, $d\theta$ o $d\xi$. A sinistra: le misure dei gruppi, l'ultima con massa totale $1$. A destra: le misure duali nello stesso ordine.
:::

Il fattore può stare anche tra queste due scelte. Dai a ogni punto di $\mathbb{Z}/N\mathbb{Z}$ la massa $h = N^{-1/2}$. La misura duale ha massa $\frac{1}{Nh} = h$, quindi entrambi i gruppi hanno la stessa misura. Se metti il punto $j$ in $x_j = jh$ e il carattere $\chi_k$ in $\xi_k = kh$, con $-\frac N2 \le j, k < \frac N2$, vale $e^{2\pi i jk/N} = e^{2\pi i x_j \xi_k}$. Quindi
$$ \hat f(k) = h \sum_j f(x_j) \, e^{-2\pi i x_j \xi_k} $$ {#eq:pont-scaled}
è una somma di Riemann di passo $h$ per la trasformata su $\mathbb{R}$, su un intervallo di lunghezza $\sqrt N$.

::: algorithm alg:pont-scaling (La trasformata su $\mathbb{Z}/N\mathbb{Z}$ portata a $\mathbb{R}$)
1. in ingresso una funzione $f$ su $\mathbb{R}$ e un $N$ pari. Sia $h = N^{-1/2}$.
2. Per $-\frac N2 \le j < \frac N2$ memorizza il campione $f(jh)$ all'indice $j \bmod N$.
3. Per $-\frac N2 \le k < \frac N2$ calcola $h$ volte la trasformata dei campioni in $k$.
4. Restituisci le approssimazioni di $\hat f(kh)$.
:::

```go file=examples/N8/lca/lca.go region=scaling
h := 1 / math.Sqrt(float64(n))
y := make([]complex128, n)
for j := -n / 2; j < n/2; j++ {
    y[(j+n)%n] = f(float64(j) * h)
}
for k := -n / 2; k < n/2; k++ {
    out[k+n/2] = complex(h, 0) * at(y, (k+n)%n)
}
```

Per la gaussiana $e^{-\pi x^2}$ e $N = 16$ l'errore massimo nei punti $\xi_k$ è $2.7 \cdot 10^{-6}$, e per $N = 64$ è inferiore a $10^{-14}$.

::: check chk:pont-plancherel
1. La misura di Haar di $\mathbb{T}$ viene sostituita con $d\theta$, con massa totale $2\pi$. Qual è la misura duale su $\mathbb{Z}$?
2. Scrivi l'@eq:pont-plancherel per $G = \mathbb{Z}$ e $f(n) = 2^{-|n|}$, e trova il valore di entrambi i membri.
3. Quale massa $h$ dei punti di $\mathbb{Z}/100\mathbb{Z}$ rende la misura duale uguale alla misura stessa?
:::
