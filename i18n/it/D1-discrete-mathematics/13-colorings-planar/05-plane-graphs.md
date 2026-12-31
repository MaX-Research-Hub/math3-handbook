---
title: Grafi piani e formula di Eulero
source: content/D1-discrete-mathematics/13-colorings-planar/05-plane-graphs.md
source_hash: "4630e1e6"
translator: agent
reviewed_by: ""
---

Metti una capitale in ogni stato di una carta e disegna ogni arco del grafo come una strada da una capitale all'altra attraverso il confine comune. Le strade in stati diversi non si incontrano mai, quindi il grafo è disegnato nel piano senza intersezioni. I grafi che si possono disegnare in questo modo sono i grafi planari.

## Disegni

Per mantenere semplice la geometria disegniamo gli archi come spezzate. Una spezzata è una curva formata da un numero finito di segmenti, uniti per gli estremi, che non interseca sé stessa.

::: definition def:plane-graph (Grafo piano)
Un disegno di un grafo $G$ nel piano associa a ogni vertice un punto, con punti distinti per vertici distinti. Disegna ogni arco $uv$ come una spezzata dal punto di $u$ al punto di $v$. Due spezzate possono incontrarsi solo in un estremo comune, e una spezzata non passa per alcun vertice diverso dai suoi due estremi. Un **grafo piano** è un grafo insieme a un disegno di questo tipo. Un grafo è un **grafo planare** se ammette un disegno nel piano.
:::

::: lean def:plane-graph
:::

Un grafo planare ha molti disegni, e un grafo piano è uno di essi. Il grafo della @fig:map-coloring è planare, come mostra il riquadro (b). Il grafo completo $K_4$ è planare: disegna un triangolo e metti il quarto vertice all'interno, unito ai tre vertici.

## Facce

Togli dal piano i punti e le spezzate di un disegno. Ciò che resta si scompone in regioni: due punti appartengono alla stessa regione quando una spezzata li unisce senza incontrare il disegno.

::: definition def:face (Faccia)
Le **facce** di un grafo piano sono le regioni in cui il suo disegno suddivide il resto del piano. Esattamente una faccia è illimitata: è la faccia esterna. La lunghezza di una faccia è il numero di archi sul suo bordo, dove un arco conta due volte se la faccia si trova su entrambi i suoi lati.
:::

::: lean def:face
:::

La @fig:plane-graph-faces mostra un grafo piano con le sue quattro facce.

::: figure fig:plane-graph-faces {fig=d1-plane-graph-faces width=0.55}
Un grafo piano con $v = 7$ vertici, $e = 9$ archi e $f = 4$ facce $f_1, \dots, f_4$; la faccia $f_4$ è la faccia esterna. Le facce $f_1$ e $f_3$ hanno lunghezza 3. La faccia $f_2$ ha lunghezza 5, poiché l'arco da 3 a 6 è interno alla faccia e conta due volte. La faccia esterna ha lunghezza 7, poiché l'arco da 1 a 5 conta due volte.
:::

Ogni arco ha due lati, e ogni lato appartiene a esattamente una faccia, quindi le lunghezze delle facce hanno somma $2e$, un lemma delle strette di mano per le facce. Nella figura, $3 + 5 + 3 + 7 = 18 = 2 \cdot 9$.

Ci serve un fatto dalla geometria del piano. Un poligono chiuso è una curva chiusa formata da un numero finito di segmenti che non interseca sé stessa.

::: theorem thm:col-jordan (Teorema della curva di Jordan per i poligoni) {lean="none: Mathlib has no Jordan curve theorem, not even for polygons; the elementary proof is long"}
Un poligono chiuso suddivide il resto del piano in esattamente due regioni, un interno limitato e un esterno illimitato. Ogni spezzata da un punto interno a un punto esterno incontra il poligono.
:::

La dimostrazione per i poligoni è elementare ma lunga; vedi [@diestel2017, Sezione 4.1]. In un grafo piano un ciclo è disegnato come un poligono chiuso, quindi i due lati di un arco su un ciclo appartengono a facce diverse, una dentro il ciclo e una fuori.

## Formula di Eulero

Il numero di vertici, archi e facce di un solido convesso soddisfa $v - e + f = 2$; un cubo ha $8 - 12 + 6 = 2$. Lo stesso vale per ogni grafo piano connesso. Nella figura precedente, $7 - 9 + 4 = 2$.

::: theorem thm:euler-formula (Formula di Eulero) {lean="none: rests on thm:col-jordan for the faces of a drawing"}
Sia $G$ un grafo piano connesso con $v$ vertici, $e$ archi e $f$ facce. Allora
$$ v - e + f = 2 . $$ {#eq:col-euler}
:::

::: proof
Procediamo per induzione su $e$. Se $e = 0$, allora $G$ è un singolo vertice, poiché è connesso. Il suo disegno è un punto, il resto del piano è una faccia, e $1 - 0 + 1 = 2$.

Sia $e \ge 1$ e supponi che la formula valga per i grafi piani connessi con meno archi. Ci sono due casi, mostrati nella @fig:euler-formula-steps.

Supponi prima che $G$ abbia un ciclo, e sia $xy$ un suo arco. Per il @thm:col-jordan le facce sui due lati di $xy$ sono diverse, una dentro il ciclo e una fuori. Togli la spezzata di $xy$. Il grafo $G - xy$ è ancora connesso, poiché $x$ e $y$ sono ancora uniti dal resto del ciclo. Le due facce accanto alla spezzata diventano un'unica regione, perché i punti vicini alla spezzata sui suoi due lati possono ora essere uniti. Le altre facce non cambiano. Quindi $G - xy$ ha $v$ vertici, $e - 1$ archi e $f - 1$ facce, e per induzione $v - (e - 1) + (f - 1) = 2$. Questa è l'@eq:col-euler per $G$.

Supponi poi che $G$ non abbia cicli. Allora $G$ è un albero, e poiché $e \ge 1$ ha una foglia $x$ per la @prop:tree-two-leaves. Sia $xy$ l'arco che esce da $x$. La stessa faccia si trova su entrambi i lati della spezzata di $xy$, perché un breve tragitto attorno all'estremo libero $x$ unisce i suoi due lati. Togli $x$ e la sua spezzata. Il grafo $G - x$ è connesso, e le facce non cambiano. Quindi $G - x$ ha $v - 1$ vertici, $e - 1$ archi e $f$ facce, e per induzione $(v - 1) - (e - 1) + f = 2$, che è di nuovo l'@eq:col-euler.
:::

::: figure fig:euler-formula-steps {fig=d1-euler-formula-steps width=1.0}
I due passi della dimostrazione della formula di Eulero. (a) L'arco tratteggiato sta su un ciclo, quindi le facce sui suoi due lati sono diverse. (b) Senza quell'arco le due facce diventano una: sia il numero di archi sia quello di facce diminuiscono di 1. (c) In un albero c'è una sola faccia; togliendo una foglia e il suo arco tratteggiato, $v$ ed $e$ diminuiscono ciascuno di 1.
:::

Quindi il numero di facce non dipende dal disegno: ogni disegno di un grafo planare connesso ha $f = 2 - v + e$ facce.

::: example ex:col-euler-examples (La formula di Eulero in alcuni esempi)
1. Un albero con $v$ vertici ha $e = v - 1$ archi e una faccia: $v - (v - 1) + 1 = 2$.
2. Il ciclo $C_n$ disegnato come poligono ha due facce, quella interna e quella esterna: $n - n + 2 = 2$.
3. Il disegno di $K_4$ come triangolo con un vertice interno ha 4 facce, ciascuna di lunghezza 3: $4 - 6 + 4 = 2$.
:::

::: pitfall pit:col-euler-connected (La formula di Eulero richiede un grafo connesso)
Disegna due triangoli affiancati. Il disegno ha $v = 6$, $e = 6$ e $f = 3$ facce: le due interne e una esterna. Allora $v - e + f = 3$, non 2. La dimostrazione usa il fatto che il grafo è connesso. Per un grafo piano con $k$ componenti la formula giusta è $v - e + f = 1 + k$, come mostra l'@exr:col-euler-components.
:::

::: check chk:col-plane
1. Un grafo piano connesso ha 10 vertici e 15 archi. Quante facce ha?
2. Un grafo piano ha facce di lunghezza 3, 4, 4 e 5. Quanti archi ha?
3. Un grafo piano connesso può avere 5 vertici, 4 archi e 2 facce?
:::
