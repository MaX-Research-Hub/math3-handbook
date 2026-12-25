---
title: "Traslazioni, simmetrie e rotazioni"
source: content/S12-geometry-and-transformations/04-slides-flips-turns/index.md
source_hash: "61e6ccec"
translator: agent
reviewed_by: ""
---

Un'artigiana stampa un bordo su un tessuto con un timbro. Il timbro ha la forma di una piccola bandiera. Dopo ogni stampa l'artigiana sposta il timbro e stampa di nuovo, e il bordo della @fig:mov-opening cresce. Può far scorrere il timbro lungo il tessuto, ribaltarlo o farlo ruotare sul tessuto. Quale movimento produce ogni nuova copia a partire dalla copia precedente? E perché ogni copia ha le stesse lunghezze e gli stessi angoli del timbro?

::: figure fig:mov-opening {fig=s12-mov-opening width=0.8}
Un bordo stampato con un solo timbro. Ogni copia si ottiene dalla precedente con un movimento del timbro. La copia 3 guarda dalla parte opposta, e la copia 4 è capovolta.
:::

La copia 2 sembra la copia 1 in una nuova posizione: il timbro è scivolato verso destra. La copia 3 guarda a sinistra. Nessuna traslazione e nessuna rotazione sul tessuto può produrla: l'artigiana ha dovuto ribaltare il timbro. La copia 4 è capovolta e si ottiene dalla copia 3 con un mezzo giro. In questo capitolo impari a descrivere questi movimenti con precisione, con le parole, con i disegni e con le coordinate. Poi scopri che cosa conserva ciascuno di essi.

::: note {for=teachers}
Questo capitolo trasforma le pieghe e le rotazioni di S7, Capitolo 4 in movimenti dell'intero piano. Un movimento porta ogni punto $P$ in un punto $P'$, e il capitolo tratta tre tipi: traslazioni, simmetrie e rotazioni. Il capitolo prende un fatto senza dimostrazione: questi movimenti conservano lunghezze e angoli, come fa un foglio di carta velina. Da ciò il capitolo dimostra che un movimento porta una retta in una retta e rette parallele in rette parallele, e che due simmetrie producono una traslazione o una rotazione. Le regole con le coordinate collegano i movimenti alle immagini simmetriche di S10, Capitolo 11. Ci sono tre errori comuni. Il primo è una rotazione nel verso sbagliato, per cui un quarto di giro dà $(y, -x)$ invece di $(-y, x)$. Il secondo riguarda un asse obliquo: l'immagine cercata andando in orizzontale o in verticale, invece che perpendicolarmente all'asse. Il terzo è una traslazione di $(3, -2)$ letta come uno spostamento di 3 in basso. Il Capitolo 5 definisce le figure congruenti con questi movimenti, e il Capitolo 6 aggiunge l'omotetia da un punto.
:::

## Obiettivi

Dopo questo capitolo saprai:

- trovare l'immagine di un punto e di una figura mediante una traslazione, una simmetria e una rotazione, su carta e con le coordinate;
- usare le regole $(x, y) \mapsto (x + a, y + b)$, $(x, y) \mapsto (x, -y)$, $(x, y) \mapsto (-x, y)$, $(x, y) \mapsto (y, x)$, $(x, y) \mapsto (-x, -y)$ e $(x, y) \mapsto (-y, x)$;
- trovare l'asse di simmetria di una simmetria e il centro di una rotazione a partire da un punto e dalla sua immagine;
- spiegare perché un'isometria porta una retta in una retta e rette parallele in rette parallele;
- distinguere una simmetria da una rotazione in base al verso di rotazione, e sostituire due simmetrie con una traslazione o una rotazione.

## Prima di cominciare

Ti servono gli [[line-of-symmetry|assi di simmetria]] e la [[turn-symmetry|simmetria di rotazione]] di S7, Capitolo 4, dove una piega porta un punto $A$ nella sua immagine $A'$. Ti servono i [[degree|gradi]] di un [[full-turn|giro completo]], il senso [[anticlockwise|antiorario]] e le rette [[perpendicular|perpendicolari]] di S7, Capitolo 1. Da S10, Capitolo 11 ti servono il [[coordinate-plane|piano cartesiano]], le [[coordinates|coordinate]] di un punto e le immagini simmetriche di un punto rispetto agli assi. Dal Capitolo 3 ti serve l'[[perpendicular-bisector|asse]] di un segmento: la retta passante per il suo [[midpoint|punto medio]] e perpendicolare a esso.
