---
title: Il nucleo di Dirichlet
source: content/N8-fourier-analysis/02-convergence-summability/02-fejr-dirichlet.md
source_hash: "10f25d0e"
translator: agent
reviewed_by: ""
---

::: definition def:fejr-dirichlet-kernel (Nucleo di Dirichlet)
Per $N \ge 0$ il **nucleo di Dirichlet** è il polinomio trigonometrico
$$ D_N(t) = \sum_{n=-N}^{N} e^{int} = 1 + 2 \sum_{k=1}^{N} \cos kt . $$
:::

::: lean def:fejr-dirichlet-kernel
:::

È il nucleo dell'@eq:baire-dirichlet-kernel in N3, e il Capitolo 1 ha scritto $S_N f = D_N * f$.

::: proposition prop:fejr-dirichlet-formula (Le somme parziali come convoluzione) {lean="none: Mathlib has no Dirichlet kernel and no partial sums as a convolution"}
Sia $f$ integrabile sulla circonferenza e $N \ge 0$.

1. $S_N f = D_N * f$, cioè $S_N f(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - t) D_N(t) \, dt$ per ogni $\theta$.
2. $D_N(t) = \dfrac{\sin \big( (N + \frac12) t \big)}{\sin \frac{t}{2}}$ per $t \notin 2\pi\mathbb{Z}$, e $D_N(2\pi k) = 2N + 1$.
3. $D_N$ è reale e pari, e $\frac{1}{2\pi} \int_{-\pi}^{\pi} D_N(t) \, dt = 1$.
:::

::: proof
Le parti 1 e 2 sono la formula $S_N f = D_N * f$ del Capitolo 1 e l'@eq:baire-dirichlet-kernel.

Parte 3. I termini per $\pm n$ si sommano a $2 \cos nt$, la cui media è $0$.
:::

La @fig:fejr-dirichlet mostra $D_5$ e $D_{10}$, e l'@alg:fejr-kernels calcola i nuclei.

::: figure fig:fejr-dirichlet {fig=n8-fejr-dirichlet width=0.95}
I nuclei di Dirichlet $D_5$ e $D_{10}$ su $[-\pi, \pi]$, con i picchi $11$ e $21$ in $0$ e l'inviluppo $\pm 1/\sin \frac{t}{2}$ (linea tratteggiata). Entrambi hanno media $1$ e assumono valori negativi.
:::

::: algorithm alg:fejr-kernels (Tre nuclei dalle loro forme chiuse)
1. in ingresso $N$ o $r$ e un punto $t$
2. se $|\sin \frac{t}{2}| < 10^{-12}$, restituisci $D_N(0) = 2N + 1$ e $F_N(0) = N + 1$
3. altrimenti restituisci $D_N(t) = \sin \big( (N + \frac12) t \big) / \sin \frac{t}{2}$ e $F_N(t) = \sin^2 \big( \frac{(N+1) t}{2} \big) / \big( (N + 1) \sin^2 \frac{t}{2} \big)$
4. per $0 \le r < 1$ restituisci $P_r(t) = (1 - r^2) / (1 - 2r \cos t + r^2)$
:::

```go file=examples/N8/kernels/kernels.go region=kernels
func Dirichlet(n int, t float64) float64 {
    s := math.Sin(t / 2)
    if math.Abs(s) < 1e-12 {
        return float64(2*n + 1)
    }
    return math.Sin((float64(n)+0.5)*t) / s
}

func Fejer(n int, t float64) float64 {
    s := math.Sin(t / 2)
    if math.Abs(s) < 1e-12 {
        return float64(n + 1)
    }
    u := math.Sin(float64(n+1) * t / 2)
    return u * u / (float64(n+1) * s * s)
}

func Poisson(r, t float64) float64 {
    return (1 - r*r) / (1 - 2*r*math.Cos(t) + r*r)
}
```

I test verificano $D_N(0) = 2N + 1$ e $F_N(0) = N + 1$, le forme chiuse rispetto alle somme di coseni, e le medie $1$.

## Le costanti di Lebesgue

La costante di Lebesgue di ordine $N$ è la media di $|D_N|$,
$$ L_N = \lVert D_N \rVert_1 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_N(t)| \, dt . $$
Per la parte 1, $|S_N f(\theta)| \le L_N \lVert f \rVert_\infty$, e N3 ha mostrato che $f \mapsto S_N f(0)$ ha norma $L_N$ su $C(\mathbb{T})$ reale, e quindi su $C(\mathbb{T})$ (@prop:baire-lebesgue-constants).

::: example ex:fejr-lebesgue-bounds (La grandezza di $L_N$)
Per $N \ge 1$,
$$ \frac{4}{\pi^2} \log(N + 1) \le L_N \le 1 + \log \big( \pi (N + \tfrac12) \big) . $$ {#eq:fejr-lebesgue-bounds}
La disuguaglianza a sinistra è l'@eq:baire-lebesgue-constants. Per quella a destra, $D_N$ è pari e $\sin \frac{t}{2} \ge \frac{t}{\pi}$ su $[0, \pi]$, per concavità. Quindi
$$ L_N = \frac{1}{\pi} \int_0^\pi \frac{|\sin (N + \frac12) t|}{\sin \frac{t}{2}} \, dt \le \int_0^\pi \frac{|\sin (N + \frac12) t|}{t} \, dt . $$
Sia $a = 1/(N + \frac12)$. Su $[0, a]$ la funzione integranda è al più $N + \frac12$, quindi questo pezzo è al più $1$. Su $[a, \pi]$ è al più $\frac1t$, con integrale $\log(\pi / a)$.
:::

L'@alg:omap-lebesgue di N7, ripetuto nel pacchetto, dà $L_{10} = 2.2234$ e $L_{100} = 3.1388$. La differenza $L_N - \frac{4}{\pi^2} \log N$ è vicina a $1.27$ per $N = 100$ e $N = 1000$, quindi $\frac{4}{\pi^2}$ è la costante giusta (@fig:fejr-lebesgue).

::: figure fig:fejr-lebesgue {fig=n8-fejr-lebesgue width=0.95}
Le costanti di Lebesgue $L_N$ per $N = 1, \dots, 100$ (punti) rispetto a $\frac{4}{\pi^2} \log N$ e $\frac{4}{\pi^2} \log N + 1.27$ (curve).
:::

## Perché il nucleo di Dirichlet non funziona

La Sezione 2.4 mostra che tre proprietà garantiscono la convergenza: media $1$, un limite comune per le medie di $|K_N|$, e una massa che abbandona ogni insieme $\delta \le |t| \le \pi$. Il nucleo di Dirichlet ha solo la prima.

::: check chk:fejr-dirichlet
1. Scrivi $D_1(t) = 1 + 2 \cos t$ e trova i suoi zeri in $[-\pi, \pi]$. Confrontali con gli zeri $\frac{2\pi j}{2N + 1}$ della forma chiusa.
2. Sia $f(\theta) = e^{ik\theta}$. Calcola $D_N * f$ dalla definizione di convoluzione, e verifica che vale $f$ per $|k| \le N$ e $0$ per $|k| > N$.
3. Perché $L_N \ge 1$ per ogni $N$?
:::
