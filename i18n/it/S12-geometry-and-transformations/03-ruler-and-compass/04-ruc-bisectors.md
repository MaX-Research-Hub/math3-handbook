---
title: Bisettrici
source: content/S12-geometry-and-transformations/03-ruler-and-compass/04-ruc-bisectors.md
source_hash: "cec66f80"
translator: agent
reviewed_by: ""
---

Dividere a metà qualcosa significa dividerlo in due parti uguali. Nella @sec:ruc-tools sapevi raddoppiare una lunghezza con il compasso, ma non dimezzarla. In questa sezione dimezzi un segmento e dimezzi un angolo. Entrambe le costruzioni usano due archi dello stesso raggio.

## Punto medio e asse del segmento

::: definition def:ruc-midpoint (Punto medio)
Il **punto medio** di un segmento $AB$ è il punto $M$ del segmento tale che $AM = MB$.
:::

::: definition def:ruc-perpendicular-bisector (Asse del segmento)
L'**asse del segmento** $AB$ è la retta passante per il punto medio di $AB$ e [[perpendicular|perpendicolare]] ad $AB$.
:::

Puoi trovare il punto medio con le tacche di un righello: misuri $AB$, dividi il numero per 2 e segni il punto. Con riga e compasso lo trovi esattamente e ottieni subito anche l'asse. La @fig:ruc-perp-bisector mostra la costruzione.

::: figure fig:ruc-perp-bisector {fig=s12-ruc-perp-bisector width=0.6}
Archi dello stesso raggio con centro in A e in B si incontrano in P e Q. La retta PQ taglia AB nel suo punto medio M formando un angolo retto. Il punto R della retta PQ è equidistante da A e da B.
:::

::: example ex:ruc-perp-bisector (Costruisci l'asse del segmento e il punto medio)
Passo 1. Apri il compasso a più della metà di $AB$. Una buona scelta è circa i due terzi di $AB$.

Passo 2. Metti la punta in $A$ e disegna un arco sopra $AB$ e uno sotto.

Passo 3. Mantieni l'apertura. Metti la punta in $B$ e disegna gli archi che tagliano quelli del Passo 2. Chiama $P$ l'intersezione sopra e $Q$ quella sotto.

Passo 4. Traccia la retta $PQ$. È l'asse del segmento $AB$. Taglia $AB$ nel punto medio $M$.
:::

L'apertura deve essere più della metà di $AB$. Se è minore, i due archi non si raggiungono, come nella @fig:ruc-no-triangle (a). Se è esattamente la metà, si toccano nel punto medio e non ottieni nessuna retta.

Perché la retta $PQ$ dimezza $AB$ ed è perpendicolare ad $AB$? Entrambi gli archi hanno lo stesso raggio, quindi $PA = PB$ e $QA = QB$. Quindi ciascuno dei punti $P$ e $Q$ è equidistante da $A$ e da $B$. La prossima proposizione dice che i punti con questa proprietà sono esattamente i punti dell'asse del segmento.

::: proposition prop:ruc-equidistant (Punti equidistanti da A e da B)
Sia $AB$ un segmento. Un punto $P$ appartiene all'asse del segmento $AB$ se e solo se $PA = PB$.
:::

Le parole «se e solo se» danno due enunciati. Se $P$ appartiene all'asse del segmento, allora $PA = PB$. E se $PA = PB$, allora $P$ appartiene all'asse del segmento. Il Capitolo 5 dimostra entrambi gli enunciati con triangoli congruenti (@thm:cng-equidistant). In questo capitolo usiamo la proposizione e puoi verificarla nella @fig:ruc-perp-bisector. Misura $RA$ e $RB$ per il punto $R$, o per qualsiasi altro punto della retta $PQ$.

Con la @prop:ruc-equidistant la costruzione è spiegata. I punti $P$ e $Q$ appartengono entrambi all'asse del segmento. Per due punti diversi passa una sola retta, quindi la retta $PQ$ è l'asse del segmento.

C'è un secondo modo per vedere l'asse del segmento. Disegna $AB$ su carta sottile e piega la carta in modo che $A$ cada su $B$. La piega è una retta, ed è l'asse del segmento $AB$. Il Capitolo 4 studia queste pieghe come simmetrie assiali.

## La bisettrice di un angolo

::: definition def:ruc-angle-bisector (Bisettrice)
La **bisettrice** di un angolo è la semiretta uscente dal suo vertice che lo divide in due angoli uguali.
:::

La @fig:ruc-angle-bisector mostra come costruirla.

::: figure fig:ruc-angle-bisector {fig=s12-ruc-angle-bisector width=0.55}
Un arco con centro nel vertice O taglia i lati in A e B. Archi dello stesso raggio con centro in A e in B si incontrano in C. La semiretta OC divide l'angolo in due angoli uguali.
:::

::: example ex:ruc-angle-bisector (Costruisci la bisettrice di un angolo)
Passo 1. Disegna un arco con centro $O$ che taglia entrambi i lati. Chiama $A$ e $B$ le intersezioni.

Passo 2. Scegli un'apertura, metti la punta in $A$ e disegna un arco dentro l'angolo.

Passo 3. Mantieni l'apertura. Metti la punta in $B$ e taglia l'arco del Passo 2. Chiama $C$ l'intersezione.

Passo 4. Traccia la semiretta da $O$ per $C$. È la bisettrice.
:::

Perché funziona? Guarda i triangoli $OAC$ e $OBC$. Hanno $OA = OB$, grazie all'arco del Passo 1. Hanno $AC = BC$, grazie agli archi dei Passi 2 e 3. E hanno in comune il lato $OC$. Quindi i due triangoli hanno gli stessi tre lati. Il Capitolo 5 dimostra che triangoli con gli stessi tre lati hanno angoli uguali. Quindi l'angolo $AOC$ è uguale all'angolo $COB$, e la semiretta $OC$ dimezza l'angolo.

Anche la bisettrice è legata alle distanze, come mostra la @prop:ruc-equidistant. I punti $O$ e $C$ sono entrambi equidistanti da $A$ e da $B$. Quindi la retta $OC$ è l'asse del segmento $AB$. La bisettrice dell'angolo e l'asse del segmento $AB$ stanno sulla stessa retta.

::: pitfall pit:ruc-bisect-arms (I lati devono avere la stessa lunghezza)
Uno studente disegna un angolo con un lato di 3 cm e uno di 5 cm. Unisce i due estremi e unisce il vertice al punto medio di quel segmento. Questa semiretta non dimezza l'angolo. Funziona solo quando i due lati disegnati hanno la stessa lunghezza. Ecco perché il Passo 1 taglia entrambi i lati con un solo arco, alla stessa distanza da $O$.
:::

Con la bisettrice puoi dimezzare qualsiasi angolo che riesci a costruire. Poi puoi dimezzare di nuovo, così da $60^\circ$ ottieni $30^\circ$ e poi $15^\circ$. La @sec:ruc-perpendiculars usa questo fatto.

::: check chk:ruc-bisectors
1. Un segmento $AB$ è lungo 8 cm. Un raggio di 3 cm è adatto per il Passo 1 dell'@ex:ruc-perp-bisector? E 5 cm?
2. Il punto $P$ ha $PA = 7$ cm e $PB = 7$ cm. Dove si trova $P$?
3. Un angolo è $84^\circ$. Quali angoli ottieni quando lo dimezzi una volta, e poi dimezzi una delle metà?
:::
