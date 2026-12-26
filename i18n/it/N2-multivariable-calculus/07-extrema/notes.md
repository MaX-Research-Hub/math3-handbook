---
title: Note
source: content/N2-multivariable-calculus/07-extrema/notes.md
source_hash: "dfc04641"
translator: agent
reviewed_by: ""
---

## Storia

I minimi quadrati sono anteriori all'analisi di più variabili nella sua forma moderna. Legendre pubblicò il metodo nel 1805, in un'appendice a una memoria sulle orbite delle comete [@legendre1805]. Scelse le incognite in modo da rendere minima la somma dei quadrati degli errori e pose a zero le derivate rispetto a ciascuna incognita, ottenendo così le equazioni normali della @sec:ext-least-squares. Gauss diede al metodo una fondazione probabilistica nella sua teoria del moto dei pianeti del 1809, e vi scrisse che lo aveva usato a partire dal 1795 [@gauss1809].

I segni di una forma quadratica, che decidono il criterio della derivata seconda, furono chiariti nel XIX secolo. Sylvester dimostrò nel 1852 che il numero di quadrati positivi e quello di quadrati negativi in una forma non dipendono dalla scelta delle variabili [@sylvester1852]. Questa legge d'inerzia rende ben definiti i tipi della @sec:ext-quadratic. Nell'analisi di Genocchi del 1884, Peano aggiunse note con controesempi ai manuali dell'epoca [@genocchi1884]. Tra questi vi è una critica all'affermazione che un minimo lungo ogni retta passante per un punto fornisca un minimo nel punto, affermazione confutata dall'@ex:ext-peano.

Cauchy propose la discesa del gradiente in una nota del 1847, come metodo per risolvere sistemi di equazioni: rendeva via via più piccola la somma dei quadrati delle equazioni [@cauchy1847]. Rosenbrock introdusse la sua valle curva nel 1960 come prova difficile per tali metodi [@rosenbrock1960], e Armijo pubblicò la regola del passo ridotto a ogni tentativo nel 1966 [@armijo1966].

Il ragionamento del valico di montagna dell'@exr:ext-mountain-pass risale a Courant, che usò il minimax sui cammini per superfici minime instabili nel suo libro del 1950 [@courant1950]. Ambrosetti e Rabinowitz dimostrarono la versione in dimensione infinita nel 1973 [@ambrosetti1973].

## Dove porta

Il Capitolo 8 usa di nuovo la matrice hessiana nel metodo di Newton in $\mathbb{R}^n$, che risolve $\nabla f = \mathbf{0}$ in pochi passi dove la discesa del gradiente ne richiede migliaia. Il Capitolo 9 trova gli estremi di una funzione su una curva o una superficie, come la circonferenza al bordo dell'@ex:ext-disc, con moltiplicatori di Lagrange. I volumi sull'ottimizzazione trattano le funzioni convesse e la discesa del gradiente in profondità.

## Altri libri

[@hubbard2015, Capitolo 3] tratta le forme quadratiche, la classificazione dei punti critici e gli estremi vincolati, con molti esempi svolti. [@spivak1965] e [@rudin1976] sono più brevi e lasciano la maggior parte di questo materiale agli esercizi. [@nocedal2006] è il testo standard sull'ottimizzazione numerica: tratta le ricerche su una retta con la condizione di Armijo, la velocità di convergenza della discesa del gradiente e del metodo di Newton. [@boyd2004] tratta le funzioni convesse e i problemi convessi in profondità, ed è disponibile gratuitamente online.
