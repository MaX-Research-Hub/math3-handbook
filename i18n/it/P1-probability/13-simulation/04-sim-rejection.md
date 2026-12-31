---
title: Il metodo del rifiuto
source: content/P1-probability/13-simulation/04-sim-rejection.md
source_hash: "7ba34bc7"
translator: agent
reviewed_by: ""
---

La trasformazione inversa richiede la funzione quantile, e per molte leggi non c'è una formula comoda. La densità della legge $\operatorname{Beta}(2, 4)$ è il polinomio $20 x (1 - x)^3$, ma la sua funzione di ripartizione è un polinomio di grado 5 e la sua inversa non ha una formula. Il metodo del rifiuto richiede solo la densità e una legge più semplice che, moltiplicata per una costante, le sta sopra.

## Il campionatore

Sia $f$ la densità che vogliamo, il bersaglio, e $g$ una densità dalla quale sappiamo campionare, la proposta. Supponi che esista una costante $M$ tale che
$$ f(x) \le M g(x) \quad \text{per ogni } x . $$ {#eq:sim-envelope}
La funzione $M g$ è l'inviluppo. Poiché l'integrale di $f$ e quello di $g$ valgono 1, si ha $M \ge 1$, con $M = 1$ solo quando $f = g$.

::: definition def:rejection-sampler (Campionatore per rifiuto)
Siano $f$, $g$ e $M$ tali da soddisfare @eq:sim-envelope. Il **campionatore per rifiuto** per $f$ con la proposta $g$ ripete questi passi: estrai $Y$ con densità $g$ e $V$ uniforme su $[0, 1]$, indipendenti da $Y$ e da tutte le estrazioni precedenti. Se $V M g(Y) \le f(Y)$, il campionatore accetta e restituisce $X = Y$. Altrimenti rifiuta e ricomincia. Il suo costo $N$ è il numero di tentativi fino alla prima accettazione.
:::

::: lean def:rejection-sampler
:::

Il punto $(Y, V M g(Y))$ è uniforme sotto l'inviluppo $M g$: la sua prima coordinata ha densità $g$ e, fissata la prima coordinata, la sua altezza è uniforme fino a $M g(Y)$. Il test conserva i punti sotto il grafico di $f$. Questi punti sono uniformi sotto $f$, e la prima coordinata di un punto uniforme sotto il grafico di $f$ ha densità $f$. La @fig:rejection mostra i punti.

::: figure fig:rejection {fig=p1-rejection width=1}
Metodo del rifiuto per $\operatorname{Beta}(2, 4)$, con $f(x) = 20 x (1 - x)^3$, dalla densità uniforme $g = 1$ su $[0, 1]$ con $M = 2.109375$, il valore massimo di $f$. (a) 600 proposte $(Y, V M)$. I 279 punti sotto $f$ sono accettati (pieni), gli altri sono rifiutati (vuoti). Il numero atteso di accettazioni è $600 / M \approx 284$. (b) L'istogramma dei valori accettati di $10^4$ proposte, confrontato con $f$.
:::

## Correttezza e costo

::: theorem thm:rejection-correct (Il metodo del rifiuto è corretto)
Siano $f$, $g$ e $M$ tali da soddisfare @eq:sim-envelope, ed esegui il campionatore per rifiuto. Allora:

1. Ogni tentativo accetta con probabilità $\frac1M$, e $N$ è geometrica con parametro $\frac1M$. Quindi $\mathbb{E}[N] = M$.
2. L'uscita $X$ ha densità $f$.
3. $X$ e $N$ sono indipendenti.
:::

::: proof
Considera un singolo tentativo con le estrazioni $Y$ e $V$. Sia $a(y) = f(y) / (M g(y))$ dove $g(y) > 0$, e $a(y) = 0$ dove $g(y) = 0$. Per l'@eq:sim-envelope, $0 \le a(y) \le 1$, e $f(y) = 0$ dove $g(y) = 0$. Il tentativo accetta quando $V \le a(Y)$. Per il @thm:independence-product-density, la coppia $(Y, V)$ ha densità congiunta $g(y)$ per $y \in \mathbb{R}$ e $0 \le v \le 1$. Quindi per ogni $x$,
$$ \mathbb{P}(Y \le x, \ V \le a(Y)) = \int_{-\infty}^{x} \int_0^{a(y)} g(y) \, dv \, dy = \int_{-\infty}^{x} g(y) a(y) \, dy = \frac1M \int_{-\infty}^{x} f(y) \, dy = \frac{F(x)}{M} , $$ {#eq:sim-accept-joint}
dove $F$ è la funzione di ripartizione di $f$. Per $x \to \infty$, la probabilità di accettazione in un tentativo è $\frac1M$.

I tentativi usano estrazioni indipendenti, quindi sono prove indipendenti, ognuna un successo con probabilità $\frac1M$. Il costo $N$ è il numero del primo successo, una variabile geometrica con parametro $\frac1M$ (@def:geometric), con media $M$ (@prop:dl-geometric-mean-variance). Questa è la parte 1.

Per le parti 2 e 3, l'evento $\{N = k, X \le x\}$ afferma che i tentativi da $1$ a $k - 1$ rifiutano e il tentativo $k$ accetta con $Y_k \le x$. Per l'indipendenza e l'@eq:sim-accept-joint,
$$ \mathbb{P}(N = k, \ X \le x) = \Big( 1 - \frac1M \Big)^{k-1} \frac{F(x)}{M} = \mathbb{P}(N = k) \, F(x) . $$
Sommando su $k \ge 1$: $\mathbb{P}(X \le x) = F(x)$, che è la parte 2. Allora l'ultima uguaglianza diventa $\mathbb{P}(N = k, X \le x) = \mathbb{P}(N = k) \mathbb{P}(X \le x)$, e questa è l'indipendenza di $N$ e $X$ (@thm:jd-independence-criterion).
:::

::: lean thm:rejection-correct
:::

::: algorithm alg:rejection (Metodo del rifiuto)
Input: la densità bersaglio $f$, una densità proposta $g$ con un campionatore, e $M$ con $f \le M g$. Output: un campione da $f$, e il numero di tentativi.

1. Per $k = 1, 2, \dots$:
2. | Estrai $Y$ da $g$ e $V$ uniforme su $[0, 1)$.
3. | Se $V M g(Y) \le f(Y)$, restituisci $Y$ e $k$.
:::

::: lean alg:rejection
:::

La funzione Go `Reject` del pacchetto è l'algoritmo. Scrive il test come $V M g(Y) \le f(Y)$, senza divisione, quindi il test funziona anche dove $g(Y)$ è piccolo o 0.

## Il miglior inviluppo

Per la parte 1, il costo medio è $M$ tentativi. Quindi la costante migliore è la più piccola, $M = \sup_x f(x)/g(x)$, e una buona proposta ha una forma vicina a quella di $f$.

::: example ex:sim-normal-rejection (Campioni normali da campioni esponenziali)
La densità seminormale $f(x) = \sqrt{2/\pi} \, e^{-x^2/2}$ per $x \ge 0$ è la legge di $|Z|$ con $Z$ normale standard. Prendi la proposta $g(x) = e^{-x}$ per $x \ge 0$, che si campiona con la trasformazione inversa. Il rapporto
$$ \frac{f(x)}{g(x)} = \sqrt{\frac2\pi} \, e^{x - x^2/2} = \sqrt{\frac2\pi} \, e^{\frac12} \, e^{-(x - 1)^2/2} $$
è massimo in $x = 1$, quindi $M = \sqrt{2e/\pi} \approx 1.3155$. Il test è $V \le e^{-(Y - 1)^2/2}$. Poi un segno casuale, $+$ o $-$ con probabilità $\frac12$ ognuno, trasforma $|Z|$ in $Z$. Il tasso di accettazione è $1/M \approx 0.760$. Il test del pacchetto trova $0.7590$ in $10^5$ campioni, e i campioni superano il test della @sec:sim-testing rispetto a $\Phi$.
:::

Il rifiuto funziona anche quando $f$ è nota solo a meno di una costante moltiplicativa. Sia $\tilde f = c f$ con $c > 0$ sconosciuto, e sia $\tilde f \le \tilde M g$. Il test $V \tilde M g(Y) \le \tilde f(Y)$ è il test della @def:rejection-sampler con $M = \tilde M / c$, quindi il campionatore è corretto. Solo il costo $\tilde M / c$ è sconosciuto, e un'esecuzione lo misura. La @sec:sim-metropolis tratta densità di questo tipo con catene di Markov.

## Punti uniformi e il costo della dimensione

Per estrarre un punto uniforme in una regione $A$ dentro una scatola $B$, estrai punti uniformi in $B$ finché uno cade in $A$. Questo è il rifiuto con $f$ e $g$ densità uniformi di $A$ e $B$, e $M = \operatorname{vol}(B) / \operatorname{vol}(A)$.

In alta dimensione la stessa idea non funziona. Per la palla unitaria nel cubo $[-1, 1]^{10}$ il tasso di accettazione è circa $0.0025$, e in 20 dimensioni è circa $2.5 \cdot 10^{-8}$, perché la maggior parte del volume del cubo si trova negli angoli. L'algoritmo di Metropolis della @sec:sim-metropolis è la soluzione abituale.

::: pitfall pit:sim-wrong-envelope (Un inviluppo troppo basso)
Se $f(x) > M g(x)$ in alcuni punti, il campionatore funziona comunque e restituisce comunque numeri, ma la loro legge è sbagliata. In quei punti la probabilità di accettazione si ferma a 1, e l'uscita ha densità proporzionale a $\min(f, M g)$. Nessun messaggio di errore lo segnala. Verifica l'@eq:sim-envelope con una dimostrazione, o almeno con un calcolo di $\sup f / g$ su una griglia fitta, e verifica l'uscita come nella @sec:sim-testing.
:::

::: check chk:sim-rejection
1. Un campionatore per rifiuto accetta in media 4 proposte su 10. Quanto vale $M$, e qual è la probabilità che un campione richieda più di 3 tentativi?
2. Trova il miglior $M$ per $f(x) = 6x(1 - x)$ su $[0, 1]$ con la proposta uniforme.
3. Perché il campionatore non può usare $V \le f(Y)$ con $V$ uniforme su $[0, 1]$ quando $f$ assume valori maggiori di 1?
:::
