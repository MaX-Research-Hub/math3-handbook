---
title: Costruire con mattoni
source: content/G9-differential-topology/07-handle-decompositions/01-hndl-opening.md
source_hash: "0220f0e5"
translator: agent
reviewed_by: ""
---

In un punto critico di indice $\lambda$ entra una cella di dimensione $\lambda$, a meno di omotopia (@thm:mrse-cell). Una cella è sottile e una varietà è spessa. Quindi rendiamo la cella spessa: il mattone per l'indice $\lambda$ in dimensione $n$ è il prodotto $D^\lambda \times D^{n-\lambda}$, ed è incollato lungo $S^{\lambda-1} \times D^{n-\lambda}$.

## Mattoni per una superficie

In dimensione $2$ ci sono tre mattoni. Un disco $D^0 \times D^2$ viene messo sul tavolo. Una striscia $D^1 \times D^1$ viene incollata per le sue due estremità $S^0 \times D^1$. Un coperchio $D^2 \times D^0$ viene incollato lungo tutto il bordo $S^1$.

Prendi un disco, incolla una striscia al suo bordo e chiudi con coperchi. Ci sono due modi di incollare la striscia, come con le strisce di carta della @fig:tubn-opening. Se la striscia è diritta, disco e striscia formano un anello, che ha due bordi. Due coperchi lo chiudono, e il risultato è la sfera $S^2$. Se la striscia ha un mezzo giro, disco e striscia formano un nastro di Möbius, che ha un bordo. Un coperchio lo chiude, e il risultato è il piano proiettivo.

| Superficie | Dischi | Strisce | Coperchi | $\chi$ |
| --- | --- | --- | --- | --- |
| sfera, costruita da un disco e un coperchio | $1$ | $0$ | $1$ | $2$ |
| sfera, costruita con una striscia diritta | $1$ | $1$ | $2$ | $2$ |
| piano proiettivo | $1$ | $1$ | $1$ | $1$ |
| toro | $1$ | $2$ | $1$ | $0$ |

La caratteristica di Eulero è il numero di dischi meno il numero di strisce più il numero di coperchi. La sfera compare due volte in questa tabella. La seconda riga ha una striscia e un coperchio in più, e questi due mattoni si cancellano a vicenda.

## Domande per questo capitolo

1. Da che cosa dipende il risultato dell'incollaggio? Il bordo del mattone ha angoli, e la striscia può avere dei mezzi giri. La @sec:hndl-handles risponde a tutti e due i punti.
2. Quali varietà si possono costruire? Ogni varietà compatta si può costruire, poiché ognuna ammette una funzione di Morse. La @sec:hndl-morse trasforma un punto critico in un mattone e un mattone in un punto critico.
3. Possiamo scegliere l'ordine? Possiamo incollare prima tutti i dischi, poi tutte le strisce, e così via (@sec:hndl-order). Leggendo dall'alto, un coperchio è un disco e un disco è un coperchio.
4. Quali numeri descrivono l'elenco? Ogni mattone di indice $\lambda + 1$ scorre su ogni mattone di indice $\lambda$ un certo numero di volte. Questi numeri formano matrici, e le matrici conoscono l'omologia (@sec:hndl-complex).
5. Quali modifiche dell'elenco mantengono la varietà? Una striscia può scorrere su un'altra (@sec:hndl-slides). Questo basta per trovare tutte le superfici chiuse (@sec:hndl-surfaces), ed è un buon linguaggio nelle dimensioni $3$ e $4$ (@sec:hndl-low).

Il disegno di una striscia su un disco nasconde due cose: come la parte incollata $S^{\lambda-1} \times D^{n-\lambda}$ ruota attorno alla sfera $S^{\lambda-1}$, e che questa sfera può essere annodata.

::: check chk:hndl-opening
1. Due strisce vengono incollate a un disco, affiancate, e tutte e due sono diritte. Quanti coperchi chiudono la superficie, e quale superficie è?
2. Due strisce diritte vengono incollate a un disco in modo che le loro estremità si alternino lungo il bordo. Quanti bordi ha il risultato?
3. Che cosa è $D^\lambda \times D^{n-\lambda}$ come spazio? Qual è la differenza tra i mattoni per due valori di $\lambda$?
4. Costruisci un anello e un nastro di Möbius senza coperchi. Qual è $\chi$ in tutti e due i casi?
:::
