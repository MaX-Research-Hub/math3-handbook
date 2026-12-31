---
title: Distribuzioni stazionarie
source: content/P1-probability/12-markov/06-markov-stationary.md
source_hash: "1d13e2eb"
translator: agent
reviewed_by: ""
---

Nella @fig:n-step la legge del meteo dopo $n$ giorni si stabilizza su $\frac{1}{46}(21, 13, 12)$. Una legge che la catena, una volta raggiunta, mantiene è una legge stazionaria. Questa sezione mostra che una catena irriducibile finita ne ha esattamente una, e collega questa legge ai tempi medi di ritorno.

::: definition def:stationary-distribution (Distribuzione stazionaria)
Una legge $\pi$ su $S$ è una **distribuzione stazionaria**, o legge stazionaria, della matrice di transizione $P$ se
$$ \sum_{i \in S} \pi(i) \, P(i, j) = \pi(j) \quad \text{per ogni } j \in S . $$ {#eq:markov-stationary}
Con i vettori riga si scrive $\pi P = \pi$.
:::

::: lean def:stationary-distribution
:::

Se $X_0$ ha legge $\pi$, allora $X_1$ ha legge $\pi P = \pi$ per il @thm:chapman-kolmogorov, e per induzione ogni $X_n$ ha legge $\pi$. Vale di più. Per la @prop:markov-path, la successione $X_1, X_2, \dots$ è una catena con matrice di transizione $P$ e legge iniziale $\pi P = \pi$. Ha quindi la stessa legge di $X_0, X_1, \dots$: una catena che parte da $\pi$ ha lo stesso aspetto a ogni istante. La catena continua a muoversi; solo la sua legge resta fissa.

L'equazione @eq:markov-stationary è un bilancio di flussi. Immagina $\pi(i)$ come una quantità di sabbia in $i$ e sposta a ogni passo la frazione $P(i, j)$ verso $j$. La sabbia che arriva in $j$ è $\sum_i \pi(i) P(i, j)$ e la legge è stazionaria quando questa quantità è uguale alla sabbia che c'era prima.

::: example ex:markov-weather-stationary (La legge stazionaria del meteo)
Per la catena del meteo, le equazioni @eq:markov-stationary sono
$$ \pi_0 = 0.7 \pi_0 + 0.3 \pi_1 + 0.2 \pi_2 , \quad \pi_1 = 0.2 \pi_0 + 0.4 \pi_1 + 0.3 \pi_2 , \quad \pi_2 = 0.1 \pi_0 + 0.3 \pi_1 + 0.5 \pi_2 . $$
La somma delle tre equazioni è $\pi_0 + \pi_1 + \pi_2 = \pi_0 + \pi_1 + \pi_2$, quindi una segue dalle altre due. Usa le prime due insieme alla condizione $\pi_0 + \pi_1 + \pi_2 = 1$. La prima dà $3 \pi_0 = 3 \pi_1 + 2 \pi_2$, e la seconda dà $6 \pi_1 = 2 \pi_0 + 3 \pi_2$. La loro soluzione è proporzionale a $(21, 13, 12)$, quindi
$$ \pi = \left(\tfrac{21}{46}, \tfrac{13}{46}, \tfrac{12}{46}\right) \approx (0.4565, 0.2826, 0.2609) . $$
Controlla la terza equazione: $0.1 \cdot 21 + 0.3 \cdot 13 + 0.5 \cdot 12 = 2.1 + 3.9 + 6 = 12$.
:::

::: example ex:markov-ehrenfest-stationary (Le urne di Ehrenfest)
Per la catena di Ehrenfest con $M$ palline, la legge $\pi(k) = \binom{M}{k} 2^{-M}$ è stazionaria. Questa è la [[binomial-distribution|legge binomiale]] con parametri $M$ e $\frac12$ (@def:binomial): ogni pallina si trova nell'urna sinistra con probabilità $\frac12$, in modo indipendente. Per verificare @eq:markov-stationary, lo stato $k$ si raggiunge da $k - 1$ e da $k + 1$:
$$ \binom{M}{k - 1} \frac{M - k + 1}{M} + \binom{M}{k + 1} \frac{k + 1}{M} = \binom{M}{k} \frac{k}{M} + \binom{M}{k} \frac{M - k}{M} = \binom{M}{k} , $$
con le identità $\binom{M}{k-1}(M - k + 1) = \binom{M}{k} k$ e $\binom{M}{k+1}(k + 1) = \binom{M}{k}(M - k)$. Per $M = 3$ la legge è $\frac18 (1, 3, 3, 1)$.
:::

## Esistenza e unicità

Una catena irriducibile finita torna in fretta in ogni stato. Il lemma seguente rende questo preciso. Per uno stato $k$, ricorda il tempo di raggiungimento $H_k = H_{\{k\}}$ della Sezione 4 e il tempo di ritorno $T_k$ della Sezione 5.

::: lemma lem:markov-geometric-tail (I tempi di raggiungimento hanno code geometriche)
Sia la catena irriducibile su un insieme finito $S$, e sia $k$ uno stato. Esistono un intero $m \ge 1$ e un numero $\varepsilon > 0$ tali che $\mathbb{P}_i(H_k > tm) \le (1 - \varepsilon)^t$ per ogni stato $i$ e ogni $t \ge 0$. In particolare, $\mathbb{E}_i[H_k] \le \frac{m}{\varepsilon}$ e $\mathbb{E}_k[T_k] < \infty$.
:::

::: proof
Lasciamo la dimostrazione all'@exr:markov-geometric-tail.
:::

::: lean lem:markov-geometric-tail
:::

::: theorem thm:stationary-exists-unique (Esistenza e unicità della legge stazionaria)
Una catena irriducibile su un insieme finito $S$ ha esattamente una distribuzione stazionaria $\pi$. Soddisfa $\pi(k) > 0$ per ogni $k$, e
$$ \pi(k) = \frac{1}{\mathbb{E}_k[T_k]} . $$ {#eq:markov-kac}
:::

::: proof
Esistenza. Fissa uno stato $k$ e, per ogni $j$, sia $\nu(j)$ il numero medio di visite a $j$ in un'escursione da $k$, negli istanti $0, 1, \dots, T_k - 1$:
$$ \nu(j) = \sum_{n=0}^{\infty} \mathbb{P}_k(X_n = j, \ n < T_k) . $$
Allora $\nu(k) = 1$, poiché l'unica visita a $k$ prima di $T_k$ avviene all'istante 0. Inoltre $\sum_j \nu(j) = \sum_n \mathbb{P}_k(T_k > n) = \mathbb{E}_k[T_k]$ per la formula della coda, ed è un numero finito per il @lem:markov-geometric-tail.

Ora conta le visite negli istanti $1, \dots, T_k$ invece che in $0, \dots, T_k - 1$. La catena si trova in $k$ agli istanti 0 e $T_k$, e in nessun istante intermedio, quindi il conteggio non cambia per nessun $j$:
$$ \nu(j) = \sum_{n=1}^{\infty} \mathbb{P}_k(X_n = j, \ n \le T_k) . $$
L'evento $\{n \le T_k\}$ afferma che $X_1, \dots, X_{n-1}$ non sono uguali a $k$. Quindi $\{X_{n-1} = i, \ n \le T_k\}$ dipende solo da $X_0, \dots, X_{n-1}$ e, dato questo evento, $X_n = j$ ha probabilità $P(i, j)$ per la @prop:markov-restart. Somma sui valori $i$ di $X_{n-1}$:
$$ \nu(j) = \sum_{n=1}^{\infty} \sum_i \mathbb{P}_k(X_{n-1} = i, \ n - 1 < T_k) \, P(i, j) = \sum_i \nu(i) \, P(i, j) . $$
Quindi $\pi = \nu / \mathbb{E}_k[T_k]$ è una legge stazionaria, con $\pi(k) = \frac{1}{\mathbb{E}_k[T_k]}$.

Unicità. Sia $\pi$ una legge stazionaria qualsiasi e fai funzionare la catena con $X_0 \sim \pi$. Fissa $k$. Per $s \ge 0$ sia $b_s = \mathbb{P}_\pi(X_0 \ne k, X_1 \ne k, \dots, X_s \ne k)$, e poni $b_{-1} = 1$. Per $n \ge 1$,
$$ \mathbb{P}_\pi(X_0 = k, X_1 \ne k, \dots, X_{n-1} \ne k) = \mathbb{P}_\pi(X_1 \ne k, \dots, X_{n-1} \ne k) - b_{n-1} = b_{n-2} - b_{n-1} , $$
dove l'ultimo passo usa il fatto che $X_1, X_2, \dots$ ha la stessa legge di $X_0, X_1, \dots$. Il primo membro è $\pi(k) \mathbb{P}_k(T_k \ge n)$. Somma per $n = 1, \dots, N$: il secondo membro è una somma telescopica:
$$ \pi(k) \sum_{n=1}^{N} \mathbb{P}_k(T_k \ge n) = 1 - b_{N-1} . $$
Per $N \to \infty$, il primo membro tende a $\pi(k) \mathbb{E}_k[T_k]$ per la formula della coda. A destra, $b_{N-1} \le \sum_i \pi(i) \mathbb{P}_i(H_k > N - 1)$, che tende a 0 per il @lem:markov-geometric-tail. Quindi $\pi(k) \mathbb{E}_k[T_k] = 1$ per ogni $k$. Questo determina $\pi$, quindi la legge stazionaria è unica, ed è quella della parte di esistenza.
:::

::: lean thm:stationary-exists-unique
:::

La formula @eq:markov-kac è il lemma di Kac, dal nome di Mark Kac, che lo dimostrò nel 1947 per processi stazionari generali [@kac1947]. Trasforma una legge in un tempo: uno stato con probabilità stazionaria $\pi(k)$ viene visitato in media una volta ogni $\frac{1}{\pi(k)}$ passi. Nella catena del meteo, tra un giorno di pioggia e il prossimo passano in media $\frac{46}{12} \approx 3.83$ giorni, e tra un giorno di sole e il prossimo $\frac{46}{21} \approx 2.19$ giorni.

## Calcolo della legge stazionaria

Per una catena piccola, risolvi le equazioni lineari @eq:markov-stationary con la condizione $\sum_i \pi(i) = 1$, come nell'@ex:markov-weather-stationary. Per una catena grande, fai avanzare una legge passo dopo passo finché non cambia più. La Sezione 7 dimostra che la legge converge quando la catena è aperiodica.

::: algorithm alg:power-iteration (Iterazione delle potenze)
Input: una matrice di transizione $P$ sugli stati $0, \dots, m - 1$, una tolleranza $\delta > 0$, un numero massimo di passi. Output: un'approssimazione della legge stazionaria.

1. Sia $\mu$ la legge uniforme, $\mu(i) = \frac1m$.
2. Ripeti:
3. | Calcola $\mu' = \mu P$, cioè $\mu'(j) = \sum_i \mu(i) P(i, j)$.
4. | Se $\frac12 \sum_j |\mu'(j) - \mu(j)| < \delta$, restituisci $\mu'$.
5. | Poni $\mu = \mu'$.
:::

::: lean alg:power-iteration
:::

La quantità nel passo 4 è la distanza della Sezione 7 fra due leggi. Il metodo `PowerIteration` del pacchetto Go è l'algoritmo, con `Forward` per il passo 3.

Per la catena del meteo con $\delta = 10^{-12}$, il metodo si ferma dopo 35 passi e il suo risultato coincide con $\frac{1}{46}(21, 13, 12)$ a 11 decimali. L'errore si riduce del fattore $0.4732$ a ogni passo, il secondo autovalore della Sezione 2, e $0.4732^{35} \approx 4 \cdot 10^{-12}$.

## Spazi di stati infiniti

Su un insieme infinito $S$ una catena irriducibile può non avere una legge stazionaria. La passeggiata aleatoria semplice su $\mathbb{Z}$ non ne ha nessuna. Per questa catena l'@eq:markov-stationary si scrive $\pi(j) = \frac12 \pi(j - 1) + \frac12 \pi(j + 1)$, quindi $\pi(j + 1) - \pi(j) = \pi(j) - \pi(j - 1)$: le differenze sono costanti, e $\pi(j) = a + bj$. Una legge è non negativa per ogni $j$, quindi $b = 0$, e allora $\sum_j \pi(j)$ vale 0 oppure $\infty$, mai 1. La risposta generale è la seguente. Una catena irriducibile su un insieme numerabile ha una legge stazionaria se e solo se i suoi stati sono ricorrenti positivi, e in tal caso la legge è unica ed è data dall'@eq:markov-kac [@norris1997]. La passeggiata su $\mathbb{Z}$ è ricorrente nulla (@ex:markov-walk-null), e per questo non ha legge stazionaria.

::: pitfall pit:markov-stationary-not-limit
Una legge stazionaria non è per forza un limite. La catena di Ehrenfest ha legge stazionaria $\frac18(1, 3, 3, 1)$ per $M = 3$. Ma partendo dallo stato 0 la legge di $X_n$ non converge: agli istanti pari la catena è in $\{0, 2\}$, e a quelli dispari in $\{1, 3\}$. Inoltre una catena riducibile può avere molte leggi stazionarie. Nella catena dell'@ex:markov-classes, la massa puntuale in 5 è stazionaria, e lo è anche la legge uniforme su $\{3, 4\}$.
:::

::: check chk:markov-stationary
1. Trova la legge stazionaria della catena dell'@ex:markov-three, e il tempo medio di ritorno allo stato 1.
2. Una catena a due stati ha $P(0, 1) = a$ e $P(1, 0) = b$, con $0 < a, b \le 1$. Trova la sua legge stazionaria.
3. Usa l'@eq:markov-kac per trovare il tempo medio di ritorno allo stato 1 della catena di Ehrenfest con $M = 3$.
:::
