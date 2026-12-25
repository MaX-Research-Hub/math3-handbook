---
title: Perpendicolari, angoli speciali e parallele
source: content/S12-geometry-and-transformations/03-ruler-and-compass/05-ruc-perpendiculars.md
source_hash: "99f0fa0c"
translator: agent
reviewed_by: ""
---

In S7 hai disegnato perpendicolari e parallele con la squadretta, e angoli con il goniometro. Ora li disegni con riga e compasso, usando l'asse del segmento e il triangolo equilatero.

## Una perpendicolare per un punto di una retta

Hai una retta e un punto $P$ su di essa. Vuoi la retta per $P$ perpendicolare alla prima retta. La @fig:ruc-perpendiculars (a) mostra la costruzione.

::: figure fig:ruc-perpendiculars {fig=s12-ruc-perpendiculars width=0.95}
(a) Una circonferenza di centro P, un punto della retta, la taglia in A e B. Archi con centro in A e B si incontrano in C, e la retta PC è perpendicolare alla retta. (b) Un arco di centro P, fuori dalla retta, la taglia in A e B. Archi con centro in A e B si incontrano in D dall'altra parte, e la retta PD è perpendicolare alla retta in F.
:::

::: example ex:ruc-perp-at-point (Una perpendicolare per un punto della retta)
Passo 1. Disegna una circonferenza di centro $P$ che taglia la retta in due punti. Chiama i punti d'intersezione $A$ e $B$.

Passo 2. Apri il compasso di più di $PA$. Disegna archi di questo raggio con centro in $A$ e in $B$ che si incontrano in un punto $C$ sopra la retta.

Passo 3. Disegna la retta $PC$.
:::

Perché funziona: $PA = PB$, perché entrambi sono raggi della circonferenza del Passo 1. Quindi $P$ è il punto medio di $AB$. Inoltre $CA = CB$, perché gli archi del Passo 2 hanno lo stesso raggio. Per la @prop:ruc-equidistant, sia $P$ che $C$ stanno sull'asse del segmento $AB$. Quindi la retta $PC$ è questo asse, ed è perpendicolare alla retta $AB$ in $P$.

## Una perpendicolare da un punto fuori dalla retta

Ora il punto $P$ non sta sulla retta. Vuoi la retta per $P$ perpendicolare alla prima retta. Il suo piede $F$ è il punto della retta più vicino a $P$, e la lunghezza $PF$ è la distanza da $P$ alla retta.

::: example ex:ruc-perp-from-point (Una perpendicolare da un punto fuori dalla retta)
Passo 1. Disegna un arco di centro $P$ che taglia la retta in due punti. Chiama i punti d'intersezione $A$ e $B$.

Passo 2. Disegna archi di uno stesso raggio con centro in $A$ e in $B$ che si incontrano in un punto $D$ dall'altra parte della retta.

Passo 3. Disegna la retta $PD$. È perpendicolare alla prima retta e la incontra nel piede $F$.
:::

Il motivo è lo stesso di prima. $PA = PB$, come raggi dell'arco del Passo 1, e $DA = DB$, per il Passo 2. Quindi $P$ e $D$ stanno entrambi sull'asse del segmento $AB$, e la retta $PD$ è proprio questo asse. La @fig:ruc-perpendiculars (b) mostra il risultato.

Il Capitolo 1 mostra che esiste una sola perpendicolare a una retta per un suo punto. Il Capitolo 2 mostra che esiste una sola perpendicolare da un punto a una retta. Quindi ogni costruzione dà l'unica perpendicolare.

## Angoli speciali

Con le costruzioni di questo capitolo puoi costruire alcuni angoli esattamente, senza goniometro. La @fig:ruc-special-angles mostra tre di essi.

::: figure fig:ruc-special-angles {fig=s12-ruc-special-angles width=0.95}
(a) L'angolo del triangolo equilatero ABC dà 60 gradi. (b) La bisettrice AD di questo angolo dà 30 gradi. (c) La bisettrice AD di un angolo retto dà 45 gradi.
:::

- $90^\circ$: costruisci una perpendicolare per un punto della retta, come nell'@ex:ruc-perp-at-point.
- $60^\circ$: costruisci il triangolo equilatero su un segmento $AB$, come nella @prop:ruc-equilateral. Ognuno dei suoi angoli è $60^\circ$ per il Capitolo 2. In pratica disegni solo un arco con centro in $A$ passante per $B$ e un breve arco con centro in $B$ con lo stesso raggio, e unisci $A$ al punto d'intersezione $C$.
- $30^\circ$: dividi a metà un angolo di $60^\circ$.
- $45^\circ$: dividi a metà un angolo di $90^\circ$.

Da questi ottieni altri angoli sommando, sottraendo e dimezzando. Due angoli di $60^\circ$ affiancati formano $120^\circ$. Un angolo di $60^\circ$ accanto a $90^\circ$ forma $150^\circ$. Dimezzare $30^\circ$ dà $15^\circ$, e $60^\circ + 15^\circ = 75^\circ$.

::: example ex:ruc-75-triangle (Un triangolo con angoli di 75 gradi, 60 gradi e 45 gradi)
Costruisci un triangolo con un lato $AB$ di 6 cm, un angolo di $60^\circ$ in $A$ e un angolo di $45^\circ$ in $B$, senza goniometro.

Passo 1. Disegna $AB = 6$ cm su una retta.

Passo 2. In $A$, costruisci $60^\circ$ con gli archi del triangolo equilatero su $AB$.

Passo 3. In $B$, costruisci la perpendicolare ad $AB$, dalla stessa parte dell'angolo in $A$. Poi dividi a metà l'angolo retto tra la perpendicolare e $BA$. Questo dà $45^\circ$ in $B$.

Passo 4. I due nuovi lati si incontrano in $C$. L'angolo in $C$ è $180^\circ - 60^\circ - 45^\circ = 75^\circ$.
:::

Non tutti gli angoli si possono costruire così. Un angolo di $20^\circ$, un terzo di $60^\circ$, non si può costruire con riga e compasso. La dimostrazione richiede un'algebra che va ben oltre questo libro, e le note di questo capitolo ne raccontano la storia.

## Una parallela per un punto

Hai una retta $l$ e un punto $P$ che non sta su di essa. Vuoi la retta per $P$ [[parallel|parallela]] a $l$. La @fig:ruc-parallel mostra una costruzione con un angolo copiato.

::: figure fig:ruc-parallel {fig=s12-ruc-parallel width=0.6}
Una retta per P taglia l in Q. L'angolo tra l e QP in Q è copiato in P, oltre P. Le rette l e m formano con QP angoli corrispondenti uguali, quindi m è parallela a l.
:::

::: example ex:ruc-parallel (Una parallela per un punto)
Passo 1. Disegna una qualsiasi retta per $P$ che tagli $l$. Chiama il punto d'intersezione $Q$.

Passo 2. In $P$, copia l'angolo tra $l$ e $QP$ che sta in $Q$, come nell'@ex:ruc-copy-angle. Metti la copia oltre $P$ sulla retta $QP$, dalla stessa parte di $QP$ dell'angolo in $Q$.

Passo 3. Il nuovo lato per $P$ fa parte di una retta $m$. È parallela a $l$.
:::

Perché funziona: la retta $QP$ taglia le rette $l$ e $m$. L'angolo in $Q$ e la sua copia in $P$ stanno nella stessa posizione nei due incroci. Il Capitolo 1 li chiama angoli corrispondenti. Dimostra anche che quando gli angoli corrispondenti sono uguali, le due rette sono parallele. Il Capitolo 1 mostra inoltre che esiste una sola parallela a $l$ per $P$, quindi $m$ è quella parallela.

::: check chk:ruc-perpendiculars
1. Nell'@ex:ruc-perp-at-point, perché $P$ è il punto medio di $AB$?
2. Come costruisci un angolo di $120^\circ$? E uno di $135^\circ$?
3. Nell'@ex:ruc-parallel, che tipo di angoli sono l'angolo in $Q$ e la sua copia in $P$?
:::
