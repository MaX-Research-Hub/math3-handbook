---
title: Il circocentro
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/02-ctr-circumcentre.md
source_hash: "86ccb5eb"
translator: agent
reviewed_by: ""
---

Tre villaggi vogliono scavare un unico pozzo che si trovi alla stessa distanza da tutti e tre. Dove dovrebbero scavarlo? Un punto equidistante da due villaggi $A$ e $B$ sta sull'asse del segmento $AB$, per il @thm:iso-perp-bisector. Quindi il pozzo deve trovarsi sugli assi di tutti e tre i lati del triangolo $ABC$. Il Capitolo 8 ha trovato il punto in cui due di questi assi si incontrano, come centro della circonferenza per $A$, $B$ e $C$ (@prop:cir-three-points). Il teorema aggiunge la terza retta: i tre assi hanno sempre un punto in comune.

::: theorem thm:ctr-circumcentre (Gli assi sono concorrenti)
Gli assi dei tre lati di un triangolo $ABC$ si incontrano in un punto $O$, e $OA = OB = OC$. È l'unico punto equidistante da $A$, $B$ e $C$.
:::

::: proof
Sia $m$ l'asse del segmento $AB$ e sia $n$ l'asse del segmento $BC$. I punti $A$, $B$, $C$ non sono allineati, quindi per la @prop:cir-three-points le rette $m$ e $n$ si incontrano in un punto $O$.

Poiché $O$ sta su $m$, si ha $OA = OB$, e poiché $O$ sta su $n$, si ha $OB = OC$ (@thm:iso-perp-bisector). Quindi $OA = OC$ e, per lo stesso teorema, $O$ sta sull'asse del segmento $CA$. Quindi i tre assi si incontrano in $O$.

Se un punto $P$ soddisfa $PA = PB = PC$, allora $P$ sta su $m$ e su $n$. Due rette distinte si incontrano al massimo una volta (@thm:prf-lines-meet-once), quindi $P = O$.
:::

La circonferenza di centro $O$ e raggio $OA$ passa per $A$, $B$ e $C$.

::: definition def:ctr-circumcentre (Circocentro e circonferenza circoscritta)
Il punto $O$ del @thm:ctr-circumcentre è il **circocentro** del triangolo $ABC$. La circonferenza di centro $O$ passante per i tre vertici è la **circonferenza circoscritta** del triangolo, e il suo raggio $R = OA$ è il raggio della circonferenza circoscritta.
:::

Il termine deriva dal latino *circum*, attorno: la circonferenza circoscritta avvolge il triangolo. Per la @prop:cir-three-points, è l'unica circonferenza passante per i tre vertici.

Tre punti allineati non stanno su alcuna circonferenza, perché una retta incontra una circonferenza al massimo in due punti (@cor:cir-line-twice; l'@exr:ctr-collinear dà una seconda dimostrazione). Una circonferenza per tre punti quasi allineati ha un raggio enorme.

::: example ex:ctr-well (Tre villaggi)
Tre villaggi $A$, $B$ e $C$ si trovano ai vertici di un triangolo con $AB = 10$ km, $BC = 8$ km e $CA = 6$ km. Poiché $6^2 + 8^2 = 10^2$, l'angolo in $C$ è retto (l'inverso del teorema di Pitagora, volume S12). Il pozzo equidistante dai tre villaggi è il circocentro. Per la @prop:ctr-right-triangle qui sotto, è il punto medio di $AB$, e ogni villaggio dista 5 km dal pozzo.
:::

## Dove si trova il circocentro?

La @fig:ctr-circumcentre mostra il circocentro di tre triangoli. In un triangolo acutangolo si trova all'interno, in un triangolo rettangolo si trova sul lato maggiore, e in un triangolo ottusangolo si trova all'esterno.

::: figure fig:ctr-circumcentre {fig=s16-ctr-circumcentre width=0.98}
Gli assi dei lati, tratteggiati, si incontrano nel circocentro $O$. (a) Un triangolo acutangolo: $O$ è interno. (b) Un triangolo rettangolo con l'angolo retto in $C$: $O$ è il punto medio di $AB$. (c) Un triangolo ottusangolo con l'angolo ottuso in $C$: $O$ è esterno, dalla parte di $AB$ opposta a $C$.
:::

Dimostriamo il caso del triangolo rettangolo con il teorema della corda dei punti medi.

::: proposition prop:ctr-right-triangle (Il circocentro di un triangolo rettangolo)
Sia $ABC$ un triangolo con angolo retto in $C$ e sia $M$ il punto medio dell'ipotenusa $AB$. Allora $M$ è il circocentro: $MA = MB = MC$.
:::

::: proof
La circonferenza di diametro $AB$ ha centro $M$ e, per il @cor:cir-semicircle (b), passa per $C$. Quindi $MA = MB = MC$.

Ecco una seconda dimostrazione, con il teorema della corda dei punti medi. Sia $N$ il punto medio di $BC$. Per il teorema della corda dei punti medi (@thm:pgm-midpoint) nel triangolo $BAC$, la retta $MN$ è parallela ad $AC$. La retta $BC$ è perpendicolare ad $AC$, quindi è perpendicolare anche a $MN$ (@cor:pll-perp-to-parallel). Quindi $MN$ è la retta per il punto medio $N$ di $BC$ perpendicolare a $BC$, cioè l'asse del segmento $BC$, e $MB = MC$ (@thm:iso-perp-bisector). Inoltre $MA = MB$, perché $M$ è il punto medio di $AB$.
:::

Quindi in un triangolo rettangolo la mediana relativa all'ipotenusa è metà dell'ipotenusa. Vale anche l'inverso. Se il circocentro di un triangolo sta sul lato $AB$, allora $AB$ è un diametro della circonferenza circoscritta, e l'angolo in $C$ è retto per il @cor:cir-semicircle (a). L'@exr:ctr-right-converse lo dimostra di nuovo senza circonferenze. Con il teorema dell'angolo alla circonferenza (@thm:cir-inscribed) si possono dimostrare anche i casi (a) e (c) della @fig:ctr-circumcentre (@exr:ctr-circumcentre-position).

::: check chk:ctr-circumcentre
1. Un triangolo rettangolo ha i cateti di 5 cm e 12 cm. Trova il suo raggio della circonferenza circoscritta.
2. Quale risultato del Capitolo 8 usa la dimostrazione del @thm:ctr-circumcentre, e per quale passo?
3. Perché non è necessario dimostrare che il terzo asse incontra $m$ e $n$?
4. I punti $A$, $B$, $C$ stanno su una circonferenza di centro $P$. Spiega perché $P$ sta sull'asse del segmento $AC$.
:::
