---
title: Note
source: content/N10-dynamical-systems/05-bifurcations/notes.md
source_hash: "77bcbd61"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1885 Poincaré studiò come cambiano le figure di equilibrio di un fluido rotante al crescere della velocità di rotazione. Introdusse la parola biforcazione per i punti in cui due famiglie di figure si incontrano [@poincare1885a]. Il teorema della forma normale (@thm:bif-normal-form) viene dalla sua tesi e dai suoi lavori successivi sulle equazioni differenziali. Andronov e la sua scuola a Gorky studiarono la nascita di orbite periodiche nel piano negli anni trenta. Il loro libro [@andronov1966] contiene la biforcazione di Hopf per sistemi piani, con il coefficiente di Ljapunov e il caso subcritico.

Hopf dimostrò il teorema per sistemi analitici in qualsiasi dimensione nel 1942 [@hopf1942]. Marsden e McCracken tradussero il suo articolo, ridussero il teorema al piano con la varietà centrale e diedero la formula per il coefficiente che decide la stabilità [@marsden1976]. La biforcazione di una curva chiusa invariante da un punto fisso di un'applicazione fu scoperta da Neimark nel 1959 [@neimark1959] e dimostrata in dettaglio da Sacker nel 1965 [@sacker1965]. Guckenheimer e Holmes [@guckenheimer1983] e Kuznetsov [@kuznetsov2004] hanno trasformato le forme normali e i test di questo capitolo in un insieme di strumenti comuni.

## Dove porta

Il Capitolo 6 studia il moto sulla circonferenza invariante della @sec:bif-neimark-sacker, e le sue lingue sono gli intervalli in cui il numero di rotazione si blocca. Il Capitolo 7 segue i flip dell'applicazione logistica oltre il primo, fino alla cascata di raddoppi di periodo e alle sue costanti di Feigenbaum. Le orbite omocliniche della @sec:bif-global sono, nel piano, l'ombra dei punti omoclinici trasversali del Capitolo 3; in dimensione più alta un'orbita omoclinica di un sella-fuoco produce un ferro di cavallo, che il Capitolo 9 costruisce.

## Altri libri

[@kuznetsov2004, Capitoli 3 e 4] dimostra i teoremi di piega, flip, Hopf e Neimark-Sacker con gli stessi test, e dà le formule per i coefficienti in qualsiasi dimensione. [@guckenheimer1983, Capitolo 3] tratta le forme normali e le biforcazioni di codimensione uno, con il coefficiente di Ljapunov dell'@eq:bif-lyapunov-coefficient. [@strogatz2018, Capitoli 3 e 8] contiene molte applicazioni a un livello più elementare.

Mathlib non ha una teoria delle biforcazioni, nessuna forma normale per campi vettoriali e nessun coefficiente di Ljapunov [@mathlib2026]. Contiene il teorema della funzione implicita, `ImplicitFunctionData` e `HasStrictFDerivAt.implicitFunction`, da cui partire per il teorema sella-nodo, e l'@exr:bif-lean dimostra in Lean la formula per i punti fissi dell'applicazione logistica usata nella @prop:bif-logistic-flip.
