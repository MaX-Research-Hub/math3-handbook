---
title: Note
source: content/G2-classical-geometry/04-wallpaper-groups/notes.md
source_hash: "b3374c91"
translator: agent
reviewed_by: ""
---

## Storia

Evgraf Fedorov nel 1891 diede il primo elenco completo dei diciassette gruppi piani [@fedorov1891], negli stessi anni in cui lui e Arthur Schoenflies trovarono i 230 gruppi dei cristalli nello spazio. L'elenco dei gruppi piani fu riscoperto nel 1924 da George Pólya e Paul Niggli. L'articolo di Pólya presentava un motivo per ogni gruppo [@polya1924], e le sue tavole furono successivamente studiate dall'artista M. C. Escher [@schattschneider1987]. La riduzione di una base di un reticolo piano risale alla riduzione delle forme quadratiche binarie di Lagrange e Gauss [@gauss1801]. Doris Schattschneider spiegò i nomi internazionali e diede uno schema per riconoscere i gruppi [@schattschneider1978]. John Conway introdusse la firma dell'orbifold, e il libro [@conway2008] la usa per contare i gruppi del piano, della sfera e del piano iperbolico con un'unica regola.

## Dove porta questo capitolo

Il Capitolo 5 studia tutte le trasformazioni affini, che abbiamo usato per confrontare i gruppi cristallografici piani. Il Capitolo 7 studia la sfera, dove i gruppi finiti di $O(3)$ svolgono il ruolo dei gruppi puntuali. Il Capitolo 11 costruisce il piano iperbolico, dove i gruppi discreti hanno tassellazioni di triangoli con angoli $\pi/p$, $\pi/q$ e $\pi/r$ per $1/p + 1/q + 1/r < 1$. Le firme degli orbifold di quei gruppi hanno un costo maggiore di $2$. Nello spazio, lo stesso metodo di un reticolo e un gruppo puntuale dà i 230 gruppi cristallografici. Un teorema di Bieberbach afferma che in ogni dimensione ce ne sono solo un numero finito a meno di equivalenza affine.

## Altri libri

[@armstrong1988] dimostra la restrizione cristallografica e classifica i gruppi cristallografici piani con la teoria dei gruppi, in modo vicino alla @sec:wpg-seventeen. [@conway2008] sviluppa le firme degli orbifold e dimostra il @thm:wpg-cost con molte figure. [@schattschneider1978] è una breve guida al riconoscimento dei motivi. In Mathlib [@mathlib2026] un reticolo discreto in uno spazio vettoriale reale è `IsZLattice`, e un dominio fondamentale di un'azione di gruppo è `MeasureTheory.IsFundamentalDomain`.
