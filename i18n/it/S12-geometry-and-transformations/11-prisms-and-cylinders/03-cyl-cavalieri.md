---
title: Spingere una pila
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/03-cyl-cavalieri.md
source_hash: "5b835aeb"
translator: agent
reviewed_by: ""
---

La dimostrazione del @thm:cyl-prism-volume taglia un prisma retto in pezzi di parallelepipedi. Un prisma obliquo non si divide facilmente in parallelepipedi. In questa sezione ne troviamo il volume con una pila di carta.

## Una pila di carta

Prendi 16 fogli di carta uguali e mettili in una pila ordinata: un parallelepipedo, come nella @fig:cyl-paper (a). Ora spingi la pila da un lato, in modo che ogni foglio scivoli un po' rispetto al foglio che ha sotto. Se ogni foglio si sposta della stessa quantità, la pila diventa un prisma obliquo, come in (b). Se gli spostamenti sono diversi, i lati della pila diventano curvi, come in (c).

::: figure fig:cyl-paper {fig=s12-cyl-paper width=0.9}
Tre pile degli stessi 16 fogli di carta, con la stessa altezza. (a) Una pila dritta è un parallelepipedo. (b) Ogni foglio è spinto verso destra della stessa quantità, e la pila diventa un prisma obliquo. (c) I fogli sono spinti di quantità diverse, e i lati diventano curvi.
:::

Le tre pile hanno lo stesso volume. Sono fatte degli stessi fogli, e una spinta non cambia il volume di un foglio. Hanno anche la stessa altezza, e ogni foglio, alla sua altezza, è una sezione sottile con la stessa area.

Ora immagina fogli sempre più sottili. La pila diventa un solido, e ogni foglio diventa una sezione. Questo porta a una regola che confronta due solidi dalle loro sezioni. La regola porta il nome del matematico italiano Bonaventura Cavalieri, che la pubblicò nel 1635.

## Il principio di Cavalieri

::: proposition prop:cyl-cavalieri (Il principio di Cavalieri, un fatto fondamentale)
Due solidi sono compresi tra due piani paralleli. Supponiamo che ogni piano parallelo a questi due piani tagli i due solidi in sezioni di area uguale. Allora i due solidi hanno volumi uguali.
:::

Il **principio di Cavalieri** è un fatto fondamentale in questo libro, senza dimostrazione. La pila di carta lo rende credibile. Una dimostrazione richiede una definizione precisa del volume per i solidi con facce curve, e arriva in libri successivi con gli integrali.

La @fig:cyl-cavalieri mostra come usiamo il principio. Metti i due solidi su un pavimento, così che il pavimento sia il piano inferiore, e confronta le sezioni di ogni piano parallelo al pavimento. I due solidi possono avere forme diverse. Solo le aree delle sezioni a ogni altezza devono coincidere.

::: figure fig:cyl-cavalieri {fig=s12-cyl-cavalieri width=0.75}
Un parallelepipedo con base quadrata di lato 2 e un cilindro obliquo stanno sullo stesso pavimento e hanno la stessa altezza. Un piano parallelo al pavimento taglia il parallelepipedo in un quadrato e il cilindro in un cerchio. Entrambe le sezioni (scure) hanno area 4. Lo stesso vale a ogni altezza, quindi i due solidi hanno volumi uguali.
:::

## Il volume di un prisma obliquo

::: theorem thm:cyl-slanted-prism (Il volume di un prisma obliquo)
Un prisma obliquo con area della base $B$ e altezza $h$ ha volume
$$V = Bh.$$
Qui $h$ è la distanza tra i piani delle due basi, misurata perpendicolarmente a essi.
:::

::: proof
Metti il prisma obliquo su una base, su un pavimento. Accanto, metti un prisma retto con la stessa base e la stessa altezza $h$. Per la @prop:cyl-same-section, ogni piano parallelo al pavimento taglia ogni prisma in una copia della base, quindi entrambe le sezioni hanno area $B$. Sopra l'altezza $h$ e sotto il pavimento il piano non taglia nessuno dei due prismi. Per il principio di Cavalieri i due prismi hanno volumi uguali. Il prisma retto ha volume $Bh$ per il @thm:cyl-prism-volume.
:::

Quindi la regola «base per altezza» vale per ogni prisma, retto o obliquo. Ora possiamo rispondere alla domanda iniziale. Le due pile di monete nella @fig:cyl-opening hanno la stessa altezza, e a ogni altezza hanno una moneta della stessa dimensione. Quindi hanno lo stesso volume di metallo, come ci aspettavamo.

::: example ex:cyl-leaning-block (Un blocco inclinato)
Un blocco di legno è un prisma obliquo. Ogni base è un rettangolo di 4 cm per 3 cm, e gli spigoli laterali obliqui misurano 10 cm. Il blocco è inclinato, quindi la base superiore è solo 8 cm sopra quella inferiore. La base ha area $B = 4 \times 3 = 12\ \text{cm}^2$ e l'altezza è $h = 8$ cm, quindi $V = 12 \times 8 = 96\ \text{cm}^3$.
:::

::: pitfall pit:cyl-slant-length (Lo spigolo obliquo non è l'altezza)
Nell'@ex:cyl-leaning-block, Ben calcola $12 \times 10 = 120\ \text{cm}^3$. Usa la lunghezza di uno spigolo obliquo come altezza. Ma il blocco è una pila spinta di rettangoli sottili di $12\ \text{cm}^2$, e la pila è alta solo 8 cm. Il volume è $96\ \text{cm}^3$.
:::

Il principio richiede aree uguali a ogni altezza. Basi uguali e altezze uguali non bastano.

::: pitfall pit:cyl-only-base (Basi uguali non bastano)
Una piramide a base quadrata e un parallelepipedo hanno la stessa base quadrata e la stessa altezza. Le loro sezioni a livello del pavimento hanno aree uguali. Ma le sezioni della piramide diventano più piccole man mano che si sale, mentre quelle del parallelepipedo no. Quindi il principio di Cavalieri qui non dice nulla, e i volumi sono diversi. Il Capitolo 12 (@thm:cone-pyramid-volume) mostra che la piramide ha un terzo del volume del parallelepipedo.
:::

::: example ex:cyl-two-prisms (Forme diverse, volumi uguali)
Un prisma poggia su un triangolo rettangolo con cateti 6 cm e 4 cm, e un parallelepipedo poggia su un rettangolo di 4 cm per 3 cm. Entrambi sono alti 5 cm. Il triangolo ha area $\frac{6 \times 4}{2} = 12\ \text{cm}^2$, e anche il rettangolo ha area $12\ \text{cm}^2$. Quindi a ogni altezza le due sezioni hanno area $12\ \text{cm}^2$, e i due solidi hanno lo stesso volume, $12 \times 5 = 60\ \text{cm}^3$.
:::

::: check chk:cyl-cavalieri
1. Un prisma obliquo ha una base di area $20\ \text{cm}^2$. La sua base superiore è 6 cm sopra quella inferiore, e i suoi spigoli obliqui misurano 7 cm. Trova il suo volume.
2. Due solidi stanno su un pavimento e hanno la stessa altezza. A ogni altezza, la sezione del primo solido è un quadrato di area $9\ \text{cm}^2$, e la sezione del secondo è un triangolo di area $9\ \text{cm}^2$. Che cosa sai sui loro volumi?
3. Le tre pile della @fig:cyl-paper hanno la stessa area della superficie? Indica un motivo.
:::
