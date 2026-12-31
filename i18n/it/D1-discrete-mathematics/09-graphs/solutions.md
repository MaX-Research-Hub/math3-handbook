---
title: Soluzioni
source: content/D1-discrete-mathematics/09-graphs/solutions.md
source_hash: "a80f5f95"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:graph-models
1. È il numero di strade che escono dalla città, il suo grado.
2. Il ragionamento di parità non lo vieta. Solo due pezzi, con 3 e 5 ponti, hanno un numero dispari, quindi una passeggiata così deve partire da uno e terminare nell'altro. Per il viceversa, dimostrato da Hierholzer, la passeggiata esiste quando si può passare da ogni pezzo a ogni altro pezzo attraverso i ponti.
3. Un arco registra solo che uno studente sostiene entrambi gli esami, il che vieta lo stesso orario. Un singolo studente o molti seguono la stessa regola, quindi un arco basta.
:::

::: answer chk:graph-simple
1. $N(1) = \{2, 3\}$, $N(2) = \{1, 3\}$, $N(3) = \{1, 2, 4\}$, $N(4) = \{3, 5\}$, $N(5) = \{4\}$, con le cardinalità $2, 2, 3, 2, 1$.
2. I vertici $b$ e $c$ hanno grado 3, e $a$ e $d$ hanno grado 2. La sequenza dei gradi è $(3, 3, 2, 2)$, con $\delta(G) = 2$ e $\Delta(G) = 3$.
3. No. È simmetrica, poiché $uv$ e $vu$ sono lo stesso arco. Non è riflessiva, poiché nessun vertice è vicino a sé stesso, e in generale non è transitiva: in $P_3$ gli estremi sono vicini del vertice centrale ma non tra loro.
:::

::: answer chk:graph-handshake
1. La somma dei gradi è $16$, quindi ci sono $8$ archi.
2. No. Cinque vertici di grado dispari sarebbero un numero dispari di vertici dispari, contro il @thm:odd-degree-even.
3. $(3, 3, 3, 3)$: togli 3 per ottenere $(2, 2, 2)$, poi togli 2 per ottenere $(1, 1)$, poi $(0)$. È grafica, e il grafo è $K_4$. $(3, 3, 1, 1)$: togli 3 per ottenere $(2, 0, 0)$, poi togli 2: le due voci successive sono 0 e diventano $-1$. Non è grafica.
:::

::: answer chk:graph-special
1. $K_{10}$ ha $\binom{10}{2} = 45$ archi, $C_{10}$ ne ha 10, $P_{10}$ ne ha 9 e $K_{4,6}$ ne ha $24$.
2. $K_3$ non è bipartito: due dei suoi tre vertici starebbero nello stesso lato, e sono adiacenti. $K_{1,5}$ è bipartito per definizione. $Q_1$ è $K_2$, che è bipartito.
3. I vicini di $\{1, 2\}$ sono i 2-sottoinsiemi di $\{3, 4, 5\}$: $\{3, 4\}$, $\{3, 5\}$, $\{4, 5\}$. Un vicino comune di $\{1, 2\}$ e $\{1, 3\}$ evita $1, 2, 3$, quindi è solo $\{4, 5\}$.
:::

::: answer chk:graph-subgraphs
1. $G[\{3, 4, 5\}]$ ha gli archi $34$, $35$, $45$: è un triangolo. $G - 3$ ha i vertici $1, 2, 4, 5$ e gli archi $12$, $14$, $45$.
2. $C_6$ ha 6 archi e $\binom{6}{2} = 15$ coppie, quindi il suo complementare ha $9$ archi. Ogni vertice ha grado $5 - 2 = 3$, quindi la sequenza dei gradi è $(3, 3, 3, 3, 3, 3)$.
3. Sì: una bipartizione di $G$ ristretta a $S$ è una bipartizione di $G[S]$, poiché $G[S]$ non ha nuovi archi. Lo stesso ragionamento vale per ogni sottografo.
:::

::: answer chk:graph-isomorphism
1. No. $K_{1,3}$ ha un vertice di grado 3, e $P_4$ no.
2. Ci sono $\binom{6}{2} = 15$ grafi di questo tipo. Due archi o condividono un estremo, un cammino $P_3$ e un vertice isolato, oppure no, due archi disgiunti. Quindi ci sono 2 classi, con 12 e 3 grafi etichettati.
3. Sia $P_4$ con archi $12$, $23$, $34$. Il suo complementare ha archi $13$, $14$, $24$, che formano il cammino $3, 1, 4, 2$. L'applicazione $1 \mapsto 3$, $2 \mapsto 1$, $3 \mapsto 4$, $4 \mapsto 2$ manda $12, 23, 34$ in $31, 14, 42$, quindi è un isomorfismo da $P_4$ a $\overline{P_4}$.
:::

::: answer chk:graph-adjacency
1. Le liste sono $1\colon 2, 4$; $2\colon 1, 3$; $3\colon 2, 4$; $4\colon 1, 3$. La tabella ha le righe $0101$, $1010$, $0101$, $1010$.
2. Le liste contengono in totale $2 \cdot 3000 = 6000$ voci, più 1000 inizi di lista. La tabella ha $10^6$ celle.
3. Somma tutte le voci e dividi per 2, poiché ogni arco produce due 1.
:::

## Esercizi

::: solution exr:graph-degrees
1. $\deg a = 2$, $\deg b = 3$, $\deg c = 3$, $\deg d = 3$, $\deg e = 2$, $\deg f = 1$. La sequenza dei gradi è $(3, 3, 3, 2, 2, 1)$, con $\delta(G) = 1$ e $\Delta(G) = 3$.
2. La somma è $14 = 2 \cdot 7$, e ci sono 7 archi.
3. I vertici dispari sono $b$, $c$, $d$, $f$: quattro di essi, un numero pari.
:::

::: solution exr:graph-complement-count
1. I gradi hanno somma $22$, quindi $G$ ha $11$ archi, e $\overline{G}$ ha $\binom{8}{2} - 11 = 28 - 11 = 17$.
2. Per l'@eq:graph-complement-counts, ogni grado $d$ diventa $7 - d$. La sequenza dei gradi di $\overline{G}$ è $(6, 5, 5, 4, 4, 4, 3, 3)$.
3. No. Grafi isomorfi hanno lo stesso numero di archi, e $11 \ne 17$.
:::

::: solution exr:graph-special-counts
$K_n$: $n$ vertici, $\binom{n}{2}$ archi, ogni grado $n - 1$. $P_n$: $n$ vertici, $n - 1$ archi, i due estremi di grado 1 e gli altri di grado 2 (per $n \ge 2$). $C_n$: $n$ vertici, $n$ archi, ogni grado 2. $K_{p,q}$: $p + q$ vertici, $pq$ archi, grado $q$ nel lato con $p$ vertici e $p$ nell'altro. $Q_d$: $2^d$ vertici, ognuno di grado $d$, quindi $d \, 2^{d-1}$ archi per il @thm:handshake. Il grafo di Petersen: 10 vertici, 15 archi, ogni grado 3. I regolari sono $K_n$, $C_n$, $Q_d$, il grafo di Petersen, $K_{p,q}$ quando $p = q$, e $P_n$ solo per $n \le 2$.
:::

::: solution exr:graph-iso-small
1. No: $C_4$ è 2-regolare e $K_{1,3}$ ha un vertice di grado 3.
2. Sì. Sia $C_4$ dato da $1, 2, 3, 4$. I suoi archi sono le quattro coppie di un elemento di $\{1, 3\}$ e un elemento di $\{2, 4\}$, quindi $C_4$ è $K_{2,2}$ con i lati $\{1, 3\}$ e $\{2, 4\}$.
3. No. Entrambi sono 2-regolari con 6 vertici e 6 archi, ma $C_6$ non ha triangoli e l'altro grafo ne ha due.
4. Sì. Entrambi hanno 4 vertici e 5 archi, quindi entrambi sono $K_4$ con un arco rimosso. Sia il primo privato dell'arco $uv$ e il secondo dell'arco $xy$. Qualsiasi biiezione che manda $u$ e $v$ in $x$ e $y$ manda la coppia mancante nella coppia mancante, quindi manda i cinque archi sui cinque archi ed è un isomorfismo.
:::

::: solution exr:graph-adjacency-matrix
1. Le liste sono $1\colon 2, 3, 4$; $2\colon 1$; $3\colon 1$; $4\colon 1$. La tabella ha le righe $0111$, $1000$, $1000$, $1000$.
2. Le righe danno gli archi $12$, $15$, $23$, $34$, $45$. Questo è il ciclo $1, 2, 3, 4, 5$, il grafo $C_5$.
:::

::: solution exr:graph-no-3331
1. Un grafo con 4 vertici ha gradi al più 3. I tre vertici di grado 3 sono adiacenti a tutti gli altri, quindi ogni altro vertice ha grado almeno 3. Il quarto vertice ha grado 1, una contraddizione.
2. I due vertici di grado 5 sono adiacenti a tutti gli altri 5, quindi ogni altro vertice ha grado almeno 2. Ma un vertice ha grado 1.
3. Sì. Prendi un arco doppio $ab$ e gli archi $ac$, $bc$, $cd$. Allora $a$, $b$ e $c$ hanno grado 3 e $d$ ha grado 1.
:::

::: solution exr:graph-labelled-count
1. Un grafo con $m$ archi su $\{1, \dots, n\}$ è un sottoinsieme di cardinalità $m$ delle $\binom{n}{2}$ coppie. Quindi ce ne sono $\binom{\binom{n}{2}}{m}$.
2. Somma su $m$: $\sum_{m} \binom{N}{m} = 2^N$ con $N = \binom{n}{2}$, per il teorema binomiale con $x = y = 1$.
3. $\binom{10}{5} = 252$. Un ciclo su $\{1, \dots, 5\}$ è un ordine ciclico dei 5 vertici senza inizio e senza direzione. Ce ne sono $5!/(5 \cdot 2) = 12$.
:::

::: solution exr:graph-same-degree
1. Ogni grado appartiene a $\{0, 1, \dots, n - 1\}$, un insieme di $n$ valori. Un vertice di grado $n - 1$ è adiacente a tutti gli altri, quindi nessun vertice ha grado 0. Allora gli $n$ gradi assumono al più $n - 1$ valori e, per il principio dei cassetti, due sono uguali.
2. Sia $G_2 = K_2$. Dato $G_n$ senza vertici isolati e con esattamente una coppia di gradi uguali, sia $G_{n+1}$ il grafo $\overline{G_n}$ con un nuovo vertice adiacente a tutti gli altri. Un vecchio vertice $v$ riceve il grado $(n - 1 - \deg v) + 1 = n - \deg v$, che appartiene a $\{1, \dots, n - 1\}$. Questi valori hanno esattamente una coppia uguale, come i gradi di $G_n$. Il nuovo vertice ha grado $n$, che nessun altro vertice ha, e $G_{n+1}$ non ha vertici isolati. Questo dà $P_3$ per $n = 3$ e il triangolo $\{1,2,3\}$ con una coda per $n = 4$.
:::

::: solution exr:graph-bipartite-edges
1. I lati abbiano $p$ e $q = n - p$ vertici. Ogni arco unisce i due lati, quindi $m \le pq$. Poiché $(p - q)^2 \ge 0$, si ha $4pq \le (p + q)^2 = n^2$, quindi $m \le n^2 / 4$.
2. L'uguaglianza richiede $m = pq$ e $p = q$. Quindi $n$ è pari e il grafo è $K_{n/2, n/2}$.
:::

::: solution exr:graph-regular-exists
Se esiste un grafo $r$-regolare su $n$ vertici, allora $nr = 2m$ per il @thm:handshake, quindi $nr$ è pari. Viceversa, disponi i vertici $0, \dots, n - 1$ lungo una circonferenza. Se $r = 2s$ è pari, unisci ogni vertice $i$ a $i \pm 1, \dots, i \pm s$, con i numeri presi modulo $n$. Questi sono $2s$ vertici distinti, poiché $2s \le n - 1$, quindi ogni grado è $r$. Se $r = 2s + 1$ è dispari, allora $n$ è pari. Unisci ogni $i$ come prima e anche a $i + n/2$. Poiché $2s + 1 \le n - 1$, si ha $s < n/2$, quindi il vertice opposto è nuovo e ogni grado è $2s + 1$.
:::

::: solution exr:graph-petersen
1. Ci sono $\binom{5}{2} = 10$ vertici. Un 2-sottoinsieme $\{a, b\}$ è disgiunto dai 2-sottoinsiemi degli altri tre elementi, e ce ne sono $\binom{3}{2} = 3$. Quindi il grafo è 3-regolare e ha $10 \cdot 3 / 2 = 15$ archi.
2. Un triangolo sarebbe formato da tre 2-sottoinsiemi a due a due disgiunti di $\{1, \dots, 5\}$, che richiedono 6 elementi.
3. Due vertici distinti e non adiacenti condividono un elemento, diciamo $\{a, b\}$ e $\{a, c\}$. Un vicino comune è disgiunto da $\{a, b, c\}$, quindi è il 2-sottoinsieme degli altri due elementi, ed è unico. Supponi che $u, v, w, x$ sia un ciclo $C_4$. I vertici $u$ e $w$ non sono adiacenti, altrimenti $u, v, w$ formerebbero un triangolo. Ma $v$ e $x$ sono due vicini comuni distinti di $u$ e $w$, una contraddizione.
:::

::: solution exr:graph-triangle-six
1. Prendi un vertice $v$. Ciascuno degli altri 5 vertici è un vicino di $v$ in $G$ o in $\overline{G}$, quindi in uno di essi, diciamo $G$, il vertice $v$ ha almeno 3 vicini $a, b, c$. Se una delle coppie $ab$, $ac$, $bc$ è un arco di $G$, forma un triangolo di $G$ con $v$. Se nessuna lo è, allora $a, b, c$ formano un triangolo di $\overline{G}$. Il caso di $\overline{G}$ è identico con i ruoli scambiati.
2. $C_5$. Non ha triangoli, e il suo complementare è di nuovo un $C_5$ per l'@ex:graph-c5-self-complementary.
:::

::: solution exr:graph-self-complementary
1. $G$ e $\overline{G}$ hanno lo stesso numero $m$ di archi, e $2m = \binom{n}{2}$. Quindi $m = n(n-1)/4$, e 4 divide $n(n - 1)$. Uno tra $n$ e $n - 1$ è dispari, quindi 4 divide l'altro, e $n \equiv 0$ oppure $1 \pmod 4$.
2. $P_4$, per il @chk:graph-isomorphism, e $C_5$, per l'@ex:graph-c5-self-complementary.
3. Prendi quattro insiemi $A$, $B$, $C$, $D$ di due vertici ciascuno. Unisci i due vertici di $B$ e i due di $C$. Unisci ogni vertice di $A$ a ciascuno di $B$, ciascuno di $B$ a ciascuno di $C$, e ciascuno di $C$ a ciascuno di $D$. Questo dà $1 + 1 + 4 + 4 + 4 = 14 = 28/2$ archi. Nel complementare, $A$ e $D$ sono gli insiemi con un arco interno, e gli insiemi sono uniti nell'ordine $C$, $A$, $D$, $B$. Quindi l'applicazione che manda $A, B, C, D$ in $C, A, D, B$ in questo ordine, coppia per coppia, è un isomorfismo da $G$ a $\overline{G}$.
:::

::: solution exr:graph-hypercube
1. Due parole adiacenti differiscono in una posizione, quindi il loro numero di 1 differisce di 1 e hanno parità diverse. Quindi ogni arco unisce una parola pari a una parola dispari.
2. Siano $x$ e $y$ che differiscono in $k \ge 1$ posizioni. Un vicino comune differisce da $x$ in una posizione e da $y$ in una posizione, quindi $k \le 2$. Se $k = 1$, allora $x$ e $y$ stanno in lati diversi della bipartizione, e un vicino comune starebbe in entrambi i lati, quindi non esiste. Se $k = 2$, i vicini comuni sono le due parole che coincidono con $x$ in una delle due posizioni e con $y$ nell'altra.
3. In un ciclo $u, v, w, x$, i vertici $u$ e $w$ differiscono in due posizioni, e $v$ e $x$ sono i loro due vicini comuni. Quindi ogni coppia di parole che differisce in due posizioni dà esattamente un $C_4$, e ogni $C_4$ deriva dalle sue due diagonali. Ci sono $2^d \binom{d}{2} / 2$ di queste coppie, quindi $Q_d$ ha $2^{d-2} \binom{d}{2}$ cicli $C_4$. Per $Q_3$ questo dà le 6 facce del cubo.
:::

::: solution exr:graph-unlabelled-four
1. Con 0 archi: il grafo vuoto. Con 1 arco: un arco e due vertici isolati. Con 2 archi: due archi disgiunti, oppure un cammino $P_3$ e un vertice isolato. Con 3 archi: il triangolo e un vertice isolato, la stella $K_{1,3}$, oppure il cammino $P_4$. Con 4 archi: il ciclo $C_4$, oppure un triangolo con una coda. Con 5 archi: $K_4$ meno un arco. Con 6 archi: $K_4$. Questi sono $1 + 1 + 2 + 3 + 2 + 1 + 1 = 11$ grafi.
2. Il complementare di un grafo con $m$ archi ha $6 - m$ archi. Le coppie sono il grafo vuoto e $K_4$, un arco e $K_4$ meno un arco, e due archi disgiunti e $C_4$. Inoltre $P_3$ con un vertice isolato è accoppiato con il triangolo con una coda, e il triangolo con un vertice isolato con $K_{1,3}$. Il cammino $P_4$ è il suo stesso complementare, ed è l'unico autocomplementare.
3. I conteggi sono 1; 6; 3 e 12; 4, 4 e 12; 3 e 12; 6; 1, nell'ordine della parte 1. La loro somma è $1 + 6 + 15 + 20 + 15 + 6 + 1 = 64 = 2^6$.
:::

::: solution exr:graph-havel-hakimi-compute
1. Il programma elenca le liste non crescenti di lunghezza $n$ con voci in $\{0, \dots, n - 1\}$ e chiama `IsGraphic` su ciascuna. I conteggi delle liste grafiche per $n = 1, \dots, 9$ sono $1, 2, 4, 11, 31, 102, 342, 1213, 4361$.
2. I numeri di candidati sono $\binom{2n - 1}{n}$, cioè $1, 3, 10, 35, 126, 462, 1716, 6435, 24310$. I candidati con somma pari sono $1, 2, 6, 19, 66, 236, 868, 3235, 12190$. Per $n = 9$ la frazione è $4361 / 12190 \approx 0.36$, e diminuisce al crescere di $n$.
3. Per $n = 4$, gli 11 grafi dell'@exr:graph-unlabelled-four hanno le 11 diverse sequenze dei gradi $(0,0,0,0)$, $(1,1,0,0)$, $(1,1,1,1)$, $(2,1,1,0)$, $(2,2,2,0)$, $(3,1,1,1)$, $(2,2,1,1)$, $(2,2,2,2)$, $(3,2,2,1)$, $(3,3,2,2)$ e $(3,3,3,3)$.
:::

::: solution exr:graph-erdos-gallai
1. Sia $S$ l'insieme dei primi $k$ vertici. Il primo membro conta gli estremi degli archi in $S$. Un arco interno a $S$ dà 2 estremi, e ce ne sono al più $\binom{k}{2}$, il che dà al più $k(k - 1)$. Un vertice $i > k$ ha al più $\min(d_i, k)$ archi verso $S$.
2. Per $(3, 3, 3, 3)$ le quattro disuguaglianze sono $3 \le 3$, $6 \le 6$, $9 \le 9$ e $12 \le 12$. Per $(4, 4, 4, 1, 1)$ con $k = 2$ il primo membro è $8$ e il secondo è $2 + 2 + 1 + 1 = 6$, quindi la condizione non è soddisfatta per $k = 2$.
3. Scrivi $L(k)$ e $R(k)$ per i due membri. Procediamo per induzione su $\sum d_i$. Le voci 0 in fondo non cambiano nessuna disuguaglianza per un $k$ più piccolo, quindi le togliamo, e alla fine aggiungiamo vertici isolati. Se non resta nessuna voce, il grafo vuoto funziona. Quindi sia $d_n \ge 1$. La disuguaglianza per $k = 1$ dà $d_1 \le n - 1$, quindi $n \ge 2$.

Sia $t$ il più grande indice con $t \le n - 1$ e $d_t = d_1$. Sia $d'$ la successione $d$ con $d_t$ e $d_n$ diminuiti di 1. Allora $d'_1 \ge \dots \ge d'_n$ vale ancora, e $d'$ ha somma pari. Mostriamo che $d'$ soddisfa la condizione. Nota che $\min(d - 1, k) = \min(d, k) - 1$ se $d \le k$, e $\min(d - 1, k) = \min(d, k)$ se $d > k$.

Se $k \ge t$, allora $L'(k) \le L(k) - 1$ e $R'(k) \ge R(k) - 1$, poiché solo la voce $n$ può cambiare la somma. Se $k = n$, allora $L'(n) = L(n) - 2$ e $R'(n) = R(n)$.

Se $k < t$, allora $L'(k) = L(k) = k d_1$. Se $d_1 \le k - 1$, allora $L'(k) \le k(k - 1)$, e la somma in $R'(k)$ non è negativa. Se $d_1 = k$, tutte le voci sono al più $k$, e $R'(k) = k(k - 1) + \sum_{i > k} d_i - 2$. Abbiamo bisogno di $\sum_{i > k} d_i \ge k + 2$. Se $t \ge k + 2$, allora $d_{k+1} = d_{k+2} = k$ e $d_n \ge 1$ danno $2k + 1$. Se $t = k + 1$, allora $d_{k+1} = k$, e le voci dopo $t$ danno almeno 2: ce ne sono due, oppure ce n'è una, $d_n$, ed è pari perché la somma $(k + 1)k + d_n$ è pari.

Se $k < t$ e $d_1 > k$, la voce $t$ mantiene $\min(d_t - 1, k) = k$, e $R'(k) \ge R(k) - 1$. Se la condizione cade, allora $L(k) = R(k)$, cioè $k(d_1 - t + 1) = \sum_{i > t} \min(d_i, k)$. La disuguaglianza per $k + 1 \le t$ dà $(k + 1)(d_1 - t + 1) \le \sum_{i > t} \min(d_i, k + 1)$. Sia $m$ il numero di $i > t$ con $d_i \ge k + 1$. Sottraendo si ottiene $d_1 - t + 1 \le m$. Quelle $m$ voci danno $k m$ alla somma, quindi $m = d_1 - t + 1$, e le altre voci $i > t$ danno 0. Ma se la condizione cade, anche $d_n \le k$, e allora $d_n$ dà $d_n \ge 1$ alla somma, una contraddizione.

Per induzione esiste un grafo $G'$ su $v_1, \dots, v_n$ con gradi $d'$. Se $v_t v_n$ non è un arco, aggiungilo. Se lo è, $\deg v_t = d_t - 1 \le n - 2$, quindi qualche $v_r \ne v_t$ non è adiacente a $v_t$, e $r \ne n$. Allora $\deg v_r = d_r \ge d_n > \deg v_n$, e $v_t$ è un vicino di $v_n$ ma non di $v_r$. Quindi $v_r$ ha almeno due vicini che non sono vicini di $v_n$, e uno di essi, $w$, non è $v_n$. Togli $v_r w$ e aggiungi $v_r v_t$ e $w v_n$. I gradi di $v_r$ e $w$ restano invariati, e quelli di $v_t$ e $v_n$ aumentano di 1.
:::
