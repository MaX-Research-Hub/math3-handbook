---
title: Distanze nel piano cartesiano
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/index.md
source_hash: "9ffeb9b7"
translator: agent
reviewed_by: ""
---

Una nave comunica al porto la sua posizione via radio. Nella mappa della @fig:dist-opening, ogni quadretto della griglia è di 1 km per 1 km. Il porto è nel punto $H(-3, 1)$ e la nave nel punto $S(9, 6)$. Una barca veloce parte dal porto e va dritta alla nave. Quanto deve percorrere?

::: figure fig:dist-opening {fig=s12-dist-opening width=0.6}
Una mappa con una griglia di 1 km. Il porto è nel punto $H(-3, 1)$ e la nave nel punto $S(9, 6)$. Il segmento tratteggiato è il percorso diretto della barca.
:::

Il segmento $HS$ non sta su una linea della griglia, quindi non puoi contare i quadretti. In S10 hai trovato le distanze solo lungo una linea orizzontale o verticale. In questo capitolo usi il teorema di Pitagora del Capitolo 9 per trovare la distanza tra due punti qualsiasi dalle loro coordinate. Con la stessa idea trovi il punto medio di un segmento, scrivi l'equazione di una circonferenza e trovi il bastone più lungo che entra in un parallelepipedo rettangolo.

::: note {for=teachers}
Il capitolo unisce il piano cartesiano di S10 al teorema di Pitagora. La formula della distanza deriva da un triangolo rettangolo con i cateti sulle linee della griglia. La formula del punto medio è dimostrata, non solo enunciata: le due metà sono uguali per la formula della distanza, e il punto sta sul segmento per la disuguaglianza triangolare. La circonferenza è la prima curva con un'equazione del corso; S15 e S23 la usano. Gli studenti spesso perdono un segno quando elevano al quadrato una differenza negativa, e leggono $(y + 1)^2$ come un centro con $y = 1$. A ciascun errore è dedicato un riquadro. Kodaira [@kodaira1996] dà le stesse formule nel corso giapponese per la seconda superiore.
:::

## Obiettivi

Dopo questo capitolo saprai:

- trovare la distanza tra due punti dalle loro coordinate, e dare la risposta esatta con una radice;
- trovare il punto medio di un segmento, e trovare un estremo di un segmento dall'altro estremo e dal punto medio;
- scrivere l'equazione di una circonferenza dal centro e dal raggio, e leggere il centro e il raggio dall'equazione;
- decidere se un punto è interno a una circonferenza, sulla circonferenza o esterno;
- usare le lunghezze per dimostrare che un triangolo ha un angolo retto, che è isoscele, o che quattro punti formano un parallelogramma;
- trovare la diagonale di un parallelepipedo rettangolo, e la distanza dall'origine di un punto con tre coordinate.

## Prima di cominciare

Da S10 ti serve il [[coordinate-plane|piano cartesiano]] con i suoi quattro [[quadrant|quadranti]], e la distanza tra due punti su una stessa riga della griglia (@prop:quad-distance). Dal Capitolo 7 ti serve la [[square-root|radice quadrata]], e il @thm:sqr-one-root: due numeri positivi con lo stesso quadrato sono uguali. Dal Capitolo 9 ti servono il teorema di Pitagora (@thm:pyth-theorem) e il suo inverso (@thm:pyth-converse). Dal Capitolo 3 ti servono il [[midpoint|punto medio]] di un segmento e la disuguaglianza triangolare (@thm:ruc-triangle-inequality). Da S8 ti serve la [[mean|media]] di due numeri.
