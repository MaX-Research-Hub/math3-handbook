---
title: Soluzioni
source: content/D3-graph-theory/12-kuratowski/solutions.md
source_hash: "1b99e516"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kur-plane-graphs
1. Per la @prop:kur-triangulation-edges ha $3 \cdot 12 - 6 = 30$ archi e $2 \cdot 12 - 4 = 20$ facce. L'icosaedro è un esempio.
2. $C_5$ ha due facce, quella interna e quella esterna, e ogni arco le separa. Quindi il duale ha due vertici uniti da cinque archi paralleli.
3. No. Un grafo planare massimale con 8 vertici ha $3 \cdot 8 - 6 = 18$ archi. In ogni faccia quadrata del cubo c'è posto per una diagonale.
:::

::: answer chk:kur-minors
1. Sì a entrambe. Scrivi i vertici di $Q_3$ come parole di 3 bit. Gli insiemi di ramificazione $\{000, 001\}$, $\{010, 110\}$, $\{100, 101\}$ e $\{011, 111\}$ sono archi, e due qualsiasi di essi sono uniti da un arco, quindi $K_4$ è un minore. Per una suddivisione prendi i vertici di ramificazione $000$, $001$, $010$, $100$. Il vertice $000$ è adiacente agli altri tre, e i cammini $001, 011, 010$ e $001, 101, 100$ e $010, 110, 100$ completano il resto.
2. Il ciclo $C_4$.
3. Una suddivisione di $K_5$ ha cinque vertici di ramificazione, e ciascuno ha grado 4. Gli altri vertici hanno grado 2.
:::

::: answer chk:kur-kuratowski
1. Il passo che mette il disegno di $H_2$ in una faccia di $H_1$ sull'arco $xy$. L'intero disegno di $H_2$ deve trovarsi da una parte di $xy$, così che entri in una faccia di $H_1$ adiacente a $xy$.
2. Caso 1, poiché entrambi i vertici stanno sul cammino $P_i$.
3. La faccia di $G/e - z$ attorno a $z$ deve essere limitata da un ciclo $C$. Questo vale per la @prop:kur-face-cycles, poiché $G/e - z$ è 2-connesso quando $G/e$ è 3-connesso.
:::

::: answer chk:kur-tutte
1. Il quarto vertice ha i tre angoli come vicini, quindi va nella loro media, il baricentro del triangolo.
2. Il teorema dà un disegno senza intersezioni la cui faccia esterna è limitata da $C$. Se $C$ non limita nessuna faccia in alcun disegno, allora un disegno così non esiste.
3. I cinque triangoli formati dal mozzo e da un arco del bordo, e il bordo stesso. Ci sono $2 - 6 + 10 = 6$ facce, come dice la formula di Eulero.
:::

::: answer chk:kur-planarity-test
1. Le due diagonali $02$ e $13$ sono frammenti. Ciascuna ha come facce ammissibili quella interna e quella esterna, e le due diagonali si sovrappongono.
2. Un frammento con un solo attacco $a$ sarebbe separato dal resto di $G$ da $a$, quindi $a$ sarebbe un vertice di taglio. Una corda ha due attacchi.
3. Un'esecuzione su $G$, e poi una per ciascuno dei 10 archi.
:::

::: answer chk:kur-four-color
1. $G - v$ è planare e più piccolo, quindi ha una 4-colorazione. I tre vicini di $v$ usano al più tre colori, e $v$ prende il quarto.
2. $8 - 6 - 4 \cdot \frac15 = \frac65$.
3. Tutti i suoi vertici hanno grado 5, quindi ogni arco unisce due vertici di grado 5.
:::

::: answer chk:kur-heawood
1. $\sqrt{193} \approx 13.9$ e $\sqrt{241} \approx 15.5$, quindi $H(4) = 10$ e $H(5) = 11$.
2. $K_8$ ha 28 archi, ma per l'@eq:kur-genus-edges con $n = 8$ e $g = 1$ dovrebbe averne al più $3 \cdot 8 = 24$.
3. $g = (2 - 10 + 20 - 8)/2 = 2$.
:::

::: answer chk:kur-formal-proof
1. Ci sono $2m$ frecce, due per ogni arco, e ogni ciclo di $\alpha$ ha lunghezza 2: una freccia e la sua inversa.
2. Il verificatore di Coq, il computer e il software che lo esegue, e l'enunciato formale, le cui definizioni devono dire che cosa intendiamo.
:::

## Esercizi

::: solution exr:kur-cube-dual
Le sei facce del cubo danno sei vertici, e due di essi sono adiacenti quando le facce condividono un arco, cioè a meno che non siano opposte. È l'ottaedro, con 6 vertici, 12 archi e 8 facce, come afferma la @prop:kur-dual-faces. Allo stesso modo il duale dell'ottaedro è il cubo, con 8 vertici, 12 archi e 6 facce.
:::

::: solution exr:kur-dual-dual
Sia $F$ una faccia di $G^{*}$. Il suo bordo contiene un arco $e^{*}$, che interseca un arco $e$ di $G$ in un punto. Vicino a questo punto, una parte di $e$ sta in $F$. Segui $e$ da lì allontanandoti da $e^{*}$. Incontra $G^{*}$ solo nell'intersezione, quindi resta in $F$, e il suo estremo, un vertice di $G$, sta in $F$. Quindi ogni faccia di $G^{*}$ contiene un vertice di $G$. Ci sono $n$ facce per la @prop:kur-dual-faces e $n$ vertici, quindi ogni faccia ne contiene esattamente uno.

Ora usa il vertice di $G$ in ogni faccia di $G^{*}$ come vertice di $(G^{*})^{*}$. I due estremi $u$ e $v$ di $e$ stanno sui due lati di $e^{*}$, poiché $e$ interseca $e^{*}$ una volta. Quindi l'arco di $(G^{*})^{*}$ che attraversa $e^{*}$ unisce $u$ e $v$, e lo possiamo disegnare lungo $e$. Perciò $(G^{*})^{*} = G$.
:::

::: solution exr:kur-dual-loops
L'arco $e^{*}$ è un laccio se e solo se i due lati di $e$ stanno nella stessa faccia. Per il fatto 1 del @thm:kur-plane-facts ciò accade se e solo se $e$ non appartiene a nessun ciclo, cioè $e$ è un ponte. Applica questo a $G^{*}$ e usa l'@exr:kur-dual-dual: $(e^{*})^{*} = e$ è un laccio di $G$ se e solo se $e^{*}$ è un ponte di $G^{*}$. In particolare, il duale di una triangolazione piana non ha ponti.
:::

::: solution exr:kur-petersen-two-ways
Supponi che il grafo di Petersen abbia un disegno. Ogni faccia ha lunghezza almeno 5, poiché il grafo non ha cicli più corti, quindi $5f \le 2m = 30$ e $f \le 6$. La formula di Eulero dà $f = 2 - 10 + 15 = 7$, una contraddizione.

Per la seconda dimostrazione, numera il ciclo esterno $0, \dots, 4$ e i vertici interni $5, \dots, 9$, con $i + 5$ unito a $i$ e gli archi interni $57, 79, 96, 68, 85$. Togli il vertice interno 5. I vertici $0$, $7$ e $8$ ora hanno grado 2, e il resto è una suddivisione di $K_{3,3}$ con i lati $\{1, 3, 9\}$ e $\{2, 4, 6\}$. I cammini per $0$, $7$ e $8$ danno gli archi $14$, $29$ e $36$. Nella @fig:kur-subdivision si toglie un vertice esterno invece di uno interno.
:::

::: solution exr:kur-k44-matching
Siano $\{a_1, \dots, a_4\}$ e $\{b_1, \dots, b_4\}$ i due lati, e togli gli archi $a_i b_i$. Scrivi il cubo $Q_3$ con parole di 3 bit: ogni parola di peso pari è adiacente alle tre parole di peso dispari diverse dal suo complemento. Quindi $K_{4,4}$ senza un accoppiamento perfetto è $Q_3$, che è planare. $K_6$ senza un accoppiamento perfetto è l'ottaedro, anch'esso planare.
:::

::: solution exr:kur-cubic-minor
Un minore topologico è un minore, per l'osservazione dopo la @def:kur-minor. Viceversa, siano $V_h$ gli insiemi di ramificazione di $H$ in $G$, e scegli un arco di $G$ per ogni arco di $H$, come nella dimostrazione del @thm:kur-k5-k33-minor. Ciascun $V_h$ incontra al più tre archi scelti. Il @lem:kur-tripod, oppure un cammino o un solo vertice quando gli archi sono meno di tre, dà un centro in $V_h$ unito agli estremi di questi archi mediante cammini che si incontrano solo nel centro. I centri, i cammini e gli archi scelti formano una suddivisione di $H$.
:::

::: solution exr:kur-outerplanar
1. Se $G$ è planare esterno, metti $v$ nella faccia esterna e uniscilo a tutti i vertici, che stanno sul bordo di quella faccia. Viceversa, disegna $G + v$ e togli $v$ e i suoi archi. Il punto di $v$ ora sta in una faccia di $G$, e tutti i vertici di $G$ stanno sul bordo di questa faccia. Per il fatto 3 del @thm:kur-plane-facts essa può essere la faccia esterna.

2. $K_4 + v = K_5$, e $K_{2,3} + v$ contiene $K_{3,3}$, quindi per la parte 1 né $K_4$ né $K_{2,3}$ sono planari esterni, e nemmeno le loro suddivisioni o i grafi che le contengono. Viceversa, supponi che $G$ non sia planare esterno. Per la parte 1 e il @thm:kur-kuratowski, $G + v$ ha un sottografo di Kuratowski $K$. Se $v \notin K$, allora $K \subseteq G$, e $K$ contiene una suddivisione di $K_4$ o di $K_{2,3}$. Se $v$ è un vertice di ramificazione, $K - v$ è una suddivisione di $K_4$ o di $K_{2,3}$. Se $v$ è un vertice interno di un cammino, $K - v$ è una suddivisione di $K_5$ o di $K_{3,3}$ senza un cammino. Queste contengono suddivisioni di $K_4$ e di $K_{2,3}$.
:::

::: solution exr:kur-program-planarity
$K_{3,3}$ con un arco dentro un lato non è planare, e il programma restituisce $K_{3,3}$ stesso. $K_6$ senza un accoppiamento perfetto è l'ottaedro, che è planare. $Q_4$ non è planare: è bipartito con 16 vertici e 32 archi, più di $2 \cdot 16 - 4 = 28$. Il programma trova una suddivisione di $K_{3,3}$. Il grafo di Petersen senza un vertice è esso stesso una suddivisione di $K_{3,3}$, come nell'@exr:kur-petersen-two-ways. La funzione `TestExercises` controlla tutte e quattro le risposte.
:::

::: solution exr:kur-tutte-prism
Le equazioni sono $3 p_i = u_i + p_j + p_k$, dove $\{i, j, k\} = \{1, 2, 3\}$. Sommale, con $P = p_1 + p_2 + p_3$ e $S = u_1 + u_2 + u_3$: $3P = S + 2P$, quindi $P = S$. Poi $3 p_i = u_i + P - p_i$, quindi $p_i = (u_i + S)/4$. Con $S = (3, 3)$ ottieni $p_1 = (3/4, 3/4)$, $p_2 = (3/2, 3/4)$ e $p_3 = (3/4, 3/2)$. Con gli angoli di `Tutte`, $S = (3, 5)$, e i vertici interni vanno in $(3/4, 5/4)$, $(1, 3/2)$ e $(5/4, 9/4)$.
:::

::: solution exr:kur-tutte-two-connected
Prendi un quadrato $abcd$ e un vertice $x$ unito ad $a$ e $b$. Il grafo è 2-connesso, e $x$ va nel punto medio del lato $ab$. Il passo che non funziona è l'ultimo: $D = \{x\}$ ha solo i due vicini $a$ e $b$ su $C$. Separano $x$ da $c$ e $d$, e questa non è una contraddizione, poiché $G$ è solo 2-connesso. Per il secondo esempio unisci due vertici adiacenti $x$ e $y$ sia ad $a$ sia a $c$. Le equazioni $3x = a + c + y$ e $3y = a + c + x$ danno $x = y = (a + c)/2$.
:::

::: solution exr:kur-dmp-k33
Siano $\{0, 1, 2\}$ e $\{3, 4, 5\}$ i due lati, e parti dal ciclo $0, 3, 1, 4, 2, 5$. I frammenti sono le corde $04$, $15$ e $23$, ciascuna con due facce ammissibili. Supponi che l'algoritmo disegni $04$ dentro. L'interno si divide nelle facce $0, 3, 1, 4$ e $4, 2, 5, 0$. Ora $15$ ha solo l'esterno come faccia ammissibile, quindi ci va, e l'esterno si divide in facce con i vertici $\{1, 4, 2, 5\}$ e $\{5, 0, 3, 1\}$. La corda $23$ richiede una faccia con sia $2$ sia $3$, e nessuna delle quattro facce le ha entrambe. L'algoritmo restituisce «non planare».
:::

::: solution exr:kur-blocks
Un sottografo di un grafo planare è planare, quindi i blocchi di un grafo planare sono planari. Per il viceversa procedi per induzione sul numero dei blocchi, e disegna le componenti una accanto all'altra. Un grafo connesso con più di un blocco ha un blocco $B$ che contiene un solo vertice di taglio $x$. Disegna $G - (V(B) \setminus \{x\})$ per induzione, e disegna $B$ con $x$ sulla sua faccia esterna per il fatto 3 del @thm:kur-plane-facts. Riduci in scala il disegno di $B$ e inseriscilo in una faccia in $x$, con le due copie di $x$ nello stesso punto.
:::

::: solution exr:kur-degree-five-count
Per l'@eq:kur-charge, $\sum_d (d - 6)\, n_d = -12$. I vertici di grado 6 aggiungono 0, quindi $-n_5 + \sum_{d \ge 7} (d - 6)\, n_d = -12$. Perciò $n_5 \ge 12$, e $T$ ha almeno 12 vertici. L'icosaedro ne ha esattamente 12, tutti di grado 5.
:::

::: solution exr:kur-heawood-table
I valori sono $4, 7, 8, 9, 10, 11, 12, 12, 13, 13, 14$. Il numero $x = (7 + \sqrt{1 + 48 g})/2$ è la radice maggiore di $(x - 3)(x - 4) = 12 g$, e $(x - 3)(x - 4)$ cresce per $x \ge 4$. Quindi $h = \lfloor x \rfloor$ soddisfa $(h - 3)(h - 4) \le 12 g$, e $h + 1 > x$ dà $(h - 2)(h - 3) > 12 g$. La funzione `TestHeawood` lo verifica per $g \le 10$.
:::

::: solution exr:kur-k4-rotation
Ogni vertice ha grado 3 e quindi ha due ordini ciclici, il che dà $2^4 = 16$ sistemi di rotazione. Due di essi hanno 4 giri di faccia e genere 0: il disegno piano e la sua immagine speculare. Gli altri 14 hanno 2 giri di faccia e genere 1. Per il @thm:kur-genus-integer, $2 - 4 + 6 - f$ è pari, quindi $f$ è pari.
:::

::: solution exr:kur-genus-k5-k33
Entrambi i grafi non sono planari, quindi il loro genere è almeno 1. Entrambi sono sottografi di $K_7$. Restringi a essi il sistema di rotazione di genere 1 del @cor:kur-k7-torus. Per la dimostrazione del @thm:kur-genus-integer, togliere archi e vertici non abbassa $\Phi$, quindi il genere resta al più 1.

In un grafo bipartito ogni passeggiata chiusa ha lunghezza pari, e un giro di faccia di lunghezza 2 si ha solo in $K_2$. Quindi con $n \ge 3$ ogni giro di faccia ha lunghezza almeno 4, $4f \le 2m$, e $n - m + m/2 \ge 2 - 2g$ dà $m \le 2(n - 2 + 2g)$. Per $K_{3,3}$ ciò diventa $9 \le 8 + 4g$, che è una seconda dimostrazione che $g \ge 1$.
:::

::: solution exr:kur-genus-kn-lower
Con $m = n(n - 1)/2$, l'@eq:kur-genus-edges diventa $n^2 - n \le 6n - 12 + 12 g$, cioè $(n - 3)(n - 4) = n^2 - 7n + 12 \le 12 g$. Per $K_8$ questo dà $g \ge 20/12$, quindi $\gamma(K_8) \ge 2$. Per il @thm:kur-ringel-youngs il genere è esattamente 2.
:::

::: solution exr:kur-papers-kuratowski
L'articolo di Kuratowski lavora con curve e insiemi nel piano, e la sua dimostrazione studia un controesempio minimo attraverso molti casi. Nella dimostrazione di Thomassen, il @thm:kcon-contractible-edge permette all'induzione di contrarre un arco e di restare 3-connesso. I tre casi del @lem:kur-extend-embedding fanno allora il lavoro della lunga analisi. L'articolo di Wagner dà la versione con i minori, il @thm:kur-wagner. Descrive anche tutti i grafi privi di un minore $K_5$, che si incollano a partire da grafi planari e un grafo con 8 vertici.
:::

::: solution exr:kur-papers-drawing
In un grafo 3-connesso ogni vertice interno ha vicini su entrambi i lati di ogni retta passante per esso, a meno che tutti non stiano su quella retta. Con il conteggio degli angoli nelle facce, ciò esclude le intersezioni. Il test di Hopcroft e Tarjan usa la visita in profondità. Aggiunge i cammini dell'albero di ricerca uno alla volta e conserva i lati possibili di ogni cammino in pile, così che ogni arco sia trattato un numero limitato di volte.
:::

::: solution exr:kur-papers-four-color
Per la dimostrazione di Robertson, Sanders, Seymour e Thomas, il lettore si fida dei programmi che verificano la riducibilità e l'inevitabilità, del compilatore e del computer, e delle parti della dimostrazione scritte a mano. Per la dimostrazione di Gonthier il lettore si fida del verificatore di Coq e dell'enunciato formale. Ringel e Youngs costruiscono sistemi di rotazione di $K_n$ del genere giusto in una costruzione separata per ogni resto di $n$ modulo 12. La stima dal basso è nell'@exr:kur-genus-kn-lower, e il ragionamento di Heawood (@thm:kur-heawood) stima il numero cromatico per $g \ge 1$ senza alcuna configurazione. Quindi non serve alcun computer.
:::
