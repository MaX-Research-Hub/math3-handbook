---
title: Soluzioni
source: content/D1-discrete-mathematics/10-connectivity/solutions.md
source_hash: "065b916f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:conn-walks
1. Sì: i suoi sei archi sono nel grafo e i suoi primi sei vertici sono distinti, quindi è un ciclo di lunghezza 6. La lista $(2, 3, 4, 5, 2, 1)$ usa cinque archi distinti, quindi è un percorso, ma passa per 2 due volte, quindi non è un cammino.
2. Il vertice 6 occupa le posizioni 0 e 4. Il taglio lascia $(6, 5, 4)$, un cammino.
3. $(1, 2, 3, 1, 2, 3, 1)$ percorre due volte il triangolo. Ha lunghezza 6, non è un ciclo, e il triangolo è contenuto in esso.
:::

::: answer chk:conn-components
1. Le componenti hanno insiemi di vertici $\{1, 2, 3\}$, $\{4, 5\}$, $\{6, 7\}$ e $\{8\}$, quindi sono 4.
2. Almeno $20 - 15 = 5$ per la @prop:conn-edges-components. Cinque è possibile: il cammino $P_{16}$ ha 15 archi, e 4 vertici isolati formano 20 vertici.
3. Sia $G$ un grafo non connesso e siano $u$, $v$ due vertici. Se appartengono a componenti diverse di $G$, allora $uv$ è un arco di $\overline{G}$. Se appartengono alla stessa componente, prendi un vertice $w$ in un'altra componente. Allora $uw$ e $wv$ sono archi di $\overline{G}$. Quindi $\overline{G}$ è connesso, con diametro al più 2.
:::

::: answer chk:conn-bfs
1. Da un vertice: 1 vertice a distanza 0, 3 a distanza 1 e 6 a distanza 2. Nella descrizione del Capitolo 9 con 2-sottoinsiemi di $\{1, \dots, 5\}$, due sottoinsiemi che condividono un elemento contengono in tutto tre elementi, e gli altri due elementi formano un vicino comune. Quindi tutte le distanze sono al più 2, e il diametro è 2.
2. La coda diventa $(0)$, $(5, 1)$, $(1, 4)$, $(4, 2)$, $(2, 3)$, $(3)$. Le distanze non cambiano, ma il cammino verso 3 attraverso i genitori è ora $(0, 5, 4, 3)$.
3. Una pila segue un percorso il più a lungo possibile, e può attribuire a un vertice la lunghezza di un percorso lungo. In $C_5$ con i vertici $0, \dots, 4$ in ordine, da 0 la pila prende prima 4, poi 3, e 3 trova 2 con valore 3, ma $d(0, 2) = 2$.
:::

::: answer chk:conn-dfs
1. Numera i vertici $1, \dots, 5$ in ordine e parti da 1. La ricerca segue $1, 2, 3, 4, 5$, e l'albero è un cammino. L'arco $51$ non è nell'albero, e unisce 5 alla radice 1, il suo antenato.
2. Tutti gli $n - 1$ archi di $P_n$ sono ponti, poiché $P_n$ non ha cicli. Nessun arco di $C_n$ è un ponte.
3. Ogni vertice tranne la radice della sua componente ha un arco dell'albero verso il suo genitore, quindi ci sono $n - c$ archi dell'albero.
:::

::: answer chk:conn-euler
1. $K_n$ per $n$ dispari, poiché allora tutti i gradi $n - 1$ sono pari. $K_{p,q}$ quando $p$ e $q$ sono entrambi pari, poiché i gradi sono $q$ e $p$.
2. No: tutti i 10 vertici del grafo di Petersen hanno grado dispari 3. Sì: $Q_4$ è connesso ed è 4-regolare.
3. Due. Un percorso ha due estremi, e ogni vertice di grado dispari deve essere un estremo, quindi un percorso non basta. Aggiungi due archi nuovi che accoppino i quattro vertici di grado dispari. Il risultato ha un circuito euleriano, e senza i due archi nuovi il circuito si spezza in due percorsi.
:::

::: answer chk:conn-hamilton
1. $K_{3,3}$ è hamiltoniano: con i lati $\{a_1, a_2, a_3\}$ e $\{b_1, b_2, b_3\}$, prendi $(a_1, b_1, a_2, b_2, a_3, b_3, a_1)$. $K_{3,4}$ non lo è: è bipartito con 7 vertici.
2. No: $Q_3$ ha $n = 8$ e $\delta = 3 < 4$. È comunque hamiltoniano: $000, 001, 011, 010, 110, 111, 101, 100$ è un ciclo.
3. $\delta \ge 5 = n/2$, quindi il grafo ha un ciclo hamiltoniano per il @thm:dirac. Togli un arco del ciclo per ottenere un cammino hamiltoniano.
:::

::: answer chk:conn-bipartite
1. Sì, con i lati $\{1, 3, 5\}$ e $\{2, 4, 6\}$. Tutti e sette gli archi uniscono i due lati.
2. No. Togliendo l'arco $34$, il triangolo $1, 2, 3$ è ancora presente.
3. In un solo modo. Ogni passeggiata cambia lato a ogni passo, quindi il lato di ogni vertice è determinato dal lato di un vertice $s$ e dalla parità della distanza da $s$. Se conta l'ordine dei due lati, ci sono due modi.
:::

## Esercizi

::: solution exr:conn-find-paths
1. $(1, 2, 3, 4)$, $(1, 2, 5, 4)$, $(1, 6, 5, 4)$ e $(1, 6, 5, 2, 3, 4)$.
2. $(1, 2, 5, 6, 1)$ e $(2, 3, 4, 5, 2)$ di lunghezza 4, e $(1, 2, 3, 4, 5, 6, 1)$ di lunghezza 6.
3. $d(1, 4) = 3$: i vicini $2, 6$ di 1 e i vicini $3, 5$ di 4 non hanno nulla in comune, quindi nessun cammino ha lunghezza 2. Il diametro è 3, raggiunto dalle coppie $1, 4$ e $3, 6$; ogni altra coppia ha distanza al più 2.
:::

::: solution exr:conn-components-count
I numeri pari $2, 4, \dots, 14$ formano un pezzo. I numeri 3, 9 e 15 si collegano ad esso attraverso 6, il numero 5 attraverso 10, e 7 attraverso 14. I numeri 11 e 13 non hanno multipli fino a 15 diversi da sé stessi, quindi sono isolati. Le componenti hanno insiemi di vertici $\{2, \dots, 10, 12, 14, 15\}$, $\{11\}$ e $\{13\}$. Ogni arco nuovo riduce il numero di componenti al più di 1, quindi servono due archi nuovi, e $\{2, 11\}$ e $\{2, 13\}$ bastano.
:::

::: solution exr:conn-distances
I livelli sono $\{000\}$, $\{100, 010, 001\}$, $\{110, 101, 011\}$ e $\{111\}$, con 1, 3, 3 e 1 vertici. In $Q_d$ la distanza da $00 \cdots 0$ a una parola è il numero di 1 che contiene, quindi $\binom{d}{k}$ parole si trovano a distanza $k$.
:::

::: solution exr:conn-euler-given
$K_6$: tutti e sei i gradi sono 5, quindi nessuno dei due. $K_{2,5}$: i due vertici del lato piccolo hanno grado 5 e gli altri hanno grado 2, quindi esiste una percorso euleriano tra i due, ma nessun circuito. Il grafo di Petersen: dieci gradi dispari, nessuno dei due. L'ottaedro: tutti i gradi sono 4, quindi ha un circuito euleriano. $W_5$: i cinque vertici esterni hanno grado 3 e il centro ha grado 5, quindi nessuno dei due.
:::

::: solution exr:conn-min-degree-path
1. Sia $(v_0, \dots, v_l)$ un cammino di lunghezza massima. Ogni vicino di $v_l$ è sul cammino, altrimenti il cammino sarebbe più lungo. Quindi $v_l$ ha almeno $k$ vicini tra $v_0, \dots, v_{l-1}$, e $l \ge k$.
2. Sia $v_i$ il vicino di $v_l$ con indice più piccolo. Poiché $v_l$ ha almeno $k$ vicini tra $l$ vertici, $i \le l - k$. Allora $(v_i, v_{i+1}, \dots, v_l, v_i)$ è un ciclo di lunghezza $l - i + 1 \ge k + 1 \ge 3$.
3. In $K_{k+1}$ si ha $\delta = k$, il cammino più lungo ha lunghezza $k$, e il ciclo più lungo ha lunghezza $k + 1$.
:::

::: solution exr:conn-dominoes
1. Ogni pezzo $\{a, b\}$ è un arco da $a$ a $b$, e un doppio è un laccio. Ogni vertice ha 6 archi verso gli altri vertici e un laccio, quindi il suo grado è $6 + 2 = 8$. Il multigrafo è connesso, quindi ha un circuito euleriano per il @thm:euler-trail. Archi consecutivi del circuito condividono un vertice, che è il numero sul quale i due pezzi si toccano.
2. Ora ogni grado è $5 + 2 = 7$, quindi tutti e sei i vertici sono di grado dispari. Un percorso euleriano ne ammette al massimo due, quindi non esiste né una fila né un anello.
3. Tre. Ogni fila è un percorso, e ciascuno dei sei vertici di grado dispari deve essere un estremo di una fila, quindi due file non bastano. Aggiungi gli archi $01$, $23$, $45$. Tutti i gradi diventano pari, e un circuito euleriano senza i tre archi nuovi si spezza in al massimo tre file.
:::

::: solution exr:conn-two-regular
Sia $K$ una componente, e $(v_0, \dots, v_l)$ un cammino di lunghezza massima in $K$. Il vertice $v_l$ ha due vicini, entrambi sul cammino: $v_{l-1}$ e un qualche $v_i$ con $i < l - 1$. Se $i > 0$, allora $v_i$ ha i tre vicini $v_{i-1}$, $v_{i+1}$ e $v_l$, il che è impossibile. Quindi $i = 0$, e $C = (v_0, \dots, v_l, v_0)$ è un ciclo. Ogni vertice di $C$ ha entrambi i suoi vicini su $C$, quindi nessun arco lascia $C$. Poiché $K$ è connessa, $K = C$.
:::

::: solution exr:conn-bridge-even
Supponi che $uv$ sia un ponte, e sia $H$ la componente di $u$ in $G - uv$. Allora $v$ non è in $H$. Ogni vertice di $H$ diverso da $u$ ha lo stesso grado in $H$ che in $G$, che è pari, e $u$ ha grado $\deg(u) - 1$, che è dispari. Quindi $H$ ha esattamente un vertice di grado dispari, in contraddizione con il @thm:odd-degree-even.
:::

::: solution exr:conn-gray-code
1. La lista contiene ogni vertice di $Q_d$ una volta, e due voci vicine, comprese l'ultima e la prima, sono adiacenti in $Q_d$. Per $d \ge 2$ la lista ha $2^d \ge 4$ voci, quindi è un ciclo attraverso tutti i vertici.
2. La nuova lista contiene ogni parola di lunghezza $d + 1$ una volta. All'interno di ogni metà, i vicini differiscono in una posizione, come nel vecchio codice. Al centro, $0 w_{2^d}$ e $1 w_{2^d}$ differiscono solo nella prima posizione, e così anche l'ultima parola $1 w_1$ e la prima parola $0 w_1$. Dal codice $0, 1$ di ordine 1 ottieni $00, 01, 11, 10$ e poi $000, 001, 011, 010, 110, 111, 101, 100$.
:::

::: solution exr:conn-bfs-maze
1. Il cammino minimo ha 20 passi.
2. Ci sono 50 celle aperte, e tutte possono essere raggiunte da `S`. Due celle sono le più lontane, a distanza 24: il vicolo cieco alla riga 5 e colonna 9, e la cella alla riga 7 e colonna 7. Righe e colonne sono numerate a partire da 0 in alto a sinistra.
3. Con l'ordine delle liste che `Maze` costruisce, il cammino attraverso i genitori della visita in profondità ha lunghezza 28. L'albero della visita in profondità registra il primo percorso che la ricerca ha seguito fino a ogni cella, e nulla nella ricerca rende questo percorso breve. Il labirinto ha anelli di corridoi, e la ricerca segue il percorso lungo attorno a uno di essi.
:::

::: solution exr:conn-dirac-sharp
Per $n = 2k - 1$ dispari con $k \ge 2$, prendi due copie di $K_k$ con un vertice comune $w$. Ogni vertice diverso da $w$ ha grado $k - 1 = (n - 1)/2 = \lceil n/2 \rceil - 1$. Senza $w$ il grafo ha 2 componenti, più di 1, quindi non è hamiltoniano per la @prop:conn-hamilton-components. Per $n = 2k$ pari con $k \ge 2$, prendi $K_{k-1, k+1}$. Il suo grado minimo è $k - 1 = n/2 - 1$ e senza i $k - 1$ vertici del lato piccolo ha $k + 1$ componenti.
:::

::: solution exr:conn-petersen-hamilton
1. Ogni raggio su $C$ passa dai vertici esterni a quelli interni o viceversa. $C$ termina dove inizia, quindi passa dagli uni agli altri un numero pari di volte. Ci passa almeno una volta, poiché visita entrambi i tipi, e ci sono 5 raggi, quindi ne usa 2 o 4.
2. I due raggi dividono $C$ in un cammino attraverso i cinque vertici esterni e un cammino attraverso i cinque interni. Il cammino esterno è il ciclo esterno senza un arco $u_j u_{j+1}$, quindi i suoi estremi sono $u_j$ e $u_{j+1}$. I raggi in questi estremi conducono a $v_j$ e $v_{j+1}$, gli estremi del cammino interno. I vertici interni formano il ciclo $(v_0, v_2, v_4, v_1, v_3, v_0)$, quindi gli estremi di un cammino che li attraversa tutti sono adiacenti. Ma $v_j$ e $v_{j+1}$ non sono adiacenti.
3. Il vertice $u_0$ ha gli archi $u_4 u_0$, $u_0 u_1$ e il suo raggio, e $C$ non usa il raggio, quindi usa gli altri due. Allo stesso modo $C$ usa $v_0 v_2$ e $v_0 v_3$. Il vertice $u_1$ ha ora due archi di $C$, il suo raggio e $u_0 u_1$, quindi $u_1 u_2 \notin C$, e allo stesso modo $u_3 u_4 \notin C$, $v_2 v_4 \notin C$ e $v_1 v_3 \notin C$. Il vertice $v_1$ ha bisogno di un secondo arco oltre al suo raggio, e resta solo $v_1 v_4$. Quindi $C$ contiene $(u_0, u_1, v_1, v_4, u_4, u_0)$, un ciclo di lunghezza 5, e $C$ si chiuderebbe dopo 5 vertici invece di 10.
:::

::: solution exr:conn-max-cut
Per una suddivisione dei vertici in due gruppi, conta gli archi tra i gruppi. Lo spostamento di un vertice $v$ con $a$ vicini nel suo gruppo e $b < a$ nell'altro aumenta il conteggio di $a - b \ge 1$. Il conteggio è al più $m$, quindi gli spostamenti terminano. Alla fine, ogni vertice $v$ ha almeno $\deg(v)/2$ vicini nell'altro gruppo. Sommando su $v$ si conta due volte ogni arco tra i gruppi, quindi il numero di questi archi è almeno $\frac{1}{2} \sum_v \deg(v)/2 = m/2$. Questi archi, con tutti i vertici, formano un sottografo bipartito.
:::

::: solution exr:conn-hierholzer-compute
1. Con l'ordine degli archi di `Complete(7).Edges()`, `Circuit` dà
$$ (0, 6, 5, 4, 6, 3, 5, 2, 4, 3, 2, 6, 1, 5, 0, 4, 1, 3, 0, 2, 1, 0) . $$
Le 21 coppie di vicini sono i 21 archi di $K_7$, ciascuno una volta.
2. Un anello è $(0, 6, 6, 5, 5, 4, 4, 6, 3, 5, 2, 4, 3, 3, 2, 2, 6, 1, 5, 0, 4, 1, 3, 0, 2, 1, 1, 0, 0)$: i pezzi sono $06, 66, 65, \dots, 10, 00$.
3. A Königsberg tutti e quattro i gradi sono dispari, quindi `Trail` restituisce `nil`. Un nuovo ponte tra $C$ e $D$ lascia $A$ e $B$ di grado dispari, e `Trail` restituisce un percorso dall'uno all'altro.
:::

::: solution exr:conn-ore-closure
1. Supponi che $G$ soddisfi la condizione e non sia hamiltoniano. Aggiungi archi tra vertici non adiacenti finché il grafo resta non hamiltoniano. I gradi possono solo aumentare, quindi la condizione continua a valere. Il risultato $H$ non è $K_n$, perché $K_n$ è hamiltoniano per $n \ge 3$. Prendi $u$ e $v$ non adiacenti in $H$. Il grafo $H + uv$ ha un ciclo hamiltoniano, e il ciclo usa $uv$, quindi $H$ ha un cammino hamiltoniano $(u = v_1, v_2, \dots, v_n = v)$. Sia $A$ l'insieme degli $i \in \{1, \dots, n - 1\}$ con $v_1 v_{i+1} \in E(H)$, e $B$ l'insieme degli $i$ con $v_i v_n \in E(H)$, come nella dimostrazione del @thm:dirac. Allora $\lvert A \rvert + \lvert B \rvert = \deg u + \deg v \ge n$, in un insieme di $n - 1$ elementi, quindi qualche $i$ appartiene a entrambi. Il ciclo $(v_1, \dots, v_i, v_n, v_{n-1}, \dots, v_{i+1}, v_1)$ della @fig:dirac-rotation è un ciclo hamiltoniano di $H$, una contraddizione.
2. Prendi un ciclo hamiltoniano di $G + uv$. Se non usa $uv$, è un ciclo hamiltoniano di $G$. Se usa $uv$, allora $G$ ha un cammino hamiltoniano da $u$ a $v$, e il conteggio della parte 1 con $\deg u + \deg v \ge n$ dà un ciclo hamiltoniano di $G$.
3. Sia $G = G_0, G_1, \dots, G_m$ la sequenza di grafi del processo, dove $G_{j+1} = G_j + u_j v_j$ e $\deg u_j + \deg v_j \ge n$ in $G_j$. L'ultimo grafo $G_m$ è completo, quindi è hamiltoniano. Se $G_{j+1}$ è hamiltoniano, allora la parte 2, applicata a $G_j$ e all'arco $u_j v_j$, mostra che $G_j$ è hamiltoniano. Tornando da $j = m - 1$ a $j = 0$ si mostra che $G$ è hamiltoniano.
4. Prendi il ciclo $(1, 2, 3, 4, 5, 1)$ con la corda $13$. I vertici 2 e 4 non sono adiacenti e $\deg 2 + \deg 4 = 4 < 5$, quindi il teorema di Ore non si applica. La chiusura aggiunge $14$ (gradi $3 + 2$), poi $35$ (gradi $3 + 2$), poi $24$ (gradi $2 + 3$), poi $25$ (gradi $3 + 3$). Il risultato è $K_5$, quindi la parte 3 si applica.
:::
