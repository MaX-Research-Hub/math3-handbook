---
title: Note
source: content/G7-algebraic-varieties/02-projective-varieties/notes.md
source_hash: "d5dd81f6"
translator: agent
reviewed_by: ""
---

## Storia

Nel suo trattato del 1822 Jean-Victor Poncelet studiò le proprietà delle figure che la proiezione centrale conserva [@poncelet1822]. Usò punti all'infinito e punti immaginari come se fossero punti ordinari. August Ferdinand Möbius descrisse ogni punto del piano nel 1827 mediante tre pesi nei vertici di un triangolo [@mobius1827]. Solo i rapporti tra i pesi contano, quindi sono coordinate omogenee, e la parte (b) della @fig:pvar-five le mostra. Julius Plücker usò i valori di tre funzioni lineari come coordinate nel suo libro del 1835 e li applicò alle curve di grado $3$ [@plucker1835]. Nel 1865 descrisse una retta nello spazio mediante sei coordinate omogenee [@plucker1865].

## Dove porta

Il Capitolo 3 definisce le applicazioni tra varietà proiettive e dimostra che la conica $xz = y^2$ è isomorfa a una retta. Il Capitolo 6 studia i punti singolari delle curve piane, e tra questi ci sono le cuspidi. Il Capitolo 7 completa la @prop:pvar-line-hypersurface: due curve piane di gradi $d$ ed $e$ senza una componente comune si incontrano in $de$ punti, contati con le loro molteplicità. Il Capitolo 10 fa dell'insieme delle rette di $\mathbb{P}^3$ una varietà proiettiva, e lì riappaiono le tre rette sghembe dell'@exr:pvar-transversals.

G2 Geometria Classica tratta il piano proiettivo con figure e assiomi, e il suo Capitolo 8 dimostra il teorema dell'@exr:pvar-pappus. Le coniche dei suoi Capitoli 6 e 9 sono i primi esempi delle varietà di questo libro. T4 Curve Ellittiche usa il piano proiettivo per le curve cubiche, il cui punto $[0 : 1 : 0]$ all'infinito è lo zero della legge di gruppo.

In Mathlib [@mathlib2026] lo spazio proiettivo è `Projectivization` e le forme sono `MvPolynomial.IsHomogeneous`. Il @lem:pvar-radical è `Ideal.IsHomogeneous.radical`. Il @thm:pvar-nullstellensatz non si trova nella libreria in questa forma.

## Altri libri

Reid comincia con le coniche piane e la conica per cinque punti, e passa alle varietà proiettive nella Sezione 5 [@reid1988]. Shafarevich tratta le varietà proiettive insieme ai loro sottoinsiemi aperti nel Capitolo I, Sezione 4 [@shafarevich2013]. La Lezione 1 di [@harris1992] contiene la cubica sghemba e il teorema dell'@exr:pvar-rational-normal-curve. Il breve libro di Hartshorne [@hartshorne1967] costruisce il piano proiettivo a partire dagli assiomi e dimostra il teorema dell'@exr:pvar-pappus. Fulton tratta le varietà proiettive nel Capitolo 4 e il teorema di Bézout per le curve piane proiettive nel Capitolo 5, e propone molte centinaia di esercizi [@fulton1969].
