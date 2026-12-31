---
title: Esercizi
source: content/P1-probability/10-laws-of-large-numbers/exercises.md
source_hash: "d57330b0"
translator: agent
reviewed_by: ""
---

::: exercise exr:lln-sample-size {level=1}
Usa la disuguaglianza di Chebyshev, nella forma del @thm:weak-law, per trovare in ogni caso una dimensione del campione $n$.

1. Un dado è equilibrato. Quanti lanci servono perché la media dei lanci sia entro $0.1$ da $3.5$ con probabilità almeno $0.95$?
2. Una moneta mostra testa con probabilità incognita $p$. Quanti lanci servono perché la frequenza di testa sia entro $0.01$ da $p$ con probabilità almeno $0.9$, per ogni $p$?
3. Una macchina riempie bottiglie con una media di 500 ml e una deviazione standard di 2 ml. Quante bottiglie servono perché il contenuto medio sia entro $0.5$ ml da 500 ml con probabilità almeno $0.99$?
:::

::: exercise exr:lln-weak-law-examples {level=1}
Siano $X_1, X_2, \ldots$ i.i.d. Per ogni legge, stabilisci se il @thm:weak-law si applica e, in caso affermativo, trova il limite di $\overline{X}_n$.

1. Poisson con media $3$ (@def:poisson).
2. Esponenziale di parametro $2$ (@def:exponential-law).
3. Uniforme su $\{-1, 0, 1\}$.
4. La legge di Cauchy (@def:cauchy-law).
5. La densità $\frac{3}{2} x^{-5/2}$ su $[1, \infty)$. Qui la media è finita e la varianza è infinita. Quale risultato della @sec:lln-weak-law si applica?
:::

::: exercise exr:lln-modes-examples {level=1}
Sia $U$ uniforme su $[0, 1]$. Per ogni successione, stabilisci se converge in probabilità, quasi certamente e in distribuzione, e trova il limite.

1. $X_n = \frac{U}{n}$.
2. $X_n = U^n$.
3. $X_n = n \, \mathbf{1}_{\{U \le 1/n\}}$. Calcola inoltre $\mathbb{E}[X_n]$. $\mathbb{E}[X_n]$ tende alla media del limite?
4. $X_n = (-1)^n U$.
:::

::: exercise exr:lln-chernoff-binomial {level=2}
Sia $S_n$ binomiale con parametri $n$ e $p$, e sia $p < a < 1$.

1. Usa il @thm:chernoff-bound con la funzione generatrice dei momenti $(1 - p + pe^t)^n$ per dimostrare che $\mathbb{P}(S_n \ge an) \le e^{-n D(a \| p)}$, dove $D(a \| p) = a \ln\frac ap + (1 - a) \ln\frac{1 - a}{1 - p}$.
2. Dimostra che $D(a \| p) > 0$ e che $D(a \| p) \ge 2(a - p)^2$. Confronta con il @thm:hoeffding.
3. Per $n = 100$, $p = 0.1$ e $a = 0.2$, calcola la maggiorazione di Chernoff, la maggiorazione di Chebyshev per $\mathbb{P}(|S_n - 10| \ge 10)$ e il valore esatto $0.0020$.
:::

::: exercise exr:lln-chernoff-poisson {level=2}
Sia $X$ una variabile di Poisson con media $\lambda$, per cui $\mathbb{E}[e^{tX}] = e^{\lambda(e^t - 1)}$.

1. Per $a > \lambda$, dimostra che $\mathbb{P}(X \ge a) \le e^{-\lambda} \left( \frac{e\lambda}{a} \right)^a$.
2. Calcola la maggiorazione per $\lambda = 2$ e $a = 6$, e confronta con il valore esatto $0.0166$ e con la disuguaglianza di Markov.
:::

::: exercise exr:lln-chernoff-normal {level=2}
Sia $Z$ una normale standard, con $\mathbb{E}[e^{tZ}] = e^{t^2/2}$ (@prop:mgf-normal).

1. Dimostra che $\mathbb{P}(Z \ge a) \le e^{-a^2/2}$ per $a > 0$.
2. Per $a = 3$, confronta la maggiorazione $0.0111$ con il valore esatto $0.00135$ e con la maggiorazione di Chebyshev per $\mathbb{P}(|Z| \ge 3)$.
3. Siano $Z_1, \ldots, Z_n$ i.i.d. normali standard. Maggiora $\mathbb{P}(\overline{Z}_n \ge \varepsilon)$ con lo stesso metodo.
:::

::: exercise exr:lln-typewriter {level=2}
Dimostra completamente le affermazioni dell'@ex:lln-typewriter.

1. Scrivi ogni $n \ge 1$ come $n + 1 = 2^k + j$ con $k \ge 1$ e $0 \le j < 2^k$. Dimostra che il pezzo numero $n$ è $[\frac{j}{2^k}, \frac{j + 1}{2^k}]$, che $\mathbb{P}(X_n \ne 0) = 2^{-k}$ e che $X_n \to 0$ in probabilità.
2. Dimostra che per ogni $\omega \in [0, 1]$ e ogni $k \ge 1$, esiste un $n$ con $2^k \le n + 1 < 2^{k+1}$ tale che $X_n(\omega) = 1$. Concludi che $X_n(\omega)$ non converge per nessun $\omega$.
3. Trova una sottosuccessione $n_1 < n_2 < \cdots$ con $X_{n_k} \to 0$ quasi certamente.
:::

::: exercise exr:lln-subsequence {level=2}
Sia $X_n \to X$ in probabilità. Dimostra che esiste una sottosuccessione $n_1 < n_2 < \cdots$ con $X_{n_k} \to X$ quasi certamente. Scegli $n_k$ tale che $\mathbb{P}(|X_{n_k} - X| > 2^{-k}) \le 2^{-k}$ e usa il @thm:borel-cantelli-first.
:::

::: exercise exr:lln-constant-limit {level=2}
Sia $c$ un numero e sia $X_n \to c$ in distribuzione. Dimostra che $X_n \to c$ in probabilità. Quindi, quando il limite è una costante, i due tipi di convergenza coincidono, mentre questo non succede nell'@ex:lln-flip.
:::

::: exercise exr:lln-uncorrelated {level=2}
Siano $X_1, X_2, \ldots$ con la stessa media $\mu$ e varianze al più $\sigma^2$, e sia $\operatorname{Cov}(X_i, X_j) = 0$ per $i \ne j$ (@def:covariance).

1. Dimostra che $\operatorname{Var}(S_n) \le n\sigma^2$ e che $\overline{X}_n \to \mu$ in probabilità.
2. Siano $Y_1, Y_2, \ldots$ i.i.d. con $\mathbb{P}(Y_i = 1) = \mathbb{P}(Y_i = -1) = \frac12$. Definisci la successione $X_1, X_2, \ldots$ come $Y_1, Y_2, Y_1 Y_2, Y_3, Y_4, Y_3 Y_4, \ldots$, a blocchi di tre. Dimostra che le $X_n$ sono a due a due non correlate ma non indipendenti, e trova il limite di $\overline{X}_n$.
3. Ora supponi soltanto che $\operatorname{Cov}(X_i, X_j) \le c^{|i - j|}$ per una costante $0 \le c < 1$. Dimostra che la legge debole vale comunque.
:::

::: exercise exr:lln-hoeffding-poll {level=2}
Un sondaggio interroga $n$ persone, scelte in modo indipendente, e chiede se sono d'accordo con un progetto. Sia $p$ la vera frazione di sostenitori.

1. Trova $n$ tale che la frazione del sondaggio sia entro $0.02$ da $p$ con probabilità almeno $0.99$, usando la disuguaglianza di Chebyshev e il @thm:hoeffding.
2. Il sondaggio usa $n = 2500$ e trova la frazione $0.52$. Trova l'intervallo di Hoeffding con rischio $\delta = 0.05$. Puoi affermare che la maggior parte delle persone è d'accordo?
3. Un giornale fa 20 sondaggi di questo tipo all'anno, ognuno con rischio $0.05$. Usa la disuguaglianza di Boole per maggiorare la probabilità che qualche intervallo nel corso dell'anno non contenga il proprio $p$.
:::

::: exercise exr:lln-hoeffding-sum {level=2}
Un negozio arrotonda 100 fatture all'euro più vicino. Gli errori di arrotondamento sono indipendenti e uniformi su $[-0.5, 0.5]$. Sia $S$ l'errore totale.

1. Usa la prima forma del @thm:hoeffding per maggiorare $\mathbb{P}(|S| \ge 10)$ e $\mathbb{P}(|S| \ge 20)$.
2. Maggiora le stesse probabilità con la disuguaglianza di Chebyshev. La varianza della legge uniforme su $[-0.5, 0.5]$ è $\frac{1}{12}$.
3. Quale maggiorazione è migliore per 10 euro e quale per 20 euro? Spiega quali informazioni usa ogni disuguaglianza.
:::

::: exercise exr:lln-monte-carlo-ball {level=2 compute=true}
Questo esercizio usa il pacchetto `examples/P1/montecarlo`.

1. La palla unitaria in $\mathbb{R}^{10}$ ha volume $\frac{\pi^5}{120} \approx 2.550$. Scrivi un programma che generi $n$ punti uniformi nel cubo $[-1, 1]^{10}$ e conti i punti nella palla. Dai la stima del volume, $1024$ volte la frazione, con una barra d'errore di Hoeffding con rischio $\delta = 0.05$, per $n = 10^4, 10^5, 10^6$.
2. La frazione è circa $0.0025$. Spiega perché la barra d'errore è grande rispetto al volume. Confrontala con la barra d'errore $1.96 \cdot 1024 \cdot \sqrt{\hat p (1 - \hat p)/n}$ del Capitolo 11.
3. Esegui `Pi` del pacchetto 1000 volte con $n = 1000$ e $\delta = 0.1$. Conta quanti intervalli contengono $\pi$ e confronta con la garanzia.
:::

::: exercise exr:lln-lean-strong-law {level=2 lean=true}
In Mathlib, `ProbabilityTheory.strong_law_ae_real` è la legge forte per variabili reali. Le sue condizioni sono: `X 0` è integrabile, le `X i` sono indipendenti a due a due e ogni `X i` ha la legge di `X 0` (`ProbabilityTheory.IdentDistrib`). Completa la dimostrazione.

```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : ℕ → Ω → ℝ) (hint : Integrable (X 0) P)
    (hindep : Pairwise fun i j => IndepFun (X i) (X j) P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ range n, X i ω) / n) atTop (𝓝 P[X 0]) := by
  sorry
```

Spiega poi a parole come `MeasureTheory.tendstoInMeasure_of_tendsto_ae` trasforma questo risultato nella legge debole. Il teorema di Mathlib richiede soltanto l'indipendenza a due a due. Confronta con il @thm:strong-law.
:::

::: lean exr:lln-lean-strong-law
:::

::: exercise exr:lln-strong-law-details {level=3}
Siano $Y_1, Y_2, \ldots$ i.i.d. con $\mathbb{E}[Y_i] = 0$, $\mathbb{E}[Y_i^2] = \sigma^2$ e $\mathbb{E}[Y_i^4] = K < \infty$, e sia $T_n = Y_1 + \cdots + Y_n$.

1. Dimostra esattamente che $\mathbb{E}[T_n^4] = nK + 3n(n - 1)\sigma^4$.
2. Verifica la formula per $n = 2$ e $Y_i = \pm 1$ con probabilità $\frac12$ ognuna, elencando i quattro esiti.
3. Una legge forte che richiede solo un secondo momento, lungo i quadrati: dimostra che $\overline{X}_{k^2} \to \mu$ quasi certamente quando le $X_i$ sono i.i.d. con varianza finita. Usa la disuguaglianza di Chebyshev e il @lem:lln-fast-convergence.
4. Ora supponi inoltre $0 \le X_i \le 1$. Per $k^2 \le n < (k + 1)^2$, dimostra che $\frac{k^2}{n} \overline{X}_{k^2} \le \overline{X}_n \le \frac{(k + 1)^2}{n} \overline{X}_{(k+1)^2}$. Concludi che $\overline{X}_n \to \mu$ quasi certamente.
:::

::: exercise exr:lln-bernstein-lipschitz {level=3}
Sia $f : [0, 1] \to \mathbb{R}$ tale che $|f(s) - f(t)| \le L |s - t|$ per ogni $s, t$.

1. Usa l'@eq:lln-bernstein-mean e la disuguaglianza di Jensen per dimostrare che $|B_n f(x) - f(x)| \le L \sqrt{\frac{x(1 - x)}{n}} \le \frac{L}{2\sqrt n}$.
2. Supponi che $f$ abbia una derivata seconda continua. Dimostra che $|B_n f(x) - f(x)| \le \frac{\lVert f'' \rVert}{8n}$, dove $\lVert f'' \rVert$ è il valore massimo di $|f''|$ su $[0, 1]$.
3. Confronta con gli errori della @fig:lln-bernstein e con l'@exr:fs-bernstein-lipschitz di N1.
:::

::: exercise exr:lln-truncation {level=4 source=khinchin1929}
Legge debole di Khinchin: siano $X_1, X_2, \ldots$ i.i.d. con $\mathbb{E}[|X_1|] < \infty$ e media $\mu$. Allora $\overline{X}_n \to \mu$ in probabilità, senza alcuna condizione sulla varianza [@khinchin1929].

1. Per $n \ge 1$ e $i \le n$, poni $Y_{n,i} = X_i \mathbf{1}_{\{|X_i| \le \varepsilon^3 n\}}$. Dimostra che $\mathbb{P}(Y_{n,i} \ne X_i \text{ per qualche } i \le n) \le n \, \mathbb{P}(|X_1| > \varepsilon^3 n)$ e che questa tende a 0. Usa $n \mathbb{P}(|X_1| > cn) \le \frac1c \mathbb{E}[|X_1| \mathbf{1}_{\{|X_1| > cn\}}]$.
2. Dimostra che $\mathbb{E}[Y_{n,1}] \to \mu$.
3. Dimostra che $\operatorname{Var}(Y_{n,1}) \le \mathbb{E}[Y_{n,1}^2] \le \varepsilon^3 n \, \mathbb{E}[|X_1|]$.
4. Applica la disuguaglianza di Chebyshev a $\frac1n \sum_{i \le n} Y_{n,i}$ e concludi la dimostrazione.
:::

::: exercise exr:lln-borel-normal {level=4 source=borel1909}
Un numero $x \in [0, 1)$ è normale in base $b$ quando ogni blocco di $k$ cifre ha frequenza limite $b^{-k}$ nella sua espansione in base $b$. Nel 1909 Émile Borel dimostrò che quasi ogni numero è normale in ogni base [@borel1909].

1. Sia $U$ uniforme su $[0, 1)$, con cifre $D_1, D_2, \ldots$ in base 10. Dimostra che le cifre sono i.i.d. e uniformi su $\{0, \ldots, 9\}$, come nel @thm:cp-coin-tossing.
2. Usa il @cor:lln-frequency per dimostrare che ogni cifra ha frequenza limite $\frac{1}{10}$, quasi certamente.
3. Per un blocco di $k$ cifre, gli eventi «il blocco inizia in posizione $i$» non sono indipendenti. Dividi le posizioni $i$ in $k$ classi secondo $i \bmod k$ e applica la legge forte in ogni classe.
4. Le basi, i blocchi e le lunghezze sono numerabili. Concludi, con il @thm:union-bound, che quasi ogni numero è normale in ogni base. Indica un numero che non è normale in base 10.
:::

## Parliamone

- Spiega a qualcuno la differenza tra «la frequenza di testa è vicina a $\frac12$ dopo molti lanci» e «dopo molte teste, la croce diventa più probabile». Quale delle due è la legge dei grandi numeri?
- Discuti con un compagno: un assicuratore e un casinò si affidano tutti e due alla legge dei grandi numeri. Che cosa devono fare i loro clienti perché funzioni? Che cosa può andare storto quando i rischi sono dipendenti, come in un'alluvione?
- Spiega a qualcuno che non conosce la probabilità perché un sondaggio su 2000 persone può descrivere un paese di 100 milioni di abitanti. La dimensione del paese conta?
- Trova un'affermazione nei media che usa una media di molti casi. Usa la disuguaglianza di Hoeffding per stabilire quanto grande deve essere il campione perché l'affermazione sia credibile.
- Piccolo progetto: stima $\pi$ lanciando chicchi di riso su un quadrato con un quarto di cerchio disegnato al suo interno. Conta i chicchi, calcola una barra d'errore e discuti se i lanci sono indipendenti e uniformi.
