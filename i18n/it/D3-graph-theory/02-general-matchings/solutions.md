---
title: Soluzioni
source: content/D3-graph-theory/02-general-matchings/solutions.md
source_hash: "1da468d2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gmat-odd-components
1. Per $K_{1,3}$, $\nu = 1$, e l'insieme $S$ formato dal centro dà $3 - 1 = 2$, quindi $\operatorname{def} = 2$. Per $P_5$, $\nu = 2$ e $\operatorname{def} = 1$, da $S = \emptyset$.
2. Lo scambio toglie $ab$ e $cd$ e aggiunge $rd$, $cb$ e $af$. Il nuovo accoppiamento $\{rd, bc, af\}$ copre tutti e sei i vertici.
3. Gli $n - \lvert S \rvert$ vertici di $G - S$ si suddividono nelle componenti. Le componenti pari hanno in tutto un numero pari di vertici, quindi $\operatorname{odd}(G - S) \equiv n - \lvert S \rvert \equiv \lvert S \rvert \pmod 2$.
:::

::: answer chk:gmat-tutte
1. Le due componenti dispari diventano una sola componente con un numero pari di vertici. Le altre componenti non cambiano.
2. Il vertice $d$ non è $a$ né $c$, poiché entrambi sono adiacenti a $b$. Quindi l'arco di $M_1$ in $d$ non è $ac$, e tutti gli archi di $M_1$ diversi da $ac$ sono archi di $G^*$.
3. Prendi due copie di $K_4$ senza un arco $uv$. Aggiungi un vertice $z$ adiacente a $u$ e $v$ in ogni copia, e unisci i due vertici $z$ con un arco, il ponte. Un accoppiamento perfetto prende il ponte e, in ogni copia, due archi che collegano $u$ e $v$ agli altri due vertici.
:::

::: answer chk:gmat-tutte-berge
1. Il valore è $\nu = 1$. L'insieme $S$ formato dal centro dà $\operatorname{def}_G(S) = k - 1 = (k + 1) - 2$, quindi è una barriera.
2. L'accoppiamento $\{s_1 u_3, s_2 u_2, s_3 a, bc, de, gh\}$ ha 6 archi e lascia libero $u_1$.
3. Questa è la seconda parte del @cor:gmat-barrier-maximum: ogni vertice di $S$ è accoppiato con un vertice di una componente dispari.
:::

::: answer chk:gmat-factor-critical
1. Per $C_5$: $P_0 = v_1$ e l'orecchia chiusa $P_1 = C_5$. Per $K_5$: $P_0 = 1$, l'orecchia chiusa $1\,2\,3\,1$, l'orecchia chiusa $1\,4\,5\,1$, e i sei archi rimanenti come orecchie di lunghezza 1.
2. Il grafo $G - w$ ha l'accoppiamento perfetto $\{xp, qy, st\}$, e $G - t$ ha $\{ws, xp, qy\}$.
3. Sia $v$ un vertice con unico vicino $u$, e sia $w$ un terzo vertice. In $G - u$ il vertice $v$ è isolato, quindi $G - u$ non ha un accoppiamento perfetto.
:::

::: answer chk:gmat-gallai-edmonds
1. Per $K_{1,3}$: $D$ è l'insieme delle foglie, $A$ il centro, e $C = \emptyset$. Per $P_4$: $D = A = \emptyset$ e $C$ è tutto $P_4$, poiché $P_4$ ha un accoppiamento perfetto.
2. Qui $n = 9$, $c(D) = 2$ e $\lvert A \rvert = 1$, quindi $\nu = (9 - 2 + 1)/2 = 4$.
3. L'accoppiamento $\{a_1 d_4, a_2 d_5, d_1 d_3, c_1 c_2, c_3 c_4\}$ ha 5 archi e lascia libero $d_2$.
:::

::: answer chk:gmat-blossom
1. Il ciclo è $r\,a_1\,b_1\,b_3\,a_3\,b_2\,a_2\,r$, e i suoi vertici dispari sono $a_1$, $a_2$ e $a_3$. Diventano pari dopo la contrazione.
2. Un fiore è un ciclo dispari del grafo contratto. Ciascuno dei suoi vertici rappresenta un numero dispari di vertici di $G$, per induzione, e una somma dispari di numeri dispari è dispari.
3. Il cammino entra in $B$ in $c_4$. La parte di lunghezza pari da $b$ a $c_4$ è $b\,c_1\,c_2\,c_3\,c_4$, quindi il cammino in $G$ è $r\,u\,b\,c_1\,c_2\,c_3\,c_4\,h\,g\,f$.
:::

::: answer chk:gmat-gallai-identities
1. Per $P_5$: $\alpha = 3$, $\beta = 2$, $\nu = 2$ e $\beta' = 3$. Entrambe le somme danno 5.
2. Ogni arco di un triangolo ha i due estremi coperti dagli altri due archi, quindi può essere tolto.
3. Ogni foglia richiede il proprio arco, quindi $\beta' = k$. Inoltre $\nu = 1$, e $1 + k = n$.
:::

## Esercizi

::: solution exr:gmat-tutte-small
1. $\nu = 1$, e il centro è una barriera con $\operatorname{def} = 4 - 1 = 3$.
2. $\nu = 3$, e $\emptyset$ è una barriera con $\operatorname{def} = 1$.
3. $\nu = 3$: l'arco che unisce i triangoli e un arco in ogni triangolo. Il grafo ha un accoppiamento perfetto, quindi $\operatorname{def} = 0$ e $\emptyset$ è una barriera.
4. $\nu = 5$, e $\{s, t\}$ è una barriera: $G - \{s, t\}$ ha le quattro componenti dispari $abc$, $def$, $hij$ e $g$, quindi $\operatorname{def} = 4 - 2 = 2$.
5. $\nu = 2$, e il lato con due vertici è una barriera con $\operatorname{def} = 5 - 2 = 3$.

`Max` restituisce le dimensioni, e `Odd` di ciascuna barriera dà $\nu = (n - \operatorname{odd} + \lvert S \rvert)/2$. `GallaiEdmonds` restituisce la barriera $A$ in ogni caso.
:::

::: solution exr:gmat-find-barrier
Ogni arco di $T$ ha un estremo in $b$ o $d$, quindi un accoppiamento ha al più due archi, e $\{ab, de\}$ ne ha due. Quindi $\nu(T) = 2$. L'insieme $\{b, d\}$ lascia i cinque vertici isolati $a$, $f$, $c$, $e$ e $g$, quindi $\operatorname{def}_T(\{b, d\}) = 3 = 7 - 2 \cdot 2$. È una barriera.

Nella @fig:gmat-gallai-edmonds, $n = 11$ e $\nu = 5$, quindi $\operatorname{def} = 1$. Il grafo è connesso e dispari, quindi $\operatorname{def}(\emptyset) = 1$. Il grafo privato di $a_1$ ha le componenti dispari $d_1 d_2 d_3$ e gli altri sette vertici, quindi il valore è $2 - 1 = 1$. Il grafo privato di $a_1$ e $a_2$ ha le componenti dispari $d_1 d_2 d_3$, $d_4$ e $d_5$ e la componente pari $C$, quindi il valore è $3 - 2 = 1$.
:::

::: solution exr:gmat-ge-path-star
Per $n$ pari, $P_n$ ha un accoppiamento perfetto, quindi $C$ è tutto $P_n$. Per $n$ dispari, numera i vertici $1, \dots, n$. Il grafo $P_n - v$ ha un accoppiamento perfetto esattamente quando $v$ è dispari, poiché allora entrambe le parti hanno un numero pari di vertici. Quindi $D$ è l'insieme delle posizioni dispari, $A$ l'insieme delle posizioni pari, e $C = \emptyset$. Per $K_{1,k}$ con $k \ge 2$, ogni accoppiamento massimo ha un solo arco, e lascia libere tutte le foglie tranne una. Il centro è sempre coperto. Quindi $D$ è l'insieme delle foglie e $A$ è il centro.
:::

::: solution exr:gmat-tree-unique
Siano $M$ e $M'$ accoppiamenti perfetti di un albero. Ogni vertice ha grado 0 o 2 in $M \mathbin{\triangle} M'$, quindi i suoi archi formano cicli disgiunti. Un albero non ha cicli, quindi $M \mathbin{\triangle} M' = \emptyset$ e $M = M'$.
:::

::: solution exr:gmat-petersen-minus
Numera il ciclo esterno $0, \dots, 4$, i raggi $i \,(i + 5)$, e il ciclo interno $5\,7\,9\,6\,8\,5$. Per il @thm:match-petersen, $P$ ha un accoppiamento perfetto, quindi $\nu(P - v) \ge 4$, e $P - v$ ha 9 vertici, quindi $\nu(P - v) = 4$.

Il grafo di Petersen ha diametro 2. I suoi automorfismi possono portare ogni arco in ogni altro arco, e ogni coppia a distanza 2 in ogni altra coppia così. Se $u$ e $v$ sono adiacenti, prendi un accoppiamento perfetto di $P$ e un automorfismo che trasforma uno dei suoi archi in $uv$. L'immagine senza $uv$ è un accoppiamento perfetto di $P - u - v$. Per $u = 0$ e $v = 2$, l'accoppiamento $\{1\,6, 3\,4, 5\,8, 7\,9\}$ è perfetto in $P - u - v$.
:::

::: solution exr:gmat-edge-through
Sia $G' = G - x - y$ e sia $S' \subseteq V(G')$. Poni $S = S' \cup \{x, y\}$. Come nella dimostrazione del @cor:gmat-petersen-again, da ogni componente dispari di $G - S$ partono almeno 3 archi verso $S$. I vertici di $S$ hanno al più $3\lvert S \rvert$ estremi di archi, e l'arco $xy$ ne usa due all'interno di $S$. Quindi $3 \operatorname{odd}(G - S) \le 3\lvert S \rvert - 2$, e $\operatorname{odd}(G - S) \le \lvert S \rvert - 1$. Il grafo $G$ ha un numero pari di vertici, quindi $\operatorname{odd}(G - S)$ e $\lvert S \rvert$ hanno la stessa parità, e $\operatorname{odd}(G - S) \le \lvert S \rvert - 2$. Poiché $G' - S' = G - S$, questo dice che $\operatorname{odd}(G' - S') \le \lvert S' \rvert$. Per il @thm:gmat-tutte, $G'$ ha un accoppiamento perfetto, e con $xy$ è un accoppiamento perfetto di $G$.
:::

::: solution exr:gmat-blossom-run
Turno 1: le radici sono 1, 2 e 3. Il vertice 1 esamina 2, che è pari in un altro albero. Lo scambio dà $M = \{12, 45, 67, 89\}$.

Turno 2: la radice è 3, l'unico vertice libero. Esamina 2, 4 e 7. Questi diventano dispari, e 1, 5 e 6 diventano pari. Il vertice 1 esamina solo il suo compagno. Il vertice 5 esamina 6, che è pari nel suo stesso albero. I cammini che salgono da 5 e da 6 si incontrano in 3, quindi il fiore $3\,4\,5\,6\,7$ con base 3 si riduce, e 4 e 7 diventano pari. Il vertice 6 esamina solo vertici del fiore. Il vertice 4 esamina 8, che diventa dispari, e 9 diventa pari. I vertici 7 e 9 non aggiungono niente, e la coda è vuota.

I vertici dispari danno $A = \{2, 8\}$, e $\nu = 4$. Il grafo $G - A$ ha le componenti dispari $\{1\}$, $\{3, 4, 5, 6, 7\}$ e $\{9\}$. Quindi $\operatorname{def}(A) = 3 - 2 = 1 = 9 - 2 \cdot 4$, e l'@eq:gmat-tutte-berge è verificata.
:::

::: solution exr:gmat-cube-gallai
Il cubo $Q_3$ è bipartito con due lati di 4 vertici, e ha un accoppiamento perfetto. Quindi $\nu = 4$, $\beta = 4$ per il teorema di Kőnig, $\alpha = 8 - 4 = 4$ e $\beta' = 8 - 4 = 4$.

Il grafo di Petersen ha un accoppiamento perfetto, quindi $\nu = 5$ e $\beta' = 5$. Un insieme indipendente ha al più 2 vertici sul 5-ciclo esterno e al più 2 su quello interno, e $\{0, 2, 8, 9\}$ è indipendente. Quindi $\alpha = 4$ e $\beta = 10 - 4 = 6$.
:::

::: solution exr:gmat-factor-critical-condition
Sia $G$ fattor-critico, $S$ non vuoto e $v \in S$. Il @thm:gmat-tutte applicato a $G - v$ dà $\operatorname{odd}(G - S) = \operatorname{odd}((G - v) - (S - v)) \le \lvert S \rvert - 1$. Viceversa, supponi che la condizione valga e sia $v$ un vertice. Per $S' \subseteq V(G - v)$, poni $S = S' \cup \{v\}$. Allora $\operatorname{odd}((G - v) - S') = \operatorname{odd}(G - S) \le \lvert S' \rvert$, quindi $G - v$ ha un accoppiamento perfetto per il @thm:gmat-tutte.
:::

::: solution exr:gmat-tutte-berge-from-tutte
Per la @prop:gmat-deficiency-parity, $d \equiv n \pmod 2$, quindi $G'$ ha il numero pari $n + d$ di vertici. Sia $S' \subseteq V(G')$. Se fuori da $S'$ c'è un vertice nuovo, quel vertice è adiacente a tutti gli altri, quindi $G' - S'$ è connesso o vuoto. Il suo numero di vertici ha la parità di $n + d - \lvert S' \rvert$, che è quella di $\lvert S' \rvert$. Se è dispari, allora $\lvert S' \rvert \ge 1$, e $\operatorname{odd}(G' - S') \le 1 \le \lvert S' \rvert$. Altrimenti $\operatorname{odd}(G' - S') = 0$. Se $S'$ contiene tutti i vertici nuovi, sia $S = S' \cap V(G)$. Allora $G' - S' = G - S$, e $\operatorname{odd}(G - S) \le \lvert S \rvert + d = \lvert S' \rvert$ per la definizione di $d$.
:::

::: solution exr:gmat-factor-critical-ears
Siano $x$ e $y$ gli estremi di $P$ in $H$, con $x = y$ per un'orecchia chiusa, e siano i vertici interni $p_1, \dots, p_{2k}$ in ordine da $x$. Sia $v$ un vertice di $H \cup P$. Se $v \in H$, un accoppiamento perfetto di $H - v$ con in più gli archi $p_1 p_2, \dots, p_{2k-1} p_{2k}$ va bene. Se $v = p_i$ con $i$ dispari, prendi $p_1 p_2, \dots, p_{i-2} p_{i-1}$ e $p_{i+1} p_{i+2}, \dots, p_{2k-2} p_{2k-1}$, l'arco $p_{2k} y$, e un accoppiamento perfetto di $H - y$. Se $i$ è pari, prendi $x p_1$, $p_2 p_3, \dots, p_{i-2} p_{i-1}$ e $p_{i+1} p_{i+2}, \dots, p_{2k-1} p_{2k}$, e un accoppiamento perfetto di $H - x$.
:::

::: solution exr:gmat-stability
Ogni accoppiamento massimo $M$ di $G$ copre $a$, poiché $a \notin D(G)$. Senza il suo arco in $a$, $M$ è un accoppiamento di $G - a$ con $\nu(G) - 1$ archi. Un accoppiamento di $G - a$ con $\nu(G)$ archi sarebbe un accoppiamento massimo di $G$ che lascia libero $a$. Quindi $\nu(G - a) = \nu(G) - 1$. Lo stesso ragionamento, applicato a un $M$ che lascia libero $v \in D(G)$ mostra che $v \in D(G - a)$.

Ora sia $v \in D(G - a)$, e prendi $M'$, $b$ e $N$ come nel suggerimento. Se $b = v$ abbiamo finito. Se $M'$ lascia libero $b$, allora $M' + ab$ è un accoppiamento massimo di $G$ che lascia libero $v$. Altrimenti $b$ è un estremo di un cammino $Q$ in $M' \mathbin{\triangle} N$ che inizia con un arco di $M'$. Se $Q$ avesse un numero dispari di archi, $N \mathbin{\triangle} Q$ sarebbe un accoppiamento più grande di $N$. Quindi $Q$ è pari, e il suo altro estremo $z$ è lasciato libero da $M'$. Se $z = a$, allora $N \mathbin{\triangle} Q$ sarebbe un accoppiamento massimo di $G$ che lascia libero $a$. Quindi $Q$ evita $a$. Se $z \ne v$, allora $(M' \mathbin{\triangle} Q) + ab$ è un accoppiamento massimo di $G$ che lascia libero $v$. Se $z = v$, allora $N \mathbin{\triangle} Q$ lo è. In tutti i casi $v \in D(G)$.

Quindi $D(G - a) = D(G)$. Un vertice di $G - a$ appartiene ad $A(G - a)$ esattamente quando è fuori da $D$ con un vicino in $D$, quindi $A(G - a) = A(G) - a$, e il resto è $C(G)$.
:::

::: solution exr:gmat-dulmage-mendelsohn
1. Per il @thm:gmat-gallai-edmonds ogni componente di $G[D]$ è fattor-critica. Un grafo bipartito fattor-critico è un singolo vertice, quindi $D$ è indipendente.
2. Non esiste un arco interno a $D$, e nessun arco unisce $D$ a $C$. Un arco interno a $C$ ha un estremo in $C \cap X$. Tutti gli altri archi hanno un estremo in $A$. Quindi $A \cup (C \cap X)$ è una copertura di vertici. Il grafo $G[C]$ ha un accoppiamento perfetto, e ogni arco ha un estremo in $X$, quindi $\lvert C \cap X \rvert = \lvert C \rvert / 2$. Poiché $c(D) = \lvert D \rvert$, la parte 3 del @thm:gmat-gallai-edmonds dà $\nu = (\lvert A \rvert + \lvert C \rvert + \lvert A \rvert)/2 = \lvert A \rvert + \lvert C \cap X \rvert$. Quindi $\beta \le \nu$, e $\nu \le \beta$ vale sempre.
:::

::: solution exr:gmat-nested-blossoms
Usa l'induzione sulle riduzioni. Un nuovo fiore è un ciclo dispari $X_1, \dots, X_{2k+1}$ nel grafo contratto, e ogni $X_j$ è un vertice di $G$ oppure, per induzione, un insieme che induce un sottografo fattor-critico. Sia $x \in X_i$. Percorri il ciclo da $X_{i+1}$ e accoppia $X_{i+1}$ con $X_{i+2}$, $X_{i+3}$ con $X_{i+4}$, e così via. Per ogni coppia prendi un arco di $G$ che dà l'arco del ciclo. Ogni $X_j$ con $j \ne i$ tocca esattamente un arco scelto, in un vertice $w_j$. Aggiungi un accoppiamento perfetto di $X_j - w_j$ per ogni $j \ne i$ e di $X_i - x$. Il risultato è un accoppiamento perfetto dell'unione senza $x$. Questo è coerente con la parte 1 del @thm:gmat-gallai-edmonds, poiché i fiori finali sono le componenti di $G[D]$.
:::

::: solution exr:gmat-tutte-matrix
Scrivi $\det T = \sum_\sigma \operatorname{sgn}(\sigma) \prod_i T_{i \sigma(i)}$. Un termine è non nullo solo se $i\,\sigma(i)$ è un arco per ogni $i$. Sia $\sigma$ la permutazione di un termine non nullo, con un ciclo dispari. Non ha punti fissi, poiché $T_{ii} = 0$, quindi i suoi cicli dispari hanno lunghezza almeno 3. Sia $\sigma'$ la permutazione che si ottiene invertendo il ciclo dispari che contiene il più piccolo tra i vertici dei cicli dispari. Allora $\sigma'$ ha lo stesso tipo di ciclo e lo stesso segno, e $\sigma'' = \sigma$. Il suo prodotto ha le stesse variabili, e gli elementi sul ciclo, che sono in numero dispari, cambiano tutti segno, quindi i due termini si cancellano. I termini che restano vengono dalle $\sigma$ con soli cicli pari. Prendendo un arco sì e uno no su ogni ciclo pari si ottiene un accoppiamento perfetto. Quindi se $G$ non ha un accoppiamento perfetto, $\det T = 0$.

Viceversa, sia $M$ un accoppiamento perfetto, e sia $\sigma_M$ la permutazione che scambia gli estremi di ogni arco di $M$. Il suo termine è $\pm \prod_{e \in M} x_e^2$. Una permutazione con questo monomio usa ogni arco $ij$ di $M$ due volte, come $\sigma(i) = j$ e $\sigma(j) = i$. Quindi $\sigma_M$ è l'unica, e il monomio ha coefficiente $\pm 1$ in $\det T$.
:::

::: solution exr:gmat-anderson
Usa l'induzione su $n$. La condizione di Tutte con $S = \emptyset$ rende $n$ pari, quindi $\operatorname{odd}(G) = 0$, ed esiste un $S$ massimo. Se $G$ ha un vertice, allora $S \ne \emptyset$, poiché $S = \emptyset$ senza componenti pari non lascerebbe vertici. Per la parità della @prop:gmat-deficiency-parity, $\operatorname{odd}(G - S') \equiv \lvert S' \rvert$ per ogni $S'$.

Se $G - S$ avesse una componente pari $K$, prendi $v \in K$ e $S' = S \cup \{v\}$. Allora $K - v$ è dispari e ha una componente dispari, quindi $\operatorname{odd}(G - S') \ge \lvert S \rvert + 1 = \lvert S' \rvert$. Con la condizione di Tutte questa è un'uguaglianza, e $S$ non era massimo.

Sia $K$ una componente dispari e $v \in K$. Se $K - v$ non soddisfa la condizione di Tutte per un certo $T$, allora $\operatorname{odd}(K - v - T) \ge \lvert T \rvert + 2$ per parità. Per $S' = S \cup \{v\} \cup T$, $\operatorname{odd}(G - S') \ge \lvert S \rvert - 1 + \lvert T \rvert + 2 = \lvert S' \rvert$, quindi di nuovo $S$ non era massimo. Quindi $K - v$ soddisfa la condizione di Tutte, e per induzione ha un accoppiamento perfetto. Quindi $K$ è fattor-critica.

Sia $H$ il grafo bipartito tra le componenti dispari e $S$, con $K$ adiacente a $s$ quando $s$ ha un vicino in $K$. Un insieme $\mathcal{K}$ di componenti con vicini $N \subseteq S$ è formato da componenti dispari di $G - N$. Quindi $\lvert \mathcal{K} \rvert \le \operatorname{odd}(G - N) \le \lvert N \rvert$, e il teorema di Hall accoppia tutte le componenti con vertici di $S$. I due lati hanno $\lvert S \rvert$ elementi, quindi questo è un accoppiamento perfetto. Accoppia ogni $K$ al suo vertice di $S$ con un arco di estremo $v_K \in K$, e aggiungi un accoppiamento perfetto di ogni $K - v_K$.
:::

::: solution exr:gmat-blocks
Sia $G$ fattor-critico, sia $B$ un blocco, e sia $v \in B$. Per un vertice di taglio $c \ne v$ di $G$ in $B$, sia $G_c$ il vertice $c$ insieme ai vertici che $c$ separa da $B - c$. Siano $M_v$ e $M_c$ accoppiamenti perfetti di $G - v$ e $G - c$. I vertici di $G_c - c$ non hanno vicini fuori da $G_c$. In $M_c$ sono accoppiati tra loro, quindi $\lvert G_c \rvert$ è dispari. Se $M_v$ accoppiasse $c$ dentro $G_c$, allora $G_c$ sarebbe tutto accoppiato al suo interno e $\lvert G_c \rvert$ sarebbe pari. Quindi $M_v$ accoppia ogni vertice di $B - v$ a un vertice di $B$, e i suoi archi in $B$ formano un accoppiamento perfetto di $B - v$. Un grafo fattor-critico è connesso, come mostrato nella @sec:gmat-factor-critical.

Viceversa, sia $G$ connesso con blocchi fattor-critici. Aggiungi i blocchi uno alla volta, in modo che ogni nuovo blocco $B$ incontri l'unione dei precedenti in un vertice di taglio $c$. Per il @thm:gmat-factor-critical-ears, $B$ ha una decomposizione in orecchie dispari con $P_0 = c$. Le sue orecchie sono orecchie, aperte o chiuse, dell'unione ottenuta finora, quindi $G$ ha una decomposizione in orecchie dispari ed è fattor-critico.
:::
