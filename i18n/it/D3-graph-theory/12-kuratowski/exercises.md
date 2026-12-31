---
title: Esercizi
source: content/D3-graph-theory/12-kuratowski/exercises.md
source_hash: "ea19b997"
translator: agent
reviewed_by: ""
---

::: exercise exr:kur-cube-dual {level=1}
Disegna il duale del cubo $Q_3$ e il duale dell'ottaedro. Quali grafi sono? Verifica i numeri di vertici, archi e facce con la @prop:kur-dual-faces.
:::

::: exercise exr:kur-dual-dual {level=2}
Sia $G$ un grafo piano connesso. Dimostra che ogni faccia di $G^{*}$ contiene esattamente un vertice di $G$, e che $(G^{*})^{*}$ è di nuovo $G$. Usa la @prop:kur-dual-faces.
:::

::: exercise exr:kur-dual-loops {level=2}
Sia $G$ un multigrafo piano connesso e $e$ un arco. Dimostra che $e^{*}$ è un laccio di $G^{*}$ se e solo se $e$ è un ponte di $G$. Dimostra inoltre che $e^{*}$ è un ponte di $G^{*}$ se e solo se $e$ è un laccio di $G$.
:::

::: exercise exr:kur-petersen-two-ways {level=1}
Mostra in due modi che il grafo di Petersen non è planare. Usa prima la formula di Eulero e il fatto che non ha cicli più corti di 5. Poi usa un sottografo di Kuratowski diverso da quello della @fig:kur-subdivision.
:::

::: exercise exr:kur-k44-matching {level=1}
Togli un accoppiamento perfetto da $K_{4,4}$. Il risultato è planare? Togli un accoppiamento perfetto da $K_6$. Il risultato è planare?
:::

::: exercise exr:kur-cubic-minor {level=2}
Sia $H$ un grafo di grado massimo al più 3. Dimostra che $H$ è un minore di $G$ se e solo se $H$ è un minore topologico di $G$.
:::

::: exercise exr:kur-outerplanar {level=3}
Un grafo è [planare esterno]{.idx} se ha un disegno con tutti i vertici sul bordo della faccia esterna.

1. Dimostra che $G$ è planare esterno se e solo se il grafo $G + v$, con un nuovo vertice $v$ unito a tutti i vertici di $G$, è planare.
2. Dimostra che $G$ è planare esterno se e solo se non ha una suddivisione di $K_4$ e non ha una suddivisione di $K_{2,3}$.
:::

::: exercise exr:kur-program-planarity {level=1 compute=true}
Usa `Embed` e `Kuratowski` in `examples/D3/planarity` per decidere quali di questi grafi sono planari: $K_{3,3}$ con un arco in più, $K_6$ senza un accoppiamento perfetto, il cubo $Q_4$, e il grafo di Petersen senza un vertice. Per ogni grafo non planare, indica il tipo del sottografo di Kuratowski che il programma trova.
:::

::: exercise exr:kur-tutte-prism {level=1 compute=true}
Il prisma triangolare ha un triangolo esterno $u_1 u_2 u_3$, un triangolo interno $v_1 v_2 v_3$, e gli archi $u_i v_i$. Metti $u_1$, $u_2$, $u_3$ in $(0, 0)$, $(3, 0)$ e $(0, 3)$, e calcola a mano il disegno di Tutte. Poi ripeti con i vertici $(0, 0)$, $(1, 1)$ e $(2, 4)$, che `Tutte` usa, e verifica il risultato con il programma.
:::

::: exercise exr:kur-tutte-two-connected {level=2}
Trova un grafo planare 2-connesso e un ciclo di faccia $C$ tali che l'@eq:kur-barycentre metta un vertice interno su un lato del poligono. Trovane un altro in cui due vertici interni vadano nello stesso punto. Quale passo della dimostrazione della @prop:kur-barycentre-solution non funziona nel primo caso?
:::

::: exercise exr:kur-dmp-k33 {level=2}
Esegui a mano l'@alg:kur-dmp su $K_{3,3}$, partendo da un 6-ciclo. Mostra che l'algoritmo raggiunge un frammento senza una faccia ammissibile.
:::

::: exercise exr:kur-blocks {level=1}
Dimostra che un grafo è planare se e solo se ciascuno dei suoi blocchi è planare.
:::

::: exercise exr:kur-degree-five-count {level=1}
Sia $T$ una triangolazione piana con grado minimo 5, e sia $n_d$ il numero dei suoi vertici di grado $d$. Mostra che $n_5 = 12 + \sum_{d \ge 7} (d - 6)\, n_d$. Deduci che $T$ ha almeno 12 vertici, e trova un esempio con esattamente 12.
:::

::: exercise exr:kur-heawood-table {level=1 compute=true}
Calcola $H(g)$ per $g = 0, 1, \dots, 10$ con `Heawood`. Verifica che $h = H(g)$ soddisfa $(h - 3)(h - 4) \le 12 g < (h - 2)(h - 3)$ per ogni $g$.
:::

::: exercise exr:kur-k4-rotation {level=1 compute=true}
Il grafo $K_4$ ha 16 sistemi di rotazione. Trova con `Faces` il numero di giri di faccia di ciascuno, e il numero di sistemi di rotazione di ogni genere. Spiega perché $f$ è sempre pari.
:::

::: exercise exr:kur-genus-k5-k33 {level=2}
Mostra che $\gamma(K_5) = \gamma(K_{3,3}) = 1$. Per un grafo bipartito connesso con $n \ge 3$ vertici e un sistema di rotazione di genere $g$, mostra che $m \le 2(n - 2 + 2g)$.
:::

::: exercise exr:kur-genus-kn-lower {level=2}
Usa l'@eq:kur-genus-edges per mostrare che $\gamma(K_n) \ge (n - 3)(n - 4)/12$ per $n \ge 3$. Questa è la metà facile del @thm:kur-ringel-youngs. Che cosa si ottiene per $K_8$?
:::

::: exercise exr:kur-papers-kuratowski {level=4}
Leggi l'articolo di Kuratowski [@kuratowski1930] e la dimostrazione di Thomassen [@thomassen1981]. Kuratowski lavora con curve nel piano, Thomassen con grafi. Quali passi della dimostrazione di Kuratowski sono sostituiti dal lemma di Thomassen (@thm:kcon-contractible-edge)? Confronta anche l'articolo di Wagner [@wagner1937].
:::

::: exercise exr:kur-papers-drawing {level=4}
Leggi l'articolo di Tutte «How to draw a graph» [@tutte1963] e l'articolo di Hopcroft e Tarjan [@hopcroft1974]. Quale proprietà dei grafi 3-connessi rende il disegno di Tutte privo di intersezioni? Quale struttura dati garantisce il tempo di esecuzione lineare di Hopcroft e Tarjan?
:::

::: exercise exr:kur-papers-four-color {level=4}
Leggi l'esposizione di Gonthier [@gonthier2008] e l'articolo di Robertson, Sanders, Seymour e Thomas [@robertson1997]. Elenca ciò che un lettore deve accettare per ciascuna dimostrazione. Poi leggi come Ringel e Youngs hanno determinato il genere di $K_n$ [@ringel1968], e spiega perché non serve un computer per le superfici di genere $g \ge 1$.
:::
