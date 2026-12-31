---
title: La proprietà di Markov
source: content/P1-probability/12-markov/01-markov-property.md
source_hash: "75665a73"
translator: agent
reviewed_by: ""
---

I capitoli precedenti a questo hanno studiato successioni di variabili indipendenti. Molti sistemi casuali non hanno passi indipendenti. Il tempo di domani dipende da quello di oggi, e in un gioco da tavolo la prossima casella dipende da quella attuale. La prossima pagina web che apri dipende da quella che stai leggendo. In ogni caso il passato conta, ma solo attraverso lo stato presente. Questa sezione rende precisa questa idea.

Sia $S$ un insieme finito o numerabile, lo [spazio degli stati]{.idx}. I suoi elementi sono gli stati. Scriviamo $i, j, k$ per gli stati e $X_0, X_1, X_2, \dots$ per una successione di variabili aleatorie a valori in $S$, tutte su uno stesso spazio di probabilità. Consideriamo $n$ come il tempo e $X_n$ come lo stato al tempo $n$.

::: definition def:transition-matrix (Matrice di transizione)
Una **matrice di transizione** su $S$ è una famiglia di numeri $P(i, j)$, uno per ogni coppia di stati, con
$$ P(i, j) \ge 0 \quad \text{e} \quad \sum_{j \in S} P(i, j) = 1 \quad \text{per ogni } i \in S . $$
La riga di $i$ è l'elenco dei numeri $P(i, j)$ per $j \in S$. Ogni riga è una legge su $S$.
:::

::: lean def:transition-matrix
:::

::: definition def:markov-chain (Catena di Markov)
Sia $P$ una matrice di transizione su $S$ e $\mu$ una legge su $S$. Una successione $X_0, X_1, \dots$ a valori in $S$ è una [catena di Markov]{.idx} con legge iniziale $\mu$ e matrice di transizione $P$ se $\mathbb{P}(X_0 = i) = \mu(i)$ per ogni $i$, e
$$ \mathbb{P}(X_{n+1} = j \mid X_0 = i_0, \dots, X_{n-1} = i_{n-1}, X_n = i) = P(i, j) $$ {#eq:markov-property}
per ogni $n \ge 0$ e per tutti gli stati $i_0, \dots, i_{n-1}, i, j$ con $\mathbb{P}(X_0 = i_0, \dots, X_n = i) > 0$.
:::

::: lean def:markov-chain
:::

L'equazione @eq:markov-property è la **proprietà di Markov**. Afferma due cose. La legge dello stato successivo dato tutto il passato dipende solo dallo stato presente $i$. E questa legge è la stessa a ogni istante $n$: la riga $P(i, \cdot)$ non dipende da $n$. Le catene con questa seconda proprietà si dicono omogenee nel tempo. In questo libro ogni catena è omogenea nel tempo.

Il concetto di catena di Markov è anteriore alla teoria della misura. Andrej Markov lo introdusse nel 1906 per mostrare che la legge dei grandi numeri vale per alcune variabili dipendenti [@markov1906]. A1 introduce le catene di Markov come prodotto di una matrice per un vettore. Questo capitolo le costruisce come successioni casuali, con somme al posto delle matrici. Chi ha letto A1 trova la forma con le matrici in una sezione di collegamento alla fine della @sec:markov-n-step.

## Cammini e loro probabilità

La proprietà di Markov dà la probabilità di ogni cammino finito. Basta la regola del prodotto (@prop:cp-multiplication-rule).

::: proposition prop:markov-path (Probabilità di un cammino)
Sia $(X_n)$ una catena di Markov con legge iniziale $\mu$ e matrice di transizione $P$. Per ogni $n \ge 0$ e per tutti gli stati $i_0, \dots, i_n$,
$$ \mathbb{P}(X_0 = i_0, X_1 = i_1, \dots, X_n = i_n) = \mu(i_0) \, P(i_0, i_1) \, P(i_1, i_2) \cdots P(i_{n-1}, i_n) . $$ {#eq:markov-path}
Viceversa, una successione che soddisfa l'@eq:markov-path per ogni $n$ e per tutti gli stati è una catena di Markov con legge iniziale $\mu$ e matrice di transizione $P$.
:::

::: proof
Per induzione su $n$. Per $n = 0$ la formula è $\mathbb{P}(X_0 = i_0) = \mu(i_0)$. Sia $A_n$ l'evento $\{X_0 = i_0, \dots, X_n = i_n\}$ e supponi che la formula valga per $A_n$. Se $\mathbb{P}(A_n) = 0$, allora anche $\mathbb{P}(A_{n+1}) = 0$, perché $A_{n+1} \subset A_n$. Allora anche il secondo membro è 0, perché è il secondo membro per $A_n$ moltiplicato per $P(i_n, i_{n+1})$. Se $\mathbb{P}(A_n) > 0$, allora
$$ \mathbb{P}(A_{n+1}) = \mathbb{P}(A_n) \, \mathbb{P}(X_{n+1} = i_{n+1} \mid A_n) = \mathbb{P}(A_n) \, P(i_n, i_{n+1}) $$
per la proprietà di Markov, e l'ipotesi induttiva dà la formula per $A_{n+1}$.

Per il viceversa, prendi un evento $A_n$ con $\mathbb{P}(A_n) > 0$ e il suo ultimo stato $i_n = i$. La definizione di probabilità condizionata (@def:conditional-probability) e l'@eq:markov-path per $n$ e $n + 1$ danno
$$ \mathbb{P}(X_{n+1} = j \mid A_n) = \frac{\mathbb{P}(A_n \cap \{X_{n+1} = j\})}{\mathbb{P}(A_n)} = \frac{\mu(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i) P(i, j)}{\mu(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i)} = P(i, j) . $$
:::

::: lean prop:markov-path
:::

Quindi la coppia $(\mu, P)$ fissa la legge di ogni frammento finito del cammino. Due catene di Markov con la stessa $\mu$ e $P$ hanno le stesse probabilità per tutti gli eventi che dipendono da un numero finito di istanti. Scriviamo $\mathbb{P}_i$ per le probabilità della catena con legge iniziale che mette massa 1 sullo stato $i$, e $\mathbb{E}_i$ per i suoi valori attesi. «La catena partita da $i$» significa questa catena.

Per ogni coppia $(\mu, P)$ esiste una catena. L'algoritmo che segue ne costruisce una a partire da numeri uniformi indipendenti, ed è anche il modo di simulare una catena al computer.

::: algorithm alg:markov-simulate (Simulare una catena di Markov)
Input: una matrice di transizione $P$ sugli stati $0, 1, \dots, m - 1$, uno stato iniziale $x_0$, il numero $n$ di passi. Output: un cammino $x_0, x_1, \dots, x_n$.

1. Per $t = 1, 2, \dots, n$:
2. | Sia $i = x_{t-1}$. Estrai $U$ uniforme su $[0, 1)$, indipendente da tutte le estrazioni precedenti.
3. | Sia $x_t$ il primo stato $j$ tale che $U < P(i, 0) + P(i, 1) + \dots + P(i, j)$.
4. Restituisci $x_0, x_1, \dots, x_n$.
:::

::: lean alg:markov-simulate
:::

Il passo 3 è la trasformazione quantile del Capitolo 3 (@thm:quantile-transform) per la legge sulla riga $i$: lo stato $j$ esce con probabilità $P(i, j)$, in modo indipendente dagli stati precedenti. Quindi il cammino soddisfa l'@eq:markov-path con $\mu$ uguale alla massa puntuale in $x_0$, ed è una catena di Markov per la @prop:markov-path. Uno stato iniziale casuale $x_0$ estratto da $\mu$ dà la legge iniziale $\mu$. Il pacchetto Go `examples/P1/markov` rappresenta una catena con la sua matrice `P`. Il metodo `Step` esegue il passo 3, e il ciclo di `Simulate` è l'algoritmo.

```go file=examples/P1/markov/markov.go region=simulate
path := make([]int, steps+1)
path[0] = start
for t := 1; t <= steps; t++ {
    path[t] = c.Step(rng, path[t-1]) // depends only on the present state
}
return path
```

La stessa costruzione dimostra che ogni coppia $(\mu, P)$ ha una catena di Markov su un qualche spazio di probabilità: lo spazio del Capitolo 1 con una successione infinita di variabili uniformi indipendenti è sufficiente.

## Il grafo di una catena

Una matrice di transizione è un grafo orientato pesato. Disegna un punto per ogni stato e una freccia da $i$ a $j$ per ogni coppia con $P(i, j) > 0$, e scrivi $P(i, j)$ sulla freccia. Una freccia da $i$ a $i$ è un cappio. Questa figura è il **grafo di transizione** della catena. La somma dei pesi sulle frecce che escono da uno stato è 1. La catena si muove lungo le frecce come una pedina in un gioco da tavolo: a ogni istante lascia il suo stato seguendo una freccia, scelta con i pesi.

::: example ex:markov-three (Una catena su tre stati)
Su $S = \{1, 2, 3\}$ sia la catena che va da 1 a 2 con probabilità 1, da 2 a 1 o 3 con probabilità $\frac12$ ognuno, e da 3 a ogni stato con probabilità $\frac13$. La @fig:markov-chain-diagram mostra il suo grafo. Le voci uguali a 0 non hanno freccia, quindi il grafo ha 6 frecce per le 9 voci. Il cammino $1, 2, 3, 3, 1$ che parte da 1 ha probabilità
$$ P(1, 2) \, P(2, 3) \, P(3, 3) \, P(3, 1) = 1 \cdot \tfrac12 \cdot \tfrac13 \cdot \tfrac13 = \tfrac{1}{18} . $$
Il cammino $1, 3$ ha probabilità $P(1, 3) = 0$: nessuna freccia va da 1 a 3.
:::

::: figure fig:markov-chain-diagram {fig=p1-chain-diagram width=0.85}
La catena dell'@ex:markov-three come grafo orientato pesato, accanto alla sua matrice di transizione. La riga $i$ della matrice elenca i pesi delle frecce che escono da $i$. Una voce 0, come $P(1, 3)$, è una freccia che non c'è.
:::

Un cammino della catena è un [[walk|cammino]] lungo le frecce del grafo, nel senso di D1 (@def:walk) con le direzioni sugli archi. La sua probabilità @eq:markov-path è il prodotto dei pesi lungo il cammino, moltiplicato per $\mu$ del punto iniziale.

::: example ex:markov-weather (La catena del meteo)
Una città ha tre tipi di giornata: serena, nuvolosa e piovosa. Un modello semplice afferma che il meteo di domani dipende solo dal meteo di oggi, con le probabilità riportate nelle righe
$$ \begin{array}{c|ccc} & \text{sereno} & \text{nuvoloso} & \text{piovoso} \\ \hline \text{sereno} & 0.7 & 0.2 & 0.1 \\ \text{nuvoloso} & 0.3 & 0.4 & 0.3 \\ \text{piovoso} & 0.2 & 0.3 & 0.5 \end{array} $$
A una giornata serena segue un'altra giornata serena con probabilità 0.7, quindi le giornate serene arrivano in serie. Ogni giornata di una serie serena è l'ultima della serie con probabilità 0.3, in modo indipendente dal passato. Così la lunghezza della serie è geometrica (@def:geometric) con parametro $1 - 0.7 = 0.3$ e media $\frac{1}{0.3} \approx 3.3$ giorni. La @fig:weather-chain mostra il grafo e 60 giorni della catena, generati con l'@alg:markov-simulate.
:::

## Quattro catene che tornano

Quattro catene compaiono più volte in questo capitolo.

1. La passeggiata aleatoria semplice sui numeri interi. Gli stati sono i numeri interi $\mathbb{Z}$, e $P(i, i + 1) = p$, $P(i, i - 1) = 1 - p$. Con $X_0 = 0$ e passi indipendenti $\xi_1, \xi_2, \dots$ uguali a $+1$ con probabilità $p$ e $-1$ con probabilità $1 - p$, la passeggiata è $X_n = \xi_1 + \dots + \xi_n$. Per $p = \frac12$ è la **passeggiata aleatoria semplice**. La Sezione 5 considera anche la passeggiata sul reticolo $\mathbb{Z}^d$, che si muove verso uno dei suoi $2d$ vicini con probabilità $\frac{1}{2d}$ ognuno.
2. La rovina del giocatore. Un giocatore ha $i$ euro e gioca partite da un euro. Vince una partita con probabilità $p$ e la perde con probabilità $q = 1 - p$. Si ferma quando ha $N$ euro oppure niente. Gli stati sono $0, 1, \dots, N$; per $0 < i < N$ le righe sono quelle della passeggiata, e gli stati $0$ e $N$ hanno $P(0, 0) = P(N, N) = 1$.
3. Le urne di Ehrenfest. Paul e Tatiana Ehrenfest proposero questo modello del flusso di gas tra due scatole nel 1907 [@ehrenfest1907]. Ci sono $M$ palline in due urne. A ogni passo una pallina, scelta in modo uniforme, passa nell'altra urna. Lo stato è il numero $k$ di palline nell'urna sinistra, e $P(k, k - 1) = \frac{k}{M}$, $P(k, k + 1) = \frac{M - k}{M}$.
4. La passeggiata aleatoria su un grafo. Sia $G$ un [[simple-graph|grafo]] finito senza vertici isolati. Da un vertice $u$ la passeggiata si muove verso un vicino di $u$ scelto uniformemente: $P(u, v) = \frac{1}{\deg u}$ se $v$ è adiacente a $u$ e 0 altrimenti. Il [[vertex-degree|grado]] $\deg u$ è il numero dei vicini (@def:degree).

In ognuno di questi casi, verifica che la somma di ogni riga sia 1. Per le urne di Ehrenfest, $\frac{k}{M} + \frac{M - k}{M} = 1$; per il grafo, la riga di $u$ ha $\deg u$ voci uguali a $\frac{1}{\deg u}$.

## Ripartenza

La proprietà di Markov ha una forma più forte. Dato che la catena è in $i$ al tempo $m$, tutto il futuro dopo $m$ è una catena nuova partita da $i$, indipendente dal passato. Questa è la forma che usano le dimostrazioni di questo capitolo.

::: proposition prop:markov-restart (La catena riparte)
Sia $(X_n)$ una catena di Markov con matrice di transizione $P$, sia $m \ge 0$, e sia $i$ uno stato con $\mathbb{P}(X_m = i) > 0$. Sia $A$ un evento che dipende solo da $X_0, \dots, X_m$, con $A \subset \{X_m = i\}$ e $\mathbb{P}(A) > 0$. Allora per ogni $n \ge 0$ e per tutti gli stati $j_1, \dots, j_n$,
$$ \mathbb{P}(X_{m+1} = j_1, \dots, X_{m+n} = j_n \mid A) = \mathbb{P}_i(X_1 = j_1, \dots, X_n = j_n) . $$
A parole: dato $A$, la successione $X_m, X_{m+1}, \dots$ è una catena di Markov con matrice di transizione $P$ partita da $i$.
:::

::: proof
Lasciamo la dimostrazione all'@exr:markov-restart.
:::

::: lean prop:markov-restart
:::

La proposizione è il motivo per cui una catena di Markov «dimentica» il suo passato. Due giocatori con 5 euro a testa hanno lo stesso futuro, qualunque siano le partite giocate per arrivarci.

::: pitfall pit:markov-not-independent
La proprietà di Markov non afferma che $X_{n+1}$ sia indipendente da $X_{n-1}$. Nella catena del meteo, una giornata piovosa due giorni fa rende la pioggia di oggi più probabile, attraverso ieri. La proprietà afferma che $X_{n+1}$ e il passato sono indipendenti dato il presente $X_n$. Inoltre, una funzione di una catena di Markov non è per forza una catena di Markov. L'@exr:markov-function dà un esempio.
:::

::: check chk:markov-property
1. Nella catena dell'@ex:markov-three, trova la probabilità del cammino $2, 3, 2, 1$ partendo da 2.
2. Nella catena del meteo, qual è la probabilità che una giornata serena sia seguita esattamente da altre due giornate serene e poi da una giornata non serena?
3. Scrivi le righe della catena di Ehrenfest con $M = 2$ palline.
:::
