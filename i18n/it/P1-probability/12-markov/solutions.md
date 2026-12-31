---
title: Soluzioni
source: content/P1-probability/12-markov/solutions.md
source_hash: "c501ed59"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:markov-property
1. $P(2, 3) P(3, 2) P(2, 1) = \frac12 \cdot \frac13 \cdot \frac12 = \frac{1}{12}$.
2. Altri due giorni sereni e poi un giorno non sereno: $0.7 \cdot 0.7 \cdot 0.3 = 0.147$.
3. Gli stati sono 0, 1, 2. Le righe sono $P(0, 1) = 1$; $P(1, 0) = P(1, 2) = \frac12$; $P(2, 1) = 1$. Tutte le altre voci sono 0.
:::

::: answer chk:markov-n-step
1. $P^2(1, j) = \sum_k P(1, k) P(k, j) = P(2, j)$, poiché $P(1, 2) = 1$. Quindi la riga è $\left(\frac12, 0, \frac12\right)$.
2. $P^2(2, 0) = 0.2 \cdot 0.7 + 0.3 \cdot 0.3 + 0.5 \cdot 0.2 = 0.14 + 0.09 + 0.10 = 0.33$.
3. Per l'@eq:markov-ck con $m = n$, si ha $P^{2n}(i, i) = \sum_k P^n(i, k) P^n(k, i)$. Tutti i termini sono non negativi, quindi la somma è almeno il suo termine con $k = j$.
:::

::: answer chk:markov-classes
1. Per $0 < p < 1$ le classi sono $\{0\}$, $\{1, 2, 3\}$ e $\{4\}$. Le classi $\{0\}$ e $\{4\}$ sono chiuse; $\{1, 2, 3\}$ non lo è, poiché la catena passa da 1 a 0.
2. Il cammino $1 \to 2 \to 3 \to 1$ mostra che tutti gli stati comunicano, quindi la catena è irriducibile. $P(3, 3) = \frac13 > 0$, quindi $d(3) = 1$, e tutti gli stati hanno periodo 1 per la @prop:markov-period-class.
3. Il ciclo con 5 vertici è un ciclo dispari, quindi non è bipartito, e il periodo è 1 per l'@ex:markov-graph-period. Il ciclo con 6 vertici è bipartito, e il periodo è 2.
:::

::: answer chk:markov-hitting
1. Le equazioni sono $r_1 = \frac12 r_2 + \frac12$, $r_2 = \frac12 r_1 + \frac12 r_3$, $r_3 = \frac12 r_2$. L'equazione centrale dice che $r_1, r_2, r_3$ sono in progressione aritmetica con $r_0 = 1$ e $r_4 = 0$, quindi $r_1 = \frac34$. Per la lunghezza, $k_1 = 1 + \frac12 k_2$, $k_3 = 1 + \frac12 k_2$, e $k_2 = 1 + \frac12 (k_1 + k_3) = 2 + \frac12 k_2$, quindi $k_2 = 4$.
2. Prendi come stato il numero attuale di teste di fila: $k_0 = 1 + \frac12 k_1 + \frac12 k_0$, $k_1 = 1 + \frac12 k_2 + \frac12 k_0$, $k_2 = 1 + \frac12 k_0$, e $k_3 = 0$. La soluzione è $k_0 = 14$.
3. Sia $A = \{\text{sereno}\}$. Allora $k_C = 1 + 0.4 k_C + 0.3 k_R$ e $k_R = 1 + 0.3 k_C + 0.5 k_R$. La seconda dà $k_R = 2 + 0.6 k_C$, e poi la prima dà $0.42 k_C = 1.6$, quindi $k_C = \frac{80}{21} \approx 3.81$ giorni. Come verifica, il tempo medio di ritorno al sereno è $1 + 0.2 k_C + 0.1 k_R = 1 + \frac{16}{21} + \frac{9}{21} = \frac{46}{21}$, come dice l'@eq:markov-kac.
:::

::: answer chk:markov-recurrence
1. $P^{2n}(0, 0) = a_n$, e la maggiorazione del @lem:markov-central-binomial dà l'enunciato. $P^4(0, 0) = \binom42 2^{-4} = \frac{6}{16} = \frac38$, inferiore a $\frac{1}{\sqrt5} \approx 0.447$.
2. Gli stati 0 e 3 sono assorbenti, quindi sono ricorrenti. Gli stati 1 e 2 formano una classe che non è chiusa, quindi sono transitori.
3. Per la @prop:markov-returns-geometric il numero medio di ritorni è $\frac{3/4}{1/4} = 3$. Per il @thm:recurrence-criterion, $\sum_{n \ge 0} P^n(i, i) = \frac{1}{1 - 3/4} = 4$: la visita al tempo 0 e 3 ritorni.
:::

::: answer chk:markov-stationary
1. Le equazioni sono $\pi_1 = \frac12 \pi_2 + \frac13 \pi_3$, $\pi_2 = \pi_1 + \frac13 \pi_3$, $\pi_3 = \frac12 \pi_2 + \frac13 \pi_3$. L'ultima dà $\pi_3 = \frac34 \pi_2$, e la prima dà $\pi_1 = \frac34 \pi_2$. Quindi $\pi = \frac{1}{10}(3, 4, 3)$ e il tempo medio di ritorno in 1 è $\frac{10}{3}$.
2. $\pi = \left(\frac{b}{a + b}, \frac{a}{a + b}\right)$. Verifica: $\pi(0) a = \pi(1) b$, quindi i flussi tra i due stati sono uguali.
3. $\pi(1) = \frac38$, quindi il tempo medio di ritorno è $\frac83$.
:::

::: answer chk:markov-convergence
1. $\frac12 (0.3 + 0 + 0.3) = 0.3$, ottenuto dall'evento $\{1\}$, il primo stato.
2. $\frac12 \sum_j |P(0, j) - \pi(j)|$. Il primo stato ha $0.7 - \frac{21}{46} = \frac{11.2}{46}$, ed è l'unico stato con $P(0, j) > \pi(j)$. Per la @prop:markov-tv-formula la distanza è $\frac{11.2}{46} \approx 0.2435$.
3. Il ciclo con 6 vertici è bipartito. Colora i suoi vertici di nero e bianco; i vicini hanno colori diversi. Ogni passo cambia il colore di ogni copia, quindi le due copie hanno sempre colori diversi e non si trovano mai nello stesso vertice.
:::

::: answer chk:markov-ergodic
1. Ogni vertice ha grado 2, quindi la legge stazionaria è uniforme, $\frac17$ in ogni vertice, e il tempo medio di ritorno è 7.
2. $P(3, 1) = \frac13 > 0$, ma $P(1, 3) = 0$. Il bilancio dettagliato richiederebbe $\pi(3) \cdot \frac13 = \pi(1) \cdot 0$, quindi $\pi(3) = 0$. Ma la legge stazionaria è $\frac{1}{10}(3, 4, 3)$, con $\pi(3) > 0$, ed è l'unica.
3. Ogni casella ha grado 14, quindi la legge stazionaria è uniforme, e il tempo medio di ritorno è 64 mosse.
:::

## Esercizi

::: solution exr:markov-weather-paths
1. $P(S, C) P(C, C) P(C, R) = 0.2 \cdot 0.4 \cdot 0.3 = 0.024$.
2. $P^3(0, 2) = 0.57 \cdot 0.1 + 0.25 \cdot 0.3 + 0.18 \cdot 0.5 = 0.057 + 0.075 + 0.09 = 0.222$.
3. Tieni solo gli stati sereno e nuvoloso. Parti da $(1, 0)$ e moltiplica per le righe ristrette a questi stati: $(0.7, 0.2)$, poi $(0.7 \cdot 0.7 + 0.2 \cdot 0.3, \ 0.7 \cdot 0.2 + 0.2 \cdot 0.4) = (0.55, 0.22)$, poi $(0.451, 0.198)$. La probabilità è $0.451 + 0.198 = 0.649$.
:::

::: solution exr:markov-two-state
1. Per $n = 0$ la formula dà 1. Per l'@eq:markov-n-step, $P^{n+1}(0, 0) = P^n(0, 0)(1 - a) + (1 - P^n(0, 0)) b = b + (1 - a - b) P^n(0, 0)$. Sostituisci la formula per $n$ nel secondo membro: $b + (1 - a - b)\frac{b}{a + b} = \frac{b}{a + b}$, e il secondo termine guadagna un fattore $1 - a - b$.
2. La legge stazionaria è $\left(\frac{b}{a + b}, \frac{a}{a + b}\right)$. Poiché $|1 - a - b| < 1$, $P^n(0, 0) \to \frac{b}{a + b} = \pi(0)$, con velocità $|1 - a - b|^n$.
3. Per $a = b = 1$ la catena alterna tra 0 e 1. La formula vale ancora e dà $P^n(0, 0) = \frac12 (1 + (-1)^n)$, che non ha limite: la catena ha periodo 2.
:::

::: solution exr:markov-doubly-stochastic
Per la legge uniforme $u(i) = \frac{1}{|S|}$, $\sum_i u(i) P(i, j) = \frac{1}{|S|} \sum_i P(i, j) = \frac{1}{|S|}$, perché la somma della colonna di $j$ è 1. Per il mazzo, sia $q(\rho)$ la probabilità che la mescolata applichi la permutazione $\rho$. La probabilità di passare dall'ordine $\sigma$ all'ordine $\tau$ è $q(\rho)$ per l'unica permutazione $\rho$ che porta $\sigma$ in $\tau$. Per un $\tau$ fissato, ogni $\rho$ deriva da un unico $\sigma$, quindi la somma della colonna di $\tau$ è $\sum_\rho q(\rho) = 1$. La matrice è doppiamente stocastica e la legge uniforme è stazionaria.
:::

::: solution exr:markov-classes-find
I cammini $1 \to 2 \to 1$ e $3 \to 4 \to 5 \to 3$ danno le classi $\{1, 2\}$ e $\{3, 4, 5\}$, e 6 è assorbente. Nessuna freccia entra in 1 o 2 dagli altri stati, e nessuna freccia esce da 6. La classe chiusa è $\{6\}$. La classe $\{1, 2\}$ non è chiusa ($2 \to 3$), e $\{3, 4, 5\}$ non è chiusa ($5 \to 6$). Gli stati 1 e 2 hanno periodo 2. Un ritorno a 3, 4 o 5 percorre il ciclo $3 \to 4 \to 5 \to 3$, quindi questi stati hanno periodo 3.
:::

::: solution exr:markov-roulette
Qui $\rho = \frac{19}{18}$. La probabilità di rovina è $\frac{\rho^{10} - \rho^{20}}{1 - \rho^{20}} \approx 0.632$ e il numero medio di scommesse è $\frac{10}{q - p} - \frac{20}{q - p} \cdot \frac{1 - \rho^{10}}{1 - \rho^{20}} \approx 97.7$, con $q - p = \frac{1}{37}$. In un gioco equo la probabilità di rovina è $\frac12$ e la media è $10 \cdot 10 = 100$ scommesse. Il piccolo vantaggio di $\frac{1}{37}$ per scommessa alza la probabilità di rovina di $0.13$.
:::

::: solution exr:markov-function
Sapendo che $Y_0 = a$ e $Y_1 = a$, la catena aveva $X_0 = 1$ e $X_1 = 2$, poiché $2 \to 3$ avrebbe dato $Y_1 = b$. Allora $X_2 = 3$ e $Y_2 = b$. Quindi $\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = a) = 0$. Sapendo che $Y_0 = b$ e $Y_1 = a$, la catena aveva $X_0 = 3$, $X_1 = 1$, quindi $X_2 = 2$ e $Y_2 = a$: la probabilità condizionata è 1. Tutte e due le condizioni hanno probabilità positiva $\frac13$. La legge di $Y_2$ dato il passato non dipende solo da $Y_1$, quindi $(Y_n)$ non è una catena di Markov. Lo stato $a$ nasconde se la catena si trova in 1 o in 2.
:::

::: solution exr:markov-patterns
1. Gli stati sono 0 (ancora niente) e 1 (l'ultimo lancio ha dato testa). Una testa da 0 porta a 1. Da 1 una testa lascia nello stato 1, mentre una croce chiude l'attesa. Quindi $k_0 = 1 + \frac12 k_1 + \frac12 k_0$ e $k_1 = 1 + \frac12 k_1$. Allora $k_1 = 2$ e $k_0 = 2 + k_1 = 4$.
2. Le equazioni del @chk:markov-hitting danno $k_0 = 2 + k_1$, $k_1 = \frac32 + \frac34 k_0$, quindi $k_0 = \frac72 + \frac34 k_0$ e $k_0 = 14$.
3. Ognuna delle due sequenze compare in una data coppia di lanci con probabilità $\frac14$, quindi a lungo andare compare in media una volta ogni 4 coppie. Due sequenze HH possono sovrapporsi: i lanci HHH ne contengono due. Quindi HH arriva a grappoli, e gli intervalli tra i grappoli sono in media più lunghi di 4. Due sequenze HT non possono sovrapporsi. Nella catena, dallo stato 1 la sequenza HT manca se esce testa, e il cammino resta in 1. La sequenza HH manca se esce croce, e il cammino torna a 0.
:::

::: solution exr:markov-reflecting-walk
Per il @thm:first-step-analysis, $k_N = 0$, $k_0 = 1 + k_1$ e $k_i = 1 + \frac12 (k_{i-1} + k_{i+1})$ per $0 < i < N$. La successione $N^2 - i^2$ soddisfa queste relazioni: $1 + \frac12 (2N^2 - (i - 1)^2 - (i + 1)^2) = 1 + N^2 - i^2 - 1$ e $1 + N^2 - 1 = N^2$. Le equazioni fissano la soluzione: $k_0$ e la prima equazione danno $k_1$, e le equazioni intermedie danno ogni $k_{i+1}$ a partire da $k_i$ e $k_{i-1}$. Quindi $k_N$ è una funzione lineare di $k_0$ e $k_N = 0$ fissa $k_0$. La soluzione è finita, quindi è quella minima, e $k_i = N^2 - i^2$.
:::

::: solution exr:markov-period-gcd
I tempi di ritorno sono le somme $3a + 5b$ con $a, b \ge 0$ e $a + b \ge 1$. Il massimo comun divisore di 3 e 5 è 1, quindi il periodo è 1. L'insieme è $R(i) = \{3, 5, 6, 8, 9, 10, 11, \dots\}$: i numeri 1, 2, 4 e 7 sono assenti, e $8 = 3 + 5$, $9 = 3 \cdot 3$, $10 = 2 \cdot 5$ danno tre elementi consecutivi, quindi ogni $n \ge 8$ è un elemento. Il più piccolo $N$ è 8. Nell'@exr:markov-large-returns, $1 = 2 \cdot 3 - 5$ dà $p = 6$ e $q = 5$, e la maggiorazione $q^2 = 25$ è molto più grande di 8. Il valore esatto $ab - a - b + 1$ per due numeri coprimi $a$ e $b$ è un teorema di Sylvester.
:::

::: solution exr:markov-biased-walk
1. Un ritorno in $2n$ passi ha $n$ passi verso l'alto e $n$ verso il basso, quindi $P^{2n}(0, 0) = \binom{2n}{n} p^n q^n$. Poiché $\binom{2n}{n} \le 2^{2n}$, questo è al massimo $(4pq)^n$. Inoltre $1 - 4pq = (p + q)^2 - 4pq = (p - q)^2 > 0$.
2. La serie $\sum_n (4pq)^n$ converge, quindi $\sum_n P^n(0, 0) < \infty$ e 0 è transitorio. La passeggiata è irriducibile, quindi tutti gli stati sono transitori.
3. $X_n$ è una somma di passi indipendenti con media $p - q \ne 0$. Per la legge forte, $\frac{X_n}{n} \to p - q$ con probabilità 1, quindi $|X_n| \to \infty$ e la passeggiata visita 0 solo un numero finito di volte.
:::

::: solution exr:markov-king
La passeggiata del re è la passeggiata aleatoria su un grafo, quindi $\pi(u) = \frac{\deg u}{2|E|}$ per l'@ex:markov-graph-walk. La scacchiera ha 4 angoli di grado 3, 24 caselle sui bordi di grado 5 e 36 caselle interne di grado 8. I gradi danno $12 + 120 + 288 = 420$. Un angolo ha $\pi = \frac{3}{420} = \frac{1}{140}$, quindi per l'@eq:markov-kac il tempo medio di ritorno è di 140 mosse.
:::

::: solution exr:markov-restart
L'evento $A$ è unione disgiunta degli eventi $\{X_0 = i_0, \dots, X_m = i_m\}$ con $i_m = i$, uno per ogni cammino in un insieme $B$ di cammini. Somma l'@eq:markov-path su questi cammini:
$$ \mathbb{P}(A \cap \{X_{m+1} = j_1, \dots, X_{m+n} = j_n\}) = \sum_{(i_0, \dots, i_m) \in B} \mu(i_0) P(i_0, i_1) \cdots P(i_{m-1}, i) \cdot P(i, j_1) P(j_1, j_2) \cdots P(j_{n-1}, j_n) . $$
La somma dei primi fattori è $\mathbb{P}(A)$ e gli ultimi fattori non dipendono dal cammino. Quindi il primo membro è $\mathbb{P}(A) \, P(i, j_1) \cdots P(j_{n-1}, j_n)$. Dividi per $\mathbb{P}(A)$ e usa l'@eq:markov-path per la catena che parte da $i$.
:::

::: solution exr:markov-large-returns
Dalla nota dopo la @def:period, un numero finito di elementi $a_1, \dots, a_r$ di $A$ ha massimo comun divisore 1. Anzitutto troviamo interi $c_1, \dots, c_r$ tali che $c_1 a_1 + \dots + c_r a_r = 1$, per induzione su $r$. Per $r = 1$ si ha $a_1 = 1$ e $c_1 = 1$. Per $r \ge 2$, sia $g$ il massimo comun divisore di $a_1, \dots, a_{r-1}$. Per induzione, $g$ è una combinazione intera di $a_1, \dots, a_{r-1}$. Ogni divisore comune di $g$ e $a_r$ divide tutti gli $a_1, \dots, a_r$, quindi $\gcd(g, a_r) = 1$, e il @thm:bezout dà $x g + y a_r = 1$. Sostituisci in questa equazione la combinazione per $g$.

Sia ora $p$ la somma dei termini $c_k a_k$ con $c_k > 0$, e sia $q$ l'opposto della somma dei termini con $c_k < 0$. Allora $p - q = 1$, e $p \in A$ perché $A$ è chiusa rispetto all'addizione. Se $q = 0$, allora $p = 1 \in A$, e ogni $n \ge 1$ è una somma di numeri 1, quindi $N = 1$ funziona. Altrimenti anche $q \in A$. Sia $N = q^2$ e $n \ge N$. Dividi: $n = aq + b$ con $0 \le b < q$, quindi $a \ge q > b$. Allora
$$ n = aq + b(p - q) = (a - b) q + b p , $$
una somma di $a - b \ge 1$ copie di $q$ e $b \ge 0$ copie di $p$. Quindi $n \in A$.
:::

::: solution exr:markov-mean-time-eq
Per la formula della coda (@prop:tail-formula), $k_i = \sum_{m \ge 1} \mathbb{P}_i(H_A \ge m)$; questo vale anche quando $H_A$ può essere $\infty$, e allora tutti e due i membri valgono $\infty$. Per $i \notin A$, $\mathbb{P}_i(H_A \ge 1) = 1$, e l'argomento del primo passo dà $\mathbb{P}_i(H_A \ge m + 1) = \sum_j P(i, j) \mathbb{P}_j(H_A \ge m)$. Per $j \in A$ e $m \ge 1$ l'ultimo fattore è 0, quindi contano solo i $j \notin A$. Sommando su $m \ge 1$:
$$ k_i = 1 + \sum_{m \ge 1} \sum_{j \notin A} P(i, j) \, \mathbb{P}_j(H_A \ge m) = 1 + \sum_{j \notin A} P(i, j) \, k_j . $$
L'ordine delle somme si può cambiare perché tutti i termini sono non negativi. Per la minimalità, sia $(x_i)$ con valori in $[0, \infty]$ che soddisfa l'@eq:markov-time-eq. Lo stesso ragionamento induttivo della dimostrazione della parte 1 mostra $x_i \ge \sum_{m=1}^{n} \mathbb{P}_i(H_A \ge m)$ per ogni $n$: per $i \notin A$,
$$ x_i = 1 + \sum_{j \notin A} P(i, j) \, x_j \ge 1 + \sum_{j \notin A} P(i, j) \sum_{m=1}^{n} \mathbb{P}_j(H_A \ge m) = \sum_{m=1}^{n+1} \mathbb{P}_i(H_A \ge m) . $$
Ora fai tendere $n \to \infty$.
:::

::: solution exr:markov-central-binomial
Da $\binom{2n}{n} = \binom{2n-2}{n-1} \frac{(2n)(2n-1)}{n^2}$ ottieni $a_n = a_{n-1} \frac{2n - 1}{2n}$, e $a_1 = \frac12$. Quindi $a_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$. Per la maggiorazione, $(2k - 1)^2 \le (2k - 1)(2k + 1)$ dà $\left(\frac{2k - 1}{2k}\right)^2 \le \frac{2k - 1}{2k + 1}$, e il prodotto di queste frazioni per $k = 1, \dots, n$ è telescopico e resta $\frac{1}{2n + 1}$. Per la minorazione, $(2k - 1)^2 \ge (2k - 2) \cdot 2k$ dà $\left(\frac{2k - 1}{2k}\right)^2 \ge \frac{k - 1}{k}$ per $k \ge 2$, e
$$ a_n^2 = \frac14 \prod_{k=2}^{n} \left(\frac{2k - 1}{2k}\right)^2 \ge \frac14 \prod_{k=2}^{n} \frac{k - 1}{k} = \frac{1}{4n} . $$
:::

::: solution exr:markov-geometric-tail
Per ogni $i$ scegli $m_i$ con $P^{m_i}(i, k) > 0$. Sia $m$ il più grande tra i $m_i$, almeno 1, e sia $\varepsilon$ il più piccolo tra i valori $P^{m_i}(i, k)$. Allora $\mathbb{P}_i(H_k \le m) \ge \mathbb{P}_i(X_{m_i} = k) \ge \varepsilon$ per ogni $i$. Procediamo ora per induzione su $t$. L'evento $\{H_k > tm\}$ è l'unione disgiunta degli eventi $A_l = \{H_k > tm, X_{tm} = l\}$, e ogni $A_l$ dipende solo da $X_0, \dots, X_{tm}$. Condizionando a $A_l$, la catena riparte da $l$ per la @prop:markov-restart, ed evita $k$ per altri $m$ passi con probabilità al più $1 - \varepsilon$. Quindi
$$ \mathbb{P}_i(H_k > (t + 1) m) \le \sum_l \mathbb{P}_i(A_l) (1 - \varepsilon) = \mathbb{P}_i(H_k > tm) (1 - \varepsilon) . $$
Per la formula della coda, $\mathbb{E}_i[H_k] = \sum_{s \ge 0} \mathbb{P}_i(H_k > s)$. Raggruppa i valori di $s$ in blocchi di $m$: il blocco $tm \le s < (t + 1) m$ contribuisce al più $m (1 - \varepsilon)^t$, e la serie geometrica (@prop:ser-geometric) dà la maggiorazione $\frac{m}{\varepsilon}$. Infine, per l'analisi del primo passo, $\mathbb{E}_k[T_k] = 1 + \sum_j P(k, j) \mathbb{E}_j[H_k] \le 1 + \frac{m}{\varepsilon}$.
:::

::: solution exr:markov-tv-formula
Sia $B$ un evento. I punti di $B$ fuori da $B^*$ hanno $\mu(i) - \nu(i) \le 0$, e i punti di $B^*$ fuori da $B$ hanno $\mu(i) - \nu(i) > 0$. Quindi
$$ \mu(B) - \nu(B) \le \sum_{i \in B \cap B^*} (\mu(i) - \nu(i)) \le \sum_{i \in B^*} (\mu(i) - \nu(i)) = \mu(B^*) - \nu(B^*) . $$
Lo stesso ragionamento con $\mu$ e $\nu$ scambiati dà $\nu(B) - \mu(B) \le \nu(C) - \mu(C)$ per il complementare $C$ di $B^*$. Tutte e due le leggi hanno massa totale 1, quindi $\nu(C) - \mu(C) = \mu(B^*) - \nu(B^*)$. Questo dimostra la prima uguaglianza, e l'evento $B^*$ raggiunge il massimo. Per la seconda, $\sum_i |\mu(i) - \nu(i)|$ è la somma su $B^*$ di $\mu(i) - \nu(i)$ più la somma su $C$ di $\nu(i) - \mu(i)$, e queste due somme sono uguali.
:::

::: solution exr:markov-lean
L'insieme `rowStochastic ℝ n` è un sottomonoide, quindi è chiuso rispetto a prodotti e potenze. I lemmi generali `mul_mem` e `pow_mem` per i sottomonoidi fanno il lavoro:

```lean
open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (P Q : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (hQ : Q ∈ rowStochastic ℝ n) :
    P * Q ∈ rowStochastic ℝ n :=
  mul_mem hP hQ

example {n : Type*} [Fintype n] [DecidableEq n] (P : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (k : ℕ) :
    P ^ k ∈ rowStochastic ℝ n :=
  pow_mem hP k
```

Il secondo esempio afferma che $P^k$ è una matrice di transizione, come mostrato dopo l'@eq:markov-n-step. Mathlib lo dimostra per induzione su $k$: $P^0$ è l'identità, che è stocastica per righe, e $P^{k+1} = P^k P$ è il prodotto di due matrici stocastiche per righe, che è il primo esempio. La dimostrazione del primo esempio è il calcolo $\sum_j \sum_l P(i, l) Q(l, j) = \sum_l P(i, l) = 1$ dopo l'@eq:markov-n-step.
:::

::: solution exr:markov-pagerank-compute
Il test `TestPageRankDamping` del pacchetto Go dà questi risultati.

| $d$ | passi | PageRank delle pagine da 0 a 5 |
| --- | --- | ------ |
| $0.5$ | 25 | $0.2389, 0.1532, 0.2502, 0.1220, 0.1138, 0.1220$ |
| $0.85$ | 52 | $0.3347, 0.1747, 0.3381, 0.0526, 0.0473, 0.0526$ |
| $0.99$ | 73 | $0.3949, 0.1978, 0.3951, 0.0042, 0.0038, 0.0042$ |

Le pagine 3, 4 e 5 non hanno link dalle pagine 0, 1 e 2. Il navigatore le raggiunge solo con un salto, e poi segue presto i link che lo riportano a 0 e 2. Al crescere di $d$, i salti diventano più rari e la quota di queste pagine scende da $0.358$ a $0.012$. Il numero di passi cresce con $d$, ma più lentamente di quanto suggerisce la maggiorazione $d^n$ dell'@exr:markov-pagerank-rate: per questo web il secondo autovalore in valore assoluto di $G$ ha modulo circa $0.71 d$.
:::

::: solution exr:markov-return-compute
Con i semi del test `TestReturnFraction`, le frazioni sono $0.9919$, $0.7351$ e $0.3388$ per $d = 1, 2, 3$. Altri semi danno altri valori entro circa $0.01$. Per $d = 3$ la frazione è vicina a $0.3405$: una passeggiata nello spazio che torna indietro di solito lo fa presto, e la probabilità di un primo ritorno dopo $10^4$ passi è piccola. Per $d = 2$ è ben lontana da 1, perché la probabilità di nessun ritorno entro il tempo $n$ decresce solo come $\frac{\pi}{\ln n}$. Per $d = 1$, una passeggiata di $2m$ passi non ha ritorno con probabilità $a_m$ (vedi @exr:markov-biased-walk per il metodo). Con $m = 5000$, $a_{5000} \approx \frac{1}{\sqrt{5000 \pi}} \approx 0.0080$, e la simulazione dà $1 - 0.9919 = 0.0081$.
:::

::: solution exr:markov-excursions
Per induzione su $r$. Per $r = 1$ l'enunciato è $\mathbb{P}_k(\tau_1 = l_1) = \mathbb{P}_k(T_k = l_1)$, che è la definizione. Sia $m = l_1 + \dots + l_r$ e sia $A$ l'evento $\{L_1 = l_1, \dots, L_r = l_r\}$. Dipende solo da $X_0, \dots, X_m$, e $A \subset \{X_m = k\}$. Se $\mathbb{P}_k(A) > 0$, allora per la @prop:markov-restart la catena dopo il tempo $m$ è la catena partita da $k$, quindi $\mathbb{P}_k(L_{r+1} = l \mid A) = \mathbb{P}_k(T_k = l)$. Moltiplica per $\mathbb{P}_k(A)$ e usa l'ipotesi induttiva. Se $\mathbb{P}_k(A) = 0$, tutti e due i membri dell'enunciato per $r + 1$ sono 0.
:::

::: solution exr:markov-coupling-glue
1. $Z_0 = Y_0$, poiché $T = 0$ significa $X_0 = Y_0$, quindi $Z_0 \sim \nu$. Fissa una storia $h$ della coppia fino al tempo $n$. Questa storia dice se $T \le n$. Se $T \le n$, allora $Z_n = X_n$ e $Z_{n+1} = X_{n+1}$, che ha legge $P(X_n, \cdot)$ dato $h$. Se $T > n$, allora $Z_n = Y_n$ e $Z_{n+1} = Y_{n+1}$: se $T = n + 1$, allora comunque $X_{n+1} = Y_{n+1}$. Dato $h$, $Y_{n+1}$ ha legge $P(Y_n, \cdot)$. Quindi in tutti e due i casi $\mathbb{P}(Z_{n+1} = z \mid h) = P(Z_n, z)$. Somma sulle storie $h$ che danno il cammino $z_0, \dots, z_n$ a $Z$: $\mathbb{P}(Z_0 = z_0, \dots, Z_{n+1} = z_{n+1}) = \mathbb{P}(Z_0 = z_0, \dots, Z_n = z_n) P(z_n, z_{n+1})$. Per induzione questa è l'@eq:markov-path, e $Z$ è una catena da $\nu$ per la @prop:markov-path.
2. $(X_n, Z_n)$ è un accoppiamento di $\mu P^n$ e $\nu P^n$, e $X_n \ne Z_n$ solo se $n < T$. Per il @lem:coupling-inequality, $d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$.
:::

::: solution exr:markov-pagerank-rate
1. $\mu U(j) = \sum_i \mu(i) \frac1m = \frac1m$ per ogni legge $\mu$. Quindi $\mu U = \nu U$, e $\mu G - \nu G = (1 - d)(\mu U - \nu U) + d (\mu - \nu) Q = d (\mu - \nu) Q$. Le righe di $G$ relative alle pagine senza link sono uniformi e hanno questa forma con una riga uniforme di $Q$.
2. $\sum_j \left|\sum_i (\mu(i) - \nu(i)) Q(i, j)\right| \le \sum_j \sum_i |\mu(i) - \nu(i)| Q(i, j) = \sum_i |\mu(i) - \nu(i)|$, per la disuguaglianza triangolare e le somme di riga di $Q$.
3. Per le parti 1 e 2, $\sum_j |\mu G(j) - \nu G(j)| \le d \sum_i |\mu(i) - \nu(i)|$. Applica questo $n$ volte con $\nu = \pi$, $\pi G = \pi$: $d_{TV}(\mu G^n, \pi) \le d^n \, d_{TV}(\mu, \pi) \le d^n$.
:::

::: solution exr:markov-tree-reversible
Fissa una radice $r$ e poni $\pi(r) = 1$. Per un vertice $v \ne r$, sia $u$ il vertice che precede $v$ nell'unico cammino da $r$ a $v$, e poni $\pi(v) = \pi(u) \frac{P(u, v)}{P(v, u)}$, che è positivo. Allora l'@eq:markov-detailed-balance vale per ogni arco dell'albero, per costruzione. Per una coppia $i \ne j$ che non è un arco, $P(i, j) = P(j, i) = 0$, e tutti e due i membri sono 0. Per $i = j$ i due membri sono uguali. Dividi per $\sum_v \pi(v)$ per ottenere una legge. Soddisfa il bilancio dettagliato, quindi la catena è reversibile. La rovina del giocatore e la catena di Ehrenfest ne sono esempi: il loro grafo è un cammino, che è un albero.
:::

::: solution exr:markov-polya-three
1. Il termine relativo a $(i - 1, j + 1, k)$ diviso per il termine relativo a $(i, j, k)$ è $\frac{i}{j + 1}$, che è maggiore di 1 se $i \ge j + 2$. Quindi un termine massimo ha i suoi tre numeri a distanza al più 1 l'uno dall'altro.
2. Consideriamo prima $n = 3m$. Per la formula di Stirling, $\frac{(3m)!}{(m!)^3} 3^{-3m} \sim \frac{\sqrt{2\pi \cdot 3m}}{(2\pi m)^{3/2}} = \frac{\sqrt3}{2\pi m}$, quindi $n Q_n \to \frac{3\sqrt3}{2\pi}$ lungo $n = 3m$. Per $n = 3m + 1$ il termine massimo è in $(m + 1, m, m)$ ed è il termine per $3m$ moltiplicato per $\frac{3m + 1}{3(m + 1)}$. Per $n = 3m + 2$ è in $(m + 1, m + 1, m)$ ed è il termine per $3m$ moltiplicato per $\frac{(3m + 1)(3m + 2)}{9 (m + 1)^2}$. Tutti e due i fattori tendono a 1. Quindi $n Q_n$ converge lungo ogni classe di $n$ modulo 3 ed è limitato: $Q_n \le \frac{c}{n}$.
3. $P^{2n}(0, 0) \le a_n Q_n \le \frac{1}{\sqrt{2n + 1}} \cdot \frac{c}{n} \le \frac{c}{n^{3/2}}$, e $\sum n^{-3/2}$ converge (per la @prop:p-series).
4. Su $\mathbb{Z}^4$, $P^{2n}(0, 0) = \sum_{i+j+k+l=n} \frac{(2n)!}{(i! j! k! l!)^2} 8^{-2n} = a_n \sum \left(\frac{n!}{i! j! k! l!} 4^{-n}\right)^2$. Il termine massimo della legge con quattro scatole è dell'ordine di $n^{-3/2}$ con lo stesso ragionamento, quindi $P^{2n}(0, 0) \le c \, n^{-2}$ e la serie converge.
:::
