---
title: "Orbite, echi e telescopi"
source: content/S24-precalculus/05-focus-directrix/05-fdx-orbits.md
source_hash: "e9dcf17e"
translator: agent
reviewed_by: ""
---

Le proprietà di riflessione e l'eccentricità non sono soltanto fatti su curve di carta. I pianeti si muovono su ellissi, le comete su ellissi, parabole e iperboli, e gli ingegneri costruiscono stanze, specchi e apparecchi medici che sfruttano i fuochi. Questa sezione raccoglie alcuni di questi usi.

## La prima legge di Keplero

Nel 1609 Johannes Kepler pubblicò il risultato di anni di lavoro sulle osservazioni di Marte [@oconnor1999ke]. L'orbita di Marte non è una circonferenza, come tutti avevano supposto fin dai tempi dei Greci. È un'ellisse, con il Sole in un fuoco. Kepler affermò lo stesso per ogni pianeta, ed è questa la sua prima legge. Isaac Newton dimostrò nel 1687 che questa segue dalla sua legge di gravitazione [@oconnor2000n]. Un corpo che si muove sotto l'attrazione del Sole, e di nient'altro, percorre una conica con il Sole in un fuoco. La dimostrazione richiede l'analisi, ma il risultato si può già usare.

Quale conica dipende dalla velocità del corpo. Un pianeta, o una cometa che ritorna, si muove su un'ellisse. Un corpo abbastanza veloce da fuggire per sempre dal Sole si muove su un'iperbole, e la parabola è il caso limite tra i due. La tabella elenca alcune eccentricità.

| corpo | Venere | Terra | Luna (intorno alla Terra) | Marte | Mercurio | Plutone | Cometa di Halley |
|---|---|---|---|---|---|---|---|
| $e$ | 0.007 | 0.017 | 0.055 | 0.093 | 0.206 | 0.249 | 0.967 |

Le orbite dei pianeti sono quasi circolari. Come nella tabella della @sec:fdx-ellipse-hyperbola, perfino l'orbita di Mercurio ha $\frac{b}{a} = \sqrt{1 - 0.206^2} \approx 0.979$. Ciò che rende visibile l'ellisse è la posizione del Sole, che si trova alla distanza $c = ae$ dal centro.

## Il punto più vicino e il punto più lontano

::: proposition prop:fdx-perihelion (Punti più vicino e più lontano)
Un corpo si muove su un'ellisse con semiasse maggiore $a$ ed eccentricità $e$, con il Sole in un fuoco. La sua distanza dal Sole è minima a un estremo dell'asse maggiore, dove vale $a(1 - e)$, e massima all'altro estremo, dove vale $a(1 + e)$.
:::

::: proof
Metti l'ellisse in posizione standard con il Sole in $F_2 = (c, 0)$. Per il @thm:con-ellipse-equation, un punto $(x, y)$ dell'ellisse dista $a - ex$ da $F_2$. Sull'ellisse, $x$ varia da $-a$ ad $a$, quindi questa distanza varia da $a - ea$ al vertice $(a, 0)$ ad $a + ea$ al vertice $(-a, 0)$.
:::

Per un pianeta questi punti sono il perielio e l'afelio, dal greco «vicino al Sole» e «lontano dal Sole». La somma delle due distanze è $2a$, la lunghezza dell'asse maggiore.

::: example ex:fdx-earth (L'orbita della Terra)
La Terra ha $a = 149.6$ milioni di km ed eccentricità $e = 0.0167$. Al perielio si trova a $149.6 \times 0.9833 \approx 147.1$ milioni di km dal Sole e all'afelio a $149.6 \times 1.0167 \approx 152.1$ milioni di km. Il perielio cade all'inizio di gennaio, nell'inverno boreale. Quindi le stagioni non dipendono dalla distanza, che cambia di appena il 3%, ma dall'inclinazione dell'asse della Terra.
:::

::: example ex:fdx-halley (La cometa di Halley)
La cometa di Halley ha semiasse maggiore $a = 17.8$ unità astronomiche (ua), dove 1 ua è la distanza media dalla Terra al Sole, ed eccentricità $e = 0.967$. La sua distanza minima è $17.8 \times 0.033 \approx 0.59$ ua, dentro l'orbita di Venere. La sua distanza massima è $17.8 \times 1.967 \approx 35$ ua, oltre l'orbita di Nettuno. La terza legge di Keplero dice che il periodo in anni è $a^{3/2}$ quando $a$ è in ua, e $17.8^{3/2} \approx 75$ anni. La @fig:fdx-orbits disegna l'orbita in scala.
:::

::: figure fig:fdx-orbits {fig=s24-fdx-orbits width=0.55}
L'orbita della cometa di Halley in scala, con il Sole $S$ in un fuoco. Le circonferenze sono le orbite quasi circolari della Terra, Giove, Saturno e Nettuno (raggi 1, 5.2, 9.5 e 30.1 ua). La cometa arriva più vicino al Sole della Terra e si allontana oltre Nettuno.
:::

Edmond Halley usò la teoria di Newton per dimostrare che le comete del 1531, 1607 e 1682 erano un unico corpo su un'unica ellisse, e ne predisse il ritorno. La cometa tornò nel 1758, dopo la sua morte, come aveva detto.

Nel 2017 un telescopio alle Hawaii individuò un oggetto, ora chiamato 'Oumuamua, che passò accanto al Sole lungo un'iperbole con $e \approx 1.2$. Un corpo su un'iperbole passa accanto al Sole una sola volta e poi se ne allontana per sempre. 'Oumuamua è il primo oggetto noto arrivato da fuori del sistema solare.

## Le gallerie dei sussurri

Una stanza con pavimento ellittico e pareti lisce ha una proprietà strana. Un sussurro in un fuoco si sente nell'altro fuoco, a molti metri di distanza, mentre chi si trova in mezzo non sente nulla. La @prop:fdx-ellipse-reflection spiega metà del fenomeno: ogni raggio sonoro da $F_1$ che colpisce la parete viene riflesso verso $F_2$, come nella @fig:fdx-gallery. La definizione di ellisse spiega l'altra metà. Ogni percorso di questo tipo ha lunghezza $PF_1 + PF_2 = 2a$, quindi tutti gli echi impiegano lo stesso tempo e arrivano insieme, e si sommano in un suono nitido.

::: figure fig:fdx-gallery {fig=s24-fdx-gallery width=0.6}
Una stanza ellittica con i fuochi $F_1$ e $F_2$. Il suono da $F_1$ colpisce la parete in molti punti, e ogni eco va a $F_2$. Tutti i percorsi hanno la stessa lunghezza $2a$.
:::

::: example ex:fdx-gallery-room (Dove mettersi)
Una sala ellittica è lunga 30 m e larga 18 m. Allora $a = 15$ e $b = 9$, quindi $c = \sqrt{225 - 81} = 12$. Le due persone che parlano devono mettersi sull'asse maggiore, a 12 m dal centro, cioè a 3 m dalle pareti di fondo. Ogni eco percorre $2a = 30$ m. A 340 m al secondo questo richiede circa $0.09$ secondi, lo stesso per tutti.
:::

La stessa idea viene usata in medicina. Un litotritore spezza i calcoli renali senza chirurgia. Genera un'onda d'urto in un fuoco di un riflettore a forma di mezzo ellissoide. Il paziente si dispone in modo che il calcolo si trovi nell'altro fuoco, dove tutte le onde riflesse convergono, mentre i tessuti lungo il percorso ricevono solo una parte debole dell'onda.

## Antenne e telescopi

Un satellite televisivo si trova a circa 36 000 km. Su tutta l'apertura di un'antenna, i raggi che vi giungono sono paralleli, quindi un'antenna parabolica con l'asse puntato verso il satellite li raccoglie nel fuoco, per il @thm:fdx-reflection. Un radiotelescopio funziona allo stesso modo, con un'antenna di centinaia di metri di diametro. Un forno solare usa uno specchio parabolico per concentrare la luce solare su una pentola posta nel fuoco. Una torcia o un faro lo usa al contrario, con la lampadina nel fuoco.

Un grande telescopio ottico spesso usa due specchi. Nel progetto di Laurent Cassegrain, del 1672, la luce di una stella cade su un grande specchio parabolico e si dirige verso il suo fuoco $F$. Prima di arrivarci, colpisce un piccolo specchio convesso a forma di iperbole, che ha un fuoco in $F$. Un raggio diretto verso un fuoco di un'iperbole viene riflesso verso l'altro fuoco. Questo secondo fuoco sta dietro un foro al centro del grande specchio, dove si trova l'occhio o la fotocamera. I due specchi ripiegano un telescopio lungo in un tubo corto.

::: check chk:fdx-orbits
1. Mercurio ha $a = 57.9$ milioni di km ed $e = 0.206$. Trova le sue distanze minima e massima dal Sole.
2. Una galleria dei sussurri ellittica è lunga 26 m e larga 10 m. Dove devono mettersi le due persone?
3. Una cometa si muove su una parabola attorno al Sole. Tornerà?
:::
