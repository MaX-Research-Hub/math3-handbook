---
title: Lo shift
source: content/N10-dynamical-systems/08-symbolic-dynamics/02-symb-shift.md
source_hash: "ded901f4"
translator: agent
reviewed_by: ""
---

Cancellare il primo simbolo di una successione è un'applicazione di $\Sigma_N$ in se stesso. Questa applicazione, lo shift, è il modello di tutte le applicazioni caotiche del capitolo. I suoi punti periodici si possono elencare, e una delle sue orbite si può scrivere esplicitamente in modo che si avvicini a ogni punto.

## L'applicazione shift

::: definition def:symb-shift (Lo shift)
L'**applicazione shift** $\sigma \colon \Sigma_N \to \Sigma_N$ cancella il primo simbolo di una successione:
$$ \sigma(s_0 s_1 s_2 \ldots) = s_1 s_2 s_3 \ldots . $$
:::

Quindi $\sigma^n(s)_i = s_{i + n}$: l'iterata $\sigma^n$ cancella i primi $n$ simboli. La forma binaria dell'applicazione di raddoppio (@eq:orb-doubling-binary) del Capitolo 1 è lo shift su $\Sigma_2$, letto attraverso le cifre binarie; la @sec:symb-markov lo dice con precisione. Attraverso l'omeomorfismo $h$ della @prop:symb-cantor, lo shift su $\Sigma_2$ diventa l'applicazione $g$ dell'insieme di Cantor con $g(x) = 3x$ su $[0, \frac13]$ e $g(x) = 3x - 2$ su $[\frac23, 1]$, come nella @fig:symb-shift. Infatti $h(\sigma(s)) = 3 h(s) - 2 s_0$.

::: figure fig:symb-shift {fig=n10-symb-shift panels=2 width=1.0}
Lo shift su una successione e sull'insieme di Cantor. (a) La successione $s = 10110010\ldots$ e la sua immagine $\sigma(s) = 0110010\ldots$: ogni simbolo si sposta di una posizione a sinistra, e il primo va perso. (b) Attraverso $h$ della @prop:symb-cantor, $\sigma$ diventa $g(x) = 3x \bmod 1$ sull'insieme di Cantor $C$, disegnato sui $16$ intervalli del quarto stadio di $C$. Su $C \cap [0, \frac13]$ è $y = 3x$, e su $C \cap [\frac23, 1]$ è $y = 3x - 2$. Ogni intervallo del terzo stadio è l'immagine di due intervalli del quarto, quindi $g$ è due a uno.
:::

::: theorem thm:symb-shift (Lo shift)
1. Per ogni $s, t \in \Sigma_N$, $d(\sigma(s), \sigma(t)) \le 2\, d(s, t)$. In particolare $\sigma$ è continua.
2. Lo shift manda $\Sigma_N$ su tutto $\Sigma_N$, e ogni punto ha esattamente $N$ controimmagini. Manda ogni cilindro $[w_0 w_1 \ldots w_{n-1}]$ con $n \ge 2$ su $[w_1 \ldots w_{n-1}]$, e ogni cilindro $[w_0]$ su $\Sigma_N$.
3. Per ogni $n \ge 1$ ci sono esattamente $N^n$ punti $s$ con $\sigma^n(s) = s$.
4. I punti periodici di $\sigma$ sono densi in $\Sigma_N$.
5. Se $s \ne t$, allora $d(\sigma^n(s), \sigma^n(t)) \ge 1$ per qualche $n \ge 0$.
:::

::: proof
Per la parte 1,
$$ d(\sigma(s), \sigma(t)) = \sum_{i \ge 0} \frac{\delta(s_{i+1}, t_{i+1})}{2^i} = 2 \sum_{i \ge 1} \frac{\delta(s_i, t_i)}{2^i} \le 2\, d(s, t) . $$
Per la parte 3, $\sigma^n(s) = s$ significa $s_{i + n} = s_i$ per ogni $i$. Allora $s$ è la parola $s_0 \ldots s_{n-1}$ ripetuta all'infinito, $s = \overline{s_0 \ldots s_{n-1}}$, e ognuna delle $N^n$ parole dà un punto di questo tipo. Per la parte 4, sia $s \in \Sigma_N$ e $n \ge 1$. Il punto $t = \overline{s_0 \ldots s_{n-1}}$ è periodico e appartiene a $[s_0 \ldots s_{n-1}]$, quindi $d(s, t) \le 2^{-(n-1)}$ per la @prop:symb-cylinders. Le parti 2 e 5 sono nell'@exr:symb-shift-proof.
:::

La parte 5 dice che due orbite diverse si separano di una distanza fissa, una proprietà detta espansività. La parte 1 dice che in un passo la distanza cresce al più del fattore $2$. I punti di $[s_0 \ldots s_{n-1}]$ dopo $k < n$ passi distano ancora al più $2^{-(n-1-k)}$, e poi possono essere ovunque. Questa è la dipendenza sensibile dell'applicazione di raddoppio del Capitolo 1, in simboli.

Per la parte 3 e l'@eq:orb-divisor-sum, lo shift completo su $\Sigma_2$ ha $P_1 = 2$, $P_2 = 2$, $P_3 = 6$ e $P_4 = 12$ punti di periodo minimo $1, 2, 3, 4$. I due punti fissi sono $\overline{0}$ e $\overline{1}$, e i punti di periodo minimo $2$ sono $\overline{01}$ e $\overline{10}$, che formano un'orbita. In generale $P_n = \sum_{d \mid n} \mu_M(n/d) N^d$, con la funzione di Möbius $\mu_M$.

## Un'orbita densa

L'orbita di una successione visita il cilindro $[w]$ ogni volta che la parola $w$ compare nella successione. Quindi una successione in cui ogni parola compare ha un'orbita densa.

::: proposition prop:symb-dense-orbit (Un'orbita densa)
Sia $s^*$ la successione che elenca tutte le parole di lunghezza $1$, poi tutte le parole di lunghezza $2$, poi quelle di lunghezza $3$ e così via, ogni lunghezza in ordine lessicografico. Per $N = 2$,
$$ s^* = 0\, 1\, 00\, 01\, 10\, 11\, 000\, 001\, 010\, \ldots . $$
L'orbita di $s^*$ rispetto a $\sigma$ è densa in $\Sigma_N$.
:::

::: proof
Sia $U$ un aperto non vuoto di $\Sigma_N$. Per la @prop:symb-cylinders contiene un cilindro $[w]$. La parola $w$ compare in $s^*$, da una certa posizione $k$. Allora $\sigma^k(s^*)$ inizia con $w$, quindi $\sigma^k(s^*) \in U$.
:::

Ogni parola compare in $s^*$ infinite volte, come parte di parole più lunghe. Quindi l'orbita di $s^*$ visita ogni aperto infinite volte.

## Lo shift a due lati

Lo shift cancella il primo simbolo, quindi dimentica il passato. Le successioni con gli indici in tutto $\mathbb{Z}$ lo conservano. Sia $\Sigma_N^{\mathbb{Z}}$ l'insieme delle successioni a due lati $s = \ldots s_{-2} s_{-1} . s_0 s_1 s_2 \ldots$, dove il punto sta davanti alla posizione $0$, con la distanza
$$ d(s, t) = \sum_{i \in \mathbb{Z}} \frac{\delta(s_i, t_i)}{2^{|i|}} . $$
I cilindri fissano ora i simboli nelle posizioni da $-n$ a $n$. Lo **shift a due lati** è l'applicazione $\sigma(s)_i = s_{i+1}$, che sposta il punto di una posizione a destra.

::: proposition prop:symb-two-sided (Lo shift a due lati)
Lo spazio $\Sigma_N^{\mathbb{Z}}$ è compatto, totalmente disconnesso e privo di punti isolati. Lo shift a due lati è un omeomorfismo di questo spazio, ha esattamente $N^n$ punti con $\sigma^n(s) = s$, i suoi punti periodici sono densi, e ha un'orbita densa.
:::

::: proof
Le dimostrazioni della @prop:symb-cantor e della @prop:symb-cylinders si adattano, con le posizioni $|i| \le n$ al posto di $i < n$. Lo shift a due lati è una biiezione, con inversa $\sigma^{-1}(s)_i = s_{i-1}$. Come nella parte 1 del @thm:symb-shift, $d(\sigma(s), \sigma(t)) \le 2\, d(s, t)$ e $d(\sigma^{-1}(s), \sigma^{-1}(t)) \le 2\, d(s, t)$, quindi le due applicazioni sono continue. Un punto con $\sigma^n(s) = s$ ripete un blocco $s_0 \ldots s_{n-1}$ nelle due direzioni. Per la densità, ripeti il blocco $s_{-n} \ldots s_{n}$. Per un'orbita densa, metti la successione $s^*$ della @prop:symb-dense-orbit nelle posizioni $i \ge 0$, e $0$ nelle posizioni $i < 0$.
:::

Lo shift a un lato non è iniettivo, quindi non è coniugato allo shift a due lati, benché i due abbiano lo stesso numero di punti periodici. Il Capitolo 9 trova lo shift a due lati all'interno di un'applicazione del piano, il ferro di cavallo di Smale.

::: check chk:symb-shift
1. Elenca i punti $s \in \Sigma_2$ con $\sigma^3(s) = s$, e raggruppali in orbite.
2. Trova le tre controimmagini di $s = \overline{0}$ sotto lo shift di $\Sigma_3$.
3. Per quale $k$ l'orbita $\sigma^k(s^*)$ entra per la prima volta nel cilindro $[11]$, per la successione $s^*$ della @prop:symb-dense-orbit con $N = 2$?
:::
