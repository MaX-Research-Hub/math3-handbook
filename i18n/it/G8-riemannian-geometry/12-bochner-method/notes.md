---
title: Note
source: content/G8-riemannian-geometry/12-bochner-method/notes.md
source_hash: "1a6a3735"
translator: agent
reviewed_by: ""
---

## Storia

Hodge sviluppò la teoria delle forme armoniche nel suo libro [@hodge1941]. La formula della Sezione 12.3 porta il nome di Weitzenböck. Bochner usò la formula per $\frac12\Delta|X|^2$, per i campi armonici e per i campi di Killing, per trarre conseguenze dal segno della curvatura di Ricci [@bochner1946]. Un secondo articolo riguarda la curvatura e i numeri di Betti [@bochner1948]. Il libro [@yanobochner1953] tratta lo stesso argomento. Obata dimostrò il @thm:boch-obata per le varietà complete, e la stima per le varietà di Einstein compatte [@obata1962]. La stima porta il nome di Lichnerowicz, che scrisse il libro [@lichnerowicz1958]. Per un operatore di curvatura positivo, il @thm:boch-meyer è dovuto a D. Meyer [@meyer1971]. Il caso non negativo è dovuto a Gallot e Meyer [@gallotmeyer1975]. Seguiamo la storia in [@petersenwink2021], dove l'ipotesi sull'operatore viene indebolita.

## Dove porta

Questo è l'ultimo capitolo. Ora sai calcolare la curvatura di una metrica e hai tre modi per trarre una conclusione su tutta la varietà: i campi di Jacobi, la variazione seconda e la formula di Bochner. Il capitolo *Dove andare da qui* nelle pagine finali elenca i libri che proseguono da qui.

Il volume pianificato G15 dimostra la parte enunciata del teorema di Hodge, con le stime ellittiche di N11. Poi usa il metodo di Bochner sulle varietà complesse. Il volume pianificato N19 studia l'elenco infinito di autovalori di $\Delta$ e ciò che dice su $M$. Per un operatore di curvatura positivo, il @thm:boch-meyer mostra che $b_k = 0$ per $0 < k < n$, come per una sfera. Il volume pianificato G20 studia il flusso delle metriche per $\operatorname{Ric}$, che dà risultati più forti dalla curvatura positiva.

La topologia delle forme è nel Capitolo 10 di G4. Le superfici dell'@ex:boch-list sono nel Capitolo 5 di G5.

## Altri libri

[@petersen2016] tratta i campi di Killing nel Capitolo 8 e la tecnica di Bochner nel Capitolo 9. Il Capitolo 4 di [@gallot2004] riguarda l'analisi e la curvatura di Ricci. [@demailly2012, Capitolo VI] dimostra il teorema di Hodge.

Mathlib non contiene ancora il laplaciano di Hodge di una varietà riemanniana né i teoremi di questo capitolo [@mathlib2026].
