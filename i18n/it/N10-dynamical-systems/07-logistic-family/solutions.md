---
title: Soluzioni
source: content/N10-dynamical-systems/07-logistic-family/solutions.md
source_hash: "7363f3ba"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:logi-family
1. Il punto fisso $p_\mu$ è attrattivo per $1 < \mu \le 3$, con moltiplicatore in $(-1, 1)$ per $\mu < 3$ e per il @thm:logi-global a $\mu = 3$. Con $\mu = 1 + hr$ questo significa $0 < h \le 2/r$.
2. Per $\mu = 2.5$, $p_\mu = 0.6$ con moltiplicatore $2 - \mu = -0.5$. Per $\mu = 4$, $p_\mu = \frac34$ con moltiplicatore $-2$.
3. Su $I$ l'applicazione $f$ decresce, quindi le sue orbite passano da una parte all'altra di $p_\mu$, e il @lem:logi-monotone non si può usare. L'applicazione $f^2$ cresce su $I$, e il lemma si può usare.
:::

::: answer chk:logi-period-doubling
1. Il ciclo è $\{ \frac12, \frac{1 + \sqrt5}{4} \} = \{ 0.5, 0.809 \}$ e il suo moltiplicatore è $5 - (\sqrt5)^2 = 0$.
2. Il moltiplicatore è $5 - 6 = -1$. Il ciclo smette di essere attrattivo e accanto nasce un $4$-ciclo attrattivo.
3. Sì. Ogni $\mu > 3$ dà un $2$-ciclo, qui $\{ \frac37, \frac67 \}$, ma il suo moltiplicatore $-\frac54$ mostra che respinge.
:::

::: answer chk:logi-sharkovskii
1. $7 \triangleright 10 \triangleright 12 \triangleright 24 \triangleright 96 \triangleright 64 \triangleright 1$, poiché $10 = 2 \cdot 5$, $12 = 4 \cdot 3$, $24 = 8 \cdot 3$ e $96 = 32 \cdot 3$.
2. Qui $20 = 4 \cdot 5$. Impone $40 = 8 \cdot 5$, $28 = 4 \cdot 7$ e $16$. Non impone $3$ né $5$, che vengono prima.
3. No. $6 = 2 \cdot 3$ viene prima di $10 = 2 \cdot 5$, quindi un punto di periodo minimo $6$ ne impone uno di periodo minimo $10$.
:::

::: answer chk:logi-li-yorke
1. Poiché $3.835 > 1 + \sqrt8$, l'applicazione ha un $3$-ciclo e quindi ogni periodo. Solo il $3$-ciclo attira, per il @cor:logi-one-cycle.
2. No. La distanza $|f^n(x) - f^n(y)|$ vale $q_2 - q_1$ per ogni $n$, quindi il suo $\liminf$ è positivo.
3. Non necessariamente. L'ipotesi richiede un punto di periodo $3$, e un punto di periodo minimo $5$ non ne comporta uno (@exr:logi-period-five).
:::

::: answer chk:logi-schwarzian
1. Per $e^x$ tutte le derivate sono $e^x$ e $S f = 1 - \frac32 = -\frac12$. Per $x^3$ vale $S f = 6/(3x^2) - \frac32 (6x/(3x^2))^2 = 2/x^2 - 6/x^2 = -4/x^2$.
2. Negativo: usa due volte la @prop:logi-schwarzian-composition.
3. Il punto critico $\frac12$, e con esso i punti del ciclo.
:::

::: answer chk:logi-feigenbaum
1. $\mu_5 \approx \mu_4 + (\mu_4 - \mu_3)/\delta = 3.564407 + 0.020317/4.669 = 3.568758$. La tabella dà $3.568759$.
2. $\mu_\infty \approx s_3 + (s_3 - s_2)/(\delta - 1) = 3.5546409 + 0.0560792/3.6692 = 3.569925$, che è $2 \cdot 10^{-5}$ sotto il valore esatto.
3. Il moltiplicatore è $0$, per la @prop:logi-superstable. No: la stessa proposizione mostra che il ciclo di periodo $4$ è l'unico ciclo attrattivo.
:::

::: answer chk:logi-kneading
1. $RRR\ldots$ è maggiore: la parte comune $RR$ ha due lettere $R$, e $L < R$. $RLLL\ldots$ è maggiore: la parte comune $RLL$ ha una sola lettera $R$, quindi l'ordine delle quarte lettere si inverte.
2. La dimostrazione del @thm:logi-global mostra che $f_\mu$ manda $I = [\frac12, \frac{\mu}{4}]$ in se stesso, quindi $f_\mu^k(\frac12) \ge \frac12$ per ogni $k$. L'uguaglianza per qualche $k \ge 1$ metterebbe $\frac12$ su un ciclo che non è un punto fisso, poiché $f_\mu(\frac12) = \frac{\mu}{4} > \frac12$. Per $\mu \le 3$ tutte le orbite tendono a punti fissi, quindi non esiste un ciclo di questo tipo. Quindi ogni lettera è $R$.
3. $W_3 = RLRRRLR$ ha cinque lettere $R$, quindi $x = L$ e $W_4 = RLRRRLR\,L\,RLRRRLR$.
:::

## Esercizi

::: solution exr:logi-fixed-multipliers
1. Il moltiplicatore $2 - \mu$ si annulla per $\mu = 2$, dove $p_2 = \frac12$, e vale $-\frac12$ per $\mu = \frac52$.
2. I punti fissi di $f_\mu$ sono punti fissi di $f_\mu^2$, quindi $f_\mu(x) - x = -x (\mu x - \mu + 1)$ divide $f_\mu^2(x) - x$. Il calcolo dà
$$ f_\mu^2(x) - x = -x (\mu x - \mu + 1) \bigl( \mu^2 x^2 - \mu (\mu + 1) x + \mu + 1 \bigr) . $$
Per $\mu = 3$ il fattore quadratico è $9x^2 - 12x + 4 = (3x - 2)^2$ e $\mu x - \mu + 1 = 3x - 2$.
3. Per il teorema di Lagrange, $f_\mu(x) - p_\mu = f_\mu'(\xi)(x - p_\mu)$ con $\xi$ compreso tra $x$ e $p_\mu$. Vicino a $p_\mu$, $f_\mu'(\xi)$ è vicino a $2 - \mu$, quindi è positivo per $\mu < 2$ e negativo per $\mu > 2$. Nel primo caso $f_\mu(x) - p_\mu$ ha lo stesso segno di $x - p_\mu$, nel secondo il segno opposto. L'orbita resta vicina a $p_\mu$, poiché $p_\mu$ è attrattivo.
:::

::: solution exr:logi-seven-halves
1. $f(\frac37) = \frac72 \cdot \frac37 \cdot \frac47 = \frac67$ e $f(\frac67) = \frac72 \cdot \frac67 \cdot \frac17 = \frac37$. Nella formula, $(\mu + 1)(\mu - 3) = \frac92 \cdot \frac12 = \frac94$, e $q_{1,2} = (\frac92 \mp \frac32)/7 = \frac37, \frac67$.
2. $f'(x) = \frac72 (1 - 2x)$ dà $f'(\frac37) = \frac12$ e $f'(\frac67) = -\frac52$, con prodotto $-\frac54 = 5 - (\frac52)^2$. Il punto fisso $p_\mu = \frac57$ ha moltiplicatore $2 - \frac72 = -\frac32$. Nessuno dei due attira.
3. $\mu_2 = 3.449 < 3.5 < \mu_3 = 3.544$, quindi il ciclo attrattivo ha periodo $4$. Numericamente è $0.38282$, $0.50088$, $0.82694$, $0.87500$.
:::

::: solution exr:logi-order
1. L'ordine inizia con $3, 5, 7, 9, 11, 13, 15, 17$ e finisce con $16, 8, 4, 2, 1$.
2. Il periodo $6 = 2 \cdot 3$ impone ogni numero tranne i dispari $m \ge 3$. Il periodo $9$ impone ogni numero tranne $3$, $5$ e $7$. Il periodo $16$ impone $8$, $4$, $2$ e $1$.
3. Sia $n = 2^a m$ con $m \ge 3$ dispari un periodo. Allora $n \triangleright 2^a (m + 2) \triangleright 2^a (m + 4) \triangleright \cdots$, quindi per il @thm:logi-sharkovskii tutti questi sono periodi. Se tutti i periodi sono potenze di $2$ e $2^a$ è un periodo, allora lo sono tutte le potenze di $2$ più piccole. Così l'insieme è $\{ 1, 2, \ldots, 2^a \}$ per il periodo massimo $2^a$, oppure tutte le potenze di $2$ se non esiste un periodo massimo.
:::

::: solution exr:logi-euler
1. $y_{n+1} = (1 + hr) y_n - hr \, y_n^2/K = \mu y_n \bigl( 1 - hr \, y_n/(\mu K) \bigr)$. Moltiplica per $hr/(\mu K)$: $x_{n+1} = \mu x_n (1 - x_n)$.
2. L'applicazione $f_\mu$ manda $[0, 1]$ in se stesso se e solo se $\mu/4 \le 1$, cioè $h \le 3/r$. Per $h > 3/r$ il punto $x_0 = \frac12$ dà $x_1 = \mu/4 > 1$ e $x_2 < 0$. Per $x < 0$ vale $f_\mu(x) = \mu x (1 - x) < \mu x < x$, quindi $x_n$ decresce e tende a $-\infty$, poiché non ci sono punti fissi sotto $0$. La popolazione $y_n$ diventa negativa.
3. Qui $\mu = 3.2$ e lo schema tende al $2$-ciclo $q_1 = 0.51304$, $q_2 = 0.79946$ (@exr:logi-two-cycle-global). Con $y = \mu K x/(hr) = 1.4545 x$ i valori sono $0.7462$ e $1.1628$, dalle due parti della capacità $1$.
:::

::: solution exr:logi-superstable-two
1. $f_\mu(\frac12) = \frac{\mu}{4}$ e $f_\mu(\frac{\mu}{4}) = \mu^2 (4 - \mu)/16$. Questo valore è $\frac12$ quando $\mu^2 (4 - \mu) = 8$, cioè $\mu^3 - 4\mu^2 + 8 = 0$, e $(\mu - 2)(\mu^2 - 2\mu - 4) = \mu^3 - 4\mu^2 + 8$.
2. Le radici sono $2$ e $1 \pm \sqrt5$. Solo $1 + \sqrt5 = 3.236$ appartiene a $(2, 4]$ e lì $f_\mu(\frac12) = \frac{1 + \sqrt5}{4} \ne \frac12$, quindi il periodo minimo è $2$. Inoltre $3 < 3.236 < 3.449$.
3. Per $\mu = 1 + \sqrt5$, $(\mu + 1)(\mu - 3) = (2 + \sqrt5)(\sqrt5 - 2) = 1$, quindi $q_{1,2} = (2 + \sqrt5 \mp 1)/(2 + 2\sqrt5).$ Questo dà $q_1 = \frac12$ e $q_2 = (3 + \sqrt5)/(2 + 2\sqrt5) = \frac{1 + \sqrt5}{4}$. Il moltiplicatore è $5 - (\sqrt5)^2 = 0$.
:::

::: solution exr:logi-schwarzian-examples
1. $f' = \mu (1 - 2x)$, $f'' = -2\mu$ e $f''' = 0$, quindi $S f = -\frac32 \bigl( 2/(1 - 2x) \bigr)^2 = -6/(1 - 2x)^2$.
2. $f' = 3(x^2 - 1)$, $f'' = 6x$, $f''' = 6$ e
$$ S f = \frac{2}{x^2 - 1} - \frac32 \cdot \frac{4x^2}{(x^2 - 1)^2} = -\frac{2(2x^2 + 1)}{(x^2 - 1)^2} < 0 . $$
3. Con $\Delta = ad - bc$, $f' = \Delta/(cx + d)^2$, $f''/f' = -2c/(cx + d)$ e $f'''/f' = 6c^2/(cx + d)^2$. Quindi $S f = 6c^2/(cx + d)^2 - \frac32 \cdot 4c^2/(cx + d)^2 = 0$.
4. Scrivi $f'(x) = a \prod_i (x - a_i)$ con almeno un fattore e gli $a_i$ reali. Allora $N = f''/f' = \sum_i 1/(x - a_i)$ e $N' = -\sum_i 1/(x - a_i)^2 < 0$, quindi $S f = N' - \frac12 N^2 < 0$.
5. $f' = 3x^2 + 1$, $f'' = 6x$, $f''' = 6$, quindi $S f(0) = 6 > 0$. Le radici di $f'$ sono $\pm i/\sqrt3$, che non sono reali.
:::

::: solution exr:logi-period-three-hand
1. I valori danno il ciclo $0 \mapsto \frac12 \mapsto 1 \mapsto 0$. Su $[0, \frac12]$ vale $f(x) = \frac12 + x > x$, e su $[\frac12, 1]$ vale $f(x) = 2 - 2x$, con il punto fisso $\frac23$.
2. $f(\frac13) = \frac56$ e $f(\frac56) = 2 - \frac53 = \frac13$.
3. $f(I) = J$ e $f(J) = [0, 1]$, quindi $I \to J$, $J \to I$ e $J \to J$. Sia $x \in I$ un punto che segue il cammino. Allora $x_1 = \frac12 + x$, $x_2 = 2 - 2x_1 = 1 - 2x$, $x_3 = 2 - 2x_2 = 4x$ e $x_4 = 2 - 8x$. Porre $x_4 = x$ dà $x = \frac29$, e l'orbita $\frac29, \frac{13}{18}, \frac59, \frac89$ segue il cammino. I quattro punti sono distinti, quindi il periodo minimo è $4$.
4. Per ogni $n \ge 1$, per il @thm:logi-period-three.
:::

::: solution exr:logi-newton-superstable
1. $G$ segue dalla parte 1 dell'@exr:logi-superstable-two. Nell'@eq:logi-parameter-derivative, $x_1 = \frac{\mu}{4}$ e $x_1' = \frac14$, e $x_2' = \frac{\mu}{4}(1 - \frac{\mu}{4}) + \mu (1 - \frac{\mu}{2}) \frac14 = \frac{\mu}{2} - \frac{3\mu^2}{16}$, che è $G'(\mu)$.
2. $G(3.2) = 0.012$ e $G'(3.2) = -0.32$, quindi il passo dà $3.2375$, con un errore di $1.4 \cdot 10^{-3}$. I due passi successivi danno $3.2360701$ e $3.2360679775$, con errori $2 \cdot 10^{-6}$ e $5 \cdot 10^{-12}$.
3. $G'$ si annulla in $\mu = \frac83$, dove $G$ ha il suo massimo $\frac{16}{27} - \frac12 > 0$. Vicino a questo punto il passo $G/G'$ è enorme: da $2.7$ porta a $8.17$, fuori da $[0, 4]$.
:::

::: solution exr:logi-doubling-operator
1. $D(\mathrm{id})(x) = \frac23 + x$ su $[0, \frac13]$, $2 - 3x$ su $[\frac13, \frac23]$ e $x - \frac23$ su $[\frac23, 1]$. Il punto fisso è $\frac12$. Un punto $x \in [0, \frac13]$ va in $\frac23 + x$ e poi torna in $x$, quindi ha periodo minimo $2$. I periodi minimi sono $\{ 1, 2 \} = \{ 1 \} \cup 2 \{ 1 \}$.
2. Qui $S$ contiene ogni numero tranne $3$, e i periodi di $D g$ sono $1$ e i numeri $2k$ con $k \ne 3$. Quindi $10$, $12$ e $20$ sono periodi, mentre $3$ e $6$ non lo sono.
3. La dimostrazione mostra che ogni punto periodico diverso da $z$ appartiene ai terzi esterni e ha periodo minimo pari. I terzi esterni non contengono punti fissi, poiché $F$ li scambia. Quindi $z$ è l'unico punto fisso e non esiste nessun altro periodo dispari.
:::

::: solution exr:logi-kneading-word
1. L'orbita è $0.87464$, $0.38360$, $0.82724$, $0.5$, quindi $K = RLRC$.
2. Sotto $s_1$ è $RRR\ldots$ e sopra è $RLRL\ldots$. Il secondo punto $f_\mu^2(\frac12)$ attraversa $\frac12$ in $s_1$, e l'orbita segue il $2$-ciclo, il cui punto $q_1$ sta sopra $\frac12$ prima di $s_1$ e sotto dopo.
3. La lunghezza $\ell_n$ soddisfa $\ell_1 = 1$ e $\ell_{n+1} = 2 \ell_n + 1$, quindi $\ell_n = 2^n - 1$. Sia $r_n$ il numero di lettere $R$ in $W_n$, con $r_1 = 1$. Se $r_n$ è dispari, allora $x = L$ e $r_{n+1} = 2 r_n$ è pari. Se $r_n$ è pari, allora $x = R$ e $r_{n+1} = 2 r_n + 1$ è dispari. Quindi $r_n$ è dispari esattamente per $n$ dispari, e $x$ è $L$ per $n$ dispari e $R$ per $n$ pari.
:::

::: solution exr:logi-tent-periods
1. Per $n = 1$ questa è la definizione. L'applicazione $T$ manda linearmente, con pendenza $\pm 2$, ogni intervallo $[k 2^{-n}, (k + 1) 2^{-n}]$ su un intervallo $[k' 2^{-(n-1)}, (k' + 1) 2^{-(n-1)}]$, e per induzione $T^{n-1}$ manda quest'ultimo su $[0, 1]$ con pendenza $\pm 2^{n-1}$. Su ciascuno dei $2^n$ intervalli, $T^n(x) - x$ è strettamente monotono e cambia segno, quindi si annulla una volta. Un estremo comune $j 2^{-n}$ con $0 < j < 2^n$ non è fisso, poiché $T^n$ lo manda in $0$ o in $1$. Quindi ci sono $2^n$ punti fissi, e la coniugazione $h$ li trasporta nei punti fissi di $f_4^n$.
2. $T^3$ ha $8$ punti fissi, i punti fissi $0$ e $\frac23$ di $T$ e due cicli di periodo $3$, $\frac27 \mapsto \frac47 \mapsto \frac67$ e $\frac29 \mapsto \frac49 \mapsto \frac89$. Con $h(x) = \sin^2(\pi x/2)$ diventano $\sin^2(\pi/7), \sin^2(2\pi/7), \sin^2(3\pi/7) = 0.1883, 0.6113, 0.9505$ e $\sin^2(\pi/9), \sin^2(2\pi/9), \sin^2(4\pi/9) = 0.1170, 0.4132, 0.9698$.
3. Il punto fisso $0$ ha moltiplicatore $4$. Un ciclo di $f_4$ in $(0, 1)$ viene da un ciclo di $T$ in $(0, 1)$ che evita $\frac12$, poiché $\frac12 \mapsto 1 \mapsto 0$. Lì $h$ è derivabile con $h' \ne 0$, e la regola della catena applicata a $f_4^n \circ h = h \circ T^n$ mostra che il moltiplicatore è $(T^n)' = \pm 2^n$. Quindi ogni ciclo respinge.
:::

::: solution exr:logi-feigenbaum-compute
1. `Superstable(15)` restituisce $s_0, \ldots, s_{11}$ e l'errore di `Newton` in $n = 12$. L'intervallo $s_{12} - s_{11}$ è circa $5 \cdot 10^{-8}$ e $G$ viene calcolato lungo un'orbita di $4096$ passi. Vicino alla radice l'errore di arrotondamento supera quanto può distinguere un passo di grandezza $10^{-15} \mu$, quindi i passi non scendono mai sotto la tolleranza. I rapporti sono $\delta_9 = 4.669201157$ e $\delta_{10} = 4.669201190$, quindi danno $\delta$ con circa sette cifre.
2. I rapporti sono $-2.6547$, $-2.5318$, $-2.5087$, $-2.5041$, $-2.5032$, $-2.50296$, $-2.50292$, $-2.502910$, $-2.5029084$, $-2.5029079$. L'ultimo coincide con $-\alpha = -2.5029078750$ a sette cifre.
3. La famiglia del seno dà $s_1 = 0.7777338$, $s_2 = 0.8463822$, $s_3 = 0.8614504$, $s_4 = 0.8646942$ e i rapporti $4.0457$, $4.5559$, $4.6452$, $4.6641$, $4.6681$, $4.66897$, $4.66915$, $4.66919$, $4.669199$. Tendono allo stesso $\delta$, come dice il @thm:logi-feigenbaum, benché i primi rapporti differiscano da quelli della famiglia logistica.
:::

::: solution exr:logi-lean
```lean
import Mathlib.Dynamics.PeriodicPts.Lemmas
import Mathlib.Algebra.Order.Field.Rat
import Mathlib.Tactic.NormNum

/-- The logistic map with `μ = 7/2`, on the rationals. -/
def logi (x : ℚ) : ℚ := 7 / 2 * x * (1 - x)

theorem logi_three : logi (3 / 7) = 6 / 7 := by
  norm_num [logi]

theorem logi_six : logi (6 / 7) = 3 / 7 := by
  norm_num [logi]

theorem logi_isPeriodicPt : Function.IsPeriodicPt logi 2 (3 / 7) := by
  show logi^[2] (3 / 7) = 3 / 7
  rw [Function.iterate_succ_apply', Function.iterate_one, logi_three, logi_six]

theorem logi_not_fixed : ¬ Function.IsFixedPt logi (3 / 7) := by
  intro h
  have h' : logi (3 / 7) = 3 / 7 := h
  rw [logi_three] at h'
  norm_num at h'

theorem logi_minimalPeriod : Function.minimalPeriod logi (3 / 7) = 2 :=
  Function.minimalPeriod_eq_prime logi_isPeriodicPt logi_not_fixed
```

Il file è stato verificato con Mathlib.
:::

::: solution exr:logi-two-cycle-global
1. L'applicazione $f_\mu$ decresce su $I$, con $f_\mu(\frac12) = \frac{\mu}{4}$ e $f_\mu(\frac{\mu}{4}) = \mu^2 (4 - \mu)/16$. Per l'@exr:logi-superstable-two, questo è almeno $\frac12$ se e solo se $(\mu - 2)(\mu^2 - 2\mu - 4) \le 0$, e questo vale per $2 \le \mu \le 1 + \sqrt5$. Quindi $f_\mu(I) \subseteq I$ e $f_\mu^2$, composizione di due applicazioni decrescenti di $I$, cresce su $I$.
2. $q_1 \ge \frac12$ significa $1 \ge \sqrt{(\mu + 1)(\mu - 3)}$, cioè $\mu^2 - 2\mu - 4 \le 0$. Inoltre $q_2 = f_\mu(q_1) \le \frac{\mu}{4}$, e $q_1 < p_\mu < q_2$ per la @prop:logi-two-cycle. I punti fissi di $f_\mu^2$ sono $0$, $p_\mu$, $q_1$ e $q_2$, e $0 \notin I$.
3. Le quattro radici di $f_\mu^2(x) - x$ sono distinte, quindi ciascuna è semplice e il segno cambia in ciascuna. In $p_\mu$ la pendenza di $f_\mu^2$ è $(2 - \mu)^2 > 1$, quindi lì $f_\mu^2(x) - x$ passa da negativo a positivo. È quindi positivo su $[\frac12, q_1)$, negativo su $(q_1, p_\mu)$, positivo su $(p_\mu, q_2)$ e negativo su $(q_2, \frac{\mu}{4}]$. Poiché $f_\mu^2$ cresce su $I$ e fissa $q_1$, $p_\mu$ e $q_2$, manda in se stesso ciascuno degli intervalli $[\frac12, q_1]$, $[q_1, p_\mu]$, $[p_\mu, q_2]$ e $[q_2, \frac{\mu}{4}]$. Per il @lem:logi-monotone, usato su ciascuno, e per i segni sopra, le orbite dei punti di $[\frac12, p_\mu)$ tendono a $q_1$ e quelle di $(p_\mu, \frac{\mu}{4}]$ a $q_2$.
4. Per $x \in (0, 1)$, $f_\mu(x) \in (0, \frac{\mu}{4}]$. Se sta sotto $\frac12$, l'orbita cresce finché resta sotto $\frac12$, poiché $f_\mu(t) > t$ su $(0, p_\mu)$, e non può convergere sotto $\frac12$, poiché lì non ci sono punti fissi. Quindi qualche $f_\mu^k(x)$ appartiene a $I$. Per la parte 3 l'orbita di quel punto rispetto a $f_\mu^2$ tende a $q_1$ o a $q_2$, a meno che il punto non sia $p_\mu$, e allora le iterate dispari tendono all'altro punto del ciclo.
:::

::: solution exr:logi-period-five
1. $1 \mapsto 3 \mapsto 4 \mapsto 2 \mapsto 5 \mapsto 1$.
2. $f(I_1) = [3, 5] = I_3 \cup I_4$, $f(I_2) = [4, 5] = I_4$, $f(I_3) = [2, 4] = I_2 \cup I_3$ e $f(I_4) = [1, 2] = I_1$. Quindi le frecce sono $I_1 \to I_3$, $I_1 \to I_4$, $I_2 \to I_4$, $I_3 \to I_2$, $I_3 \to I_3$ e $I_4 \to I_1$.
3. Solo $I_4$ copre $I_1$, e solo $I_1$ e $I_2$ coprono $I_4$. Quindi un cammino chiuso $I_1 \to A \to B \to I_1$ richiede $B = I_4$ e $A \in \{ I_1, I_2 \}$, ma $I_1$ non copre nessuno dei due. Un cammino chiuso che passa per $I_2$ è $I_2 \to I_4 \to I_1 \to I_2$, e $I_1$ non copre $I_2$. Un cammino chiuso che passa per $I_4$ passa per $I_1$. Quindi un cammino chiuso di lunghezza $3$ resta in $I_3$. Su $I_3$, $f(x) = 10 - 2x$, con il punto fisso $\frac{10}{3}$, e $|f(x) - \frac{10}{3}| = 2 |x - \frac{10}{3}|$. Quindi ogni altro punto di $I_3$ ne esce.
4. Gli interi $1, \ldots, 5$ hanno periodo $5$, quindi un punto di periodo minimo $3$ e le sue immagini stanno all'interno degli intervalli $I_i$. Ogni $f(I_i)$ è un'unione di intervalli interi, quindi se $x \in I_i$ e $f(x)$ sta all'interno di $I_j$, allora $I_i \to I_j$. L'orbita segue quindi un cammino chiuso di lunghezza $3$, e per la parte 3 il punto è il punto fisso $\frac{10}{3}$. Quindi non esiste nessun punto di periodo minimo $3$, benché esista uno di periodo minimo $5$.
:::

::: solution exr:logi-convex
1. Sia $N = f''/f'$, così $(\log |f'|)' = N$. Allora $u' = -\frac12 u N$ e $u'' = -\frac12 (u' N + u N') = u \bigl( \frac14 N^2 - \frac12 N' \bigr)$. Quindi $-2u''/u = N' - \frac12 N^2 = S f$ per l'@eq:logi-schwarzian-n.
2. Un minimo locale positivo di $|f'|$ in $x$ è un massimo locale di $u$, e questo richiede $u''(x) \le 0$. Ma $S f < 0$ dà $u'' > 0$.
3. Per $f_\mu$ con $x < \frac12$, $u = (\mu (1 - 2x))^{-1/2}$ e $u'' = 3\mu^2 (\mu (1 - 2x))^{-5/2}$, quindi $-2u''/u = -6/(1 - 2x)^2$. Il caso $x > \frac12$ è analogo. Per un'applicazione di Möbius $u = |cx + d|/\sqrt{|ad - bc|}$ è lineare dalle due parti di $-d/c$, quindi $S f = 0$.
:::

::: solution exr:logi-sharkovskii-full
1. Sia $x_1 < \cdots < x_n$ il ciclo e $j$ l'indice più grande tale che $f(x_j) > x_j$, così $I = [x_j, x_{j+1}]$ copre se stesso. Il ragionamento di Sharkovskii trova un secondo intervallo $K$ tra punti del ciclo con $I \to K \to I$. Il cammino chiuso dà un $y \in I$ con $f(y) \in K$ e $f^2(y) = y$. Se $y$ fosse fisso, appartenerebbe a $I \cap K$, che è vuoto o è un punto del ciclo, e i punti del ciclo hanno periodo minimo $n \ge 2$. Quindi $y$ ha periodo minimo $2$.
2. Prendi $m$ il più piccolo periodo dispari maggiore di $1$. Si dimostra per induzione che gli intervalli coperti da $I_1$ in $k$ passi crescono di uno a ogni passo, e questo dà il cammino $I_1 \to \cdots \to I_{m-1}$. Si dimostra anche che $I_{m-1}$ copre ogni $I_j$ con $j$ dispari. Considera un cammino chiuso di lunghezza $k$ che non sia la ripetizione di uno più breve e non sia $I_1 \to I_1 \to \cdots$. Come nella dimostrazione del @thm:logi-period-three, il punto che dà non appartiene al ciclo di $f$, e quindi ha periodo minimo $k$.
3. Per $b = a$ e $m' > m$, usa $g = f^{2^a}$. Rispetto a $g$ il punto ha periodo minimo $m$, e il caso dispari dà un punto di periodo minimo $m'$ rispetto a $g$. Per il @lem:logi-iterate-period il suo periodo minimo rispetto a $f$ è $2^c m'$ con $c \le a$. Se $c < a$, allora $f$ ha il periodo minimo $2^c m'$, e il caso $b > a$, applicato a $2^c m'$ e $2^a m'$, dà il periodo minimo $2^a m'$.
:::

::: solution exr:logi-li-yorke-chaos
1. Per un $3$-ciclo $x < y < z$, se $f(x) = y$, $f(y) = z$ e $f(z) = x$, allora $a = x$ va bene, con $f^3(a) = a$; se il ciclo gira nel verso opposto, $a = z$ dà le disuguaglianze inverse. Un punto con $f^3(a) < a$ soddisfa l'ipotesi e non è periodico di periodo $3$; niente assicura che sia periodico.
2. I loro lemmi dicono che se $f(I) \supseteq J$ per intervalli compatti, allora $J = f(Q)$ per un intervallo compatto $Q \subseteq I$, e che una successione di intervalli $I_n$ con $f(I_n) \supseteq I_{n+1}$ ha un punto $x$ con $f^n(x) \in I_n$ per ogni $n$. Il primo è la parte 2 della @prop:logi-covering, e il secondo è la versione della parte 3 per successioni infinite.
3. Per ogni $r$ in un intervallo di parametri scelgono una successione dei due intervalli $K = [b, c]$ e $L = [a, b]$ in cui $L$ compare solo ai tempi quadrati $n = k^2$, con una frequenza fissata da $r$. Il lemma dà un punto che segue ogni successione. Due parametri diversi danno successioni che differiscono in infiniti tempi quadrati, e Li e Yorke mostrano che per questo il $\limsup$ resta positivo. Tra un quadrato e l'altro i due punti restano insieme in $K$ per tratti sempre più lunghi, e mostrano che questo avvicina le due orbite: il $\liminf$ è $0$.
4. Se $x \in S$ tendesse a un ciclo, ci sarebbe un punto $p$ del ciclo con $f^n(x) - f^n(p) \to 0$. Allora $\limsup |f^n(x) - f^n(p)| = 0$, cosa che il teorema esclude.
:::
