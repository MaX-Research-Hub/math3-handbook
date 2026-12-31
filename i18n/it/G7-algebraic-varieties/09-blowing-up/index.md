---
title: Scoppiamento
source: content/G7-algebraic-varieties/09-blowing-up/index.md
source_hash: "72e3e4d6"
translator: agent
reviewed_by: ""
---

La curva $y^2 = x^3 + x^2$ incontra se stessa nell'origine. Lì i due rami si incrociano in direzioni diverse. Come possiamo aprire l'incrocio, in modo che i rami passino per due punti distinti (@fig:blw-opening)? Ovunque altrove la curva deve restare la stessa.

::: figure fig:blw-opening {fig=g7-blw-opening width=0.95}
Il nodo $y^2 = x^3 + x^2$, e la curva dei punti $(x, y_1)$ con $y_1 = y/x$, cioè la pendenza della retta per $(0, 0)$ e $(x, y)$. Due punti stanno sopra l'origine della prima curva, con pendenze $1$ e $-1$.
:::

La risposta è: insieme a ogni punto annotiamo una direzione. Un punto diverso dall'origine appartiene a esattamente una retta per l'origine, e lì non cambia niente. L'origine appartiene a tutte queste rette, quindi la sostituiamo con l'insieme di tutte queste rette, una retta proiettiva. Questo è lo scoppiamento del piano nell'origine.

Un passo non è sempre sufficiente, ma dimostriamo che ogni curva piana senza componenti ripetute diventa liscia dopo un numero finito di scoppiamenti. Le molteplicità dei punti lungo il processo danno il numero di intersezione di due curve in un punto. Correggono anche la formula del genere del Capitolo 8 per le curve con punti singolari.

La trasformazione di Cremona del Capitolo 3 diventa un morfismo dopo tre scoppiamenti. Su un piano con $r$ punti scoppiati una curva ha una classe, una riga di $r + 1$ interi, e due di queste righe danno il numero di punti comuni.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere lo scoppiamento di un punto in carte, e determinare la trasformata stretta di una curva in ogni carta;
- calcolare il cono tangente di una varietà in un punto, e riconoscerlo sulla curva eccezionale;
- risolvere i punti singolari di una curva piana passo per passo, e spiegare perché il processo termina;
- determinare un numero di intersezione e il genere di una curva singolare dalle molteplicità nei punti infinitamente vicini;
- descrivere la trasformazione di Cremona e la proiezione di una quadrica con gli scoppiamenti;
- calcolare la classe di una curva su un piano scoppiato e il suo numero di autointersezione.

## Prerequisiti

Da questo libro servono i prodotti, le applicazioni razionali e le varietà complete (Capitolo 3), la dimensione (Capitolo 4), i parametri locali (Capitolo 5) e la molteplicità e i tipi $A_n$ dei punti singolari (Capitolo 6). La Sezione 9.5 usa il numero di intersezione, e la Sezione 9.8 il teorema di Bézout (Capitolo 7). La Sezione 9.6 usa il genere e i differenziali di una curva (Capitolo 8).

Da A7 servono la [[integral-closure|chiusura integrale]] di un dominio e la sua finitezza (Capitolo 5), gli [[artinian-ring|anelli artiniani]] (Capitolo 3) e gli [[discrete-valuation-ring|anelli di valutazione discreta]] (Capitolo 10).
