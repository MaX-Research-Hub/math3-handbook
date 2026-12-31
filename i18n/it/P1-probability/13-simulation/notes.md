---
title: Note
source: content/P1-probability/13-simulation/notes.md
source_hash: "f947face"
translator: agent
reviewed_by: ""
---

## Storia

Georges-Louis Leclerc, conte di Buffon, chiese nel 1777 qual è la probabilità che un ago lanciato su un pavimento a listelli paralleli tocchi una linea [@buffon1777]. Il metodo Monte Carlo ebbe il suo nome a Los Alamos dopo la guerra, dove Stanislaw Ulam e John von Neumann usarono giochi casuali sui nuovi computer per la diffusione dei neutroni. Nicholas Metropolis e Ulam pubblicarono il primo articolo sul metodo nel 1949 [@metropolis1949].

I computer avevano bisogno di numeri casuali. Von Neumann propose il metodo del quadrato medio e il metodo del rifiuto [@vonneumann1951], e Derrick Lehmer il generatore congruenziale moltiplicativo nel 1949 [@lehmer1951]. I generatori congruenziali lineari furono lo standard per quarant'anni, finché George Marsaglia non dimostrò nel 1968 che le loro terne stanno su pochi piani [@marsaglia1968]. Makoto Matsumoto e Takuji Nishimura pubblicarono il Mersenne Twister nel 1998 [@matsumoto1998], e Melissa O'Neill la famiglia PCG nel 2014 [@oneill2014].

Alastair Walker trovò il metodo dell'alias nel 1974 e lo pubblicò nel 1977 [@walker1977]. Michael Vose diede la costruzione in tempo lineare nel 1991 [@vose1991]. Marsaglia e Wai Wan Tsang pubblicarono il metodo ziggurat nel 2000 [@marsaglia2000].

## Dove porta

I metodi Monte Carlo sono uno strumento di ogni scienza che calcola. I metodi quasi-Monte Carlo sostituiscono i punti casuali con successioni che riempiono lo spazio in modo più uniforme.

Il metodo Monte Carlo per catene di Markov è il principale strumento di calcolo della statistica bayesiana, e i tempi di mescolamento del Capitolo 12 misurano la rapidità con cui una catena si mescola [@levin2017]. Il campionamento per importanza (@exr:sim-importance) stima le probabilità di eventi rari. La simulazione di processi in tempo continuo, come il moto browniano, arriva in P3.

## Altri libri

Luc Devroye (1986) è il testo di riferimento sul campionamento da una legge assegnata [@devroye1986]. Donald Knuth (1997), Capitolo 3, tratta a fondo i generatori uniformi, il test spettrale e i test statistici [@knuth1997]. Art Owen (2013) è un libro moderno e gratuito sui metodi Monte Carlo, con riduzione della varianza e campionamento per importanza [@owen2013]. Christian Robert e George Casella (2004) trattano i metodi Monte Carlo per la statistica, con le dimostrazioni per le catene di Markov [@robert2004]. Per catene su spazi di stati generali, vedi Sean Meyn e Richard Tweedie (2009) [@meyn2009].

## Lean

Mathlib non modella generatori pseudocasuali, poiché un programma con un seme fisso è una funzione e non una variabile aleatoria. La misura di Lebesgue è `MeasureTheory.volume`, e `Real.volume_Ioc` dà la lunghezza di un intervallo, il fatto su cui si basa il @thm:inverse-transform che l'@exr:sim-lean dimostra. `ProbabilityTheory.cdf` è la funzione di ripartizione di una legge su $\mathbb{R}$, e le leggi discrete sono `PMF`. Mathlib non ha una funzione quantile, né il teorema di Box-Muller, né l'algoritmo di Metropolis.
