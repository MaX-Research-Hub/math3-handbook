---
title: Esercizi
source: content/C5-data-analysis/08-mixture-models/exercises.md
source_hash: "50d33313"
translator: agent
reviewed_by: ""
---

::: exercise exr:gmm-resp-hand {level=1}
La mistura $\frac12 \mathcal{N}(0, 1) + \frac12 \mathcal{N}(2, 1)$ sulla retta ha un punto in $x = 1.5$. Trova le sue due responsabilità. Dimostra che per questa mistura $\gamma_1(x) = 1 / (1 + e^{2x - 2})$.
:::

::: exercise exr:gmm-density-hand {level=1}
Trova il valore in $x = 1$ della densità di $0.3 \, \mathcal{N}(0, 1) + 0.7 \, \mathcal{N}(3, 4)$, dove 4 è la varianza. Quale componente ha la responsabilità maggiore per questo punto?
:::

::: exercise exr:gmm-params-hand {level=1}
Conta i parametri liberi di una mistura gaussiana con $k$ componenti in $p$ dimensioni quando le covarianze sono (a) piene, (b) diagonali, (c) della forma $\sigma_j^2 I$, e (d) piene e uguali per tutte le componenti. Valuta ciascun conteggio per $k = 3$ e $p = 4$, il caso dei pinguini.
:::

::: exercise exr:gmm-one-normal-bounded {level=2}
Il difetto del @thm:gmm-unbounded richiede due componenti. Siano $x_1, \dots, x_n \in \mathbb{R}^p$ con media $\bar x$ e covarianza $S$ con divisore $n$.

1. Usa il @thm:gmm-m-step con $k = 1$ per dimostrare che quando $S$ è definita positiva, la log-verosimiglianza di una legge normale è al più $-\frac{n}{2} \big( \log\det(2\pi S) + p \big)$.
2. Dimostra che quando i punti giacciono su un iperpiano, questa log-verosimiglianza non è limitata superiormente.
:::

::: exercise exr:gmm-elbo-kl {level=2}
Sia $Z$ di legge $q$ e poni $Y = f(x, Z; \theta) / q(Z)$. Dimostra la disuguaglianza $F(q, \theta) \le \ell(\theta)$ della @prop:gmm-elbo con la disuguaglianza di Jensen (@thm:jensen) applicata a $\log Y$. Che cos'altro richiede questa via per il caso di uguaglianza?
:::

::: exercise exr:gmm-label-switching {level=2}
1. Sulla retta, mostra che i parametri $(\pi, \mu, \sigma^2)$ e $(1 - \pi, \mu, \sigma^2)$ danno la stessa densità per ogni $\pi$. Il modello con $k = 2$ è identificabile in questi parametri?
2. Sia $\theta$ un adattamento con $k = 2$ e $\sigma$ lo scambio delle etichette. Mostra che la media di $\theta$ e $\theta^\sigma$, presa elemento per elemento, dà una mistura di due componenti uguali. Per l'adattamento dei tempi di attesa nella @sec:gmm-opening, trova la media e la varianza di questa componente, e spiega perché fare la media tra adattamenti di esecuzioni diverse richiede attenzione.
:::

::: exercise exr:gmm-weights-lagrange {level=2}
Ricava i pesi dell'@eq:gmm-m-step con un [[lagrange-multiplier|moltiplicatore di Lagrange]]. Massimizza $\sum_j N_j \log \pi_j$ sotto il vincolo $\sum_j \pi_j = 1$, ignora i vincoli $\pi_j \ge 0$, e poi verifica che siano soddisfatti. Perché la dimostrazione del @thm:gmm-m-step, che usa $\log u \le u - 1$, non richiede una verifica del secondo ordine?
:::

::: exercise exr:gmm-fisher {level=3}
Supponi che $\theta$ vari in un sottoinsieme aperto di $\mathbb{R}^d$ e sia $f(x, z; \theta)$ derivabile rispetto a $\theta$.

1. Dimostra l'identità di Fisher: il gradiente di $\ell$ in $\theta'$ è uguale al gradiente di $Q(\cdot \mid \theta')$ in $\theta'$.
2. Deduci che se $\theta'$ massimizza $Q(\cdot \mid \theta')$, allora $\theta'$ è un punto critico di $\ell$.
3. Un passo EM generalizzato esegue un passo di gradiente $\theta_{t+1} = \theta_t + s \nabla_\theta Q(\theta_t \mid \theta_t)$. Che cos'è questo passo in termini di $\ell$?
:::

::: exercise exr:gmm-m-step-calculus {level=3}
1. Ricava l'@eq:gmm-m-step ponendo a 0 il gradiente dell'@eq:gmm-q-mixture. Usa $\partial \log\det\Sigma / \partial \Sigma = \Sigma^{-1}$ e scrivi il termine di traccia come funzione di $P = \Sigma^{-1}$.
2. Sia $S$ semidefinita positiva con autovettori $U$ e autovalori $\lambda_l$, e sia $\varepsilon > 0$. Mostra che $\Sigma_\varepsilon = U \operatorname{diag}(\max(\lambda_l, \varepsilon)) U^{\mathsf T}$ minimizza $g(\Sigma) = \log\det\Sigma + \operatorname{tr}(\Sigma^{-1} S)$ sulle $\Sigma$ con tutti gli autovalori almeno $\varepsilon$. Suggerimento: in termini di $P = \Sigma^{-1}$, $g$ è una funzione convessa, e il vincolo è $P \preceq \varepsilon^{-1} I$.
:::

::: exercise exr:gmm-hard-unequal {level=3}
Prendi la mistura con $\Sigma_j = \sigma^2 I$ e pesi fissi $\pi_1, \dots, \pi_k > 0$, non tutti uguali.

1. Mostra che la parte 1 del @thm:gmm-hard-limit vale ancora: i pesi non contano nel limite $\sigma \to 0$.
2. Per $k = 2$ e un $\sigma$ fisso, mostra che $\gamma_1(x) = \frac12$ su un iperpiano perpendicolare a $\mu_2 - \mu_1$. Trova quanto dista dal punto medio delle due medie e verso quale media si sposta.
:::

::: exercise exr:gmm-missing-factor {level=3}
Nel contesto del @thm:gmm-missing-normal, scrivi la densità dei dati osservati come $\prod_{i} f(x_i) \prod_{i \in O} f(y_i \mid x_i)$, dove $f(x_i)$ è la densità normale di $x_i$ e $f(y_i \mid x_i)$ quella condizionale. Usa i parametri $\mu_x$, $\sigma_{xx}$, $\alpha = \mu_y - \beta\mu_x$, $\beta$ e $\tau^2$.

1. Mostra che i due prodotti hanno parametri separati, e massimizza ciascuno.
2. Deduci che il limite di EM nel @thm:gmm-missing-normal è la stima di massima verosimiglianza.
3. Per Auto MPG, trova $\hat\mu_y$ e la correlazione tra potenza e peso in questa stima.
:::

::: exercise exr:gmm-dlr-rate {level=4 source=dempster1977}
Sia $M$ la mappa EM, $\theta_{t+1} = M(\theta_t)$, con un punto fisso $\theta^*$ nell'interno dove tutte le funzioni sono derivabili due volte. Siano $I_c = -\nabla^2_\theta Q(\theta^* \mid \theta^*)$ e $I_o = -\nabla^2 \ell(\theta^*)$, entrambe definite positive. Mostra che la derivata di $M$ in $\theta^*$ è $J = I - I_c^{-1} I_o$, e che i suoi autovalori appartengono a $[0, 1)$. Interpreta $I_c - I_o$ come l'informazione che le variabili latenti nascondono.
:::

::: exercise exr:gmm-wu {level=4 source=wu1983}
Dimostra il @thm:gmm-wu. Prima mostra che la mappa del passo M è chiusa: se $\theta_t \to \bar\theta$ e $\theta_{t+1} \to \tilde\theta$ lungo una sottosuccessione, allora $\tilde\theta$ massimizza $Q(\cdot \mid \bar\theta)$. Poi usa il @thm:gmm-em-ascent e l'@exr:gmm-fisher.
:::

::: exercise exr:gmm-bic-faithful {level=2 compute=true}
Adatta misture gaussiane con $k = 1, \dots, 5$ alle 221 eruzioni misurate dell'Old Faithful, ciascuna la migliore di 20 esecuzioni da `NewRng(1)` del pacchetto `cluster`, con la soglia minima $10^{-6}$. Stampa $\ell_k$ e il BIC, e i pesi e le medie per $k = 3$ e $k = 4$. Quale componente dell'adattamento con $k = 2$ si divide quando $k$ cresce a 3?
:::

::: exercise exr:gmm-waits-bic {level=2 compute=true}
Ripeti l'@exr:gmm-bic-faithful per i 299 tempi di attesa sulla retta, con $k = 1, \dots, 4$ e la regola dell'@alg:gmm-bic. Quale $k$ ha il BIC minore? Stampa i pesi, le medie e le varianze delle esecuzioni che la regola scarta a $k = 4$, e spiegale con il @thm:gmm-unbounded. Poi riesegui EM da una di queste esecuzioni con la soglia minima $10^{-7}$, e confronta il suo BIC con quello minore.
:::

::: exercise exr:gmm-penguins-doubt {level=2 compute=true}
Adatta la mistura con $k = 3$ ai pinguini standardizzati come nella @sec:gmm-hard, la migliore di 20 esecuzioni con `NewRng(1)`. Stampa gli 8 uccelli con responsabilità massima inferiore a 0.9, con la loro specie e le loro responsabilità. Poi esegui il k-means con $k = 3$ come nel Capitolo 7 e stampa l'indice di Rand aggiustato tra i due clustering.
:::

::: exercise exr:gmm-auto-rate {level=3 compute=true}
Per Auto MPG, con $x$ il peso e $y$ la potenza in cavalli, forma le matrici $A$ e $C$ della dimostrazione del @thm:gmm-missing-normal. Stampa $J = A^{-1} C$ e i suoi autovalori, e confrontali con $m / n$. Esegui l'@alg:gmm-em-missing dall'imputazione della media e stampa l'errore su $\beta$ dopo ogni passo e i rapporti tra errori successivi.
:::

::: exercise exr:gmm-lean-log {level=2 lean=true}
In Lean con Mathlib, dimostra $\log x \le x - 1$ per $x > 0$, la disuguaglianza alla base della disuguaglianza di Gibbs e del passo M. Mathlib la contiene come `Real.log_le_sub_one_of_pos`. Dai anche una dimostrazione da $y + 1 \le e^y$, che è `Real.add_one_le_exp`, con $y = \log x$.

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic.Linarith

theorem gmm_log_le_sub_one (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 := by
  sorry
```
:::

::: lean exr:gmm-lean-log
:::

## Approfondimenti

- Il BIC sceglie quattro componenti per l'Old Faithful. Riferiresti a un geologo quattro tipi di eruzione?
- La verosimiglianza di una mistura gaussiana non è limitata, eppure EM dà adattamenti sensati. È il principio di massima verosimiglianza il colpevole, o il modello usato per dati arrotondati?
- In un'indagine manca il 30 per cento delle risposte a una domanda. Quando ti fideresti della stima EM?
