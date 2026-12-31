---
title: Grafi non planari
source: content/D1-discrete-mathematics/13-colorings-planar/06-nonplanar-graphs.md
source_hash: "eb0cc6ce"
translator: agent
reviewed_by: ""
---

Tre case devono essere collegate ciascuna a tre servizi: acqua, gas ed energia. Si possono tracciare nel piano le nove linee senza intersezioni? Il grafo di questo rompicapo è il grafo bipartito completo $K_{3,3}$, e ogni tentativo produce un incrocio, come nella @fig:k5-k33. Per dimostrare che nessun tentativo può riuscire usiamo la formula di Eulero.

::: figure fig:k5-k33 {fig=d1-k5-k33 width=0.9}
Disegni di $K_5$ e $K_{3,3}$ con un incrocio ciascuno, cerchiato. (a) $K_5$: un triangolo con un vertice dentro e uno fuori; un arco passa attorno all'esterno, e un altro deve comunque attraversare un lato del triangolo. (b) $K_{3,3}$: un esagono i cui vertici si alternano fra i due lati, con una diagonale lunga all'interno, una attorno all'esterno, e la terza che attraversa quella interna.
:::

## I grafi planari hanno pochi archi

::: proposition prop:planar-edge-bound (I grafi planari hanno pochi archi) {lean="none: rests on Euler's formula and the handshake for faces"}
Sia $G$ un grafo planare connesso con $v \ge 3$ vertici ed $e$ archi. Allora
$$ e \le 3v - 6 . $$ {#eq:col-planar-edges}
Se $G$ non ha triangoli, allora $e \le 2v - 4$.
:::

::: proof
Disegna $G$ nel piano e sia $f$ il numero di facce. Ogni faccia ha lunghezza almeno 3. Una faccia di lunghezza 1 o 2 sarebbe delimitata da un laccio o da due archi con gli stessi estremi, e un grafo semplice non ha né l'uno né gli altri. L'unico caso restante è un grafo formato da un singolo arco, con soli 2 vertici. Le lunghezze delle facce hanno somma $2e$, quindi $3f \le 2e$. Per il @thm:euler-formula, $f = 2 - v + e$, quindi $3(2 - v + e) \le 2e$, da cui $e \le 3v - 6$.

Se $G$ non ha triangoli, una faccia di lunghezza 3 sarebbe delimitata da un ciclo di lunghezza 3, cioè un triangolo. Quindi ogni faccia ha lunghezza almeno 4, e $4f \le 2e$. Con $f = 2 - v + e$ ottieni $4(2 - v + e) \le 2e$, cioè $e \le 2v - 4$.
:::

L'uguaglianza vale per i grafi planari in cui ogni faccia è un triangolo, come $K_4$ con $6 = 3 \cdot 4 - 6$ archi, e l'ottaedro e l'icosaedro della @fig:platonic-graphs.

::: corollary cor:col-k5-k33 ($K_5$ e $K_{3,3}$ non sono planari) {lean="none: rests on prop:planar-edge-bound"}
Il grafo completo $K_5$ e il grafo bipartito completo $K_{3,3}$ non sono planari.
:::

::: proof
Il grafo $K_5$ è connesso con $v = 5$ ed $e = 10$. Ma $3v - 6 = 9 < 10$, quindi l'@eq:col-planar-edges non vale, e $K_5$ non è planare. Il grafo $K_{3,3}$ è connesso con $v = 6$ ed $e = 9$, e non ha triangoli, poiché è bipartito e un triangolo è un ciclo di lunghezza dispari. Ma $2v - 4 = 8 < 9$, quindi $K_{3,3}$ non è planare.
:::

::: pitfall pit:col-edge-bound-one-way (La stima degli archi non è un test di planarità)
La @prop:planar-edge-bound non afferma che un grafo con pochi archi sia planare: $K_{3,3}$ ha $9 \le 3 \cdot 6 - 6$ archi e non è planare. La stima può solo dimostrare che un grafo non è planare; per dimostrare che è planare serve un disegno.
:::

## Un vertice di grado piccolo

::: corollary cor:col-degree-five (Un vertice di grado al più cinque) {lean="none: rests on prop:planar-edge-bound"}
Ogni grafo planare con almeno un vertice ha un vertice di grado al più 5.
:::

::: proof
Sia $H$ una componente connessa del grafo. Se $H$ ha al più 6 vertici, ogni vertice di $H$ ha grado al più 5. Altrimenti $H$ è un grafo planare connesso con $v \ge 7$ vertici e, per l'@eq:col-planar-edges, al più $3v - 6$ archi. Per il @thm:handshake i gradi in $H$ hanno somma $2e \le 6v - 12 < 6v$. Quindi il grado medio in $H$ è minore di 6, e qualche vertice ha grado al più 5.
:::

## Il teorema di Kuratowski

Ogni sottografo di un grafo planare è planare, poiché un disegno del grafo contiene un disegno del sottografo. Una suddivisione di un grafo $H$ sostituisce gli archi di $H$ con cammini i cui vertici interni sono nuovi e distinti. Un disegno di una suddivisione dà un disegno di $H$: si legge ogni cammino come un singolo arco. Quindi un grafo che contiene $K_5$ o $K_{3,3}$, o una suddivisione di uno di essi, non è planare. Nel 1930 K. Kuratowski dimostrò che questi sono gli unici ostacoli [@kuratowski1930].

::: theorem thm:col-kuratowski (Teorema di Kuratowski) {lean="none: needs plane drawings and a long proof of both directions"}
Un grafo è planare se e solo se non ha un sottografo che è una suddivisione di $K_5$ o di $K_{3,3}$.
:::

Per una dimostrazione vedi [@diestel2017, Sezione 4.4]. Il grafo di Petersen non è planare, poiché ha un sottografo che è una suddivisione di $K_{3,3}$. L'@exr:col-petersen-nonplanar ti chiede una dimostrazione più breve, con un conteggio.

## I solidi platonici

Un solido convesso dà un grafo piano: guardalo da un punto vicino alla faccia superiore, e i suoi vertici e spigoli appaiono come un disegno con la faccia superiore come faccia esterna. La @fig:platonic-graphs mostra i cinque solidi platonici disegnati in questo modo.

::: figure fig:platonic-graphs {fig=d1-platonic-graphs width=1.0}
I cinque solidi platonici come grafi piani. Ogni faccia del solido è una faccia del disegno, e la faccia esterna è quella più vicina all'occhio. Sotto ogni disegno è riportata la formula di Eulero $v - e + f = 2$ corrispondente.
:::

In un solido platonico ogni faccia è un poligono regolare con $p$ lati, e $q$ facce si incontrano in ogni vertice. Quindi il grafo è $q$-regolare e ogni faccia ha lunghezza $p$. La formula di Eulero ammette allora solo cinque coppie $(p, q)$, ed è per questo che esistono esattamente cinque solidi platonici; l'@exr:col-platonic ti chiede di dimostrarlo.

::: check chk:col-nonplanar
1. Usa la @prop:planar-edge-bound per dimostrare che $K_6$ non è planare.
2. Un grafo planare connesso senza triangoli ha 10 vertici. Quanti archi può avere al massimo?
3. Il grafo $K_{2,4}$ ha 6 vertici e 8 archi. È planare?
:::
