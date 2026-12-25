---
title: Completa la figura
source: content/S7-shapes-area-and-volume/04-folding-and-turning/03-symm-complete.md
source_hash: "86d4cee3"
translator: agent
reviewed_by: ""
---

Su carta quadrettata possiamo completare una figura senza piegare e senza uno specchio. Basta contare le caselle. La @prop:symm-point-image ci dice come: ogni punto va in un punto alla stessa distanza dalla linea, dall'altra parte, proprio di fronte.

## Una linea lungo la griglia

Guarda la @fig:symm-complete. Mezzo razzo è colorato a sinistra di una linea verticale. Per completarlo, prendi una casella colorata alla volta.

1. Conta quante caselle ci sono tra lei e la linea. Per la casella in alto sono 0: tocca la linea.
2. Conta lo stesso numero di caselle dall'altra parte della linea, nella stessa riga. Colora quella casella.
3. Fai così per ogni casella colorata. Poi controlla con uno specchio messo sulla linea.

::: figure fig:symm-complete {fig=s7-symm-complete width=0.95}
(a) Mezzo razzo a sinistra della linea. (b) Ogni casella viene copiata nella casella alla stessa distanza dalla linea, dall'altra parte, nella stessa riga.
:::

La copia non è la metà sinistra spostata verso destra. Una casella vicina alla linea resta vicina alla linea, e una casella lontana dalla linea resta lontana. La pinna sinistra del razzo diventa la pinna destra. Se sposti la metà invece di ribaltarla, tutte e due le pinne puntano dalla stessa parte e il razzo non è simmetrico.

::: example ex:symm-count-squares (Conta dalla linea)
Un asse di simmetria corre lungo una riga della griglia. Una casella colorata si trova nella riga 3, e tra lei e la linea ci sono 4 caselle. Dove sta la sua immagine? Anche lei nella riga 3, dall'altra parte della linea, con 4 caselle in mezzo. Le righe non cambiano quando la linea è verticale. Le colonne non cambiano quando la linea è orizzontale.
:::

## Una linea in diagonale

Un asse di simmetria può anche attraversare le caselle in diagonale, da vertice a vertice, come nella @fig:symm-diagonal-mirror. Ora il conteggio è diverso. Numera le colonne da sinistra e le righe dal basso, partendo da 0. Il punto P sta nell'incrocio 5 a destra e 2 in alto. La sua immagine $P'$ sta 2 a destra e 5 in alto. La piega scambia i due numeri.

::: figure fig:symm-diagonal-mirror {fig=s7-symm-diagonal-mirror width=0.5}
Un asse di simmetria da vertice a vertice attraverso una griglia. Ogni casella colorata ha la sua immagine dall'altra parte. Il segmento $PP'$ incontra la linea formando un angolo retto.
:::

Perché funziona così? Il segmento da P a $P'$ attraversa le caselle da vertice a vertice, in alto e verso sinistra. La linea le attraversa in alto e verso destra. Le due diagonali di un quadrato si incontrano formando un angolo retto, quindi il segmento incontra la linea formando un angolo retto. La incontra nel punto 3.5 a destra e 3.5 in alto, a metà strada. È proprio ciò che dice la @prop:symm-point-image su un punto e la sua immagine.

::: check chk:symm-grid
1. Su una griglia con una linea verticale, una casella colorata tocca la linea a sinistra. Dove sta la sua immagine?
2. Su una griglia con una linea da vertice a vertice, come nella @fig:symm-diagonal-mirror, un punto sta 4 a destra e 1 in alto. Dove sta la sua immagine?
3. Disegna una L maiuscola su carta quadrettata, due caselle a sinistra di una linea verticale. Disegna la sua immagine. Da che parte punta il piede dell'immagine?
:::

## Gioco: figure allo specchio

Un gioco per due giocatori. Disegna una griglia di 8 per 6 caselle e un asse di simmetria al centro, come nella @fig:symm-game.

::: figure fig:symm-game {fig=s7-symm-game width=0.5}
Un gioco in corso. Il Giocatore 2 ha messo il 4 una casella troppo vicino alla linea. La casella tratteggiata è il posto giusto.
:::

1. Il Giocatore 1 colora una casella a sinistra della linea e ci scrive 1 dentro.
2. Il Giocatore 2 colora a destra la casella immagine e anche lui ci scrive dentro 1.
3. Continuate con 2, 3, 4 e così via, fino a 10.
4. Alla fine, il Giocatore 1 controlla ogni casella del Giocatore 2 con uno specchio messo sulla linea. Il Giocatore 2 guadagna un punto per ogni casella al posto giusto.
5. Poi i giocatori si scambiano e giocano su una nuova griglia. Il giocatore con più punti vince.

Per un gioco più difficile, disegna la linea in diagonale attraverso la griglia.
