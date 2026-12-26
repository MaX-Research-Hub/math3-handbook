---
title: Spazi di Sobolev sulla circonferenza
source: content/N8-fourier-analysis/03-l2-theory/04-ltwo-sobolev.md
source_hash: "c36d6562"
translator: agent
reviewed_by: ""
---

Per la @prop:fser-derivative, una derivata moltiplica $\hat f(n)$ per $i n$. Se $f'$ appartiene a $L^2(\mathbb{T})$, allora $\sum n^2 |\hat f(n)|^2 < \infty$ per l'identità di Parseval. Se conti le derivate con la crescita del peso che i coefficienti possono sopportare, ottieni una scala di spazi con un indice reale.

::: definition def:ltwo-sobolev (Spazio di Sobolev sulla circonferenza)
Sia $s \ge 0$. Lo **spazio di Sobolev sulla circonferenza** $H^s(\mathbb{T})$ è lo spazio delle $f \in L^2(\mathbb{T})$ tali che
$$ \lVert f \rVert_{H^s}^2 = \sum_{n \in \mathbb{Z}} (1 + n^2)^s \, |\hat f(n)|^2 < \infty . $$
:::

::: lean def:ltwo-sobolev
:::

Quindi $H^0(\mathbb{T}) = L^2(\mathbb{T})$, e $H^s(\mathbb{T}) \subseteq H^t(\mathbb{T})$ per $t < s$. Per il @thm:ltwo-riesz-fischer, $H^s(\mathbb{T})$ è l'insieme delle $f$ per cui $((1 + n^2)^{s/2} \hat f(n))$ appartiene a $\ell^2(\mathbb{Z})$, ed è uno spazio di Hilbert. Per un intero $s$ è lo spazio delle funzioni con $s$ derivate in $L^2$.

::: proposition prop:ltwo-sobolev-derivatives (Spazi di Sobolev di ordine intero) {lean="none: Mathlib has no Sobolev spaces on the circle and no characterization by absolutely continuous derivatives"}
Sia $k \ge 1$ un intero e $f \in L^2(\mathbb{T})$. Allora $f \in H^k(\mathbb{T})$ se e solo se $f$ coincide quasi ovunque con una funzione $g \in C^{k-1}(\mathbb{T})$ tale che $g^{(k-1)}$ è assolutamente continua su $[-\pi, \pi]$ e $g^{(k)} \in L^2(\mathbb{T})$. Allora
$$ \lVert f \rVert_{H^k}^2 = \sum_{j=0}^{k} \binom{k}{j} \lVert g^{(j)} \rVert_2^2 . $$ {#eq:ltwo-sobolev-norm}
:::

::: proof
Innanzitutto, sia $G$ assolutamente continua su $[-\pi, \pi]$ con $G(-\pi) = G(\pi)$. Allora $G' \in L^1$ e $G(\theta) = G(-\pi) + \int_{-\pi}^{\theta} G'$ (per il @thm:ldiff-ftc, applicato alla parte reale e a quella immaginaria), e $\widehat{G'}(0) = 0$. Per $n \ne 0$, il teorema di Fubini (@thm:fub-fubini) dà
$$ \hat G(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} G'(t) \int_{t}^{\pi} e^{-i n \theta} \, d\theta \, dt = \frac{1}{2\pi} \int_{-\pi}^{\pi} G'(t) \, \frac{e^{-i n t} - (-1)^n}{i n} \, dt = \frac{\widehat{G'}(n)}{i n} . $$
Quindi $\widehat{G'}(n) = i n \hat G(n)$ per ogni $n$, come nella @prop:fser-derivative.

Se $g$ è come nell'enunciato, applica questo risultato a $g^{(k-1)}, \dots, g$. Ottieni $\widehat{g^{(j)}}(n) = (i n)^j \hat f(n)$ per $j \le k$. Sviluppa $(1 + n^2)^k = \sum_j \binom{k}{j} n^{2j}$ e applica l'@eq:ltwo-parseval a ciascuna $g^{(j)}$. Ottieni l'@eq:ltwo-sobolev-norm, e quindi $f \in H^k(\mathbb{T})$.

Viceversa, sia $f \in H^1(\mathbb{T})$. Allora $\sum n^2 |\hat f(n)|^2 < \infty$, quindi per il @thm:ltwo-riesz-fischer esiste $h \in L^2(\mathbb{T})$ con $\hat h(n) = i n \hat f(n)$, e $\hat h(0) = 0$. Sia $G(\theta) = \int_{-\pi}^{\theta} h$. Per il @thm:ldiff-ftc, applicato di nuovo alla parte reale e a quella immaginaria, $G$ è assolutamente continua con $G' = h$ quasi ovunque, e $G(\pi) = 2\pi \hat h(0) = 0 = G(-\pi)$. Per il primo passo, $\hat G(n) = \hat f(n)$ per $n \ne 0$. Quindi $g = G + \hat f(0) - \hat G(0)$ ha i coefficienti di $f$, e $g = f$ quasi ovunque per la parte 3 del @thm:ltwo-parseval-fejer. Per $k \ge 2$, $h$ appartiene a $H^{k-1}(\mathbb{T})$, quindi per induzione su $k$ coincide quasi ovunque con una funzione $\tilde h \in C^{k-2}(\mathbb{T})$ con $\tilde h^{(k-2)}$ assolutamente continua e $\tilde h^{(k-1)} \in L^2(\mathbb{T})$. Se sostituisci $h$ con $\tilde h$ $G$ non cambia, e ora $G' = \tilde h$ ovunque per il @thm:ftc-first, poiché $\tilde h$ è continua. Quindi $g \in C^{k-1}(\mathbb{T})$ con $g' = \tilde h$, e $g$ ha la regolarità dell'enunciato.
:::

Sopra l'ordine $\frac12$ le funzioni di $H^s(\mathbb{T})$ sono continue.

::: theorem thm:ltwo-sobolev-embedding (Immersione di Sobolev sulla circonferenza) {lean="none: Mathlib has no Sobolev spaces on the circle"}
Sia $s > \frac12$ e $f \in H^s(\mathbb{T})$. Allora
$$ \sum_{n \in \mathbb{Z}} |\hat f(n)| \le C_s \lVert f \rVert_{H^s} , \qquad C_s^2 = \sum_{n \in \mathbb{Z}} \frac{1}{(1 + n^2)^s} < \infty . $$
Quindi $S_N f$ converge assolutamente e uniformemente a una funzione continua $g$, con $g = f$ quasi ovunque e $|g(\theta)| \le C_s \lVert f \rVert_{H^s}$ per ogni $\theta$.
:::

::: proof
Scrivi $|\hat f(n)| = (1 + n^2)^{s/2} |\hat f(n)| \cdot (1 + n^2)^{-s/2}$ e applica la disuguaglianza di Cauchy-Schwarz per successioni. La costante è finita poiché $(1 + n^2)^{-s} \le |n|^{-2s}$ per $n \ne 0$ e $2s > 1$. Il resto segue dal @thm:fser-absolute-convergence, e $|g(\theta)| \le \sum |\hat f(n)|$.
:::

Per $s = 1$, la costante è $C_1^2 = \sum_n \frac{1}{1 + n^2}$. Il Capitolo 7 calcola questa somma.

Le soglie si possono leggere dal decadimento dei coefficienti. L'onda quadra ha $|\hat f(n)| = \frac{2}{\pi |n|}$ per $n$ dispari, quindi i termini $(1 + n^2)^s |\hat f(n)|^2$ sono dell'ordine di $n^{2s - 2}$. La serie converge esattamente quando $2s - 2 < -1$, quindi l'onda quadra appartiene a $H^s(\mathbb{T})$ esattamente per $s < \frac12$. Per $s = \frac12$ i termini si comportano come $\frac{4}{\pi^2 n}$, una serie divergente. Poiché ha dei salti, l'onda quadra non può appartenere a nessun $H^s$ con $s > \frac12$, per il @thm:ltwo-sobolev-embedding.

L'onda triangolare ha $|\hat f(n)| = \frac{2}{\pi n^2}$ per $n$ dispari, con termini dell'ordine di $n^{2s - 4}$. Appartiene a $H^s(\mathbb{T})$ esattamente per $s < \frac32$. Appartiene a $H^1(\mathbb{T})$ poiché la sua derivata, l'onda quadra, è in $L^2$, e non appartiene a $H^2(\mathbb{T})$ poiché quella derivata ha dei salti. Il nucleo di Poisson $P_{1/2}$ ha $\hat P_{1/2}(n) = 2^{-|n|}$ (parte 1 della @prop:fejr-poisson-good), quindi appartiene a ogni $H^s(\mathbb{T})$. La @fig:ltwo-sobolev mostra le tre funzioni.

::: figure fig:ltwo-sobolev {fig=n8-ltwo-sobolev width=0.95}
(a) L'onda quadra, l'onda triangolare e il nucleo di Poisson $P_{1/2}$ su $[-\pi, \pi]$. (b) I loro coefficienti $|\hat f(n)|$ per $n = 1, \dots, 41$, su scale logaritmiche. Le pendenze $-1$ e $-2$ danno le soglie $s < \frac12$ e $s < \frac32$. I coefficienti $2^{-n}$ di $P_{1/2}$ decrescono più in fretta di ogni potenza, e $P_{1/2}$ appartiene a ogni $H^s(\mathbb{T})$.
:::

La norma si può calcolare dai coefficienti, troncata a $|n| \le N$.

::: algorithm alg:ltwo-sobolev (Norma di Sobolev dai coefficienti)
1. in ingresso i coefficienti $c_n$ per $|n| \le N$, un ordine $s \ge 0$
2. restituisci $\big( \sum_{|n| \le N} (1 + n^2)^s |c_n|^2 \big)^{1/2}$
:::

```go file=examples/N8/parseval/parseval.go region=sobolev
sum := 0.0
for n := -N; n <= N; n++ {
    a := cmplx.Abs(c(n))
    sum += math.Pow(1+float64(n*n), s) * a * a
}
return math.Sqrt(sum)
```

Per l'onda quadra e $s = 0.4$, la norma troncata cresce di $0.037$ da $N = 10^4$ a $N = 10^5$. Converge, ma lentamente, poiché i termini decadono come $n^{-1.2}$.

::: check chk:ltwo-sobolev
1. Calcola $\lVert e_n \rVert_{H^s}$. Perché non esiste una maggiorazione $\lVert f \rVert_{H^1} \le C \lVert f \rVert_2$?
2. Con quali valori di $s$ si può applicare il @thm:ltwo-sobolev-embedding all'onda triangolare?
3. Usa l'@eq:ltwo-sobolev-norm per calcolare $\lVert \cos \theta \rVert_{H^2}$, e controlla con la @def:ltwo-sobolev.
:::
