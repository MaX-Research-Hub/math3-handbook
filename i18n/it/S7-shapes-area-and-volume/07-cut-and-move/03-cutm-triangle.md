---
title: L'area di un triangolo
source: content/S7-shapes-area-and-volume/07-cut-and-move/03-cutm-triangle.md
source_hash: "7e7182fa"
translator: agent
reviewed_by: ""
---

Un triangolo non si trasforma in un rettangolo con un solo taglio. Ma due triangoli uguali formano un parallelogramma, e l'area di un parallelogramma la sai calcolare. Quindi un triangolo è la metà di un parallelogramma.

## Due triangoli formano un parallelogramma

Ritaglia due triangoli di carta uguali. Piega un foglio a metà e taglia tutti e due gli strati insieme: ottieni due triangoli uguali. Metti uno sul tavolo: è il triangolo ABC nella @fig:cutm-tri-double (a), con base 5 cm e altezza 3 cm. Fai fare mezzo giro all'altro e appoggialo contro il lato BC. I due triangoli formano un parallelogramma, come in (b).

::: figure fig:cutm-tri-double {fig=s7-cutm-tri-double width=0.95}
(a) Un triangolo con base 5 cm e altezza 3 cm. (b) Una copia, ruotata di mezzo giro attorno a M, il punto medio di BC, forma con l'originale un parallelogramma.
:::

Il parallelogramma ha la stessa base del triangolo, 5 cm, e la stessa altezza, 3 cm. La sua area è $5 \times 3 = 15\ \text{cm}^2$. È formato da due triangoli uguali, quindi ogni triangolo è la metà: $15 \div 2 = 7.5\ \text{cm}^2$.

::: proposition prop:cutm-triangle (Area di un triangolo)
L'area di un triangolo è la sua base per la sua altezza, diviso 2:
$$\text{area} = \text{base} \times \text{altezza} \div 2.$$
L'altezza deve corrispondere alla base. Puoi scegliere qualsiasi lato come base.
:::

::: proof (Perché funziona)
Gira una copia del triangolo di mezzo giro attorno al punto medio di un lato che non è la base, come nella @fig:cutm-tri-double. La copia combacia con quel lato, perché il mezzo giro porta ogni estremità del lato all'altra estremità. La nuova figura ha due coppie di lati opposti uguali e paralleli, quindi è un parallelogramma. La sua base è la base del triangolo e la sua altezza è l'altezza del triangolo. Per la @prop:cutm-para, la sua area è base per altezza. È formato da due triangoli con la stessa area, quindi un triangolo è base per altezza diviso 2.
:::

## Metà di un rettangolo

C'è un secondo modo per vedere la regola. Nella @fig:cutm-tri-right (a), una diagonale taglia un rettangolo di 6 cm per 4 cm in due triangoli rettangoli uguali. Ognuno è la metà del rettangolo: $6 \times 4 \div 2 = 12\ \text{cm}^2$. La base del triangolo rettangolo è 6 cm e l'altezza è 4 cm.

::: figure fig:cutm-tri-right {fig=s7-cutm-tri-right width=0.95}
(a) Un triangolo rettangolo è la metà di un rettangolo. (b) Un triangolo che ha per base tutto il lato in basso di un rettangolo, e il terzo vertice sul lato in alto, è la metà del rettangolo.
:::

In (b), il triangolo ha tutto il lato in basso del rettangolo come base, e il terzo vertice tocca il lato in alto. L'altezza divide il rettangolo in due rettangoli più piccoli. In ciascuno, il triangolo copre una metà (il pezzo colorato) e lascia l'altra metà (il pezzo bianco con lo stesso numero). Quindi il triangolo è di nuovo la metà del rettangolo, $12\ \text{cm}^2$.

## Quando l'altezza è fuori

In un triangolo ottusangolo, l'altezza può cadere fuori dal triangolo. La regola funziona comunque. Guarda la @fig:cutm-tri-obtuse (a). La base AB è 4 cm. L'altezza da C incontra la retta della base in H, fuori dal triangolo, ed è 3 cm.

::: figure fig:cutm-tri-obtuse {fig=s7-cutm-tri-obtuse width=0.95}
(a) Un triangolo ottusangolo ABC con base 4 cm e l'altezza di 3 cm, che cade fuori. (b) Il triangolo ABC è il grande triangolo rettangolo AHC senza il piccolo triangolo rettangolo BHC.
:::

In (b), il grande triangolo rettangolo AHC ha base 7 cm e altezza 3 cm. La sua area è $7 \times 3 \div 2 = 10.5\ \text{cm}^2$. Il piccolo triangolo rettangolo BHC ha base 3 cm e altezza 3 cm, quindi la sua area è $3 \times 3 \div 2 = 4.5\ \text{cm}^2$. Toglilo: $10.5 - 4.5 = 6\ \text{cm}^2$. La regola dà la stessa risposta: $4 \times 3 \div 2 = 6\ \text{cm}^2$.

::: example ex:cutm-bed-b (L'aiuola B)
L'aiuola B nella @fig:cutm-opening è un triangolo con base 4 m e altezza 3 m. La sua area è $4 \times 3 \div 2 = 6\ \text{m}^2$. Quindi servono 6 sacchi di concime.
:::

::: example ex:cutm-missing-height (Trova l'altezza)
Un triangolo ha area $24\ \text{cm}^2$ e base 8 cm. Qual è la sua altezza? Base per altezza è il doppio dell'area, quindi $8 \times \text{altezza} = 48$, e l'altezza è $48 \div 8 = 6$ cm.
:::

## Stessa base, stessa altezza

Guarda la @fig:cutm-tri-same. I tre triangoli hanno la stessa base di 4 cm. I loro vertici in alto sono su una retta parallela alla base, a 3 cm di distanza. Quindi hanno tutti la stessa altezza, e ognuno ha area $4 \times 3 \div 2 = 6\ \text{cm}^2$. Il terzo è molto inclinato e la sua altezza cade fuori, ma la sua area è comunque $6\ \text{cm}^2$.

::: figure fig:cutm-tri-same {fig=s7-cutm-tri-same width=0.95}
Tre triangoli con la stessa base e la stessa altezza. Ognuno ha area 6 centimetri quadrati.
:::

::: pitfall pit:cutm-half (Non dimenticare di dividere per 2)
Lan calcola l'area dell'aiuola B come $4 \times 3 = 12\ \text{m}^2$. Quella è l'area del parallelogramma formato da due copie dell'aiuola. Il triangolo è la metà, $6\ \text{m}^2$. Una verifica veloce: un triangolo in un rettangolo con la stessa base e altezza copre meno del rettangolo, quindi la sua area deve essere più piccola.
:::

::: check chk:cutm-triangle
1. Calcola l'area di un triangolo con base 9 cm e altezza 4 cm.
2. Un triangolo rettangolo ha lati di 6 cm, 8 cm e 10 cm. L'angolo retto è tra i lati di 6 cm e 8 cm. Calcola la sua area.
3. Nella @fig:cutm-tri-same, sposta il vertice in alto del primo triangolo di 5 cm più a sinistra sulla linea tratteggiata. Qual è ora l'area?
4. Un triangolo ha area $15\ \text{m}^2$ e altezza 5 m. Calcola la sua base.
:::
