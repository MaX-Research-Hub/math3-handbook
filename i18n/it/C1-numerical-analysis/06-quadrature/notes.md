---
title: Note
source: content/C1-numerical-analysis/06-quadrature/notes.md
source_hash: "0bacebce"
translator: agent
reviewed_by: ""
---

## Cenni storici

I. Newton e R. Cotes trovarono all'inizio del XVIII secolo le regole che portano il loro nome, integrando il polinomio interpolatore in punti equispaziati. C. F. Gauss osservò nel 1814 che i nodi liberi raddoppiano il grado e calcolò a mano i nodi e i pesi fino a 7 punti; C. G. J. Jacobi spiegò successivamente le regole con i polinomi ortogonali. L. Euler e C. Maclaurin trovarono indipendentemente la formula di somma della @sec:qdr-euler-maclaurin negli anni Trenta e Quaranta del Settecento, come strumento per sommare serie a convergenza lenta, non per integrare. G. Peano diede nel 1913 la forma dell'errore con il nucleo di una regola.

C. W. Clenshaw e A. R. Curtis proposero la regola della @sec:qdr-clenshaw-curtis nel 1960 [@clenshaw1960], e Trefethen [@trefethen2008] spiegò nel 2008 perché sia quasi accurata quanto le regole di Gauss. G. H. Golub e J. H. Welsch calcolarono le regole di Gauss dagli autovalori della matrice di Jacobi nel 1969 [@golub1969]. J. N. Lyness e C. B. Moler usarono valori complessi della variabile per derivare nel 1967 [@lynessmoler1967], e W. Squire e G. Trapp ne ricavarono la derivata a passo complesso della @sec:qdr-differences nel 1998 [@squire1998]. La libreria QUADPACK [@piessens1983] del 1983, costruita sulle coppie di Gauss-Kronrod, è tuttora presente in molti sistemi, e Gander e Gautschi [@gander2000] mostrarono nel 2000 in che modo i semplici programmi adattivi falliscano e come correggerli.

## Dove porta

Il Capitolo 9 calcola gli autovalori di matrici simmetriche tridiagonali, e questo rende veloce l'algoritmo di Golub-Welsch della @sec:qdr-gauss. I Capitoli 10 e 11 costruiscono metodi per equazioni differenziali ordinarie a partire dalle regole di questo capitolo. Un metodo di Runge-Kutta è una regola di quadratura per $\int y'$ su un passo, con valori calcolati lungo il cammino. Un metodo di Adams integra l'interpolante dei valori passati di $y'$, come una regola di Newton-Cotes. Le differenze finite della @sec:qdr-differences riappaiono nel volume C10, *Metodi numerici per le equazioni alle derivate parziali*. Per gli integrali in molte dimensioni, dove le regole prodotto non bastano più, c'è il volume C13, *Metodi Monte Carlo*.

## Altri libri

Davis e Rabinowitz [@davis1984] è il riferimento standard sulla quadratura, con teoria dell'errore, molte regole e tabelle. Süli e Mayers [@suli2003] trattano le regole di Newton-Cotes, di Gauss e composte e la formula di Eulero-Maclaurin al livello di questo capitolo, con dimostrazioni complete. Trefethen [@trefethen2019] confronta Gauss e Clenshaw-Curtis in un breve capitolo con programmi. Higham [@higham2002] discute gli errori di arrotondamento delle differenze finite e delle somme nelle regole di quadratura.
