---
title: L'area di un parallelogramma
source: content/S7-shapes-area-and-volume/07-cut-and-move/02-cutm-parallelogram.md
source_hash: "d2ae67ad"
translator: agent
reviewed_by: ""
---

Kim ha trasformato l'aiuola A in un rettangolo con un taglio e uno spostamento. In questa sezione fai lo stesso con un qualsiasi parallelogramma. Poi trovi una regola che ti dà subito l'area.

## Taglia e sposta

Disegna un parallelogramma su carta e ritaglialo. La sua base è 6 cm e la sua altezza è 4 cm, come nella @fig:cutm-para-cut (a). Disegna l'altezza dal vertice in alto a sinistra e taglia lungo quella linea. A sinistra si stacca un triangolo. Spostalo a destra. Lì combacia, perché i due lati obliqui di un parallelogramma sono paralleli e uguali (Capitolo 3). La figura in (b) è un rettangolo.

::: figure fig:cutm-para-cut {fig=s7-cutm-para-cut width=0.95}
(a) Un parallelogramma con base 6 cm e altezza 4 cm, tagliato lungo un'altezza. (b) Il triangolo si sposta da sinistra (tratteggiato) a destra, e la figura diventa un rettangolo.
:::

Quanto è lungo il rettangolo? Il triangolo si è staccato a sinistra ed è andato a destra, quindi il lato in basso è ancora 6 cm, la base del parallelogramma. Quanto è alto? Il suo fianco è il taglio, quindi è alto 4 cm, l'altezza del parallelogramma. Il rettangolo ha un'area di $6 \times 4 = 24\ \text{cm}^2$. Non abbiamo perso né aggiunto carta, quindi il parallelogramma ha la stessa area: $24\ \text{cm}^2$.

::: proposition prop:cutm-para (Area di un parallelogramma)
L'area di un parallelogramma è la sua base per la sua altezza:
$$\text{area} = \text{base} \times \text{altezza}.$$
L'altezza deve essere quella corrispondente alla base. Le due misure devono essere nella stessa unità.
:::

::: proof (Perché funziona)
Taglia lungo un'altezza che parte da un vertice in alto, come nella @fig:cutm-para-cut. Se il piede dell'altezza cade sulla base, tagli un triangolo rettangolo. Il suo lato obliquo è un lato del parallelogramma. Sposta il triangolo lungo la base, per quanto è lunga la base. Il suo lato obliquo va allora a combaciare con il lato opposto del parallelogramma, perché i due lati sono paralleli e uguali. I pezzi formano un rettangolo con la base come lunghezza e l'altezza come larghezza. Tagliare e spostare non cambiano l'area, quindi il parallelogramma ha per area base per altezza. Se il parallelogramma è così inclinato che il piede dell'altezza non cade sulla base, la @prop:cutm-same-base qui sotto dà comunque la regola.
:::

Per un rettangolo, l'altezza è il lato, quindi la regola è di nuovo lunghezza per larghezza. Un rettangolo è un parallelogramma che non è inclinato.

::: example ex:cutm-bed-a (Di nuovo l'aiuola A)
L'aiuola A nella @fig:cutm-opening ha una base di 4 m. La sua altezza è 3 m, perché l'aiuola copre 3 righe di quadratini. La sua area è $4 \times 3 = 12\ \text{m}^2$, la stessa che Kim ha trovato con le forbici. Il lato obliquo dell'aiuola A è più lungo di 3 m, ma non ci serve.
:::

::: example ex:cutm-tile (Una piastrella per il pavimento)
Una piastrella ha la forma di un parallelogramma con base 20 cm e altezza 15 cm. La sua area è $20 \times 15 = 300\ \text{cm}^2$. Quante piastrelle coprono $3\ \text{m}^2$? Sono $30\,000\ \text{cm}^2$, quindi servono $30\,000 \div 300 = 100$ piastrelle, se nessuna viene tagliata.
:::

## Stessa base, stessa altezza

Guarda la @fig:cutm-para-same (a). Due rette parallele distano 3 cm. In mezzo stanno un rettangolo e due parallelogrammi, ciascuno con base 4 cm sulla retta in basso. Ciascuno ha area $4 \times 3 = 12\ \text{cm}^2$, anche quello molto inclinato.

::: figure fig:cutm-para-same {fig=s7-cutm-para-same width=0.95}
(a) Tre parallelogrammi con la stessa base e la stessa altezza. (b) e (c) Perché un parallelogramma molto inclinato ha la stessa area del rettangolo: si tolgono due triangoli uguali.
:::

::: proposition prop:cutm-same-base (Stessa base, stessa altezza)
Due parallelogrammi con basi della stessa lunghezza e la stessa altezza hanno la stessa area.
:::

::: proof (Perché funziona)
Metti i due parallelogrammi sulla stessa base AB, con i lati opposti sulla stessa retta, come nella @fig:cutm-para-same (b) e (c). Prendi prima il caso in cui uno dei due è il rettangolo ABEF. L'altro è il parallelogramma ABCD, inclinato verso destra. Insieme riempiono la figura ABCF. In (b), togli il triangolo AFD da ABCF e rimane il parallelogramma ABCD. In (c), togli il triangolo BEC da ABCF e rimane il rettangolo ABEF. Il triangolo BEC è il triangolo AFD spostato di un segmento lungo quanto AB, quindi hanno la stessa area. Togli la stessa area dalla stessa figura e rimane la stessa area. Quindi ABCD e ABEF hanno la stessa area. Questa dimostrazione funziona per qualsiasi inclinazione del parallelogramma.
:::

## Il telaio inclinato

Costruisci un telaio con quattro bastoncini, 6 cm, 5 cm, 6 cm e 5 cm, con una puntina in ogni vertice, così che possa inclinarsi. La @fig:cutm-para-lean lo mostra tre volte. Quando è diritto è un rettangolo con area $6 \times 5 = 30\ \text{cm}^2$. Quando si inclina, i lati restano gli stessi, ma l'altezza diventa più corta. Con un'altezza di 4 cm, l'area è $24\ \text{cm}^2$, e con un'altezza di 3 cm è $18\ \text{cm}^2$.

::: figure fig:cutm-para-lean {fig=s7-cutm-para-lean width=0.95}
Un telaio con lati di 6 cm e 5 cm. (a) Quando è diritto, la sua area è 30 centimetri quadrati. (b) e (c) Quando si inclina, l'altezza e l'area diminuiscono.
:::

Quindi i quattro lati di un parallelogramma non ti dicono la sua area. Il [[perimeter|perimetro]] del telaio resta 22 cm, ma l'area cambia. Quando il telaio è quasi disteso, l'area è quasi zero.

::: pitfall pit:cutm-slant-times (Non moltiplicare i lati)
Ben calcola così l'area del telaio nella @fig:cutm-para-lean (b): $6 \times 5 = 30\ \text{cm}^2$. Ma 5 cm è il lato obliquo, non l'altezza. L'area è $6 \times 4 = 24\ \text{cm}^2$. Moltiplica la base per l'altezza, non per l'altro lato.
:::

::: check chk:cutm-para
1. Un parallelogramma ha base 8 cm e altezza 3.5 cm. Trova la sua area.
2. Un parallelogramma ha area $42\ \text{cm}^2$ e base 7 cm. Trova la sua altezza.
3. Nella @fig:cutm-base-height, controlla che la base AD per la sua altezza dia la stessa area della base AB per la sua altezza.
4. Un telaio come quello nella @fig:cutm-para-lean ha lati di 10 cm e 4 cm. Qual è la sua area massima?
:::
