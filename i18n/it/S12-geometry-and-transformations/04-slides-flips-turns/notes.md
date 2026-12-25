---
title: Note
source: content/S12-geometry-and-transformations/04-slides-flips-turns/notes.md
source_hash: "1e7c5952"
translator: agent
reviewed_by: ""
---

## Storia

Gli *Elementi* di Euclide, scritti intorno al 300 a.C., usano già l'idea del ricalco. La Proposizione 4 del Libro I afferma che due triangoli con due lati uguali e l'angolo uguale compreso tra essi hanno basi uguali. Euclide lo dimostra sovrapponendo un triangolo all'altro: il primo triangolo viene applicato al secondo, e i suoi vertici cadono sui vertici del secondo [@joyce1996c]. La sua Nozione comune 4 afferma che cose che coincidono l'una con l'altra sono uguali tra loro [@joyce1996c]. Quindi sovrapporre una figura a un'altra è stato uno strumento della geometria fin dall'inizio.

Euclide usò questo metodo raramente, e lettori successivi si chiesero se in una dimostrazione sia lecito muovere una figura. Nel 1872 Felix Klein diede la risposta che questo capitolo segue. Nel suo programma di Erlangen disse che ogni geometria studia le proprietà che una famiglia di trasformazioni conserva [@kleiner1986]. Per la geometria di questo libro, le trasformazioni sono le isometrie, e le proprietà che esse conservano sono lunghezze, angoli, rette e rette parallele. La famiglia delle trasformazioni divenne uno dei primi esempi di gruppo [@kleiner1986].

::: note {for=history}
Euclide muove un triangolo nella Proposizione 4 del Libro I, ma nella maggior parte delle altre dimostrazioni evita le trasformazioni. La Proposizione 2 del Libro I copia un segmento in un punto dato con una costruzione di circonferenze [@joyce1996c]. Noi sposteremmo il segmento con un ricalco.
:::

## Dove porta questo capitolo

Il Capitolo 5 chiama due figure congruenti quando un'isometria porta l'una sull'altra. I lati uguali e gli angoli uguali dei triangoli congruenti derivano quindi dalla @prop:mov-basic. Il Capitolo 6 aggiunge una trasformazione che non è un'isometria, l'omotetia da un punto, che conserva gli angoli e cambia tutte le lunghezze in un unico rapporto. In S14 il quarto di giro $(x, y) \mapsto (-y, x)$ della @prop:mov-quarter-turn dà il criterio per due rette perpendicolari. S16 dimostra il fatto fondamentale di questo capitolo a partire dagli assiomi. In S23 una traslazione diventa l'addizione di un vettore, e le trasformazioni del piano diventano i primi esempi di gruppi.

## Altri libri

Coxeter e Greitzer [@coxeter1967] hanno un capitolo sulle trasformazioni. Tratta traslazioni, rotazioni, mezzi giri, simmetrie assiali e omotetie, e le usa per risolvere problemi sui triangoli. Jacobs [@jacobs2003] ha un capitolo sulle trasformazioni. Costruisce traslazioni e rotazioni a partire da due simmetrie assiali, come fa il @thm:mov-two-flips. Kiselev [@kiselev2006] dimostra le proprietà dei triangoli congruenti con il metodo di Euclide, sovrapponendo un triangolo all'altro. Armstrong [@armstrong1988] parte dalle simmetrie delle figure e le trasforma in gruppi. È un libro per uno studio successivo.
