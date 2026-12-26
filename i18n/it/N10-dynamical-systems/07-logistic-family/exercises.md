---
title: Esercizi
source: content/N10-dynamical-systems/07-logistic-family/exercises.md
source_hash: "9ca4732a"
translator: agent
reviewed_by: ""
---

::: exercise exr:logi-fixed-multipliers {level=1}
1. Per quali $\mu$ il punto fisso $p_\mu$ di $f_\mu$ è superattrattivo, e per quali $\mu$ il suo moltiplicatore è $-\frac12$?
2. Dimostra che $(f_\mu^2(x) - x)/(f_\mu(x) - x) = \mu^2 x^2 - \mu (\mu + 1) x + (\mu + 1)$ e deduci che $f_3^2(x) - x = -x (3x - 2)^3$.
3. Sia $1 < \mu < 3$ e sia $x$ vicino a $p_\mu$. Dimostra che l'orbita di $x$ tende a $p_\mu$ da una sola parte per $\mu < 2$, e da parti alterne per $\mu > 2$.
:::

::: exercise exr:logi-seven-halves {level=1}
Sia $\mu = \frac72$.

1. Verifica che $\{ \frac37, \frac67 \}$ è un $2$-ciclo di $f_\mu$ e confrontalo con la formula della @prop:logi-two-cycle.
2. Dimostra che il moltiplicatore del ciclo è $-\frac54$ e trova il moltiplicatore di $p_\mu$. Quale dei due attira?
3. Usa la tabella della @sec:logi-period-doubling per trovare il periodo del ciclo attrattivo di $f_\mu$.
:::

::: exercise exr:logi-order {level=1}
1. Scrivi i primi otto numeri dell'ordine di Sharkovskii e gli ultimi cinque.
2. Quali periodi minimi deve avere un'applicazione continua di un intervallo se ha un punto di periodo minimo $6$? Di periodo minimo $9$? Di periodo minimo $16$?
3. Sia $f$ un'applicazione continua di un intervallo. Dimostra che se $f$ ha un ciclo il cui periodo non è una potenza di $2$, allora ha cicli di infiniti periodi. Dimostra che se tutti i suoi periodi sono potenze di $2$, allora sono $1, 2, \ldots, 2^a$ per qualche $a$, o sono tutte le potenze di $2$.
:::

::: exercise exr:logi-euler {level=1}
Sia $y' = r y (1 - y/K)$ con $r, K > 0$ e sia $h > 0$ un passo.

1. Scrivi il passo di Eulero $y_{n+1} = y_n + h r y_n (1 - y_n/K)$ e mostra che $x_n = hr \, y_n/(\mu K)$ con $\mu = 1 + hr$ soddisfa l'@eq:logi-euler.
2. Per quali $h$ ogni $y_0$ con $0 < x_0 < 1$ dà $0 \le x_n \le 1$ per ogni $n$? Che cosa succede per alcuni $y_0$ con $h$ più grande?
3. Sia $r = K = 1$ e $h = 2.2$. Trova i valori tra cui lo schema di Eulero oscilla a lungo termine.
:::

::: exercise exr:logi-superstable-two {level=2}
1. Dimostra che $f_\mu^2(\frac12) = \frac12$ se e solo se $\mu^3 - 4\mu^2 + 8 = 0$, e scomponi il primo membro come $(\mu - 2)(\mu^2 - 2\mu - 4)$.
2. Deduci che $s_1 = 1 + \sqrt5$ è l'unico parametro in $(2, 4]$ per cui $\frac12$ ha periodo minimo $2$, e verifica che $\mu_1 < s_1 < \mu_2$.
3. Verifica che il $2$-ciclo $\{ \frac12, \frac{1 + \sqrt5}{4} \}$ è coerente con la @prop:logi-two-cycle, e che il moltiplicatore $5 - (\mu - 1)^2$ si annulla in $s_1$.
:::

::: exercise exr:logi-schwarzian-examples {level=2}
1. Dimostra che $S f_\mu(x) = -6/(1 - 2x)^2$.
2. Calcola $S f$ per $f(x) = x^3 - 3x$ e mostra che è negativa ovunque $f'(x) \ne 0$.
3. Dimostra che un'applicazione di Möbius $f(x) = (ax + b)/(cx + d)$ con $ad - bc \ne 0$ ha $S f = 0$.
4. Sia $f$ un polinomio di grado almeno $2$ la cui derivata ha solo radici reali. Mostra con l'@eq:logi-schwarzian-n che $S f < 0$ ovunque $f' \ne 0$.
5. Dimostra che $f(x) = x^3 + x$ ha $S f(0) > 0$. Quale ipotesi della parte 4 non è soddisfatta?
:::

::: exercise exr:logi-period-three-hand {level=2}
Sia $f \colon [0, 1] \to [0, 1]$ lineare su $[0, \frac12]$ e su $[\frac12, 1]$, con $f(0) = \frac12$, $f(\frac12) = 1$ e $f(1) = 0$.

1. Verifica che $0, \frac12, 1$ è un $3$-ciclo e trova il punto fisso di $f$.
2. Dimostra che $\{ \frac13, \frac56 \}$ è un $2$-ciclo.
3. Siano $I = [0, \frac12]$ e $J = [\frac12, 1]$. Disegna il grafo di copertura della @prop:logi-covering e usa il cammino chiuso $I \to J \to J \to J \to I$ per trovare un ciclo di periodo minimo $4$ con equazioni lineari.
4. Quali periodi minimi ha $f$?
:::

::: exercise exr:logi-newton-superstable {level=2}
Sia $G(\mu) = f_\mu^2(\frac12) - \frac12$.

1. Dimostra che $G(\mu) = \mu^2 (4 - \mu)/16 - \frac12$ e che l'@eq:logi-parameter-derivative dà $G'(\mu) = \mu (8 - 3\mu)/16$.
2. Esegui un passo del metodo di Newton partendo da $\mu = 3.2$ e confronta il risultato con $s_1 = 1 + \sqrt5$.
3. Dove si annulla $G'$? Spiega perché il metodo di Newton, se parte vicino a quel valore, non trova $s_1$.
:::

::: exercise exr:logi-doubling-operator {level=2}
Sia $D$ l'operatore dell'@eq:logi-doubling.

1. Scrivi $D(\mathrm{id})$ sui tre terzi di $[0, 1]$. Trova il suo punto fisso e mostra che ogni punto di $[0, \frac13]$ ha periodo minimo $2$.
2. Sia $g$ un'applicazione con i periodi minimi della coda di $5$, come l'applicazione dell'@exr:logi-period-five dopo un cambio di scala. Quali tra $3$, $6$, $10$, $12$ e $20$ sono periodi minimi di $D g$?
3. Dimostra direttamente dalla dimostrazione della @prop:logi-tails che $D g$ ha uno e un solo punto fisso e nessun altro periodo minimo dispari.
:::

::: exercise exr:logi-kneading-word {level=2}
1. Per $\mu = s_2 = 3.4985617$, calcola $f_\mu^k(\frac12)$ per $k = 1, \ldots, 4$ e ricava la successione di kneading.
2. Quali sono le successioni di kneading per $\mu$ un po' sotto e un po' sopra $s_1$?
3. Dimostra che la parola $W_n$ dell'@eq:logi-doubling-word ha $2^n - 1$ lettere, e che la lettera $x$ è $L$ per $n$ dispari e $R$ per $n$ pari.
:::

::: exercise exr:logi-tent-periods {level=2}
Sia $T(x) = 1 - |1 - 2x|$ l'applicazione a tenda e sia $f_4$ l'applicazione logistica con $\mu = 4$.

1. Dimostra che $T^n$ è lineare con pendenza $\pm 2^n$ su ognuno degli intervalli $[j 2^{-n}, (j + 1) 2^{-n}]$ e che manda ciascuno su $[0, 1]$. Deduci che $T^n$, e quindi $f_4^n$, ha esattamente $2^n$ punti fissi.
2. Trova i due $3$-cicli di $T$ e trasportali a $f_4$ con la coniugazione della @prop:orb-tent-logistic.
3. Dimostra che ogni ciclo di $f_4$ è repulsivo, in accordo con il @cor:logi-one-cycle.
:::

::: exercise exr:logi-feigenbaum-compute {level=2 compute=true}
Usa le funzioni `Superstable`, `Deltas` e `Newton` del pacchetto `logistic` (@alg:logi-superstable).

1. Calcola $s_n$ per $n$ fino a $15$. Dove il metodo di Newton non riesce più a rispettare la tolleranza, e perché? Quante cifre di $\delta$ danno i rapporti?
2. Calcola $d_n = f_{s_n}^{2^{n-1}}(\frac12) - \frac12$ e i rapporti $d_n/d_{n+1}$ per $n \le 11$, e confrontali con $-\alpha$.
3. Modifica il codice per la famiglia $g_\mu(x) = \mu \sin(\pi x)$, con il punto critico $\frac12$, il valore iniziale $s_0 = \frac12$ e la derivata $x_{k+1}' = \sin(\pi x_k) + \mu \pi \cos(\pi x_k) \, x_k'$. Trova $s_1$ vicino a $0.78$, calcola i rapporti tra gli intervalli e confrontali con $\delta$.
:::

::: exercise exr:logi-lean {level=2 lean=true}
In Lean, definisci l'applicazione logistica con $\mu = \frac72$ sui razionali, `def logi (x : ℚ) : ℚ := 7 / 2 * x * (1 - x)`. Dimostra che $\frac37$ ha periodo minimo $2$, cioè `Function.minimalPeriod logi (3 / 7) = 2`. Calcola i due valori con `norm_num` e concludi con `Function.minimalPeriod_eq_prime`.
:::

::: exercise exr:logi-two-cycle-global {level=3}
Sia $3 < \mu \le 1 + \sqrt5$ e sia $q_1 < q_2$ il $2$-ciclo della @prop:logi-two-cycle.

1. Dimostra che $f_\mu$ manda $I = [\frac12, \frac{\mu}{4}]$ in se stesso e che $f_\mu^2$ cresce su $I$.
2. Dimostra che $\frac12 \le q_1 < p_\mu < q_2 \le \frac{\mu}{4}$ e che $f_\mu^2$ non ha altri punti fissi in $I$.
3. Dimostra che l'orbita rispetto a $f_\mu^2$ di ogni punto di $I$ diverso da $p_\mu$ tende a $q_1$ o a $q_2$.
4. Deduci che l'orbita di ogni $x \in (0, 1)$ tende al $2$-ciclo, a meno che non cada su $p_\mu$.
:::

::: exercise exr:logi-period-five {level=3}
Sia $f \colon [1, 5] \to [1, 5]$ lineare su ogni intervallo $[i, i + 1]$, con $f(1) = 3$, $f(2) = 5$, $f(3) = 4$, $f(4) = 2$ e $f(5) = 1$.

1. Verifica che $1, 3, 4, 2, 5$ è un $5$-ciclo.
2. Sia $I_i = [i, i + 1]$. Trova il grafo di copertura dei quattro intervalli.
3. Dimostra che il grafo non ha cammini chiusi di lunghezza $3$ diversi da $I_3 \to I_3 \to I_3$, e che l'unico punto la cui orbita resta in $I_3$ è il punto fisso $\frac{10}{3}$.
4. Deduci che $f$ non ha punti di periodo minimo $3$. Perché questo mostra che $5$ non impone $3$?
:::

::: exercise exr:logi-convex {level=3}
Sia $f$ un'applicazione con tre derivate continue su un intervallo, con $f' \ne 0$, e sia $u = |f'|^{-1/2}$.

1. Dimostra che $S f = -2 u''/u$. Quindi $S f < 0$ se e solo se $u'' > 0$.
2. Deduci di nuovo il @lem:logi-minimum: se $S f < 0$, allora $|f'|$ non ha un minimo locale positivo.
3. Trova $u$ per l'applicazione logistica e per un'applicazione di Möbius, e confronta la parte 1 con l'@exr:logi-schwarzian-examples.
:::

::: exercise exr:logi-sharkovskii-full {level=4 source=sharkovskii1964}
L'articolo di Sharkovskii [@sharkovskii1964] dimostra il @thm:logi-sharkovskii nella sua interezza.

1. Trova il ragionamento per cui un ciclo di periodo minimo $n \ge 2$ impone un ciclo di periodo minimo $2$. Scrivilo con la relazione di ricoprimento della @prop:logi-covering e bada che il punto che ottieni non sia fisso.
2. Completa il caso dispari dello schema: mostra che il grafo di copertura contiene i cammini chiusi indicati e che ogni cammino dà un punto con il periodo minimo indicato.
3. Svolgi l'induzione nel caso generale per $b = a$ e $m' > m$.
:::

::: exercise exr:logi-li-yorke-chaos {level=4 source=li1975}
Leggi l'articolo di Li e Yorke [@li1975].

1. Trova l'ipotesi del loro teorema principale: un punto $a$ con $f^3(a) \le a < f(a) < f^2(a)$, oppure le disuguaglianze inverse. Dimostra che un $3$-ciclo dà un punto di questo tipo e che un punto di questo tipo può non essere periodico.
2. Trova il loro lemma sugli intervalli e confrontalo con la @prop:logi-covering.
3. Segui la loro costruzione dell'insieme rimescolato. Quali successioni di intervalli usano e perché due punti dell'insieme soddisfano le due condizioni della @def:logi-scrambled?
4. Dimostra che l'ultima condizione del @thm:logi-li-yorke implica che nessun punto dell'insieme tende a un ciclo.
:::
