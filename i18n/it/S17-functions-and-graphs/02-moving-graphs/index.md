---
title: "Grafici in movimento: traslazioni, dilatazioni e simmetrie"
source: content/S17-functions-and-graphs/02-moving-graphs/index.md
source_hash: "938a233f"
translator: agent
reviewed_by: ""
---

Una palla viene lanciata verso l'alto da terra, e una seconda palla nello stesso modo da un balcone alto 15 m. I due grafici dell'altezza hanno la stessa forma. Il secondo grafico è il primo traslato di 15 m verso l'alto. Due ciclisti pedalano alla stessa velocità, e il secondo parte 3 secondi dopo e 10 m più indietro. Il grafico della sua distanza è il primo grafico traslato di 3 a destra e di 10 verso il basso. La @fig:tr-opening mostra entrambi i disegni.

::: figure fig:tr-opening {fig=s17-tr-opening width=1}
(a) L'altezza di una palla lanciata da terra (tratto pieno) e di una palla lanciata nello stesso modo da 15 m (tratteggiata). (b) La distanza di una ciclista (tratto pieno) e di un'amica che parte 3 secondi dopo e 10 m più indietro (tratteggiata). In ogni pannello il secondo grafico è una copia traslata del primo.
:::

Una piccola modifica a una formula spesso produce una semplice traslazione del grafico. Aggiungi un numero all'uscita, e il grafico si sposta verso l'alto o verso il basso. Aggiungi un numero all'ingresso, e si sposta a sinistra o a destra. Moltiplica l'uscita o l'ingresso, e il grafico si dilata o si comprime. Cambia un segno, e il grafico viene riflesso rispetto a un asse. Con queste trasformazioni possiamo disegnare un nuovo grafico a partire da un grafico che già conosciamo. Un disegno di $y = x^2$ ci dà i disegni di tutte le parabole, e un disegno di $y = \frac1x$ ci dà i disegni di molte funzioni fratte.

Le trasformazioni dell'ingresso riservano una sorpresa. Il grafico di $f(x - 3)$ si sposta di 3 a destra, e il grafico di $f(2x)$ diventa più stretto. In questo capitolo dimostriamo ogni regola, così che questa sorpresa abbia una spiegazione chiara. Impariamo anche in che ordine si fanno più trasformazioni.

::: note {for=teachers}
La Sezione 1 dimostra la traslazione verticale e introduce la funzione $f$, una spezzata, che viene trasformata in tutto il capitolo. La Sezione 2 dimostra la traslazione orizzontale; dedica del tempo al motivo del segno, con la domanda «dove la nuova funzione fa ciò che $f$ fa in 0?». La Sezione 3 tratta le due dilatazioni e mostra che per le potenze coincidono. La Sezione 4 tratta le due simmetrie e il mezzo giro, che prepara le funzioni pari e dispari del Capitolo 3. La Sezione 5 dimostra un teorema per $a f(b(x - h)) + k$ e ne ricava l'ordine delle trasformazioni. L'errore più comune del capitolo è leggere $f(2x - 6)$ come una traslazione di 6.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. disegnare i grafici di $f(x) + k$ e $f(x - h)$ a partire dal grafico di $f$, e spiegare la direzione di ogni traslazione;
2. disegnare i grafici di $a f(x)$ e $f(bx)$, e determinare dominio e immagine;
3. disegnare i simmetrici di un grafico rispetto all'asse $x$ e all'asse $y$, e riconoscere il mezzo giro $-f(-x)$;
4. descrivere il grafico di $a f(b(x - h)) + k$ come trasformazioni del grafico di $f$, nell'ordine giusto;
5. usare queste trasformazioni per disegnare rapidamente parabole, radici quadrate e semplici funzioni fratte.

## Che cosa ti serve

Dal Capitolo 1 ti servono il grafico di una funzione (@def:dom-graph), il dominio e l'immagine, e la notazione degli intervalli. Da S15 ti servono la forma canonica di una parabola (@def:par-vertex-form) e il suo grafico (@prop:par-vertex-form), il grafico di $y = ax^2$ (@prop:par-ax2), e la radice quadrata. Da S14, Capitolo 3, ti serve il grafico di $y = mx + b$.
