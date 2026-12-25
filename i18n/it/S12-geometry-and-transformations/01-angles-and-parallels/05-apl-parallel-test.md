---
title: Il criterio di parallelismo
source: content/S12-geometry-and-transformations/01-angles-and-parallels/05-apl-parallel-test.md
source_hash: "9c4bd77a"
translator: agent
reviewed_by: ""
---

La sezione precedente andava dalle rette parallele agli angoli uguali. Ora facciamo il percorso inverso. Un falegname non può seguire due rette per sempre per vedere se si incontrano, ma può misurare due angoli. Se gli angoli alterni interni sono uguali, le rette sono parallele?

## Il criterio

::: theorem thm:apl-parallel-test (Il criterio di parallelismo)
Una trasversale taglia due rette distinte. Se due angoli alterni interni sono uguali, allora le due rette sono parallele.
:::

La dimostrazione usa un mezzo giro, la rotazione di $180^\circ$. È uno dei movimenti del piano (@fig:s12-front-moves), e il Capitolo 4 lo studia. Qui ci servono tre fatti sul mezzo giro attorno a un punto $M$. Trasforma ogni retta in una retta, e conserva l'ampiezza di ogni angolo. Trasforma ogni punto $X$ nel punto $X'$ per cui $M$ è il punto medio di $XX'$. Quindi un punto di una retta passante per $M$ resta su quella retta, e un punto che sta da una parte della retta passa dall'altra parte.

::: proof
La trasversale $t$ tagli la retta $l$ in $A$ e la retta $m$ in $B$, con due angoli alterni interni uguali. L'altra coppia di angoli alterni interni è formata dai supplementari di questi due, quindi sono uguali anche loro.

Supponiamo che $l$ e $m$ si incontrino in un punto $P$, come nella @fig:apl-half-turn. Il punto $P$ non sta su $t$, perché $l$ incontra $t$ solo in $A$, $m$ incontra $t$ solo in $B$, e $A$ e $B$ sono punti diversi. Prendiamo la coppia di angoli alterni interni con l'angolo in $A$ dalla parte di $P$. Sia $M$ il punto medio di $AB$, e applichiamo a tutta la figura un mezzo giro attorno a $M$.

La rotazione trasforma $A$ in $B$ e $B$ in $A$, quindi trasforma $t$ in sé stessa. Trasforma la semiretta da $A$ per $P$ in una semiretta uscente da $B$ dall'altra parte di $t$, e questa forma lo stesso angolo con $BA$. L'angolo alterno interno in $B$ ha la stessa ampiezza ed è dalla stessa parte, quindi per il fatto del goniometro della @sec:apl-crossing la nuova semiretta sta su $m$. Quindi la rotazione trasforma $l$ in $m$. Allo stesso modo trasforma $m$ in $l$.

Il punto $P$ sta su $l$ e su $m$. Quindi la rotazione lo trasforma in un punto $P'$ che sta su $m$ e su $l$. Il punto $P'$ sta dall'altra parte di $t$, quindi non è $P$. Allora le due rette distinte $l$ e $m$ hanno in comune i due punti $P$ e $P'$. Questo non è possibile, perché per due punti distinti passa una sola retta. Quindi $l$ e $m$ non hanno punti in comune, e sono parallele.
:::

::: figure fig:apl-half-turn {fig=s12-apl-half-turn width=0.9}
Se $l$ e $m$ si incontrassero in $P$, il mezzo giro attorno a $M$ scambierebbe $l$ e $m$ e trasformerebbe $P$ in un secondo punto comune $P'$. La figura mostra un caso che non può accadere.
:::

Questa è una dimostrazione per assurdo. Abbiamo supposto che le rette si incontrino e abbiamo trovato un fatto che non è possibile, quindi la supposizione è falsa.

::: corollary cor:apl-test-forms (Altri due criteri)
Una trasversale taglia due rette distinte. Se due angoli corrispondenti sono uguali, oppure se due angoli coniugati interni hanno per somma $180^\circ$, allora le due rette sono parallele.
:::

::: proof
Due angoli corrispondenti siano uguali, entrambi di ampiezza $x$. Uno di essi sta all'esterno delle due rette. Anche il suo opposto al vertice vale $x$. Questo angolo sta tra le due rette, dall'altra parte della trasversale, quindi è alterno interno all'altro angolo della coppia. Quindi due angoli alterni interni sono uguali, e per il criterio le rette sono parallele.

Ora siano due angoli coniugati interni $y$ e $180^\circ - y$. Nell'incrocio dove sta $y$, l'altro angolo tra le due rette è $180^\circ - y$, perché i due angoli stanno su una retta. È alterno interno all'angolo $180^\circ - y$ nell'altro incrocio. Anche in questo caso, per il criterio, le rette sono parallele.
:::

Il fatto fondamentale e il criterio dicono cose opposte. Il fatto fondamentale va dalle rette parallele agli angoli uguali, e il criterio va dagli angoli uguali alle rette parallele. Se in un enunciato scambi il «se» e l'«allora», ottieni l'enunciato inverso, o semplicemente l'inverso. L'inverso di un enunciato vero può essere falso, quindi il criterio aveva bisogno di una sua dimostrazione.

## Una sola parallela per un punto

::: theorem thm:apl-one-parallel (Una sola parallela per un punto)
Sia $l$ una retta, e sia $P$ un punto che non sta su $l$. Allora per $P$ passa esattamente una retta parallela a $l$.
:::

::: proof
Scegliamo un punto $A$ di $l$, e sia $t$ la retta per $P$ e $A$, come nella @fig:apl-one-parallel. Sia $x$ uno degli angoli che $t$ forma con $l$ in $A$.

Esiste una parallela. Per il fatto del goniometro, esiste una semiretta da $P$ che forma l'angolo $x$ con $t$ nella posizione corrispondente. Sia $m$ la retta che contiene questa semiretta. La retta $m$ non è $l$, perché $P$ sta su $m$ e non su $l$. Gli angoli corrispondenti di $m$ e $l$ sono uguali, quindi $m$ è parallela a $l$ per il @cor:apl-test-forms.

Esiste una sola parallela. Sia $n$ una retta per $P$ parallela a $l$. Allora $n$ non è $t$, perché $t$ incontra $l$ in $A$. Quindi $t$ è una trasversale di $l$ e $n$. Per il fatto fondamentale, l'angolo di $n$ in $P$ nella posizione corrispondente è $x$. Per il fatto del goniometro, esiste una sola semiretta da $P$ da questo lato di $t$ che forma l'angolo $x$ con $t$. Quindi $n$ e $m$ hanno in comune questa semiretta, e $n = m$.
:::

::: figure fig:apl-one-parallel {fig=s12-apl-one-parallel width=0.85}
La retta $m$ per $P$ forma con $t$ lo stesso angolo corrispondente $x$ che forma $l$, quindi $m \parallel l$. Qualsiasi altra retta $n$ per $P$ forma un angolo diverso e incontra $l$.
:::

La squadretta della @fig:apl-slide disegna la retta $m$ della dimostrazione: appoggia la riga lungo $t$, fai scorrere la squadretta da $A$ a $P$, e disegna. Nel Capitolo 3 disegni la stessa parallela con riga e compasso.

## Perpendicolari e parallele

::: corollary cor:apl-two-perpendiculars (Due perpendicolari a una retta)
Due rette distinte perpendicolari alla stessa retta sono parallele.
:::

::: proof
Siano $m$ e $n$ due rette distinte perpendicolari a $l$, come nella @fig:apl-perps (a). Non incontrano $l$ nello stesso punto, perché in un punto di $l$ passa una sola perpendicolare a $l$ (@prop:apl-one-perpendicular). Quindi $l$ è una trasversale di $m$ e $n$. I suoi angoli corrispondenti nei due incroci sono entrambi $90^\circ$, quindi $m \parallel n$ per il @cor:apl-test-forms.
:::

::: figure fig:apl-perps {fig=s12-apl-perps width=0.95}
(a) Due rette perpendicolari a $l$ sono parallele. (b) La perpendicolare da $P$ a $l$ è la parallela per $P$ a una perpendicolare $k$ in un punto $A$ di $l$. (c) Se $a$ e $b$ si incontrassero in $P$, ci sarebbero due parallele a $c$ per $P$.
:::

Scriviamo $m \perp l$ quando la retta $m$ è perpendicolare alla retta $l$.

::: proposition prop:apl-one-perpendicular-through (Una sola perpendicolare per un punto)
Sia $l$ una retta e $P$ un punto. Per $P$ passa esattamente una retta perpendicolare a $l$.
:::

::: proof
Se $P$ sta su $l$, è la @prop:apl-one-perpendicular. Sia $P$ un punto che non sta su $l$.

Esiste una perpendicolare. Scegliamo un punto $A$ di $l$ e la perpendicolare $k$ a $l$ in $A$, come nella @fig:apl-perps (b). Se $P$ sta su $k$, allora $k$ è la retta che cerchiamo. Altrimenti, sia $m$ la parallela a $k$ per $P$, dal @thm:apl-one-parallel. Il punto $A$ sta su $k$, quindi non sta su $m$. Se $l$ non incontrasse $m$, allora $l$ e $k$ sarebbero due rette distinte per $A$ entrambe parallele a $m$, e il @thm:apl-one-parallel dice che questo non è possibile. Quindi $l$ interseca $m$, e $l$ è una trasversale di $k$ e $m$. Per il fatto fondamentale, l'angolo di $m$ con $l$ è l'angolo corrispondente $90^\circ$, quindi $m \perp l$.

Esiste una sola. Due perpendicolari distinte a $l$ per $P$ sarebbero parallele per il @cor:apl-two-perpendiculars. Ma esse si incontrano in $P$, e due rette parallele non si incontrano mai.
:::

La dimostrazione mostra un fatto generale: una retta che interseca una di due rette parallele interseca anche l'altra. Se non fosse così, ci sarebbero due parallele all'altra retta per un punto.

::: corollary cor:apl-parallel-transitive (Due parallele a una retta)
Se $a \parallel c$ e $b \parallel c$, e $a$ e $b$ sono rette distinte, allora $a \parallel b$.
:::

::: proof
Supponiamo che $a$ e $b$ si incontrino in un punto $P$, come nella @fig:apl-perps (c). Il punto $P$ non sta su $c$, perché $a$ non incontra $c$. Allora $a$ e $b$ sono due rette distinte per $P$ parallele a $c$. Questo non è possibile per il @thm:apl-one-parallel. Quindi $a$ e $b$ non si incontrano, e $a \parallel b$.
:::

## Una linea spezzata tra due rette parallele

::: example ex:apl-zigzag (L'angolo in una linea spezzata)
Nella @fig:apl-zigzag, $l \parallel m$, e il punto $P$ sta tra le due. Il segmento $PC$ forma $40^\circ$ con $l$ in $C$, e il segmento $PE$ forma $30^\circ$ con $m$ in $E$. Trova l'angolo $\angle CPE$.

La figura non ha una trasversale per $P$, quindi disegniamo una retta. Sia $k$ la retta per $P$ parallela a $l$, dal @thm:apl-one-parallel. Per il @cor:apl-parallel-transitive, $k$ è parallela anche a $m$. La retta $PC$ è una trasversale di $l$ e $k$, e l'angolo tra $PC$ e $k$ in $P$ è alterno interno all'angolo $40^\circ$ in $C$. Quindi è $40^\circ$, per il @thm:apl-alternate. Allo stesso modo, l'angolo tra $k$ e $PE$ in $P$ è alterno interno all'angolo $30^\circ$ in $E$, quindi è $30^\circ$. I due angoli insieme formano $\angle CPE$, quindi $\angle CPE = 40^\circ + 30^\circ = 70^\circ$.
:::

::: figure fig:apl-zigzag {fig=s12-apl-zigzag width=0.6}
Una linea spezzata tra due rette parallele. La retta tratteggiata $k$ per $P$ è parallela a $l$ e $m$, e divide l'angolo in $P$ in $40^\circ$ e $30^\circ$.
:::

Una retta come $k$, che il problema non dà ma che disegna chi lo risolve, è una retta ausiliaria. Il Capitolo 2 usa una retta ausiliaria dello stesso tipo per dimostrare che gli angoli di ogni triangolo hanno per somma $180^\circ$.

::: check chk:apl-parallel-test
1. Una trasversale forma con due rette gli angoli alterni interni $57^\circ$ e $57^\circ$. Le rette sono parallele? Quale risultato usi?
2. Una trasversale forma con due rette gli angoli coniugati interni $88^\circ$ e $93^\circ$. Le rette sono parallele? Da quale parte della trasversale si incontrano?
3. Scrivi l'inverso della frase: «Se una figura è un quadrato, allora ha quattro angoli retti.» L'inverso è vero?
4. Nella @fig:apl-zigzag, gli angoli in $C$ e $E$ diventano $55^\circ$ e $25^\circ$. Trova $\angle CPE$.
:::
