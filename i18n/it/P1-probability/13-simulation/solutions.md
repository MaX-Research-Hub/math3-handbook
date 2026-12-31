---
title: Soluzioni
source: content/P1-probability/13-simulation/solutions.md
source_hash: "659abd36"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sim-generators
1. Da 0 gli stati sono $0, 1, 6, 7, 4, 5, 2, 3$ e poi di nuovo 0. Quindi il periodo è 8, il periodo completo per il modulo 8.
2. Il generatore ha al massimo $2^{32} \approx 4.3 \cdot 10^9$ stati, quindi il suo periodo è al massimo questo numero per la @prop:sim-period. Poi la successione si ripete e il resto dell'esecuzione copia l'inizio. I campioni non sono indipendenti e le barre d'errore sono false.
3. Un seme fisso rende un'esecuzione riproducibile: un errore si può ripetere e trovare. Un seme fisso non dimostra che il codice funziona per altri semi, e un test che passa con un solo seme può passare per fortuna.
:::

::: answer chk:sim-inverse
1. $F(x) = x^3$ su $[0, 1]$, quindi $F^{-1}(u) = u^{1/3}$ e $0.125^{1/3} = 0.5$.
2. $F^{-1}(u) = u^{1/n}$, quindi $X = U^{1/n}$ ha la legge del massimo.
3. La funzione di ripartizione del dado è $F(x) = \lfloor x \rfloor / 6$ per $0 \le x \le 6$. Quindi $F^{-1}(u) = \min\{k : k/6 \ge u\} = \lceil 6u \rceil$. Per $u$ che non è un multiplo di $\frac16$, $\lceil 6u \rceil = \lfloor 6u \rfloor + 1$. Questi multipli hanno probabilità 0, quindi $X = F^{-1}(U)$ con probabilità 1. Per $U = 0$, che `Float64` può restituire, il programma dà 1, un valore del dado.
:::

::: answer chk:sim-discrete
1. Le somme parziali sono $0.1$, $0.3$ e $1$. Quindi $U = 0.05$ dà 0, $U = 0.25$ dà 1 e $U = 0.95$ dà 2. Il valore $k$ richiede $k + 1$ confronti e la media è $1 \cdot 0.1 + 2 \cdot 0.2 + 3 \cdot 0.7 = 2.6$.
2. La colonna 0 dà 0. La colonna 1 dà 1 con probabilità $0.6$ e 0 con probabilità $0.4$. La colonna 2 dà 2 con probabilità $0.3$ e 1 con probabilità $0.7$. Ogni colonna ha probabilità $\frac13$, quindi la legge è $\left(\frac{1.4}{3}, \frac{1.3}{3}, \frac{0.3}{3}\right) = \left(\frac{7}{15}, \frac{13}{30}, \frac{1}{10}\right) \approx (0.4667, 0.4333, 0.1)$.
3. Ogni passo della costruzione completa una colonna bassa con un pezzo preso da una colonna alta. Poi la colonna non viene più toccata. Quindi ogni colonna contiene il proprio valore e al più un alias.
:::

::: answer chk:sim-rejection
1. Il tasso di accettazione è $\frac1M = 0.4$, quindi $M = 2.5$. Il numero di tentativi $N$ è geometrico e $\mathbb{P}(N > 3) = 0.6^3 = 0.216$.
2. $f(x) = 6x(1 - x)$ ha valore massimo $\frac32$ in $x = \frac12$, quindi il miglior $M$ è $1.5$.
3. Dove $f(Y) \ge 1$, il test $V \le f(Y)$ accetta sempre, quindi l'uscita ha densità proporzionale a $\min(f, 1)$ e non a $f$. L'inviluppo deve soddisfare $f \le M g$, come nell'@eq:sim-envelope.
:::

::: answer chk:sim-normal
1. $R = \sqrt{-2 \ln e^{-2}} = 2$ e l'angolo è $2\pi \cdot \frac14 = \frac\pi2$. Quindi $(Z_1, Z_2) = (2 \cos \frac\pi2, 2 \sin \frac\pi2) = (0, 2)$.
2. $X = 5 + 2Z$, poiché la varianza 4 è il quadrato della deviazione standard 2 (per il @thm:normal-affine).
3. Il tasso di accettazione è l'area del disco diviso l'area del quadrato, $\frac\pi4 \approx 0.785$. Quindi una frazione $1 - \frac\pi4 \approx 0.215$ viene rifiutata.
:::

::: answer chk:sim-monte-carlo
1. L'errore standard è $2 / \sqrt{10^4} = 0.02$ e l'intervallo è $3.2 \pm 1.96 \cdot 0.02 = [3.161, 3.239]$. Una semilarghezza di $0.01$ richiede $n = (1.96 \cdot 2 / 0.01)^2 = 392^2 = 153664$ campioni.
2. La media della coppia è $A = \frac12 (\sqrt U + \sqrt{1 - U})$. La funzione $\sqrt u$ è crescente, quindi $\rho \le 0$ per la @prop:sim-antithetic, e $\operatorname{Var}(A) \le \frac{\sigma^2}{2}$, la varianza con due campioni indipendenti. Numericamente, $\sigma^2 = \frac12 - \frac49 = \frac1{18}$ e $\operatorname{Cov}(\sqrt U, \sqrt{1 - U}) = \frac\pi8 - \frac49 \approx -0.0517$, quindi $\rho \approx -0.93$. La coppia antitetica è circa 14 volte migliore di due campioni indipendenti.
3. Anche il 98%. Il controllo $1 - u$ è una funzione affine di $u$, quindi la sua correlazione con $e^U$ ha la stessa grandezza e il segno opposto, e $v(b^*) = \sigma^2 (1 - \rho^2)$ nell'@eq:sim-control dipende solo da $\rho^2$. Il valore migliore $b^*$ cambia segno.
:::

::: answer chk:sim-metropolis
1. Da $i$ a $j$: $\min(1, 0.04 / 0.1) = 0.4$. Da $j$ a $i$: $\min(1, 0.1 / 0.04) = 1$.
2. L'algoritmo usa $\pi$ solo attraverso il rapporto $\pi(j) / \pi(i)$, e la costante si semplifica in questo rapporto.
3. Non sempre. Un tasso di accettazione elevato significa di solito passi piccoli, e una catena con passi piccoli si muove lentamente nello spazio. La catena con $w = 0.5$ nell'@ex:sim-two-humps accetta il 91.5% delle sue proposte e ha la media peggiore.
:::

::: answer chk:sim-testing
1. $E_i = 100$, e $X^2 = (100 + 100 + 0 + 25 + 25 + 0) / 100 = 2.5$. Con $k - 1 = 5$ gradi di libertà il punto al 95% è $11.07$, quindi il test non rifiuta il dado equilibrato.
2. $D_{400} > 1.36 / \sqrt{400} = 0.068$.
3. I punti soddisfano $x_{(k)} \approx 3 + 2 z_k$, dove $z_k$ sono i quantili della normale. Quindi il campione sembra un campione di $3 + 2Z$, cioè di $\mathcal N(3, 4)$, con media 3 e deviazione standard 2.
:::

## Esercizi

::: solution exr:sim-inverse-practice
1. $F(x) = x^2$, quindi $F^{-1}(u) = \sqrt u$, e $u = 0.25$ dà $0.5$.
2. Risolvi $u = \frac12 + \frac1\pi \arctan x$: $F^{-1}(u) = \tan\big(\pi (u - \frac12)\big)$, e $u = 0.25$ dà $\tan(-\frac\pi4) = -1$.
3. Risolvi $u = 1 / (1 + e^{-x})$: $e^{-x} = (1 - u)/u$, quindi $F^{-1}(u) = \ln \frac{u}{1 - u}$, e $u = 0.25$ dà $\ln \frac13 \approx -1.0986$.
:::

::: solution exr:sim-lcg-hand
Con $a = 3$ gli stati sono $1, 3, 2, 6, 4, 5, 1$, quindi il periodo è 6. Con $a = 2$ sono $1, 2, 4, 1$ e il periodo è 3. Dal seme 0 il generatore resta in 0, con periodo 1. Poiché $x_k = a^k x_0 \bmod 7$, il periodo da un seme $x_0 \ne 0$ è il più piccolo $k \ge 1$ tale che $a^k \equiv 1 \pmod 7$. Le potenze danno i periodi 1, 3, 6, 3, 6, 2 per $a = 1, \dots, 6$. Quindi $a = 3$ e $a = 5$ danno il periodo 6. Sono le radici primitive modulo 7.
:::

::: solution exr:sim-discrete-order
1. Le somme parziali sono $0.1, 0.3, 0.6, 1$. Quindi $U = 0.35$ dà 3 e $U = 0.72$ dà 4.
2. Nell'ordine 1, 2, 3, 4 il valore $k$ richiede $k$ confronti e la media è $\sum_k k \cdot \frac{k}{10} = \frac{1 + 4 + 9 + 16}{10} = 3$. Nell'ordine 4, 3, 2, 1 il valore 4 richiede un confronto, 3 ne richiede due, e così via, e la media è $1 \cdot 0.4 + 2 \cdot 0.3 + 3 \cdot 0.2 + 4 \cdot 0.1 = 2$. Il secondo ordine dà valori diversi per alcuni $U$, ma la stessa legge. Una ricerca nell'ordine di probabilità decrescente è la più veloce.
:::

::: solution exr:sim-sample-size
La semilarghezza è $1.96 \sqrt{p(1 - p)/n}$. Per $p = 0.3$ e la semilarghezza $0.005$, si ha $n = 1.96^2 \cdot 0.21 / 0.005^2 \approx 32270$. Poiché $p(1 - p) \le \frac14$, il numero $n = 1.96^2 \cdot 0.25 / 0.005^2 = 38416$ è sufficiente per ogni $p$. Dimezzare la semilarghezza richiede quattro volte più campioni.
:::

::: solution exr:sim-chi-squared-hand
I valori attesi sono $(500, 300, 200)$ e
$$ X^2 = \frac{40^2}{500} + \frac{20^2}{300} + \frac{20^2}{200} = 3.2 + 1.33 + 2 = 6.53 . $$
Con $k - 1 = 2$ gradi di libertà il punto al 95% è $5.99$. Quindi il test rifiuta la legge al livello $0.05$.
:::

::: solution exr:sim-alias-hand
Le altezze sono $h = \left(2, \frac43, \frac13, \frac13\right)$, con Small $= [2, 3]$ e Large $= [0, 1]$.

1. $s = 3$, $l = 1$: $\mathrm{Prob}(3) = \frac13$, $\mathrm{Alias}(3) = 1$, e $h(1) = \frac43 - \frac23 = \frac23$. La colonna 1 passa a Small $= [2, 1]$.
2. $s = 1$, $l = 0$: $\mathrm{Prob}(1) = \frac23$, $\mathrm{Alias}(1) = 0$, e $h(0) = 2 - \frac13 = \frac53$.
3. $s = 2$, $l = 0$: $\mathrm{Prob}(2) = \frac13$, $\mathrm{Alias}(2) = 0$, e $h(0) = \frac53 - \frac23 = 1$. La colonna 0 resta in Large.
4. Small è vuota, quindi $\mathrm{Prob}(0) = 1$ e $\mathrm{Alias}(0) = 0$.

La tabella è $\mathrm{Prob} = \left(1, \frac23, \frac13, \frac13\right)$ e $\mathrm{Alias} = (0, 0, 0, 1)$. Per l'@eq:sim-alias-law, il valore 0 ottiene $\frac14 \left(1 + \frac13 + \frac23\right) = \frac12$ dalle colonne 0, 1 e 2. Il valore 1 ottiene $\frac14 \left(\frac23 + \frac23\right) = \frac13$ dalle colonne 1 e 3. I valori 2 e 3 ottengono ognuno $\frac14 \cdot \frac13 = \frac1{12}$.
:::

::: solution exr:sim-integral-transform
Supponi $0 < u < 1$ e $y = F^{-1}(u)$. Mostriamo che $F(y) = u$. Per la regola di scambio con $x = y$, si ha $u \le F(y)$. Ogni $x < y$ soddisfa $F(x) < u$, di nuovo per la regola di scambio. Poiché $F$ è continua, $F(y) = \lim_{x \uparrow y} F(x) \le u$. Quindi $F(y) = u$.

Ora la regola di scambio dà $\{F(X) \ge u\} = \{X \ge y\}$. Quindi
$$ \mathbb{P}(F(X) \ge u) = 1 - \mathbb{P}(X < y) = 1 - F(y) = 1 - u , $$
dove $\mathbb{P}(X < y) = \mathbb{P}(X \le y) = F(y)$ perché $F$ non ha salti in $y$. Quindi $\mathbb{P}(F(X) < u) = u$ per ogni $u \in (0, 1)$. Gli eventi $\{F(X) < u + \frac1n\}$ decrescono a $\{F(X) \le u\}$, quindi $\mathbb{P}(F(X) \le u) = \lim_n (u + \frac1n) = u$ per la continuità della probabilità (@thm:continuity-of-probability). Per $u$ vicino a 1 usa il limite da sinistra, e $F(X) \in [0, 1]$ con $\mathbb{P}(F(X) = 0) = \mathbb{P}(F(X) = 1) = 0$ dalla stessa formula. Questa è la funzione di ripartizione della legge uniforme su $(0, 1)$.
:::

::: solution exr:sim-antithetic-square
1. $\operatorname{Var}(U^2) = \frac15 - \frac19 = \frac4{45}$, quindi la media semplice di $2n$ campioni ha varianza $\frac{4}{45 \cdot 2n} = \frac{2}{45 n}$.
2. La media della coppia è $A = \frac12 \big(U^2 + (1 - U)^2\big) = U^2 - U + \frac12$. Allora $\operatorname{Var}(A) = \mathbb{E}[(U^2 - U)^2] - \left(\frac13 - \frac12\right)^2 = \frac1{30} - \frac1{36} = \frac1{180}$. Con $n$ coppie la varianza è $\frac1{180 n}$, otto volte più piccola di $\frac{2}{45 n} = \frac{8}{180 n}$.
3. Per $h(u) = (u - \frac12)^2$ si ha $h(1 - U) = h(U)$, quindi $\rho = 1$ e $\operatorname{Var}(A) = \sigma^2 = \frac1{80} - \frac1{144} = \frac1{180}$. Due campioni indipendenti danno $\frac{\sigma^2}{2} = \frac1{360}$, quindi le coppie antitetiche sono due volte peggiori. La funzione non è monotona e la @prop:sim-antithetic non si applica.
:::

::: solution exr:sim-metropolis-hand
I rapporti sono $\pi(j)/\pi(i) = j/i$. Da 1 il passo verso 2 viene accettato, mentre quello verso 0 viene rifiutato. La matrice è
$$ P = \begin{pmatrix} \frac12 & \frac12 & 0 & 0 \\ \frac14 & \frac14 & \frac12 & 0 \\ 0 & \frac13 & \frac16 & \frac12 \\ 0 & 0 & \frac38 & \frac58 \end{pmatrix} . $$
Per esempio $P(3, 2) = \frac12 \cdot \frac23$ e $P(4, 3) = \frac12 \cdot \frac34$. Con $\pi = \frac1{10}(1, 2, 3, 4)$: $\pi(1) P(1, 2) = \frac1{20} = \pi(2) P(2, 1)$, $\pi(2) P(2, 3) = \frac1{10} = \pi(3) P(3, 2)$, e $\pi(3) P(3, 4) = \frac3{20} = \pi(4) P(4, 3)$. Quindi $\pi$ è stazionaria per la @prop:detailed-balance-stationary. La catena è irriducibile e $P(1, 1) > 0$, quindi è aperiodica, e converge a $\pi$ per il @thm:markov-convergence.
:::

::: solution exr:sim-ks-free
La legge di $D_n$ dipende solo dalla legge congiunta di $X_1, \dots, X_n$. Per il @thm:inverse-transform possiamo prendere $X_k = F^{-1}(U_k)$ con $U_1, \dots, U_n$ indipendenti e uniformi. Per la regola di scambio, $X_k \le x$ esattamente quando $U_k \le F(x)$. Quindi $F_n(x) = G_n(F(x))$ per ogni $x$, e
$$ D_n = \sup_{x} \big| G_n(F(x)) - F(x) \big| = \sup_{t \in F(\mathbb{R})} |G_n(t) - t| . $$
Poiché $F$ è continua con limiti 0 e 1, i suoi valori $F(\mathbb{R})$ contengono l'intervallo $(0, 1)$ per il teorema dei valori intermedi, e appartengono a $[0, 1]$. Con probabilità 1 nessun $U_k$ vale 0 o 1, quindi $G_n(t) - t$ è 0 in $t = 0$ e $t = 1$ ed è continua in quei punti dall'interno dell'intervallo. Così l'estremo superiore su $F(\mathbb{R})$ coincide con l'estremo superiore su $[0, 1]$.
:::

::: solution exr:sim-lean
L'insieme è l'intervallo $(0, F(x)]$. La regola di scambio trasforma $G(u) \le x$ in $u \le F(x)$, e $F(x) \le 1$ rende la condizione $u \le 1$ automatica. Poi `Real.volume_Ioc` ne dà la lunghezza.

```lean
open MeasureTheory Set

example (F G : ℝ → ℝ) (hF : ∀ x, F x ≤ 1)
    (hG : ∀ u ∈ Ioc (0 : ℝ) 1, ∀ x, G u ≤ x ↔ u ≤ F x) (x : ℝ) :
    volume {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = ENNReal.ofReal (F x) := by
  have h : {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = Ioc 0 (F x) := by
    ext u
    simp only [mem_setOf_eq, mem_Ioc]
    constructor
    · rintro ⟨⟨h0, h1⟩, hu⟩
      exact ⟨h0, (hG u ⟨h0, h1⟩ x).1 hu⟩
    · rintro ⟨h0, hu⟩
      exact ⟨⟨h0, hu.trans (hF x)⟩, (hG u ⟨h0, hu.trans (hF x)⟩ x).2 hu⟩
  rw [h, Real.volume_Ioc, sub_zero]
```

Se $F(x) \le 0$, l'intervallo è vuoto e `ENNReal.ofReal (F x)` vale 0, quindi la dimostrazione non richiede un caso a parte.
:::

::: solution exr:sim-envelope-compute
Il test `TestWrongEnvelope` del pacchetto estrae $10^5$ campioni per ogni costante. La soglia è $1.36 / \sqrt{10^5} = 0.00430$.

| $M$ | media | $D_n$ |
|---:|---:|---:|
| $2.109375$ | $0.3332$ | $0.00211$ |
| $1.5$ | $0.3440$ | $0.04600$ |

Il campionatore corretto passa il test, mentre quello sbagliato supera la soglia di dieci volte. Con $M = 1.5$ il campionatore accetta $Y$ con probabilità $\min(1, f(Y)/1.5)$, quindi estrae una densità proporzionale a $\min(f(x), 1.5)$ su $[0, 1]$. Questa legge ha meno massa vicino alla moda $\frac14$ e la sua media è maggiore di $\frac13$.
:::

::: solution exr:sim-metropolis-compute
Il test `TestMetropolisErrorBars` mantiene $n = 199000$ stati. L'errore standard ingenuo è $0.0050$ per tutte e due le ampiezze del passo, perché dipende solo dalla dispersione della legge e da $n$. Gli errori standard a blocchi sono $0.0957$ per $w = 0.5$ e $0.0250$ per $w = 2.5$. Quindi
$$ n_{\text{eff}} \approx 199000 \cdot \Big(\frac{0.0050}{0.0957}\Big)^2 \approx 540 , \qquad n_{\text{eff}} \approx 199000 \cdot \Big(\frac{0.0050}{0.0250}\Big)^2 \approx 7960 . $$
La catena lenta vale circa 540 campioni indipendenti, quella migliore circa 8000. Tutti e due sono molto meno di 199000 stati.
:::

::: solution exr:sim-rejection-general
1. Per ogni $x$ con $q(x) > 0$, $\mathbb{P}(Y = x, \text{accetta}) = q(x) \cdot \frac{p(x)}{M q(x)} = \frac{p(x)}{M}$. Dove $q(x) = 0$, anche $p(x) = 0$. La somma su $x$ è $\frac1M$, il tasso di accettazione. Dato l'accettazione, il valore è $x$ con probabilità $p(x)$. I tentativi sono indipendenti, quindi l'uscita ha legge $p$, come nella dimostrazione del @thm:rejection-correct.
2. Dividi per $c$: $f \le (\tilde M / c) g$, e il test $V \tilde M g(Y) \le \tilde f(Y)$ è il test $V (\tilde M / c) g(Y) \le f(Y)$. Quindi questo è il campionatore del @thm:rejection-correct con $M = \tilde M / c$. L'uscita ha densità $f$, e il tasso di accettazione è $c / \tilde M = \int \tilde f / \tilde M$.
:::

::: solution exr:sim-box-muller-full
La trasformazione $T(u_1, u_2) = (z_1, z_2)$ è una biiezione da $(0, 1)^2$ al piano senza la semiretta $\{z_2 = 0, z_1 \ge 0\}$, che ha probabilità 0. Sia $r^2 = z_1^2 + z_2^2$. L'inversa ha $u_1 = e^{-r^2/2}$ e $u_2 = \theta / (2\pi)$, con $\partial \theta / \partial z_1 = -z_2 / r^2$ e $\partial \theta / \partial z_2 = z_1 / r^2$. Quindi
$$ \det \frac{\partial(u_1, u_2)}{\partial(z_1, z_2)} = \frac{1}{2\pi} \det \begin{pmatrix} -z_1 e^{-r^2/2} & -z_2 e^{-r^2/2} \\ -z_2 / r^2 & z_1 / r^2 \end{pmatrix} = -\frac{1}{2\pi} e^{-r^2/2} . $$
La densità di $(U_1, U_2)$ è 1 sul quadrato. Per il @thm:jd-change-of-variables la densità di $(Z_1, Z_2)$ è $\frac{1}{2\pi} e^{-(z_1^2 + z_2^2)/2} = \varphi(z_1) \varphi(z_2)$. Quindi $Z_1$ e $Z_2$ sono indipendenti e normali standard per il @thm:independence-product-density.
:::

::: solution exr:sim-polar-method
1. Il punto è uniforme nel disco di area $\pi$. Per $0 < s \le 1$ e $0 \le t \le 2\pi$, l'insieme $\{S \le s, \Theta \le t\}$ è un settore di raggio $\sqrt s$ e angolo $t$, di area $\frac12 s t$. Quindi $\mathbb{P}(S \le s, \Theta \le t) = s \cdot \frac{t}{2\pi}$. Questo è il prodotto delle funzioni di ripartizione delle distribuzioni uniformi su $(0, 1)$ e su $[0, 2\pi)$, quindi $S$ e $\Theta$ sono indipendenti con queste distribuzioni.
2. $V_1 / \sqrt S = \cos \Theta$ e $V_2 / \sqrt S = \sin \Theta$. Quindi l'uscita è $\big(\sqrt{-2 \ln S} \cos \Theta, \sqrt{-2 \ln S} \sin \Theta\big)$, che è l'uscita del @thm:box-muller con $U_1 = S$ e $U_2 = \Theta / (2\pi)$. Questi sono indipendenti e uniformi, quindi i due numeri sono indipendenti e normali standard.
3. Una coppia viene accettata con probabilità $\frac{\pi}{4}$, il rapporto tra l'area del disco e l'area del quadrato $(-1, 1)^2$. Il centro ha probabilità 0. Il numero di coppie è geometrico con media $\frac4\pi \approx 1.27$.
:::

::: solution exr:sim-control-optimal
Lo stimatore usa $h(X) - b(c(X) - \mathbb{E}[c(X)])$, con media $\theta$. Per la @prop:jd-covariance-rules la sua varianza è $v(b) = \sigma^2 - 2b \operatorname{Cov}(h, c) + b^2 \operatorname{Var}(c)$. Questo è un polinomio di secondo grado in $b$ con coefficiente direttore positivo, e $v'(b) = 0$ per $b^* = \operatorname{Cov}(h, c) / \operatorname{Var}(c)$. Allora
$$ v(b^*) = \sigma^2 - \frac{\operatorname{Cov}(h, c)^2}{\operatorname{Var}(c)} = \sigma^2 \Big( 1 - \frac{\operatorname{Cov}(h, c)^2}{\sigma^2 \operatorname{Var}(c)} \Big) = \sigma^2 (1 - \rho_{hc}^2) . $$
Per $h(u) = e^u$ e $c(u) = u$: per integrazione per parti $\mathbb{E}[U e^U] = 1$, quindi $\operatorname{Cov}(e^U, U) = 1 - \frac{e - 1}{2} = \frac{3 - e}{2} \approx 0.14086$. Con $\operatorname{Var}(U) = \frac1{12}$, si ha $b^* = 6(3 - e) \approx 1.690$. Inoltre $\sigma^2 = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.24204$. Quindi $\rho_{hc}^2 = 0.14086^2 / (0.24204 / 12) \approx 0.984$ e il controllo elimina il 98.4% della varianza.
:::

::: solution exr:sim-antithetic-monotone
Sia $h$ crescente; il caso decrescente è identico con $-h$. Per ogni $u$ e $v$ in $(0, 1)$, i numeri $h(u) - h(v)$ e $h(1 - u) - h(1 - v)$ hanno segni opposti, oppure uno dei due è 0, perché $u \ge v$ implica $1 - u \le 1 - v$. Quindi
$$ \big( h(u) - h(v) \big) \big( h(1 - u) - h(1 - v) \big) \le 0 . $$
Poni $u = U$ e $v = V$ con $V$ una copia indipendente di $U$, e prendi i valori attesi. Sviluppa il prodotto. Le coppie $(U, 1 - U)$ e $(V, 1 - V)$ hanno la stessa legge e sono indipendenti, quindi i quattro termini danno
$$ 2 \, \mathbb{E}[h(U) h(1 - U)] - 2 \, \mathbb{E}[h(U)] \, \mathbb{E}[h(1 - V)] = 2 \operatorname{Cov}\big(h(U), h(1 - U)\big) \le 0 . $$
Quindi $\rho \le 0$.
:::

::: solution exr:sim-hastings
Per $j \ne i$ la catena passa da $i$ a $j$ con probabilità $P(i, j) = Q(i, j) \, a(i, j)$. Se $Q(i, j) = 0$, allora $Q(j, i) = 0$, e tutti e due i membri del bilancio dettagliato sono 0. Altrimenti
$$ \pi(i) P(i, j) = \min\big( \pi(i) Q(i, j), \ \pi(j) Q(j, i) \big) , $$
poiché $\pi(i) Q(i, j) \min(1, r) = \min(\pi(i) Q(i, j), \pi(i) Q(i, j) r)$ con $r = \pi(j) Q(j, i) / (\pi(i) Q(i, j))$. Il secondo membro non cambia quando $i$ e $j$ si scambiano di posto, quindi $\pi(i) P(i, j) = \pi(j) P(j, i)$. Per $j = i$ non c'è niente da verificare. Quindi $\pi$ è stazionaria per la @prop:detailed-balance-stationary. L'algoritmo usa $\pi$ solo nel rapporto $\pi(j) / \pi(i)$, dove un fattore costante si semplifica. Per una $Q$ simmetrica la regola è quella dell'@alg:metropolis.
:::

::: solution exr:sim-importance
1. $\mathbb{E}\big[h(Y) f(Y) / g(Y)\big] = \int h(y) \frac{f(y)}{g(y)} g(y) \, dy = \int h f = \theta$. Per il @thm:variance-of-sum,
$$ \operatorname{Var}(\hat\theta) = \frac1n \Big( \int \frac{h^2 f^2}{g} - \theta^2 \Big) . $$
2. Con $g = h f / \theta$, ogni termine è $h f / g = \theta$, una costante, e la varianza è 0. Un programma non può usare questa $g$, perché $g$ contiene il numero $\theta$, che non conosciamo.
3. $f(y) / g(y) = \exp\big(-\frac{y^2}{2} + \frac{(y - 4)^2}{2}\big) = e^{8 - 4y}$. Il secondo momento di un termine è $\mathbb{E}[\mathbf{1}_{Y > 4} e^{16 - 8Y}]$. Scrivi $Y = 4 + W$ con $W \sim \mathcal N(0, 1)$. Si ha $e^{-16} \mathbb{E}[e^{-8W} \mathbf{1}_{W > 0}] = e^{-16} e^{32} (1 - \Phi(8))$, poiché $e^{-8w} \varphi(w) = e^{32} \varphi(w + 8)$. Quindi la varianza di un termine è $e^{16}(1 - \Phi(8)) - p^2 \approx 4.52 \cdot 10^{-9}$ e la sua deviazione standard è $2.12 \, p$. Una semilarghezza relativa del 10% richiede $n = (1.96 \cdot 2.12 / 0.1)^2 \approx 1730$ campioni. Lo stimatore diretto richiede $n \approx 3.84 / (p \cdot 0.01) \approx 1.2 \cdot 10^7$, sette volte tanto. Il test `TestImportanceTail` conferma. Con $10^4$ campioni, il campionamento per importanza dà $3.206 \cdot 10^{-5}$ con errore standard relativo $0.022$. Il Monte Carlo diretto con $10^6$ campioni dà $3.4 \cdot 10^{-5}$ con errore standard relativo $0.18$.
:::

::: solution exr:sim-alias-split
Chiamiamo completa una colonna quando il passo 3 o il passo 5 ne fissa i valori. Dimostriamo che la somma delle altezze $h$ delle colonne non complete è uguale al loro numero. All'inizio la somma è $\sum n p(i) = n$. Il passo 3 completa $s$ e abbassa $h(l)$ di $1 - h(s)$, quindi la somma diminuisce di $h(s) + (1 - h(s)) = 1$ e il numero diminuisce di 1.

Il ciclo termina quando Small o Large è vuoto, dopo al massimo $n$ giri. Se Small è vuoto, tutte le altezze rimaste sono almeno 1 e la loro somma è il loro numero, quindi sono tutte uguali a 1. Se Large è vuoto, tutte sono minori di 1 e la loro somma è il loro numero: questo è possibile solo quando non resta nessuna colonna. Quindi il passo 5 assegna la probabilità 1 solo alle colonne di altezza 1.

Per la legge: il valore $j$ inizia con la massa $h_0(j) = n p(j)$. Ogni giro in cui $j$ è la colonna alta $l$ sposta la massa $1 - h(s)$ in cima alla colonna $s$, e $j$ mantiene il resto nella propria colonna. Così la massa totale di $j$ nella tabella resta $n p(j)$, e il campionatore assegna $j$ con probabilità $p(j)$, come afferma l'@eq:sim-alias-law.

In ogni giro la colonna $l$ resta in uno dei due elenchi. Quindi l'ultima $l$ viene completata nel passo 5, con il proprio valore come alias. Perciò almeno una colonna non ha un vero alias e al massimo $n - 1$ colonne vengono divise.
:::

::: solution exr:sim-randu-planes
1. La derivazione è nella @sec:sim-testing. Poiché $0 < u_k < 1$, la somma $9 u_k - 6 u_{k+1} + u_{k+2}$ sta strettamente tra $-6$ e $10$. Quindi $c \in \{-5, \dots, 9\}$.
2. Due piani paralleli $\mathbf{n} \cdot \mathbf{x} = c$ e $\mathbf{n} \cdot \mathbf{x} = c + 1$ distano $1 / |\mathbf{n}|$, con $\mathbf{n} = (9, -6, 1)$ e $|\mathbf{n}| = \sqrt{81 + 36 + 1} = \sqrt{118}$.
3. Il ciclo completo di RANDU distribuisce i suoi punti uniformemente su ogni piano, con la stessa densità. Quindi la quota del piano $c$ è proporzionale all'area del piano dentro il cubo. Per un punto uniforme del cubo, $f_S(c)$ è questa area divisa per $|\mathbf{n}|$, quindi le quote sono vicine a $f_S(c)$. La somma $A = 9 U_0 - 6 U_1$ ha una densità che cresce linearmente da 0 in $-6$ a $\frac19$ in 0, resta $\frac19$ fino a 3 e scende a 0 in 9. Allora $f_S(c) = \int_{c - 1}^{c} f_A$. Quindi $f_S(-5) = \int_{-6}^{-5} \frac{s + 6}{54} \, ds = \frac1{108} \approx 0.00926$ e $f_S(2) = \frac19 \approx 0.1111$. Il test ha trovato le quote $0.00936$ e $0.1117$.
4. $(6 \cdot 2^{31})^{1/3} \approx 2344$. RANDU usa 15 piani, molti meno di quanti ne permette la maggiorazione, quindi le distanze di $0.092$ tra i piani sono grandi. Un buon moltiplicatore per questo modulo colloca le terne su molti più piani, molto più vicini tra loro.
:::
