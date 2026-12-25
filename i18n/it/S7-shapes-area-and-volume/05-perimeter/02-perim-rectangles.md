---
title: Rettangoli e quadrati
source: content/S7-shapes-area-and-volume/05-perimeter/02-perim-rectangles.md
source_hash: "3350abb7"
translator: agent
reviewed_by: ""
---

Molte figure intorno a noi sono rettangoli: una pagina, una porta, un tavolo, un campo da calcio. Puoi trovare il perimetro di un rettangolo sommando i suoi quattro lati. Ma un rettangolo ha solo due misure diverse, quindi c'è un modo più breve.

## Metà strada e ritorno

Guarda il [[rectangle|rettangolo]] nella @fig:perim-half-way. È lungo 8 cm e largo 5 cm.

::: figure fig:perim-half-way {fig=s7-perim-half-way width=0.62}
Un rettangolo lungo 8 cm e largo 5 cm. Il lato in basso e il lato destro sono spessi: vanno da un punto all'altro, 8 + 5 = 13 cm. Il lato in alto e il lato sinistro sono tratteggiati: sono il percorso di ritorno, anche questo 8 + 5 = 13 cm. I trattini mostrano le coppie di lati uguali.
:::

In un rettangolo i lati opposti hanno la stessa lunghezza. Ritaglia un rettangolo di carta e piegalo a metà, in modo che il lato sinistro cada sul lato destro. I due lati combaciano da un estremo all'altro. Poi piegalo nell'altra direzione, in modo che il lato in alto cada su quello in basso. Anche questi combaciano. Quindi il lato in alto è lungo quanto quello in basso, e il lato sinistro è lungo quanto quello destro.

Ora immagina di camminare dal vertice in basso a sinistra fino al vertice in alto a destra, lungo il lato in basso e poi su per quello destro. Questa è metà del perimetro, ed è $8 + 5 = 13$ cm. Il percorso di ritorno, lungo il lato in alto e giù per quello sinistro, ha le stesse due misure, quindi è anche lui 13 cm. Il perimetro intero è $2 \times 13 = 26$ cm.

::: proposition prop:perim-rectangle (Il perimetro di un rettangolo)
Il perimetro di un rettangolo è due volte la somma della sua lunghezza e della sua larghezza:

$$\text{perimetro} = 2 \times (\text{lunghezza} + \text{larghezza}).$$
:::

::: proof (Perché funziona)
I quattro lati di un rettangolo sono la lunghezza, la larghezza, di nuovo la lunghezza e di nuovo la larghezza, perché i lati opposti sono uguali. Quindi il perimetro è lunghezza + larghezza + lunghezza + larghezza. I primi due lati sono una copia di lunghezza + larghezza, e gli ultimi due sono una seconda copia. Due copie di lunghezza + larghezza fanno $2 \times (\text{lunghezza} + \text{larghezza})$. Nella @fig:perim-half-way la metà spessa è una copia e la metà tratteggiata è la seconda copia.
:::

La regola dice «somma prima, poi raddoppia». Le parentesi ti dicono di fare l'addizione per prima. Puoi anche raddoppiare prima ogni lato e poi sommare i risultati: $2 \times 8 + 2 \times 5 = 16 + 10 = 26$ cm. Entrambi i modi danno lo stesso perimetro, perché entrambi contano ogni lato una volta.

::: example ex:perim-card (Un biglietto)
Un biglietto di auguri è lungo 15 cm e largo 10 cm. Il suo perimetro è $2 \times (15 + 10) = 2 \times 25 = 50$ cm.
:::

::: pitfall pit:perim-no-brackets (Raddoppia entrambi i lati)
Ben cerca il perimetro del rettangolo di 8 cm per 5 cm. Scrive $2 \times 8 + 5 = 21$ cm. Ha raddoppiato la lunghezza, ma non ha raddoppiato la larghezza, quindi manca un lato di 5 cm. Metti le parentesi attorno alla somma: $2 \times (8 + 5) = 26$ cm.
:::

## Quadrati e altre figure con lati uguali

Un [[square|quadrato]] è un rettangolo con lunghezza e larghezza uguali. Quindi tutti e quattro i lati di un quadrato sono uguali, e il perimetro è il lato moltiplicato per quattro.

::: proposition prop:perim-square (Il perimetro di un quadrato)
Il perimetro di un quadrato è quattro volte il suo lato: $\text{perimetro} = 4 \times \text{lato}$.
:::

::: proof (Perché funziona)
Un quadrato è un rettangolo con lunghezza = larghezza = lato. Per la @prop:perim-rectangle il suo perimetro è $2 \times (\text{lato} + \text{lato}) = 2 \times 2 \times \text{lato} = 4 \times \text{lato}$.
:::

Lo stesso ragionamento vale per ogni figura i cui lati sono tutti uguali. Un [[regular-polygon|poligono regolare]] ha tutti i lati uguali, quindi il suo perimetro è il numero dei lati moltiplicato per la lunghezza di un lato. La @fig:perim-regular ne mostra tre.

::: figure fig:perim-regular {fig=s7-perim-regular width=0.9}
Tre figure con tutti i lati uguali. I trattini sui lati dicono che i lati hanno la stessa lunghezza. (a) Un quadrato con lati di 7 cm. (b) Un triangolo equilatero con lati di 5 cm. (c) Un esagono regolare con lati di 3 cm.
:::

::: example ex:perim-equal-sides (Conta i lati, poi moltiplica)
Il quadrato ha 4 lati di 7 cm: $4 \times 7 = 28$ cm. Il triangolo equilatero ha 3 lati di 5 cm: $3 \times 5 = 15$ cm. L'esagono regolare ha 6 lati di 3 cm: $6 \times 3 = 18$ cm.
:::

::: check chk:perim-rectangles
1. Trova il perimetro di un rettangolo lungo 9 cm e largo 4 cm.
2. Trova il perimetro di un quadrato con lati di 12 m.
3. Un ottagono regolare ha lati di 2.5 cm. Qual è il suo perimetro?
4. Kim scrive il perimetro di un rettangolo di 6 m per 3 m come $6 + 3 = 9$ m. Che cosa ha dimenticato?
:::
