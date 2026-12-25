---
title: Piega e confronta
source: content/S7-shapes-area-and-volume/04-folding-and-turning/01-symm-fold.md
source_hash: "f66c443c"
translator: agent
reviewed_by: ""
---

La farfalla di Kim ha due metà che combaciano. In questa sezione impari un modo per controllarlo: piega la figura e guarda. Vedi anche dove va ciascun punto di una metà sull'altra metà.

## La prova della piega

Disegna una figura su un pezzo di carta e ritagliala. Piegala lungo una linea retta, in modo che una parte cada sull'altra. Poi guarda la figura piegata controluce.

- Se le due parti combaciano esattamente, senza carta che sporge, la piega è un **asse di simmetria** della figura. Il cuore nella @fig:symm-fold-test (a) è un esempio.
- Se un po' di carta sporge, la piega non è un asse di simmetria.

Una figura con almeno un asse di simmetria è **simmetrica**. L'asse di simmetria la divide in due metà uguali, per grandezza e per forma. Una metà è l'immagine simmetrica dell'altra metà.

::: figure fig:symm-fold-test {fig=s7-symm-fold-test width=0.8}
(a) La piega lungo il centro del cuore è un asse di simmetria. (b) La piega lungo il centro della L non lo è: l'immagine della parte destra, tratteggiata, non cade sulla parte sinistra.
:::

Nella @fig:symm-fold-test e in tutte le figure di questo capitolo, un asse di simmetria è disegnato come una linea di tratti e punti. Guarda la L in (b). La piega passa per il centro della figura, da cima a fondo. Ma quando pieghiamo, il piede della L sporge a sinistra e la parte alta sporge a destra. Una linea che passa per il centro di una figura non è sempre un asse di simmetria.

::: example ex:symm-cut-out (Ritaglia una figura simmetrica)
Piega un foglio di carta a metà. Disegna mezzo cuore sul foglio piegato, con il centro del cuore sulla piega. Taglia lungo la linea che hai disegnato, tutti e due gli strati insieme. Apri il foglio. Ottieni un cuore intero, e la piega è un asse di simmetria, perché le due metà sono state tagliate insieme. È così che si ritagliano le bambole di carta, le stelle e le maschere.
:::

## La prova dello specchio

Un piccolo specchio dà una seconda prova. Metti lo specchio diritto in piedi sulla pagina, lungo la linea che vuoi verificare. Guarda nello specchio da un lato. Vedi una metà della figura e la sua immagine nello specchio. Se questa immagine è uguale alla figura intera, la linea è un asse di simmetria. Questa prova è utile per le figure su un libro, che non possiamo piegare.

::: check chk:symm-fold
1. Piega un foglio A4 in modo che i lati corti si tocchino. La piega è un asse di simmetria del foglio? Trova una seconda piega che sia un asse di simmetria.
2. Scrivi una grande A maiuscola su un pezzo di carta. Dove puoi piegarla in modo che le due metà combacino?
3. Ben dice: «Una linea che passa per il centro di una figura è sempre un asse di simmetria.» Guarda la L nella @fig:symm-fold-test. Ha ragione?
:::

## Dove va un punto?

Quando pieghiamo lungo un asse di simmetria, ogni punto di una metà finisce su un punto dell'altra metà. Chiamiamo questo punto la sua immagine. Nella farfalla, ogni macchia di vernice ha stampato la sua immagine sull'altra ala. La @fig:symm-point-image mostra un triangolo ABC e la sua immagine $A'B'C'$. $A'$ si legge «A primo». È il punto dove finisce A.

::: figure fig:symm-point-image {fig=s7-symm-point-image width=0.6}
Un triangolo e la sua immagine simmetrica. Il [[line-segment|segmento]] da A alla sua immagine $A'$ incontra l'asse di simmetria in M, formando un angolo retto. I trattini indicano che AM e $MA'$ hanno la stessa lunghezza.
:::

Unisci A a $A'$ e misura. Fai lo stesso per B e $B'$, e per C e $C'$. Ogni volta trovi le stesse due cose.

::: proposition prop:symm-point-image (Un punto e la sua immagine)
Piega lungo una linea: un punto A finisce sul punto $A'$. Allora A e $A'$ sono alla stessa distanza dalla linea, da parti opposte. Il segmento $AA'$ è [[perpendicular|perpendicolare]] alla linea.
:::

::: proof (Perché funziona)
Il segmento $AA'$ incontra la linea in un punto: chiamalo M. M sta sulla piega, quindi la piega non lo sposta. Quando pieghiamo, A finisce su $A'$ e M resta dov'è. Quindi il segmento MA finisce sul segmento $MA'$, e i due hanno la stessa lunghezza. Anche l'angolo tra MA e la linea finisce sull'angolo tra $MA'$ e la linea, quindi questi due angoli sono uguali. Uno accanto all'altro, i due angoli formano un angolo piatto. Due angoli uguali che formano un angolo piatto sono angoli retti. È lo stesso motivo per cui l'angolo della tua squadra di carta era retto nel Capitolo 1.
:::

Così abbiamo un modo per disegnare l'immagine di un punto senza piegare. Dal punto, disegna un segmento fino alla linea, ad angolo retto con lei. Misuralo. Continua oltre la linea per la stessa lunghezza. L'estremità del segmento è l'immagine. I punti sull'asse di simmetria non si muovono: ciascuno è l'immagine di sé stesso.

::: example ex:symm-image-point (Disegna un'immagine)
Un punto P dista 3 cm da una linea, a sinistra. Dove si trova la sua immagine? Appoggia la squadretta sulla linea e disegna un segmento da P alla linea, ad angolo retto. È lungo 3 cm. Prolungalo di altri 3 cm a destra della linea. La nuova estremità è l'immagine $P'$. Il segmento $PP'$ è lungo 6 cm, e la linea lo taglia a metà.
:::

::: check chk:symm-image
1. Un punto dista 25 mm da un asse di simmetria. Quanto dista la sua immagine dal punto?
2. Disegna una linea e, da una parte, un triangolo. Disegna l'immagine del triangolo con un righello e una squadretta. Controlla il disegno con uno specchio.
3. Dove si trova l'immagine di un punto che sta sull'asse di simmetria?
:::
