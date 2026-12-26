---
title: Note
source: content/A7-commutative-algebra/01-prime-spectrum/notes.md
source_hash: "bfea44ba"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Noether del 1921 sulla teoria degli ideali fece degli ideali di un anello commutativo, e della condizione sulle catene di ideali, i principali oggetti di studio [@noether1921]. Krull prese gli ideali primi come nozione fondamentale. Nel 1928 studiò catene di ideali primi e dimostrò il teorema dell'ideale principale, l'inizio della teoria della dimensione [@krull1928b]. Nel 1929 dimostrò, tramite un buon ordinamento dell'anello, che ogni ideale proprio è contenuto in un ideale massimale [@krull1929]. La dimostrazione del @thm:prsp-nilradical usa la stessa idea nella forma del lemma di Zorn. L'insieme di tutti i primi come spazio arrivò dopo, dalla geometria algebrica. Il Libro Rosso di Mumford disegnò $\operatorname{Spec}\mathbb{Z}[x]$ come un piano sopra la retta $\operatorname{Spec}\mathbb{Z}$, l'immagine della @fig:prsp-opening [@mumford1999]. Nel 1969 Hochster stabilì quali spazi topologici sono spettri di anelli [@hochster1969].

## Dove porta questo capitolo

Il Capitolo 2 associa un anello locale a ogni punto dello spettro e determina i primi di un anello di frazioni. Il Capitolo 6 dimostra il Nullstellensatz, che identifica i punti chiusi di $\operatorname{Spec} k[x_1, \dots, x_n]$ per $k$ algebricamente chiuso, e calcola $\dim k[x_1, \dots, x_n] = n$. Il Capitolo 7 dimostra il teorema dell'ideale principale e mostra che i primi di un anello noetheriano hanno altezza finita.

In Mathlib [@mathlib2026], lo spettro è `PrimeSpectrum`, con la topologia `PrimeSpectrum.zariskiTopology`. Gli insiemi $V(I)$ e $D(f)$ sono `PrimeSpectrum.zeroLocus` e `PrimeSpectrum.basicOpen`. L'applicazione della @prop:prsp-functorial è `PrimeSpectrum.comap`, e il @thm:prsp-nilradical è `nilradical_eq_sInf`. Il @thm:prsp-correspondence è `PrimeSpectrum.vanishingIdeal_zeroLocus_eq_radical` con `PrimeSpectrum.zeroLocus_vanishingIdeal_eq_closure`. Il @thm:prsp-irreducible è `PrimeSpectrum.isIrreducible_iff_vanishingIdeal_isPrime`. I primi minimali sono `Ideal.minimalPrimes`, la dimensione di Krull è `ringKrullDim`, e l'altezza è `Ideal.height`; per un primo `p : PrimeSpectrum R` è `Order.height p` per `PrimeSpectrum.height_eq_orderHeight`. La @prop:prsp-dim-zx non è ancora in Mathlib in questa forma.

## Altri libri

[@atiyahmacdonald1969, Capitolo 1] dimostra i fatti sul nilradicale e sul radicale, e gli esercizi del suo Capitolo 1 sviluppano la topologia di Zariski. [@eisenbud1995, Capitolo 1] mostra le origini della materia nella teoria dei numeri e nella geometria, e collega gli ideali alle varietà. [@matsumura1986, Capitolo 2] tratta lo spettro e compie i primi passi nella teoria della dimensione.
