---
title: Il volume di un cilindro
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/04-cyl-cylinder-volume.md
source_hash: "f455e9a2"
translator: agent
reviewed_by: ""
---

Una lattina, un tubo dell'acqua, una moneta e una torre rotonda sono cilindri. In questa sezione confrontiamo un cilindro con un parallelepipedo rettangolo mediante il principio di Cavalieri, e ne troviamo il volume.

## Le parti di un cilindro

Un [[cylinder|cilindro]] ha due basi che sono cerchi uguali in piani paralleli, e una superficie curva laterale che le unisce. Il raggio $r$ del cilindro è il raggio di una base. La retta per i centri delle due basi è l'asse. L'altezza $h$ è la distanza tra i piani delle due basi, misurata perpendicolarmente a essi.

In un cilindro retto l'asse è perpendicolare alle basi, come nella @fig:cyl-parts-cylinder (a). Allora l'altezza è la lunghezza dell'asse. In un cilindro obliquo l'asse è inclinato, come nella (b), e l'altezza è più corta del lato obliquo.

::: figure fig:cyl-parts-cylinder {fig=s12-cyl-parts-cylinder width=0.8}
(a) Un cilindro retto con raggio $r$ e altezza $h$. L'asse tratteggiato unisce i centri delle due basi. (b) Un cilindro obliquo. La sua altezza $h$ è la distanza dalla base superiore al piano della base inferiore, misurata perpendicolarmente a esso.
:::

Un cilindro non è un prisma, perché le sue basi non sono poligoni. Ma le sue sezioni si comportano come quelle di un prisma. Un piano parallelo alle basi taglia il cilindro secondo un cerchio di raggio $r$, uguale alle basi, come hai visto nella @fig:cyl-cross-section (b). Il motivo è lo stesso della @prop:cyl-same-section: il taglio è una copia della base inferiore, spostata con una traslazione.

## Ancora l'area del cerchio

In S7, Capitolo 9, hai tagliato un cerchio di raggio $r$ in molti settori uguali e li hai disposti affiancati con le punte alternate in alto e in basso, come nella @fig:cyl-disc (a). I settori formano una figura che è quasi un rettangolo. La sua altezza è $r$ e la sua lunghezza è metà della circonferenza, $\pi r$. Con sempre più settori la figura si avvicina sempre di più al rettangolo, così il cerchio ha area $\pi r \times r = \pi r^2$, come dice la @prop:disc-area.

::: figure fig:cyl-disc {fig=s12-cyl-disc width=0.9}
(a) Un cerchio di raggio $r$ diviso in 16 settori forma quasi un rettangolo lungo $\pi r$ e alto $r$. (b) Un cilindro di raggio $r$ e un parallelepipedo rettangolo con base $\pi r$ per $r$ poggiano sullo stesso pavimento e hanno la stessa altezza. Un piano li taglia entrambi in figure di area $\pi r^2$ (in scuro).
:::

## Il volume

::: theorem thm:cyl-cylinder-volume (Il volume di un cilindro)
Il **volume di un cilindro** di raggio $r$ e altezza $h$ è
$$V = \pi r^2 h.$$
Questo vale per i cilindri retti e per quelli obliqui.
:::

::: proof
Metti il cilindro su una base, sul pavimento. Accanto, metti un parallelepipedo rettangolo di altezza $h$ la cui base è un rettangolo di lati $\pi r$ e $r$, come nella @fig:cyl-disc (b). Ogni piano parallelo al pavimento, tra il pavimento e l'altezza $h$, taglia il cilindro secondo un cerchio di raggio $r$, di area $\pi r^2$. Taglia il parallelepipedo secondo un rettangolo di lati $\pi r$ e $r$, di area $\pi r \times r = \pi r^2$. Per il principio di Cavalieri i due solidi hanno volumi uguali. Il parallelepipedo ha volume $\pi r \times r \times h = \pi r^2 h$.
:::

La base del cilindro ha area $B = \pi r^2$. Quindi la regola per il cilindro è ancora una volta la regola del prisma: il volume è l'area della base per l'altezza.

::: example ex:cyl-can (Una lattina)
La lattina della @fig:cyl-can-pipe (a) è larga 7 cm e alta 11 cm. Il suo raggio è metà della larghezza, $r = 3.5$ cm. Quindi
$$V = \pi \times 3.5^2 \times 11 = \pi \times 12.25 \times 11 = 134.75\pi \approx 423\ \text{cm}^3.$$
Cioè circa $423$ mL. L'etichetta della lattina dice 400 mL, perché una lattina non è riempita fino all'orlo.
:::

::: figure fig:cyl-can-pipe {fig=s12-cyl-can-pipe width=0.75}
(a) Una lattina larga 7 cm e alta 11 cm. (b) Un pezzo di tubo dell'acqua lungo 50 cm. Il raggio esterno è 5 cm e quello interno è 4 cm, quindi una sezione trasversale del tubo è una corona circolare.
:::

::: example ex:cyl-tank (Un serbatoio dell'acqua)
Un serbatoio ha la forma di un cilindro retto di raggio 0.5 m e altezza 1.2 m. Contiene
$$V = \pi \times 0.5^2 \times 1.2 = 0.3\pi \approx 0.942\ \text{m}^3.$$
Un metro cubo è 1000 litri, quindi il serbatoio contiene circa 942 litri.
:::

::: example ex:cyl-tank-height (Un'altezza mancante)
Una famiglia vuole un serbatoio di raggio 0.5 m che contenga 1000 litri, cioè $1\ \text{m}^3$. Quanto deve essere alto? La base ha area $\pi \times 0.5^2 = 0.25\pi \approx 0.785\ \text{m}^2$. Chiama $h$ l'altezza. Allora $0.785h = 1$, quindi $h = \frac{1}{0.785} \approx 1.27$ m.
:::

::: example ex:cyl-pipe (Un tubo)
Il tubo della @fig:cyl-can-pipe (b) è lungo 50 cm. Una sezione trasversale è una corona circolare: un cerchio di raggio 5 cm da cui è tolto un cerchio di raggio 4 cm. La corona ha area
$$\pi \times 5^2 - \pi \times 4^2 = 25\pi - 16\pi = 9\pi \approx 28.3\ \text{cm}^2.$$
Quindi la plastica del tubo ha volume $9\pi \times 50 = 450\pi \approx 1414\ \text{cm}^3$. Il foro è un cilindro di raggio 4 cm. Contiene $16\pi \times 50 = 800\pi \approx 2513\ \text{cm}^3$ d'acqua, circa 2.5 litri.
:::

Il raggio compare elevato al quadrato in $V = \pi r^2 h$. Quindi se raddoppi il raggio di un cilindro e lasci uguale l'altezza, il volume diventa $2^2 = 4$ volte più grande. Se raddoppi l'altezza e lasci uguale il raggio, il volume diventa solo 2 volte più grande.

::: pitfall pit:cyl-diameter (Usa il raggio)
Kim trova il volume della lattina dell'@ex:cyl-can usando la larghezza 7 cm al posto del raggio: $\pi \times 7^2 \times 11 \approx 1693\ \text{cm}^3$. Questo è 4 volte troppo grande. Quando un problema dà il diametro, dividilo prima a metà.
:::

::: pitfall pit:cyl-square-pi (Eleva al quadrato il raggio, non pi greco)
La formula $\pi r^2 h$ eleva al quadrato solo $r$. Il numero $(\pi r)^2 h$ è circa $\pi$ volte troppo grande. Calcola prima $r^2$, poi moltiplica per $\pi$ e per $h$.
:::

::: check chk:cyl-cylinder-volume
1. Calcola il volume di un cilindro di raggio 2 cm e altezza 10 cm. Dai la risposta esatta con $\pi$ e una risposta con una cifra decimale.
2. Un bicchiere è un cilindro di raggio interno 3 cm. Quanto è alta l'acqua se il bicchiere contiene $200\ \text{cm}^3$ d'acqua?
3. Un cilindro obliquo ha raggio 1 m. La sua base superiore è a 3 m dal pavimento, e il suo lato obliquo è lungo 3.5 m. Calcola il suo volume.
:::
