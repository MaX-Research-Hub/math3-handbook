---
title: Note
source: content/N9-partial-differential-equations/06-wave-equation/notes.md
source_hash: "7590166f"
translator: agent
reviewed_by: ""
---

## Storia

D'Alembert nel 1747 scrisse il moto di una corda come somma di due onde [@dalembert1747]. Eulero volle presto curve più generali di quelle ammesse da D'Alembert, e la disputa su che cosa sia una funzione andò avanti per decenni (@exr:pwv-functions). Nei suoi scritti sul suono Eulero trovò l'equazione delle onde per l'aria, anche per onde cilindriche e sferiche [@euler1766].

Poisson risolse l'equazione in tre e in due dimensioni con integrali [@poisson1819]. Kirchhoff aveva bisogno di altro, di una formula per la luce dietro un'apertura in uno schermo. Il suo articolo sui raggi luminosi dà l'onda in un punto a partire dai suoi valori su una superficie chiusa a tempi precedenti [@kirchhoff1883]. La formula di questo capitolo è il caso di una sfera (@exr:pwv-light-rays).

Huygens spiegò i percorsi della luce con piccole onde. Ogni punto che la luce raggiunge emette un'onda, e la luce a un tempo successivo sta sull'inviluppo comune di tutte queste onde [@huygens1690]. Non disse perché non c'è luce dietro l'inviluppo. Hadamard chiese per quali equazioni vale la forma netta del principio, e usò il metodo della discesa per equazioni in un numero pari di dimensioni [@hadamard1923].

## Dove porta

Il Capitolo 7 risolve l'equazione delle onde su insiemi limitati con autofunzioni. Il Capitolo 8 dimostra con l'energia che la velocità è finita in ogni dimensione, e che le soluzioni su insiemi limitati sono uniche. Il Capitolo 11 ritrova le formule con la trasformata di Fourier, e le scrive con una soluzione fondamentale.

## Altri libri

[@evans2010, Sezione 2.4] contiene le formule per ogni $n$, le sorgenti e l'energia. [@john1982, Capitoli 2 e 5] tratta la retta, le medie sferiche e la discesa. [@strauss2008, Capitoli 2, 3 e 9] contiene molti esempi sulla retta e nello spazio.

Mathlib contiene la derivazione sotto il segno di integrale come `hasDerivAt_integral_of_dominated_loc_of_deriv_le` e la misura superficiale della sfera unitaria come `MeasureTheory.Measure.toSphere` [@mathlib2026]. Le formule di d'Alembert, Kirchhoff e Poisson non sono in Mathlib.
