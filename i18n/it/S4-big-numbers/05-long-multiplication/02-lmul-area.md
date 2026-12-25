---
title: Due numeri con due cifre
source: content/S4-big-numbers/05-long-multiplication/02-lmul-area.md
source_hash: "911c19be"
translator: agent
reviewed_by: ""
---

Ora tutti e due i numeri hanno due cifre. Kim disegna su carta a quadretti un rettangolo di 24 per 15 quadratini. Quanti quadratini ci sono? La risposta è $24 \times 15$, ma il 15 non c'è nelle tabelline. Allora Kim taglia il rettangolo in parti facili da contare.

## Taglia il rettangolo in quattro parti

Kim taglia il lato di 24 quadratini in 20 e 4, e il lato di 15 quadratini in 10 e 5. Traccia i tagli lungo le linee dei quadratini, come nella @fig:s4-lmul-rect. Ora il rettangolo ha quattro parti, e ogni parte è facile.

::: figure fig:s4-lmul-rect {fig=s4-lmul-rect width=0.85}
Un rettangolo di 24 per 15 quadratini, tagliato dopo 20 quadratini in orizzontale e dopo 10 quadratini in verticale. Le quattro parti contengono 200, 40, 100 e 20 quadratini.
:::

- La parte grande è 20 per 10. Ha $20 \times 10 = 200$ quadratini.
- La parte a destra è 4 per 10. Ha $4 \times 10 = 40$ quadratini.
- La parte in basso è 20 per 5. Ha $20 \times 5 = 100$ quadratini.
- La parte piccola è 4 per 5. Ha $4 \times 5 = 20$ quadratini.

Ogni quadratino del rettangolo sta in una parte, e in una sola parte. Quindi $24 \times 15 = 200 + 40 + 100 + 20 = 360$.

Ciascuno dei quattro numeri 200, 40, 100 e 20 è un **prodotto parziale**: il prodotto di una parte del primo numero per una parte del secondo numero. Il prodotto totale è la somma dei prodotti parziali.

Per trovare $20 \times 10$, usa il Capitolo 4: 2 decine per 1 decina fa 2 centinaia. Allo stesso modo, $40 \times 20 = 800$, perché $4 \times 2 = 8$ e decine per decine danno centinaia.

## Una griglia senza misure esatte

Non serve disegnare ogni quadratino. Una griglia con quattro parti basta, e le sue parti non devono avere le misure giuste. Per $46 \times 25$, taglia 46 in 40 e 6, e 25 in 20 e 5. Scrivi ogni prodotto parziale nella sua parte, come nella @fig:s4-lmul-four-parts.

::: figure fig:s4-lmul-four-parts {fig=s4-lmul-four-parts width=0.85}
La griglia per $46 \times 25$. Non è in scala. I quattro prodotti parziali sono 800, 120, 200 e 30, e la loro somma è 1150.
:::

Quindi $46 \times 25 = 800 + 120 + 200 + 30 = 1150$. Questo è il numero di piastrelle sul pavimento del salone, e la risposta di Kim era giusta.

::: proposition prop:lmul-four-parts (Quattro prodotti parziali)
Per moltiplicare due numeri con due cifre, taglia ogni numero in decine e unità. Moltiplica ogni parte del primo numero per ogni parte del secondo numero. Questo dà quattro prodotti parziali. Il prodotto è la loro somma.
:::

::: proof (Perché funziona)
Pensa al prodotto come a un rettangolo di quadratini, come nella @fig:s4-lmul-rect. I due tagli vanno lungo le linee dei quadratini, così creano quattro rettangoli più piccoli. Il numero di quadratini in ogni rettangolo piccolo è un prodotto parziale. Ogni quadratino del rettangolo grande sta in un rettangolo piccolo, e in uno solo. Quindi la somma dei quattro prodotti parziali è il numero di tutti i quadratini.
:::

::: example ex:lmul-32x13 (File di sedie)
Una sala ha 13 righe di 32 sedie. Quante sedie ci sono? Taglia 32 in 30 e 2, e 13 in 10 e 3. I prodotti parziali sono $30 \times 10 = 300$, $2 \times 10 = 20$, $30 \times 3 = 90$ e $2 \times 3 = 6$. Quindi $32 \times 13 = 300 + 20 + 90 + 6 = 416$ sedie.
:::

::: example ex:lmul-add-rows (Aggiungi una riga alla volta)
Puoi sommare i prodotti parziali in qualsiasi ordine. Spesso è utile sommare prima le due parti di ogni riga della griglia. Nella @fig:s4-lmul-four-parts, la riga in alto contiene $800 + 120 = 920$, che è $46 \times 20$. La riga in basso contiene $200 + 30 = 230$, che è $46 \times 5$. Poi $920 + 230 = 1150$. Ricorda queste due righe. La prossima sezione le scrive in colonna.
:::

::: pitfall pit:lmul-two-parts (Quattro parti, non due)
Lan trova $24 \times 15$ così: «$20 \times 10 = 200$ e $4 \times 5 = 20$, quindi la risposta è 220». Ha moltiplicato le decine per le decine e le unità per le unità. Ma guarda la @fig:s4-lmul-rect: ha contato solo la parte grande e la parte piccola. Le altre due parti, 40 e 100, mancano. Con quelle, la risposta è 360.
:::

::: check chk:lmul-area
1. Disegna una griglia per $23 \times 16$. Scrivi i quattro prodotti parziali e trova il prodotto.
2. Trova $35 \times 12$ con una griglia.
3. Lan scrive $31 \times 22 = 600 + 2 = 602$. Quali prodotti parziali ha dimenticato? Trova la risposta giusta.
:::
