---
title: Il teorema dei cinque colori
source: content/D1-discrete-mathematics/13-colorings-planar/07-five-colors.md
source_hash: "84e12b58"
translator: agent
reviewed_by: ""
---

Torniamo ora alla domanda del capitolo: di quanti colori ha bisogno una carta? Togli un vertice di grado al più 5, colora il resto e rimettilo. Questo piano dà sei colori, e con uno scambio di due colori lungo una catena ne dà cinque.

## Sei colori

::: proposition prop:col-six-colors (Bastano sei colori) {lean="none: rests on cor:col-degree-five and the deletion of a vertex from a drawing"}
Ogni grafo planare è colorabile con 6 colori.
:::

::: proof
Procediamo per induzione sul numero $n$ di vertici. Un grafo con al più 6 vertici è colorabile con 6 colori, poiché ogni vertice può avere un colore suo. Sia $G$ planare con $n \ge 7$ vertici. Per il @cor:col-degree-five esso ha un vertice $v$ di grado al più 5. Il grafo $G - v$ è planare, poiché un disegno di $G$ senza il punto $v$ e gli archi uscenti da $v$ è un disegno di $G - v$. Per induzione ammette una colorazione con 6 colori. I vicini di $v$ usano al più 5 colori, quindi uno dei 6 colori è libero per $v$.
:::

## Catene di Kempe

Per cinque colori il piano non funziona solo quando $v$ ha cinque vicini con cinque colori diversi. Allora modifichiamo la colorazione di $G - v$ per liberare un colore, con uno strumento che A. B. Kempe usò nel 1879 nel tentativo di dimostrare che quattro colori bastano [@kempe1879].

::: definition def:col-kempe-chain (Catena di Kempe)
Sia $c$ una colorazione di un grafo $G$ e siano $i \ne j$ due colori. Sia $G_{ij}$ il sottografo di $G$ indotto dai vertici di colore $i$ o $j$. Una **catena di Kempe** nei colori $i$ e $j$ è una componente connessa di $G_{ij}$. Per un vertice $u$ di colore $i$ o $j$, la catena di Kempe di $u$ è la componente di $G_{ij}$ che contiene $u$.
:::

::: lean def:col-kempe-chain
:::

::: lemma lem:col-kempe-swap (Scambio dei colori su una catena)
Sia $c$ una colorazione di $G$ e sia $K$ una catena di Kempe nei colori $i$ e $j$. Scambia i colori $i$ e $j$ sui vertici di $K$ e mantieni tutti gli altri colori. Il risultato è una colorazione di $G$.
:::

::: proof
Sia $xy$ un arco. Se nessuno dei due estremi appartiene a $K$, nulla cambia in $xy$. Se entrambi gli estremi appartengono a $K$, entrambi i colori vengono scambiati e restano diversi. Supponi che $x \in K$ e $y \notin K$. Se $c(y)$ fosse $i$ o $j$, allora $y$ sarebbe un vertice di $G_{ij}$ unito a $x$ e quindi appartenerebbe alla componente $K$ di $x$. Quindi $c(y)$ non è né $i$ né $j$, e il nuovo colore di $x$, che è $i$ o $j$, è diverso da $c(y)$.
:::

::: lean lem:col-kempe-swap
:::

## Cinque colori

::: theorem thm:five-color (Il teorema dei cinque colori) {lean="none: rests on cor:col-degree-five and on the order of the neighbours of a vertex in a drawing"}
Ogni grafo planare è colorabile con 5 colori.
:::

::: proof
Procediamo per induzione sul numero $n$ di vertici. Un grafo con al più 5 vertici è colorabile con 5 colori. Sia $G$ un grafo planare con $n \ge 6$ vertici. Per il @cor:col-degree-five esso ha un vertice $v$ di grado al più 5 e per induzione $G - v$ ha una colorazione con 5 colori $c$. Se i vicini di $v$ usano in $c$ al più 4 colori, diamo a $v$ un quinto colore e abbiamo finito.

Supponi quindi che $v$ abbia cinque vicini con cinque colori diversi. Chiamiamoli $v_1, \dots, v_5$ nell'ordine orario in cui i loro archi escono da $v$, e numeriamo i colori in modo che $c(v_k) = k$. La @fig:five-color-kempe mostra questa situazione.

Sia $K$ la catena di Kempe di $v_1$ nei colori 1 e 3 per la colorazione $c$ di $G - v$. Supponi prima che $v_3 \notin K$. Scambia i colori 1 e 3 su $K$. Per il @lem:col-kempe-swap il risultato è una colorazione di $G - v$. Ora $v_1$ ha colore 3 e $v_3$ ha ancora colore 3, poiché non appartiene a $K$. Gli altri vicini mantengono i colori 2, 4 e 5. Nessun vicino di $v$ ha colore 1, quindi $v$ può prenderlo.

Supponi poi che $v_3 \in K$. Allora $G - v$ ha un cammino $P$ da $v_1$ a $v_3$ i cui vertici hanno tutti colore 1 o 3. Con gli archi $v v_1$ e $v v_3$ forma un ciclo $C$ passante per $v$, disegnato come un poligono chiuso. Vicino a $v$, gli archi verso $v_1$ e $v_3$ dividono un piccolo disco attorno a $v$ in due settori. L'arco verso $v_2$ parte in uno di essi e gli archi verso $v_4$ e $v_5$ partono nell'altro, per via dell'ordine orario. Questi archi non incontrano $C$ tranne che in $v$, quindi per il @thm:col-jordan il vertice $v_2$ si trova da una parte di $C$ e $v_4$ dall'altra. Quindi ogni cammino da $v_2$ a $v_4$ in $G - v$ incontra un vertice di $C$ diverso da $v$, e questi vertici hanno colore 1 o 3. Così la catena di Kempe $L$ di $v_2$ nei colori 2 e 4 non contiene $v_4$. Scambia i colori 2 e 4 su $L$. Ora $v_2$ ha colore 4, $v_4$ ha ancora colore 4 e nessun vicino di $v$ ha colore 2. Da' a $v$ il colore 2.
:::

::: figure fig:five-color-kempe {fig=d1-five-color-kempe width=1.0}
Il passo della dimostrazione del teorema dei cinque colori. Il vertice $v$ non è ancora colorato e i suoi vicini $v_1, \dots, v_5$ hanno i colori da 1 a 5. (a) La catena di Kempe di $v_1$ nei colori 1 e 3, disegnata più spessa, non raggiunge $v_3$. (b) Dopo lo scambio di 1 e 3 su quella catena, nessun vicino di $v$ ha colore 1 e $v$ lo prende. (c) In un altro grafo la catena di $v_1$ raggiunge $v_3$. Con $v$ chiude un ciclo, ombreggiato, che ha $v_2$ dentro e $v_4$ fuori, quindi la catena di $v_2$ nei colori 2 e 4 non può raggiungere $v_4$.
:::

La dimostrazione è un algoritmo: toglie vertici di grado al più 5 uno alla volta e li rimette in ordine inverso, ogni volta con al più uno scambio lungo una catena. L'@exr:col-five-color ti chiede di scriverlo per esteso.

## Quattro colori

::: theorem thm:four-color (Il teorema dei quattro colori) {lean="none: every known proof checks hundreds of configurations by computer, and there is no Lean form of it to build on"}
Ogni grafo planare è colorabile con 4 colori.
:::

La dimostrazione di Kempe del 1879 fu accettata per undici anni, finché P. J. Heawood non trovò un grafo su cui non funziona. La prima dimostrazione corretta, di K. Appel e W. Haken nel 1976 [@appel1977], riduce il teorema a 1936 configurazioni, ciascuna verificata da un computer.

Mathlib non ha ancora grafi planari, quindi questo libro registra il teorema dei quattro colori in Lean come enunciato, `def FourColorTheorem : Prop`, senza dimostrazione. Meno di quattro colori non bastano, poiché $K_4$ è planare e richiede quattro colori, come richiede la carta della @fig:map-coloring.

::: pitfall pit:col-kempe-error (Due scambi insieme possono non funzionare)
Kempe cercò di dimostrare il teorema dei quattro colori nello stesso modo. Nel caso difficile, $v$ ha grado 5 e i suoi vicini usano quattro colori, uno di essi ripetuto due volte, e Kempe fece due scambi lungo due catene, ciascuna delle quali libera un colore da sola. Ma il primo scambio può modificare la seconda catena, e l'esempio di Heawood mostra che insieme gli scambi possono non lasciare nessun colore libero. Ricalcola ogni catena dopo ogni scambio.
:::

::: check chk:col-five-colors
1. Una colorazione con 5 colori di $G - v$ assegna ai cinque vicini di $v$ i colori 1, 2, 2, 3, 4. Quale colore può prendere $v$?
2. Nella dimostrazione, perché si scelgono i colori 1 e 3, e non 1 e 2, per la prima catena?
3. Perché la dimostrazione della @prop:col-six-colors non dà 5 colori così com'è?
:::
