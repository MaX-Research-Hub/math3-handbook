---
title: Note
source: content/S19-trigonometry/10-double-half-angles/notes.md
source_hash: "78744ca7"
translator: agent
reviewed_by: ""
---

## Storia

Tolomeo aveva bisogno della corda della metà di un angolo per compilare la sua tavola delle corde, e ne dimostrò una regola. In termini moderni, la sua regola è la formula di bisezione del @thm:dha-half. Partì dalle corde di $72^\circ$ e $60^\circ$, i lati del pentagono e dell'esagono regolari. Con le regole per somme, differenze e metà, arrivò alle corde di $1\frac12^\circ$ e $\frac34^\circ$, e con queste compilò la tavola [@maor1998].

Euclide costruì il pentagono regolare nella Proposizione IV.11 degli Elementi con il triangolo aureo del Capitolo 2 (@fig:spa-golden) [@joyce1996iv11]. Quindi il valore di $\cos 36^\circ$ era noto sotto forma di costruzione molto prima che esistessero i coseni.

Nel 1593 François Viète pubblicò il prodotto dell'@exr:dha-viete. Fu la prima formula esatta per $\pi$ con infiniti passaggi [@oconnor2000a]. Viète la trovò con poligoni inscritti in una circonferenza con $4, 8, 16, \ldots$ lati, come nell'esercizio [@maor1998].

Una regola per le terne pitagoriche, pari a $m^2 - n^2$, $2mn$, $m^2 + n^2$ a meno di un fattore, si trova nel Libro X degli Elementi [@joyce1996x29]. Diofanto, probabilmente nel III secolo, divise un quadrato in due quadrati con una sostituzione che oggi leggiamo come una retta per un punto noto, come nella @fig:dha-rational [@bashmakova1997].

L'@ex:dha-cubic ha una lunga storia. Nel 1837 Pierre Wantzel dimostrò che le radici di $8x^3 - 6x - 1 = 0$ non sono costruibili con riga e compasso. Quindi l'angolo di $60^\circ$ non può essere diviso in tre parti uguali con riga e compasso, e il vecchio problema della trisezione dell'angolo non ha soluzione [@wantzel1837; @oconnor1997wa]. S16 descrive le lunghezze che riga e compasso possono costruire (@thm:cns-field).

## Dove porta

Il Capitolo 11 usa @exr:dha-double-tan per mostrare che $\pi = 16\arctan\frac15 - 4\arctan\frac{1}{239}$, una formula che è stata usata per calcolare molte cifre di $\pi$. Il Capitolo 12 risolve equazioni come $\cos 2x = \sin x$ scrivendo $\cos 2x = 1 - 2\sin^2 x$, il che porta a un'equazione di grado 2 in $\sin x$.

In N1, la riduzione di grado è il metodo standard per trovare l'area sotto il grafico di $\sin^2 x$. Le formule del @thm:dha-t trasformano l'area sotto molti grafici costruiti con $\sin x$ e $\cos x$ nell'area sotto il grafico di una frazione di polinomi. In T1 il metodo della @prop:dha-rational-points trova i punti razionali di altre circonferenze e coniche (@prop:dio-rational-circle). T1 trova anche tutte le terne pitagoriche primitive (@thm:dio-pythagorean).

## Altri libri

Gelfand e Saul [@gelfand2001] derivano le formule di duplicazione, bisezione e triplicazione dalle formule di addizione e sottrazione, e hanno molti problemi come l'@exr:dha-cos-product. Axler [@axler2012] dà le formule di duplicazione e bisezione con molti esercizi sulla scelta del segno. Maor [@maor1998] racconta più in dettaglio la storia del prodotto di Viète e del pentagono regolare.
