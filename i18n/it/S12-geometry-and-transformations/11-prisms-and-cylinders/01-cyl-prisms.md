---
title: Prismi e sezioni
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/01-cyl-prisms.md
source_hash: "f9529e1f"
translator: agent
reviewed_by: ""
---

Una matita, una barretta di cioccolato triangolare e una stanza sono prismi. In questa sezione ripassi le parti di un prisma da S7, e tagli i prismi con piani.

## La base e l'altezza

In S7, Capitolo 11, un [[prism|prisma]] ha due facce opposte che sono lo stesso poligono, e un rettangolo per ogni lato di questo poligono. In questo capitolo chiamiamo base del prisma una qualsiasi di queste due facce. Indichiamo con $B$ l'area della base. L'altezza $h$ del prisma è la distanza tra le due basi.

Guarda la @fig:cyl-parts. Il primo prisma sta in piedi su una base, quindi le sue basi sono in basso e in alto. Il secondo prisma ha la forma di una casa ed è sdraiato sul fianco. La sua base è la facciata della casa, un pentagono, non il rettangolo sul pavimento. La sua altezza è la lunghezza della casa.

::: figure fig:cyl-parts {fig=s12-cyl-parts width=0.8}
(a) Un prisma retto a base triangolare. La faccia superiore è una base $B$, e $h$ è l'altezza. (b) Un prisma a forma di casa, sdraiato sul fianco. La sua base $B$ è il pentagono davanti, e la sua altezza $h$ è la lunghezza.
:::

Per trovare la base di un prisma, cerca due facce che sono lo stesso poligono e si trovano una di fronte all'altra. Se il prisma ha più di una coppia così, come un parallelepipedo rettangolo, puoi scegliere qualsiasi coppia. Un parallelepipedo rettangolo ha tre coppie di rettangoli uguali, quindi ogni faccia può essere la sua base.

Le facce laterali dei prismi di S7 sono rettangoli. Questi prismi sono retti: gli spigoli laterali formano un angolo retto con le basi. Più avanti in questo capitolo spingiamo di lato la base superiore di un prisma. Allora le facce laterali diventano parallelogrammi, e il prisma si inclina. Lo chiamiamo prisma obliquo. La sua altezza è comunque la distanza tra i piani delle due basi, misurata perpendicolarmente a essi.

## Tagliare un solido

Taglia una pagnotta, un cetriolo o una barretta di cioccolato con un coltello. La faccia piana che vedi è la forma del taglio.

::: definition def:cyl-cross-section (Sezione)
Una **sezione** di un solido è la figura piana che si ottiene quando un piano taglia il solido.
:::

Un solido ha molte sezioni, una per ogni piano che lo taglia. Per un prisma i piani più utili sono paralleli alla base. La @fig:cyl-cross-section mostra un prisma a base pentagonale regolare e un cilindro. Un piano parallelo alla base taglia ciascun solido in una figura che è una copia della base.

::: figure fig:cyl-cross-section {fig=s12-cyl-cross-section width=0.8}
Solidi tagliati da un piano parallelo alla base (tratteggiato). (a) La sezione di un prisma a base pentagonale è un pentagono uguale alle basi. (b) La sezione di un cilindro è un cerchio uguale alle basi.
:::

::: proposition prop:cyl-same-section (Sezioni di un prisma)
Ogni sezione di un prisma fatta da un piano parallelo alla sua base ha la stessa forma e le stesse dimensioni della base. Quindi ogni sezione così ha area $B$. Questo vale per i prismi retti e per i prismi obliqui.
:::

::: proof
La faccia superiore del prisma è la base spostata con una [[translation|traslazione]]. Ogni spigolo laterale unisce un vertice $P$ della base al vertice $P'$ della faccia superiore, e tutti gli spigoli laterali sono paralleli e hanno la stessa lunghezza. Un piano parallelo alla base, alla quota $t$ sopra di essa, taglia ogni spigolo laterale nella stessa frazione $\frac{t}{h}$ della sua lunghezza. Quindi ogni vertice della sezione è un vertice della base, traslato della stessa traslazione: la frazione $\frac{t}{h}$ della traslazione dalla base alla faccia superiore. I lati della sezione stanno sulle facce laterali, e ciascuno unisce due vertici traslati. Quindi la sezione è la base spostata con una traslazione. Una traslazione conserva tutte le lunghezze e tutti gli angoli, come le traslazioni del piano della @sec:mov-slides. Quindi la sezione è una copia della base e la sua area è $B$.
:::

La dimostrazione funziona perché gli spigoli laterali sono paralleli. Un solido con spigoli che convergono, come una piramide, ha sezioni che diventano più piccole verso l'alto. Una piramide non è un prisma.

::: example ex:cyl-which-prisms (Prisma o non prisma?)
- Una matita nuova con sei facce piane è un prisma. La sua base è un esagono.
- Un mattone è un prisma. Ognuna delle sue facce può essere la base.
- Una lattina non è un prisma, perché le sue basi sono cerchi e la superficie laterale è curva. È un cilindro.
- Una piramide a base quadrata non è un prisma. Un taglio parallelo alla sua base è un quadrato, ma il quadrato diventa più piccolo man mano che il taglio sale.
:::

::: pitfall pit:cyl-floor-base (La faccia sul pavimento)
Tom dice che la base della casa nella @fig:cyl-parts (b) è il rettangolo sul pavimento. Ma i tagli paralleli al pavimento sono rettangoli di larghezze diverse, perché il tetto si restringe. La base deve essere una faccia le cui copie riempiono il solido: qui è il pentagono davanti.
:::

Altre sezioni di un prisma possono avere altre forme. Taglia un cubo con un piano per i tre vertici vicini a uno stesso vertice, e la sezione è un triangolo. Taglialo a metà con un taglio obliquo, e la sezione può essere un esagono. In questo capitolo usiamo solo i tagli paralleli alla base.

::: check chk:cyl-prisms
1. Una barretta di cioccolato è un prisma a base triangolare lungo 20 cm. Qual è la sua base, e qual è la sua altezza?
2. Un parallelepipedo rettangolo misura 5 cm per 4 cm per 3 cm. Indica le tre coppie di facce che possono essere la sua base, e di' l'altezza per ciascuna.
3. Un cubo con spigoli di 4 cm è tagliato da un piano parallelo alla faccia inferiore, a 1 cm da essa. Qual è la forma della sezione, e qual è la sua area?
:::
