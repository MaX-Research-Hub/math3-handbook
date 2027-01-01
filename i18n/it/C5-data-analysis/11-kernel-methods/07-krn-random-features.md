---
title: Caratteristiche casuali
source: content/C5-data-analysis/11-kernel-methods/07-krn-random-features.md
source_hash: "89164fd2"
translator: agent
reviewed_by: ""
---

Un metodo kernel esatto memorizza la matrice di Gram $n \times n$, con $10^{10}$ elementi per $n = 10^5$. Un metodo lineare su $D$ caratteristiche costa circa $n D^2$ operazioni e $n D$ numeri. Questa sezione costruisce caratteristiche casuali $z(x) \in \mathbb{R}^D$ con $\langle z(x), z(y) \rangle \approx k(x, y)$ per il kernel gaussiano e stima l'errore.

## Teorema di Bochner

Un kernel su $\mathbb{R}^p$ è invariante per traslazioni se $k(x, y) = \kappa(x - y)$ per una funzione $\kappa$, come avviene per il kernel gaussiano. Questi kernel sono medie di coseni.

::: proposition prop:krn-bochner (Bochner) {lean="none: Mathlib has the characteristic functions of measures, but not the theorem of Bochner that every continuous positive definite function is one"}
Sia $\kappa \colon \mathbb{R}^p \to \mathbb{R}$ continua e pari, con $\kappa(0) = 1$. Allora $k(x, y) = \kappa(x - y)$ è un kernel definito positivo se e solo se esiste una distribuzione di probabilità $P$ su $\mathbb{R}^p$ tale che $\kappa(\delta) = \mathbb{E} \cos \langle w, \delta \rangle$ per $w \sim P$.
:::

Bochner dimostrò il teorema nel 1932 [@bochner1932]. Per il kernel gaussiano di ampiezza $\sigma$, $P$ è la distribuzione normale con media 0 e covarianza $\sigma^{-2} I$. Dimostriamo direttamente questo caso. Se $w$ ha questa legge, allora $\langle w, \delta \rangle$ è normale con media 0 e varianza $s^2 = \lVert \delta \rVert^2 / \sigma^2$, quindi ha la legge di $s Z$ con $Z$ normale standard. I momenti pari sono $\mathbb{E} Z^{2m} = (2m)! / (2^m m!)$, e la serie del coseno dà
$$ \mathbb{E} \cos(s Z) = \sum_{m \ge 0} \frac{(-1)^m s^{2m} \, \mathbb{E} Z^{2m}}{(2m)!} = \sum_{m \ge 0} \frac{(-s^2 / 2)^m}{m!} = e^{-s^2/2} = \exp\Big( -\frac{\lVert \delta \rVert^2}{2 \sigma^2} \Big) . $$ {#eq:krn-cos-normal}
La somma e il valore atteso si possono scambiare, poiché la somma dei valori assoluti dei termini è $\cosh(s Z)$, che ha media finita.

## Caratteristiche casuali di Fourier

::: definition def:krn-random-features (Caratteristiche casuali di Fourier)
Sia $\sigma > 0$ e $D \ge 1$. Estrai $w_1, \dots, w_D$ indipendenti dalla distribuzione normale con media 0 e covarianza $\sigma^{-2} I$ su $\mathbb{R}^p$, e $b_1, \dots, b_D$ indipendenti e uniformi su $[0, 2\pi)$, indipendenti dai $w_j$. Le **caratteristiche casuali di Fourier** di $x \in \mathbb{R}^p$ sono
$$ z(x) = \sqrt{2 / D} \, \big( \cos(\langle w_1, x \rangle + b_1), \dots, \cos(\langle w_D, x \rangle + b_D) \big) . $$
:::

::: lean def:krn-random-features
:::

::: theorem thm:krn-random-features (Caratteristiche casuali per una coppia fissa)
Sia $k$ il kernel gaussiano di ampiezza $\sigma$, e fissa $x, y \in \mathbb{R}^p$. Allora $\mathbb{E} \langle z(x), z(y) \rangle = k(x, y)$, e per ogni $\varepsilon > 0$
$$ \mathbb{P}\big( |\langle z(x), z(y) \rangle - k(x, y)| \ge \varepsilon \big) \le 2 \exp(-D \varepsilon^2 / 8) . $$
:::

::: proof
Scrivi $\langle z(x), z(y) \rangle = \frac1D \sum_j X_j$ con $X_j = 2 \cos(\langle w_j, x \rangle + b_j) \cos(\langle w_j, y \rangle + b_j)$. Per la regola $2 \cos u \cos v = \cos(u - v) + \cos(u + v)$,
$$ X_j = \cos \langle w_j, x - y \rangle + \cos\big(\langle w_j, x + y \rangle + 2 b_j\big) . $$
Per ogni $c$ fisso, la media di $\cos(c + 2 b)$ rispetto a $b$ uniforme su $[0, 2\pi)$ è 0, poiché l'integrale copre due periodi completi. Quindi il secondo termine ha media 0, e per l'@eq:krn-cos-normal con $\delta = x - y$ il primo ha media $k(x, y)$. Gli $X_j$ sono indipendenti, con media $k(x, y)$ e valori in $[-2, 2]$. La disuguaglianza di Hoeffding (@thm:hoeffding) con $b - a = 4$ dà la stima $2 \exp(-2 D \varepsilon^2 / 16)$.
:::

::: lean thm:krn-random-features
:::

La stima per una coppia richiede $D \ge 8 \ln(2/\delta) / \varepsilon^2$ per raggiungere l'errore $\varepsilon$ con probabilità almeno $1 - \delta$. La disuguaglianza di Boole su tutte le $n^2$ coppie dei dati richiede $D \ge 8 \ln(2 n^2 / \delta) / \varepsilon^2$, che cresce solo con $\ln n$. Rahimi e Recht dimostrarono una stima che vale insieme per tutte le coppie di un insieme [@rahimi2007]. Per un insieme compatto $M \subset \mathbb{R}^p$ di diametro $\operatorname{diam} M$, e $\sigma_p^2 = \mathbb{E} \lVert w \rVert^2 = p / \sigma^2$,
$$ \mathbb{P}\Big( \sup_{x, y \in M} |\langle z(x), z(y) \rangle - k(x, y)| \ge \varepsilon \Big) \le 2^8 \Big( \frac{\sigma_p \operatorname{diam} M}{\varepsilon} \Big)^2 \exp\Big( -\frac{D \varepsilon^2}{4 (p + 2)} \Big) . $$
Enunciamo questa stima senza dimostrazione.

::: algorithm alg:krn-rff (Caratteristiche casuali di Fourier)
Input: l'ampiezza $\sigma$, il numero $D$ di caratteristiche, un seme, i punti $x_1, \dots, x_n$.
1. per $j = 1, \dots, D$: estrai $w_j$ con coordinate normali indipendenti di deviazione standard $1/\sigma$, poi $b_j$ uniforme su $[0, 2\pi)$
2. per ogni punto: $z(x_i) \leftarrow \sqrt{2/D} \, (\cos(\langle w_j, x_i \rangle + b_j))_{j = 1, \dots, D}$
3. esegui un metodo lineare sulle righe $z(x_i)$
:::

```go file=examples/C5/kernel/rff.go region=krn-rff
for i, x := range X {
    Z[i] = make([]float64, D)
    for j, w := range f.W {
        Z[i][j] = c * math.Cos(Linear(w, x)+f.B[j])
    }
}
```

La @fig:krn-features traccia la stima di $k(x, 0)$ lungo una retta passante per l'origine, per l'ampiezza 1 e tre numeri di caratteristiche (seme 20261225). Sui 300 punti degli anelli, l'errore massimo su tutte le $300^2$ coppie è 0.916 con $D = 10$, 0.327 con $D = 100$, 0.095 con $D = 1000$ e 0.034 con $D = 10\,000$. Ogni volta che $D$ aumenta di un fattore 10, l'errore si divide circa per $\sqrt{10}$, come prevede la stima.

::: figure fig:krn-features {fig=c5-krn-features width=0.95}
Il kernel gaussiano $k(x, 0) = e^{-t^2/2}$ di ampiezza 1 in $x = (t, 0)$, $0 \le t \le 4$, e le sue stime $\langle z(x), z(0) \rangle$ (seme 20261225). Con 10 caratteristiche la stima scende a circa $-0.85$. Con 100 sta tra 0.07 e 0.13 al di sopra della curva, e con 1000 entro 0.05 da essa.
:::

L'@exr:krn-tumour-cv confronta le caratteristiche casuali con il kernel esatto sui tumori. Il Capitolo 10 di questo volume studia le proiezioni casuali $x \mapsto G x$ con una matrice gaussiana $G$ (@def:jll-random-projection). Le caratteristiche qui sopra sono una proiezione di questo tipo seguita da una traslazione e un coseno. Entrambi i capitoli stimano l'errore per una coppia con una coda esponenziale e applicano la disuguaglianza di Boole sulle coppie, come nel @thm:jll-lemma, quindi la dimensione cresce con $\ln n$.

::: check chk:krn-random-features
1. Perché le fasi $b_j$ devono essere casuali? Calcola $\mathbb{E} \langle z(x), z(y) \rangle$ quando tutte le $b_j$ sono uguali a 0.
2. Quante caratteristiche richiede la stima per una coppia con $\varepsilon = 0.05$ e $\delta = 0.01$?
3. Quanto vale in media $\langle z(x), z(x) \rangle$ e può differire da 1?
:::
