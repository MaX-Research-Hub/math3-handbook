---
title: Note
source: content/G8-riemannian-geometry/01-riemannian-metrics/notes.md
source_hash: "2cdab43e"
translator: agent
reviewed_by: ""
---

## Storia

Riemann tenne la sua lezione sui fondamenti della geometria nel 1854, ed essa fu pubblicata nel 1868 [@riemann1868]. Riemann descrisse uno spazio di $n$ dimensioni con $n$ numeri e un elemento lineare, la radice quadrata di una forma quadratica nei differenziali. Scrisse inoltre la metrica di curvatura costante $\alpha$ come multiplo della metrica piatta. Il modello del disco è il suo caso $\alpha = -1$, a meno di un fattore $2$ nelle coordinate. Gauss aveva già studiato le applicazioni che conservano la forma di piccole figure [@gauss1825].

Nel 1868 Beltrami mostrò che la geometria di Lobachevskij vale su una superficie di curvatura negativa costante [@beltrami1868]. Clifford scoprì negli anni Settanta dell'Ottocento che la sfera $S^3$ contiene un toro piatto, una copia riscalata del toro della @sec:rmet-opening. Fubini nel 1904 e Study nel 1905 trovarono la metrica su $\mathbb{C}P^n$ che porta il loro nome [@study1905]. L'applicazione di Hopf da $S^3$ a $S^2$ è del 1931 [@hopf1931]. O'Neill nel 1966 calcolò le curvature dei due lati di una submersione riemanniana [@oneill1966], e la Sezione 4.8 dimostra la sua formula.

Whitney dimostrò nel 1936 che ogni varietà liscia si immerge in un $\mathbb{R}^N$ [@whitney1936]. Nash dimostrò che ogni metrica riemanniana è indotta da un embedding di questo tipo [@nash1956].

## Dove porta

Il Capitolo 2 costruisce la connessione di Levi-Civita di ogni metrica di questo capitolo, e spiega la rotazione dell'@ex:rmet-hopf-lift. Il Capitolo 4 calcola la curvatura dei prodotti distorti, delle submersioni riemanniane e di $\mathbb{C}P^n$. Il Capitolo 10 classifica le varietà complete di curvatura costante come quozienti di $\mathbb{R}^n$, $S^n$ e $\mathbb{H}^n$. Il Capitolo 11 applica il @thm:rmet-quotient-metric agli spazi simmetrici.

## Altri libri

Lee tratta gli spazi modello, le submersioni e le metriche invarianti in [@lee2018, Capitoli 2 e 3]. Petersen parte da molti esempi, con prodotti distorti e submersioni, in [@petersen2016, Capitolo 1]. Do Carmo ha un trattamento breve con la metrica biinvariante su un gruppo compatto [@docarmo1992, Capitolo 1], e Gallot, Hulin e Lafontaine molti esempi con esercizi risolti [@gallot2004, Capitolo 2].

Mathlib ha metriche lisce sui fibrati vettoriali come `Bundle.ContMDiffRiemannianMetric`, e la distanza come `Manifold.riemannianEDist`, con la classe `IsRiemannianManifold` [@mathlib2026]. Per il semipiano, `UpperHalfPlane.dist_eq` dà la distanza $2\operatorname{arsinh} \frac{|z - w|}{2\sqrt{\operatorname{Im} z \, \operatorname{Im} w}}$, che coincide con l'@eq:rmet-half-space-distance. Non abbiamo trovato submersioni riemanniane in Mathlib.
