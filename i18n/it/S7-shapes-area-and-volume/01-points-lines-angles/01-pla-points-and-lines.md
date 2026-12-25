---
title: Punti, segmenti, rette e semirette
source: content/S7-shapes-area-and-volume/01-points-lines-angles/01-pla-points-and-lines.md
source_hash: "008ce948"
translator: agent
reviewed_by: ""
---

Ogni figura di questo libro è fatta di punti e di percorsi diritti. In questa sezione impari i nomi di queste parti, come disegnarle e come chiamarle con le lettere.

## Punti

Un **punto** indica un luogo. Non ha lunghezza né larghezza. Ci dice dove, e nient'altro. Sulla carta mostriamo un punto con un puntino, e gli diamo una lettera maiuscola come nome. Le stelle nella @fig:pla-opening segnano i punti A, B, C e D.

## Segmenti

I percorsi di Kim nella @fig:pla-opening si fermano alle stelle. Un **segmento** è il percorso diritto tra due punti. I due punti sono i suoi estremi. Chiamiamo un segmento con le lettere dei suoi due estremi, così il percorso da A a B è il segmento AB. Lo stesso percorso è anche il segmento BA.

Un segmento ha una [[length|lunghezza]]. Lo misuri con un righello, come nella S2, Capitolo 9: metti lo 0 su un estremo e leggi la tacca all'altro estremo. I lati di un [[triangle|triangolo]] e di un [[square|quadrato]] sono segmenti.

## Rette e semirette

La linea del mare nella @fig:pla-opening non finisce. In matematica una **retta** è un percorso diritto che va avanti all'infinito in entrambe le direzioni. Non ha estremi, quindi non ha lunghezza. Possiamo disegnare solo una parte di una retta. Allora disegniamo una parte e mettiamo una punta di freccia a ogni estremità. Le punte di freccia dicono: «Qui si va avanti.» Chiamiamo una retta con due dei suoi punti, così la retta per C e D è la retta CD.

Il fascio di luce del faro sta a metà strada tra i due. Comincia dalla lampada e va avanti in una direzione. Una **semiretta** è un percorso diritto che comincia da un punto e va avanti all'infinito in una direzione. La disegniamo con una punta di freccia. Chiamiamo una semiretta con il suo punto iniziale e un altro suo punto, e il punto iniziale viene per primo. La @fig:pla-three-kinds mostra i tre tipi di percorso diritto.

::: figure fig:pla-three-kinds {fig=s7-pla-three-kinds width=0.85}
(a) Il segmento AB si ferma a entrambi gli estremi. (b) La retta CD va oltre entrambi i punti. (c) La semiretta EF comincia in E e va oltre F.
:::

::: pitfall pit:pla-ray-order (Il punto iniziale di una semiretta viene per primo)
Il segmento AB e il segmento BA sono lo stesso percorso. Ma la semiretta EF e la semiretta FE non sono la stessa cosa. La semiretta EF comincia in E, passa per F e va avanti. La semiretta FE comincia in F, passa per E e va avanti, nell'altra direzione. Quindi quando nomi una semiretta, scrivi il punto iniziale per primo.
:::

::: example ex:pla-name-paths (Dare un nome ai percorsi)
Nella @fig:pla-opening Kim disegna quattro segmenti: AB, BC, CD e DA. Il fascio di luce è una semiretta: comincia dalla lampada. Se chiamiamo la lampada L e una stella sul fascio S, il fascio è la semiretta LS. La linea del mare è una retta, perché va avanti in entrambe le direzioni.
:::

## Due punti, una retta

Segna due punti su un foglio e disegna una retta che passa per tutti e due. Ora prova a disegnare una seconda retta per gli stessi due punti. Non puoi: cade sulla prima. Per due punti passa esattamente una retta.

Per questo a un muratore bastano due paletti e un filo teso per segnare un muro diritto.

## Quanti segmenti?

Kim può unire ogni stella a ciascuna delle altre. Quanti segmenti ci sono? La @fig:pla-count-segments mostra la risposta per 2, 3, 4 e 5 punti.

::: figure fig:pla-count-segments {fig=s7-pla-count-segments width=0.8}
Ogni coppia di punti unita da un segmento. Mai tre punti sono sulla stessa retta.
:::

Possiamo contare i segmenti senza un disegno.

::: proposition prop:pla-count-segments (Contare i segmenti)
Prendi alcuni punti, mai tre sulla stessa retta, e unisci ogni coppia con un segmento. Quando ci sono $n$ punti, ci sono $n \times (n - 1) \div 2$ segmenti.
:::

::: proof (Perché funziona)
Mettiti su uno dei punti. È unito a ogni altro punto, quindi lì cominciano $n - 1$ segmenti. Ci sono $n$ punti, quindi se contiamo i segmenti in ogni punto, contiamo $n \times (n - 1)$ estremi di segmenti. Ma ogni segmento ha due estremi, quindi contiamo ogni segmento due volte. Quindi il numero di segmenti è la metà di $n \times (n - 1)$, che è $n \times (n - 1) \div 2$.
:::

Per le 4 stelle di Kim, la regola dà $4 \times 3 \div 2 = 6$ segmenti. Questi sono i 4 lati dell'aquilone, AB, BC, CD e DA, e altri 2, AC e BD. Per 5 punti dà $5 \times 4 \div 2 = 10$, come nella @fig:pla-count-segments.

::: check chk:pla-points
1. Disegna un segmento PQ lungo 6 cm. Poi disegna la semiretta QP. Da che parte punta la sua freccia?
2. Una retta è più lunga di un segmento? Spiega perché.
3. Sei città si trovano vicino a un lago, e mai tre sono sulla stessa retta. Una strada unisce ogni coppia di città. Quante strade ci sono?
:::
