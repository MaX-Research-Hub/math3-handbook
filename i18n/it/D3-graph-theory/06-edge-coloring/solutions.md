---
title: Soluzioni
source: content/D3-graph-theory/06-edge-coloring/solutions.md
source_hash: "000546d9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ecol-line-graphs
1. I quattro archi di $K_{1,4}$ condividono il centro, quindi $L(K_{1,4}) = K_4$. I quattro archi di $P_5$ formano una catena in cui ogni arco incontra il successivo, quindi $L(P_5) = P_4$.
2. Gli archi incidenti a un vertice di grado $d$ danno $\binom{d}{2}$ archi di $L(G)$. Quindi $L(G)$ ha $3 + 3 + 1 + 1 + 1 = 9$ archi.
3. I cammini da $x$ iniziano con archi diversi uscenti da $x$, quindi nessun singolo vertice di $L(G)$ rappresenta $x$. Il nuovo vertice $a$ è adiacente in $L(G')$ esattamente agli archi incidenti a $x$, quindi svolge il ruolo di $x$. Allo stesso modo $b$ svolge il ruolo di $y$.
:::

::: answer chk:ecol-konig
1. L'arco $uv$ non ha ancora un colore, quindi al più $\Delta - 1$ archi in $u$ hanno un colore. Uno dei $\Delta$ colori è libero.
2. Nel triangolo $uvx$ con $c(ux) = 1$ e $c(vx) = 2$, il colore 2 è libero in $u$ e il colore 1 in $v$. Il cammino $21$ da $v$ è $v x u$ e termina in $u$. Dopo lo scambio, il colore 2 è libero in $v$ ma non più in $u$. La bipartizione stabilisce da che lato stanno i vertici del cammino, e questo mostra che $u$ non appartiene al cammino.
3. I vertici di $Q_3$ sono le parole di tre bit, e ogni arco cambia un bit. Assegna a ogni arco la posizione del bit che cambia.
:::

::: answer chk:ecol-vizing
1. L'arco $uv_2$ ha colore 2, e il colore 2 non è libero in $v_0$, poiché l'arco $v_0 a_0$ lo ha.
2. Il colore $c_0$ è libero in $u$, quindi l'arco di $P$ incidente a $u$ ha l'altro colore $d$. Questo arco è $uv_{j+1}$.
3. Prendi $P_3$ con gli archi $ua$ e $ub$ e i colori $1, 2, 3$. L'arco $ua$ prende il colore 1. Per $ub$ il ventaglio è $b, a$, poiché il colore 1 di $ua$ è libero in $b$. Il colore $d = 2$ è libero in $a$ e in $u$, quindi la rotazione dà a $ub$ il colore 1 e a $ua$ il colore 2. Per $K_3$ con vertici $x, y, z$: $xy$ prende 1. Per $xz$ il ventaglio in $x$ è $z, y$, e la rotazione con $d = 2$ dà $c(xz) = 1$ e $c(xy) = 2$. Per $yz$ il ventaglio in $y$ è $z, x$, e la rotazione con $d = 3$ dà $c(yz) = 2$ e $c(xy) = 3$. Non serve nessuno scambio lungo un cammino.
:::

::: answer chk:ecol-classes
1. Entrambi sono di classe uno. Siano $r_1, \dots, r_n$ i vertici del bordo in ordine ciclico e usa i colori $1, \dots, n$ modulo $n$. Assegna al raggio che arriva in $r_i$ il colore $i$ e all'arco del bordo $r_i r_{i+1}$ il colore $i + 2$. In $r_i$ i colori sono $i$, $i + 1$ e $i + 2$, che sono distinti per $n \ge 3$. Nel mozzo i colori sono $1, \dots, n$.
2. $K_{2n+1}$ ha $n(2n + 1) = 2n^2 + n$ archi. Dopo la rimozione di $n - 1$ archi, restano $2n^2 + 1$ archi. Questi $n - 1$ archi hanno al più $2n - 2$ estremi, quindi qualche vertice mantiene grado $2n$. Quindi $\Delta = 2n$, e $2n^2 + 1 > 2n \cdot n$.
3. $K_4$ ha un numero pari di vertici, quindi non è sovraccarico. È di classe uno: i tre accoppiamenti perfetti $\{12, 34\}$, $\{13, 24\}$ e $\{14, 23\}$ sono le classi di colore. $K_4$ con un arco suddiviso è sovraccarico, per la @fig:ecol-overfull, quindi è di classe due.
:::

::: answer chk:ecol-multigraphs
1. Con $\Delta = 5$ le coppie hanno 2, 2 e 3 archi, sette in tutto, e due qualsiasi di essi condividono un estremo. Assegna loro i colori $1, \dots, 7$.
2. La stima di Vizing dà $6 + 2 = 8$, e la stima di Shannon dà 9. La stima di Vizing è migliore.
3. La dimostrazione di Kőnig usa solo i colori liberi in ogni vertice e i cammini a due colori, e questi funzionano anche con archi paralleli. Un ventaglio considera il colore dell'arco $uv_i$ e sposta questo colore su $uv_{i-1}$. Con archi paralleli, $uv_i$ non è un singolo arco, e il colore potrebbe già trovarsi su un altro arco da $u$ a $v_{i-1}$.
:::

::: answer chk:ecol-tait
1. $10 + 11 = 01$. Inoltre $01 + 10 = 11$ e $11 + 11 = 00$.
2. Per $K_4$ con vertici $1, 2, 3, 4$, usa i tre accoppiamenti perfetti della soluzione al @chk:ecol-classes come classi di colore. Per $Q_3$, usa la colorazione della soluzione al @chk:ecol-konig.
3. I tre archi incidenti a un vertice di $G$ hanno i colori $01$, $10$ e $11$. Due di essi, $10$ e $11$, hanno primo bit 1.
:::

## Esercizi

::: solution exr:ecol-small
Il ciclo $C_n$ ha $\chi' = 2$ per $n$ pari, con colori alternati, e $\chi' = 3$ per $n$ dispari, poiché è regolare di ordine dispari. La stella ha $\chi'(K_{1,n}) = n$, poiché tutti gli archi si incontrano al centro. $K_{2,3}$ ha $\chi' = 3$ per il @thm:ecol-konig. Il prisma ha il ciclo hamiltoniano $a b c c' b' a' a$. I suoi archi prendono alternati i colori 1 e 2, e gli altri archi $ac$, $bb'$ e $a'c'$ formano un accoppiamento perfetto con colore 3. Quindi $\chi' = 3$. La ruota $W_n$ ha $\chi' = n$ per la colorazione della soluzione al @chk:ecol-classes.
:::

::: solution exr:ecol-line-k4
1. $K_4$ ha sei archi, e ogni arco è disgiunto da un solo arco, quello opposto. Quindi $L(K_4)$ è $K_6$ meno un accoppiamento perfetto, cioè $K_{2,2,2}$.
2. Sia $ab$ in $S$. Se tutti gli archi di $S$ contengono $a$, o tutti contengono $b$, abbiamo finito. Altrimenti $S$ ha un arco $e$ che non contiene $a$ e un arco $f$ che non contiene $b$. Allora $e = bx$ e $f = ay$, poiché incontrano $ab$. Inoltre $e$ e $f$ condividono un estremo, quindi $x = y$. Qualsiasi altro arco di $S$ incontra $ab$, $bx$ e $ax$, quindi ha due degli estremi $a$, $b$, $x$. Quindi $S$ è il triangolo $abx$.
3. Una clique di $L(G)$ è un insieme $S$ come nella parte 2. Gli archi incidenti a un vertice danno al più $\Delta(G)$ elementi, e un triangolo dà $3 \le \Delta(G)$. Gli archi incidenti a un vertice di grado massimo formano una clique di dimensione $\Delta(G)$.
:::

::: solution exr:ecol-k33
I tre archi incidenti a $a_i$ hanno colori diversi, quindi la riga $i$ contiene $1, 2, 3$ una volta ciascuno. I tre archi incidenti a $b_j$ hanno colori diversi, quindi lo stesso vale per la colonna $j$. Viceversa, un quadrato latino dà una colorazione degli archi nello stesso modo. Un quadrato latino di ordine 3 è determinato dalla sua prima riga e dalla sua seconda riga. La prima riga è una delle $3! = 6$ disposizioni, e la seconda riga è una delle due rotazioni cicliche della prima. Quindi ci sono 12 colorazioni degli archi con i colori $1, 2, 3$.
:::

::: solution exr:ecol-complete
1. Per $n$ pari, una 1-fattorizzazione di $K_n$ ha $n - 1$ accoppiamenti perfetti, e formano le classi di colore. Per $n$ dispari, $K_n$ è regolare di ordine dispari, quindi è di classe due per il @thm:ecol-overfull, e $\chi'(K_n) = n$.
2. $K_n - e$ ha $n(n - 1)/2 - 1$ archi, e $\Delta = n - 1$, poiché $n \ge 4$. È sovraccarico se
$$ \frac{n(n - 1)}{2} - 1 > (n - 1) \cdot \frac{n - 1}{2} , $$
cioè $(n - 1)/2 > 1$, ovvero $n > 3$. Quindi è di classe due per $n \ge 5$ dispari. Per $n = 3$, $K_3 - e$ è il cammino $P_3$, che è di classe uno.
:::

::: solution exr:ecol-cut-vertex
Supponi che $G$ abbia una colorazione degli archi con $r$ colori. Ogni vertice ha $r$ archi con colori diversi, quindi ogni classe di colore è un accoppiamento perfetto. Le componenti di $G - v$ che non contengono alcun vicino di $v$ sono componenti di $G$. Poiché $v$ è un vertice di taglio, almeno due componenti di $G - v$ contengono vicini di $v$. Sia $C$ una di esse, e sia $s$ il numero di archi da $v$ a $C$. Allora $1 \le s \le r - 1$.

Sia $M$ una classe di colore. I vertici di $C$ sono coperti dagli archi di $M$ interni a $C$, a coppie, e eventualmente da un arco di $M$ che esce da $v$. Quindi $|C|$ è dispari se l'arco di $M$ incidente a $v$ va a $C$, e pari altrimenti. Questo avviene per $s \ge 1$ colori, e l'altro caso per $r - s \ge 1$ colori. Questa è una contraddizione.
:::

::: solution exr:ecol-petersen-line
$L(P)$ ha 15 vertici. Ogni arco $uv$ ha $d(u) + d(v) - 2 = 4$ vicini, quindi $L(P)$ è 4-regolare con 30 archi. Il grafo di Petersen non ha triangoli, quindi per l'@exr:ecol-line-k4 le clique di $L(P)$ sono formate da archi con un vertice comune, e $\omega(L(P)) = 3$. Per il @thm:ecol-line-chromatic e il @thm:ecol-petersen-class-two, $\chi(L(P)) = 4$. Il programma conferma: `LineGraph` dà 15 vertici e 30 archi. La funzione `Colorable` cerca una colorazione degli archi, e su $P$ è falsa con tre colori e vera con quattro.
:::

::: solution exr:ecol-hamiltonian-tait
Un grafo cubico ha un numero pari di vertici, poiché la somma dei gradi è $3n$, che è pari. Quindi il ciclo hamiltoniano ha lunghezza pari, e i suoi archi prendono alternati i colori $01$ e $10$. Ogni vertice ha un arco in più, quindi gli altri archi formano un accoppiamento perfetto. Assegna loro il colore $11$. Per il prisma, vedi la soluzione all'@exr:ecol-small. Per $Q_3$, il ciclo $000, 001, 011, 010, 110, 111, 101, 100$ è hamiltoniano.
:::

::: solution exr:ecol-greedy-bad
Prendi un arco $uv$. Dai a $u$ gli altri vicini $p_1, \dots, p_{\Delta - 1}$, che sono foglie. Dai a $v$ gli altri vicini $w_1, \dots, w_{\Delta - 1}$, e a ogni $w_j$ gli altri vicini $q_{j,1}, \dots, q_{j, \Delta - 1}$, che sono foglie. Questo albero ha grado massimo $\Delta$.

Prima prendi gli archi incidenti a $u$ verso le foglie. Prendono i colori $1, \dots, \Delta - 1$. Poi prendi gli archi incidenti a ogni $w_j$ verso le sue foglie. Prendono anch'essi i colori $1, \dots, \Delta - 1$. Poi prendi $vw_1, \dots, vw_{\Delta - 1}$ in quest'ordine. Quando si arriva a $vw_j$, $w_j$ ha i colori $1, \dots, \Delta - 1$, e $v$ ha i colori $\Delta, \dots, \Delta + j - 2$. Quindi $vw_j$ prende $\Delta + j - 1$. Alla fine $u$ ha $1, \dots, \Delta - 1$ e $v$ ha $\Delta, \dots, 2\Delta - 2$, quindi $uv$ prende $2\Delta - 1$.
:::

::: solution exr:ecol-shannon-sharp
1. Due qualsiasi dei suoi $\lfloor 3\Delta/2 \rfloor$ archi condividono un estremo, quindi $\chi' \ge \lfloor 3\Delta/2 \rfloor$, e il @thm:ecol-shannon dà l'uguaglianza. Per $\Delta$ dispari, il numero massimo di archi paralleli è $\lceil \Delta/2 \rceil = (\Delta + 1)/2$.
2. Per $\Delta$ dispari, $\Delta + \mu = (3\Delta + 1)/2$, mentre $\lfloor 3\Delta/2 \rfloor = (3\Delta - 1)/2$.
3. Se $\mu \le \Delta/2$, allora $\Delta + \mu \le 3\Delta/2$. L'indice cromatico è un intero, quindi $\chi' \le \lfloor 3\Delta/2 \rfloor$.
:::

::: solution exr:ecol-konig-hall
1. Sia $X_\Delta$ l'insieme dei vertici di grado $\Delta$ in $X$, e sia $S \subseteq X_\Delta$. Esattamente $\Delta |S|$ archi partono da $S$, e terminano in $N(S)$. Ogni vertice di $N(S)$ è estremo di al più $\Delta$ archi. Quindi $\Delta |S| \le \Delta |N(S)|$, e il teorema di Hall, per $X_\Delta$ e i suoi archi verso $Y$, dà $M_X$. Allo stesso modo si ottiene $M_Y$.
2. Ogni vertice incontra al più un arco di $M_X$ e uno di $M_Y$, quindi le componenti sono cammini e cicli con archi alternati, e i cicli sono pari. Su un ciclo, prendi gli archi di $M_X$. Coprono il ciclo. Sia $Q$ un cammino, e sia $z$ un estremo di $Q$. Se l'arco di $Q$ incidente a $z$ è in $M_X$, allora $z$ non incontra alcun arco di $M_Y$. Quindi se $z$ è in $Y$, allora $z$ ha grado minore di $\Delta$. Allo stesso modo, se l'arco finale è in $M_Y$ e $z$ è in $X$, allora $z$ ha grado minore di $\Delta$. Se $Q$ ha un numero dispari di archi, entrambi gli archi finali sono nello stesso accoppiamento, e questo accoppiamento copre $Q$. Se $Q$ ha un numero pari di archi, entrambi gli estremi stanno dallo stesso lato. Se è $X$, prendi gli archi di $M_X$ su $Q$. Lasciano scoperto solo l'estremo il cui arco è in $M_Y$, e questo estremo ha grado minore di $\Delta$. Se è $Y$, prendi gli archi di $M_Y$.
3. Sia $M$ l'accoppiamento della parte 2. Allora $G - M$ ha grado massimo $\Delta - 1$. Per induzione ha una colorazione degli archi con $\Delta - 1$ colori, e $M$ prende un colore in più. Per $\Delta = 1$, $G$ è un accoppiamento.
:::

::: solution exr:ecol-rotation
Sia $\gamma_i$ il vecchio colore di $uv_i$ per $1 \le i \le k$. Solo gli archi $uv_0, \dots, uv_k$ cambiano. Quindi controlliamo i vertici $u, v_0, \dots, v_k$.

In $u$ i colori $\gamma_1, \dots, \gamma_k$ restano sugli archi incidenti a $u$, e viene aggiunto $d$. Il colore $d$ era libero in $u$, quindi i colori in $u$ sono ancora distinti. Sia $0 \le i \le k - 1$. In $v_i$ cambia solo l'arco $uv_i$, e il suo nuovo colore $\gamma_{i+1}$ era libero in $v_i$ per definizione di ventaglio. In $v_k$ cambia solo $uv_k$, e il suo nuovo colore $d$ era libero in $v_k$. Quindi la colorazione è propria. Ogni arco che aveva un colore ne ha ancora uno, e $uv_0$ ha il colore $\gamma_1$.
:::

::: solution exr:ecol-parity-lemma
Sia $M$ una classe di colore. Ogni vertice incontra tutti e tre i colori, quindi $M$ è un accoppiamento perfetto. Gli archi di $M$ interni a $S$ coprono un numero pari di vertici di $S$, e ogni altro vertice di $S$ incontra un arco di $M$ che esce da $S$. Quindi il numero di archi di $M$ che escono da $S$ è $|S|$ meno un numero pari.

Sia $e$ un ponte, e sia $S$ l'insieme dei vertici di una componente di $G - e$. Allora $e$ è l'unico arco che esce da $S$. Il suo colore appare una volta su questo taglio, e gli altri due colori appaiono 0 volte. Questi numeri hanno parità diverse, il che contraddice la prima parte.
:::

::: solution exr:ecol-petersen-parity
1. Gli archi che escono da $S$ sono i cinque raggi. Per l'@exr:ecol-parity-lemma ogni colore è su un numero dispari di raggi. Tre numeri dispari con somma 5 sono $3$, $1$ e $1$ in qualche ordine.
2. Un vertice $u_i$ il cui raggio ha colore 1 non ha altri archi di colore 1. Il vertice $u_j$ ha un arco di colore 1, e questo sta sul ciclo esterno. Il suo altro estremo è un vertice esterno il cui raggio non ha colore 1, quindi è $u_k$. Allo stesso modo, l'arco di colore 1 incidente a $v_j$ è un arco interno, e va a $v_k$.
3. L'arco $u_j u_k$ dà $k = j \pm 1$, e l'arco $v_j v_k$ dà $k = j \pm 2$, modulo 5. Le due cose non possono valere insieme. Quindi il grafo di Petersen non ha colorazione di Tait.
:::

::: solution exr:ecol-petersen-vertex
1. $P - v$ ha 9 vertici: i tre vicini di $v$ hanno grado 2, e gli altri sei hanno grado 3. Supponi che $P - v$ abbia una colorazione degli archi con tre colori. Ogni classe di colore $M$ copre tutti e sei i vertici di grado 3. Copre un numero pari di vertici, quindi copre 0 o 2 dei tre vertici di grado 2. Ogni vertice di grado 2 è coperto da due delle tre classi, quindi le tre classi coprono questi vertici in tutto 6 volte. Quindi ogni classe copre esattamente due di essi, e ogni colore è libero in esattamente un vertice di grado 2. Rimetti $v$ e assegna a ogni arco $vx$ il colore che è libero in $x$. Questi tre colori sono distinti, quindi questa è una colorazione degli archi di $P$ con tre colori, il che contraddice il @thm:ecol-petersen-class-two.
2. Sia $H$ un grafo con $n_H$ vertici, $n_H$ dispari, e supponi che $H$ abbia più di $3(n_H - 1)/2$ archi. Per $n_H = 9$, $H$ ha bisogno di più di 12 archi, ma $P - v$ ne ha 12. Per $n_H = 7$, $H$ ha bisogno di più di 9 archi. Tra sette vertici di $P$ ci sono $15 - 9 + e$ archi, dove $e \le 2$ è il numero di archi tra gli altri tre vertici, poiché $P$ non ha triangoli. Quindi gli archi sono al più 8. Per $n_H = 5$, $H$ ha bisogno di più di 6 archi. Un grafo con cinque vertici e 6 archi ha un ciclo. Se non ha un ciclo di lunghezza al più 4, il ciclo ha lunghezza 5, e un sesto arco è una corda di esso, il che dà un ciclo di lunghezza 3 o 4. Ma $P$ ha calibro 5. Per $n_H \le 3$, $H$ non può avere $\Delta(H) = 3$.
:::

::: solution exr:ecol-konig-paper
Sia $G$ con i lati $X$ e $Y$, e sia $G'$ con le copie $X'$ e $Y'$. Il nuovo grafo ha i lati $X \cup Y'$ e $Y \cup X'$. Gli archi di $G$ e di $G'$ passano tra questi lati, così come ogni nuovo arco $xx'$ o $yy'$. Un nuovo arco unisce un vertice alla sua copia, quindi non è parallelo a un arco esistente. Un vertice di grado minore di $\Delta$ guadagna un arco, e un vertice di grado $\Delta$ non ne guadagna alcuno. Quindi il grado minimo diventa $\delta + 1$, e quello massimo resta $\Delta$. Dopo $\Delta - \delta$ passi di questo tipo il grafo è $\Delta$-regolare, semplice e bipartito, e contiene $G$.
:::

::: solution exr:ecol-misra-paper
1. La dimostrazione usa la massimalità del ventaglio una sola volta: se $d$ non è libero in $u$, allora l'arco $uw$ di colore $d$ ha $w$ nel ventaglio. Il ventaglio della parte 1 si ferma solo quando questa condizione vale o $d$ è libero in $u$.
2. La tabella dà l'arco di un colore incidente a un vertice in tempo $O(1)$, e le liste danno un colore libero in tempo $O(1)$. Un segno sui vertici del ventaglio verifica l'appartenenza in tempo $O(1)$. Il ventaglio ha al più $\Delta + 1 \le n$ vertici, quindi cresce in tempo $O(n)$. Il cammino ha al più $n$ vertici, e la tabella lo segue in tempo $O(n)$. Uno scambio modifica i colori liberi solo ai due estremi del cammino, e modifica due voci della tabella per ogni arco. La rotazione modifica al più $n$ archi. Quindi un passo richiede tempo $O(n)$, e l'algoritmo richiede tempo $O(mn)$, dopo che le tabelle sono state costruite in tempo $O(n\Delta) \le O(mn)$.
:::

::: solution exr:ecol-shannon-paper
1. Prendi una copia $G'$ di $G$, e unisci ogni vertice $x$ alla sua copia $x'$ con $\Delta - d(x)$ nuovi archi paralleli. Allora ogni vertice ha grado $\Delta$, e non si forma alcun laccio.
2. Il multigrafo regolare si scompone in $\Delta/2$ 2-fattori. Ogni 2-fattore è un'unione di cicli disgiunti, alcuni dei quali possono avere lunghezza 2. Un ciclo di lunghezza pari richiede due colori e uno di lunghezza dispari ne richiede tre. Quindi ogni 2-fattore richiede al più tre colori, tutti suoi, e $3\Delta/2$ colori bastano. Restringi a $G$.
3. Un multigrafo regolare di grado dispari non ha 2-fattorizzazione, poiché una 2-fattorizzazione darebbe a ogni vertice grado pari. Il metodo richiede allora $\Delta + 1$ al posto di $\Delta$, e dà $3(\Delta + 1)/2$, che è 2 in più di $\lfloor 3\Delta/2 \rfloor = (3\Delta - 1)/2$.
:::

::: solution exr:ecol-holyer-paper
1. Una colorazione con tre colori è un certificato. È formata da un colore per ogni arco, e può essere verificata in tempo $O(m)$.
2. Un arco $uv$ di un grafo cubico ha $d(u) + d(v) - 2 = 4$ vicini nel grafo delle linee.
3. Dato un grafo cubico $G$, costruisci $L(G)$ in tempo polinomiale. Per il @thm:ecol-line-chromatic, $G$ ha una colorazione degli archi con tre colori se e solo se $L(G)$ ha una colorazione dei vertici con tre colori. Quindi un algoritmo per grafi 4-regolari decide il problema del @thm:ecol-holyer. Il problema per grafi 4-regolari è in NP con lo stesso argomento del certificato, quindi è NP-completo.
:::
