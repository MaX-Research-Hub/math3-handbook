---
title: Piramidi
source: content/S12-geometry-and-transformations/12-cones-and-spheres/01-cone-pyramids.md
source_hash: "e942c7c5"
translator: agent
reviewed_by: ""
---

Una [[pyramid|piramide]] ha una faccia che è un poligono, la sua base, e un punto esterno al piano della base, il suo vertice. Le altre facce sono triangoli che collegano i lati della base al vertice. In questa sezione troviamo il volume di una piramide. Prima lo indoviniamo con la sabbia, poi lo vediamo in un cubo, e infine lo dimostriamo.

## Le parti di una piramide

L'altezza $h$ di una piramide è la distanza dal vertice al piano della base, misurata perpendicolarmente alla base. Il punto del piano esattamente sotto il vertice è il piede dell'altezza. In una piramide retta, come nella @fig:cone-parts (a), il piede è il centro della base. In una piramide obliqua, come in (b), il piede può trovarsi fuori dalla base. L'altezza allora non è la lunghezza di nessuno spigolo.

::: figure fig:cone-parts {fig=s12-cone-parts width=0.9}
(a) Una piramide retta a base quadrata. L'altezza tratteggiata $h$ va dal vertice al centro della base, perpendicolarmente. (b) Una piramide obliqua. Il piede della sua altezza si trova fuori dalla base. (c) Un cono con raggio $r$ e altezza $h$.
:::

Una piramide prende il nome dalla sua base: una piramide triangolare poggia su un triangolo, una piramide quadrata su un quadrato. Una piramide triangolare ha quattro facce, e ognuna è un triangolo. Quindi ogni faccia può essere la sua base, con il vertice opposto come vertice della piramide.

## Un esperimento con la sabbia

Prendi una piramide cava a base quadrata e una scatola senza coperchio, di cartone, con la stessa base e la stessa altezza, come nella @fig:cone-sand (a). Riempi la piramide di sabbia asciutta e versa la sabbia nel parallelepipedo. Ripeti finché il parallelepipedo non è pieno.

::: figure fig:cone-sand {fig=s12-cone-sand width=0.85}
(a) Una piramide cava a base quadrata e una scatola cava con la stessa base e la stessa altezza. (b) La sabbia di una piramide piena riempie il parallelepipedo fino a un terzo della sua altezza.
:::

La sabbia di una piramide riempie il parallelepipedo fino a un terzo della sua altezza, come in (b). Tre piramidi di sabbia riempiono il parallelepipedo. Quindi la piramide sembra avere un terzo del volume del parallelepipedo. Un esperimento non è una dimostrazione, perché una misura con la sabbia non è mai esatta. Ma ci dà un'ipotesi da dimostrare.

## Tre piramidi formano un cubo

Prendi un cubo di spigolo $a$, e uno dei suoi vertici $V$. Tre facce del cubo si incontrano in $V$, e le altre tre facce non toccano $V$. Unisci $V$ a ogni vertice di queste tre facce lontane, come nella @fig:cone-cube-three (a). I piani tagliano il cubo in tre piramidi.

::: figure fig:cone-cube-three {fig=s12-cone-cube-three width=1.0}
(a) Un cubo di spigolo $a$. I piani dal vertice $V$ ai vertici delle tre facce lontane tagliano il cubo in tre piramidi. (b) Le tre piramidi accostate. Ognuna ha vertice $V$, una faccia del cubo come base, e altezza $a$.
:::

Ogni piramide ha una faccia quadrata del cubo come base e $V$ come vertice. La base ha area $a^2$. Uno spigolo del cubo va da $V$ alla base perpendicolarmente, quindi l'altezza è $a$. Una rotazione del cubo attorno alla sua diagonale principale per $V$ porta ogni piramide sulla successiva. Quindi le tre piramidi sono copie l'una dell'altra e hanno volumi uguali. Insieme riempiono il cubo, quindi ognuna ha volume
$$\frac{1}{3}a^3 = \frac{1}{3} \times a^2 \times a.$$
Questo è un terzo della base per l'altezza, come ci aveva detto la sabbia. Ora dimostriamo la stessa regola per ogni piramide.

## I tagli di una piramide

Taglia una piramide con un piano parallelo alla sua base, all'altezza $z$ sopra la base, come nella @fig:cone-sections. Il taglio è un poligono con un vertice su ogni spigolo laterale. Sembra la base, ma più piccola.

::: figure fig:cone-sections {fig=s12-cone-sections width=0.6}
Una piramide a base quadrata di altezza $h$, tagliata da un piano parallelo alla base all'altezza $z$. Il taglio (scuro) è a distanza $h - z$ dal vertice. È una copia più piccola della base.
:::

::: proposition prop:cone-section (Il taglio di una piramide)
Una piramide ha area della base $B$ e altezza $h$. Un piano parallelo alla base all'altezza $z$, con $0 \le z \le h$, taglia la piramide in una copia della base ridotta con fattore di scala
$$k = \frac{h - z}{h}.$$
Quindi il taglio ha area $k^2 B$.
:::

::: proof (Perché funziona)
Il piano è a distanza $h - z$ dal vertice, e la base è a distanza $h$ da esso. Scendi dal vertice lungo uno spigolo laterale. Incontri il piano dopo la frazione $\frac{h - z}{h}$ dello spigolo, perché lo spigolo scende con pendenza costante. Quindi ogni vertice del taglio è sul percorso dal vertice a un vertice della base, alla stessa frazione $k$ del percorso. È un'omotetia dal vertice con fattore di scala $k$, e per la @prop:simf-basic del Capitolo 6 dà una copia della base con tutte le lunghezze moltiplicate per $k$. Per S9, una copia con fattore di scala $k$ ha area $k \times k$ volte quella dell'originale.
:::

Alla base, $z = 0$ e $k = 1$, quindi il taglio è la base. Al vertice, $z = h$ e $k = 0$, quindi il taglio è un punto. A metà altezza, $k = \frac{1}{2}$, e il taglio ha un quarto dell'area della base.

Il fattore di scala dipende solo da $z$ e $h$, non dalla forma della base. Questo dà un modo per confrontare due piramidi.

::: proposition prop:cone-same-volume (Basi uguali, altezze uguali)
Due piramidi con basi di uguale area e altezze uguali hanno volumi uguali.
:::

::: proof
Metti le due piramidi sullo stesso pavimento. Siano $B$ l'area di ciascuna base e $h$ l'altezza di ciascuna. Un piano parallelo al pavimento all'altezza $z$ taglia ciascuna piramide in una figura di area $k^2 B$, con lo stesso $k = \frac{h - z}{h}$, per la @prop:cone-section. Sopra l'altezza $h$ il piano non taglia nessuna delle due piramidi. Quindi i tagli hanno aree uguali a ogni altezza, e il principio di Cavalieri (@prop:cyl-cavalieri) dice che i volumi sono uguali.
:::

Le due basi possono avere forme diverse. Una piramide a base quadrata e una piramide triangolare con la stessa area di base e la stessa altezza hanno lo stesso volume.

## Il volume di una piramide

::: theorem thm:cone-pyramid-volume (Il volume di una piramide)
Il **volume di una piramide** con area della base $B$ e altezza $h$ è
$$V = \frac{1}{3}Bh.$$
:::

::: proof
Sia prima la base un triangolo $ABC$. Costruisci su di esso un prisma triangolare $ABCA'B'C'$ di altezza $h$, come nella @fig:cone-prism-three (a). La sua faccia superiore $A'B'C'$ è una copia di $ABC$, e il prisma ha volume $Bh$ per il @thm:cyl-slanted-prism. Taglia il prisma lungo i piani $A'BC$ e $A'B'C$. Ottieni tre piramidi con basi triangolari, come in (b):

- $T_1 = ABCA'$, con base $ABC$ e vertice $A'$;
- $T_2 = BCB'A'$, con base $BCB'$ e vertice $A'$;
- $T_3 = CB'C'A'$, con base $CB'C'$ e vertice $A'$.

Guarda $T_3$ in un altro modo, con base $A'B'C'$ e vertice $C$. Allora $T_1$ e $T_3$ hanno basi di uguale area $B$, le due basi del prisma. Entrambe hanno altezza $h$, la distanza tra le due basi. Quindi $T_1$ e $T_3$ hanno volumi uguali per la @prop:cone-same-volume.

Ora guarda $T_2$ e $T_3$ con vertice $A'$. Le loro basi $BCB'$ e $CB'C'$ sono le due metà della faccia laterale $BCC'B'$, tagliata dalla sua diagonale $B'C$. La faccia laterale è un parallelogramma, quindi le due metà hanno aree uguali. Le due basi stanno nello stesso piano e hanno lo stesso vertice, quindi le due piramidi hanno la stessa altezza. Quindi anche $T_2$ e $T_3$ hanno volumi uguali.

Le tre piramidi hanno volumi uguali, e insieme riempiono il prisma. Quindi $T_1$ ha volume $\frac{1}{3}Bh$.

Consideriamo ora una piramide qualsiasi con area della base $B$ e altezza $h$. Una piramide triangolare con area della base $B$ e altezza $h$ ha volume $\frac{1}{3}Bh$, per la prima parte della dimostrazione. Per la @prop:cone-same-volume le due piramidi hanno volumi uguali.
:::

::: figure fig:cone-prism-three {fig=s12-cone-prism-three width=1.0}
(a) Un prisma triangolare $ABCA'B'C'$ tagliato lungo i piani $A'BC$ e $A'B'C$. (b) Le tre piramidi separate: $ABCA'$, $BCB'A'$ e $CB'C'A'$. Hanno volumi uguali.
:::

Il Capitolo 11 ha lasciato una domanda aperta nel riquadro @pit:cyl-only-base: una piramide e un parallelepipedo con la stessa base e la stessa altezza hanno volumi diversi. Ora sappiamo la risposta. La piramide ha un terzo del volume del parallelepipedo.

::: example ex:cone-giza (La Grande Piramide)
La Grande Piramide di Giza in Egitto fu costruita circa 4500 anni fa. È una piramide a base quadrata. La sua base misurava circa 230 m per lato, ed era alta circa 146 m. Il suo volume era circa
$$V = \frac{1}{3} \times 230^2 \times 146 = \frac{1}{3} \times 52\,900 \times 146 \approx 2\,570\,000\ \text{m}^3.$$
Questo è più di due milioni e mezzo di metri cubi di pietra.
:::

::: check chk:cone-pyramids
1. Una piramide a base quadrata ha lato di base 9 cm e altezza 10 cm. Trova il suo volume.
2. Una piramide ha volume $40\ \text{cm}^3$ e area della base $15\ \text{cm}^2$. Trova la sua altezza.
3. Nella @fig:cone-sections la piramide è alta 12 cm, e il piano è a 9 cm sopra la base. Quale frazione dell'area della base è l'area del taglio?
:::
