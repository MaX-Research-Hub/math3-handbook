---
title: I grafi 2-selezionabili
source: content/D3-graph-theory/07-list-coloring/02-lcol-two-choosable.md
source_hash: "e60f1a0e"
translator: agent
reviewed_by: ""
---

Quali grafi sono 2-selezionabili? Un grafo 2-selezionabile è bipartito, per la @prop:lcol-choice-bounds, ma $K_{3,3}$ mostra che questo non basta. Erdős, Rubin e Taylor trovarono la risposta completa [@erdos1979]: i grafi 2-selezionabili sono pochi e poveri di archi.

## Il cuore

Un vertice di grado 1 ha un solo vicino. Qualunque colore riceva il vicino, una lista di dimensione 2 contiene ancora un colore per il vertice. Quindi i vertici di grado 1 non contano, e li eliminiamo.

::: definition def:lcol-core (Cuore)
Sia $G$ un grafo connesso. Togli un vertice di grado 1, e continua così finché il grafo ha un vertice di grado 1 e almeno due vertici. Il grafo che resta è il [cuore]{.idx} di $G$.
:::

::: lean def:lcol-core
:::

Un albero si riduce a un singolo vertice, quindi il cuore di un albero è $K_1$. Se $G$ ha un ciclo, il cuore è il più grande sottografo di $G$ in cui ogni vertice ha grado almeno 2. L'unione di tutti questi sottografi è uno di essi, e l'eliminazione di un vertice di grado 1 non tocca mai un vertice di questa unione. Quindi il cuore non dipende dall'ordine delle eliminazioni.

::: lemma lem:lcol-core (Decide il cuore) {lean="none: Mathlib has no list coloring; the reduction to the core is long"}
Un grafo connesso è 2-selezionabile se e solo se il suo cuore è 2-selezionabile.
:::

::: proof
Il cuore è un sottografo, e una colorazione di $G$ con liste colora anche il cuore. Viceversa, colora il cuore con le sue liste. Poi rimetti i vertici eliminati nell'ordine inverso di quello della loro eliminazione. Ogni vertice rientra con esattamente un vicino già presente, quindi uno dei suoi due colori è libero.
:::

## Il teorema di Erdős, Rubin e Taylor

Siano $a, b, c \ge 1$, con al più uno di essi uguale a 1. Il grafo $\theta_{a,b,c}$ è formato da due vertici $x$ e $y$ uniti da tre cammini di lunghezze $a$, $b$ e $c$ che condividono solo gli estremi. Quindi $\theta_{2,2,2}$ è $K_{2,3}$, e $\theta_{1,2,2}$ è $K_4$ meno un arco.

::: theorem thm:lcol-ert (I grafi 2-selezionabili) {lean="none: rests on lem:lcol-core and the list coloring of theta graphs; the proof is long"}
Un grafo connesso è 2-selezionabile se e solo se il suo cuore è $K_1$, un ciclo pari $C_{2m+2}$ oppure $\theta_{2,2,2m}$, per un certo $m \ge 1$.
:::

Dimostriamo che $K_1$, i cicli pari e $\theta_{2,2,2}$ sono 2-selezionabili. Per $K_1$ è chiaro. La dimostrazione per $\theta_{2,2,2m}$ con $m \ge 2$ e la dimostrazione che nessun altro cuore è 2-selezionabile si trovano in [@erdos1979]. La seconda parte costruisce liste cattive su ciascuno di essi. Un ciclo dispari non è nemmeno 2-colorabile. Due cicli uniti in un vertice o da un cammino ammettono liste cattive, e così anche i grafi theta diversi da $\theta_{2,2,2m}$.

::: proposition prop:lcol-even-cycle (I cicli pari sono 2-selezionabili) {lean="none: Mathlib has no list coloring; the proof for even cycles is long"}
Ogni ciclo di lunghezza pari è 2-selezionabile.
:::

::: proof
Sia $v_1 v_2 \dots v_{2n}$ il ciclo, e supponi che $L$ assegni a ogni vertice una lista di dimensione 2. Se tutte le liste sono uguali, diciamo $\{\alpha, \beta\}$, dai $\alpha$ ai vertici di indice dispari e $\beta$ agli altri. Poiché la lunghezza è pari, questa colorazione è propria.

Altrimenti due vertici consecutivi hanno liste diverse. Numera il ciclo in modo che $L(v_1) \ne L(v_{2n})$. Entrambe le liste hanno dimensione 2, quindi $L(v_1)$ contiene un colore $\alpha$ che non sta in $L(v_{2n})$. Dai a $v_1$ il colore $\alpha$. Poi colora $v_2, v_3, \dots, v_{2n}$ in quest'ordine. Ogni $v_i$ con $i \le 2n - 1$ ha un vicino colorato, $v_{i-1}$, quindi uno dei suoi due colori è libero. L'ultimo vertice $v_{2n}$ ha due vicini colorati, $v_{2n-1}$ e $v_1$. Ma $c(v_1) = \alpha$ non sta in $L(v_{2n})$, quindi solo $v_{2n-1}$ blocca un colore, e $v_{2n}$ prende l'altro.
:::

La parità della lunghezza entra in gioco solo quando tutte le liste sono uguali. Questo spiega i cicli dispari: non funzionano con liste uguali, e solo con quelle.

::: proposition prop:lcol-k23 ($K_{2,3}$ è 2-selezionabile) {lean="none: Mathlib has no list coloring; the case analysis is long"}
Il grafo $\theta_{2,2,2} = K_{2,3}$ è 2-selezionabile.
:::

::: proof
Siano $x$ e $y$ i due vertici di grado 3, e siano $w_1, w_2, w_3$ i vertici intermedi, ciascuno adiacente a $x$ e $y$. Tutte le liste abbiano dimensione 2.

Supponi dapprima che $L(x)$ e $L(y)$ condividano un colore $\alpha$. Dai $\alpha$ sia a $x$ sia a $y$, che non sono adiacenti. Ciascun $w_i$ ha allora al più un colore bloccato, e la sua lista ne contiene un altro.

Supponi poi che $L(x)$ e $L(y)$ siano disgiunte. Ci sono quattro coppie $(\sigma, \tau)$ con $\sigma \in L(x)$ e $\tau \in L(y)$, e in ogni coppia $\sigma \ne \tau$. Se $x$ prende $\sigma$ e $y$ prende $\tau$, un vertice intermedio $w_i$ resta bloccato esattamente quando $L(w_i) = \{\sigma, \tau\}$. Poiché $L(x)$ e $L(y)$ sono disgiunte, l'insieme $L(w_i)$ determina la coppia $(\sigma, \tau)$, quindi ogni vertice intermedio resta bloccato per al più una coppia. Tre vertici intermedi bloccano al più tre delle quattro coppie. Scegli una coppia che nessun vertice intermedio blocca, e poi dai a ciascun $w_i$ un colore libero.
:::

Con quattro vertici intermedi il conteggio non funziona. Le liste $L(x) = \{1, 2\}$ e $L(y) = \{3, 4\}$ e le liste intermedie $\{1, 3\}$, $\{1, 4\}$, $\{2, 3\}$, $\{2, 4\}$ bloccano tutte e quattro le coppie, quindi $K_{2,4}$ non è 2-selezionabile. La @fig:lcol-theta mostra queste liste, e accanto un grafo $\theta_{2,2,4}$, che per il teorema è 2-selezionabile.

::: figure fig:lcol-theta {fig=d3-lcol-theta width=0.8}
Primo riquadro: $K_{2,4}$ con liste di dimensione 2 che non ammettono alcuna colorazione. I vertici $x$ e $y$ hanno liste disgiunte, e ciascuna delle quattro coppie di colori per $x$ e $y$ è la lista di un vertice intermedio. Secondo riquadro: $\theta_{2,2,4}$, con delle liste e una colorazione: i colori scelti sono in grassetto.
:::

Il programma in `examples/D3/listcolor` verifica questi fatti per ricerca. `BadLists` trova liste cattive per $K_{3,3}$ e $K_{2,4}$, e `Choosable` non ne trova nessuna per $C_4$, $C_6$, $K_{2,3}$ e $\theta_{2,2,4}$ con tavolozze piccole.

::: check chk:lcol-two-choosable
1. Trova il cuore del grafo formato da un 4-ciclo $abcd$, un cammino $d e f$ e un triangolo $f g h$. Il grafo è 2-selezionabile?
2. Trova su $C_5$ liste di dimensione 2 che non ammettono alcuna colorazione, e liste di dimensione 2 su $C_5$ in cui tutte le liste sono diverse e che hanno una colorazione.
3. Nella dimostrazione della @prop:lcol-even-cycle, perché $v_1$ deve prendere un colore che non sta in $L(v_{2n})$?
:::
