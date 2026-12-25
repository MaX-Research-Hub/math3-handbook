---
title: Istogrammi
source: content/S13-data-and-chance/02-dot-plots-histograms/04-dph-histograms.md
source_hash: "535ed2a0"
translator: agent
reviewed_by: ""
---

La tabella delle frequenze per classi della Sezione 3 ha 8 classi e 8 frequenze. Per vederla subito, Leo disegna una barra su ogni classe, alta quanto la sua frequenza. Ottiene così la @fig:dph-opening, all'inizio del capitolo. Le barre si toccano, perché le classi si toccano: la classe da 145 a meno di 150 finisce dove inizia la successiva.

## Disegnare un istogramma

::: definition def:dph-histogram (Istogramma) {lean="none: the school name for the picture of a grouped frequency table, drawn as touching bars on a number line"}
Un **istogramma** di una tabella delle frequenze per classi con classi di uguale ampiezza è un disegno su una retta dei numeri. Su ogni classe c'è una barra larga quanto la classe e alta quanto la sua frequenza. Le barre vicine si toccano, senza spazi tra loro.
:::

Un istogramma sembra un diagramma a barre, ma è diverso in due modi. L'asse orizzontale è una retta dei numeri, con i dati in ordine. E le barre si toccano, perché sulla retta non ci sono buchi tra le classi. Una classe con frequenza 0 è un vuoto nei dati, e si vede come uno spazio vuoto sulla retta.

::: example ex:dph-read (Leggere un istogramma)
Guarda la @fig:dph-opening. Quanti alunni sono più bassi di 145 cm? Quale frazione della classe è alta almeno 155 cm?

Passo 1. Più bassi di 145 cm significa le classi da 135 a meno di 140 e da 140 a meno di 145. Sono $2 + 3 = 5$ alunni.

Passo 2. Almeno 155 cm significa le ultime quattro classi: $4 + 3 + 2 + 1 = 10$ alunni. Sono $\dfrac{10}{30} = \dfrac{1}{3}$ della classe di Leo.

Passo 3. Non possiamo dire quanti alunni sono più bassi di 152 cm. Il valore 152 sta dentro una classe, e l'istogramma non mostra le altezze al suo interno.
:::

::: example ex:dph-not-histogram (Un controesempio: un diagramma a barre di categorie)
Il diagramma a barre del Capitolo 1 mostra come gli alunni arrivano a scuola: a piedi, in autobus, in bicicletta e in macchina. Le sue barre sono separate, e potremmo metterle in qualsiasi ordine. Questo non è un istogramma. I dati sono qualitativi, quindi non c'è una retta dei numeri e non ci sono classi. Un istogramma serve solo per dati quantitativi.
:::

## Le aree delle barre

L'occhio legge una barra dalla sua area, non solo dalla sua altezza. Con larghezze uguali, questo non crea problemi.

::: proposition prop:dph-area (Le aree sono proporzionali alle frequenze)
In un istogramma con $K$ classi, tutte di ampiezza $w$, e frequenze $f_1, f_2, \ldots, f_K$, l'area della barra numero $i$ è $w \times f_i$. Quindi il rapporto tra le aree di due barre è il rapporto tra le loro frequenze, e l'area totale delle barre è $w \times n$, dove $n$ è il numero di dati.
:::

::: proof
La barra numero $i$ è un rettangolo di larghezza $w$ e altezza $f_i$, quindi la sua area è $w \times f_i$. Per due barre, $\dfrac{w \times f_i}{w \times f_j} = \dfrac{f_i}{f_j}$, perché il fattore comune $w$ si semplifica. L'area totale è $w \times f_1 + w \times f_2 + \cdots + w \times f_K = w \times (f_1 + f_2 + \cdots + f_K)$. Per la Sezione 3, ogni valore sta in una sola classe, quindi la somma delle frequenze è $n$. L'area totale è $w \times n$.
:::

Quindi la frazione dei dati in alcune classi è la frazione dell'area totale relativa a quelle classi. Nella @fig:dph-opening, le barre da 145 a 155 cm occupano $\dfrac{7 + 8}{30} = \dfrac{1}{2}$ dell'area, quindi metà degli alunni sta in quella parte.

## Scegliere l'ampiezza

L'ampiezza cambia il disegno. La @fig:dph-widths disegna le stesse 30 altezze tre volte.

::: figure fig:dph-widths {fig=s13-dph-widths width=1}
Le stesse 30 altezze con tre ampiezze. (a) 2 cm: le barre saltano su e giù, e la forma è difficile da vedere. (b) 5 cm: la forma si vede, con un picco. (c) 20 cm: tre barre di 2, 22 e 6, e la forma si perde.
:::

Con 2 cm, la maggior parte delle barre contiene 0, 1, 2 o 3 alunni, e piccoli dettagli dei dati decidono il disegno. Con 20 cm, quasi tutti gli alunni cadono in una sola barra, e impariamo poco. L'ampiezza di 5 cm sta in mezzo tra le due. Nessuna regola dà l'ampiezza migliore. Prova due o tre ampiezze e tieni quella che mostra meglio la forma.

## Classi di ampiezza diversa

A volte le classi hanno ampiezze diverse. Una mattina un museo conta i suoi 40 visitatori per età. Ce ne sono 8 da 0 a meno di 10 anni e 10 da 10 a meno di 20. Ce ne sono 7 da 20 a meno di 30, e 15 da 30 a meno di 60. Nella @fig:dph-unequal (a), l'altezza di ogni barra è la sua frequenza. La barra larga da 30 a 60 sembra enorme, molto più grande delle altre. Ma copre 30 anni, il triplo dell'ampiezza delle altre.

::: figure fig:dph-unequal {fig=s13-dph-unequal width=1}
Le età di 40 visitatori del museo. (a) Sbagliato: l'altezza è la frequenza, e la barra larga sembra troppo grande. (b) Corretto: l'altezza è la frequenza per ogni anno di età, quindi l'area di ogni barra è la sua frequenza.
:::

Per la @prop:dph-area, l'occhio confronta le aree. Facciamo allora in modo che l'area di ogni barra sia la sua frequenza: l'altezza è la frequenza divisa per l'ampiezza. Questa altezza è un [[rate|tasso]], il numero di visitatori per ogni anno di età. Per le quattro classi è $\dfrac{8}{10} = 0.8$, $\dfrac{10}{10} = 1$, $\dfrac{7}{10} = 0.7$ e $\dfrac{15}{30} = 0.5$. Nella @fig:dph-unequal (b), l'ultima barra è la più bassa. Per ogni anno di età, il museo ha avuto meno visitatori da 30 a 60 anni che nelle altre classi.

::: pitfall pit:dph-unequal (Ampiezze diverse disegnate con la frequenza come altezza)
Se le ampiezze non sono uguali e le altezze sono le frequenze, le barre larghe sembrano troppo grandi. Dividi ogni frequenza per l'ampiezza della sua classe e usa il risultato come altezza. Così ogni area è una frequenza e il disegno è corretto. Con ampiezze uguali, tutte le altezze sono divise per lo stesso numero, e la forma non cambia.
:::

::: check chk:dph-histograms
1. Guarda la @fig:dph-opening. Quanti alunni sono alti almeno 150 cm e meno di 160 cm?
2. Perché le barre di un istogramma si toccano?
3. Un istogramma ha classi di ampiezza 10 e frequenze 3, 9, 6 e 2. Qual è l'area totale delle barre?
4. Una classe da 20 a meno di 50 contiene 12 valori. Quanto è alta la sua barra, quando l'area di ogni barra è la sua frequenza?
:::
