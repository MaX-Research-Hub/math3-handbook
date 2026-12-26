---
title: Tre modi di perdere massa
source: content/N6-measure/06-convergence-theorems/01-mct-escape.md
source_hash: "095d98e0"
translator: agent
reviewed_by: ""
---

In questo capitolo $(X, \mathcal{A}, \mu)$ è uno spazio di misura e su $\mathbb{R}$ o su $[0, \infty)$ la misura è quella di Lebesgue $m$. Scriviamo $\int f$ per $\int f \, d\mu$ quando la misura è chiara.

## Le tre successioni

Riprendiamo le tre successioni della @fig:mct-opening:
$$ s_n = \mathbf{1}_{[n, n + 1]}, \qquad t_n = n \mathbf{1}_{(0, 1/n)}, \qquad w_n = \tfrac1n \mathbf{1}_{[0, n]} \qquad (n \ge 1). $$
Ciascuna ha integrale $1$: un rettangolo di larghezza $1$ e altezza $1$, di larghezza $\frac1n$ e altezza $n$, e di larghezza $n$ e altezza $\frac1n$. Ciascuna tende a $0$ in ogni punto $x \ge 0$:

- $s_n(x) = 0$ appena $n > x$;
- $t_n(0) = 0$, e per $x > 0$, $t_n(x) = 0$ appena $\frac1n \le x$;
- $0 \le w_n(x) \le \frac1n$.

Quindi per ciascuna si ha $\int \lim_n f_n = 0$ ma $\lim_n \int f_n = 1$. La massa sfugge all'infinito in tre direzioni diverse. Il gradino fugge verso destra, il picco si innalza, e l'altopiano si distende tanto che nessun punto ne conserva una parte. La terza successione converge addirittura uniformemente, poiché $\sup w_n = \frac1n$. Quindi la convergenza uniforme, che basta per l'integrale di Riemann su $[a, b]$ (@prop:nsp-integral-limit), non basta su un insieme di misura infinita.

## Inviluppi

Una funzione $g$ è un inviluppo di una successione $(f_n)$ se $|f_n| \le g$ per ogni $n$. L'inviluppo più piccolo è $\sup_n |f_n|$. Se un inviluppo è integrabile, allora lo è anche quello più piccolo, e la @sec:mct-dominated mostra che in tal caso nessuna massa può essere persa. I tre inviluppi nell'esempio seguente non sono integrabili, e la @fig:mct-no-envelope della @sec:mct-dominated disegna il terzo.

::: example ex:mct-envelopes
1. I gradini ricoprono $[0, \infty)$, quindi $\sup_n s_n = 1$ su $[0, \infty)$, con integrale $\infty$.
2. Per $x \in (\frac{1}{k + 1}, \frac1k)$ si ha $t_n(x) = n$ per $n \le k$ e $t_n(x) = 0$ per $n > k$. Quindi lì $\sup_n t_n = k$, e
$$ \int_{1/(K + 1)}^{1} \sup_n t_n \, dm = \sum_{k=1}^{K} k \Big(\frac1k - \frac1{k + 1}\Big) = \sum_{k=1}^{K} \frac{1}{k + 1}. $$
3. Per $x \in (k - 1, k]$ si ha $w_n(x) = \frac1n$ per $n \ge k$ e $0$ per $n < k$, quindi lì $\sup_n w_n = \frac1k$, e
$$ \int_0^K \sup_n w_n \, dm = \sum_{k=1}^{K} \frac1k. $$
:::

Nei punti 2 e 3 gli integrali sono somme parziali della serie armonica, quindi tendono a $\infty$ per $K \to \infty$. L'inviluppo più piccolo di ciascuna successione ha integrale $\infty$.

::: algorithm alg:mct-escape (Integrali degli inviluppi delle tre successioni)
1. dato un livello di taglio $K$
2. poni $A = 0$ e $B = 0$
3. per $k = 1, 2, \dots, K$
4. | poni $A = A + \frac1k$, l'inviluppo degli altopiani su $(k - 1, k]$
5. | poni $B = B + k \big(\frac1k - \frac1{k + 1}\big)$, l'inviluppo dei picchi su $(\frac1{k + 1}, \frac1k)$
6. restituisci $K$, $A$ e $B$, gli integrali degli inviluppi dei gradini su $[0, K]$, degli altopiani su $[0, K]$ e dei picchi su $(\frac1{K + 1}, 1]$
:::

I passi da 3 a 5 corrispondono a queste righe del pacchetto Go, in frazioni esatte.

```go file=examples/N6/limits/limits.go region=escape
spread, spike = new(big.Rat), new(big.Rat)
for j := int64(1); j <= int64(k); j++ {
    spread.Add(spread, big.NewRat(1, j))
    width := new(big.Rat).Sub(big.NewRat(1, j), big.NewRat(1, j+1))
    spike.Add(spike, width.Mul(width, big.NewRat(j, 1)))
}
```

Per $K = 4$ restituisce $4$, $\frac{25}{12}$ e $\frac{77}{60}$, e per $K = 1000$ gli ultimi due valgono circa $7.49$ e $6.49$. Crescono come $\ln K$, lentamente, ma senza limite.

## Che cosa escludono i teoremi

Ciascun teorema di questo capitolo vieta le tre fughe, ciascuno a suo modo. L'ultima riga usa l'integrabilità uniforme, che la @sec:mct-uniform-integrability definisce.

| Teorema | Ipotesi | Gradino | Picco | Altopiano |
| --- | --- | --- | --- | --- |
| Convergenza monotona | $0 \le f_1 \le f_2 \le \cdots$ | non crescente | non crescente | non crescente |
| Convergenza dominata | un inviluppo integrabile | inviluppo non integrabile | inviluppo non integrabile | inviluppo non integrabile |
| Vitali | uniformemente integrabile, $\mu(X) < \infty$ | $\mu(X) = \infty$ | non uniformemente integrabile | $\mu(X) = \infty$ |

Il lemma di Fatou le ammette tutte e tre. Afferma che la massa può essere persa nel limite, ma mai creata.

::: check chk:mct-escape
1. Calcola $\int \lim_n f_n$ e $\lim_n \int f_n$ per $f_n = \mathbf{1}_{[n, 2n]}$ su $[0, \infty)$, e trova l'inviluppo più piccolo.
2. La successione $t_n = n \mathbf{1}_{(0, 1/n)}$ converge uniformemente su $(0, 1]$?
3. Sia $f_n = n^2 \mathbf{1}_{(0, 1/n)}$. Calcola $\lim_n \int f_n$. In quale direzione va la massa?
:::
