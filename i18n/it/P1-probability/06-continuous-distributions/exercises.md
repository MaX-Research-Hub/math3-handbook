---
title: Esercizi
source: content/P1-probability/06-continuous-distributions/exercises.md
source_hash: "6a260837"
translator: agent
reviewed_by: ""
---

::: exercise exr:cl-normal-table {level=1}
I punteggi di un test seguono una distribuzione $\mathcal{N}(100, 225)$, con media 100 e deviazione standard 15. Usa la tabella della @sec:cl-normal.

1. Trova la probabilità di un punteggio superiore a 130.
2. Trova la probabilità di un punteggio compreso tra 85 e 115.
3. Trova la probabilità di un punteggio al più 92.5.
4. Trova il punteggio che solo il 5% delle persone supera.
:::

::: exercise exr:cl-exponential-waits {level=1}
A una stazione dei taxi, l'attesa del prossimo taxi è esponenziale con media 5 minuti.

1. Trova il tasso $\lambda$ per minuto.
2. Trova la probabilità che l'attesa sia superiore a 10 minuti, e la probabilità che sia al più 1 minuto.
3. Hai già aspettato 8 minuti. Trova la probabilità che aspetti almeno altri 5 minuti.
:::

::: exercise exr:cl-uniform-basics {level=1}
Sia $X \sim \operatorname{Unif}(2, 8)$.

1. Scrivi la densità e la funzione di ripartizione di $X$.
2. Calcola $\mathbb{P}(3 < X \le 5)$, la media e la varianza di $X$.
3. Calcola $\mathbb{P}(X > 5 \mid X > 3)$. È uguale a $\mathbb{P}(X > 4)$? Che cosa dice la risposta sulla mancanza di memoria?
:::

::: exercise exr:cl-gamma-beta-values {level=1}
1. Calcola $\Gamma(5)$ e $\Gamma(\frac52)$. Usa $\Gamma(\frac12) = \sqrt\pi$.
2. Calcola $\mathrm{B}(3, 3)$ con la @prop:cl-beta-function, e verifica con l'@eq:cl-beta-gamma.
3. Trova la media e la varianza di $\operatorname{Gamma}(3, \frac12)$ e di $\operatorname{Beta}(3, 3)$.
:::

::: exercise exr:cl-normal-moments {level=2}
Sia $Z \sim \mathcal{N}(0, 1)$.

1. Integra per parti usando $\varphi'(t) = -t \varphi(t)$, e dimostra che $\mathbb{E}[Z^{n + 2}] = (n + 1) \, \mathbb{E}[Z^n]$ per ogni intero $n \ge 0$.
2. Trova $\mathbb{E}[Z^3]$ e $\mathbb{E}[Z^4]$, e una formula per $\mathbb{E}[Z^{2m}]$.
3. Trova $\mathbb{E}[\lvert Z \rvert]$.
:::

::: exercise exr:cl-exponential-min-max {level=2}
Due lampade hanno durate indipendenti $X$ e $Y$, tutte e due $\operatorname{Exp}(\lambda)$.

1. Trova la legge di $\min(X, Y)$.
2. Trova la funzione di ripartizione di $M = \max(X, Y)$.
3. Usa la @prop:tail-formula per trovare $\mathbb{E}[M]$.
4. Ogni lampada ha durata media 1000 ore. Trova il tempo medio fino a quando tutte e due le lampade si sono guastate, e la probabilità che tutte e due funzionino ancora dopo 1000 ore.
:::

::: exercise exr:cl-geometric-rounding {level=2}
Sia $T \sim \operatorname{Exp}(\lambda)$, e sia $N = \lceil T \rceil$ l'arrotondamento di $T$ all'intero superiore. Questo è il viceversa della @prop:exponential-geometric-limit.

1. Dimostra che $\mathbb{P}(N > n) = e^{-\lambda n}$ per ogni intero $n \ge 0$, e concludi che $N \sim \operatorname{Geom}(1 - e^{-\lambda})$.
2. Trova $\mathbb{E}[N]$, e dimostra che $\mathbb{E}[N] - \mathbb{E}[T] \to \frac12$ per $\lambda \to 0$.
3. Una macchina registra la durata di un componente in giorni interi, arrotondata per eccesso. La durata è esponenziale con media 10 giorni. Trova la probabilità che la registrazione sia 1 giorno.
:::

::: exercise exr:cl-lognormal {level=2}
Sia $X \sim \mathcal{N}(\mu, \sigma^2)$ e $Y = e^X$.

1. Dimostra che la mediana di $Y$ è $e^\mu$.
2. Completa il quadrato nell'esponente per dimostrare che $\mathbb{E}[e^{sX}] = e^{s\mu + s^2 \sigma^2 / 2}$ per ogni reale $s$.
3. Trova $\mathbb{E}[Y]$ e $\operatorname{Var}(Y)$.
4. Il prezzo di un'azione dopo un anno è $Y$ volte il prezzo di oggi, con $\mu = 0$ e $\sigma = 0.2$. Trova la mediana e la media di $Y$.
:::

::: exercise exr:cl-normalcdf-compute {level=2 compute=true}
Questo esercizio usa il pacchetto `examples/P1/normalcdf`.

1. Esegui `ErrorTable` per $x = 1$, 2 e 3 e $n = 2, 4, \ldots, 64$, e verifica la tabella della @sec:cl-normal.
2. Trova il più piccolo $n$ pari per cui la distanza tra `Phi(3, n)` e `PhiErf(3)` è inferiore a $10^{-10}$. Trova il più piccolo $n$ pari per cui `Bound(3, n)` è inferiore a $10^{-10}$, e confronta.
3. Calcola $1 - \Phi(5)$ e $1 - \Phi(10)$ in due modi: come `1 - Phi(x, 64)` e come `PhiErf(-x)`. Spiega la differenza. Perché `PhiErf` usa `math.Erfc` e non `math.Erf`?
:::

::: exercise exr:cl-lean-normal-integrates {level=2 lean=true}
Mathlib definisce la densità normale come `ProbabilityTheory.gaussianPDFReal μ v`, dove `v` è la varianza, di tipo `ℝ≥0`. Completa la dimostrazione del @thm:normal-density-integrates in questa forma, usando un teorema di Mathlib. Perché l'enunciato richiede l'ipotesi `hv`?

```lean
open MeasureTheory ProbabilityTheory NNReal

example (μ : ℝ) (v : ℝ≥0) (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1 := by
  sorry
```
:::

::: lean exr:cl-lean-normal-integrates
:::

::: exercise exr:cl-memoryless-characterization {level=3}
Sia $T$ una variabile aleatoria a valori in $[0, \infty)$, con $G(t) = \mathbb{P}(T > t) > 0$ per ogni $t \ge 0$. Supponi che $T$ non abbia memoria: $\mathbb{P}(T > s + t \mid T > s) = \mathbb{P}(T > t)$ per ogni $s, t \ge 0$.

1. Dimostra che $G(s + t) = G(s) \, G(t)$ per ogni $s, t \ge 0$, e che $G(0) = 1$.
2. Sia $q = G(1)$. Dimostra che $G(m/n) = q^{m/n}$ per ogni intero $m \ge 0$ e $n \ge 1$.
3. Usa il fatto che $G$ è non crescente per dimostrare che $G(t) = q^t$ per ogni reale $t \ge 0$.
4. Dimostra che $0 < q < 1$, e concludi che $T \sim \operatorname{Exp}(\lambda)$ con $\lambda = -\ln q$.
:::

::: exercise exr:cl-normal-square {level=3}
Sia $Z \sim \mathcal{N}(0, 1)$.

1. Dimostra che $\mathbb{P}(Z^2 \le y) = 2\Phi(\sqrt y) - 1$ per $y > 0$.
2. Deriva, e dimostra che $Z^2$ ha densità $\frac{1}{\sqrt{2\pi y}} e^{-y/2}$ per $y > 0$. Concludi che $Z^2 \sim \chi^2(1)$.
3. Nell'@ex:cl-dart, $R^2 \sim \operatorname{Exp}(\frac12)$. Trova la densità di $R$, e la sua media.
:::

::: exercise exr:cl-mills-ratio {level=3 source=feller1968}
Questo esercizio dà maggiorazioni per la coda normale [@feller1968]. Sia $x > 0$.

1. Dimostra che la derivata di $-\varphi(t)/t$ è $(1 + t^{-2}) \varphi(t)$, e che la derivata di $-(t^{-1} - t^{-3}) \varphi(t)$ è $(1 - 3t^{-4}) \varphi(t)$.
2. Dimostra che
$$ \Big( \frac1x - \frac{1}{x^3} \Big) \varphi(x) < 1 - \Phi(x) < \frac{\varphi(x)}{x} . $$
3. Calcola le due maggiorazioni per $x = 2$, 3 e 4, e confrontale con la tabella della @sec:cl-normal.
4. Dimostra che $x \big( 1 - \Phi(x) \big) / \varphi(x) \to 1$ per $x \to \infty$.
:::

::: exercise exr:cl-beta-order-statistics {level=3}
Siano $U_1, \ldots, U_n$ indipendenti e $\operatorname{Unif}(0, 1)$, e sia $U_{(k)}$ la $k$-esima più piccola, per $1 \le k \le n$.

1. Dimostra che $\mathbb{P}(U_{(k)} \le x) = \sum_{j=k}^{n} \binom{n}{j} x^j (1 - x)^{n - j}$ per $0 \le x \le 1$.
2. Deriva la somma, e mostra che la somma è telescopica e resta la densità $n \binom{n-1}{k-1} x^{k-1} (1 - x)^{n-k}$. Concludi che $U_{(k)} \sim \operatorname{Beta}(k, n + 1 - k)$.
3. Trova $\mathbb{E}[U_{(k)}]$. Spiega la risposta con l'immagine di $n$ punti che dividono $[0, 1]$ in $n + 1$ pezzi.
:::

::: exercise exr:cl-maxwell {level=4 source=maxwell1860}
Nel 1860 Maxwell trovò la legge delle velocità delle molecole di un gas a partire da due ipotesi [@maxwell1860]. Le tre componenti $V_1$, $V_2$ e $V_3$ della velocità sono indipendenti con la stessa densità $g$. La densità congiunta $g(x) g(y) g(z)$ dipende solo da $x^2 + y^2 + z^2$.

1. Supponi che $g$ sia positiva e derivabile. Sia $h = \ln g$, così che $h(x) + h(y) + h(z) = H(x^2 + y^2 + z^2)$ per una qualche funzione $H$. Deriva rispetto a $x$, e dimostra che $h'(x) / x$ è costante per $x \ne 0$.
2. Concludi che $g(x) = C e^{-a x^2}$ con $a > 0$, così che ogni componente è $\mathcal{N}(0, \sigma^2)$ per un qualche $\sigma > 0$.
3. Sia $S$ il modulo della velocità $\sqrt{V_1^2 + V_2^2 + V_3^2}$. Usa il fatto sul $\chi^2(3)$ della @sec:cl-normal-functions per trovare la densità di $S$, e trova $\mathbb{E}[S]$.
4. Discuti le ipotesi. L'indipendenza delle componenti è naturale per un gas? Cerca un altro argomento che porta alla stessa legge, e confrontalo con questo.
:::

## Parliamone

- Spiega a qualcuno perché un tempo di attesa senza memoria deve essere esponenziale. Cerca nella tua vita un tempo di attesa che ha memoria, e uno che sembra non averne.
- Spiega a qualcuno che non conosce la probabilità che cosa dice la regola del 68, 95 e 99.7, e perché vale solo per leggi vicine alla normale.
- Piccolo progetto: misura 50 intervalli tra automobili che passano un punto su una strada tranquilla. Disegna un istogramma, e adatta una legge esponenziale con la media dei dati.
