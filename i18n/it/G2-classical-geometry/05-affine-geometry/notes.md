---
title: Note
source: content/G2-classical-geometry/05-affine-geometry/notes.md
source_hash: "8f3ecd9c"
translator: agent
reviewed_by: ""
---

## Storia

Menelao di Alessandria dimostrò il suo teorema intorno all'anno $100$, nel suo libro sui triangoli sulla sfera, dove usò il caso piano come lemma [@heath1921]. Giovanni Ceva dimostrò il suo teorema nel 1678 mediante la statica, con pesi nei vertici [@ceva1678]. Il teorema di Pierre Varignon apparve nel 1731 [@varignon1731].

August Ferdinand Möbius trasformò il metodo dei pesi in un calcolo nel 1827 [@mobius1827]. Classificò le applicazioni in base a ciò che conservano, e chiamò affini le applicazioni che conservano le rette e i rapporti tra segmenti paralleli.

Constantin Carathéodory dimostrò il suo teorema nel 1907 [@caratheodory1907]. Eduard Helly trovò il suo teorema nel 1913 e lo pubblicò nel 1923 [@helly1923]. Johann Radon lo dimostrò per primo a stampa, nel 1921 [@radon1921].

## Dove porta questo capitolo

Il Capitolo 6 classifica coniche e quadriche a meno di trasformazioni affini, mediante la segnatura di una forma quadratica. Il Capitolo 8 aggiunge punti all'infinito a uno spazio affine ottenendo così uno spazio proiettivo, in cui due rette di un piano si incontrano sempre. Il volume G26 approfondisce gli insiemi convessi, e N2, *Analisi in più variabili*, studia le funzioni convesse. La grafica al computer distribuisce un valore assegnato ai vertici di un triangolo su tutto il triangolo mediante coordinate baricentriche.

## Altri libri

[@berger1987, Capitoli 2, 3 e 11] tratta spazi affini, coordinate baricentriche e insiemi convessi, e dimostra il teorema fondamentale su ogni campo con almeno tre elementi. [@coxeter1967] dimostra i teoremi di Ceva e di Menelao con gli stessi rapporti orientati. In Mathlib uno spazio affine è un torsore `AddTorsor V P` di un gruppo additivo $V$, e la differenza di due punti è `-ᵥ` [@mathlib2026]. Le trasformazioni affini sono `AffineMap` e `AffineEquiv`, e i sottospazi affini sono `AffineSubspace`. L'indipendenza affine e le basi affini sono `AffineIndependent` e `AffineBasis`. L'inviluppo convesso è `convexHull`, con il teorema di Carathéodory come `convexHull_eq_union`, il teorema di Radon come `radon_partition` e il teorema di Helly come `helly_theorem`. Non abbiamo trovato un enunciato del teorema fondamentale della geometria affine in Mathlib.
