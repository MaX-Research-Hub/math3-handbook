---
title: La trasformata di Fourier
source: content/N8-fourier-analysis/08-tempered-distributions/04-tdis-fourier.md
source_hash: "6fc26b9e"
translator: agent
reviewed_by: ""
---

La trasformata è un'altra operazione da spostare sulle funzioni test. Per il @thm:ftr-schwartz-invariant l'applicazione $\varphi \mapsto \hat \varphi$ manda $\mathcal{S}(\mathbb{R}^n)$ in sé ed è continua. Questo vuol dire che per ogni $N$ esistono $C$ e $M$ tali che
$$ q_N(\hat \varphi) \le C \, q_M(\varphi) \qquad \text{per ogni }  \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-hat-bound}

::: definition def:tdis-fourier (Trasformata di Fourier delle distribuzioni temperate)
Sia $T \in \mathcal{S}'(\mathbb{R}^n)$. La **trasformata di Fourier di una distribuzione temperata** $T$ è la distribuzione temperata $\hat T$ definita da
$$ \hat T(\varphi) = T(\hat \varphi) \qquad \text{per ogni }  \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-fourier}
:::

::: lean def:tdis-fourier
:::

Per l'@eq:tdis-hat-bound, $|\hat T(\varphi)| \le C' q_N(\hat \varphi) \le C C' q_M(\varphi)$, quindi $\hat T$ è temperata. La nuova definizione non deve cambiare le trasformate che conosciamo già.

::: proposition prop:tdis-agreement (Accordo con le trasformate su $L^1$ e $L^2$)
1. Sia $f \in L^1(\mathbb{R}^n)$. La trasformata della distribuzione temperata $f$ è la funzione $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$.
2. Sia $f \in L^2(\mathbb{R}^n)$. La trasformata della distribuzione temperata $f$ è la funzione $\mathcal{F} f$ della @def:plch-transform-l2.
:::

::: proof
La parte 1 è la formula di moltiplicazione (@thm:ftr-multiplication): $T_f(\hat \varphi) = \int f \hat \varphi = \int \hat f \varphi$. Per la parte 2, prendi $f_k \in \mathcal{S}(\mathbb{R}^n)$ con $f_k \to f$ in $L^2$ (@prop:ftr-schwartz-dense). Allora $\int f_k \hat \varphi = \int \hat f_k \varphi$ per la parte 1. Per il teorema di Plancherel $\hat f_k \to \mathcal{F} f$ in $L^2$. Per la disuguaglianza di Cauchy-Schwarz entrambi i membri convergono, e $\int f \hat \varphi = \int (\mathcal{F} f) \varphi$.
:::

::: lean prop:tdis-agreement
:::

Per la parte 1 della @prop:tdis-examples la funzione è determinata quasi ovunque dalla distribuzione. Quindi le tre trasformate coincidono ogni volta che almeno due sono definite, e scriviamo $\hat f$ per tutte. Il Capitolo 6 ha rimandato a questo capitolo il caso $f \in L^p(\mathbb{R}^n)$ con $p > 2$. Una $f$ di questo tipo è una distribuzione temperata, quindi $\hat f$ esiste. Può non essere una funzione, come mostra $f = 1$ in $L^\infty$.

## Regole

::: proposition prop:tdis-rules (Regole)
Sia $T \in \mathcal{S}'(\mathbb{R}^n)$, sia $\beta$ un multi-indice, $h, \eta \in \mathbb{R}^n$ e $\varphi \in \mathcal{S}(\mathbb{R}^n)$. Allora

1. $\widehat{\partial^\beta T} = (2\pi i \xi)^\beta \, \hat T$, e $\widehat{x^\beta T} = \big( \frac{i}{2\pi} \big)^{|\beta|} \partial^\beta \hat T$;
2. la trasformata di $T(\cdot - h)$ è $e^{-2\pi i h \cdot \xi} \, \hat T$, e la trasformata di $e^{2\pi i x \cdot \eta} \, T$ è $\hat T(\cdot - \eta)$;
3. $\widehat{T * \varphi} = \hat \varphi \, \hat T$.
:::

::: proof
Parte 1. Per la @prop:ftr-derivative, $\partial_j \hat \varphi$ è la trasformata di $-2\pi i x_j \varphi$. Quindi
$$ \widehat{\partial_j T}(\varphi) = -T(\partial_j \hat \varphi) = T\big( \widehat{2\pi i x_j \varphi} \big) = \hat T(2\pi i \xi_j \, \varphi) = (2\pi i \xi_j \hat T)(\varphi) . $$
Inoltre $2\pi i \xi_j \hat \varphi$ è la trasformata di $\partial_j \varphi$, quindi $\widehat{x_j T}(\varphi) = T(\xi_j \hat \varphi) = \frac{1}{2\pi i} \hat T(\partial_j \varphi) = -\frac{1}{2\pi i} (\partial_j \hat T)(\varphi)$, e $-\frac{1}{2\pi i} = \frac{i}{2\pi}$. Ripeti per ogni fattore di $\beta$. La parte 2 segue nello stesso modo dalle regole della @prop:ftr-rules per $\varphi$.

Parte 3. Sia $\psi \in \mathcal{S}(\mathbb{R}^n)$. Per la @prop:plch-product la trasformata di $\hat \varphi \psi$ è $\hat{\hat \varphi} * \hat \psi$, e $\hat{\hat \varphi} = \tilde \varphi$ per la formula di inversione. Quindi la parte 2 della @prop:tdis-convolution-smooth dà $\widehat{T * \varphi}(\psi) = T(\tilde \varphi * \hat \psi) = T(\widehat{\hat \varphi \psi}) = \hat T(\hat \varphi \psi) = (\hat \varphi \hat T)(\psi)$.
:::

::: lean prop:tdis-rules
:::

## Delta, onde e polinomi

::: proposition prop:tdis-delta-transform (Delta, onde e polinomi)
Sia $a \in \mathbb{R}^n$ e sia $\beta$ un multi-indice.

1. $\hat \delta_a = e^{-2\pi i a \cdot \xi}$. In particolare $\hat \delta = 1$, e $\widehat{\partial^\beta \delta} = (2\pi i \xi)^\beta$.
2. La trasformata di $e^{2\pi i a \cdot x}$ è $\delta_a$. In particolare $\hat 1 = \delta$.
3. La trasformata di $x^\beta$ è $\big( \frac{i}{2\pi} \big)^{|\beta|} \, \partial^\beta \delta$. Su $\mathbb{R}$, $\hat x = \frac{i}{2\pi} \delta'$ e $\widehat{x^2} = -\frac{1}{4\pi^2} \, \delta''$.
:::

::: proof
Per la parte 1, $\hat \delta_a(\varphi) = \hat \varphi(a) = \int e^{-2\pi i a \cdot x} \varphi(x) \, dx$. Per la parte 2, l'inversione dà $\int e^{2\pi i a \cdot x} \hat \varphi(x) \, dx = \varphi(a)$. Il resto segue dalla @prop:tdis-rules, applicata a $\delta$ e a $1$.
:::

::: lean prop:tdis-delta-transform
:::

Controlliamo il segno nella parte 3 sulla gaussiana $\varphi(x) = e^{-\pi x^2}$, dove $\hat \varphi = \varphi$ e $\varphi''(0) = -2\pi$. Il primo membro dà $\int x^2 e^{-\pi x^2} \, dx = \frac{1}{2\pi} = 0.159155$. Il secondo membro dà $-\frac{1}{4\pi^2} \varphi''(0) = \frac{1}{2\pi}$.

Un programma può fare questi controlli, poiché entrambi i membri sono numeri.

::: algorithm alg:tdis-pairing (Accoppiamento con una funzione test)
1. in ingresso una funzione $g$ o nulla, punti $a_i$ con coefficienti $c_i$, una funzione test $\varphi$, una semiampiezza $A$ e un numero di passi $M$
2. poni $s = \sum_i c_i \, \varphi(a_i)$
3. se esiste una funzione $g$, aggiungi a $s$ la formula dei trapezi con $M$ passi per $\int_{-A}^{A} g \varphi \, dx$
4. restituisci $s$, il valore di $g + \sum_i c_i \delta_{a_i}$ in $\varphi$
:::

```go file=examples/N8/tempered/tempered.go region=pairing
for _, d := range deltas {
    s += d.C * phi(d.At)
}
if g == nil {
    return s
}
h := 2 * a / float64(m)
for j := 0; j <= m; j++ {
    w := h
    if j == 0 || j == m {
        w = h / 2
    }
    x := -a + float64(j)*h
    s += complex(w, 0) * g(x) * phi(x)
}
return s
```

Sia $T = 1 + 2 \cos 2\pi x = 1 + e^{2\pi i x} + e^{-2\pi i x}$. Per la parte 2, $\hat T = \delta_0 + \delta_1 + \delta_{-1}$. Per $\varphi(x) = e^{-\pi(x - 1/2)^2}$ si ha $\hat T(\varphi) = 2 e^{-\pi/4} + e^{-9\pi/4} = 0.912728$. Con $A = 6$ e $M = 240$ l'algoritmo dà $T(\hat \varphi)$, dove $\hat \varphi(x) = e^{-\pi i x} e^{-\pi x^2}$, e i due valori coincidono a meno di $10^{-14}$.

## La funzione segno e il valore principale

::: proposition prop:tdis-principal-value (Il segno e il valore principale) {lean="none: Mathlib has no principal value distribution"}
Su $\mathbb{R}$,
$$ \widehat{\operatorname{sgn}} = \frac{1}{\pi i} \operatorname{pv} \frac{1}{\xi} , \qquad \widehat{\operatorname{pv} \tfrac1x} = -\pi i \operatorname{sgn}(\xi) . $$ {#eq:tdis-sign}
:::

::: proof
Per $\varepsilon > 0$ poni $f_\varepsilon(x) = e^{-\varepsilon |x|} \operatorname{sgn}(x)$. Allora $f_\varepsilon \to \operatorname{sgn}$ in $\mathcal{S}'(\mathbb{R})$ per $\varepsilon \to 0$, per la convergenza dominata. Quindi $\hat f_\varepsilon(\varphi) = f_\varepsilon(\hat \varphi) \to \operatorname{sgn}(\hat \varphi) = \widehat{\operatorname{sgn}}(\varphi)$. Poiché $f_\varepsilon \in L^1$,
$$ \hat f_\varepsilon(\xi) = \int_0^\infty e^{-\varepsilon x} \big( e^{-2\pi i x \xi} - e^{2\pi i x \xi} \big) \, dx = \frac{1}{\varepsilon + 2\pi i \xi} - \frac{1}{\varepsilon - 2\pi i \xi} = \frac{-4\pi i \xi}{\varepsilon^2 + 4\pi^2 \xi^2} , $$
che è dispari. Perciò
$$ \hat f_\varepsilon(\varphi) = -4\pi i \int_0^\infty \frac{\xi^2}{\varepsilon^2 + 4\pi^2 \xi^2} \cdot \frac{\varphi(\xi) - \varphi(-\xi)}{\xi} \, d\xi . $$
Il primo fattore è al più $\frac{1}{4\pi^2}$ e tende a questo valore, e il secondo è integrabile per la dimostrazione della @prop:tdis-examples. Quindi il limite è $-\frac{i}{\pi} \int_0^\infty \frac{\varphi(\xi) - \varphi(-\xi)}{\xi} \, d\xi$, e $-\frac{i}{\pi} = \frac{1}{\pi i}$.

Per la seconda formula, $\hat{\hat \varphi}(x) = \varphi(-x)$, quindi la prima applicata a $\hat \varphi$ dà $\frac{1}{\pi i} \operatorname{pv} \frac{1}{\xi} (\hat \varphi) = \operatorname{sgn}(\hat{\hat \varphi}) = -\operatorname{sgn}(\varphi)$. Moltiplica per $\pi i$.
:::

Prendi $\varphi(x) = x e^{-\pi x^2}$ con $\hat \varphi(\xi) = -i \xi e^{-\pi \xi^2}$. Allora $\operatorname{sgn}(\hat \varphi) = -i \int |\xi| e^{-\pi \xi^2} \, d\xi = -\frac{i}{\pi}$. Il secondo membro è $\frac{1}{\pi i} \int e^{-\pi x^2} \, dx = -\frac{i}{\pi}$, lo stesso valore. La formula è coerente anche con $\operatorname{sgn}' = 2\delta$: per la @prop:tdis-rules e l'@eq:tdis-products la trasformata di $\operatorname{sgn}'$ è $2\pi i \xi \cdot \frac{1}{\pi i} \operatorname{pv} \frac1\xi = 2$.

La @fig:tdis-sign mostra la funzione segno e la sua trasformata.

::: figure fig:tdis-sign {fig=n8-tdis-sign width=0.95}
A sinistra: la funzione segno (linea continua) e la funzione smorzata $e^{-|x|/2} \operatorname{sgn}(x)$ (linea tratteggiata). A destra: le trasformate divise per $-i$. La curva continua è $\frac{1}{\pi \xi}$, e la curva tratteggiata è $\frac{4\pi \xi}{\varepsilon^2 + 4\pi^2 \xi^2}$ con $\varepsilon = \frac12$, che è dispari e resta limitata intorno a $0$.
:::

Questo spiega il moltiplicatore del Capitolo 6. Per $\varphi \in \mathcal{S}(\mathbb{R})$ le funzioni $H_\varepsilon \varphi$ della @prop:plch-principal-value tendono a $H \varphi$ in $L^2$. Tendono a $\frac1\pi \operatorname{pv} \frac1x * \varphi$ in ogni punto. Quindi $H \varphi$ è questa convoluzione quasi ovunque. La parte 3 della @prop:tdis-rules dà la sua trasformata come $\frac1\pi (-\pi i) \operatorname{sgn}(\xi) \, \hat \varphi = -i \operatorname{sgn}(\xi) \, \hat \varphi$, come nella @def:plch-hilbert.

::: check chk:tdis-fourier
1. Trova la trasformata di $\delta_1 - \delta_{-1}$ su $\mathbb{R}$.
2. Trova la trasformata di $x e^{2\pi i x}$ su $\mathbb{R}$.
3. Sia $f(x) = 1$ per $x > 0$ e $f(x) = 0$ per $x \le 0$. Scrivi $f$ con $1$ e $\operatorname{sgn}$, e trova $\hat f$.
:::
