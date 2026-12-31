---
title: Note
source: content/G9-differential-topology/06-morse-theory/notes.md
source_hash: "99c176ba"
translator: agent
reviewed_by: ""
---

## Storia

Marston Morse pubblicò le disuguaglianze per funzioni di $n$ variabili nel 1925 [@morse1925]. Il suo libro del 1934 applica la teoria al calcolo delle variazioni, con le geodetiche come punti critici [@morse1934]. In questi lavori l'enunciato riguarda numeri: i punti critici di ogni indice sono confrontati con i numeri di connettività dello spazio.

Reeb trovò il teorema sui due punti critici nel 1946 [@reeb1946], vedi anche il suo libro sulle foliazioni [@reeb1952]. Nel 1949 Thom associò una cella a ogni punto critico: i punti che vi convergono lungo un gradiente [@thom1949]. Questi sono i dischi discendenti aperti del nostro testo. L'attaccamento di celle a meno di omotopia, con una funzione come $F$ nella dimostrazione del @thm:mrse-cell, è la forma in cui le lezioni di Milnor diffusero la teoria [@milnor1963]. Bott la utilizzò su spazi di cammini per trovare la periodicità dei gruppi di omotopia dei gruppi classici [@bott1959]. Nello stesso anno Andreotti e Frankel dimostrarono il teorema di Lefschetz con la distanza al quadrato [@andreottifrankel1959]. Bott riferisce che le lezioni di Thom diedero la spinta per questa dimostrazione [@bott1988].

Smale estese le disuguaglianze a flussi che non devono provenire da una funzione [@smale1960]. Il suo studio dei dischi, e dei modi in cui dischi ascendenti e discendenti si incontrano, porta al teorema del Capitolo 9. Bott racconta questa storia, fino al lavoro di Witten, in una conferenza del 1988 [@bott1988]. Forman trasferì la teoria ai complessi di celle [@forman1998]. Il trattamento di una stella inferiore dopo l'altra nell'@alg:mrse-discrete-gradient è vicino al metodo di Robins, Wood e Sheppard per immagini digitali [@robinswoodsheppard2011].

## Dove porta

Il Capitolo 7 rende le celle spesse. Un punto critico di indice $\lambda$ attacca allora un manico $D^\lambda \times D^{n-\lambda}$, e il risultato è un enunciato a meno di diffeomorfismi. Lì si trova la matrice dell'applicazione di bordo dalle sfere $S_-(p)$ e $S_+(q)$ in un livello. Il Capitolo 9 elimina coppie di punti critici, e il Capitolo 10 usa il @thm:mrse-reeb per varietà non diffeomorfe a $S^7$.

T17 Analisi topologica dei dati parte anch'essa dagli insiemi di sottolivello di una funzione. Segue ogni classe di omologia dal valore in cui essa appare al valore in cui muore, e questo dà più dei numeri di questo capitolo. In dimensione infinita, le funzioni i cui punti critici hanno indice infinito richiedono un'altra teoria. Floer la costruì sul complesso @eq:mrse-flow-complex.

Mathlib [@mathlib2026] contiene il teorema d'inerzia per forme quadratiche, la formula di Taylor e i complessi CW. Non contiene funzioni di Morse, campi di tipo gradiente né disuguaglianze di Morse. La soluzione dell'@exr:mrse-lean dimostra il caso di una variabile.

## Altri libri

La Parte I di Milnor [@milnor1963] è la fonte classica, e le Sezioni 6.4, 6.5 e 6.8 ne seguono le dimostrazioni in molti punti. Matsumoto [@matsumoto2002] procede lentamente, con molte figure, e lavora con manici fin dall'inizio. Nicolaescu [@nicolaescu2011] tratta i flussi, il complesso delle linee di flusso e molte funzioni dalla geometria. Hirsch [@hirsch1976, Capitolo 6] e Kosinski [@kosinski1993] presentano la teoria come parte della topologia differenziale.
