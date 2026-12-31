---
title: Esercizi
source: content/P1-probability/13-simulation/exercises.md
source_hash: "5269f35c"
translator: agent
reviewed_by: ""
---

::: exercise exr:sim-inverse-practice {level=1}
Trova la funzione quantile $F^{-1}$ e il campione per $u = 0.25$ con la trasformazione inversa per ogni legge.

1. La densità $f(x) = 2x$ su $[0, 1]$.
2. La legge di Cauchy, con $F(x) = \frac12 + \frac1\pi \arctan x$ su $\mathbb{R}$.
3. La legge logistica, con $F(x) = 1 / (1 + e^{-x})$ su $\mathbb{R}$.
:::

::: exercise exr:sim-lcg-hand {level=1}
Esegui il generatore $x_{k+1} = a x_k \bmod 7$ dal seme 1, prima con $a = 3$ e poi con $a = 2$. Trova il periodo in ogni caso. Che cosa succede dal seme 0? Quali moltiplicatori $a$ in $\{1, \dots, 6\}$ danno il periodo 6?
:::

::: exercise exr:sim-discrete-order {level=1}
Una legge su $\{1, 2, 3, 4\}$ ha $p(k) = k / 10$.

1. Trova il valore estratto con il metodo della tabella della @sec:sim-discrete per $U = 0.35$ e $U = 0.72$.
2. Trova il numero medio di confronti della ricerca lineare quando i valori sono testati nell'ordine 1, 2, 3, 4, e quando sono testati nell'ordine 4, 3, 2, 1.
:::

::: exercise exr:sim-sample-size {level=1}
Una simulazione stima una probabilità $p$ vicina a $0.3$. Quanti campioni servono per un intervallo di confidenza al 95% di semilarghezza $0.005$? Quanti ne servono per ogni $p$? Come cambia il numero quando la semilarghezza si dimezza?
:::

::: exercise exr:sim-chi-squared-hand {level=1}
Un campionatore della legge $(0.5, 0.3, 0.2)$ su $\{0, 1, 2\}$ dà le frequenze $(540, 280, 180)$ in 1000 estrazioni. Calcola $X^2$ della @def:sim-chi-squared. Il test rifiuta la legge al livello $0.05$?
:::

::: exercise exr:sim-alias-hand {level=2}
Costruisci la tabella dell'alias della legge $\left(\frac12, \frac13, \frac1{12}, \frac1{12}\right)$ su $\{0, 1, 2, 3\}$ con l'@alg:alias-method, prendendo l'ultimo elemento di ogni elenco come fa il codice Go. Verifica con l'@eq:sim-alias-law che la tabella dà la legge.
:::

::: exercise exr:sim-integral-transform {level=2}
Dimostra la parte 2 del @thm:inverse-transform. Per $0 < u < 1$ poni $y = F^{-1}(u)$. Dimostra che $F(y) = u$ e che $\{F(X) \ge u\} = \{X \ge y\}$, e concludi che $\mathbb{P}(F(X) \le u) = u$.
:::

::: exercise exr:sim-antithetic-square {level=2}
Stima $\int_0^1 u^2 \, du = \frac13$ con $2n$ numeri uniformi.

1. Trova la varianza dello stimatore semplice.
2. Trova la varianza dello stimatore antitetico con $n$ coppie, e il rapporto tra i due.
3. Ripeti per $h(u) = (u - \frac12)^2$. Perché la @prop:sim-antithetic non aiuta qui?
:::

::: exercise exr:sim-metropolis-hand {level=2}
Poni $\pi(i) \propto i$ su $\{1, 2, 3, 4\}$. La proposta si sposta a $i - 1$ o $i + 1$ con probabilità $\frac12$ ognuna, e una proposta fuori da $\{1, 2, 3, 4\}$ viene rifiutata. Scrivi la matrice di transizione dell'@alg:metropolis. Verifica il bilancio dettagliato, e spiega perché la catena converge a $\pi$.
:::

::: exercise exr:sim-ks-free {level=2}
Dimostra la @prop:sim-ks-free. Scrivi $X_k = F^{-1}(U_k)$ con $U_k$ uniformi indipendenti (@thm:inverse-transform), mostra che $F_n(x) = G_n(F(x))$ e che l'estremo superiore sui valori di $F$ è l'estremo superiore su $[0, 1]$.
:::

::: exercise exr:sim-lean {level=2 lean=true}
In Mathlib, `volume` su `ℝ` è la misura di Lebesgue, e il numero uniforme $U$ è un punto di `Set.Ioc 0 1` rispetto a `volume`. Dimostra il passo del @thm:inverse-transform che richiede la misura: se $G$ soddisfa la regola di scambio $G(u) \le x \iff u \le F(x)$ su $(0, 1]$ e $F \le 1$, allora l'insieme dove $G(U) \le x$ ha misura $F(x)$.

```lean
open MeasureTheory Set

example (F G : ℝ → ℝ) (hF : ∀ x, F x ≤ 1)
    (hG : ∀ u ∈ Ioc (0 : ℝ) 1, ∀ x, G u ≤ x ↔ u ≤ F x) (x : ℝ) :
    volume {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = ENNReal.ofReal (F x) := by
  sorry
```
:::

::: lean exr:sim-lean
:::

::: exercise exr:sim-envelope-compute {level=2 compute=true}
Usa la funzione `Reject` di `examples/P1/sampling` per campionare $\operatorname{Beta}(2, 4)$ con la proposta uniforme, una volta con la costante corretta $M = 2.109375$ e una volta con $M = 1.5$, che viola l'@eq:sim-envelope vicino alla moda. Estrai $10^5$ campioni in ogni caso e confronta le medie e le distanze $D_n$ con la soglia $1.36 / \sqrt n$. Quale legge estrae il secondo campionatore?
:::

::: exercise exr:sim-metropolis-compute {level=2 compute=true}
Esegui la catena di Metropolis di `examples/P1/sampling` sulle due gobbe dell'@ex:sim-two-humps con $w = 0.5$ e $w = 2.5$, per $2 \cdot 10^5$ passi. Scarta 1000 passi, e confronta l'errore standard ingenuo con l'errore di `BatchMeans` con 20 blocchi. Un'esecuzione di $n$ stati correlati vale $n_{\text{eff}} = n \, (\text{errore ingenuo} / \text{errore a blocchi})^2$ campioni indipendenti. Calcola $n_{\text{eff}}$ per tutti e due i valori del passo.
:::

::: exercise exr:sim-rejection-general {level=3}
Dimostra due estensioni del @thm:rejection-correct.

1. Leggi discrete: siano $p$ e $q$ leggi su un insieme numerabile con $p(x) \le M q(x)$ per ogni $x$. Accetta la proposta $Y \sim q$ quando $V M q(Y) \le p(Y)$, con $V$ uniforme. Dimostra che l'uscita ha legge $p$ e che il tasso di accettazione è $\frac1M$.
2. Densità non normalizzate: sia $\tilde f = c f$ con una costante incognita $c > 0$, e $\tilde f \le \tilde M g$. Accetta quando $V \tilde M g(Y) \le \tilde f(Y)$. Dimostra che l'uscita ha densità $f$, e trova il tasso di accettazione.
:::

::: exercise exr:sim-box-muller-full {level=3}
Dimostra il @thm:box-muller. Scrivi la trasformazione inversa $(z_1, z_2) \mapsto (u_1, u_2)$ con $u_1 = e^{-(z_1^2 + z_2^2)/2}$ e $u_2 = \theta / (2\pi)$, dove $\theta \in [0, 2\pi)$ è l'angolo di $(z_1, z_2)$. Calcola il determinante jacobiano, e ottieni la densità di $(Z_1, Z_2)$ con il @thm:jd-change-of-variables.
:::

::: exercise exr:sim-polar-method {level=3}
Nell'@ex:sim-polar-method, siano $(V_1, V_2)$ uniformi nel disco unitario senza il centro, e poni $V_1 = \sqrt S \cos \Theta$, $V_2 = \sqrt S \sin \Theta$.

1. Dimostra che $S$ è uniforme su $(0, 1)$, che $\Theta$ è uniforme su $[0, 2\pi)$, e che sono indipendenti.
2. Concludi con il @thm:box-muller che il metodo polare restituisce due numeri normali standard indipendenti.
3. Dimostra che il numero medio di coppie uniformi per coppia in uscita è $\frac4\pi$.
:::

::: exercise exr:sim-control-optimal {level=3}
Dimostra l'@eq:sim-control. Poi poni $h(u) = e^u$ e $c(u) = u$ con $U$ uniforme su $(0, 1)$. Calcola $b^*$ e $\rho_{hc}^2$, e verifica l'affermazione che il controllo elimina il 98% della varianza.
:::

::: exercise exr:sim-antithetic-monotone {level=3}
Sia $h$ monotona con $\mathbb{E}[h(U)^2] < \infty$. Dimostra che $\operatorname{Cov}(h(U), h(1 - U)) \le 0$, l'ultima affermazione della @prop:sim-antithetic. Prendi una copia indipendente $V$ di $U$, e esamina il segno di $\big( h(U) - h(V) \big) \big( h(1 - U) - h(1 - V) \big)$.
:::

::: exercise exr:sim-hastings {level=3}
Sia $\pi > 0$ una legge su un insieme finito e $Q$ una matrice di transizione con $Q(i, j) > 0$ esattamente quando $Q(j, i) > 0$. Da $i$, proponi $j$ con probabilità $Q(i, j)$ e accettalo con probabilità
$$ a(i, j) = \min\Big( 1, \frac{\pi(j) \, Q(j, i)}{\pi(i) \, Q(i, j)} \Big) . $$
Dimostra che la catena soddisfa il bilancio dettagliato rispetto a $\pi$, così che $\pi$ è stazionaria per la @prop:detailed-balance-stationary. Dimostra che l'algoritmo richiede $\pi$ solo a meno di una costante.
:::

::: exercise exr:sim-importance {level=3}
Campionamento per importanza. Siano $f$ e $g$ densità con $g > 0$ dove $h f \ne 0$, e siano $Y_1, \dots, Y_n$ indipendenti con densità $g$.

1. Dimostra che $\hat\theta = \frac1n \sum_k h(Y_k) f(Y_k) / g(Y_k)$ è uno stimatore non distorto di $\theta = \mathbb{E}_f[h(X)]$, e trova la sua varianza.
2. Per $h \ge 0$ e $\theta > 0$, dimostra che $g = h f / \theta$ dà varianza 0. Perché un programma non può usare questa $g$?
3. Poni $p = \mathbb{P}(Z > 4) \approx 3.167 \cdot 10^{-5}$ per $Z \sim \mathcal N(0, 1)$. Con $g$ densità di $\mathcal N(4, 1)$, dimostra che il peso è $f(y) / g(y) = e^{8 - 4y}$. Dimostra che la varianza di un termine è $e^{16} (1 - \Phi(8)) - p^2$. Confronta il numero di campioni per un errore relativo del 10% con lo stimatore semplice.
:::

::: exercise exr:sim-alias-split {level=3}
Dimostra che l'@alg:alias-method termina con una tabella corretta, e che al più $n - 1$ colonne hanno un alias diverso dal proprio valore. Suggerimento: dimostra che le altezze delle colonne non ancora completate hanno sempre somma uguale al loro numero.
:::

::: exercise exr:sim-randu-planes {level=4}
Questo esercizio studia RANDU, $x_{k+1} = 65539 \, x_k \bmod 2^{31}$, dopo Marsaglia [@marsaglia1968].

1. Deriva l'@eq:sim-randu-planes, e dimostra che ogni $c$ è uno tra $-5, \dots, 9$.
2. Dimostra che la distanza tra due piani vicini $9x - 6y + z = c$ è $1 / \sqrt{118}$.
3. Per $U_0, U_1, U_2$ uniformi indipendenti, la somma $S = 9 U_0 - 6 U_1 + U_2$ ha densità $f_S$. Spiega perché la frazione delle terne RANDU sul piano $c$ dovrebbe essere vicina a $f_S(c)$. Calcola $f_S(-5)$ e $f_S(2)$, e confrontale con le frequenze 9356 e 111655 su $10^6$ terne della @sec:sim-testing.
4. Marsaglia dimostrò che le terne di qualsiasi generatore congruenziale lineare con modulo $m$ stanno su al più $(6m)^{1/3}$ piani paralleli. Calcola questo numero per $m = 2^{31}$ e confrontala con 15.
:::
