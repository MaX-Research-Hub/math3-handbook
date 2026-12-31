---
title: Soluzioni
source: content/D11-olympiad-combinatorics/06-counting-twice/solutions.md
source_hash: "73559272"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dbc-twice
1. Conta le coppie (studente, club dello studente). Contando per studenti ottieni $30 \cdot 4 = 120$, e per club $8c$, quindi ci sono $c = 15$ club. Con 7 membri per club, $7c = 120$ non ha soluzione intera, quindi questo è impossibile.
2. La terza equazione dà $r = \lambda (n - 1)/(k - 1) = 6/2 = 3$, e la prima dà $m = nr/k = 21/3 = 7$. Il piano di Fano ha 7 rette e ogni punto ne appartiene a 3.
3. La retta nella direzione $(1, 1)$ è $\{(0, 0), (1, 1), (2, 2)\}$, e la retta nella direzione $(1, 2)$ è $\{(0, 0), (1, 2), (2, 1)\}$. Con la riga e la colonna di $(0, 0)$, per esso passano quattro rette, il valore $r = 4$ dell'@ex:dbc-grid.
:::

::: answer chk:dbc-pairs
1. Nove punti hanno $\binom{9}{2} = 36$ coppie, e ogni insieme scelto ne usa 3, quindi $3m \le 36$ e $m \le 12$. Le 12 rette dell'@ex:dbc-grid raggiungono la stima.
2. Per $x = 0, 1, \dots, 7$ i valori sono $21, 15, 11, 9, 9, 11, 15, 21$. Il minimo è $9 = 3^2$, in $x = 3$ e $x = 4$.
3. Leggi le caselle ombreggiate della @fig:dbc-judges. Le coppie con $J_1$ concordano su 3, 4, 4 e 4 concorrenti, con $J_2$, $J_3$, $J_4$ e $J_5$. Le coppie $J_2 J_3$, $J_2 J_4$ e $J_2 J_5$ concordano su 3, 3 e 1. Le coppie $J_3 J_4$, $J_3 J_5$ e $J_4 J_5$ concordano su 2, 4 e 4. Il totale è $32$, e il valore massimo è $k = 4$.
:::

::: answer chk:dbc-weights
1. L'identità ha 4 punti fissi. Una permutazione con esattamente 3 punti fissi dovrebbe fissare anche il quarto numero, quindi $p_4(3) = 0$. Le 6 trasposizioni hanno 2 punti fissi. Gli 8 cicli di lunghezza 3 ne hanno 1. Le altre 9 permutazioni, i 3 prodotti di due trasposizioni e i 6 cicli di lunghezza 4, non ne hanno nessuno. Quindi i valori sono $9, 8, 6, 0, 1$, con somma 24, e $\sum_k k \, p_4(k) = 8 + 12 + 0 + 4 = 24 = 4!$.
2. $p_4(2) = \binom{4}{2} D_2 = 6 \cdot 1 = 6$, poiché l'unica dismutazione di due numeri li scambia.
3. Un ordine ciclico di $\{1, 2, 3\}$ in $2! = 2$ modi, e una qualsiasi permutazione di $\{4, 5, 6\}$ in $3! = 6$ modi, quindi $12$ permutazioni.
:::

::: answer chk:dbc-graphs
1. Per i centri: ciascuno degli 8 vertici ha $\binom{3}{2} = 3$ ciliegie, quindi 24. Per gli estremi: due vertici del cubo alla distanza 2 differiscono in due posizioni delle loro parole, e hanno 2 vicini comuni, le due parole che differiscono da ciascuna in una di quelle posizioni. Ogni vertice ha 3 vertici alla distanza 2, quindi ci sono $8 \cdot 3/2 = 12$ coppie di questo tipo, che danno $12 \cdot 2 = 24$. Le coppie adiacenti e le coppie alla distanza 3 non hanno vicini comuni.
2. Per i centri, $5 \binom{2}{2} = 5$. Per gli estremi, le 5 coppie alla distanza 2 lungo il ciclo hanno ciascuna un vicino comune. Le altre 5 coppie sono adiacenti e non hanno vicini comuni.
3. La stima è $\frac54 (1 + \sqrt{17}) \approx 6.4$, quindi al massimo 6 archi. Due triangoli con un vertice comune hanno 5 vertici e 6 archi. Ogni coppia di vertici ha al massimo un vicino comune, quindi non ci sono 4-cicli.
:::

::: answer chk:dbc-families
1. Il livello $k$ contiene $\binom{4}{k}$ insiemi, ciascuno su $k! \, (4 - k)!$ catene, quindi gli insiemi del livello stanno su $\binom{4}{k} k! \, (4 - k)! = 4! = 24$ catene in tutto. Un livello è un antichain, e ogni catena passa attraverso esattamente un suo insieme.
2. Fissando ogni ordine a partire da 1, i sei ordini ciclici sono $1234$, $1243$, $1324$, $1342$, $1423$, $1432$. La coppia $\{1, 2\}$ è un arco in $1234$, $1243$, $1342$ e $1432$, dove 1 e 2 sono vicini sulla circonferenza. Sono 4 ordini, e $2! \, 2! = 4$.
3. I tre insiemi $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ si intersecano a coppie, e nessun elemento appartiene a tutti e tre. Qui $n = 2k$, e la famiglia ha $\binom{3}{1} = 3$ insiemi, quanti una stella.
:::

## Esercizi

::: solution exr:dbc-table
(a) La tabella è la matrice di incidenza di un sistema con $n = 9$, $k = 3$ e $\lambda = 1$. Per la terza equazione della @prop:dbc-design, $r = \lambda (n - 1)/(k - 1) = 4$. Direttamente: fissa una colonna $p$; le altre 8 colonne hanno ciascuna una riga in comune con $p$, e ogni riga con un 1 nella colonna $p$ ne copre 2, quindi ci sono $8/2 = 4$ righe così.

(b) Numera il punto $(x, y)$ come $3x + y$. Le righe sono le rette $\{0, 1, 2\}$, $\{3, 4, 5\}$, $\{6, 7, 8\}$ ($x$ fisso), $\{0, 3, 6\}$, $\{1, 4, 7\}$, $\{2, 5, 8\}$ ($y$ fisso), $\{0, 4, 8\}$, $\{1, 5, 6\}$, $\{2, 3, 7\}$ (la direzione $(1, 1)$) e $\{0, 5, 7\}$, $\{1, 3, 8\}$, $\{2, 4, 6\}$ (la direzione $(1, 2)$). In ogni riga metti 1 nelle colonne dei suoi tre punti. Il test `TestGrid` di examples/D11/doublecount costruisce la stessa tabella e verifica che ogni coppia di colonne condivida esattamente una riga.
:::

::: solution exr:dbc-sum-sizes
(a) Per insiemi, $A$ dà $\lvert A \rvert$ coppie. Per elementi, $i$ appartiene ai $2^{n-1}$ sottoinsiemi che sono $\{i\}$ insieme a un sottoinsieme degli altri $n - 1$ elementi. Quindi la somma è $n \, 2^{n-1}$.

(b) Conta le coppie $(A, \{i, j\})$ con $i \ne j$ entrambi in $A$. Per insiemi, $A$ dà $\binom{\lvert A \rvert}{2}$. Per coppie, ciascuna delle $\binom{n}{2}$ coppie appartiene a $2^{n-2}$ sottoinsiemi. Per $n = 3$ le dimensioni degli otto sottoinsiemi sono $0, 1, 1, 1, 2, 2, 2, 3$, con somma $12 = 3 \cdot 4$, e i valori di $\binom{\lvert A \rvert}{2}$ danno $1 + 1 + 1 + 3 = 6 = 3 \cdot 2$.
:::

::: solution exr:dbc-k33
(a) Per i centri, i 6 vertici di grado 3 danno $6 \cdot 3 = 18$ ciliegie. Per gli estremi, due vertici sullo stesso lato hanno come vicini comuni i 3 vertici dell'altro lato, e ci sono $2 \binom{3}{2} = 6$ coppie di questo tipo, che danno 18. Due vertici su lati diversi non hanno vicini comuni.

(b) Gli estremi di una ciliegia non sono adiacenti, poiché il grafo di Petersen non ha triangoli. Quindi le 30 ciliegie hanno i loro estremi tra le 30 coppie non adiacenti. Nessuna coppia è la coppia di estremi di due ciliegie, perché si formerebbe un 4-ciclo. Quindi ciascuna delle 30 coppie è la coppia di estremi di esattamente una ciliegia e ha esattamente un vicino comune.
:::

::: solution exr:dbc-triangles
(a) Conta le coppie (triangolo, arco del triangolo). Contando per triangoli ci sono $3T$. Un arco $uv$ appartiene a un triangolo per ogni vicino comune $w$ di $u$ e $v$, il triangolo $uvw$.

(b) In $K_4$ ciascuno dei 6 archi ha 2 vicini comuni, quindi la somma è 12, e $K_4$ ha $T = 4$ triangoli. Nel grafo della @fig:dbc-cherries gli archi $01$, $12$, $23$ e $03$ hanno ciascuno un vicino comune, l'arco $02$ ne ha due (1 e 3), e gli altri quattro archi non ne hanno nessuno. La somma è 6, e il grafo ha i due triangoli $012$ e $023$.
:::

::: solution exr:dbc-judges-small
(a) Per la @prop:dbc-judges con $b = 3$ e $a = 4$, $k \ge 4 \cdot 2/6 = \frac43$, e $k$ è un intero, quindi $k \ge 2$.

(b) Dai ai quattro concorrenti le valutazioni (S, S, N), (S, N, S), (N, S, S) e (S, N, N), con S per «idoneo» e N per «non idoneo», da parte dei giudici $J_1, J_2, J_3$. La coppia $J_1 J_2$ concorda solo sul primo concorrente, la coppia $J_1 J_3$ solo sul secondo, e la coppia $J_2 J_3$ sul terzo e sul quarto. Quindi $k = 2$.
:::

::: solution exr:dbc-chains-between
(a) La catena aggiunge 1 per primo, poi 2 e 3 in qualche ordine, poi 4 e 5 in qualche ordine. Questo dà $1! \cdot 2! \cdot 2! = 4$ catene.

(b) Una catena massimale è un ordine degli $n$ elementi. Passa attraverso $A$ e $B$ esattamente quando gli elementi di $A$ vengono per primi, poi quelli di $B \setminus A$, poi il resto. I tre blocchi possono essere ordinati in $\lvert A \rvert!$, $(\lvert B \rvert - \lvert A \rvert)!$ e $(n - \lvert B \rvert)!$ modi.
:::

::: solution exr:dbc-cycles-four
L'identità ha 4 cicli. Le 6 trasposizioni hanno ciascuna 3 cicli. Gli 8 cicli di lunghezza 3 e i 3 prodotti di due trasposizioni hanno ciascuno 2 cicli. I 6 cicli di lunghezza 4 hanno ciascuno 1 ciclo. Il numero di permutazioni è $1 + 6 + 11 + 6 = 24$, e il numero di cicli è $4 + 18 + 22 + 6 = 50$. Inoltre $24 \bigl( 1 + \frac12 + \frac13 + \frac14 \bigr) = 24 + 12 + 8 + 6 = 50$.
:::

::: solution exr:dbc-second-moment
(a) Per permutazioni, una permutazione con $k$ punti fissi dà $k(k - 1)$ coppie ordinate $(i, j)$ di punti fissi distinti. Per coppie, le permutazioni che fissano sia $i$ sia $j$ sono le $(n - 2)!$ permutazioni degli altri numeri, e ci sono $n(n - 1)$ coppie ordinate. Quindi il conteggio è $n(n - 1)(n - 2)! = n!$.

(b) $\sum_k k^2 p_n(k) = \sum_k k(k - 1) p_n(k) + \sum_k k \, p_n(k) = n! + n! = 2 \cdot n!$, per (a) e la @prop:dbc-fixed-points. Dividi per $n!$: $\mathbb{E}[X^2] = 2$ e $\mathbb{E}[X] = 1$, quindi la varianza è $2 - 1 = 1$.
:::

::: solution exr:dbc-steiner
Qui $k = 3$ e $\lambda = 1$. La terza equazione della @prop:dbc-design dà $r = (n - 1)/2$, quindi $n$ è dispari. La seconda dà $m = \binom{n}{2}/3 = n(n - 1)/6$, quindi 3 divide $n(n - 1)$, e $n$ lascia resto 0 o 1 quando diviso per 3. Un $n$ dispari con resto 0 o 1 modulo 3 lascia resto 3 o 1 modulo 6. Il piano di Fano ha $n = 7$, e la griglia dell'@ex:dbc-grid ha $n = 9$.
:::

::: solution exr:dbc-inversions
Sia $\sigma'$ l'elenco dei valori di $\sigma$ nell'ordine opposto, $\sigma'(i) = \sigma(n + 1 - i)$. L'applicazione $\sigma \mapsto \sigma'$ è una biiezione, ed è la propria inversa. Una coppia di posizioni è un'inversione di esattamente una tra $\sigma$ e $\sigma'$, quindi $\operatorname{inv}(\sigma) + \operatorname{inv}(\sigma') = \binom{n}{2}$. Sommando su tutte le $\sigma$ si conta ogni permutazione due volte, quindi $2 \sum_\sigma \operatorname{inv}(\sigma) = n! \binom{n}{2}$, e la media è $\frac12 \binom{n}{2} = n(n - 1)/4$.

In termini di tabella: le righe sono le permutazioni, le colonne sono le $\binom{n}{2}$ coppie $i < j$, e una casella contiene 1 quando la coppia è un'inversione. Lo scambio dei valori $\sigma(i)$ e $\sigma(j)$ mostra che ogni colonna contiene $n!/2$ volte 1.
:::

::: solution exr:dbc-mantel-sharp
(a) Per l'@ex:dbc-mantel, $e \le n^2/4$. Per $n$ dispari, $n^2/4$ non è un intero, e il più grande intero al di sotto è $(n^2 - 1)/4$.

(b) Dividi i vertici in parti di dimensioni $\lfloor n/2 \rfloor$ e $\lceil n/2 \rceil$, e unisci ogni vertice di una parte a ogni vertice dell'altra. Il grafo è bipartito, quindi non ha triangoli, e ha $\lfloor n/2 \rfloor \lceil n/2 \rceil = \lfloor n^2/4 \rfloor$ archi.

(c) L'uguaglianza $e = n^2/4$ richiede $\sum_v \deg(v)^2 = (\sum_v \deg(v))^2/n$. Per il @lem:dbc-convex questo vale solo quando tutti i gradi sono uguali, quindi ogni grado è $2e/n = n/2$.
:::

::: solution exr:dbc-ekr-star
(a) Ogni insieme della stella contiene 1, quindi due insiemi della stella si intersecano. Gli insiemi sono $\{1\}$ insieme a un $(k - 1)$-sottoinsieme degli altri $n - 1$ elementi, quindi ce ne sono $\binom{n-1}{k-1}$.

(b) Due $k$-sottoinsiemi disgiunti richiederebbero $2k$ elementi distinti, più di $n$, quindi due qualsiasi $k$-sottoinsiemi si intersecano. Ce ne sono $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$, e $\binom{n-1}{k} \ge 1$ poiché $k \le n - 1$.

(c) Per $n = 2k$, due $k$-sottoinsiemi sono disgiunti esattamente quando ciascuno è il complementare dell'altro. Quindi una qualsiasi famiglia che contiene un insieme da ciascuna coppia (insieme, complementare) è intersecante, con $\frac12 \binom{2k}{k} = \binom{2k-1}{k-1}$ insiemi. Prendi la stella di 1, e sostituisci $\{1, \dots, k\}$ con il suo complementare $\{k + 1, \dots, 2k\}$. Per $k \ge 2$ nessun elemento appartiene a tutti gli insiemi, quindi la famiglia non è una stella.
:::

::: solution exr:dbc-intersecting-all
Accoppia ogni sottoinsieme con il suo complementare. Questo divide i $2^n$ sottoinsiemi in $2^{n-1}$ coppie. Un insieme e il suo complementare non si intersecano, quindi una famiglia intersecante contiene al massimo un insieme di ogni coppia. La famiglia di tutti i sottoinsiemi che contengono 1 è intersecante e ha $2^{n-1}$ insiemi.
:::

::: solution exr:dbc-tournament
In una terna, le tre partite danno ai tre giocatori $0 + 1 + 2$ o $1 + 1 + 1$ vittorie all'interno della terna, poiché le vittorie sono 3 in tutto e gli elenchi possibili sono $(2, 1, 0)$ e $(1, 1, 1)$. Quindi una terna che non è ciclica ha esattamente un giocatore che batte gli altri due. Conta le coppie ($v$, terna in cui $v$ batte gli altri due). Per giocatori, $v$ dà una terna per ogni coppia di giocatori che batte, quindi il conteggio è $\sum_v \binom{s_v}{2}$. Per terne, ogni terna non ciclica conta una volta, e una terna ciclica non conta. Quindi le terne non cicliche sono $\sum_v \binom{s_v}{2}$, e le altre, sulle $\binom{n}{3}$ in tutto, sono cicliche.
:::

::: solution exr:dbc-random-judges
La stima è $k \ge a(b - 1)/(2b) = 20 \cdot 4/10 = 8$. In una serie di 10 000 tabelle casuali, il valore minimo di $k$ è stato 10 e la media è stata circa $13.4$, quindi le tabelle casuali stanno ben sopra la stima. I tuoi numeri dipendono dalle scelte casuali, ma dovrebbero essere vicini.

Le dieci colonne con esattamente due «idoneo» su cinque giudici danno a ogni coppia di giudici 4 accordi: 1 colonna in cui entrambi promuovono, e $\binom{3}{2} = 3$ colonne in cui entrambi bocciano. Due copie di queste dieci colonne formano una tabella con $a = 20$ e $k = 8$, che raggiunge la stima. In questa tabella ogni colonna ha $\binom{2}{2} + \binom{3}{2} = 4 = m^2$ coppie concordanti, e ogni coppia di giudici ha lo stesso numero di accordi, quindi entrambe le disuguaglianze della dimostrazione sono uguaglianze.
:::

::: solution exr:dbc-imo1989
Per ogni punto $P$ di $S$ scegli una circonferenza con centro $P$ che passi per almeno $k$ punti di $S$. Conta le terne $(P, \{A, B\})$ dove $A \ne B$ sono punti di $S$ sulla circonferenza scelta per $P$.

Per centri: ogni $P$ dà almeno $\binom{k}{2}$ coppie, quindi ci sono almeno $n \binom{k}{2}$ terne.

Per coppie: se $A$ e $B$ stanno su una circonferenza di centro $P$, allora $PA = PB$ e $P$ appartiene alla mediatrice di $AB$. Quella retta contiene al massimo due punti di $S$, poiché i punti di $S$ sono a tre a tre non allineati. Quindi ciascuna delle $\binom{n}{2}$ coppie dà al massimo 2 terne.

Mettendo insieme, $n \binom{k}{2} \le 2 \binom{n}{2}$, cioè $k(k - 1) \le 2(n - 1)$. Quindi $k^2 - k - 2(n - 1) \le 0$, e
$$ k \le \frac12 + \sqrt{\frac14 + 2n - 2} < \frac12 + \sqrt{2n} . $$
:::

::: solution exr:dbc-sperner
(a) Per $0 \le k \le n$, $\binom{n}{k} \le \binom{n}{\lfloor n/2 \rfloor}$. Quindi ogni termine del @thm:dbc-lym è almeno $1/\binom{n}{\lfloor n/2 \rfloor}$, e $\lvert \mathcal{F} \rvert / \binom{n}{\lfloor n/2 \rfloor} \le 1$.

(b) Per $n$ pari, $\binom{n}{k} < \binom{n}{n/2}$ quando $k \ne n/2$. Se $\lvert \mathcal{F} \rvert = \binom{n}{n/2}$ e un insieme di $\mathcal{F}$ avesse dimensione diversa da $n/2$, il suo termine supererebbe $1/\binom{n}{n/2}$, e la somma supererebbe 1. Quindi tutti gli insiemi hanno dimensione $n/2$, e ce ne sono $\binom{n}{n/2}$, quindi $\mathcal{F}$ è l'intero livello.

(c) Il livello di dimensione 1, $\{1\}, \{2\}, \{3\}$, e il livello di dimensione 2, $\{1, 2\}, \{1, 3\}, \{2, 3\}$. Per $n$ dispari entrambi i livelli centrali raggiungono la stima.
:::

::: solution exr:dbc-balanced
I valori $\binom{x}{2}$ per interi soddisfano $\binom{x}{2} - \binom{x - 1}{2} = x - 1$. Se $x_i \ge x_j + 2$, la sostituzione cambia la somma di
$$ \Bigl( \binom{x_i - 1}{2} - \binom{x_i}{2} \Bigr) + \Bigl( \binom{x_j + 1}{2} - \binom{x_j}{2} \Bigr) = -(x_i - 1) + x_j = -(x_i - x_j - 1) < 0 . $$
La sostituzione mantiene il totale $s$ e abbassa $\sum x_i^2$ di $2(x_i - x_j - 1) > 0$, un intero positivo. Quindi le sostituzioni non possono continuare all'infinito, e si fermano a interi che differiscono al massimo di 1, con un valore minore o uguale di $\sum \binom{x_i}{2}$. Gli interi con somma $qn + r$ che differiscono al massimo di 1 sono $n - r$ copie di $q$ e $r$ copie di $q + 1$, e danno il secondo membro.

Nell'@ex:dbc-overlap, $s = 35 = 3 \cdot 10 + 5$, quindi $\sum \binom{x_p}{2} \ge 5 \binom{3}{2} + 5 \binom{4}{2} = 15 + 30 = 45$. Poiché $45 > 42$, si ritrova l'enunciato, con più margine.
:::

::: solution exr:dbc-bipartite-c4
Siano le parti $L$ e $R$, con $n$ vertici ciascuna, e sia $e$ il numero di archi. Conta le ciliegie con il centro in $R$. I loro estremi stanno in $L$, e ogni coppia di vertici di $L$ è la coppia di estremi di al massimo una di esse, quindi $\sum_{v \in R} \binom{\deg(v)}{2} \le \binom{n}{2}$. La somma dei gradi in $R$ è $e$, con media $d = e/n$. Per il @lem:dbc-convex, $n \binom{d}{2} \le \binom{n}{2}$, cioè $d^2 - d - (n - 1) \le 0$. Quindi $d \le \frac12 (1 + \sqrt{4n - 3})$, ed $e = nd \le \frac{n}{2} (1 + \sqrt{4n - 3})$.

Per il piano di Fano, $n = 7$ dà $\frac72 (1 + 5) = 21$. Il grafo di incidenza ha 21 archi, uno per ogni 1 della tabella. Due rette si intersecano in un punto, quindi due vertici dalla parte delle rette hanno un vicino comune, e il grafo non ha un 4-ciclo.
:::

::: solution exr:dbc-max-cyclic
La somma dei numeri $s_v$ è $\binom{n}{2} = nm$, poiché ogni partita dà una vittoria, quindi la loro media è $m$. Per il @lem:dbc-convex, $\sum_v \binom{s_v}{2} \ge n \binom{m}{2}$. Quindi le terne cicliche sono al massimo
$$ \binom{2m+1}{3} - (2m + 1) \frac{m (m - 1)}{2} = \frac{(2m + 1) m}{6} \bigl( 2(2m - 1) - 3(m - 1) \bigr) = \frac{(2m + 1) m (m + 1)}{6} = \frac{n (n^2 - 1)}{24} . $$
Per $n = 5$ questo è 5. Disponi i giocatori $0, \dots, 4$ lungo una circonferenza, e fai in modo che ogni giocatore batta i due successivi. Ogni $s_v = 2$, quindi il conteggio dà $10 - 5 \binom{2}{2} = 5$ terne cicliche.
:::

::: solution exr:dbc-unit-distances
Costruisci un grafo sugli $n$ punti, con un arco tra due punti alla distanza 1. Due punti distinti $u$ e $w$ hanno al massimo due vicini comuni, poiché un vicino comune sta sulla circonferenza di raggio 1 attorno a $u$ e su quella di raggio 1 attorno a $w$. Quindi il secondo membro dell'@eq:dbc-cherries è al massimo $2 \binom{n}{2}$. Con il grado medio $d = 2e/n$, il @lem:dbc-convex dà $n \binom{d}{2} \le 2 \binom{n}{2}$, cioè $d^2 - d - 2(n - 1) \le 0$. Quindi $d \le \frac12 (1 + \sqrt{8n - 7})$, ed $e = nd/2$ dà la stima.
:::

::: solution exr:dbc-kst
Sia $e$ il numero di archi e $d = 2e/n$ il grado medio. Conta le coppie $(v, T)$ dove $T$ è un insieme di $t$ vicini di $v$.

Per insiemi: i vertici $v$ con $T \subseteq N(v)$ sono i vicini comuni di $T$, e stanno fuori da $T$. Ce ne sono al massimo $t - 1$, altrimenti formerebbero un $K_{t,t}$ con $T$. Quindi il conteggio è al massimo $(t - 1) \binom{n}{t} \le (t - 1) \frac{n^t}{t!}$.

Per vertici: il conteggio è $\sum_v \binom{\deg(v)}{t}$. Sia $h(x) = \max(x - t + 1, 0)^t$. Per un intero $x \ge t - 1$, ciascuno dei $t$ fattori di $x (x - 1) \cdots (x - t + 1)$ è almeno $x - t + 1$, quindi $\binom{x}{t} \ge h(x)/t!$; per un intero $x < t - 1$ entrambi i membri sono 0. La funzione $h$ è convessa, perché è la funzione convessa crescente $y \mapsto y^t$, per $y \ge 0$, applicata alla funzione convessa $\max(x - t + 1, 0)$. Per la disuguaglianza di Jensen, $\sum_v h(\deg(v)) \ge n \, h(d)$. Quindi il conteggio è almeno $n \, h(d)/t!$.

Mettendo insieme, $n \, h(d) \le (t - 1) n^t$. Se $d < t - 1$, allora $e < \frac12 (t - 1) n$, e la stima vale. Altrimenti $(d - t + 1)^t \le (t - 1) n^{t-1}$, quindi
$$ d \le (t - 1)^{1/t} n^{1 - 1/t} + (t - 1) , $$
e $e = nd/2$ dà la stima. Per $t = 2$ si legge $e \le \frac12 n^{3/2} + \frac12 n$, un po' più debole della @prop:dbc-no-c4.
:::
