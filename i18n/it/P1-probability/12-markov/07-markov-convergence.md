---
title: Convergenza alla legge stazionaria
source: content/P1-probability/12-markov/07-markov-convergence.md
source_hash: "c11f547d"
translator: agent
reviewed_by: ""
---

Nella @fig:n-step le leggi si avvicinano alla legge stazionaria, nella @fig:periodic-chain no. Questa sezione dimostra che la legge di una catena finita, irriducibile e aperiodica converge alla sua legge stazionaria da qualsiasi stato iniziale. La dimostrazione non usa matrici né autovalori. Fa girare due copie della catena finché non si incontrano, un'idea di Wolfgang Doeblin del 1938 [@doeblin1938].

## Distanza tra leggi

::: definition def:total-variation (Distanza in variazione totale)
La **distanza in variazione totale** tra due leggi $\mu$ e $\nu$ su $S$ è
$$ d_{TV}(\mu, \nu) = \max_{B \subseteq S} |\mu(B) - \nu(B)| . $$
:::

::: lean def:total-variation
:::

La distanza è la massima differenza tra le probabilità che le due leggi attribuiscono a un evento. È compresa tra 0 e 1. È 0 solo quando $\mu = \nu$, ed è 1 quando le due leggi hanno la massa su insiemi disgiunti. Per $S$ infinito il massimo è un estremo superiore, ma la proposizione seguente mostra che viene raggiunto.

::: proposition prop:markov-tv-formula (Una formula per la distanza)
Sia $B^* = \{i : \mu(i) > \nu(i)\}$. Allora
$$ d_{TV}(\mu, \nu) = \mu(B^*) - \nu(B^*) = \frac12 \sum_{i \in S} |\mu(i) - \nu(i)| . $$ {#eq:markov-tv}
:::

::: proof
Lasciamo la dimostrazione all'@exr:markov-tv-formula.
:::

::: lean prop:markov-tv-formula
:::

La funzione `TV` del pacchetto Go calcola @eq:markov-tv. Nella catena del meteo, le leggi dopo un passo da sereno e da piovoso sono $(0.7, 0.2, 0.1)$ e $(0.2, 0.3, 0.5)$. La loro distanza è $\frac12 (0.5 + 0.1 + 0.4) = 0.5$, raggiunta dall'evento «sereno».

## Accoppiamento

::: definition def:coupling (Accoppiamento)
Un **accoppiamento** di due leggi $\mu$ e $\nu$ su $S$ è una coppia $(X, Y)$ di variabili aleatorie su uno stesso spazio di probabilità, con $X \sim \mu$ e $Y \sim \nu$.
:::

::: lean def:coupling
:::

Ogni coppia di leggi ha un accoppiamento: prendi $X$ e $Y$ indipendenti. Altri accoppiamenti rendono $X$ e $Y$ uguali il più spesso possibile.

::: lemma lem:coupling-inequality (Disuguaglianza di accoppiamento)
Se $(X, Y)$ è un accoppiamento di $\mu$ e $\nu$, allora $d_{TV}(\mu, \nu) \le \mathbb{P}(X \ne Y)$.
:::

::: proof
Per ogni evento $B$,
$$ \mu(B) - \nu(B) = \mathbb{P}(X \in B) - \mathbb{P}(Y \in B) \le \mathbb{P}(X \in B, Y \notin B) \le \mathbb{P}(X \ne Y) , $$
perché $\{X \in B\}$ è contenuto nell'unione di $\{X \in B, Y \notin B\}$ e $\{Y \in B\}$. Scambia $X$ e $Y$ per l'altro segno.
:::

::: lean lem:coupling-inequality
:::

Per maggiorare la distanza tra due leggi, costruisci due variabili con queste leggi che sono uguali con alta probabilità. Per le catene di Markov le variabili sono due copie della catena.

## Il teorema di convergenza

::: theorem thm:markov-convergence (Teorema di convergenza)
Sia $P$ la matrice di transizione di una catena irriducibile e aperiodica su un insieme finito $S$, con legge stazionaria $\pi$. Esistono costanti $C$ e $\alpha < 1$ tali che
$$ d_{TV}(\mu P^n, \pi) \le C \alpha^n $$
per ogni legge iniziale $\mu$ e ogni $n \ge 0$. In particolare, $P^n(i, j) \to \pi(j)$ per tutti gli stati $i$ e $j$.
:::

::: proof
Sia $\nu$ una qualsiasi legge su $S$. Sia $(X_n)$ la catena da $\mu$ e $(Y_n)$ la catena da $\nu$, indipendenti tra loro. La coppia $W_n = (X_n, Y_n)$ è una catena di Markov su $S \times S$ con matrice di transizione
$$ Q\big((x, y), (x', y')\big) = P(x, x') \, P(y, y') , $$
dato che per la @prop:markov-path la probabilità di un cammino della coppia è il prodotto delle probabilità dei cammini delle due componenti. Per induzione, $Q^n((x, y), (x', y')) = P^n(x, x') P^n(y, y')$. Per la @prop:markov-positive-power esiste un $n_0$ tale che $P^n > 0$ in ogni voce per $n \ge n_0$, quindi $Q^{n_0}$ è positiva in ogni voce e la catena delle coppie è irriducibile. Fissa uno stato $k$, e sia $T$ il primo istante $n$ tale che $X_n = Y_n$. Allora $T \le H_{(k, k)}$, il tempo di raggiungimento dello stato $(k, k)$ della catena delle coppie. Per il @lem:markov-geometric-tail per la catena delle coppie esistono $m$ e $\varepsilon > 0$ tali che $\mathbb{P}(T > tm) \le (1 - \varepsilon)^t$.

Al tempo $T$ le due copie si trovano nello stesso stato e da lì in poi hanno la stessa legge futura. Precisamente: siano $m \le n$ e $l, j \in S$. L'evento $\{T = m, X_m = l\}$ dipende solo da $W_0, \dots, W_m$ ed è contenuto in $\{W_m = (l, l)\}$. Condizionando a questo evento, la coppia riparte da $(l, l)$ per la @prop:markov-restart, quindi $X_n$ e $Y_n$ valgono $j$, tutte e due, con probabilità $P^{n-m}(l, j)$. Somma su $m \le n$ e su $l$:
$$ \mathbb{P}(X_n = j, \ T \le n) = \mathbb{P}(Y_n = j, \ T \le n) . $$
Quindi le leggi di $X_n$ e $Y_n$ differiscono solo attraverso l'evento $\{T > n\}$:
$$ \sum_j |\mathbb{P}(X_n = j) - \mathbb{P}(Y_n = j)| = \sum_j |\mathbb{P}(X_n = j, T > n) - \mathbb{P}(Y_n = j, T > n)| \le 2 \, \mathbb{P}(T > n) . $$
Per la @prop:markov-tv-formula, $d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$. Ora prendi $\nu = \pi$, così $\nu P^n = \pi$. Per $tm \le n < (t + 1) m$,
$$ d_{TV}(\mu P^n, \pi) \le (1 - \varepsilon)^t \le \frac{1}{1 - \varepsilon} \big((1 - \varepsilon)^{1/m}\big)^n , $$
che è la tesi con $C = \frac{1}{1 - \varepsilon}$ e $\alpha = (1 - \varepsilon)^{1/m}$. Le costanti $m$ ed $\varepsilon$ del lemma valgono per ogni stato iniziale della catena delle coppie, quindi $C$ e $\alpha$ non dipendono da $\mu$. Se $\mu$ è la massa puntuale in $i$, $|P^n(i, j) - \pi(j)| \le d_{TV}(\mu P^n, \pi) \to 0$.
:::

::: lean thm:markov-convergence
:::

La dimostrazione dà qualcosa di più della convergenza: $d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$ per due leggi iniziali qualsiasi. L'@exr:markov-coupling-glue costruisce l'accoppiamento del lemma alla base di questa disuguaglianza. Una catena che segue $Y$ fino all'istante $T$ e $X$ dopo è di nuovo una catena da $\nu$, e differisce da $X_n$ solo quando $T > n$.

La funzione `CouplingTime` del pacchetto Go fa girare le due copie finché non si incontrano.

::: example ex:markov-coupling-weather (Accoppiamento di due catene del meteo)
Fai partire una copia della catena del meteo da sereno e una da piovoso. La @fig:coupling mostra un'esecuzione, in cui si incontrano all'istante 6, e la coda esatta $\mathbb{P}(T > n)$, calcolata dalla catena delle coppie sulle 6 coppie con $x \ne y$. Il tempo medio d'incontro è $\mathbb{E}[T] = 3.572$, e $\mathbb{P}(T > 5) = 0.1886$. La distanza tra le due leggi dopo $n$ passi è $0.5$ a $n = 1$, $0.24$ a $n = 2$ e $0.0256$ a $n = 5$, ben sotto $\mathbb{P}(T > 5)$. Copie indipendenti sono un accoppiamento scarso: si incontrano solo per caso. Un accoppiamento migliore rende la maggiorazione più precisa.
:::

::: figure fig:coupling {fig=p1-coupling width=1}
(a) Due copie della catena del meteo, da sereno e da piovoso (S, N, P per sereno, nuvoloso, piovoso). Si muovono in modo indipendente finché non condividono per la prima volta uno stato, a $T = 6$, e poi insieme. (b) Su scala logaritmica, la coda $\mathbb{P}(T > n)$ del tempo d'incontro (punti) e la distanza $d_n$ tra le leggi dopo $n$ passi da sereno e da piovoso (cerchi). La disuguaglianza di accoppiamento pone ogni cerchio sotto il suo punto. La distanza è $0.5$, $0.24$ e $0.0121$ a $n = 1$, 2 e 6.
:::

La @fig:convergence-tv mostra la distanza dalla legge stazionaria per la catena del meteo e per la catena di Ehrenfest. Per la catena del meteo da sereno è $0.01196$ a $n = 5$, $2.837 \cdot 10^{-4}$ a $n = 10$ e $1.597 \cdot 10^{-7}$ a $n = 20$. Questi valori si riducono a ogni passo di circa il fattore $\lambda_2 = 0.4732$, il secondo autovalore della Sezione 2. La dimostrazione per accoppiamento dà un certo fattore $\alpha < 1$, e gli autovalori danno il fattore migliore.

::: figure fig:convergence-tv {fig=p1-convergence-tv width=1}
La distanza $d_{TV}(\mu P^n, \pi)$ su scala logaritmica. (a) La catena del meteo da ognuno dei suoi stati, con la linea tratteggiata $\lambda_2^n$, $\lambda_2 = 0.4732$. Da sereno la distanza è $0.01196$ a $n = 5$ e $1.597 \cdot 10^{-7}$ a $n = 20$. (b) La catena di Ehrenfest con 3 palline dallo stato 0 (cerchi) ha periodo 2, e la sua distanza resta a $\frac12$ per $n \ge 2$. La catena pigra $\frac12 (P + I)$ (punti) è aperiodica, e la sua distanza decresce come $\left(\frac23\right)^n$; è $\frac{8}{81}$ a $n = 5$.
:::

La catena di Ehrenfest periodica mostra perché il teorema richiede l'aperiodicità. Da 0, a ogni istante pari la catena è in $\{0, 2\}$, che ha probabilità stazionaria $\frac18 + \frac38 = \frac12$, quindi la distanza è almeno $\frac12$. Due copie da 0 e da 1 non si incontrano mai: i loro stati hanno sempre parità diverse. La catena pigra resta ferma con probabilità $\frac12$, le copie possono incontrarsi, e la distanza tende a 0.

Quanti passi servono perché la distanza sia piccola? Il tempo di mescolamento è il primo $n$ tale che $d_{TV}(\mu P^n, \pi) \le \frac14$ per tutte le leggi iniziali $\mu$. È la domanda principale della teoria moderna delle catene di Markov, nel libro di David Levin, Yuval Peres e Elizabeth Wilmer [@levin2017]. Una risposta famosa: bastano circa 7 mescolate all'americana per un mazzo di 52 carte.

::: pitfall pit:markov-convergence-path
Il teorema riguarda le leggi, non i cammini. La legge di $X_n$ converge a $\pi$, ma la catena stessa continua a muoversi: il meteo continua a cambiare per sempre, e $X_n$ non ha un limite. Ciò che converge è la probabilità di ogni stato. Inoltre, la velocità nel teorema dipende dalla catena. Una catena che passa di rado tra due gruppi di stati si mescola lentamente, anche quando è irriducibile e aperiodica.
:::

::: check chk:markov-convergence
1. Calcola $d_{TV}(\mu, \nu)$ per $\mu = (0.5, 0.3, 0.2)$ e $\nu = (0.2, 0.3, 0.5)$.
2. Per la catena del meteo, calcola $d_{TV}(P(0, \cdot), \pi)$ con $\pi = \frac{1}{46}(21, 13, 12)$.
3. Perché due copie indipendenti della passeggiata aleatoria semplice sul ciclo con 6 vertici, partite da vertici adiacenti, non si incontrano mai?
:::
