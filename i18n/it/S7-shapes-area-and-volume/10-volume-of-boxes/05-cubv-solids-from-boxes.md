---
title: Solidi fatti di parallelepipedi
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/05-cubv-solids-from-boxes.md
source_hash: "69d6df35"
translator: agent
reviewed_by: ""
---

Molti solidi non sono un solo parallelepipedo. Un gradino, una casa o una lettera L si possono costruire con due o più parallelepipedi. In questa sezione trovi i loro volumi e vedi che cosa succede al volume quando un parallelepipedo cresce.

## Unisci i parallelepipedi

Nel Capitolo 6 hai trovato l'area di una [[composite-shape|figura composta]] dividendola in rettangoli. Puoi fare lo stesso con un solido: dividilo in parallelepipedi, trova il volume di ogni parallelepipedo e somma.

::: example ex:cubv-two-cuts (Un solido, due tagli)
Il solido nella @fig:cubv-composite è lungo 5 cm e largo 3 cm. La parte sinistra è alta 4 cm e la parte destra è alta 2 cm.

Il taglio (a) è orizzontale, a un'altezza di 2 cm. Il parallelepipedo in basso è $5 \times 3 \times 2 = 30\ \text{cm}^3$. Quello in alto è $2 \times 3 \times 2 = 12\ \text{cm}^3$. Il totale è $30 + 12 = 42\ \text{cm}^3$.

Il taglio (b) è verticale. Il parallelepipedo a sinistra è $2 \times 3 \times 4 = 24\ \text{cm}^3$. Quello a destra è $3 \times 3 \times 2 = 18\ \text{cm}^3$. Il totale è $24 + 18 = 42\ \text{cm}^3$.

I due tagli danno lo stesso volume, perché i cubetti sono gli stessi. I due parallelepipedi non devono sovrapporsi, altrimenti alcuni cubetti vengono contati due volte.
:::

::: figure fig:cubv-composite {fig=s7-cubv-composite width=0.8}
Un solido diviso in due parallelepipedi in due modi. (a) Un taglio orizzontale. (b) Un taglio verticale. Il parallelepipedo grigio è una delle due parti.
:::

## Togli un pezzo

A volte è più facile trovare il volume di un parallelepipedo pieno e poi sottrarre il pezzo che manca.

::: example ex:cubv-take-away (Una scatola con un gradino tagliato)
Il solido nella @fig:cubv-take-away è un parallelepipedo lungo 6 cm, largo 4 cm e alto 3 cm, con un pezzo tagliato in alto a destra. Il pezzo è lungo 2 cm, largo 4 cm e alto 1 cm. Il parallelepipedo pieno è $6 \times 4 \times 3 = 72\ \text{cm}^3$. Il pezzo è $2 \times 4 \times 1 = 8\ \text{cm}^3$. Quindi il solido è $72 - 8 = 64\ \text{cm}^3$.
:::

::: figure fig:cubv-take-away {fig=s7-cubv-take-away width=0.75}
(a) Un solido ottenuto da un parallelepipedo con un pezzo tagliato. (b) Il parallelepipedo pieno, con il pezzo mancante in grigio.
:::

## Stesso volume, scatole diverse

Kim ha 24 cubetti di 1 cm. Costruisce dei parallelepipedi e ogni volta usa tutti e 24 i cubetti. Ogni parallelepipedo ha volume $24\ \text{cm}^3$, ma hanno forme diverse. Kim può costruire sei parallelepipedi: $1 \times 1 \times 24$, $1 \times 2 \times 12$, $1 \times 3 \times 8$, $1 \times 4 \times 6$, $2 \times 2 \times 6$ e $2 \times 3 \times 4$.

Il parallelepipedo $1 \times 1 \times 24$ è un bastoncino lungo e sottile. Il parallelepipedo $2 \times 3 \times 4$ è quello più simile a un cubo. Nel Capitolo 11 vedrai che per rivestire queste scatole servono quantità diverse di cartoncino, anche se il volume è lo stesso.

## Raddoppia ogni spigolo

Che cosa succede al volume se un parallelepipedo cresce? Guarda la @fig:cubv-double. Un cubo con spigoli di 1 cm ha volume $1\ \text{cm}^3$. Raddoppia ogni spigolo a 2 cm e nel cubo ci stanno $2 \times 2 \times 2 = 8$ cubetti piccoli. Con spigoli di 3 cm, ne contiene 27.

::: figure fig:cubv-double {fig=s7-cubv-double width=0.7}
Cubi con spigoli di 1 cm, 2 cm e 3 cm. Contengono 1, 8 e 27 cubetti di 1 cm.
:::

::: proposition prop:cubv-double (Raddoppia ogni spigolo)
Se raddoppi la lunghezza, la larghezza e l'altezza di un parallelepipedo, il suo volume diventa 8 volte più grande.
:::

::: proof (Perché funziona)
Il nuovo parallelepipedo ha le misure $2l$, $2w$ e $2h$. Il suo volume è $2l \times 2w \times 2h = (2 \times 2 \times 2) \times (l \times w \times h) = 8 \times l \times w \times h$. Ogni raddoppio aggiunge un fattore 2, e le misure sono tre.
:::

Il parallelepipedo della @fig:cubv-base-height è $5 \times 4 \times 3 = 60\ \text{cm}^3$. Un parallelepipedo con gli spigoli lunghi il doppio è $10 \times 8 \times 6 = 480\ \text{cm}^3$, e $480 = 8 \times 60$. Se raddoppi solo l'altezza, il volume è $5 \times 4 \times 6 = 120\ \text{cm}^3$, cioè 2 volte più grande.

::: pitfall pit:cubv-double-twice (Spigoli doppi non vuol dire volume doppio)
Lan pensa che una scatola con gli spigoli lunghi il doppio contenga il doppio. Invece contiene 8 volte tanto. Un cubo di 2 cm non è 2 cubi di 1 cm. È 8 cubi di 1 cm.
:::

::: check chk:cubv-solids
1. Un solido è formato da un parallelepipedo di 6 cm per 2 cm per 2 cm e un parallelepipedo di 2 cm per 2 cm per 3 cm sopra di esso. Trova il suo volume.
2. Un parallelepipedo di 5 cm per 5 cm per 4 cm ha un foro che lo attraversa, di 1 cm per 1 cm per 4 cm. Trova il volume che resta.
3. Elenca due parallelepipedi diversi che puoi costruire con 12 cubetti di 1 cm.
4. Un cubo ha spigoli di 3 cm. Un altro cubo ha spigoli di 6 cm. Quante volte più grande è il suo volume?
:::
