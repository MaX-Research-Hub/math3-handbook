---
title: Esercizi
source: content/C5-data-analysis/10-random-projections/exercises.md
source_hash: "72ea3dc4"
translator: agent
reviewed_by: ""
---

::: exercise exr:jll-mean-variance {level=1}
Sia $f(x) = Gx/\sqrt{k}$ una proiezione casuale gaussiana e sia $x \in \mathbb{R}^d$ fisso. Usa l'@eq:jll-chi per dimostrare che $\operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2$ e che la varianza di $\lVert f(x) \rVert^2$ è $2 \lVert x \rVert^4 / k$. Quante righe servono perché la deviazione standard del rapporto $\lVert f(x) \rVert^2 / \lVert x \rVert^2$ sia al più 0.1?
:::

::: exercise exr:jll-million {level=1}
Verifica che l'@eq:jll-bound richiede 11842 righe quando $n = 10^6$ e $\varepsilon = 0.1$. Quante righe richiede quando $n = 10^6$ e $\varepsilon = 0.2$, e quando $n = 10^9$ e $\varepsilon = 0.1$? Che cosa costa più righe: mille volte più punti, o dimezzare la distorsione?
:::

::: exercise exr:jll-sign-proxy {level=1}
Sia $X$ un segno casuale. Dimostra che $X \in \operatorname{subG}(1)$ senza usare il lemma di Hoeffding: confronta le serie di potenze di $\cosh t$ ed $e^{t^2/2}$ termine per termine.
:::

::: exercise exr:jll-uniform-proxy {level=1}
Sia $U$ uniforme su $[-1, 1]$.

1. Dimostra che $\operatorname{E} e^{tU} = \sinh(t)/t$ per $t \ne 0$.
2. Confronta le serie di potenze di $\sinh(t)/t$ ed $e^{t^2/6}$ termine per termine, e dimostra che $U \in \operatorname{subG}(\frac13)$.
3. Dimostra che nessun parametro più piccolo di $\frac13$ funziona.
:::

::: exercise exr:jll-coins {level=1}
Lancia una moneta equilibrata 1000 volte e sia $S$ il numero di teste. Usa l'@eq:jll-hoeffding per maggiorare $P(\lvert S - 500 \rvert \ge 50)$. Trova il più piccolo intero $s$ per cui la stima di $P(\lvert S - 500 \rvert \ge s)$ sia al più 0.01. Confronta $s$ con la deviazione standard di $S$.
:::

::: exercise exr:jll-variance-proxy {level=2}
Sia $X \in \operatorname{subG}(\sigma^2)$. Sviluppa entrambi i membri dell'@eq:jll-subgaussian in potenze di $t$ vicino a $t = 0$, e dimostra che $\operatorname{E} X^2 \le \sigma^2$. Dimostra inoltre che la disuguaglianza @eq:jll-subgaussian da sola impone $\operatorname{E} X = 0$.
:::

::: exercise exr:jll-tail-moments {level=2}
Sia $X$ una variabile aleatoria con $P(\lvert X \rvert \ge s) \le 2 e^{-s^2/2}$ per ogni $s \ge 0$. Usa $\operatorname{E} X^2 = \int_0^\infty 2s \, P(\lvert X \rvert \ge s) \, ds$ per dimostrare che $\operatorname{E} X^2 \le 4$. Per la @prop:jll-subgaussian-tail questo vale per ogni $X \in \operatorname{subG}(1)$. Quale stima migliore dà l'@exr:jll-variance-proxy?
:::

::: exercise exr:jll-independence {level=2}
Siano $X$ e $X'$ segni casuali indipendenti.

1. Dimostra che $X + X'$ appartiene a $\operatorname{subG}(2)$.
2. Dimostra che $X + X = 2X$ ha $\operatorname{E} e^{t \cdot 2X} = \cosh 2t$, e che $\cosh 2t > e^{t^2}$ per $t \ne 0$ sufficientemente piccolo. Concludi che $2X$ non appartiene a $\operatorname{subG}(2)$.
3. Qual è il più piccolo parametro di varianza di $2X$?
:::

::: exercise exr:jll-signs-mean {level=2}
Sia $R$ una matrice $k \times d$ di segni casuali indipendenti, e sia $x \in \mathbb{R}^d$. Dimostra che $\operatorname{E} \lVert Rx \rVert^2 / k = \lVert x \rVert^2$ e che
$$ \operatorname{Var} \frac{\lVert Rx \rVert^2}{k} = \frac{2}{k} \Big( \lVert x \rVert^4 - \sum_{j=1}^d x_j^4 \Big) . $$
Confronta questo con la varianza gaussiana dell'@exr:jll-mean-variance. Per quali $x$ una proiezione di segni conserva esattamente $\lVert x \rVert^2$?
:::

::: exercise exr:jll-inner-products {level=2}
Sia $f$ un'applicazione lineare con $(1 - \varepsilon) \lVert v \rVert^2 \le \lVert f(v) \rVert^2 \le (1 + \varepsilon) \lVert v \rVert^2$ per $v = x + y$ e $v = x - y$. Usa l'identità $4 x^{\mathsf T} y = \lVert x + y \rVert^2 - \lVert x - y \rVert^2$ per dimostrare che
$$ \lvert f(x)^{\mathsf T} f(y) - x^{\mathsf T} y \rvert \le \frac{\varepsilon}{2} \big( \lVert x \rVert^2 + \lVert y \rVert^2 \big) . $$
A quale insieme di punti bisogna applicare il @thm:jll-lemma affinché l'applicazione conservi tutti i prodotti scalari $x_i^{\mathsf T} x_j$ di $n$ vettori unitari entro $\varepsilon$?
:::

::: exercise exr:jll-lean-mgf {level=2 lean=true}
In Lean con Mathlib, `gaussianReal μ v` è la legge normale su $\mathbb{R}$ con media $\mu$ e varianza $v \ge 0$. Il termine `mgf id P t` è la funzione generatrice dei momenti della legge $P$ in $t$. Dimostra la @prop:mgf-normal in questa forma, e poi il caso della legge normale standard, che è la parte 1 della @prop:jll-gaussian-bounded con uguaglianza. Usa il lemma `mgf_id_gaussianReal` di Mathlib.

```lean
import Mathlib.Probability.Distributions.Gaussian.Real

open ProbabilityTheory

theorem jll_mgf_normal (μ : ℝ) (v : NNReal) (t : ℝ) :
    mgf id (gaussianReal μ v) t = Real.exp (μ * t + v * t ^ 2 / 2) := by
  sorry

theorem jll_mgf_std_normal (t : ℝ) :
    mgf id (gaussianReal 0 1) t = Real.exp (t ^ 2 / 2) := by
  sorry
```
:::

::: lean exr:jll-lean-mgf
:::

::: exercise exr:jll-chi-best {level=3}
Sia $Q \sim \chi^2(k)$ e $0 < \varepsilon < 1$.

1. Dimostra che la funzione $\lambda \mapsto e^{-\lambda (1 + \varepsilon) k} (1 - 2\lambda)^{-k/2}$ su $(0, \frac12)$ è minima in $\lambda = \varepsilon / (2(1 + \varepsilon))$. Quindi l'@eq:jll-chi-upper è la stima migliore che il metodo di Chernoff dà.
2. Fai lo stesso per la coda inferiore, e dimostra che la stima migliore è $\exp\big( \frac{k}{2} (\varepsilon + \ln(1 - \varepsilon)) \big)$.
3. Dimostra che la stima per la coda inferiore è la più piccola delle due, e spiega perché il termine cubico nell'@eq:jll-chi-tail viene dalla coda superiore.
:::

::: exercise exr:jll-beta {level=3}
Sia $\beta > 0$ e $k \ge (4 + 2\beta) \ln n / (\varepsilon^2/2 - \varepsilon^3/3)$. Modifica la dimostrazione del @thm:jll-lemma per mostrare che la proiezione casuale gaussiana soddisfa l'@eq:jll-keep per tutte le coppie con probabilità almeno $1 - n^{-\beta}$. Quante righe servono così per le bitmap con $\varepsilon = 0.5$ e $\beta = 1$?
:::

::: exercise exr:jll-net-lower {level=3}
Una $\rho$-rete della palla unitaria $B$ di $\mathbb{R}^d$ è un insieme finito $T \subseteq B$ tale che ogni $y \in B$ abbia un certo $t \in T$ con $\lVert y - t \rVert < \rho$.

1. Confronta i volumi per dimostrare che ogni $\rho$-rete di $B$ ha almeno $\rho^{-d}$ punti.
2. Modifica la dimostrazione del @thm:jll-net per mostrare che $B$ ammette una $\rho$-rete con al più $(1 + 2/\rho)^d$ punti.
3. Concludi che, per un $\rho < 1$ fisso, la dimensione minima di una $\rho$-rete di $B$ cresce esponenzialmente in $d$.
:::

::: exercise exr:jll-sketch-coefficients {level=3}
Nel contesto del @thm:jll-sketch, sia $\hat r = X \hat b - y$.

1. Dimostra che $X(\tilde b - \hat b)$ è ortogonale a $\hat r$, e che $\lVert X \tilde b - y \rVert^2 = \lVert X (\tilde b - \hat b) \rVert^2 + \lVert \hat r \rVert^2$.
2. Deduci che $\lVert X (\tilde b - \hat b) \rVert^2 \le \frac{2\varepsilon}{1 - \varepsilon} \lVert \hat r \rVert^2$.
3. Usa il valore singolare minimo di $X$ per maggiorare $\lVert \tilde b - \hat b \rVert$. Perché i coefficienti possono allontanarsi molto quando $X$ è mal condizionato, anche quando il residuo è quasi il minimo?
:::

::: exercise exr:jll-random-subspace {level=4 source=dasgupta2003}
Johnson e Lindenstrauss proiettarono su un sottospazio casuale. Prendi un vettore unitario fisso e un sottospazio casuale uniforme di dimensione $k$. Per simmetria, il quadrato della lunghezza della proiezione ortogonale del vettore sul sottospazio ha la stessa legge di $L = y_1^2 + \dots + y_k^2$, dove $y = g / \lVert g \rVert$ e $g \in \mathbb{R}^d$ ha componenti normali standard indipendenti. Prendi questo fatto come noto.

1. Dimostra che $L = Q_1 / (Q_1 + Q_2)$, dove $Q_1 \sim \chi^2(k)$ e $Q_2 \sim \chi^2(d - k)$ sono indipendenti, e che $\operatorname{E} L = k/d$.
2. Sia $0 < a < 1$. Dimostra che $Q_1 \le (1 + a) k$ e $Q_1 + Q_2 \ge (1 - a) d$ insieme danno $L \le \frac{1 + a}{1 - a} \cdot \frac{k}{d}$.
3. Scegli $a$ con $\frac{1 + a}{1 - a} = 1 + \varepsilon$, e usa il @thm:jll-chi-squared per maggiorare $P\big( L > (1 + \varepsilon) k/d \big)$. Tratta la coda inferiore nello stesso modo.
4. Deduci una versione del @thm:jll-lemma per l'applicazione $x \mapsto \sqrt{d/k} \, Px$, dove $P$ è la proiezione ortogonale su un sottospazio casuale di dimensione $k$.
:::

::: exercise exr:jll-achlioptas {level=4 source=achlioptas2003}
Sia $r \in \mathbb{R}^d$ con componenti che sono segni casuali indipendenti, sia $g \in \mathbb{R}^d$ con componenti normali standard indipendenti, e sia $\lVert x \rVert = 1$. Sia $Y = (r^{\mathsf T} x)^2$.

1. Sviluppa $(r^{\mathsf T} x)^{2q}$ e $(g^{\mathsf T} x)^{2q}$ con il teorema multinomiale. Usa $\operatorname{E} r_j^{2a} = 1 \le \operatorname{E} g_j^{2a}$ e il fatto che i momenti dispari sono nulli per dimostrare che $\operatorname{E} Y^q \le \operatorname{E} (g^{\mathsf T} x)^{2q}$ per ogni $q \ge 1$.
2. Deduci che $\operatorname{E} e^{tY} \le (1 - 2t)^{-1/2}$ per $0 \le t < \frac12$. Concludi che la coda superiore del @thm:jll-chi-squared vale per $\lVert Rx \rVert^2$, dove $R$ è una matrice di segni $k \times d$.
3. Dimostra che $\operatorname{E} Y = 1$ e $\operatorname{E} Y^2 \le 3$. Usa $e^{-u} \le 1 - u + u^2/2$ per $u \ge 0$ per dimostrare che $P(\lVert Rx \rVert^2 \le (1 - \varepsilon) k) \le \big( e^{\lambda (1 - \varepsilon)} (1 - \lambda + \frac32 \lambda^2) \big)^k$ per ogni $\lambda > 0$.
4. Achlioptas dimostra che la scelta $\lambda = \varepsilon / (2(1 + \varepsilon))$ rende questo al più $e^{-k(\varepsilon^2/2 - \varepsilon^3/3)/2}$. Prendi questo fatto come noto, e dimostra la @prop:jll-signs per i segni.
:::

::: exercise exr:jll-bitmaps-draws {level=2 compute=true}
Ripeti la @fig:jll-distortion per 20 matrici gaussiane e 20 matrici di segni con semi diversi, con $k = 40, 80, \dots, 400$. Per ogni $k$ e per ogni tipo, traccia la distorsione minima, mediana e massima delle 20 estrazioni, con la curva del @thm:jll-lemma. C'è un'estrazione con 360 righe che ha una distorsione superiore a 0.5? Un tipo di matrice è migliore dell'altro?
:::

## Approfondimenti

- Il lemma vale per $n$ punti qualsiasi in qualsiasi dimensione, ma sulle bitmap le componenti principali conservano meglio le distanze. Quando sceglieresti un'applicazione che ignora i dati invece di una che li usa?
- Una proiezione casuale dà una risposta diversa per ogni seme. È accettabile in una relazione un risultato che dipende da un'estrazione casuale, e che cosa dovrebbe dire la relazione a proposito dell'estrazione?
- Il numero di righe del lemma è molto più grande di quello che serve alle bitmap. È utile una garanzia per l'insieme di punti peggiore quando i dati sono lontani dal caso peggiore?
