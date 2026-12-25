---
title: Note
source: content/G2-classical-geometry/07-spherical-geometry/notes.md
source_hash: "6c432207"
translator: agent
reviewed_by: ""
---

## Storia

Archimede dimostrò intorno al 225 a.C. che l'area di una sfera è quattro volte l'area di una circonferenza massima [@heath1897]. Albert Girard enunciò nel 1629 che l'area di un triangolo sferico è il suo eccesso angolare, nella forma della proporzione dell'@exr:sph-girard-invention [@girard1629].

Eulero enunciò la formula $V - E + F = 2$ per i poliedri nel 1758 [@euler1758]. Nel 1782 dedusse la trigonometria sferica da pochi primi principi [@euler1782]. Il suo articolo fissò le lettere $a$, $b$, $c$ per i lati e $A$, $B$, $C$ per gli angoli opposti. Adrien-Marie Legendre diede nel 1794 la dimostrazione della formula di Eulero con il teorema di Girard che diamo nel @thm:sph-legendre-euler [@legendre1794]. Felix Klein vide nel 1871 che la sfera con i punti antipodali identificati è una geometria in cui due rette si incontrano sempre, e la chiamò ellittica [@klein1871].

## Dove porta questo capitolo

Il Capitolo 3 studia il gruppo $\mathrm{SO}(3)$ delle rotazioni. Il Capitolo 8 mostra che il piano ellittico è il piano proiettivo reale. I Capitoli 10 e 11 costruiscono il piano iperbolico, dove i teoremi del coseno hanno $\cosh$ al posto di $\cos$ e l'area di un triangolo è il suo difetto angolare. Il Capitolo 12 riunisce la sfera, il piano e il piano iperbolico come geometrie a curvatura costante. In G3, la sfera è la superficie di curvatura $1$, e un teorema sull'integrale della curvatura estende il @thm:sph-girard a ogni superficie.

## Altri libri

[@vanbrummelen2013] insegna la trigonometria sferica partendo dalla sua storia nell'astronomia e nella navigazione. [@needham2023, Capitolo 3] dimostra le proprietà della proiezione stereografica con ragionamenti geometrici al posto dei nostri calcoli. Mathlib non ha triangoli sferici, non ha il teorema di Girard e non ha le leggi sferiche [@mathlib2026]. Ha la sfera unitaria come `Metric.sphere 0 1`, la distanza sferica come `InnerProductGeometry.angle`, il gruppo ortogonale come `Matrix.orthogonalGroup`, la riflessione rispetto a un sottospazio come `reflection` e la proiezione stereografica come `stereographic`.
