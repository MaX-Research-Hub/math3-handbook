---
title: Note
source: content/G9-differential-topology/02-transversality/notes.md
source_hash: "ed42a8de"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Whitney del 1936 [@whitney1936] ha trasformato gli embedding e l'approssimazione con applicazioni lisce in strumenti per tutte le varietà. L'articolo di Thom del 1954 [@thom1954] usa applicazioni trasversali a una sottovarietà per studiare quali classi di omologia sono rappresentate da sottovarietà e per calcolare i gruppi di cobordismo. Per questo il teorema della @sec:trnv-theorem porta spesso il suo nome. Pontryagin aveva già usato le controimmagini di valori regolari in teoria dell'omotopia, e il suo libro [@pontryagin1959] è un'esposizione di questo metodo. Il Capitolo 8 torna su tutti e due.

L'articolo di Whitney del 1955 [@whitney1955] tratta le applicazioni del piano nel piano e individua le pieghe e le cuspidi. L'articolo di Thom del 1956 [@thom1956] esamina le singolarità delle applicazioni in tutte le dimensioni con i getti.

## Dove porta

Il Capitolo 3 conta i punti di intersezione trasversale modulo 2, e il Capitolo 4 li conta con i segni. Il Capitolo 5 dimostra l'unicità dei tubi del @lem:trnv-compact-tube. Il Capitolo 6 parte dalle funzioni del @cor:trnv-generic. Il Capitolo 9 ha bisogno della @prop:trnv-discs nella sua forma relativa. I Capitoli 8 e 9 usano la @prop:trnv-complement per i gruppi fondamentali. Questo capitolo dimostra anche ciò che G4 enuncia senza dimostrazione nella @prop:pou-approximation.

In N10 la parola «generico» avrà lo stesso significato per i sistemi dinamici: una proprietà che vale su un insieme residuale di sistemi.

Mathlib [@mathlib2026] contiene il caso di dimensioni uguali del teorema di Sard, le partizioni dell'unità, le submersioni in un punto come `Manifold.IsSubmersionAt`, e l'approssimazione del @lem:trnv-euclidean come `Continuous.exists_contMDiff_approx_and_eqOn`. Non contiene la trasversalità delle applicazioni a una sottovarietà né la varietà dei getti.

## Altri libri

Guillemin e Pollack [@guillemin1974, Capitoli 1 e 2] lavorano con sottovarietà di $\mathbb{R}^K$ e molte figure. Hirsch [@hirsch1976, Capitoli 2 e 3] dimostra i teoremi di densità per le varietà non compatte. Lee [@lee2013, Capitolo 6] contiene i teoremi di approssimazione e di omotopia con dimostrazioni complete. Kosinski [@kosinski1993, Capitolo IV] prepara i manici e chirurgia. Golubitsky e Guillemin [@golubitsky1973] passano dai getti alle applicazioni stabili e al teorema di preparazione.
