---
title: Sviluppi del cubo
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/02-nets-of-a-cube.md
source_hash: "2669aa52"
translator: agent
reviewed_by: ""
---

Taglia un cubo lungo alcuni dei suoi spigoli e aprilo fino a stenderlo sul tavolo. Ottieni sei quadrati uniti tra loro.

## Apri un cubo

Una figura piana che si piega e forma un solido, senza buchi e senza sovrapposizioni, è uno **sviluppo** del solido. La @fig:nets-fold (a) mostra uno sviluppo del cubo. Il quadrato in mezzo è la base del cubo. Piega verso l'alto i quattro quadrati intorno: formano la faccia davanti, quella dietro, quella a sinistra e quella a destra. L'ultimo quadrato si piega sopra e forma la faccia in alto.

::: figure fig:nets-fold {fig=s7-nets-fold width=0.65}
(a) Uno sviluppo del cubo a forma di croce. Ogni quadrato ha il nome della faccia che forma. (b) Il cubo quando è piegato. Vedi la faccia in alto, quella davanti e quella a destra.
:::

Lo sviluppo ha 6 quadrati, uno per ogni faccia del cubo. Quando lo pieghi, i lati dei quadrati sul bordo si uniscono a due a due, e ogni coppia forma un solo spigolo del cubo. Nella @fig:nets-fold (a) lo sviluppo ha 5 lati interni, dove due quadrati sono uniti, e 14 lati sul bordo. I 14 lati del bordo si uniscono a coppie e formano 7 spigoli del cubo, e infatti $5 + 7 = 12$.

## Piegalo con la mente

Puoi controllare una figura anche senza forbici. Scegli un quadrato che fa da base. Poi piega verso l'alto gli altri quadrati, uno alla volta, e di' quale faccia forma ognuno. Se due quadrati vanno a formare la stessa faccia, la figura non è uno sviluppo. Due fatti rendono veloce il controllo.

::: proposition prop:nets-opposite (Facce opposte in uno sviluppo)
In uno sviluppo del cubo, prendi tre quadrati in fila diritta. Il primo e il terzo quadrato formano facce opposte del cubo.
:::

::: proof (Perché funziona)
Prendi il quadrato centrale come base del cubo. Il primo quadrato si piega verso l'alto lungo un lato della base e forma una faccia laterale. Il terzo quadrato si piega verso l'alto lungo il lato opposto della base. Quindi forma la faccia opposta alla prima.
:::

::: proposition prop:nets-not-net (Due figure che non si piegano mai in un cubo)
Una figura di sei quadrati non è uno sviluppo del cubo quando ha cinque quadrati in fila diritta, oppure quattro quadrati intorno a un vertice.
:::

::: proof (Perché funziona)
Prendi cinque quadrati in fila. Per la @prop:nets-opposite, il primo e il terzo formano facce opposte. Anche il terzo e il quinto formano facce opposte. Quindi il primo e il quinto formano la stessa faccia e si sovrappongono. Ora prendi quattro quadrati intorno a un vertice. In un vertice del cubo si incontrano solo tre facce, quindi quattro quadrati non possono piegarsi intorno a un vertice. Due di loro si sovrappongono.
:::

::: example ex:nets-test (Controlla una figura)
Guarda la figura (b) della @fig:nets-not. È una fila di quattro quadrati, con un quadrato sopra il primo e un quadrato sotto il terzo. Prendi il secondo quadrato della fila come base. Il primo e il terzo quadrato si piegano verso l'alto e formano la faccia a sinistra e la faccia a destra. Il quarto quadrato è in una fila di tre insieme alla base, quindi per la @prop:nets-opposite forma la faccia in alto. Il quadrato sopra il primo è attaccato alla faccia a sinistra e si piega per formare la faccia dietro. Il quadrato sotto il terzo è attaccato alla faccia a destra e si piega per formare la faccia davanti. Tutte e sei le facce sono diverse, quindi la figura è uno sviluppo.
:::

## Quali facce sono opposte?

Un dado è un cubo con i numeri sulle facce. Due facce opposte hanno sempre somma 7: l'1 è opposto al 6, il 2 è opposto al 5 e il 3 è opposto al 4. Guarda la @fig:nets-dice. Usa la @prop:nets-opposite per trovare i numeri mancanti.

::: figure fig:nets-dice {fig=s7-nets-dice width=0.7}
Due sviluppi di un dado. (a) Una croce con i numeri 1, 2 e 3. (b) Una fila di quattro con un quadrato sopra il secondo e un quadrato sotto il terzo, con i numeri 1, 2 e 4. Gli altri quadrati sono vuoti.
:::

::: example ex:nets-dice (Completa il dado)
Nello sviluppo (a), l'1 è in cima alla fila lunga. Il quadrato due posti più sotto è in una fila di tre con lui, quindi è opposto all'1 e porta il 6. Il 2 è a sinistra nella fila corta, quindi il quadrato a destra è opposto al 2 e porta il 5. Il 3 è in fondo alla fila lunga. Il quadrato centrale della croce è due posti più sopra, quindi porta il 4. Nello sviluppo (b), l'1 e il 4 sono nella fila lunga, e i quadrati due posti più a destra sono i loro opposti. Portano il 6 e il 3. Restano due quadrati, il 2 e il quadrato sotto la fila. Devono essere l'ultima coppia di facce opposte, quindi l'ultimo quadrato porta il 5.
:::

## Tutti gli sviluppi del cubo

Esistono 35 figure diverse di sei quadrati uniti lato contro lato. Se una figura si può girare o ribaltare fino a farla combaciare con un'altra, la contiamo una volta sola. Solo 11 delle 35 figure sono sviluppi del cubo. La @fig:nets-eleven li mostra tutti.

::: figure fig:nets-eleven {fig=s7-nets-eleven width=1}
Gli 11 sviluppi del cubo. Nella prima riga ci sono sei sviluppi con una fila di quattro quadrati. Nella seconda riga ci sono tre sviluppi con una fila di tre quadrati in mezzo, uno sviluppo con due file di tre e uno sviluppo con tre file di due.
:::

Guarda gli sviluppi della prima riga. Ognuno ha una fila di quattro quadrati, che gira intorno al cubo: faccia davanti, faccia a destra, faccia dietro e faccia a sinistra. Un quadrato sta sopra la fila e uno sotto: sono la faccia in alto e la faccia in basso.

::: figure fig:nets-not {fig=s7-nets-not width=0.85}
Quattro figure di sei quadrati. (a) Due file di tre. (b) Una fila di quattro con un quadrato sopra il primo e un quadrato sotto il terzo. (c) Una fila di cinque con un quadrato sopra. (d) Una fila di quattro con due quadrati sopra, uno accanto all'altro.
:::

::: pitfall pit:nets-six-is-not-enough (Sei quadrati non bastano)
Ogni sviluppo del cubo ha sei quadrati, ma non ogni figura di sei quadrati è uno sviluppo. Guarda la @fig:nets-not. La figura (a) ha quattro quadrati intorno a un vertice e la figura (c) ha cinque quadrati in fila, quindi per la @prop:nets-not-net non si piegano in un cubo. Anche la figura (d) ha quattro quadrati intorno a un vertice. Solo la figura (b) è uno sviluppo.
:::

::: check chk:nets-cube
1. Uno sviluppo del cubo è una fila di quattro quadrati con un quadrato sopra il primo e uno sotto l'ultimo. Si piega in un cubo? Quale quadrato è opposto al primo quadrato della fila?
2. Una fila di sei quadrati è uno sviluppo del cubo? Di' perché.
3. Quanti quadrati deve avere uno sviluppo del cubo? Quanti spigoli del cubo restano dentro lo sviluppo, dove due quadrati sono uniti?
:::
