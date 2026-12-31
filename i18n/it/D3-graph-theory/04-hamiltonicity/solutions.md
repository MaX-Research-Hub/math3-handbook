---
title: Soluzioni
source: content/D3-graph-theory/04-hamiltonicity/solutions.md
source_hash: "6acce493"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ham-ore
1. In $K_{3,3}$ due vertici non adiacenti stanno sullo stesso lato e hanno gradi $3 + 3 = 6 = n$, quindi il teorema si applica. In $K_{3,4}$ due vertici del lato con 4 vertici hanno gradi $3 + 3 = 6 < 7$, quindi non si applica. Infatti $K_{3,4}$ non è hamiltoniano, per la @prop:ham-bipartite-count.
2. L'indice $n - 1$ appartiene ad $A$ esattamente quando $v_1 v_n$ è un arco, e il lemma suppone che non lo sia.
3. Il grafo ha $n = 7$ e $\deg(x) + \deg(y) = 4 < 7$, quindi il teorema di Ore non si applica. Il grafo non è hamiltoniano: togliendo $a$ e $b$ restano tre componenti, un triangolo, $x$ e $y$, mentre la @prop:conn-hamilton-components ne permette al più due.
:::

::: answer chk:ham-closure
1. In $P_4$ le somme dei gradi delle coppie non adiacenti sono 2 e 3, minori di 4. In $C_5$ sono 4, minore di 5. Quindi ciascuno dei due grafi coincide con la sua chiusura.
2. Siano i lati $\{u, x_1, x_2\}$ e $\{v, y_1, y_2\}$, con $uv$ tolto. Innanzitutto $x_1 x_2$ e $y_1 y_2$ hanno somma $3 + 3 = 6$, quindi vengono aggiunti. Poi $x_1$, $x_2$, $y_1$, $y_2$ hanno grado 4, e gli archi $u x_1$, $u x_2$, $v y_1$, $v y_2$ seguono, con somma $2 + 4 = 6$. Infine $u$ e $v$ hanno grado 4, quindi $uv$ viene aggiunto. La chiusura è $K_6$.
3. Per $2, 2, 4, 4, 4, 4$: $d_1 = 2 > 1$, e $d_2 = 2 \le 2$ con $d_4 = 4 \ge 4$. La soddisfa. Per otto 3: $d_3 = 3 \le 3$ ma $d_5 = 3 < 5$. Non la soddisfa. Il cubo $Q_3$ ha questi gradi ed è hamiltoniano; due copie disgiunte di $K_4$ li hanno e non lo sono.
:::

::: answer chk:ham-chvatal-erdos
1. Per $C_n$: $\kappa = 2$ e $\alpha = \lfloor n/2 \rfloor$, quindi il teorema si applica per $n \le 5$. Per $W_n$: $\kappa = 3$, e $\alpha = \lfloor n/2 \rfloor$ per $n \ge 4$, mentre $W_3 = K_4$ ha $\alpha = 1$. Il teorema si applica per $n \le 7$. Per $Q_3$: $\kappa = 3$ e $\alpha = 4$, quindi non si applica, benché $Q_3$ sia hamiltoniano.
2. Ciascun $u_i^+$ appartiene a $C$, mentre $x$ no.
3. Il @cor:ham-path-chvatal-erdos, poiché $\kappa = 3 \ge \alpha - 1 = 3$.
:::

::: answer chk:ham-toughness
1. Togliendo $s$ vertici da $C_n$ restano al più $s$ componenti, e togliendo due vertici non adiacenti ne restano due. Quindi $t(C_n) = 1$. Togliendo $s$ vertici da $P_n$ restano al più $s + 1$ componenti, quindi il rapporto è almeno $s/(s + 1) \ge 1/2$. Un vertice interno dà $1/2$, quindi $t(P_n) = 1/2$.
2. Sia $v$ un vertice di grado $\delta = \delta(G)$. Se $\delta = n - 1$, ogni vertice ha grado $n - 1$ e $G$ è completo. Quindi $v$ ha un vertice che non è suo vicino, e $G - N(v)$ ha la componente $\{v\}$ e almeno un'altra. Questo dà $t(G) \le \delta/2$.
3. Per esempio $f, s, d, e, t, c, a, b$.
:::

::: answer chk:ham-obstructions
1. La griglia è bipartita. Colora $(i, j)$ secondo la parità di $i + j$. I lati hanno 5 vertici (gli angoli e il centro) e 4 vertici. Per la @prop:ham-bipartite-count la griglia non è hamiltoniana.
2. I raggi sono tutti gli archi tra i vertici esterni e quelli interni, e un ciclo passa da un insieme all'altro un numero pari di volte. Uno e cinque sono dispari.
3. All'interno del ciclo, $\sum (k - 2) f'_k = 2 f'_4 = n - 2 = 6$. Quindi tre facce sono dentro e tre fuori.
:::

::: answer chk:ham-algorithms
1. Ci sono $2^{19}$ insiemi che contengono $0$ e 20 scelte di $v$, quindi circa $10^7$ valori. Questo è molto meno di $19! \approx 1.2 \cdot 10^{17}$.
2. L'estremo $6$ è adiacente a $3$, quindi il nuovo cammino è $1, 2, 3, 6, 5, 4$, con il nuovo estremo $4$.
3. Una rotazione nel vertice precedente a $v$ inverte una parte con un solo vertice. Il cammino non cambia.
:::

## Esercizi

::: solution exr:ham-small
La stella $K_{1,3}$ non è tracciabile: togliendo il centro restano tre componenti, più di $1 + 1$ (@thm:ham-tough-necessary). Il grafo $K_{2,3}$ è tracciabile, con il cammino $y_1 x_1 y_2 x_2 y_3$, ma non è hamiltoniano, poiché i suoi lati hanno dimensioni diverse. La ruota $W_n$ è hamiltoniana: con il mozzo $h$ e il bordo $v_1 \dots v_n$, prendi $h, v_1, \dots, v_n, h$. Il cubo è hamiltoniano, con il codice di Gray $000, 001, 011, 010, 110, 111, 101, 100$. Il prisma è hamiltoniano, con il ciclo della @fig:ham-grinberg. Ogni grafo hamiltoniano è tracciabile.
:::

::: solution exr:ham-closure-small
1. `Closure` restituisce un grafo con $\binom{7}{2} = 21$ archi. `Chvatal` restituisce false, poiché i gradi $2, 3, 3, 3, 3, 4, 4$ non soddisfano la condizione in $i = 3$.
2. `HeldKarp` restituisce un ciclo hamiltoniano per il primo grafo, come prevede il @cor:ham-dirac-again, e `nil` per il grafo di Petersen, come prevede il @thm:ham-petersen.
3. `Toughness` restituisce una frazione pari a 1 per $C_8$ e a $3/5$ per $K_{3,5}$.
:::

::: solution exr:ham-tough-kmn
Siano $X$ e $Y$ i lati, con $\lvert X \rvert = m$. Rimuovendo $X$ restano $n$ vertici isolati, quindi $t \le m/n$. Sia $S$ un insieme con $c(G - S) \ge 2$. Se entrambi i lati conservano un vertice, allora $G - S$ è un grafo bipartito completo e connesso. Quindi $S$ contiene un lato intero. Se $X \subseteq S$ e $a = \lvert S \cap Y \rvert$, allora il rapporto è $(m + a)/(n - a) \ge m/n$. Se $Y \subseteq S$ e $b = \lvert S \cap X \rvert$, allora il rapporto è $(n + b)/(m - b) \ge n/m \ge m/n$. Quindi $t(K_{m,n}) = m/n$, e $K_{m,n}$ è 1-tenace esattamente quando $m = n$.
:::

::: solution exr:ham-ore-edges
Siano $u$ e $v$ due vertici non adiacenti. Il grafo $G - u - v$ ha al più $\binom{n-2}{2}$ archi, e gli altri archi di $G$ toccano $u$ o $v$, ma non entrambi. Quindi
$$ \binom{n-1}{2} + 2 \le e(G) \le \binom{n-2}{2} + \deg(u) + \deg(v) = \binom{n-1}{2} - (n - 2) + \deg(u) + \deg(v) . $$
Questo dà $\deg(u) + \deg(v) \ge n$, e il @thm:ham-ore si applica. Il grafo $K_{n-1}$ con un vertice in più adiacente a uno dei suoi ha $\binom{n-1}{2} + 1$ archi. Ha un vertice di grado 1, quindi non è hamiltoniano.
:::

::: solution exr:ham-kmn
Se $K_{m,n}$ è hamiltoniano, allora $m = n$ per la @prop:ham-bipartite-count, e $n \ge 2$, poiché un ciclo ha almeno 3 vertici. Se è tracciabile, allora $\lvert m - n \rvert \le 1$. Viceversa, siano $X = \{x_1, \dots, x_m\}$ e $Y = \{y_1, \dots, y_n\}$. Per $m = n \ge 2$, il ciclo $x_1 y_1 x_2 y_2 \dots x_n y_n x_1$ è hamiltoniano. Per $n = m + 1$, il cammino $y_1 x_1 y_2 x_2 \dots x_m y_{m+1}$ è hamiltoniano. Per $m = n$, togli un arco dal ciclo, oppure prendi l'arco $x_1 y_1$ quando $m = n = 1$.
:::

::: solution exr:ham-petersen-path
Il cammino $u_0 u_1 u_2 u_3 u_4 v_4 v_1 v_3 v_0 v_2$ funziona: $v_4 v_1$, $v_1 v_3$, $v_3 v_0$ e $v_0 v_2$ uniscono vertici interni i cui indici differiscono di 2. Se un cammino hamiltoniano avesse estremi adiacenti, allora l'arco tra essi lo chiuderebbe in un ciclo hamiltoniano, in contraddizione con il @thm:ham-petersen.
:::

::: solution exr:ham-herschel
1. Rimuovendo il lato con 5 vertici restano 6 vertici isolati, quindi $t(G) \le 5/6$.
2. Un cammino alterna i lati. Un cammino per 11 vertici che inizia sul lato con 5 vertici usa al più 5 vertici dell'altro lato. Quindi inizia, e per lo stesso ragionamento finisce, sul lato con 6 vertici.
3. No. Il corollario richiede $\kappa \ge \alpha - 1 = 5$, e $\kappa = 3$. Il grafo è comunque tracciabile.
:::

::: solution exr:ham-degree-sequences
La seconda successione soddisfa la condizione, le altre no: $2, 2, 2, 2, 2$ in $i = 2$, poiché $d_3 = 2 < 3$; $1, 3, 3, 3, 4, 4$ in $i = 1$, poiché $d_5 = 4 < 5$; e $2, 2, 3, 4, 4, 5, 5, 5$ in $i = 2$, poiché $d_6 = 5 < 6$. Per la seconda, prendi un 5-ciclo $v_1 \dots v_5$ e un vertice $h$ adiacente a $v_1, \dots, v_4$. Il ciclo $v_5 v_1 h v_2 v_3 v_4 v_5$ è hamiltoniano. La prima successione è quella di $C_5$, che è hamiltoniano. Quindi il fallimento della condizione di Chvátal non dice niente: la condizione è sufficiente, non necessaria.
:::

::: solution exr:ham-closure-traceable
Sia $G' = G \vee K_1$, con $n + 1 \ge 3$ vertici. In $G'$, i gradi di $u$ e $v$ sono aumentati di uno, quindi la loro somma è almeno $n + 1$. Per il @thm:ham-closure, $G'$ è hamiltoniano se e solo se lo è $G' + uv$. Poiché $G' + uv = (G + uv) \vee K_1$, la @prop:ham-traceable dà l'enunciato. Sotto la condizione dell'ultima frase, tutti gli archi mancanti possono essere aggiunti, quindi $G$ è tracciabile se e solo se lo è $K_n$, e $K_n$ è tracciabile.
:::

::: solution exr:ham-posa
Verifichiamo la condizione di Chvátal. Sia $1 \le i < n/2$ con $d_i \le i$. Allora almeno $i$ vertici hanno grado al più $i$. Per la prima condizione questo è impossibile per $i < (n - 1)/2$. Quindi $i = (n - 1)/2$, e $n$ è dispari. Per la seconda condizione, al più $i$ vertici hanno grado al più $i$, quindi $d_{i+1} \ge i + 1$. Poiché $n - i = i + 1$, questa è $d_{n-i} \ge n - i$. Il @thm:ham-chvatal-degree conclude la dimostrazione.
:::

::: solution exr:ham-grinberg-mod3
I valori di $k - 2$ sono 3, 6 e 7. Supponi che $G$ abbia un ciclo hamiltoniano e poni la faccia di lunghezza 9 su un lato. Allora
$$ \sum_k (k - 2)(f'_k - f''_k) = 3 (f'_5 - f''_5) + 6 (f'_8 - f''_8) \pm 7 \equiv \pm 7 \equiv \pm 1 \pmod 3 . $$
Questo non è 0, in contraddizione con il @thm:ham-grinberg.
:::

::: solution exr:ham-petersen-minus
1. Il ciclo $u_1 u_2 u_3 u_4 v_4 v_2 v_0 v_3 v_1 u_1$ passa per tutti i vertici tranne $u_0$. Un automorfismo lo trasforma in un ciclo hamiltoniano di $G - v$ per ogni $v$. Con il @thm:ham-petersen, il grafo di Petersen è ipohamiltoniano.
2. Sia $G$ ipohamiltoniano. Non è completo, poiché $K_n$ è hamiltoniano. Per un vertice $a$, il grafo $G - a$ ha un ciclo hamiltoniano su $n - 1 \ge 3$ vertici, quindi è 2-connesso. Allora $G - a - b$ è connesso per ogni coppia di vertici $a, b$, e $G - a$ è connesso. Quindi nessun insieme di al più due vertici separa $G$, e $\kappa(G) \ge 3$.
:::

::: solution exr:ham-line-graph
Sia $T = e_1 e_2 \dots e_k$, dove $e_i$ ed $e_{i+1}$ condividono il vertice $x_i$, con indici modulo $k$. In un grafo semplice un percorso chiuso ha $k \ge 3$. Ciascun arco $f$ che non appartiene a $T$ ha un estremo su $T$, e questo estremo è un qualche $x_i$. Poni $f$ in un insieme $F_i$ per uno di tali $i$. Elenca gli archi nell'ordine $e_1, F_1, e_2, F_2, \dots, e_k, F_k$. Due archi che vengono l'uno dopo l'altro nell'elenco contengono entrambi il vertice $x_i$, per il giusto $i$, e così pure $F_k$ ed $e_1$. Quindi l'elenco è un ciclo hamiltoniano di $L(G)$. Harary e Nash-Williams dimostrarono questo criterio, insieme al suo viceversa.
:::

::: solution exr:ham-tough-bounds
Sia $S$ un insieme con $c(G - S) \ge 2$. Allora $S$ separa $G$, quindi $\lvert S \rvert \ge \kappa(G)$. Un vertice da ogni componente di $G - S$ dà un insieme indipendente, quindi $c(G - S) \le \alpha(G)$. Quindi $\lvert S \rvert / c(G - S) \ge \kappa/\alpha$. Un insieme separante di cardinalità $\kappa$ lascia almeno due componenti, quindi $t \le \kappa/2$. Per il grafo di Petersen, $3/4 \le 4/3 \le 3/2$, e nessuna delle due stime è raggiunta.
:::

::: solution exr:ham-bondy-paper
Se $G$ è hamiltoniano-connesso, lo è anche $G + uv$. Viceversa, sia $x \ne y$, e sia $G'$ il grafo $G$ con un nuovo vertice $z$ adiacente a $x$ e $y$. Un ciclo hamiltoniano di $G'$ usa entrambi gli archi in $z$, quindi $G'$ è hamiltoniano se e solo se $G$ ha un cammino hamiltoniano da $x$ a $y$. Lo stesso vale per $G' + uv = (G + uv) + z$. Il grafo $G'$ ha $n + 1$ vertici, e $\deg_{G'}(u) + \deg_{G'}(v) \ge n + 1$. Per il @thm:ham-closure, $G'$ è hamiltoniano se e solo se lo è $G' + uv$. Quindi un cammino hamiltoniano da $x$ a $y$ in $G + uv$ ne dà uno in $G$.
:::

::: solution exr:ham-chvatal-erdos-paper
Se $G$ è completo, è hamiltoniano-connesso. Altrimenti $\alpha \ge 2$ e $k = \kappa(G) \ge 3$. Sia $x \ne y$, sia $P$ un cammino di lunghezza massima da $x$ a $y$, e supponiamo che un vertice $w$ non appartenga a $P$. Ordina $P$ da $x$ a $y$, e sia $u^+$ il vertice dopo $u$.

Se $P$ ha meno di $k$ vertici, il lemma del ventaglio (@lem:kcon-fan) dà cammini da $w$ a tutti i vertici di $P$, e due dei loro estremi sono consecutivi su $P$. Altrimenti esso dà $k$ cammini $P_1, \dots, P_k$ da $w$ a $P$, con estremi $u_1, \dots, u_k$ in ordine lungo $P$. I vertici $u_1^+, \dots, u_{k-1}^+$ esistono e sono distinti. Come nella dimostrazione del @thm:ham-chvatal-erdos, ciascuno dei seguenti dà un cammino più lungo da $x$ a $y$:

1. Un qualche $u_i^+$ è un estremo $u_j$: vai da $u_i$ lungo $P_i$ fino a $w$ e lungo $P_j$ fino a $u_j$.
2. Un qualche $u_i^+$ è adiacente a $w$: vai da $u_i$ lungo $P_i$ fino a $w$ e poi a $u_i^+$.
3. Due vertici $u_i^+$ e $u_j^+$ con $i < j$ sono adiacenti. Vai da $x$ lungo $P$ fino a $u_i$, lungo $P_i$ e $P_j$ fino a $u_j$, all'indietro lungo $P$ fino a $u_i^+$, lungo l'arco a $u_j^+$, e lungo $P$ fino a $y$.

Quindi $\{w, u_1^+, \dots, u_{k-1}^+\}$ è un insieme indipendente con $k \ge \alpha + 1$ vertici, una contraddizione. Quindi $P$ è un cammino hamiltoniano.
:::

::: solution exr:ham-posa-lemma
Ogni cammino nel processo ha l'insieme dei vertici di $P$, quindi è un cammino di lunghezza massima, e tutti i vicini del suo estremo gli appartengono. Una rotazione in $x_i$ toglie l'arco tra $x_i$ e il vertice successivo, e questo vertice successivo diventa un estremo, quindi appartiene a $R$. Quindi un arco di $P$ senza estremi in $R$ resta in ogni cammino del processo.

Sia $u \in N(R)$, e supponi che $u \notin R^- \cup R^+$. Allora i vicini di $u$ su $P$ non appartengono a $R$, e $u \notin R$, quindi gli archi di $P$ incidenti in $u$ stanno in ogni cammino del processo. Sia $v \in R$ un vicino di $u$, e sia $Q$ un cammino del processo con estremo $v$. Gli archi di $Q$ incidenti in $u$ portano ai suoi vicini su $P$, che sono diversi da $v$. Quindi $u$ non è il vertice precedente a $v$ su $Q$, e possiamo ruotare $Q$ in $u$. Il nuovo estremo è il vertice successivo a $u$ su $Q$, un vicino di $u$ su $P$. Appartiene a $R$, una contraddizione.

Quindi $N(R) \subseteq R^- \cup R^+$. Ciascun vertice di $R$ ha al più un vertice prima di esso e uno dopo, e $x_k \in R$ non ne ha nessuno dopo. Quindi $\lvert R^- \cup R^+ \rvert \le \lvert R \rvert + \lvert R \rvert - 1$.
:::
