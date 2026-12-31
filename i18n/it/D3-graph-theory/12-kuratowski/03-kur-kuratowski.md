---
title: Il teorema di Kuratowski
source: content/D3-graph-theory/12-kuratowski/03-kur-kuratowski.md
source_hash: "b9fa0d3f"
translator: agent
reviewed_by: ""
---

Ora dimostriamo il teorema che in D1 è solo enunciato, il @thm:col-kuratowski. La dimostrazione è di C. Thomassen [@thomassen1981]. Riduce il teorema ai grafi 3-connessi, contrae un arco con il lemma di Thomassen (@thm:kcon-contractible-edge), disegna per induzione il grafo più piccolo e poi ripristina l'arco.

::: theorem thm:kur-kuratowski (Teorema di Kuratowski) {lean="none: Kuratowski's theorem is not in Mathlib, and it needs plane drawings"}
Un grafo è planare se e solo se non ha un sottografo di Kuratowski.
:::

Un grafo planare non ha un sottografo di Kuratowski, per il @cor:col-k5-k33 e l'osservazione dopo la @def:kur-subdivision. Il resto della sezione dimostra il viceversa. Supponi che sia falso, e sia $G$ un grafo non planare che non ha un sottografo di Kuratowski, con il minor numero possibile di archi. Raggiungiamo una contraddizione in due passi.

## La riduzione ai grafi 3-connessi

::: lemma lem:kur-three-connected-reduction (Il controesempio più piccolo è 3-connesso) {lean="none: a step in the proof of Kuratowski's theorem, which needs plane drawings"}
Il grafo $G$ è 3-connesso.
:::

::: proof
Possiamo togliere da $G$ i vertici isolati. I grafi con al più quattro vertici sono planari, quindi $G$ ha almeno cinque vertici. I sottografi di $G$ non hanno un sottografo di Kuratowski, quindi ogni sottografo di $G$ con meno archi è planare.

Supponi prima che $G$ non sia 2-connesso. Allora $G = G_1 \cup G_2$, dove $G_1$ e $G_2$ hanno archi e condividono al più un vertice $x$. Ciascun $G_i$ ha meno archi di $G$, quindi è planare. Per il fatto 3 del @thm:kur-plane-facts disegniamo $G_2$ con $x$ sulla faccia esterna. Riduci in scala questo disegno e mettilo dentro una faccia di $G_1$ in $x$, con le due copie di $x$ nello stesso punto. Se non c'è un vertice comune, va bene una faccia qualsiasi di $G_1$. Questo è un disegno di $G$: una contraddizione.

Supponi poi che $G$ sia 2-connesso e abbia un insieme separatore $\{x, y\}$. Allora $G = G_1 \cup G_2$, dove $G_1$ e $G_2$ condividono solo $x$ e $y$, e ciascuno ha un vertice esterno a $\{x, y\}$. Sia $H_i = G_i + xy$, con l'arco $xy$ aggiunto se non c'è. Un vertice di $G_2$ esterno a $\{x, y\}$ ha grado almeno 2, quindi $G_2$ ha almeno due archi, e $H_1$ ha meno archi di $G$. Lo stesso vale per $H_2$.

Se $H_1$ avesse un sottografo di Kuratowski $K$, allora $K$ userebbe l'arco $xy$, poiché $G_1$ non ne ha nessuno. Il grafo $G_2$ ha un cammino da $x$ a $y$ che passa per un vertice esterno a $\{x, y\}$, per la 2-connessione. Sostituisci $xy$ con questo cammino e ottieni un sottografo di Kuratowski di $G$. Quindi $H_1$, e nello stesso modo $H_2$, non ha un sottografo di Kuratowski, ed entrambi sono planari per la scelta di $G$. Disegna $H_2$ con $xy$ sulla faccia esterna e inserisci questo disegno in una faccia di $H_1$ lungo l'arco $xy$, in modo che le due copie di $xy$ coincidano. Poi togli $xy$ se $G$ non lo contiene. Questo è un disegno di $G$: una contraddizione.
:::

## Il passo induttivo

Per il @lem:kur-three-connected-reduction, $G$ è 3-connesso, e $G \ne K_4$ poiché $K_4$ è planare. Per il @thm:kcon-contractible-edge, $G$ ha un arco $e = xy$ tale che $G/e$ è 3-connesso. Il grafo $G/e$ ha meno archi di $G$ e non ha un sottografo di Kuratowski per il @lem:kur-contraction. Quindi $G/e$ è planare. Il lemma successivo mostra allora che $G$ è planare: la contraddizione che dimostra il @thm:kur-kuratowski.

::: lemma lem:kur-extend-embedding (Ripristinare un arco) {lean="none: needs plane drawings and their faces"}
Sia $G$ un grafo 3-connesso senza un sottografo di Kuratowski e sia $e = xy$ un arco tale che $G/e$ sia 3-connesso e planare. Allora $G$ è planare.
:::

::: proof
Disegna $G/e$ e sia $z$ il vertice in cui è diventato $e$. Il grafo $G/e - z$ è 2-connesso, quindi la faccia di $G/e - z$ che contiene il punto $z$ è delimitata da un ciclo $C$, per la @prop:kur-face-cycles. Tutti i vicini di $z$ stanno su $C$, poiché gli archi che li uniscono a $z$ stanno all'interno di quella faccia. Sia $X$ l'insieme dei vicini di $x$ in $G$ diversi da $y$, e $Y$ quello dei vicini di $y$ diversi da $x$. Entrambi stanno su $C$ e $|X|, |Y| \ge 2$, poiché $G$ ha grado minimo almeno 3.

Siano $x_1, \dots, x_k$ i vertici di $X$ nel loro ordine su $C$. Per ogni $i$ sia $P_i$ il cammino di $C$ da $x_i$ a $x_{i+1}$ che non contiene altri vertici di $X$, con $x_{k+1} = x_1$. Si presentano tre casi.

**Caso 1: $Y$ sta su un unico cammino $P_i$.** Togli gli archi da $z$ ai vertici di $Y \setminus X$ e chiama $x$ il punto $z$. Nel disegno che resta, gli archi da $x$ a $x_i$ e a $x_{i+1}$ e il cammino $P_i$ delimitano una faccia $F$. Metti $y$ in $F$ vicino a $x$ e uniscilo a $x$ con un segmento breve. Per ogni $u \in Y$ disegna l'arco $yu$ lungo il vecchio arco da $z$ a $u$, vicino ad esso e dentro $F$. La @fig:kur-thomassen lo mostra. Ottieni un disegno di $G$.

**Caso 2: $X$ e $Y$ hanno tre vertici comuni $u_1, u_2, u_3$.** Il ciclo $C$ è l'unione di tre cammini fra di essi. Questi cammini, con gli archi da $x$ e da $y$ a $u_1, u_2, u_3$ e l'arco $xy$, formano una suddivisione di $K_5$ con vertici di ramificazione $x, y, u_1, u_2, u_3$.

**Caso 3: esistono $y_1, y_2 \in Y$ e $x_i, x_j \in X$, quattro vertici distinti, nell'ordine $y_1, x_i, y_2, x_j$ attorno a $C$.** Prendi i quattro cammini di $C$ fra di essi e gli archi $x x_i$, $x x_j$, $y y_1$, $y y_2$ e $xy$. Formano una suddivisione di $K_{3,3}$ con i lati $\{x, y_1, y_2\}$ e $\{y, x_i, x_j\}$.

I casi 2 e 3 non possono verificarsi, poiché $G$ non ha un sottografo di Kuratowski. La @fig:kur-thomassen-cases mostra i due sottografi. Resta da dimostrare che uno dei tre casi vale sempre. Supponi che il caso 1 non valga. Se $Y$ ha un vertice $y_1 \notin X$, esso sta all'interno di un cammino $P_i$, esclusi i suoi estremi. Poiché il caso 1 non vale, qualche $y_2 \in Y$ non sta su $P_i$, e $y_1, x_{i+1}, y_2, x_i$ è il caso 3. Se $Y \subseteq X$ e $|Y| \ge 3$, abbiamo il caso 2. Se $Y = \{x_a, x_b\} \subseteq X$, questi due non sono consecutivi in $X$, poiché il caso 1 non vale. Quindi ciascuno dei due cammini di $C$ fra di essi contiene un vertice di $X$, e con questi due vertici abbiamo il caso 3.
:::

::: figure fig:kur-thomassen {fig=d3-kur-thomassen width=1.0}
Caso 1 del @lem:kur-extend-embedding. (a) Il disegno di $G/e$: il vertice $z$ dentro il ciclo $C$, con i vicini $x_1, \dots, x_4$ di $x$ (pallini) e i vicini di $y$ (quadrati), tutti sul cammino $P_1$ da $x_1$ a $x_2$. (b) Il disegno di $G$: $x$ prende il posto di $z$, e $y$ sta fra gli archi verso $x_1$ e $x_2$ e conserva i suoi archi verso $P_1$.
:::

::: figure fig:kur-thomassen-cases {fig=d3-kur-thomassen-cases width=1.0}
Gli altri due casi del @lem:kur-extend-embedding, con linee spesse. (a) Tre vicini comuni $u_1, u_2, u_3$ di $x$ e $y$ su $C$ danno una suddivisione di $K_5$. (b) I vicini $y_1, x_i, y_2, x_j$ in ordine alternato attorno a $C$ danno una suddivisione di $K_{3,3}$.
:::

Questo completa la dimostrazione del @thm:kur-kuratowski. La dimostrazione è un algoritmo sotto altra forma: contrae gli archi fino ad arrivare a $K_4$ e, tornando indietro, estende il disegno oppure trova un sottografo di Kuratowski.

## Il teorema di Wagner

K. Wagner enunciò il teorema con i minori nel 1937 [@wagner1937].

::: theorem thm:kur-wagner (Teorema di Wagner) {lean="none: rests on Kuratowski's theorem and graph minors"}
Un grafo è planare se e solo se non ha né $K_5$ né $K_{3,3}$ come minore.
:::

::: proof
Per il @thm:kur-k5-k33-minor, $G$ ha un minore $K_5$ o $K_{3,3}$ esattamente quando ha un sottografo di Kuratowski. Per il @thm:kur-kuratowski ciò accade esattamente quando $G$ non è planare.
:::

La forma di Wagner è adatta alla famiglia chiusa per minori dei grafi planari (@thm:kur-minor-closed): la famiglia è descritta da due grafi che non vi appartengono, e contiene ogni grafo che non ha nessuno di essi come minore. Le note raccontano fino a che punto arriva questa idea.

Il grafo di Petersen non è planare: ha il minore $K_5$ della @fig:kur-minor e la suddivisione di $K_{3,3}$ della @fig:kur-subdivision.

::: check chk:kur-kuratowski
1. Quale passo della dimostrazione del @lem:kur-three-connected-reduction richiede l'arco $xy$ sulla faccia esterna del disegno di $H_2$?
2. Quale caso del @lem:kur-extend-embedding vale quando $Y = \{x_i, x_{i+1}\}$ per vertici consecutivi di $X$?
3. Dove la dimostrazione del @lem:kur-extend-embedding usa che $G/e$ è 3-connesso, e non solo planare?
:::
