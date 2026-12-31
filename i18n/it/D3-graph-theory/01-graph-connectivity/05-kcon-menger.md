---
title: Il teorema di Menger
source: content/D3-graph-theory/01-graph-connectivity/05-kcon-menger.md
source_hash: "7e418cdd"
translator: agent
reviewed_by: ""
---

Se tra due città ci sono molti percorsi disgiunti, per separarle servono molte città. Il teorema di Menger dice il viceversa. È il teorema centrale di questo capitolo, e i teoremi di Kőnig e di Hall di D1 ne sono casi particolari.

## Cammini disgiunti

::: definition def:kcon-disjoint-paths (Cammini disgiunti)
Alcuni cammini da un vertice $x$ a un vertice $y$ sono **cammini internamente disgiunti** quando due qualsiasi di loro non condividono vertici diversi da $x$ e $y$. Per insiemi $A, B \subseteq V(G)$, un [cammino $A$-$B$]{.idx} è un cammino il cui primo vertice è il suo unico vertice in $A$ e il cui ultimo vertice è il suo unico vertice in $B$. Un insieme $X$ di vertici [separa $A$ da $B$]{.idx} quando ogni cammino $A$-$B$ ha un vertice in $X$.
:::

::: lean def:kcon-disjoint-paths
:::

Un singolo vertice di $A \cap B$ è un cammino $A$-$B$ di lunghezza 0. Una passeggiata da $A$ a $B$ contiene un cammino $A$-$B$: riducila a un cammino, poi tieni la parte dal suo ultimo vertice in $A$ al vertice successivo in $B$.

Se $G$ ha $k$ cammini $A$-$B$ disgiunti, un insieme che separa $A$ da $B$ ha un vertice diverso su ciascuno, quindi ha almeno $k$ vertici. La @fig:kcon-menger mostra un caso in cui entrambi i numeri valgono 3.

::: figure fig:kcon-menger {fig=d3-kcon-menger width=0.85}
Tre cammini internamente disgiunti da $s$ a $t$, e l'insieme $\{x_1, x_2, x_3\}$ (i cerchietti vuoti) che separa $s$ da $t$.
:::

## Il teorema

::: theorem thm:kcon-menger (Teorema di Menger) {lean="none: Menger's theorem is not in Mathlib; the proof is long"}
1. Per ogni grafo $G$ e per tutti gli insiemi $A, B \subseteq V(G)$, la cardinalità minima di un insieme che separa $A$ da $B$ è uguale al numero massimo di cammini $A$-$B$ disgiunti.
2. Per due vertici $x$ e $y$ non adiacenti, la cardinalità minima di un insieme di vertici che separa $x$ da $y$ è uguale al numero massimo di cammini internamente disgiunti da $x$ a $y$.
:::

La dimostrazione che segue, per la prima parte, è di Göring [@goring2000]. Usa l'induzione sul numero degli archi e la contrazione della Sezione 4. Per un arco $e = xy$, sia $A' = A$ se $A$ evita $x$ e $y$, e altrimenti sia $A'$ l'insieme $A \setminus \{x, y\}$ con $v_e$ aggiunto. Definisci $B'$ nello stesso modo.

::: proof
Sia $k$ la cardinalità minima di un insieme che separa $A$ da $B$. Mostriamo che $G$ ha $k$ cammini $A$-$B$ disgiunti, per induzione sul numero di archi. Se $G$ non ha archi, i cammini $A$-$B$ sono i singoli vertici di $A \cap B$. Allora $A \cap B$ separa $A$ da $B$, quindi $k = \lvert A \cap B \rvert$, e questi vertici sono $k$ cammini disgiunti.

Sia $e = xy$ un arco e supponi che $G$ non abbia $k$ cammini $A$-$B$ disgiunti. Allora nemmeno $G/e$ ha $k$ cammini $A'$-$B'$ disgiunti. Infatti al più uno di essi passerebbe per $v_e$, e diventerebbero passeggiate disgiunte di $G$ che contengono cammini $A$-$B$. Per induzione, un insieme $Y$ di meno di $k$ vertici separa $A'$ da $B'$ in $G/e$. Se $v_e \notin Y$, allora $Y$ separa $A$ da $B$ in $G$, poiché l'immagine di un cammino $A$-$B$ in $G/e$ contiene un cammino $A'$-$B'$. Ciò contraddice la scelta di $k$. Quindi $v_e \in Y$, e l'insieme $X = (Y \setminus \{v_e\}) \cup \{x, y\}$ separa $A$ da $B$ in $G$, con $\lvert X \rvert = \lvert Y \rvert + 1 \le k$. Quindi $\lvert X \rvert = k$.

Ora considera $G - e$. Sia $S$ un insieme che separa $A$ da $X$ in $G - e$. Un cammino $A$-$B$ $P$ di $G$ incontra $X$; la sua parte fino al primo vertice di $X$ non usa $e$, poiché entrambi gli estremi di $e$ stanno in $X$. Questa parte è un cammino $A$-$X$ di $G - e$, quindi incontra $S$. Quindi $S$ separa $A$ da $B$ in $G$, e $\lvert S \rvert \ge k$. Per induzione $G - e$ ha $k$ cammini $A$-$X$ disgiunti, e nello stesso modo $k$ cammini $X$-$B$ disgiunti. In ogni vertice di $X$ finisce uno dei primi cammini e comincia uno dei secondi.

Un cammino $A$-$X$ $P$ e un cammino $X$-$B$ $Q$ non condividono alcun vertice $u$ esterno a $X$. Altrimenti $P$ fino a $u$, poi $Q$ da $u$, sarebbe una passeggiata da $A$ a $B$ che evita $X$. Quindi il cammino $P$ che termina in $x \in X$ e il cammino $Q$ che inizia in $x$ si incontrano solo in $x$, e insieme formano un cammino da $A$ a $B$. I $k$ cammini così formati sono disgiunti, e ciascuno contiene un cammino $A$-$B$. Ciò contraddice la nostra ipotesi.

Per la seconda parte, applica la prima parte a $G - \{x, y\}$ con $A = N(x)$ e $B = N(y)$. La parte interna di un cammino da $x$ a $y$ è una passeggiata da $A$ a $B$, e un cammino $A$-$B$ diventa un cammino da $x$ a $y$ se si aggiungono $x$ e $y$. Quindi gli insiemi separanti e i cammini disgiunti si corrispondono nei due grafi.
:::

## Le forme globali

La [[edge-connectivity|connettività per archi]] ha la sua forma del teorema. Due cammini sono [disgiunti sugli archi]{.idx} quando non condividono alcun arco.

::: theorem thm:kcon-menger-edge (Teorema di Menger per gli archi) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
Per due vertici distinti $x$ e $y$ di un grafo, il numero minimo di archi da togliere per non lasciare nessun cammino da $x$ a $y$ è uguale al numero massimo di cammini disgiunti sugli archi da $x$ a $y$.
:::

La Sezione 6 lo dimostra, e l'@exr:kcon-line-graph lo ricava dal @thm:kcon-menger. Con le due forme locali, Whitney trasformò la $k$-connettività in un enunciato sui cammini [@whitney1932].

::: lemma lem:kcon-delete-edge (Togliere un arco)
Se $G$ è $k$-connesso con $k \ge 1$ ed $e$ è un arco, allora $G - e$ è $(k - 1)$-connesso.
:::

::: proof
Supponi che $S$ abbia al più $k - 2$ vertici e che $G - e - S$ sia disconnesso. Poiché $G - S$ è connesso, $e = xy$ è un ponte di $G - S$, e $G - S - e$ ha due componenti $X \ni x$ e $Y \ni y$. Hanno in totale $n - \lvert S \rvert \ge 3$ vertici, quindi una di esse, diciamo $X$, ha un vertice diverso da $x$. Allora $G - (S \cup \{x\})$ è disconnesso, mentre $S \cup \{x\}$ ha meno di $k$ vertici. Questo è impossibile.
:::

::: lean lem:kcon-delete-edge
:::

::: theorem thm:kcon-whitney-k-connected (Teorema di Whitney) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
Sia $G$ un grafo con almeno due vertici.

1. $G$ è $k$-connesso se e solo se ogni coppia di vertici è unita da $k$ cammini internamente disgiunti.
2. $G$ è $k$-connesso per archi se e solo se ogni coppia di vertici è unita da $k$ cammini disgiunti sugli archi.
:::

::: proof
1. Supponi che ogni coppia di vertici sia unita da $k$ cammini internamente disgiunti. Allora $G$ ha almeno $k + 1$ vertici, poiché al più uno di questi cammini non ha vertici interni. Un insieme $S$ di meno di $k$ vertici non tocca almeno uno dei $k$ cammini tra due vertici esterni a $S$, quindi $G - S$ è connesso. Viceversa, sia $G$ $k$-connesso e $x \ne y$. Se $x$ e $y$ non sono adiacenti, ogni insieme che li separa ha almeno $k$ vertici, e il @thm:kcon-menger dà $k$ cammini. Se $xy$ è un arco, $G - xy$ è $(k - 1)$-connesso per il @lem:kcon-delete-edge, quindi ha $k - 1$ cammini internamente disgiunti da $x$ a $y$ per il primo caso. L'arco $xy$ è il $k$-esimo cammino.
2. Un insieme di meno di $k$ archi non tocca almeno uno di $k$ cammini disgiunti sugli archi. Viceversa, se $G$ è $k$-connesso per archi, nessun insieme di meno di $k$ archi lascia $x$ senza un cammino verso $y$, e il @thm:kcon-menger-edge dà $k$ cammini disgiunti sugli archi.
:::

::: example
Il [[petersen-graph|grafo di Petersen]] è 3-connesso. Numeralo come nella @fig:kcon-ears, con il ciclo esterno $0, \dots, 4$, i raggi $i\,(i+5)$ e gli archi interni $5\,7$, $7\,9$, $9\,6$, $6\,8$, $8\,5$. A meno delle applicazioni $i \mapsto i + 1$ e $i \mapsto -i$ modulo 5, applicate a $i$ e a $5 + i$, ogni coppia di vertici non adiacenti è una tra $\{0, 2\}$, $\{5, 6\}$, $\{0, 6\}$ e $\{0, 7\}$. Ognuna di queste coppie è unita da tre cammini internamente disgiunti: $0\,1\,2$, $0\,4\,3\,2$, $0\,5\,7\,2$; $5\,8\,6$, $5\,0\,1\,6$, $5\,7\,9\,6$; $0\,1\,6$, $0\,5\,8\,6$, $0\,4\,9\,6$; $0\,5\,7$, $0\,1\,2\,7$, $0\,4\,9\,7$. Quindi $\kappa = 3$ per il @thm:kcon-whitney-k-connected.
:::

## Ventagli e cicli

::: lemma lem:kcon-expansion (Lemma di espansione)
Se $G$ è $k$-connesso e $G'$ si ottiene da $G$ aggiungendo un nuovo vertice $y$ adiacente ad almeno $k$ vertici di $G$, allora $G'$ è $k$-connesso.
:::

::: proof
Sia $S$ un insieme con meno di $k$ vertici. Se $y \in S$, allora $G' - S = G - (S \setminus \{y\})$ è connesso. Se $y \notin S$, allora $G - S$ è connesso e $y$ ha un vicino esterno a $S$. Inoltre $G'$ ha più di $k + 1$ vertici.
:::

::: lean lem:kcon-expansion
:::

::: lemma lem:kcon-fan (Lemma del ventaglio) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
Sia $G$ un grafo $k$-connesso, $x$ un vertice e $U$ un insieme di almeno $k$ vertici che non contiene $x$. Allora $G$ ha $k$ cammini da $x$ a $U$ che condividono solo $x$ e che incontrano $U$ solo nei loro vertici finali.
:::

::: proof
Aggiungi un vertice $y$ adiacente a tutti i vertici di $U$. Il nuovo grafo è $k$-connesso per il @lem:kcon-expansion, e $x$ e $y$ non sono adiacenti, quindi il @thm:kcon-menger dà $k$ cammini internamente disgiunti da $x$ a $y$. Togli $y$ da ciascuno e taglia ogni cammino al suo primo vertice in $U$.
:::

Un insieme di cammini così è un [ventaglio]{.idx} da $x$ a $U$. La @fig:kcon-fan ne mostra uno in un grafo 4-connesso.

::: figure fig:kcon-fan {fig=d3-kcon-fan width=0.5}
Un ventaglio da $x = 0$ a $U = \{4, 5, 6, 7\}$ nel grafo 4-connesso con dieci vertici in cui ogni vertice è adiacente ai due vertici più vicini da ogni parte. I quattro cammini $0\,2\,4$, $0\,1\,3\,5$, $0\,8\,6$ e $0\,9\,7$ condividono solo $0$.
:::

::: corollary cor:kcon-two-paths (Cammini tra due insiemi) {lean="none: rests on Menger's theorem, which is not in Mathlib"}
Se $G$ è $k$-connesso e $A, B \subseteq V(G)$ hanno ciascuno almeno $k$ vertici, allora $G$ ha $k$ cammini $A$-$B$ disgiunti.
:::

::: proof
Sia $X$ un insieme con meno di $k$ vertici. Allora $G - X$ è connesso, e contiene un vertice di $A$ e un vertice di $B$, quindi ha un cammino $A$-$B$. Perciò nessun insieme $X$ così separa $A$ da $B$, e il @thm:kcon-menger dà $k$ cammini.
:::

Dirac estese il @thm:kcon-whitney-two-connected da due vertici a $k$ [@dirac1960].

::: proposition prop:kcon-dirac-cycle (Teorema di Dirac sui cicli) {lean="none: rests on Menger's theorem and the fan lemma"}
Sia $k \ge 2$. In un grafo $k$-connesso, $k$ vertici qualsiasi stanno su un ciclo comune.
:::

::: proof
Usiamo l'induzione su $k$; il caso $k = 2$ è il @thm:kcon-whitney-two-connected. Sia $k \ge 3$, sia $S$ un insieme di $k$ vertici e $x \in S$. Il grafo è $(k - 1)$-connesso, quindi un ciclo $C$ contiene $S \setminus \{x\}$. Se $x \in C$ abbiamo finito.

Supponi che $x \notin C$ e che $C$ abbia almeno $k$ vertici. Per il @lem:kcon-fan esistono $k$ cammini da $x$ a $V(C)$ che condividono solo $x$ e incontrano $C$ solo nei loro estremi $u_1, \dots, u_k$, numerati nel loro ordine lungo $C$. Questi estremi dividono $C$ in $k$ archi, e solo $k - 1$ vertici di $S$ stanno su $C$, quindi almeno uno di questi archi di ciclo non contiene vertici di $S$ al suo interno. Sostituiscilo con i due cammini del ventaglio dai suoi estremi a $x$. Il nuovo ciclo contiene $S$.

Se $C$ ha meno di $k$ vertici, allora $V(C) = S \setminus \{x\}$. Prendi un ventaglio di $k - 1$ cammini da $x$ a $V(C)$, per il @lem:kcon-fan con $k - 1$. Due degli estremi sono vicini su $C$; sostituisci l'arco tra loro con i due cammini del ventaglio.
:::

::: check chk:kcon-menger
1. Trova tre cammini internamente disgiunti tra due angoli opposti del cubo $Q_3$.
2. Perché $x$ e $y$ devono essere non adiacenti nella seconda parte del @thm:kcon-menger?
3. Nella @fig:kcon-fan, trova un ventaglio da $0$ a $\{3, 4, 5, 6\}$.
:::
