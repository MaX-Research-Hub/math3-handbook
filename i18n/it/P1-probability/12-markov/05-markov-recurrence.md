---
title: Ricorrenza e transitorietà
source: content/P1-probability/12-markov/05-markov-recurrence.md
source_hash: "1ebc89da"
translator: agent
reviewed_by: ""
---

Una catena partita da $i$ può tornare in $i$ con certezza, oppure può avere una probabilità positiva di uscire per sempre. Questa sezione distingue i due casi con un test sui numeri $P^n(i, i)$. Risponde poi a una domanda di George Pólya: una passeggiata aleatoria su un reticolo torna al punto di partenza?

## Ritorni a uno stato

Per uno stato $i$, il tempo di ritorno è
$$ T_i = \min\{n \ge 1 : X_n = i\} , $$
con $T_i = \infty$ se la catena non torna mai. Nota che $n \ge 1$: il tempo 0 non conta, mentre conta nel tempo di raggiungimento della Sezione 4. Sia $f_i = \mathbb{P}_i(T_i < \infty)$ la probabilità di ritorno.

::: definition def:recurrent-state (Stati ricorrenti e transitori)
Uno stato $i$ è **ricorrente** se $f_i = 1$, cioè la catena partita da $i$ torna in $i$ con probabilità 1. È **transitorio** se $f_i < 1$.
:::

::: lean def:recurrent-state
:::

La catena visita uno stato ricorrente infinite volte. Visita uno stato transitorio solo un numero finito di volte.

::: proposition prop:markov-returns-geometric (Il numero dei ritorni)
Sia $R_i$ il numero di volte $n \ge 1$ con $X_n = i$. Allora $\mathbb{P}_i(R_i \ge k) = f_i^k$ per ogni $k \ge 0$. Quindi se $i$ è ricorrente, $R_i = \infty$ con probabilità 1. Se $i$ è transitorio, $R_i$ è finito con probabilità 1, e $\mathbb{P}_i(R_i = k) = f_i^k (1 - f_i)$: il numero dei ritorni è geometrico con media $\frac{f_i}{1 - f_i}$.
:::

::: proof
Per induzione su $k$; per $k = 0$ i due membri valgono 1. Sia $A_m$ l'evento che il $k$-esimo ritorno in $i$ avvenga al tempo $m$. Dipende solo da $X_0, \dots, X_m$, e $A_m \subset \{X_m = i\}$. Condizionando a $A_m$ con $\mathbb{P}_i(A_m) > 0$, la catena dopo $m$ è la catena partita da $i$, per la @prop:markov-restart. Quindi torna ancora una volta con probabilità $f_i$, e
$$ \mathbb{P}_i(R_i \ge k + 1) = \sum_m \mathbb{P}_i(A_m) \, f_i = \mathbb{P}_i(R_i \ge k) \, f_i = f_i^{k+1} . $$
L'evento $\{R_i = \infty\}$ è l'intersezione degli eventi $\{R_i \ge k\}$, che decrescono in $k$. Per la continuità della probabilità, $\mathbb{P}_i(R_i = \infty) = \lim f_i^k$, che vale 1 per $f_i = 1$ e 0 per $f_i < 1$. La legge e la media di $R_i$ per $f_i < 1$ seguono da $\mathbb{P}_i(R_i = k) = f_i^k - f_i^{k+1}$ e dalla formula della coda (@prop:tail-formula): $\mathbb{E}_i[R_i] = \sum_{k \ge 1} f_i^k = \frac{f_i}{1 - f_i}$.
:::

::: lean prop:markov-returns-geometric
:::

La probabilità di ritorno $f_i$ è difficile da calcolare direttamente. I numeri $P^n(i, i)$ sono più facili da trovare, e il teorema che segue collega le due quantità.

::: theorem thm:recurrence-criterion (Criterio di ricorrenza)
Uno stato $i$ è ricorrente se e solo se
$$ \sum_{n=0}^{\infty} P^n(i, i) = \infty . $$
Se $i$ è transitorio, la somma vale $\frac{1}{1 - f_i}$.
:::

::: proof
Poni $u_n = P^n(i, i)$ e $g_m = \mathbb{P}_i(T_i = m)$ per $m \ge 1$, così $u_0 = 1$ e $\sum_m g_m = f_i$. Per $n \ge 1$, scomponi l'evento $\{X_n = i\}$ secondo il tempo $m \le n$ del primo ritorno. Condizionando a $T_i = m$, la catena riparte da $i$ al tempo $m$, per la @prop:markov-restart, quindi si trova in $i$ al tempo $n$ con probabilità $u_{n-m}$. Quindi
$$ u_n = \sum_{m=1}^{n} g_m \, u_{n-m} \qquad (n \ge 1) . $$ {#eq:markov-renewal}
Sia $U_N = \sum_{n=0}^{N} u_n$. Somma l'@eq:markov-renewal per $n = 1, \dots, N$ e raggruppa i termini con lo stesso $m$:
$$ U_N - 1 = \sum_{m=1}^{N} g_m \, U_{N-m} . $$ {#eq:markov-renewal-sum}
Ogni $U_{N-m}$ è al più $U_N$, quindi $U_N - 1 \le f_i U_N$.

Se $f_i < 1$, questo dà $U_N \le \frac{1}{1 - f_i}$ per ogni $N$. Quindi la serie converge, e $i$ è transitorio con somma finita.

Se $f_i = 1$, supponi che la serie converga, con somma $U$. Fissato $M$, considera solo i termini $m \le M$ dell'@eq:markov-renewal-sum, per $N \ge M$: $U_N - 1 \ge \sum_{m=1}^{M} g_m U_{N-M}$. Al limite per $N \to \infty$: $U - 1 \ge \left(\sum_{m=1}^{M} g_m\right) U$. Al limite per $M \to \infty$: $U - 1 \ge f_i U = U$. Questo è falso, quindi la serie diverge.

Per la somma esatta nel caso transitorio, fai tendere $N \to \infty$ nell'@eq:markov-renewal-sum. Il secondo membro tende a $f_i U$: è al più $f_i U$, e almeno $\sum_{m \le M} g_m U_{N - M}$ per ogni $M$ fissato. Quindi $U - 1 = f_i U$.
:::

::: lean thm:recurrence-criterion
:::

Per la linearità del valore atteso (@thm:linearity-expectation), $U_N$ è il numero medio di visite in $i$ nei tempi $0, 1, \dots, N$. Quindi il criterio dice: $i$ è ricorrente quando il numero medio di visite è infinito.

La ricorrenza, come il periodo, è la stessa per tutti gli stati di una classe.

::: proposition prop:markov-recurrence-class (La ricorrenza è una proprietà di classe)
Se $i \leftrightarrow j$ e $i$ è ricorrente, allora $j$ è ricorrente. Una classe non chiusa è transitoria. Una classe chiusa finita è ricorrente. In particolare, ogni stato di una catena finita irriducibile è ricorrente.
:::

::: proof
Siano $a, b$ tali che $P^a(j, i) > 0$ e $P^b(i, j) > 0$. Per l'@eq:markov-ck-lower, $P^{a+n+b}(j, j) \ge P^a(j, i) \, P^n(i, i) \, P^b(i, j)$. Somma su $n$: la somma dei $P^m(j, j)$ è almeno la costante positiva $P^a(j, i) P^b(i, j)$ moltiplicata per $\sum_n P^n(i, i) = \infty$.

Sia $C$ una classe non chiusa: esistono $i \in C$ e $j \notin C$ con $P(i, j) > 0$. Allora $j$ non raggiunge $i$, altrimenti $i \leftrightarrow j$. La catena da $i$ va in $j$ al primo passo con probabilità $P(i, j)$, e da lì in poi non visita mai $i$. Quindi $1 - f_i \ge P(i, j) > 0$.

Sia $C$ una classe chiusa finita e $i \in C$. La catena da $i$ resta in $C$, quindi $\sum_{j \in C} P^n(i, j) = 1$ per ogni $n$, e $\sum_{j \in C} \sum_n P^n(i, j) = \infty$. Una somma finita di serie è infinita solo se una delle serie è infinita, quindi $\sum_n P^n(i, j) = \infty$ per qualche $j \in C$. Prendi $a$ tale che $P^a(j, i) > 0$, che esiste perché $C$ è una classe. Per l'@eq:markov-ck-lower, $P^{a+n}(j, j) \ge P^a(j, i) P^n(i, j)$, e sommando su $n$ ottieni $\sum_m P^m(j, j) = \infty$. Quindi $j$ è ricorrente, e $i$ è ricorrente per la prima parte.
:::

::: lean prop:markov-recurrence-class
:::

Nella catena dell'@ex:markov-classes, gli stati 1 e 2 sono transitori, e gli stati 3, 4 e 5 sono ricorrenti. Nella rovina del giocatore, gli stati $1, \dots, N - 1$ sono transitori. Uno stato transitorio di una catena finita viene lasciato per sempre: la catena trascorre solo un numero finito di passi negli stati transitori, e poi si trova in una classe chiusa.

## Il teorema di Pólya

Nel 1921 Pólya si chiese se la passeggiata aleatoria semplice sul reticolo $\mathbb{Z}^d$ torni al punto di partenza [@polya1921]. Su $\mathbb{Z}^d$ la passeggiata si muove verso uno dei $2d$ vicini, ognuno con probabilità $\frac{1}{2d}$. La risposta dipende da $d$.

::: theorem thm:polya-recurrence (Teorema di Pólya)
La passeggiata aleatoria semplice su $\mathbb{Z}^d$ è ricorrente per $d = 1$ e $d = 2$, e transitoria per $d = 3$.
:::

::: lean thm:polya-recurrence
:::

La passeggiata è irriducibile, quindi per la @prop:markov-recurrence-class basta studiare lo stato 0. La passeggiata ha periodo 2, quindi $P^n(0, 0) = 0$ per $n$ dispari. Ci serve l'ordine di grandezza di $P^{2n}(0, 0)$.

::: lemma lem:markov-central-binomial (Il termine binomiale centrale)
Per $n \ge 1$, sia $a_n = \binom{2n}{n} 4^{-n}$. Allora
$$ \frac{1}{2 \sqrt n} \le a_n \le \frac{1}{\sqrt{2n + 1}} . $$
:::

::: proof
Lasciamo la dimostrazione all'@exr:markov-central-binomial.
:::

::: lean lem:markov-central-binomial
:::

La formula di Stirling (@thm:stirling) dà l'ordine esatto: $a_n \sim \frac{1}{\sqrt{\pi n}}$. Le due disuguaglianze del lemma bastano per la dimostrazione.

::: proof
Dimensione 1. Una passeggiata di $2n$ passi torna a 0 quando ha $n$ passi in su e $n$ passi in giù. Quindi $P^{2n}(0, 0) = \binom{2n}{n} 2^{-2n} = a_n \ge \frac{1}{2 \sqrt n}$. La serie $\sum \frac{1}{\sqrt n}$ diverge (@prop:p-series), quindi $\sum_n P^{2n}(0, 0) = \infty$ per confronto (@thm:comparison-test), e 0 è ricorrente per il @thm:recurrence-criterion.

Dimensione 2. Ruota il piano di $45°$: per la posizione $(x, y)$ poni $u = x + y$ e $v = x - y$. I quattro passi $(1, 0)$, $(-1, 0)$, $(0, 1)$, $(0, -1)$ aggiungono a $(u, v)$ i passi $(1, 1)$, $(-1, -1)$, $(1, -1)$, $(-1, 1)$, ognuno con probabilità $\frac14$. Quindi i passi di $u$ e di $v$ sono $\pm 1$ con probabilità $\frac12$ ognuno, e sono indipendenti: ognuna delle quattro coppie di segni ha probabilità $\frac14 = \frac12 \cdot \frac12$. Così $u_n$ e $v_n$ sono due passeggiate aleatorie semplici indipendenti su $\mathbb{Z}$. La passeggiata è in $(0, 0)$ esattamente quando $u = v = 0$, quindi
$$ P^{2n}(0, 0) = a_n^2 \ge \frac{1}{4n} . $$
La serie armonica diverge, quindi 0 è ricorrente.

Dimensione 3, uno schema. Una passeggiata di $2n$ passi torna a 0 quando ha $i$ passi in ognuna delle due direzioni del primo asse, $j$ in ognuna delle due direzioni del secondo e $k$ in ognuna delle due direzioni del terzo. Qui $i + j + k = n$. Conta queste passeggiate con i coefficienti multinomiali:
$$ P^{2n}(0, 0) = \sum_{i + j + k = n} \frac{(2n)!}{(i! \, j! \, k!)^2} \, 6^{-2n} = a_n \sum_{i + j + k = n} \left( \frac{n!}{i! \, j! \, k!} 3^{-n} \right)^2 . $$
I numeri $q_{ijk} = \frac{n!}{i! j! k!} 3^{-n}$ sono le probabilità di una legge, i conteggi di $n$ palline lanciate in 3 scatole, quindi la loro somma è 1. Allora la somma dei loro quadrati è al più il loro valore massimo $Q_n$. Con la formula di Stirling, il valore massimo è vicino a $i = j = k = \frac{n}{3}$, e $Q_n \le \frac{c}{n}$ per una costante $c$. Quindi $P^{2n}(0, 0) \le a_n \frac{c}{n} \le \frac{c}{n^{3/2}}$, e la serie converge per la @prop:p-series. Quindi 0 è transitorio.
:::

Lo schema per $d = 3$ omette una stima, la maggiorazione di $Q_n$; l'@exr:markov-polya-three la completa. Anche nelle dimensioni $d \ge 4$ la passeggiata è transitoria. In quelle dimensioni le prime tre coordinate della passeggiata, osservate solo nei passi che le muovono, formano la passeggiata su $\mathbb{Z}^3$. L'intera passeggiata è nell'origine solo quando quelle coordinate sono 0, e questo succede solo per un numero finito di passi.

Shizuo Kakutani riassunse il risultato in una frase: un uomo ubriaco trova la strada di casa, ma un uccello ubriaco può perdersi per sempre. La @fig:random-walk-2d-3d mostra una passeggiata nel piano e una nello spazio.

::: figure fig:random-walk-2d-3d {fig=p1-random-walk-2d-3d width=1}
La passeggiata aleatoria semplice con 5000 passi (a) nel piano e (b) nello spazio, a partire dal punto segnato. La passeggiata nel piano torna al punto di partenza 5 volte. La passeggiata nello spazio non torna mai. Nel piano il numero medio di ritorni cresce come $\frac{1}{\pi} \ln n$ e tende a infinito. Nello spazio tende a $\frac{f}{1 - f} \approx 0.516$, con probabilità di ritorno $f \approx 0.3405$.
:::

La probabilità di ritorno nello spazio è $f \approx 0.3405$. George Watson la calcolò nel 1939 come un integrale, nel suo lavoro sulle somme sui reticoli [@watson1939]. Per la @prop:markov-returns-geometric, il numero medio di ritorni è $\frac{f}{1 - f} \approx 0.516$. La funzione `ReturnFraction` del pacchetto Go esegue $10^4$ passeggiate di $10^4$ passi ognuna in dimensione $d$, e conta quelle che tornano. Trova $0.9919$ per $d = 1$, $0.7351$ per $d = 2$ e $0.3388$ per $d = 3$.

## Ricorrenza positiva e nulla

Uno stato ricorrente torna, ma il tempo medio di ritorno può essere infinito.

::: definition def:positive-recurrent (Ricorrenza positiva e nulla)
Uno stato ricorrente $i$ è **ricorrente positivo** se $\mathbb{E}_i[T_i] < \infty$, e [ricorrente nullo]{.idx} se $\mathbb{E}_i[T_i] = \infty$.
:::

::: lean def:positive-recurrent
:::

::: example ex:markov-walk-null (La passeggiata sulla retta è ricorrente nulla)
Sia $(X_n)$ la passeggiata aleatoria semplice su $\mathbb{Z}$. Da 0 il primo passo va a $\pm 1$, e per simmetria $\mathbb{E}_0[T_0] = 1 + \mathbb{E}_1[H_{\{0\}}]$. Fissato $N \ge 2$. Prima che la passeggiata da 1 raggiunga 0, deve raggiungere l'insieme $\{0, N\}$, quindi $H_{\{0\}} \ge H_{\{0, N\}}$. Il tempo di raggiungimento di $\{0, N\}$ è la durata della rovina del giocatore equo, con media $1 \cdot (N - 1)$ per la @prop:gamblers-ruin. Quindi $\mathbb{E}_1[H_{\{0\}}] \ge N - 1$ per ogni $N$, e $\mathbb{E}_0[T_0] = \infty$. La passeggiata torna con certezza, ma l'attesa media è infinita.
:::

La Sezione 6 mostra che in una catena finita irriducibile ogni stato è ricorrente positivo, con $\mathbb{E}_i[T_i] = \frac{1}{\pi(i)}$ per la legge stazionaria $\pi$.

::: pitfall pit:markov-recurrent-mean
«Ricorrente» significa che la catena torna con probabilità 1. Non significa che la catena torni presto, e nemmeno che torni dopo un tempo medio finito. La passeggiata su $\mathbb{Z}$ torna a 0 con certezza, ma $\mathbb{E}_0[T_0] = \infty$, e in 1000 passi un cammino non torna con probabilità $0.0252$. Una simulazione di lunghezza finita non può mai dimostrare la ricorrenza: può solo mostrare ritorni fino al momento in cui si interrompe.
:::

::: check chk:markov-recurrence
1. Usa il @lem:markov-central-binomial per dimostrare che $P^{2n}(0, 0) \le \frac{1}{\sqrt{2n + 1}}$ per la passeggiata su $\mathbb{Z}$, e calcola $P^{4}(0, 0)$.
2. Quali stati della rovina del giocatore con $N = 3$ sono ricorrenti?
3. Uno stato $i$ ha $f_i = \frac34$. Qual è il numero medio di ritorni in $i$? Quanto vale $\sum_n P^n(i, i)$?
:::
