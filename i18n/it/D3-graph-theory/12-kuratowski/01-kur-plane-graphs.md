---
title: Richiami sui grafi piani
source: content/D3-graph-theory/12-kuratowski/01-kur-plane-graphs.md
source_hash: "fa6b4de6"
translator: agent
reviewed_by: ""
---

In D1 abbiamo disegnato gli archi dei grafi come spezzate (@def:plane-graph), e un disegno suddivide il resto del piano in facce (@def:face). Un grafo planare è un grafo insieme a un disegno di questo tipo. Questa sezione aggiunge il duale di un grafo planare e le triangolazioni planari.

## Fatti dalla topologia del piano

Le dimostrazioni di questo capitolo usano il teorema della curva di Jordan (@thm:col-jordan) e altri tre fatti sui disegni. Li enunciamo senza le dimostrazioni, che sono lunghe; vedi [@diestel2017, Capitolo 4].

::: theorem thm:kur-plane-facts (Fatti sui disegni) {lean="none: needs the topology of plane drawings, such as the Jordan curve theorem, which Mathlib does not have"}
Sia $G$ un grafo piano.

1. Un arco di $G$ che appartiene a un ciclo ha due facce diverse sui suoi due lati. Un ponte ha la stessa faccia su entrambi i lati.
2. Sia $F$ una faccia il cui bordo è un ciclo $C$, e sia $P$ un cammino da $a$ a $b$ con $a, b \in C$, disegnato in $F$ tranne per gli estremi. Allora $P$ divide $F$ in due facce. I loro bordi sono i due cicli che $P$ forma con i due cammini di $C$ da $a$ a $b$.
3. Per ogni faccia $F$ di $G$ esiste un disegno di $G$ la cui faccia esterna ha lo stesso bordo di $F$.
:::

Il fatto 1 è in D1. Il fatto 2 segue dal teorema della curva di Jordan. Per il fatto 3, porta il piano su una sfera in modo che ogni punto del piano vada in un punto della sfera diverso dal polo nord. Ruota la sfera finché un punto di $F$ arriva al polo nord, e riporta la sfera sul piano. La faccia $F$ contiene ora tutti i punti lontani dall'origine, quindi è la faccia esterna. Con questa applicazione le rette diventano circonferenze, quindi gli archi del grafo sono ora formati da archi di circonferenza, e sostituiamo ciascuno di questi con una spezzata vicina.

::: proposition prop:kur-face-cycles (Facce dei grafi 2-connessi) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
In un grafo piano 2-connesso il bordo di ogni faccia è un ciclo.
:::

::: proof
Per il @thm:kcon-whitney-two-connected il grafo $G$ ha una decomposizione in orecchie $G_0 \subseteq G_1 \subseteq \dots \subseteq G_k = G$, dove $G_0$ è un ciclo e ogni $G_{i+1}$ aggiunge un cammino $P$ i cui estremi appartengono a $G_i$. Disegniamo ogni $G_i$ come parte del disegno di $G$, e procediamo per induzione su $i$. Il disegno del ciclo $G_0$ ha due facce, entrambe delimitate da $G_0$, per il teorema della curva di Jordan. I punti interni di $P$ non incontrano $G_i$, quindi appartengono a una faccia $F$ di $G_i$, il cui bordo è un ciclo $C$ per induzione. Per il fatto 2, $P$ divide $F$ in due facce delimitate da cicli. Le altre facce di $G_i$ restano facce di $G_{i+1}$.
:::

## Il duale di un grafo piano

Colora i paesi di una carta geografica, con colori diversi per i paesi che condividono un confine. Questa è una colorazione delle facce di un grafo piano, e diventa una colorazione dei vertici quando si passa al duale. I duali possono avere lacci e archi multipli, quindi sono [[multigraph|multigrafi]].

::: definition def:kur-dual (Grafo duale) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
Sia $G$ un grafo piano connesso. Il suo **grafo duale** $G^{*}$ è il multigrafo piano con un vertice $f^{*}$ in ogni faccia $f$ di $G$. Per ogni arco $e$ di $G$ ha un arco $e^{*}$ che unisce i vertici delle due facce sui due lati di $e$. La spezzata di $e^{*}$ attraversa la spezzata di $e$ una volta e non incontra nessun'altra parte del disegno di $G$.
:::

Se $e$ è un ponte, entrambi i lati di $e$ appartengono a una sola faccia per il fatto 1, e $e^{*}$ è un laccio. Se due facce condividono due archi, il duale ha due archi tra i loro vertici. La @fig:kur-dual mostra un grafo piano e il suo duale.

::: figure fig:kur-dual {fig=d3-kur-dual width=0.55}
Un grafo piano $G$ (punti, archi pieni) con 5 vertici, 6 archi e 3 facce, e il suo duale $G^{*}$ (cerchi, archi tratteggiati). Il ponte di $G$ nel vertice di grado 1 dà un laccio di $G^{*}$. La faccia esterna condivide due archi con ciascuno dei due triangoli, quindi $G^{*}$ ha due archi dal vertice esterno a ciascun altro vertice.
:::

::: proposition prop:kur-dual-faces (Conteggi per il duale) {lean="none: needs the faces of plane drawings and Euler's formula"}
Sia $G$ un grafo piano connesso con $n$ vertici, $m$ archi e $f$ facce. Allora $G^{*}$ è connesso e ha $f$ vertici, $m$ archi e $n$ facce. Il grado di $f^{*}$ in $G^{*}$ è la lunghezza della faccia $f$.
:::

::: proof
I numeri dei vertici e degli archi seguono dalla costruzione. Due facce qualsiasi di $G$ sono unite da una curva che evita i vertici di $G$ e attraversa gli archi uno alla volta. Ogni attraversamento di un arco $e$ è un passo lungo $e^{*}$, quindi $G^{*}$ è connesso. La formula di Eulero vale per i multigrafi piani con la stessa dimostrazione del @thm:euler-formula, quindi $G^{*}$ ha $2 - f + m$ facce, e questo è $n$ per la formula di Eulero per $G$. La faccia $f$ ha lunghezza $\ell$ quando ha sul bordo $\ell$ lati di archi, dove un ponte interno a $f$ conta due volte. Ogni lato dà un estremo di un arco in $f^{*}$, quindi $f^{*}$ ha grado $\ell$, dove un laccio conta due volte.
:::

Infatti ogni faccia di $G^{*}$ contiene esattamente un vertice di $G$, e $(G^{*})^{*}$ è di nuovo $G$; l'@exr:kur-dual-dual chiede di dimostrarlo. Una colorazione delle facce di $G$ in cui facce con un arco comune ricevono colori diversi è una colorazione dei vertici di $G^{*}$. Quindi il teorema dei quattro colori per le carte è il teorema dei quattro colori per i grafi planari, applicato ai duali.

## Triangolazioni

Un grafo piano con molti archi ha facce corte. Nel caso estremo ci sono solo triangoli.

::: definition def:kur-triangulation (Triangolazione piana) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
Una **triangolazione piana** è un grafo piano con almeno tre vertici in cui il bordo di ogni faccia è un triangolo. Un grafo planare è un **grafo planare massimale** se l'aggiunta di qualsiasi nuovo arco dà un grafo che non è planare.
:::

Il grafo $K_4$ disegnato come un triangolo con un vertice interno è una triangolazione piana, e lo sono l'ottaedro e l'icosaedro della @fig:platonic-graphs. Nel Capitolo 7 abbiamo usato le quasi-triangolazioni (@def:lcol-near-triangulation), in cui la faccia esterna può essere più lunga.

::: proposition prop:kur-triangulation-edges (Triangolazioni) {lean="none: needs the faces of plane drawings and Euler's formula"}
Sia $n \ge 3$.

1. Una triangolazione piana con $n$ vertici ha $3n - 6$ archi e $2n - 4$ facce.
2. Un grafo planare con $n$ vertici è planare massimale se e solo se ha $3n - 6$ archi. Allora ognuno dei suoi disegni è una triangolazione piana.
3. Ogni grafo planare con $n$ vertici è un sottografo ricoprente di un grafo planare massimale.
4. Una triangolazione piana con $n \ge 4$ vertici è 3-connessa.
:::

::: proof
1. Una faccia il cui bordo è un triangolo tocca una sola componente, quindi una triangolazione piana è connessa. Ogni faccia ha lunghezza 3, quindi $3f = 2m$. La formula di Eulero $n - m + f = 2$ dà allora $m = 3n - 6$ e $f = 2n - 4$.

2. Un grafo con $3n - 6$ archi è planare massimale, poiché un arco in più viola l'@eq:col-planar-edges. Viceversa, sia $G$ planare massimale e disegnalo. Se una faccia non è delimitata da un triangolo, al suo interno c'è posto per un nuovo arco [@diestel2017, Sezione 4.2], il che contraddice la massimalità. Quindi il disegno è una triangolazione, e ha $3n - 6$ archi per la parte 1.

3. Aggiungi archi al grafo planare finché resta planare. Il processo si arresta, e termina con un grafo planare massimale.

4. Sia $T$ una triangolazione piana e $x$ un vertice. Le facce in $x$ sono triangoli $x u_1 u_2, x u_2 u_3, \dots, x u_d u_1$, dove $u_1, \dots, u_d$ sono i vicini di $x$ nel loro ordine attorno a $x$. Quindi i vicini di $x$ appartengono a un ciclo $L_x$ di $T - x$, il [link]{.idx} di $x$. Se $d = 2$, entrambe le facce in $x$ sono delimitate dal triangolo $x u_1 u_2$, quindi questo triangolo è tutto $T$, in contraddizione con $n \ge 4$. Quindi $d \ge 3$.

Primo, $T - x$ è connesso. Ogni componente di $T - x$ contiene un vicino di $x$, e tutti i vicini di $x$ appartengono al grafo connesso $L_x$. Quindi $T$ è 2-connesso. Poi, sia $y \ne x$. Ogni componente di $T - \{x, y\}$ contiene un vicino di $x$, altrimenti $\{y\}$ lo separerebbe da $x$, contro la 2-connessione. I vicini di $x$ diversi da $y$ appartengono a $L_x - y$, che è un cammino o un ciclo e quindi è connesso. Quindi $T - \{x, y\}$ è connesso, e $T$ è 3-connesso.
:::

Grazie alle parti 3 e 4, nel Capitolo 7 e nel Capitolo 6 abbiamo potuto aggiungere archi a un grafo piano finché non diventava una triangolazione. Il duale di una triangolazione con $n \ge 4$ vertici è cubico, poiché ogni faccia ha lunghezza 3, e non ha ponti, poiché $T$ non ha lacci (@exr:kur-dual-loops).

::: check chk:kur-plane-graphs
1. Una triangolazione piana ha 12 vertici. Quanti archi e facce ha?
2. Disegna il duale del grafo piano $C_5$. Quale multigrafo è?
3. Il cubo $Q_3$ ha 8 vertici e 12 archi. È planare massimale?
:::
