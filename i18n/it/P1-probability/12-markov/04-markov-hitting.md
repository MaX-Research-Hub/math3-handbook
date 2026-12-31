---
title: Probabilità di raggiungimento e analisi del primo passo
source: content/P1-probability/12-markov/04-markov-hitting.md
source_hash: "829e22b4"
translator: agent
reviewed_by: ""
---

Dove porta una catena, e quanto tempo ci mette? Un giocatore vuole conoscere la probabilità di rovina e la durata del gioco. Sono domande sul primo istante in cui la catena entra in un insieme di stati. Questa sezione risponde con una sola idea: guarda il primo passo, poi usa il fatto che la catena riparte.

::: definition def:hitting-probability (Tempo di raggiungimento e probabilità di raggiungimento)
Sia $A$ un insieme di stati. Il tempo di raggiungimento di $A$ è
$$ H_A = \min\{n \ge 0 : X_n \in A\} , $$
con $H_A = \infty$ se la catena non entra mai in $A$. Per ogni stato $i$, la **probabilità di raggiungimento** di $A$ da $i$ è $h_i = \mathbb{P}_i(H_A < \infty)$, e il tempo medio di raggiungimento è $k_i = \mathbb{E}_i[H_A]$, un numero in $[0, \infty]$.
:::

::: lean def:hitting-probability
:::

Se $i \in A$, allora $H_A = 0$, quindi $h_i = 1$ e $k_i = 0$. La media $k_i$ è $\infty$ quando $h_i < 1$, poiché $H_A = \infty$ con probabilità positiva. Può essere $\infty$ anche quando $h_i = 1$.

## Le equazioni del primo passo

::: theorem thm:first-step-analysis (Analisi del primo passo)
Sia $A$ un insieme di stati.

1. Le probabilità di raggiungimento soddisfano
$$ h_i = 1 \quad (i \in A) , \qquad h_i = \sum_{j \in S} P(i, j) \, h_j \quad (i \notin A) . $$ {#eq:markov-hit-eq}
Inoltre, $(h_i)$ è la soluzione minima non negativa di queste equazioni: ogni famiglia $(x_i)$ di numeri $x_i \ge 0$ che soddisfa l'@eq:markov-hit-eq ha $x_i \ge h_i$ per ogni $i$.
2. I tempi medi di raggiungimento soddisfano
$$ k_i = 0 \quad (i \in A) , \qquad k_i = 1 + \sum_{j \notin A} P(i, j) \, k_j \quad (i \notin A) , $$ {#eq:markov-time-eq}
e $(k_i)$ è la soluzione minima con valori in $[0, \infty]$.
:::

::: proof
Parte 1, le equazioni. Sia $i \notin A$. Allora $H_A \ge 1$, e $H_A < \infty$ esattamente quando la catena $X_1, X_2, \dots$ entra in $A$. Applica la formula della probabilità totale (@thm:total-probability) condizionando al valore di $X_1$. Dato $X_1 = j$, la catena dopo il tempo 1 è la catena partita da $j$, per la @prop:markov-restart. Quindi
$$ h_i = \sum_j \mathbb{P}_i(X_1 = j) \, \mathbb{P}_i(H_A < \infty \mid X_1 = j) = \sum_j P(i, j) \, h_j . $$
I termini con $P(i, j) = 0$ valgono 0, e le probabilità condizionate servono solo dove $P(i, j) > 0$.

Parte 1, minimalità. Sia $(x_i)$ una soluzione non negativa. Mostriamo che $x_i \ge \mathbb{P}_i(H_A \le n)$ per ogni $n \ge 0$ e ogni $i$, per induzione su $n$. Per $n = 0$, $\mathbb{P}_i(H_A \le 0)$ vale 1 per $i \in A$ e 0 altrimenti, e $x_i = 1$ su $A$ e $x_i \ge 0$ altrimenti. Supponi che l'enunciato valga per $n$. Per $i \in A$ tutti e due i membri valgono 1. Per $i \notin A$, l'argomento del primo passo dà $\mathbb{P}_i(H_A \le n + 1) = \sum_j P(i, j) \mathbb{P}_j(H_A \le n)$, quindi
$$ x_i = \sum_j P(i, j) \, x_j \ge \sum_j P(i, j) \, \mathbb{P}_j(H_A \le n) = \mathbb{P}_i(H_A \le n + 1) . $$
Gli eventi $\{H_A \le n\}$ crescono con $n$, e la loro unione è $\{H_A < \infty\}$. Per la continuità della probabilità (@thm:continuity-of-probability), $\mathbb{P}_i(H_A \le n) \to h_i$, quindi $x_i \ge h_i$.

La Parte 2 usa la formula della coda (@prop:tail-formula) e lo stesso argomento del primo passo. La lasciamo all'@exr:markov-mean-time-eq.
:::

::: lean thm:first-step-analysis
:::

Questo metodo è l'**analisi del primo passo**. La minimalità è importante quando le equazioni hanno più di una soluzione. Questo accade quando la catena può evitare $A$ per sempre a partire da alcuni stati.

::: example ex:markov-hitting (Raggiungimento di uno stato assorbente)
Nella catena dell'@ex:markov-classes, sia $A = \{5\}$. Le equazioni @eq:markov-hit-eq sono
$$ h_1 = \tfrac12 h_2 + \tfrac12 h_3 , \quad h_2 = \tfrac13 h_1 + \tfrac13 h_2 + \tfrac13 h_5 , \quad h_3 = h_4 , \quad h_4 = \tfrac12 h_3 + \tfrac12 h_4 , \quad h_5 = 1 . $$
Le equazioni per 3 e 4 sono soddisfatte da $h_3 = h_4 = c$ per ogni $c$ in $[0, 1]$. La soluzione minima ha $c = 0$, ed è giusto così: da $\{3, 4\}$ la catena non esce mai dalla sua classe chiusa. Con $h_3 = 0$, le prime due equazioni danno $h_1 = \frac12 h_2$ e $\frac23 h_2 = \frac13 h_1 + \frac13$. Quindi $h_2 = \frac23$ e $h_1 = \frac13$, come nella @fig:classes. La catena partita da 1 termina in $\{3, 4\}$ con probabilità $\frac23$.
:::

## La rovina del giocatore

Prendi il giocatore della Sezione 1: ha $i$ euro, vince ogni partita con probabilità $p$ e lo perde con probabilità $q = 1 - p$, e si ferma a 0 oppure a $N$. Sia $r_i$ la probabilità di rovina, cioè la probabilità di raggiungimento di $\{0\}$ da $i$, e sia $k_i$ la durata media del gioco, cioè il tempo medio di raggiungimento di $\{0, N\}$.

::: proposition prop:gamblers-ruin (Rovina del giocatore)
Sia $\rho = q / p$. Per $0 \le i \le N$,
$$ r_i = \begin{cases} \dfrac{\rho^i - \rho^N}{1 - \rho^N} , & p \ne \frac12 , \\[2ex] 1 - \dfrac{i}{N} , & p = \frac12 , \end{cases} \qquad k_i = \begin{cases} \dfrac{i}{q - p} - \dfrac{N}{q - p} \cdot \dfrac{1 - \rho^i}{1 - \rho^N} , & p \ne \frac12 , \\[2ex] i (N - i) , & p = \frac12 . \end{cases} $$
:::

::: proof
Per il @thm:first-step-analysis, $r_0 = 1$, $r_N = 0$, e $r_i = p \, r_{i+1} + q \, r_{i-1}$ per $0 < i < N$. Questa è la [[linear-recurrence|ricorrenza lineare]] $p \, r_{i+1} - r_i + q \, r_{i-1} = 0$ del secondo ordine (@def:linear-recurrence). Il suo polinomio caratteristico $p x^2 - x + q = (x - 1)(p x - q)$ ha radici 1 e $\rho$. Per $p \ne \frac12$ le radici sono distinte, e per il @thm:distinct-roots-solution, $r_i = a + b \rho^i$. Le condizioni $a + b = 1$ e $a + b \rho^N = 0$ danno $b = \frac{1}{1 - \rho^N}$ e $a = -\frac{\rho^N}{1 - \rho^N}$. Per $p = \frac12$ la radice 1 è doppia, e per il @thm:repeated-roots-solution, $r_i = a + b i$, quindi $a = 1$ e $b = -\frac1N$. In tutti e due i casi i due valori agli estremi determinano $a$ e $b$, quindi la ricorrenza con i valori $r_0 = 1$ e $r_N = 0$ ha una sola soluzione. Le probabilità di raggiungimento sono una soluzione, quindi sono questa.

Per $k_i$, l'@eq:markov-time-eq con $A = \{0, N\}$ dà $k_0 = k_N = 0$ e $k_i = 1 + p \, k_{i+1} + q \, k_{i-1}$ per $0 < i < N$. Questa ricorrenza è non omogenea (@thm:inhomogeneous-solution). Per $p \ne \frac12$, la successione $\frac{i}{q - p}$ è una soluzione: $p \frac{i + 1}{q - p} + q \frac{i - 1}{q - p} + 1 = \frac{i - (q - p)}{q - p} + 1 = \frac{i}{q - p}$. Per $p = \frac12$, la successione $-i^2$ è una soluzione: $-\frac12 (i + 1)^2 - \frac12 (i - 1)^2 + 1 = -i^2$. Aggiungi la soluzione generale della ricorrenza omogenea, trovata nella prima parte, e imponi i valori in 0 e in $N$: ottieni le formule. Sono finite e non negative. Le vere medie $k_i$ sono la soluzione minima, quindi sono finite, e allora sono una soluzione finita della ricorrenza con gli stessi valori agli estremi. Quella soluzione è unica, quindi i $k_i$ sono dati dalle formule.
:::

::: lean prop:gamblers-ruin
:::

Il gioco termina con probabilità 1, poiché $k_i < \infty$. Quindi la probabilità che il giocatore raggiunga $N$ è $1 - r_i$. In un gioco equo da $i = 5$ con $N = 10$, la rovina ha probabilità $\frac12$ e il gioco dura in media $5 \cdot 5 = 25$ partite. La @fig:gamblers-ruin mostra quanto conta un piccolo squilibrio. Con $p = 0.45$, vicino a un gioco equo, la probabilità di rovina da 5 sale a $0.7317$. Ogni partita costa in media al giocatore $q - p = 0.1$ euro, e in circa 23 partite il costo si accumula.

::: figure fig:gamblers-ruin {fig=p1-gamblers-ruin width=1}
La rovina del giocatore con obiettivo $N = 10$, per le probabilità di vittoria $p = \frac12$, $0.45$ e $0.4$. (a) La probabilità di rovina $r_i$ in funzione del punto di partenza $i$. Da $i = 5$ vale $0.5$, $0.7317$ e $0.8836$. (b) La durata media $k_i$ del gioco. Da $i = 5$ vale 25, 23.2 e 19.2 partite. I punti sono le formule della @prop:gamblers-ruin.
:::

Il test `TestRuin` del pacchetto Go gioca $10^5$ volte da $i = 5$ con $N = 10$. Per $p = \frac12$ la frazione di rovine è $0.4991$ e la durata media è $24.88$. Per $p = 0.45$ la frazione è $0.7310$, contro il valore esatto $0.7317$, e la durata media è $23.16$, contro $23.17$.

Ora supponi che il casinò sia infinitamente ricco: fai tendere $N \to \infty$ con $i$ fisso. La passeggiata su $\{0, 1, 2, \dots\}$ che si ferma a 0 raggiunge 0 prima di $N$ su eventi che crescono con $N$. La loro unione è l'evento che la passeggiata raggiunga 0, perché ha bisogno di almeno $N - i$ passi per raggiungere $N$. Per la continuità della probabilità, la probabilità di rovina è il limite di $r_i$:
$$ \lim_{N \to \infty} r_i = \begin{cases} 1 , & p \le \frac12 , \\ \rho^i = \left(\frac{q}{p}\right)^i , & p > \frac12 . \end{cases} $$
Per $p < \frac12$, $\rho > 1$, e $\frac{\rho^i - \rho^N}{1 - \rho^N} \to 1$. Un giocatore in un gioco equo contro un avversario infinitamente ricco va in rovina con probabilità 1, anche se il gioco è equo a ogni passo. Con $p = 0.6$ e $i = 5$ sopravvive per sempre con probabilità $1 - (2/3)^5 \approx 0.868$.

::: pitfall pit:markov-hit-not-unique
Le equazioni del primo passo da sole non determinano le probabilità di raggiungimento. Nell'@ex:markov-hitting, ogni costante $h_3 = h_4 = c$ soddisfa le equazioni per la classe chiusa $\{3, 4\}$. Un altro caso è la passeggiata su $\{0, 1, 2, \dots\}$ con $p > \frac12$: la costante $h_i = 1$ soddisfa l'@eq:markov-hit-eq per $A = \{0\}$, e la soddisfa anche $h_i = \rho^i$. La risposta corretta è la soluzione minima non negativa, $\rho^i$. Controlla sempre quale soluzione richiede il problema.
:::

::: check chk:markov-hitting
1. Nella rovina del giocatore con $p = \frac12$ e $N = 4$, trova $r_1$ e $k_2$ dalle equazioni del primo passo, senza usare formule.
2. Lancia una moneta equilibrata finché non escono tre teste di fila. Scrivi le equazioni del primo passo per il numero medio di lanci.
3. Nella catena del meteo, trova il numero medio di giorni da un giorno nuvoloso al primo giorno di sole.
:::
