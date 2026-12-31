---
title: Connessioni sui fibrati vettoriali e connessione di Levi-Civita
source: content/G8-riemannian-geometry/02-levi-civita-connection/index.md
source_hash: "8da9dbff"
translator: agent
reviewed_by: ""
---

Percorri una volta un parallelo sulla sfera unitaria e porta con te una freccia. Tieni la freccia tangente alla sfera e non ruotarla più di quanto la superficie ti costringa a fare. Quando sei tornato al punto di partenza, essa punta in un'altra direzione. Sul parallelo a $60^\circ$ dal polo nord essa punta esattamente nella direzione opposta. La @fig:lcc-opening mostra il calcolo alla base di ciò: un campo tangente viene differenziato in $\mathbb{R}^3$ e si conserva solo la parte tangente della derivata.

::: figure fig:lcc-opening {fig=g8-lcc-opening width=1.0}
Un campo tangente sulla sfera unitaria e la sua derivata. (a) Il campo unitario $X$ che punta a est lungo il parallelo a $60^\circ$ dal polo nord. (b) La sua derivata $X'$ lungo il parallelo, calcolata in $\mathbb{R}^3$. Ha lunghezza $1$ e punta verso l'asse, quindi non è tangente alla sfera. (c) La parte tangente di $X'$. Ha lunghezza $\cos 60^\circ = 0.5$ e punta verso nord. Tutte le frecce sono disegnate alla metà della loro lunghezza.
:::

Una varietà che non sta in $\mathbb{R}^N$ non ha uno spazio esterno in cui derivare e poi proiettare. Questo capitolo trova la derivata che appartiene a una metrica riemanniana.

Due regole definiscono una connessione su qualsiasi fibrato vettoriale e una matrice di $1$-forme la descrive (Sezioni 2.1 e 2.2). Trasporta vettori lungo curve (Sezione 2.3) e passa ad altri fibrati (Sezione 2.4). La sua curvatura si annulla esattamente quando esistono riferimenti paralleli vicino a ogni punto (Sezione 2.5). Poi un omomorfismo dal gruppo fondamentale la descrive (Sezione 2.6).

Sul fibrato tangente di una varietà riemanniana esiste esattamente una connessione che conserva la metrica e non ha torsione (Sezione 2.7). Riferimenti ortonormali la calcolano, ed essa dà l'hessiana e la divergenza (Sezione 2.8). Un programma calcola il trasporto (Sezione 2.9).

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se un operatore sulle sezioni è una connessione e calcolare la sua matrice di $1$-forme in un riferimento;
- trasportare un vettore lungo una curva risolvendo un'equazione differenziale lineare;
- calcolare la curvatura con l'equazione di struttura e verificare se esistono riferimenti paralleli;
- descrivere fibrati piatti con omomorfismi del gruppo fondamentale;
- dimostrare il teorema di Levi-Civita e calcolare i simboli di Christoffel da una metrica;
- trovare le forme di connessione di un riferimento ortonormale;
- scrivere l'hessiana, la divergenza e l'equazione di Killing con $\nabla$;
- calcolare il trasporto parallelo con i numeri duali e i passi di Runge-Kutta.

## Prerequisiti

Capitolo 1 di questo libro: riferimenti ortonormali, prodotti, quozienti, metriche biinvarianti e la densità di una metrica. Da G4: un [[vector-bundle|fibrato vettoriale]] con i suoi riferimenti, la [[exterior-derivative|derivata esterna]] e la [[lie-bracket-vector-fields|parentesi di Lie]], e il teorema di Frobenius. Da G5: gli [[covering-space|spazi di rivestimento]] e il [[fundamental-group|gruppo fondamentale]]. Da N3: il teorema di Picard-Lindelöf. Da G3, come caso di superfici: simboli di Christoffel e derivata covariante per proiezione.
