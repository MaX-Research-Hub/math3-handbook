---
title: Classi e periodi
source: content/P1-probability/12-markov/03-markov-classes.md
source_hash: "e6bf9fc6"
translator: agent
reviewed_by: ""
---

Alcuni stati di una catena possono raggiungersi a vicenda e altri no. Un giocatore con 5 euro può arrivare a 0, ma un giocatore con 0 euro resta a 0. Questa sezione suddivide gli stati in classi e misura il ritmo dei ritorni a uno stato. Tutte e due le idee si leggono sul grafo di transizione.

## Classi di comunicazione

::: definition def:markov-accessible (Stati accessibili e in comunicazione)
Sia $P$ una matrice di transizione su $S$. Uno stato $j$ è [accessibile]{.idx} da uno stato $i$, si scrive $i \to j$, se $P^n(i, j) > 0$ per qualche $n \ge 0$. Gli stati $i$ e $j$ sono in comunicazione, si scrive $i \leftrightarrow j$, se $i \to j$ e $j \to i$.
:::

::: lean def:markov-accessible
:::

Per l'@eq:markov-paths, $P^n(i, j) > 0$ esattamente quando il grafo di transizione ha un cammino di lunghezza $n$ da $i$ a $j$ lungo le frecce: una somma di termini non negativi è positiva quando un termine è positivo. Quindi $i \to j$ quando il grafo ha un cammino orientato da $i$ a $j$. Ogni stato è accessibile da se stesso, con il cammino di lunghezza 0, perché $P^0(i, i) = 1$.

::: proposition prop:markov-communicate-equivalence (La comunicazione è una relazione di equivalenza)
La relazione $\leftrightarrow$ è una [[equivalence-relation|relazione di equivalenza]] su $S$ (@def:equivalence-relation).
:::

::: proof
È riflessiva, poiché $i \to i$. È simmetrica, poiché la definizione di $i \leftrightarrow j$ è simmetrica in $i$ e $j$. Per la transitività, basta mostrare che da $i \to j$ e $j \to k$ segue $i \to k$. Prendi $m$ e $n$ con $P^m(i, j) > 0$ e $P^n(j, k) > 0$. Per l'@eq:markov-ck, $P^{m+n}(i, k) = \sum_l P^m(i, l) P^n(l, k) \ge P^m(i, j) P^n(j, k) > 0$, perché tutti i termini della somma sono non negativi.
:::

::: lean prop:markov-communicate-equivalence
:::

La disuguaglianza di questa dimostrazione si usa molte volte in questo capitolo: per tutti gli stati $i, j, k$ e per ogni $m, n \ge 0$,
$$ P^{m+n}(i, k) \ge P^m(i, j) \, P^n(j, k) . $$ {#eq:markov-ck-lower}
A parole: un modo per andare da $i$ a $k$ in $m + n$ passi è passare per $j$ al tempo $m$.

::: definition def:communicating-class (Classe di comunicazione)
Le classi di equivalenza di $\leftrightarrow$ (@def:equivalence-class) sono le **classi di comunicazione** della catena. Un insieme $C$ di stati è una **classe chiusa** se è una classe di comunicazione e $P(i, j) = 0$ per ogni $i \in C$ e ogni $j \notin C$. Uno stato $i$ con $P(i, i) = 1$ è uno **stato assorbente**.
:::

::: lean def:communicating-class
:::

Una catena che entra in una classe chiusa non ne esce mai. Uno stato assorbente $i$ forma da solo la classe chiusa $\{i\}$. Nella rovina del giocatore, gli stati 0 e $N$ sono assorbenti. Gli stati $1, \dots, N - 1$ formano una classe, che non è chiusa: da 1 la catena va a 0 con probabilità $q$.

::: definition def:irreducible-chain (Catena irriducibile)
Una catena è **irriducibile** se tutti i suoi stati sono in comunicazione, cioè se $S$ è un'unica classe di comunicazione.
:::

::: lean def:irreducible-chain
:::

La catena del meteo è irriducibile, poiché ogni voce della sua matrice è positiva. La passeggiata aleatoria semplice su $\mathbb{Z}$ è irriducibile: va da $i$ a $j > i$ in $j - i$ passi a destra. La catena di Ehrenfest è irriducibile per lo stesso motivo. Una passeggiata aleatoria su un grafo è irriducibile esattamente quando il grafo è [[connected-graph|connesso]] (@def:connected), perché le sue frecce sono gli archi del grafo, in tutte e due le direzioni.

::: example ex:markov-classes (Una catena con tre classi)
Sugli stati $1, 2, 3, 4, 5$ la catena va da 1 a 2 o 3 con probabilità $\frac12$ ognuna, e da 2 a 1, 2 o 5 con probabilità $\frac13$ ognuna. Da 3 va a 4, da 4 va a 3 o 4 con probabilità $\frac12$ ognuna, e 5 è assorbente. La @fig:classes mostra il grafo. I cammini $1 \to 2 \to 1$ mostrano $1 \leftrightarrow 2$, e $3 \to 4 \to 3$ mostra $3 \leftrightarrow 4$. Nessuna freccia esce dall'insieme $\{3, 4\}$ o dall'insieme $\{5\}$, quindi nessuno di questi stati raggiunge 1 o 2. Le classi sono $\{1, 2\}$, $\{3, 4\}$ e $\{5\}$. Le ultime due sono chiuse, e la prima no: da 1 la catena va a 3, e da 2 va a 5. Una catena che parte da 1 o 2 lascia $\{1, 2\}$ a un certo momento e non torna più. La @sec:markov-hitting calcola che termina in $\{5\}$ con probabilità $\frac13$ da 1 e $\frac23$ da 2.
:::

::: figure fig:classes {fig=p1-classes width=0.85}
La catena dell'@ex:markov-classes. I riquadri sono le sue tre classi di comunicazione. Le classi chiuse $\{3, 4\}$ e $\{5\}$ sono in grigio: una volta che la catena è in una di esse, ci resta. La classe $\{1, 2\}$ non è chiusa, e la catena la lascia per sempre.
:::

Le classi e le frecce tra di esse formano un grafo orientato senza cicli orientati. Supponi che una freccia vada dalla classe $C$ alla classe $D$ e un cammino torni da $D$ a $C$. Allora gli stati di $C$ e $D$ sarebbero in comunicazione, e $C$ e $D$ sarebbero un'unica classe. Quindi una catena finita ha sempre una classe chiusa. Parti da una classe e segui le frecce che escono dalle classi; nessuna classe si ripete, quindi dopo un numero finito di spostamenti il cammino si ferma in una classe senza frecce in uscita.

## Il periodo di uno stato

La catena di Ehrenfest sposta una pallina a ogni passo. Quindi il numero di palline nell'urna sinistra cambia parità a ogni passo, e la catena può tornare al punto di partenza solo dopo un numero pari di passi. Questo ritmo è il periodo.

::: definition def:period (Periodo)
Sia $i$ uno stato con $P^n(i, i) > 0$ per qualche $n \ge 1$, e sia $R(i) = \{n \ge 1 : P^n(i, i) > 0\}$ l'insieme dei tempi di ritorno possibili. Il **periodo** $d(i)$ di $i$ è il massimo comun divisore di $R(i)$: il più grande intero positivo che divide ogni elemento di $R(i)$. Lo stato $i$ è aperiodico se $d(i) = 1$. Una catena è **aperiodica** se tutti i suoi stati sono aperiodici.
:::

::: lean def:period
:::

Il massimo comun divisore di un insieme infinito di interi positivi esiste, ed è il massimo comun divisore di un numero finito di elementi dell'insieme. Elenca gli elementi $a_1 < a_2 < \cdots$ dell'insieme e sia $g_k$ il massimo comun divisore di $a_1, \dots, a_k$ (@def:gcd, preso a due alla volta). Allora $g_{k+1}$ divide $g_k$, quindi $g_1 \ge g_2 \ge \cdots \ge 1$. Una successione di interi positivi che non cresce è costante da un certo $k$ in poi. Il suo ultimo valore divide ogni $a_k$, ed è il più grande numero con questa proprietà.

L'insieme $R(i)$ è chiuso rispetto all'addizione: se $m, n \in R(i)$, allora $P^{m+n}(i, i) \ge P^m(i, i) P^n(i, i) > 0$ per l'@eq:markov-ck-lower. Se $P(i, i) > 0$, allora $1 \in R(i)$ e $d(i) = 1$.

::: proposition prop:markov-period-class (Il periodo è una proprietà di classe)
Due stati in comunicazione hanno lo stesso periodo. In particolare, tutti gli stati di una catena irriducibile hanno lo stesso periodo.
:::

::: proof
Sia $i \leftrightarrow j$ con $i \ne j$. Prendi $a$ e $b$ con $P^a(i, j) > 0$ e $P^b(j, i) > 0$. Per l'@eq:markov-ck-lower, $P^{a+b}(i, i) \ge P^a(i, j) P^b(j, i) > 0$, quindi $a + b \in R(i)$. Per $n \in R(j)$, il cammino da $i$ a $j$, poi da $j$ a $j$ in $n$ passi, poi da $j$ a $i$ dà $P^{a+n+b}(i, i) \ge P^a(i, j) P^n(j, j) P^b(j, i) > 0$. Quindi $d(i)$ divide $a + b$ e $a + n + b$, e quindi divide la loro differenza $n$. Così $d(i)$ è un divisore comune di $R(j)$, e $d(i) \le d(j).$ Lo stesso ragionamento con $i$ e $j$ scambiati dà $d(j) \le d(i)$.
:::

::: lean prop:markov-period-class
:::

::: example ex:markov-ehrenfest-period (La catena di Ehrenfest ha periodo 2)
Prendi $M = 3$ palline. La catena va da $k$ a $k \pm 1$, quindi ogni passo cambia la parità di $k$, e $R(0)$ contiene solo numeri pari. Il cammino $0 \to 1 \to 0$ ha probabilità $1 \cdot \frac13$, quindi $2 \in R(0)$ e $d(0) = 2$. Per la @prop:markov-period-class tutti e quattro gli stati hanno periodo 2. La @fig:periodic-chain mostra le probabilità di ritorno $P^n(0, 0)$. Sono 0 per ogni $n$ dispari, e per $n$ pari tendono a $\frac14$, quindi non hanno limite.
:::

::: figure fig:periodic-chain {fig=p1-periodic-chain width=1}
(a) La catena di Ehrenfest con 3 palline; lo stato è il numero di palline nell'urna sinistra. Gli stati pari sono in grigio. Ogni passo va da uno stato pari a uno dispari o viceversa. (b) La probabilità di ritorno $P^n(0, 0)$ per $n = 0, 1, \dots, 20$. È 0 per $n$ dispari, è $\frac13$ per $n = 2$, e per $n$ pari tende alla linea tratteggiata a $\frac14$. Quindi $P^n(0, 0)$ non ha limite.
:::

Lo stesso argomento di parità vale per la passeggiata aleatoria semplice su $\mathbb{Z}$, che ha periodo 2. Per la passeggiata aleatoria su un grafo connesso il periodo è 1 o 2, e il grafo decide quale.

::: example ex:markov-graph-period (Periodo di una passeggiata su un grafo)
Sia $G$ un grafo connesso con almeno un arco, e sia $u$ un vertice. Il cammino $u \to v \to u$ lungo un arco mostra che $2 \in R(u)$, quindi $d(u)$ è 1 o 2. Se $G$ è [[bipartite-graph|bipartito]] (@def:bipartite-graph), ogni passo va da un lato all'altro, quindi ogni cammino chiuso ha lunghezza pari e $d(u) = 2$. Se $G$ non è bipartito, ha un ciclo di lunghezza dispari $\ell$ per il @thm:bipartite-odd-cycle. Sia $r$ la distanza da $u$ al ciclo. Vai al ciclo in $r$ passi, giralo in $\ell$ passi, e torna in $r$ passi: questo è un cammino chiuso di lunghezza dispari $2r + \ell$. Quindi $R(u)$ contiene 2 e un numero dispari, e $d(u) = 1$.
:::

Una catena periodica si può rendere aperiodica. La catena pigra di $P$ ha matrice di transizione $\frac12 (P + I)$: a ogni passo resta dov'è con probabilità $\frac12$, e altrimenti fa un passo di $P$. Qui $I(i, j)$ vale 1 per $i = j$ e 0 altrimenti. Ogni stato della catena pigra ha $P(i, i) \ge \frac12 > 0$, quindi la catena pigra è aperiodica, e ha le stesse classi di $P$. La Sezione 7 usa la catena di Ehrenfest pigra.

## Le catene aperiodiche hanno potenze positive

Per uno stato aperiodico, ogni istante sufficientemente grande è un tempo di ritorno possibile. La dimostrazione usa l'identità di Bézout da F1 (@thm:bezout).

::: lemma lem:markov-aperiodic-power (Tempi di ritorno grandi)
Sia $A$ un insieme di interi positivi chiuso rispetto all'addizione e con massimo comun divisore 1. Allora esiste un $N$ tale che $n \in A$ per ogni $n \ge N$.
:::

::: proof
Lasciamo la dimostrazione all'@exr:markov-large-returns.
:::

::: lean lem:markov-aperiodic-power
:::

::: proposition prop:markov-positive-power (Potenze positive)
Sia $P$ la matrice di transizione di una catena irriducibile e aperiodica su un insieme finito $S$. Allora esiste un $n_0$ tale che $P^n(i, j) > 0$ per tutti gli stati $i, j$ e per ogni $n \ge n_0$.
:::

::: proof
Per ogni stato $i$ l'insieme $R(i)$ è chiuso rispetto all'addizione e ha massimo comun divisore 1, quindi per il @lem:markov-aperiodic-power contiene ogni $n \ge N_i$. Per ogni coppia $i, j$ scegli $m_{ij}$ con $P^{m_{ij}}(i, j) > 0$, per irriducibilità. Per $n \ge N_i + m_{ij}$, l'@eq:markov-ck-lower dà
$$ P^n(i, j) \ge P^{n - m_{ij}}(i, i) \, P^{m_{ij}}(i, j) > 0 . $$
Prendi come $n_0$ il più grande dei numeri, in quantità finita, $N_i + m_{ij}$.
:::

::: lean prop:markov-positive-power
:::

La proposizione non vale per catene periodiche: nella catena di Ehrenfest, $P^n(0, 0) = 0$ per ogni $n$ dispari. Non vale nemmeno per catene riducibili, dove alcuni $P^n(i, j)$ sono 0 per ogni $n$. La Sezione 7 la usa per far incontrare due copie di una catena.

::: pitfall pit:markov-period-one-step
Il periodo non è la lunghezza del ritorno più breve. Uno stato i cui tempi di ritorno possibili sono 4, 6, 8, 10, e così via, ha periodo 2, non 4. Inoltre, uno stato può avere periodo 1 con $P(i, i) = 0$: nella catena dell'@ex:markov-three, lo stato 1 ha $P(1, 1) = 0$, ma ritorna in 2 passi lungo $1 \to 2 \to 1$ e in 3 passi lungo $1 \to 2 \to 3 \to 1$, quindi $d(1) = 1$.
:::

::: check chk:markov-classes
1. Trova le classi di comunicazione della rovina del giocatore con $N = 4$, e indica quali sono chiuse.
2. Trova il periodo di ogni stato della catena dell'@ex:markov-three. La catena è irriducibile?
3. Il grafo ciclico con 5 vertici ha una passeggiata aleatoria. Qual è il suo periodo? Qual è il periodo per il ciclo con 6 vertici?
:::
