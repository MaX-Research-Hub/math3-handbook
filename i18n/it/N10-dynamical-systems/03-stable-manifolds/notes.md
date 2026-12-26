---
title: Note
source: content/N10-dynamical-systems/03-stable-manifolds/notes.md
source_hash: "ca8fbf34"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré incontrò le varietà stabile e instabile nella sua memoria premiata sul problema dei tre corpi [@poincare1890]. Le chiamò superfici asintotiche, dimostrò che esistono per un'orbita periodica iperbolica di un sistema analitico con serie di potenze e chiamò doppiamente asintotiche le soluzioni che stanno su tutte e due. Phragmén trovò un errore nella versione che vinse il premio e Poincaré riscrisse la memoria. La versione stampata mostra che nel problema ristretto dei tre corpi queste superfici si intersecano e che l'intersezione rende la dinamica molto più complicata di quanto qualsiasi serie possa descrivere. È l'intreccio omoclinico della @sec:stm-homoclinic.

Jacques Hadamard diede la dimostrazione geometrica nel 1901 [@hadamard1901]. Fece avanzare una curva con l'applicazione e mostrò che le immagini convergono a una curva invariante, che è la trasformazione del grafico della @sec:stm-graph-transform. Oskar Perron diede la dimostrazione analitica nel 1929 [@perron1929]: le soluzioni che tendono a un equilibrio risolvono un'equazione integrale e le approssimazioni successive la risolvono, come nella @sec:stm-perron. I due metodi divennero le due dimostrazioni usuali. Il trattato di Hirsch, Pugh e Shub [@hirsch1977] sviluppò la trasformazione del grafico in una teoria generale delle varietà invarianti, con i coni e la contrazione delle fibre della @sec:stm-smoothness.

V. K. Melnikov introdusse il suo integrale nel 1963 per misurare la distanza tra le varietà stabile e instabile di una sella perturbata periodicamente [@melnikov1963]. La varietà centrale fu trovata negli anni Sessanta da Pliss e da Kelley [@kelley1967] e il libro di Carr [@carr1981] fece della sua riduzione uno strumento comune della dinamica applicata.

## Dove porta

Il Capitolo 4 usa le varietà stabile e instabile per enunciare la stabilità strutturale: un sistema di Morse-Smale, le cui varietà stabile e instabile si intersecano in modo trasversale, conserva il suo ritratto di fase dopo piccole perturbazioni. Il Capitolo 5 riduce ogni biforcazione locale alla sua varietà centrale. Il punto omoclinico trasversale della @sec:stm-homoclinic è l'inizio del Capitolo 9, dove lì accanto nasce il ferro di cavallo di Smale, e del Capitolo 10, che mostra che la dinamica lì è caotica. La varietà instabile dell'applicazione di Hénon della @fig:stm-opening ritorna nei Capitoli 9 e 10 come struttura dell'attrattore strano.

## Altri libri

[@palis1982, Capitolo 2] dimostra il teorema della varietà stabile per applicazioni e flussi con la trasformazione del grafico e discute le intersezioni trasversali. [@guckenheimer1983, Capitoli 3 e 4] tratta le varietà centrali e il metodo di Melnikov, con molti esempi dalla meccanica. [@carr1981] è il testo breve di riferimento sulle varietà centrali e sul loro uso per la stabilità. [@hirsch1977] dimostra i teoremi generali sulle varietà invarianti e sugli insiemi normalmente iperbolici.

Mathlib non ha il teorema della varietà stabile, nessuna varietà centrale e nessuna funzione di Melnikov [@mathlib2026]. Ha però gli strumenti di questo capitolo: il teorema del punto fisso per contrazioni `ContractingWith.fixedPoint`, lo spazio `BoundedContinuousFunction`, il teorema della funzione inversa `HasStrictFDerivAt.toOpenPartialHomeomorph` e le iterate `Function.iterate` usate nell'@exr:stm-lean.
