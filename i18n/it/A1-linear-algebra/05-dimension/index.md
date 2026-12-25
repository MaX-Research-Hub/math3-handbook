---
title: Indipendenza, base e dimensione
source: content/A1-linear-algebra/05-dimension/index.md
source_hash: "c490815f"
translator: agent
reviewed_by: ""
---

Prendi tre frecce nello spazio. Se la terza sta nel piano delle prime due, le tre frecce generano soltanto quel piano e la terza non aggiunge nulla al sottospazio generato. Se la terza punta fuori dal piano, le tre frecce generano tutto lo spazio. La @fig:dimension-opening mostra i due casi. Nel primo caso la lista contiene più vettori di quanti ne occorrano per il suo sottospazio generato. Nel secondo caso nessun vettore si può eliminare.

::: figure fig:dimension-opening {fig=a1-dimension-opening width=0.95}
Tre frecce in $\mathbb{R}^3$. (a) La freccia $\mathbf{w}$ sta nel piano di $\mathbf{u}$ e $\mathbf{v}$, quindi le tre generano soltanto il piano. (b) La freccia $\mathbf{w}$ punta fuori dal piano e le tre generano $\mathbb{R}^3$.
:::

In questo capitolo rendiamo precisi i due casi. Una lista è linearmente indipendente quando nessun vettore di essa è una combinazione degli altri, e una base è una lista indipendente che genera lo spazio. Il teorema principale afferma che tutte le basi di uno spazio hanno lo stesso numero di vettori. Quel numero è la dimensione dello spazio: 3 per $\mathbb{R}^3$, $n + 1$ per $\mathcal{P}_n$, $n - r$ per lo spazio nullo di una matrice $m \times n$ di rango $r$. Una base assegna a ogni vettore una lista di coordinate, così ogni spazio di dimensione $n$ funziona come $\mathbb{R}^n$. Il capitolo si conclude con i quattro sottospazi di una matrice e le loro dimensioni, e con la dimensione di una somma di due sottospazi.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire per eliminazione se una lista di vettori è linearmente indipendente;
- enunciare il lemma di scambio e usarlo per confrontare le lunghezze di liste indipendenti e liste generatrici;
- trovare una base di un sottospazio a partire da una lista generatrice ed estendere una lista indipendente a base;
- calcolare la dimensione di spazi di liste, matrici e polinomi, e dei loro sottospazi;
- trovare le coordinate di un vettore rispetto a una base;
- trovare una base e la dimensione di ciascuno dei quattro sottospazi di una matrice e spiegare perché il rango delle righe è uguale al rango delle colonne;
- calcolare la dimensione di una somma di due sottospazi dalla dimensione della loro intersezione.

## Prerequisiti

Ti servono il [[span|sottospazio generato]] del Capitolo 1, la [[reduced-echelon-form|forma a scala ridotta]], il [[rank-of-matrix|rango]] e le [[special-solution|soluzioni speciali]] del Capitolo 2, e l'[[inverse-matrix|inversa]] e la [[transpose|trasposta]] del Capitolo 3. Dal Capitolo 4 ti servono gli [[vector-space|spazi vettoriali]], i [[subspace|sottospazi]], lo [[column-space|spazio delle colonne]] e lo [[null-space|spazio nullo]], e la [[subspace-sum|somma di due sottospazi]]. Due risultati del Capitolo 2 fanno gran parte del lavoro. Un sistema omogeneo con più incognite che equazioni ha una soluzione non nulla (@cor:more-unknowns), e le soluzioni speciali danno ogni soluzione di $A\mathbf{x} = \mathbf{0}$ in un solo modo (@thm:rank-nullity). Dal volume compagno sulle dimostrazioni, questo capitolo usa la dimostrazione per assurdo e l'induzione.
