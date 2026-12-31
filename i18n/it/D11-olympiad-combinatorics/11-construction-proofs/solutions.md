---
title: Soluzioni
source: content/D11-olympiad-combinatorics/11-construction-proofs/solutions.md
source_hash: "9bcf1512"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cons-bound-and-example
1. Ogni blocco dell'@ex:cons-kings contiene al più un re. Ci sono 16 blocchi e 16 re, quindi nessun blocco è vuoto e ogni blocco contiene esattamente un re.
2. Per $n = 9$ si ottiene $\lfloor \sqrt{8} \rfloor = 2$, per $n = 10$ si ottiene 3 e per $n = 17$ si ottiene 4.
3. La riga 0 è $0 \cdot 2 + 0$, quindi la sua torre si trova nella colonna 0. Le righe 1, 2 e 3 hanno le loro torri nelle colonne 2, 1 e 3. Le righe 0 e 1 contengono torri nelle colonne 0 e 2, le righe 1 e 2 nelle colonne 2 e 1, e le righe 2 e 3 nelle colonne 1 e 3. Ognuna di queste coppie incontra ciascuna delle coppie di colonne $\{0, 1\}$, $\{1, 2\}$ e $\{2, 3\}$.
4. I blocchi di colonne sono le colonne da 2 a $k^2 + 1$, accanto alla colonna 1. Esistono solo quando $k^2 + 1 \le n$.
:::

::: answer chk:cons-induction
1. Il codice $G_4$ è $0000$, $0001$, $0011$, $0010$, $0110$, $0111$, $0101$, $0100$, $1100$, $1101$, $1111$, $1110$, $1010$, $1011$, $1001$, $1000$. La prima e l'ultima parola differiscono solo nella prima posizione.
2. La lista $G_3$ inizia con $000$, $001$, $011$, $010$, $110$, quindi $110$ si trova nella posizione 4.
3. I vertici sono le parole $0$ e $1$. I quattro archi sono $00$, un laccio in $0$, poi $01$ da $0$ a $1$, poi $10$ da $1$ a $0$, e $11$, un laccio in $1$.
4. Le finestre di $0011$, lette percorrendo la circonferenza, sono $00$, $01$, $11$, $10$. Le finestre di $0101$ sono $01$, $10$, $01$, $10$, e $00$ manca.
5. In una sosta in $w \ne v$ la passeggiata ha usato gli archi entranti in $w$ una volta in più di quelli uscenti. Il grado entrante è uguale al grado uscente, quindi da $w$ parte ancora un arco non usato, e la passeggiata non si ferma lì.
:::

::: answer chk:cons-greedy
1. $\frac{3}{7} = \frac{1}{3} + \frac{1}{11} + \frac{1}{231}$. Dopo $\frac{1}{3}$ il resto è $\frac{2}{21}$, e dopo $\frac{1}{11}$ il resto è $\frac{1}{231}$.
2. Per $n = 1$ la disuguaglianza $\frac{1}{n} \le \frac{p}{q}$ direbbe $p \ge q$. Ma $p < q$.
3. L'importo 6. Il metodo goloso paga $4 + 1 + 1$, mentre $3 + 3$ usa due monete. Per gli importi da 1 a 5 i pagamenti golosi $1$, $1 + 1$, $3$, $4$, $4 + 1$ sono i migliori.
4. Numera i vertici $v_1, \dots, v_6$ lungo il ciclo. Scegli $v_1$: questo elimina $v_6, v_1, v_2$ e lascia il cammino $v_3 v_4 v_5$. Scegliendo poi $v_4$ si ottiene un insieme di dimensione 2, e scegliendo $v_3$ e poi $v_5$ si ottiene un insieme di dimensione 3. La stima promette $6/3 = 2$.
:::

::: answer chk:cons-algorithms
1. Assegna a una moneta in $B_j$ il peso $2^{6-j}$. Una mossa di tipo 1 sottrae il peso $2^{6-j}$ e aggiunge $2 \cdot 2^{5-j}$, quindi il peso totale non cambia. Inizia valendo $32 + 16 + 8 + 4 + 2 + 1 = 63$, e ogni moneta in $B_6$ ha peso 1.
2. $(2, 0, 0) \to (1, 2, 0) \to (1, 1, 2) \to (1, 0, 4) \to (0, 4, 0)$. L'ultimo passo è la mossa di tipo 2 sulla prima scatola.
3. La somma 100, divisa per 3, dà resto 1. Quindi indica le scatole dei resti 0 e 1, e la terza scatola è quella del resto 2.
4. La carta $z$ è in $Z$, e il @lem:cons-change mette $z - 1$ in $Y$ e $z + 1$ in $X$.
:::

::: answer chk:cons-sharp
1. La riga $12 = 2^3 + 4$, quindi il suo cerchio rosso si trova nella posizione $2 \cdot 4 + 1 = 9$.
2. Il numero $k$ deve funzionare per ogni triangolo. Un triangolo in cui nessun cammino ha più di $\lfloor \log_2 n \rfloor + 1$ cerchi rossi mostra che un $k$ più grande non funziona. La disuguaglianza opposta è un enunciato su ogni triangolo, e un solo esempio non può dimostrarlo.
3. $S_1 = 1$. La riga 2 ha i numeri $2, 1$, quindi $S_2 = 3$. La riga 3 ha i numeri $2, 2, 2$, quindi $S_3 = 6$. La stima dà $1$, $1 \cdot 2 + 0 + 1 = 3$ e $1 \cdot 3 + 2 + 1 = 6$, quindi vale con uguaglianza.
4. Quando Amy mette il primo sasso rosso su un ciclo, Ben prende il sito opposto. Gli altri due siti del ciclo sono a distanza $\sqrt{5}$ dal sasso rosso, quindi Amy non potrà mai usarli.
:::

## Esercizi

::: solution exr:cons-kings-seven
La risposta è 16. Metti i re nelle caselle $(r, c)$ con $r$ e $c$ in $\{1, 3, 5, 7\}$. Due di queste caselle differiscono di almeno 2 in una riga o in una colonna, quindi nessun re attacca un altro. Per la stima, dividi la scacchiera in nove blocchi $2 \times 2$ sulle righe e colonne da 1 a 6, tre pezzi $1 \times 2$ nella colonna 7, tre pezzi $2 \times 1$ nella riga 7, e la casella singola $(7, 7)$. In tutto sono 16 pezzi. Due caselle qualsiasi di un pezzo sono adiacenti, quindi ogni pezzo contiene al più un re.
:::

::: solution exr:cons-rooks-small
(a) Numera le righe e le colonne da 1. Metti le torri delle righe da 1 a 6 nelle colonne 1, 3, 5, 2, 4, 6. Tre righe consecutive contengono le colonne $\{1, 3, 5\}$, $\{3, 5, 2\}$, $\{5, 2, 4\}$ oppure $\{2, 4, 6\}$. Ognuno di questi insiemi incontra ciascuno dei blocchi di colonne $\{1, 2, 3\}$, $\{2, 3, 4\}$, $\{3, 4, 5\}$ e $\{4, 5, 6\}$.

(b) Tre righe consecutive contengono tre torri, in tre colonne diverse. Un blocco di tre colonne lascia solo altre due colonne, quindi una delle tre torri si trova nel blocco.

Per $n = 6$ e $n = 5$, la @prop:cons-rooks dà $k = \lfloor \sqrt{5} \rfloor = 2$ e $k = \lfloor \sqrt{4} \rfloor = 2$. Quindi esiste una disposizione senza un quadrato $3 \times 3$ vuoto, come in entrambe le parti.
:::

::: solution exr:cons-gray-four
Il codice $G_4$ è nella risposta al @chk:cons-induction. Per $t = 0, 1, \dots, 14$ il bit che cambia si trova nelle posizioni

$$
0, 1, 0, 2, 0, 1, 0, 3, 0, 1, 0, 2, 0, 1, 0.
$$

I numeri $t + 1 = 1, 2, \dots, 15$ terminano in binario con esattamente altrettanti zeri: per esempio $8 = 1000_2$ termina con 3 zeri, e il passo da $0100$ a $1100$ cambia il bit nella posizione 3.
:::

::: solution exr:cons-de-bruijn-small
Le finestre di $0011$ sono $00$, $01$, $11$, $10$. Le finestre della seconda successione, lette in senso circolare, sono $0000$, $0001$, $0010$, $0100$, $1001$, $0011$, $0110$, $1101$, $1010$, $0101$, $1011$, $0111$, $1111$, $1110$, $1100$ e $1000$. Queste sono le 16 parole di lunghezza 4, ciascuna una volta.
:::

::: solution exr:cons-egyptian-run
$\frac{3}{7} = \frac{1}{3} + \frac{1}{11} + \frac{1}{231}$, come nel @chk:cons-greedy. Per $\frac{5}{6}$, il primo passo prende $\frac{1}{2}$ e lascia $\frac{1}{3}$, quindi $\frac{5}{6} = \frac{1}{2} + \frac{1}{3}$. Per $\frac{2}{9}$, il primo passo prende $\frac{1}{5}$, poiché $\frac{1}{5} \le \frac{2}{9} < \frac{1}{4}$, e lascia $\frac{10 - 9}{45} = \frac{1}{45}$. Quindi $\frac{2}{9} = \frac{1}{5} + \frac{1}{45}$. Le verifiche: $\frac{77 + 21 + 1}{231} = \frac{99}{231} = \frac{3}{7}$, $\frac{3 + 2}{6} = \frac{5}{6}$ e $\frac{9 + 1}{45} = \frac{2}{9}$.
:::

::: solution exr:cons-coins-seven
L'importo è 14. Il metodo goloso paga $10 + 1 + 1 + 1 + 1$ con cinque monete, mentre $7 + 7$ ne usa due. Per importi minori $a$ il metodo goloso è il migliore. Se $a < 7$, vanno bene solo le monete da 1. Se $7 \le a \le 9$, un pagamento usa al più una moneta da 7, e il metodo goloso ne usa una, quindi è il migliore. Se $10 \le a \le 13$, il metodo goloso usa $a - 9$ monete. Un pagamento senza la moneta da 10 usa al più una moneta da 7 e quindi almeno $1 + (a - 7) = a - 6$ monete, che è di più.
:::

::: solution exr:cons-gray-formula
Scrivi $g(t) = t \oplus \lfloor t/2 \rfloor$. Usiamo l'induzione su $d$. Per $d = 1$, $g(0) = 0$ e $g(1) = 1$, che è $G_1$. Supponi la tesi per $G_d$. Per $t < 2^d$, la posizione $t$ di $G_{d+1}$ contiene uno 0 seguito dalla posizione $t$ di $G_d$, e $g(t)$ ha il bit $0$ nella posizione $d$. Quindi la tesi vale lì.

Ora sia $t = 2^d + s$ con $0 \le s < 2^d$. Per la riflessione, la posizione $t$ di $G_{d+1}$ contiene un 1 seguito dalla posizione $2^d - 1 - s$ di $G_d$. Scrivi $\bar s = 2^d - 1 - s$, quindi $\bar s = s \oplus (2^d - 1)$ è $s$ con i suoi $d$ bit invertiti. Il numero $g(t)$ ha il bit 1 nella posizione $d$. I suoi $d$ bit inferiori sono $s \oplus (2^{d-1} + \lfloor s/2 \rfloor)$, perché il bit più significativo di $t$ si sposta nella posizione $d - 1$ di $\lfloor t/2 \rfloor$. Per induzione, la parola che cerchiamo è

$$
g(\bar s) = \bar s \oplus \lfloor \bar s / 2 \rfloor = s \oplus (2^d - 1) \oplus \lfloor s/2 \rfloor \oplus (2^{d-1} - 1) = s \oplus \lfloor s/2 \rfloor \oplus 2^{d-1}.
$$

Questo è uguale ai $d$ bit inferiori di $g(t)$.
:::

::: solution exr:cons-de-bruijn-letters
Per $k = 1$ la successione $0, 1, \dots, q - 1$ funziona. Per $k \ge 2$, costruisci un grafo come $D_k$: i vertici sono le $q^{k-1}$ parole di lunghezza $k - 1$, e ogni parola $x_1 \dots x_k$ è un arco da $x_1 \dots x_{k-1}$ a $x_2 \dots x_k$. Ogni vertice $w$ ha i $q$ archi uscenti $wa$ e i $q$ archi entranti $aw$. Il grafo è connesso, poiché una passeggiata può aggiungere le lettere di qualsiasi parola d'arrivo una alla volta. Per il @lem:cons-directed-euler ha un circuito euleriano, con $q^k$ archi. Le ultime lettere dei suoi archi formano la successione, come nella dimostrazione del @thm:cons-de-bruijn. Per $q = 3$ e $k = 2$, la successione $001021122$ ha le finestre $00$, $01$, $10$, $02$, $21$, $11$, $12$, $22$, $20$.
:::

::: solution exr:cons-de-bruijn-three
Sia la successione $x_1 \dots x_8$ con $x_1 x_2 x_3 = 000$. Se $x_4 = 0$, la finestra $000$ compare due volte, e se $x_8 = 0$, la finestra $x_8 x_1 x_2$ è di nuovo $000$. Quindi la successione è $0001abc1$, con le finestre $000$, $001$, $01a$, $1ab$, $abc$, $bc1$, $c10$, $100$. La parola $111$ deve essere una finestra. Può essere $1ab$ con $a = b = 1$, oppure $abc$, oppure $bc1$ con $b = c = 1$.

Se $a = b = 1$, allora $c = 1$ farebbe comparire $111$ due volte, e $c = 0$ dà $00011101$, che funziona. Se $abc = 111$, allora anche $1ab = 111$. Se $b = c = 1$ e $a = 0$, si ottiene $00010111$, che funziona. Quindi ce ne sono esattamente due.
:::

::: solution exr:cons-egyptian-split
(a) $\frac{1}{n + 1} + \frac{1}{n(n + 1)} = \frac{n + 1}{n(n + 1)} = \frac{1}{n}$.

(b) Per $k = 3$, $1 = \frac{1}{2} + \frac{1}{3} + \frac{1}{6}$. Dati $k$ denominatori distinti con somma 1, sia $d$ il più grande, e sostituisci $\frac{1}{d}$ con $\frac{1}{d + 1} + \frac{1}{d(d + 1)}$. Poiché $d \ge 2$, i nuovi denominatori sono maggiori di $d$ e distinti tra loro. Quindi si ottengono $k + 1$ denominatori distinti, e l'induzione su $k$ completa la dimostrazione.

(c) Sia $1 = \frac{1}{a} + \frac{1}{b}$ con $a < b$. Allora $\frac{1}{a} > \frac{1}{2}$, quindi $a = 1$, e allora $\frac{1}{b} = 0$, e questo è impossibile.
:::

::: solution exr:cons-boxes-finite
Scrivi lo stato come l'elenco $(b_1, \dots, b_6)$ di numeri naturali. Una mossa di tipo 1 su $B_j$ diminuisce $b_j$ di 1 e cambia solo $b_{j+1}$, che viene dopo. Una mossa di tipo 2 su $B_k$ diminuisce $b_k$ di 1 e cambia solo $b_{k+1}$ e $b_{k+2}$. In entrambi i casi la prima posizione in cui gli elenchi differiscono è quella della scatola scelta, e lì il nuovo elenco è più piccolo. Quindi ogni mossa diminuisce lo stato nell'ordine della @def:mono-lex. Per il @thm:mono-lex-wellfounded non esiste una catena discendente infinita, quindi ogni successione di mosse è finita.
:::

::: solution exr:cons-knights
La risposta è 32. Una mossa del cavallo va da una casella chiara a una casella scura, quindi i 32 cavalli sulle caselle chiare non si attaccano tra loro. Per la stima, dividi la scacchiera in otto pezzi di 2 righe e 4 colonne. In un pezzo con le caselle $(r, c)$, $r \in \{1, 2\}$, $c \in \{1, 2, 3, 4\}$, le coppie

$$
(1, 1)\text{ e }(2, 3), \quad (1, 2)\text{ e }(2, 4), \quad (1, 3)\text{ e }(2, 1), \quad (1, 4)\text{ e }(2, 2)
$$

distano una mossa di cavallo. Ogni coppia contiene al più un cavallo, quindi ogni pezzo contiene al più 4 cavalli, e la scacchiera al più 32.
:::

::: solution exr:cons-stones-small
La risposta è $4m^2$. La dimostrazione della @prop:cons-stones funziona con i numeri modificati. Ci sono $8m^2$ siti con $x + y$ pari. Prima del suo $i$-esimo turno i giocatori hanno messo $2(i - 1)$ sassi, meno di $8m^2$ per $i \le 4m^2$, quindi Amy mette almeno $4m^2$ sassi. La scacchiera si divide in $m^2$ blocchi di 4 per 4 siti, e quindi in $4m^2$ cicli. Con la strategia di Ben, ogni ciclo riceve al più un sasso rosso.
:::

::: solution exr:cons-japanese-four
(a) I cerchi rossi si trovano nelle posizioni 1, 1, 3, 1 delle righe da 1 a 4. Un cammino è determinato dalle sue posizioni, che iniziano in 1 e aumentano di 0 o 1. I cammini $1111$, $1112$, $1122$, $1123$, $1222$, $1223$, $1233$, $1234$ hanno 3, 2, 2, 2, 1, 1, 2, 2 cerchi rossi. Quindi il cammino migliore ne ha 3.

(b) $S_1 = M_1 = 1$. Quindi $S_2 \ge 1 + 1 + 1 = 3$, e $M_2 \ge 3/2$, quindi $M_2 \ge 2$. Quindi $S_3 \ge 3 + 2 + 1 = 6$ e $M_3 \ge 2$. Quindi $S_4 \ge 6 + 2 + 1 = 9$ e $M_4 \ge 9/4$, quindi $M_4 \ge 3$. Quindi ogni triangolo con 4 righe ha un cammino con 3 cerchi rossi, e la risposta per $n = 4$ è $3 = \lfloor \log_2 4 \rfloor + 1$.
:::

::: solution exr:cons-coins-best
Prendi un pagamento dell'importo $a$ con il minor numero di monete. Ha al più una moneta da 1, poiché $1 + 1$ può diventare $2$. Ha al più due monete da 2, poiché $2 + 2 + 2$ può diventare $5 + 1$. Non ha $2 + 2 + 1$, che può diventare $5$. Ha al più una moneta da 5, poiché $5 + 5$ può diventare $10$. Ogni cambio usa meno monete. Quindi le monete inferiori a 10 hanno valore al più $5 + 2 + 2 = 9$.

Quindi il pagamento usa $\lfloor a/10 \rfloor$ monete da 10, come fa il metodo goloso. Sia $r < 10$ il resto. Le monete da 1 e 2 danno al più $2 + 2 = 4$, quindi il pagamento usa una moneta da 5 esattamente quando $r \ge 5$, come fa il metodo goloso. Il resto $r' \le 4$ è pagato con al più due monete da 2 e al più una da 1, non $2 + 2 + 1$. Quindi $r' = 4$ è $2 + 2$, $r' = 3$ è $2 + 1$, $r' = 2$ è $2$, e $r' = 1$ è $1$. Questo è di nuovo il pagamento goloso. Quindi il metodo goloso è il migliore.
:::

::: solution exr:cons-egyptian-code
Ci sono 773 di queste frazioni. Le loro espansioni golose hanno da 1 a 6 termini, e 7 frazioni ne hanno bisogno di 6: $\frac{27}{29}$, $\frac{30}{31}$, $\frac{33}{41}$, $\frac{34}{41}$, $\frac{36}{41}$, $\frac{35}{47}$ e $\frac{39}{47}$. L'ultimo denominatore più grande viene da

$$
\frac{35}{47} = \frac{1}{2} + \frac{1}{5} + \frac{1}{23} + \frac{1}{832} + \frac{1}{1498987} + \frac{1}{6740884579520}.
$$

L'ultimo denominatore ha 13 cifre, quindi per frazioni con più termini un programma ha bisogno di interi con più di 64 bit, come quelli usati da `Egyptian`.
:::

::: hint exr:cons-fleas
La risposta è $k \ge \frac{1}{N - 1}$. Se $k \ge \frac{1}{N - 1}$, fai sempre saltare il punto più a sinistra oltre quello più a destra. Ogni nuova distanza tra vicini è $k$ volte la somma delle $N - 1$ distanze precedenti, quindi è almeno la loro media. Dopo $N - 1$ mosse tutte le distanze sono positive, e da lì in poi nessuna distanza scende sotto la più piccola di allora. Se $k < \frac{1}{N - 1}$, sia $M$ la posizione massima, $S$ la somma delle posizioni, $D = NM - S$ e $c = \frac{1}{k} - (N - 1) > 0$. Dimostra che un salto che aumenta $M$ di $\delta$ diminuisce $D$ di almeno $c\delta$, e un salto che lascia $M$ invariata diminuisce $D$. Quindi $M + D/c$ non cresce mai, e $M$ resta sotto il primo valore di $M + D/c$.
:::

::: hint exr:cons-caro-wei
Modifica la regola golosa dell'@ex:cons-independent: scegli un vertice $v$ di grado minimo, ed eliminalo insieme ai suoi vicini. Ogni vertice eliminato $u$ ha $d(u) \ge d(v)$, quindi i vertici eliminati aggiungono al più $(d(v) + 1) \cdot \frac{1}{d(v) + 1} = 1$ alla somma. Eliminare vertici non aumenta i gradi degli altri, quindi la somma per il grafo rimanente è almeno la somma precedente meno 1. Usa l'induzione forte sul numero di vertici. Per il confronto, usa $d(v) \le \Delta$, e considera una stella con $n$ vertici.
:::

::: hint exr:cons-line-graph
Leggi le finestre $w_1, w_2, \dots, w_{2^k}$ di una successione in ordine, partendo da $w_1 = 0 \dots 0$. Due finestre consecutive si sovrappongono in $k - 1$ lettere, quindi la parola di lunghezza $k + 1$ che esse coprono è un arco di $D_{k+1}$ da $w_i$ a $w_{i+1}$, e anche da $w_{2^k}$ a $w_1$. Per il viceversa, inizia un ciclo hamiltoniano dal vertice $0 \dots 0$ e scrivi la prima lettera di ogni vertice. Per l'@exr:cons-de-bruijn-three, $D_4$ ha 2 cicli hamiltoniani.
:::

::: hint exr:cons-prefer-one
Per la regola, nessuna parola compare due volte. Mostra prima che la successione si ferma solo quando le sue ultime $k - 1$ lettere sono zeri. Se le ultime $k - 1$ lettere formano una parola $u$ che non è tutta di zeri, allora $u$ non compare all'inizio, quindi ogni occorrenza di $u$ è preceduta da una lettera. Conta le occorrenze di $u$ e le parole $0u$, $1u$, $u0$, $u1$. Poi, la regola aggiunge $u0$ solo quando $u1$ è già comparsa. Quindi se una parola $xu$ manca e $u$ non è tutta di zeri, allora anche $u0$ manca: riconta. Ripeti questo passo finché la parola mancante non è $10 \dots 0$. Alla fine della successione, la parola $0 \dots 0$ di lunghezza $k - 1$ compare tre volte, una all'inizio, quindi $10 \dots 0$ è comparsa.
:::
