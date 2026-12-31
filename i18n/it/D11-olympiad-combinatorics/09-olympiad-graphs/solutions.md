---
title: Soluzioni
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/solutions.md
source_hash: "4bd42c3e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ogr-models
1. Sette persone: no, poiché $7 \cdot 3 = 21$ è dispari e l'@eq:ogr-handshake richiede una somma pari. Otto persone: sì. Falle sedere attorno a un tavolo rotondo: ciascuna conosca le due persone vicine e quella di fronte.
2. Il grafo è $K_6$, quindi il club ha $\binom{6}{2} = 15$ membri e ogni commissione ne ha $5$.
3. Le caselle $(1, 2)$ e $(2, 1)$. Ogni mossa del cavallo dal centro esce dalla scacchiera, quindi il centro non ha archi e nessun cavallo può entrarvi.
4. In $C_6$ con i vertici $1, \dots, 6$ in ordine, i vertici 1 e 4 sono a distanza 3. Il grado minimo è 2, che è minore di $(6 - 1)/2 = 2.5$, quindi la @prop:ogr-close non si applica.
:::

::: answer chk:ogr-tournaments
1. Il giocatore con punteggio 4 batte gli altri quattro. Il giocatore con punteggio 3 perde contro il primo, quindi batte gli altri tre. Allo stesso modo ogni giocatore batte esattamente i giocatori con punteggio minore. Allora ogni giocatore batte tutti i giocatori successivi nell'elenco, e non ci sono cicli, poiché un ciclo richiederebbe un giocatore che batte un precedente.
2. $v$ non batte $a$ e $c$ non batte $v$, quindi il passo 4 inizia con $lo$ in $a$ e $hi$ in $c$. Il giocatore centrale $b$ batte $v$, quindi $lo$ si sposta su $b$. Ora $hi - lo = 1$ e $v$ va davanti a $c$: il cammino è $a \to b \to v \to c$.
3. Tutti e tre. Il giocatore $u$ batte $v$ e raggiunge $w$ con $u \to v \to w$; gli altri due sono analoghi con i nomi scambiati.
4. Un tale giocatore non ha frecce uscenti, quindi non raggiunge nessuno, nemmeno in due passi.
:::

::: answer chk:ogr-many-edges
1. Il grafo bipartito completo $K_{2,3}$ ha 6 archi e nessun triangolo. Per la @prop:ogr-triangle un grafo su 5 vertici senza triangoli ha al massimo $25/4 = 6.25$ archi, quindi non 7.
2. Al massimo $n - 1 = 5$ archi.
3. Con $n = 4$ e $m = 6$ la stima è $6 \cdot (24 - 16)/12 = 4$ e $K_4$ ha $\binom{4}{3} = 4$ triangoli. La stima è raggiunta.
4. $20 \cdot (80 - 64)/24 = 40/3$, quindi almeno 14 triangoli.
:::

::: answer chk:ogr-parity
1. Chiama il cammino $a - b - c - d$. Da $a$ la passeggiata dà $ab = 1$, $bc = 2$, $cd = 3$; il vertice $b$ ha $1, 2$ e il vertice $c$ ha $2, 3$. Da $b$, diciamo verso $c$, la prima passeggiata dà $bc = 1$ e $cd = 2$ e si ferma in $d$. La seconda passeggiata parte da $b$ e dà $ba = 3$. Allora $b$ ha le etichette $1, 3$ e $c$ ha $1, 2$. Entrambe le etichettature soddisfano la condizione.
2. In $K_3$ ogni grado è 2, quindi $A = \{1, 2, 3\}$ e $B = \varnothing$. Per il cammino $a - b - c$, prendi $A = \{a, c\}$ e $B = \{b\}$; nessuno dei due insiemi ha un arco interno, quindi tutti i gradi interni sono 0.
3. $a = 1$ è dispari e $b = 2$ è pari, quindi $v$ finisce in $B$.
4. Se $\deg(v)$ è pari, allora $a$ e $b$ hanno la stessa parità e possono essere entrambi dispari. Allora $v$ ha un numero dispari di vicini in ciascun insieme.
:::

::: answer chk:ogr-matchings
1. Sì: con $d = 2$, ogni vertice di $X$ ha grado almeno 2 e ogni vertice di $Y$ al massimo 2, quindi un accoppiamento copre $X$. Nessun accoppiamento copre $Y$, perché $Y$ ha 6 vertici e $X$ solo 3.
2. Una mano ha grado $4! = 24$ e un elenco di tre carte ha grado $N - 3$. Il mazzo più grande è $24 + 3 = 27$.
3. In senso orario da 3, il valore 9 dista 6 passi, quindi l'assistente nasconde il 9♥ e mostra per primo il 3♥. Le altre tre carte devono indicare il numero 6, nell'ordine alto-medio-basso.
4. Quattro fasce: $t_1$ ne richiede quattro, e la @prop:ogr-timetable dà un orario con $\Delta(G) = 4$ fasce.
:::

::: answer chk:ogr-ramsey
1. La colorazione di $K_{16}$ di Greenwood e Gleason usa tre colori e non ha triangolo monocromatico. Quindi 16 persone possono scriversi di tre argomenti senza che tre persone abbiano lo stesso argomento.
2. $35 - \frac{7}{2} \cdot 9 = 3.5$, quindi almeno 4.
3. Allora al massimo 2 segmenti sono non colorati. Togliendo un estremo di ciascuno restano almeno 7 punti, tutti uniti da segmenti colorati, e il @thm:r33 si applica.
4. I gruppi di 1, 3 e 5 stanno in tre vertici consecutivi. I segmenti da 1 a 3 e da 3 a 5 hanno il colore dei lati del pentagono, e il segmento da 1 a 5 ha il colore di una diagonale. Quindi il triangolo ha due lati di un colore e uno dell'altro.
:::

## Esercizi

::: solution exr:ogr-regular-count
(a) La somma dei gradi è $3n$ e deve essere pari, quindi $n$ è pari; inoltre $n \ge 4$, poiché un vertice richiede tre vicini. Per ogni $n \ge 4$ pari, prendi il ciclo $C_n$ e unisci ogni vertice al vertice opposto sul ciclo. Ogni vertice ha allora grado 3. (b) Cinque ciascuna: no, poiché $7 \cdot 5 = 35$ è dispari. Quattro ciascuna: sì. Le sette persone siedono attorno a un tavolo rotondo e ciascuna stringe la mano a tutte tranne che alle due persone vicine.
:::

::: solution exr:ogr-insert-run
Il giocatore 0 inizia il cammino. Il giocatore 1 perde contro 0, quindi va in fondo: $0, 1$. Il giocatore 4 batte 0, quindi va in testa: $4, 0, 1$. Il giocatore 2 batte 4, quindi $2, 4, 0, 1$. Il giocatore 5 perde contro il primo giocatore 2 e batte l'ultimo giocatore 1. Quindi la ricerca inizia con $lo = 0$ e $hi = 3$. Si guarda la partita tra 4 e 5: 4 vince, quindi $lo = 1$. Poi si guarda la partita tra 0 e 5: 5 vince, quindi $hi = 2$. Il giocatore 5 va davanti a 0: $2, 4, 5, 0, 1$. Il giocatore 3 perde contro l'ultimo giocatore 1, quindi il cammino è $2 \to 4 \to 5 \to 0 \to 1 \to 3$.
:::

::: solution exr:ogr-transitive
(a) Prendi un cammino attraverso tutti i giocatori (@thm:ogr-redei), $v_1 \to v_2 \to \dots \to v_n$. Dimostriamo per induzione su $j \ge 2$ che $v_1 \to v_j$. Vale per $j = 2$. Se $v_1 \to v_j$ e $v_j \to v_{j+1}$, allora $v_{j+1} \to v_1$ darebbe il ciclo $v_1 \to v_j \to v_{j+1} \to v_1$, quindi $v_1 \to v_{j+1}$. (b) Lo stesso ragionamento da $v_i$ mostra che $v_i$ batte tutti i giocatori successivi. Allora il punteggio di $v_i$ è $n - i$ e i punteggi sono $0, 1, \dots, n - 1$. (c) È il ragionamento del @chk:ogr-tournaments: il giocatore con punteggio $n - 1$ batte tutti, il giocatore con punteggio $n - 2$ batte tutti tranne il primo, e così via. Ogni giocatore batte esattamente i giocatori successivi e non c'è ciclo di tre giocatori.
:::

::: solution exr:ogr-label-small
Per $K_4$ su $1, 2, 3, 4$, una passeggiata da 1 è $1 \to 2 \to 3 \to 1 \to 4 \to 2$ con le etichette da 1 a 5. Si ferma in 2. L'ultimo arco $3 4$ riceve l'etichetta 6, con una passeggiata da 3. Il vertice 1 ha le etichette $1, 3, 4$; il vertice 2 ha $1, 2, 5$; il vertice 3 ha $2, 3, 6$; il vertice 4 ha $4, 5, 6$. Ogni insieme contiene due numeri consecutivi. Per $C_5$, una passeggiata percorre tutto il ciclo con le etichette da 1 a 5; ogni vertice ha due etichette consecutive e il punto di partenza ha $1$ e $5$.
:::

::: solution exr:ogr-goodman-values
Per $n = 10$: $120 - 5 \cdot 20 = 20$. Per $n = 11$: $165 - \frac{11}{2} \cdot 25 = 27.5$, quindi 28. Per $n = 12$: $220 - 6 \cdot 30 = 40$. Sono $40/220 = 2/11$ di tutti i triangoli, un po' meno di un quarto.
:::

::: solution exr:ogr-cards-three
(a) Una mano ha 3 scelte per la carta nascosta e 2 ordini per le altre due, quindi grado $3! = 6$. Un elenco di due carte sta in ogni mano che gli aggiunge una delle altre $N - 2$ carte, quindi grado $N - 2$. (b) Per $N = 8$ ogni grado è 6 e il @lem:ogr-degree-hall dà un accoppiamento che copre le mani. Ci sono $\binom{8}{3} = 56$ mani e $8 \cdot 7 = 56$ elenchi, quindi l'accoppiamento è perfetto e ogni elenco è usato una volta. (c) Per $N = 9$ ci sono $\binom{9}{3} = 84$ mani e solo $9 \cdot 8 = 72$ elenchi.
:::

::: solution exr:ogr-complement-connected
Supponi che $G$ non sia connesso e siano $u$ e $v$ due vertici. Se appartengono a componenti diverse di $G$, non sono uniti in $G$, quindi sono uniti nel grafo complementare. Se appartengono alla stessa componente, prendi un vertice $w$ in un'altra componente. Allora $u$ e $v$ non sono entrambi uniti a $w$ in $G$, quindi $u - w - v$ è un cammino nel grafo complementare. Quindi il grafo complementare è connesso.
:::

::: solution exr:ogr-three-cycle
Prendi un ciclo con il minor numero $k$ di giocatori, $v_1 \to v_2 \to \dots \to v_k \to v_1$. Supponi $k \ge 4$. Se $v_3 \to v_1$, allora $v_1 \to v_2 \to v_3 \to v_1$ è un ciclo di tre giocatori. Altrimenti $v_1 \to v_3$ e $v_1 \to v_3 \to \dots \to v_k \to v_1$ è un ciclo di $k - 1$ giocatori. Entrambi contraddicono la scelta di $k$, quindi $k = 3$. Un torneo senza ciclo di tre giocatori non ha allora alcun ciclo e la definizione di transitivo è soddisfatta.
:::

::: solution exr:ogr-king-source
(a) $W$ non è vuoto, poiché $x$ non batte tutti i giocatori. Sia $y$ un re del torneo su $W$, che esiste per la @prop:ogr-king. Allora $y$ raggiunge ogni giocatore di $W$ in al massimo due passi. Batte $x$. E per ogni giocatore $z$ che $x$ batte, $y \to x \to z$. Quindi $y$ è un re dell'intero torneo e $y \ne x$. (b) Parti dal re $x$ di punteggio più alto e sia $y$ il re della parte (a). Applica la parte (a) a $y$: i giocatori che battono $y$ contengono un re $z$ dell'intero torneo. Allora $z$ batte $y$, quindi $z \ne y$. Inoltre $y$ batte $x$, quindi $x$ non batte $y$ e $z \ne x$. Quindi $x$, $y$ e $z$ sono tre re distinti.
:::

::: solution exr:ogr-rademacher
(a) Con $m = n^2/4 + 1$ si ha $4m - n^2 = 4$ e la stima è $t \ge 4m/(3n) = (n^2 + 4)/(3n) > n/3$. (b) Per $n = 4$ la stima è $20/12 = 5/3$, quindi almeno 2 triangoli. Il grafo $K_4$ privato di un arco ha 5 archi ed esattamente 2 triangoli.
:::

::: solution exr:ogr-landau-necessary
I $k$ giocatori con i punteggi più piccoli giocano $\binom{k}{2}$ partite tra loro e ogni partita assegna una vittoria a uno di loro. Quindi la somma dei loro punteggi è almeno $\binom{k}{2}$. Per $k = n$ la somma conta ogni partita una volta, quindi è uguale a $\binom{n}{2}$.
:::

::: solution exr:ogr-gallai-odd
Sia $G^+$ il grafo $G$ con il nuovo vertice $w$. Per il @thm:ogr-gallai-even i suoi vertici si dividono in $A^+$ e $B$, con tutti i gradi pari all'interno di ogni insieme. Nomina gli insiemi in modo che $w \in A^+$ e poni $A = A^+ \setminus \{w\}$. L'insieme $B$ non contiene $w$, quindi i gradi interni a $B$ sono gli stessi in $G$ e in $G^+$, e sono pari. Un vertice $u \in A$ è unito a $w$, quindi il suo grado interno ad $A$ in $G$ è il suo grado interno ad $A^+$ in $G^+$ meno 1. Questo è dispari.
:::

::: solution exr:ogr-even-half
(a) Per il @thm:ogr-gallai-even i vertici si dividono in $A$ e $B$ con tutti i gradi pari all'interno di ciascun insieme. Uno dei due insiemi ha almeno $n/2$ vertici. (b) Nel cammino $1 - 2 - 3 - 4 - 5$, l'insieme $\{1, 3, 5\}$ non ha archi interni, quindi tutti i suoi gradi sono 0. Nel triangolo, due vertici inducono un arco con gradi 1. Quindi i sottografi indotti con tutti i gradi pari sono quello vuoto, i tre vertici singoli e il triangolo intero.
:::

::: solution exr:ogr-timetable-run
I gradi sono 3, 3, 3 per gli insegnanti e 2, 2, 2, 3 per le classi, quindi il grado massimo è 3. Un orario con tre fasce è il seguente. Fascia 1: $t_1$ con $c_1$, $t_2$ con $c_2$, $t_3$ con $c_4$. Fascia 2: $t_1$ con $c_2$, $t_2$ con $c_4$, $t_3$ con $c_3$. Fascia 3: $t_1$ con $c_3$, $t_2$ con $c_1$, $t_3$ con $c_4$. In ogni fascia le tre classi sono diverse.
:::

::: solution exr:ogr-cheney-run
(a) Le carte di picche sono 2 e K. In senso orario da K, il valore 2 dista 2 passi (A, 2). Quindi l'assistente nasconde il 2♠ e mostra per primo il K♠. Le altre carte sono 5♥ (basso), 9♦ (medio) e 10♣ (alto), e il numero 2 è basso-alto-medio. L'assistente mostra K♠, 5♥, 10♣, 9♦. (b) La prima carta è 6♦. Le altre carte sono 3♥ (basso), 8♣ (medio) e Q♠ (alto), mostrate medio-basso-alto, che è 3. La carta nascosta è 3 passi dopo il 6 nei quadri, cioè il nove di quadri.
:::

::: solution exr:ogr-piles
(a) Prendi i 13 mucchietti come una parte e i 13 valori come l'altra, con un arco per ogni carta, tra il suo mucchietto e il suo valore. Ogni mucchietto ha 4 carte e ogni valore ha 4 carte, quindi il multigrafo è 4-regolare. Il @lem:ogr-degree-hall dà un accoppiamento perfetto, che sceglie una carta da ogni mucchietto con tutti i valori distinti. (b) Per la @prop:ogr-timetable gli archi si dividono in 4 accoppiamenti. Ciascuno ha 13 archi, poiché il multigrafo ha 52 archi e un accoppiamento ne ha al massimo 13. Quindi ogni accoppiamento è perfetto e ciascuno è una scelta come nella parte (a).
:::

::: solution exr:ogr-random
Un conteggio per forza bruta prova le $5! = 120$ disposizioni dei giocatori per ogni torneo. I conteggi che si ottengono sono $1, 3, 5, 9, 11, 13$ e $15$, tutti dispari, e il più grande è 15. Esattamente 120 tornei hanno un cammino: sono i tornei transitivi, uno per ogni ordine dei cinque giocatori.
:::

::: hint exr:ogr-camion
Trova prima un ciclo. Se $u \to v$, allora $v$ raggiunge $u$ lungo un cammino e con la partita $u \to v$ questo cammino chiude un ciclo. Prendi un ciclo $C$ di lunghezza massima e supponi che un giocatore non vi appartenga. Se qualche giocatore $v$ fuori da $C$ batte un giocatore di $C$ e perde con un altro, percorrendo $C$ si trovano due giocatori consecutivi $c_i \to c_{i+1}$ con $c_i \to v \to c_{i+1}$ e $v$ si inserisce in mezzo. Altrimenti ogni giocatore fuori da $C$ batte tutti quelli di $C$ oppure perde con tutti quelli di $C$. Entrambi i tipi esistono, perché i giocatori di $C$ raggiungono i giocatori fuori da $C$ e i giocatori fuori da $C$ raggiungono $C$. Un cammino da un giocatore che perde con tutti quelli di $C$ fino a $C$ dà una partita $\ell \to b$, dove $\ell$ perde con tutti quelli di $C$ e $b$ batte tutti quelli di $C$. Allora $c_1 \to \ell \to b \to c_3 \to \dots$ sostituisce $c_2$ con due giocatori, dando un ciclo più lungo.
:::

::: solution exr:ogr-k4-free
Usiamo l'induzione su $n$ a passi di tre. Per $n \le 3$, un grafo ha al massimo $\binom{n}{2} \le n^2/3$ archi. Sia $n \ge 4$. Se il grafo non ha triangoli, la @prop:ogr-triangle dà al massimo $n^2/4$ archi. Altrimenti prendi un triangolo $T$. Nessun altro vertice è unito a tutti e tre i vertici di $T$, perché si formerebbe un $K_4$. Quindi al massimo $2(n - 3)$ archi uniscono $T$ al resto e $T$ ha 3 archi interni. Il resto non ha $K_4$ e ha al massimo $(n - 3)^2/3$ archi. In totale
$$ e \le \frac{(n - 3)^2}{3} + 2(n - 3) + 3 = \frac{n^2 - 6n + 9 + 6n - 18 + 9}{3} = \frac{n^2}{3} . $$
Per $n = 3k$, dividi i vertici in tre insiemi di $k$ e unisci ogni coppia di vertici in insiemi diversi. Un $K_4$ richiederebbe due vertici nello stesso insieme. Il grafo ha $3k^2 = n^2/3$ archi.
:::

::: solution exr:ogr-cards-general
Sia $X$ l'insieme delle mani di $k$ carte e $Y$ l'insieme degli elenchi ordinati di $k - 1$ carte distinte, uniti come nella @prop:ogr-card-trick. Una mano ha $k$ scelte per la carta nascosta e $(k - 1)!$ ordini, quindi grado $k!$. Un elenco ha grado $N - k + 1$. Se $N \le k! + k - 1$, allora $N - k + 1 \le k!$ e il @lem:ogr-degree-hall dà la strategia. Se $N > k! + k - 1$, allora
$$ \frac{\lvert X \rvert}{\lvert Y \rvert} = \binom{N}{k} \frac{(N - k + 1)!}{N!} = \frac{N - k + 1}{k!} > 1 , $$
quindi nessun accoppiamento copre $X$.
:::

::: solution exr:ogr-goodman-sharp
Un triangolo blu avrebbe i tre vertici in tre insiemi diversi, e gli insiemi sono solo due. Un triangolo rosso è interno a un insieme, quindi ci sono $2 \binom{k}{3}$ triangoli monocromatici. D'altra parte, $(2k - 1)^2/4 = k^2 - k + 1/4$, quindi la parte intera è $k^2 - k$, e
$$ \binom{2k}{3} - k (k^2 - k) = \frac{2k (2k - 1)(k - 1)}{3} - k^2 (k - 1) = \frac{k (k - 1)(k - 2)}{3} = 2 \binom{k}{3} . $$
Quindi la colorazione raggiunge la stima.
:::
