---
title: Note
source: content/G6-riemann-surfaces/09-uniformization/notes.md
source_hash: "70a4e07a"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1882 Klein e Poincaré si convinsero che ogni superficie di Riemann compatta è un quoziente della sfera, del piano o del disco. Klein enunciò una forma di questo risultato in una breve nota [@klein1882]. Tutti e due ragionarono con un metodo di continuità nei parametri della superficie e del gruppo, e nessuno dei due aveva una dimostrazione completa. Nel 1883 Poincaré [@poincare1883] andò oltre, arrivando a qualsiasi funzione analitica a più valori $y$ di $x$. Scrisse $x$ e $y$ come funzioni a un solo valore di una terza variabile, ammettendo punti di diramazione. Per questo usò una superficie di rivestimento semplicemente connessa, una sua esaustione e le funzioni di Green. Hilbert chiese una soluzione completa come ventiduesimo dei suoi problemi del 1900.

Koebe e Poincaré diedero le prime dimostrazioni complete nel 1907. La nota di Koebe [@koebe1907] fu presentata a Göttingen in maggio. Prende un limite di applicazioni da parti semplicemente connesse della superficie, come nell'@exr:unfm-exhaustion. L'articolo di Poincaré [@poincare1907] apparve in novembre. Trova il potenziale con il metodo di «balayage», cioè spazzando: una funzione viene resa armonica in un disco dopo l'altro. Questo è vicino alle nostre modifiche di Poisson e all'@alg:unfm-discrete-perron. Il libro del gruppo Henri Paul de Saint-Gervais [@saintgervais2016] illustra queste dimostrazioni e i tentativi precedenti.

Perron [@perron1923] pubblicò il suo metodo per il problema di Dirichlet nel 1923. Il teorema di Picard [@picard1879] è del 1879, ed è quindi più antico del teorema di uniformizzazione.

## Dove porta

Il Capitolo 10 studia i gruppi $\Gamma$ delle superfici iperboliche. Costruisce questi gruppi mediante poligoni nel disco, calcola l'area $2 \pi (2g - 2)$ e trova il gruppo della quartica di Klein. G3 dimostra il teorema di Gauss-Bonnet, che la Sezione 9.8 usa.

Due scelte nella nostra dimostrazione meritano un commento. L'esistenza della funzione di Green si decide con funzioni a supporto compatto e di energia piccola, quindi i due casi della dimostrazione sono legati a un'unica condizione. Nel secondo caso non serve un'esaustione per regioni semplicemente connesse, poiché il dipolo della Sezione 4.6 esiste su tutta la superficie.

In Mathlib [@mathlib2026] abbiamo trovato le applicazioni di rivestimento `IsCoveringMap`, l'esempio `Complex.isCoveringMap_exp`, la distanza iperbolica `UpperHalfPlane.cosh_dist`, il lemma di Schwarz `Complex.dist_le_dist_of_mapsTo_ball`, e i primi lemmi di una dimostrazione del teorema di rappresentazione conforme di Riemann. Non abbiamo trovato funzioni subarmoniche, funzioni di Green di una superficie, il teorema di Picard o il teorema di uniformizzazione.

## Altri libri

Donaldson [@donaldson2011] deduce il teorema da un teorema di esistenza per l'equazione $\Delta \varphi = \rho$, dove $\rho$ è una $2$-forma con integrale $0$. Dimostra l'esistenza con metodi degli spazi di Hilbert. Il libro [@saintgervais2016] dà diverse dimostrazioni in linguaggio moderno, tra cui quelle di Koebe e Poincaré, con la loro storia.
