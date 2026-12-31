---
title: Note
source: content/G8-riemannian-geometry/05-jacobi-fields/notes.md
source_hash: "f236a431"
translator: agent
reviewed_by: ""
---

## Storia

Le lezioni di Jacobi sulla dinamica descrivono l'inviluppo delle linee più brevi da un punto di una superficie. Su una sfera le linee smettono di essere minime dopo $180^\circ$. Su uno sferoide vicino a una sfera l'inviluppo è una piccola curva vicino al punto antipodale [@jacobi1866, Lezione 6]. Itoh e Kiyohara hanno dimostrato nel 2004 che su un ellissoide con tre semiassi diversi l'inviluppo da un punto che non è ombelicale ha esattamente quattro cuspidi [@itohkiyohara2004]. Lo chiamano «ultimo enunciato geometrico di Jacobi» in [@itohkiyohara2021].

Il @thm:jac-cartan prende il nome da Élie Cartan, il cui libro sugli spazi riemanniani apparve nel 1928 [@cartan1928]. Ambrose lo estese dalle palle alle varietà semplicemente connesse [@ambrose1956]. L'@eq:jac-radial è un'equazione di Riccati per matrici.

## Dove porta

Il Capitolo 6 usa l'applicazione esponenziale su varietà complete. Il Capitolo 7 dimostra con i campi di Jacobi che nessuna geodetica è minima dopo il suo primo punto coniugato. Il Capitolo 8 parte dall'@eq:jac-expanding, e il Capitolo 9 confronta i campi di Jacobi per due limitazioni della curvatura. I Capitoli 10 e 11 estendono le applicazioni del @thm:jac-cartan alle varietà complete. G41 e N21 partono dalla @prop:jac-volume-density.

## Altri libri

[@docarmo1992, Capitoli 5 e 8] e [@lee2018, Capitolo 10] trattano i campi di Jacobi, i punti coniugati e le isometrie locali. [@gallot2004, Capitolo 3] contiene la densità di volume. [@milnor1963, Sezione 14] introduce i punti coniugati per lo studio dei cammini.

Mathlib non contiene ancora campi di Jacobi né punti coniugati [@mathlib2026].
