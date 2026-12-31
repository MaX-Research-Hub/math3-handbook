---
title: Note
source: content/G6-riemann-surfaces/03-forms-on-surfaces/notes.md
source_hash: "4413ae37"
translator: agent
reviewed_by: ""
---

## Storia

Gli integrali delle funzioni algebriche sono venuti prima delle superfici. In una memoria presentata all'Accademia di Parigi nel 1826 e pubblicata nel 1841 [@abel1841], Abel studiò somme di integrali $\int f(x, y) \, dx$, dove $x$ e $y$ soddisfano un'equazione polinomiale. Dimostrò che una somma di un numero qualsiasi di questi integrali con la stessa $f$ si riduce a una somma di un numero fisso di integrali, più termini algebrici e logaritmici. Jacobi diede a questi integrali il nome di Abel [@jacobi1832] e chiese le funzioni inverse delle loro somme.

Riemann collocò gli integrali su una superficie nel 1857 [@riemann1857]. I tre tipi dell'@exr:sdf-three-kinds sono i tipi di integrali di questa teoria. Gauss aveva trovato la relazione @eq:sdf-agm-period tra la media aritmetico-geometrica e un integrale ellittico nel 1799. Cox racconta questa storia [@cox1984].

L'operatore $\bar{\partial}$ porta il nome di Dolbeault, che nel 1953 ne ricavò una coomologia su varietà complesse di qualsiasi dimensione [@dolbeault1953]. I periodi delle curve di Fermat nell'@exr:sdf-fermat-periods si trovano in un'appendice di Rohrlich a un articolo di Gross [@rohrlich1978].

## Dove porta

Il Capitolo 4 completa il prodotto scalare della Sezione 3.7 in uno spazio di Hilbert e trova una forma armonica in ogni classe di coomologia. Questo dà funzioni e differenziali con poli assegnati su ogni superficie compatta, così l'ipotesi del @thm:sdf-degree cade. Il Capitolo 4 dimostra $\dim \Omega(X) = g$. Il Capitolo 7 raccoglie i periodi di una base di $\Omega(X)$ in un reticolo in $\mathbb{C}^g$, come $\Lambda$ nacque da $dz$ su un toro.

In Mathlib [@mathlib2026], l'integrale di una funzione lungo una circonferenza è `circleIntegral`, con la notazione `∮ z in C(c, R), f z`. Il periodo di $dz/z$ nell'@exr:sdf-lean è `circleIntegral.integral_sub_inv_of_mem_ball`. Le forme differenziali su uno spazio normato hanno la derivata esterna `extDeriv`. In Mathlib non abbiamo trovato forme differenziali su varietà.

## Altri libri

Springer [@springer1957] tratta i differenziali, i loro periodi e i teoremi di esistenza in dettaglio. Forster [@forster1981] sviluppa il calcolo con $\partial$ e $\bar{\partial}$ e il teorema dei residui nelle sue Sezioni 9 e 10.
