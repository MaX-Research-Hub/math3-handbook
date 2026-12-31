---
title: Tempi lunghi, reversibilità e PageRank
source: content/P1-probability/12-markov/08-markov-ergodic.md
source_hash: "d9f832c1"
translator: agent
reviewed_by: ""
---

Il teorema di convergenza riguarda un singolo istante $n$. Anche un solo cammino lungo di una catena dà informazioni: la frazione di tempo che passa in uno stato. Questa sezione mostra che questa frazione tende alla probabilità stazionaria. Presenta poi un metodo rapido per trovare la legge stazionaria di molte catene, e si conclude con la catena che classifica le pagine del web.

## Il teorema ergodico

::: theorem thm:markov-ergodic (Teorema ergodico per le catene di Markov)
Sia $(X_n)$ una catena irriducibile su un insieme finito $S$ con legge stazionaria $\pi$, e con legge iniziale qualsiasi. Per ogni funzione $f : S \to \mathbb{R}$, con probabilità 1,
$$ \frac1n \sum_{t=0}^{n-1} f(X_t) \to \sum_{i \in S} \pi(i) f(i) \qquad (n \to \infty) . $$ {#eq:markov-ergodic}
In particolare, la frazione degli istanti $t < n$ con $X_t = i$ tende a $\pi(i) = \frac{1}{\mathbb{E}_i[T_i]}$.
:::

::: proof (Traccia)
Prendi come $f$ l'indicatrice di uno stato $k$; una $f$ generale è una combinazione di queste. Siano $\tau_1 < \tau_2 < \cdots$ gli istanti delle visite a $k$. Sono finiti con probabilità 1, poiché una catena irriducibile finita è ricorrente. Per la @prop:markov-restart, a ogni visita, le durate $\tau_{r+1} - \tau_r$ delle escursioni da $k$ sono indipendenti, e ognuna ha la legge di $T_k$ sotto $\mathbb{P}_k$; l'@exr:markov-excursions lo dimostra. La loro media $\mathbb{E}_k[T_k]$ è finita per il @lem:markov-geometric-tail. Per la legge forte dei grandi numeri (@thm:strong-law), $\frac{\tau_r}{r} \to \mathbb{E}_k[T_k]$ con probabilità 1. Sia $V_n$ il numero di visite a $k$ prima dell'istante $n$, in modo che $\tau_{V_n} < n \le \tau_{V_n + 1}$. Dividi per $V_n$, che tende a $\infty$:
$$ \frac{\tau_{V_n}}{V_n} < \frac{n}{V_n} \le \frac{\tau_{V_n + 1}}{V_n + 1} \cdot \frac{V_n + 1}{V_n} . $$
Il primo e l'ultimo membro tendono a $\mathbb{E}_k[T_k]$, quindi $\frac{V_n}{n} \to \frac{1}{\mathbb{E}_k[T_k]} = \pi(k)$ per l'@eq:markov-kac.
:::

::: lean thm:markov-ergodic
:::

Il teorema richiede l'irriducibilità ma non l'aperiodicità. A lungo andare la catena di Ehrenfest passa nello stato 1 la frazione $\frac38$ del tempo, anche se la legge di $X_n$ non converge. Il teorema è la legge dei grandi numeri per una successione correlata, ed è il risultato che Markov voleva nel 1906.

Il test `TestOccupationMatchesStationary` esegue la catena del meteo per $10^6$ giorni. Le frazioni di giorni sereni, nuvolosi e piovosi sono $0.4562$, $0.2823$ e $0.2614$, contro $0.4565$, $0.2826$ e $0.2609$. Per questo $\pi$ si chiama anche la legge a lungo termine del meteo.

Il teorema del limite centrale del Capitolo 11 ha anche una versione per le catene. Per una catena irriducibile finita, l'errore $\frac1n \sum_{t<n} f(X_t) - \sum_i \pi(i) f(i)$, moltiplicato per $\sqrt n$, converge in distribuzione a una legge normale. La sua varianza non è la varianza di $f$ sotto $\pi$: contiene anche le correlazioni tra $f(X_t)$ e $f(X_{t+s})$ per tutti i ritardi $s$. Enunciamo questo risultato senza dimostrazione; le note danno un riferimento.

Il teorema ergodico è alla base del metodo Monte Carlo per catene di Markov. Per calcolare una media $\sum_i \pi(i) f(i)$ su un insieme enorme $S$, costruisci una catena con legge stazionaria $\pi$, eseguila e prendi la media di $f$ lungo il cammino. Il Capitolo 13 costruisce queste catene.

## Catene reversibili

Risolvere $\pi P = \pi$ significa risolvere un'equazione per ogni stato. Molte catene soddisfano una condizione più forte, con un'equazione per ogni coppia di stati, e queste equazioni sono spesso facili da risolvere.

::: definition def:reversible-chain (Catena reversibile)
Una legge $\pi$ soddisfa le equazioni di **bilancio dettagliato** per $P$ se
$$ \pi(i) \, P(i, j) = \pi(j) \, P(j, i) \quad \text{per tutti gli stati } i, j . $$ {#eq:markov-detailed-balance}
Una catena è **reversibile** se esiste una legge $\pi$ che soddisfa l'@eq:markov-detailed-balance.
:::

::: lean def:reversible-chain
:::

::: proposition prop:detailed-balance-stationary (Il bilancio dettagliato dà una legge stazionaria)
Se $\pi$ soddisfa il bilancio dettagliato per $P$, allora $\pi$ è stazionaria. Inoltre, la catena partita da $\pi$ ha lo stesso aspetto in avanti e all'indietro nel tempo: per ogni $n$, il cammino $(X_n, X_{n-1}, \dots, X_0)$ ha la stessa legge di $(X_0, X_1, \dots, X_n)$.
:::

::: proof
Somma l'@eq:markov-detailed-balance rispetto a $i$: $\sum_i \pi(i) P(i, j) = \pi(j) \sum_i P(j, i) = \pi(j)$, perché la somma della riga di $j$ è 1. Per la seconda affermazione, per l'@eq:markov-path e il bilancio dettagliato applicato a un fattore alla volta,
$$ \pi(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i_n) = P(i_1, i_0) \, \pi(i_1) P(i_1, i_2) \cdots P(i_{n-1}, i_n) = \cdots = \pi(i_n) P(i_n, i_{n-1}) \cdots P(i_1, i_0) . $$
Il primo membro è la probabilità che $X_0, \dots, X_n$ sia il cammino $i_0, \dots, i_n$, e l'ultimo è la probabilità che sia il cammino inverso $i_n, \dots, i_0$.
:::

::: lean prop:detailed-balance-stationary
:::

A parole, l'@eq:markov-detailed-balance afferma che in regime stazionario il flusso da $i$ a $j$ è uguale al flusso da $j$ a $i$, per ogni coppia. La catena di Ehrenfest è reversibile: $\binom{M}{k} 2^{-M} \frac{M - k}{M} = \binom{M}{k+1} 2^{-M} \frac{k + 1}{M}$, che è la seconda identità dell'@ex:markov-ehrenfest-stationary. Ogni catena che si muove solo tra interi contigui, come la rovina del giocatore, ha questa forma.

La catena del meteo non è reversibile. La sua legge stazionaria ha i flussi
$$ \pi(0) P(0, 1) = \tfrac{21}{46} \cdot 0.2 = \tfrac{4.2}{46} , \qquad \pi(1) P(1, 0) = \tfrac{13}{46} \cdot 0.3 = \tfrac{3.9}{46} . $$
Il passaggio da sereno a nuvoloso è più frequente di quello da nuvoloso a sereno. Anche i flussi da nuvoloso a piovoso e da piovoso a sereno superano quelli inversi, della stessa quantità $\frac{0.3}{46}$, quindi il meteo gira in un verso: sereno, nuvoloso, piovoso, sereno. Un filmato del meteo in regime stazionario visto all'indietro sarebbe diverso da quello visto in avanti.

## Passeggiate aleatorie su grafi

::: example ex:markov-graph-walk (La legge stazionaria di una passeggiata su un grafo)
Sia $G$ un grafo finito e connesso con insieme degli archi $E$, e sia la passeggiata che si muove da $u$ a un vicino scelto uniformemente. Sia
$$ \pi(u) = \frac{\deg u}{2 |E|} . $$
Questa è una legge, perché la somma dei gradi è $2|E|$ per il lemma della stretta di mano (@thm:handshake). Per ogni arco $uv$, $\pi(u) P(u, v) = \frac{\deg u}{2|E|} \cdot \frac{1}{\deg u} = \frac{1}{2|E|}$, che è simmetrico in $u$ e $v$. Per una coppia che non è un arco, tutti e due i membri dell'@eq:markov-detailed-balance sono 0. Quindi la passeggiata è reversibile, e $\pi$ è la sua legge stazionaria per la @prop:detailed-balance-stationary. La passeggiata è irriducibile, quindi $\pi$ è l'unica legge stazionaria, e la passeggiata passa la frazione $\frac{\deg u}{2|E|}$ del suo tempo in $u$. La @fig:random-walk-graph mostra un grafo con 6 vertici e 8 archi, con gradi $2, 2, 4, 3, 3, 2$. In $10^5$ passi ogni frazione di tempo è entro $0.005$ da $\frac{\deg u}{16}$.
:::

::: figure fig:random-walk-graph {fig=p1-random-walk-graph width=1}
(a) Un grafo con 6 vertici e 8 archi; ogni vertice mostra il proprio grado. (b) La frazione di tempo che la passeggiata aleatoria passa in ogni vertice in $10^5$ passi (barre), confrontata con la legge stazionaria $\frac{\deg u}{16}$ (linee tratteggiate). Il vertice di grado 4 ottiene la quota maggiore, $\frac{4}{16} = 0.25$.
:::

Della forma del grafo contano solo i gradi. Con l'@eq:markov-kac questo dà i tempi di ritorno senza calcoli. Un cavallo si muove su una scacchiera vuota, a ogni passo verso una casella scelta uniformemente tra le sue mosse possibili. Il grafo del cavallo ha 64 vertici e 168 archi, e una casella d'angolo ha grado 2. Quindi un cavallo che parte da un angolo ci torna in media dopo $\frac{2 \cdot 168}{2} = 168$ mosse.

## PageRank

Nel 1998 Sergey Brin e Larry Page classificarono le pagine del web con una catena di Markov [@brin1998]. Un navigatore casuale legge una pagina e poi segue uno dei suoi link, scelto in modo uniforme. Una pagina è importante se il navigatore ci si trova spesso, cioè se la sua probabilità stazionaria è grande. Ci sono due problemi. Una pagina senza link blocca il navigatore, e il web non è irriducibile. Brin e Page risolsero tutti e due i problemi con un salto: a ogni passo, con probabilità $d$ il navigatore segue un link e con probabilità $1 - d$ salta a una pagina scelta in modo uniforme tra tutte le $m$ pagine. Una pagina senza link lo manda a una pagina scelta in modo uniforme. La matrice è
$$ G(i, j) = \frac{1 - d}{m} + d \, \frac{\mathbb{1}[i \text{ ha un link a } j]}{\text{numero di link in } i} $$
per una pagina $i$ con link, e $G(i, j) = \frac1m$ per una pagina senza link. Ogni voce di $G$ è positiva per $d < 1$, quindi la catena è irriducibile e aperiodica. Per il @thm:stationary-exists-unique la catena ha un'unica legge stazionaria, il PageRank, e per il @thm:markov-convergence l'iterazione delle potenze @alg:power-iteration la trova da qualsiasi punto di partenza, con un errore al più $C d^n$ (@exr:markov-pagerank-rate). Brin e Page usarono $d = 0.85$. La funzione `Google` costruisce la matrice.

::: example ex:markov-pagerank (Un web di sei pagine)
Numera sei pagine $0, \dots, 5$. La pagina 0 ha link a 1 e 2, la pagina 1 a 2, la pagina 2 a 0, la pagina 3 a 0, 2 e 4, la pagina 4 a 3 e 5, e la pagina 5 non ha link. Con $d = 0.85$, l'iterazione delle potenze si ferma dopo 52 passi con tolleranza $10^{-12}$, e il PageRank è
$$ (0.3347, \ 0.1747, \ 0.3381, \ 0.0526, \ 0.0473, \ 0.0526) . $$
Le pagine 0, 1 e 2 hanno link solo tra loro, quindi il navigatore resta tra loro finché non salta; insieme hanno circa l'$85\%$ del totale. La pagina 2 è al primo posto: riceve link da tre pagine. Un navigatore casuale che il test `TestPageRank` esegue per $10^6$ passi passa le frazioni $0.3347$, $0.1753$, $0.3382$, $0.0525$, $0.0472$, $0.0521$ del suo tempo sulle pagine, come afferma il teorema ergodico.
:::

::: pitfall pit:markov-detailed-balance-not-needed
Il bilancio dettagliato è sufficiente per una legge stazionaria, ma non è necessario. La catena del meteo ha una legge stazionaria, ma per lei il bilancio dettagliato non vale. Per trovare $\pi$ di una catena, prova prima il bilancio dettagliato, perché è facile. Se le sue equazioni non hanno soluzione, torna a $\pi P = \pi$.
:::

::: check chk:markov-ergodic
1. Una passeggiata aleatoria si muove sul grafo ciclico con 7 vertici. Quale frazione del tempo passa in ogni vertice, e qual è il tempo medio di ritorno a un vertice?
2. Dimostra che la catena dell'@ex:markov-three non è reversibile. Suggerimento: guarda la freccia da 3 a 1.
3. Una torre si muove su una scacchiera vuota, a ogni passo verso una casella scelta uniformemente tra le sue 14 mosse possibili. Qual è il tempo medio di ritorno all'angolo?
:::
