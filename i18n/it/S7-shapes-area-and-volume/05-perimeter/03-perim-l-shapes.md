---
title: Figure con gradini
source: content/S7-shapes-area-and-volume/05-perimeter/03-perim-l-shapes.md
source_hash: "8ec12a1e"
translator: agent
reviewed_by: ""
---

Molte stanze e giardini hanno un gradino, come la lettera L. I loro lati sono orizzontali o verticali. Una pianta spesso indica solo alcuni lati, non tutti. Qui trovi i lati mancanti e poi il perimetro.

## I lati mancanti di una figura a L

La scuola ha una seconda aiuola, a forma di L. Guarda la @fig:perim-l-shape (a). La pianta indica quattro lati: la base è 10 m, il lato sinistro è 7 m, il lato in alto è 4 m e il lato destro è 3 m. Mancano due lati del gradino.

::: figure fig:perim-l-shape {fig=s7-perim-l-shape width=0.85}
Un'aiuola a forma di L. (a) La base è 10 m, il lato sinistro 7 m, il lato in alto 4 m e il lato destro 3 m. I due lati del gradino hanno un punto interrogativo. (b) I lati orizzontali in alto, 4 m e 6 m, sono spessi: insieme sono lunghi come la base. Anche i lati verticali a destra, 3 m e 4 m, sono spessi: insieme sono lunghi come il lato sinistro.
:::

Guarda i lati orizzontali. La base attraversa tutta l'aiuola, 10 m. In alto ci sono due lati orizzontali: quello di 4 m e quello del gradino. Insieme attraversano tutta l'aiuola. Quindi il lato del gradino è $10 - 4 = 6$ m.

Ora guarda i lati verticali. Il lato sinistro attraversa tutta l'aiuola in altezza, 7 m. A destra ci sono due lati verticali: quello di 3 m e quello del gradino. Insieme attraversano tutta l'aiuola in altezza. Quindi il lato del gradino è $7 - 3 = 4$ m.

::: example ex:perim-l-garden (L'aiuola a L)
Ora conosciamo tutti e sei i lati: 10 m, 3 m, 6 m, 4 m, 4 m e 7 m. Fai il giro e sommali: $10 + 3 + 6 + 4 + 4 + 7 = 34$ m. La recinzione attorno all'aiuola a L è lunga 34 m.
:::

::: pitfall pit:perim-wrong-side (Sottrarre i lati sbagliati)
Lan calcola il lato orizzontale del gradino così: $7 - 4 = 3$ m. Ma 7 m è il lato sinistro, che è verticale, e quel lato del gradino è orizzontale. Confronta un lato solo con i lati della stessa direzione: lati orizzontali con lati orizzontali, lati verticali con lati verticali. Colorali con due colori, come nella @fig:perim-l-shape (b).
:::

## Il trucco della scala

Guarda di nuovo la @fig:perim-l-shape (b). I lati spessi in alto fanno insieme 10 m, come la base. I lati spessi a destra fanno insieme 7 m, come il lato sinistro. Quindi il perimetro dell'aiuola a L è $2 \times (10 + 7) = 34$ m, il perimetro di un rettangolo di 10 m per 7 m. I lati mancanti non ci sono serviti!

Questo funziona per ogni figura con gradini che scendono da sinistra a destra, come una scala. La @fig:perim-push mostra una figura con tre gradini.

::: figure fig:perim-push {fig=s7-perim-push width=0.85}
(a) Una figura con tre gradini nell'angolo in alto a destra, dentro un rettangolo tratteggiato di 6 cm per 5 cm. Le frecce spingono ogni lato orizzontale fino in cima e ogni lato verticale fino a destra. (b) I lati spinti formano tutto il rettangolo, 6 cm per 5 cm.
:::

::: proposition prop:perim-staircase (Il trucco della scala)
Prendi un rettangolo e taglia dei gradini da un angolo, in modo che i lati dei gradini siano orizzontali o verticali. Allora la figura che resta ha lo stesso perimetro del rettangolo.
:::

::: proof (Perché funziona)
Guarda la @fig:perim-push (a). Spingi ogni lato orizzontale dei gradini verso l'alto, fino in cima al rettangolo. Ognuno mantiene la sua lunghezza. I lati spinti non si sovrappongono e insieme coprono tutto il lato in alto del rettangolo, perché ogni gradino inizia dove finisce quello prima. Allo stesso modo, spingi ogni lato verticale verso destra. Insieme coprono tutto il lato destro del rettangolo. La base e il lato sinistro non si muovono. Quindi i lati della figura, dopo la spinta, sono esattamente i quattro lati del rettangolo. Una spinta non cambia una lunghezza, quindi il perimetro della figura è il perimetro del rettangolo.
:::

::: example ex:perim-stairs (Una figura con tre gradini)
La figura nella @fig:perim-push entra in un rettangolo di 6 cm per 5 cm, con i gradini in un angolo. Per la @prop:perim-staircase il suo perimetro è $2 \times (6 + 5) = 22$ cm. Puoi verificarlo sommando gli otto lati: $6 + 2 + 2 + 1 + 1 + 2 + 3 + 5 = 22$ cm.
:::

## Un taglio nel mezzo di un lato

Per il trucco della scala i gradini devono stare in un angolo. Quando tagli un pezzo dal centro di un lato, il perimetro aumenta. La @fig:perim-notch mostra due cartoncini di 6 cm per 4 cm. Da ognuno è tagliato un quadrato di 2 cm.

::: figure fig:perim-notch {fig=s7-perim-notch width=0.75}
Due cartoncini, ognuno di 6 cm per 4 cm, con un quadrato di 2 cm tagliato. (a) Il quadrato è tolto da un angolo. (b) Il quadrato è tolto dal centro del lato in alto. I due lati spessi del taglio sono nuovi.
:::

::: example ex:perim-two-cuts (Un taglio all'angolo e un taglio al centro)
Nella @fig:perim-notch (a) il quadrato è tolto da un angolo. Questa è una figura con un gradino, quindi il suo perimetro è ancora $2 \times (6 + 4) = 20$ cm. Nella @fig:perim-notch (b) il quadrato è tolto dal centro del lato in alto. In orizzontale il percorso fa ancora 6 cm, in tre pezzi: 2 cm, 2 cm sul fondo del taglio e 2 cm. Ma ora scende anche nel taglio e risale. Questi due lati di 2 cm sono nuovi. Quindi il perimetro è $20 + 2 + 2 = 24$ cm.
:::

::: pitfall pit:perim-notch (Non ogni figura con gradini)
Kim usa il trucco della scala per ogni figura con angoli retti. Ma un taglio nel centro di un lato fa andare il percorso dentro e fuori, e il trucco dimentica questi lati in più. Quindi prima controlla la figura. Appoggia una matita in orizzontale sulla figura a qualsiasi altezza, e poi in verticale in qualsiasi punto. Se la matita attraversa sempre la figura in un pezzo solo, i gradini stanno negli angoli del rettangolo e la spinta della dimostrazione funziona in ogni angolo. Nella @fig:perim-notch (b), una matita in orizzontale vicino alla cima attraversa il cartoncino in due pezzi: allora bisogna sommare tutti i lati.
:::

::: check chk:perim-l-shapes
1. Una figura a L ha una base di 12 m, un lato sinistro di 8 m, un lato in alto di 5 m e un lato destro di 3 m. Trova i due lati mancanti e il perimetro.
2. Una figura ha dei gradini in un angolo ed entra in un rettangolo di 9 cm per 4 cm. Qual è il suo perimetro?
3. Da un cartoncino di 10 cm per 6 cm è tagliato un quadrato di 3 cm dal centro del lato in basso, in modo che il taglio entri 3 cm nel cartoncino. Qual è ora il perimetro del cartoncino?
:::
