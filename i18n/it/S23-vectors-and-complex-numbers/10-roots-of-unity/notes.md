---
title: Note
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/notes.md
source_hash: "aefae405"
translator: agent
reviewed_by: ""
---

## Storia

Euler risolse l'equazione $x^3 = 1$ nei suoi *Elementi di algebra* del 1770 [@euler1984]. Divise $x^3 - 1$ per $x - 1$ e risolse l'equazione di secondo grado $x^2 + x + 1 = 0$. Nella sua notazione le due nuove radici sono $\frac{-1 + \sqrt{-3}}{2}$ e $\frac{-1 - \sqrt{-3}}{2}$. In questo libro le scriviamo come $-\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$, a causa del @pit:uni-root-sign. Euler osservò poi che ogni numero ha tre radici cubiche.

Il legame tra le radici dell'unità e i poligoni regolari portò alla prima costruzione nuova di un poligono regolare dai tempi dei Greci. Gauss scoprì, prima di lasciare Göttingen nel 1798, che il poligono regolare di 17 lati si può costruire con riga e compasso. Espose il metodo nella Sezione VII delle sue *Disquisitiones Arithmeticae* del 1801 [@oconnor1996b]. Gauss stabilì anche per quali numeri di lati la costruzione è possibile, e l'elenco non contiene 7 né 9 [@stillwell2010].

## Dove porta questo capitolo

Il Capitolo 11 parte dai fattori di $z^n - 1$. Ogni polinomio a coefficienti complessi si scompone in fattori della forma $z - c$, e le radici $n$-esime dell'unità sono le radici di uno di questi polinomi. Le somme della @sec:sums-and-products sono un primo caso delle formule di Viète che legano le radici di un polinomio ai suoi coefficienti.

La regola sulle somme, la @prop:uni-power-sums, è alla base della trasformata di Fourier discreta di N8, *Analisi di Fourier*. Quella trasformata scrive una lista di $n$ numeri come combinazione delle liste $1, \omega^k, \omega^{2k}, \dots$, ed è il metodo con cui i computer elaborano suoni e immagini. Il polinomio le cui radici sono le radici $n$-esime primitive dell'unità ha coefficienti interi. I volumi di algebra lo studiano e dimostrano l'enunciato di Gauss sui poligoni regolari.

Nella libreria Lean di questo libro le radici $n$-esime dell'unità formano il gruppo `rootsOfUnity n` delle unità dei numeri complessi, e una primitiva soddisfa `IsPrimitiveRoot`. Il numero $\omega$ dell'@eq:uni-omega è una radice primitiva per `Complex.isPrimitiveRoot_exp`.

## Altri libri

Andreescu e Andrica [@andreescu2005] hanno un capitolo intero sulle radici dell'unità, con molti problemi di gara. Needham [@needham2023] disegna le radici dell'unità e i poligoni come rotazioni del piano. Rusczyk [@rusczyk2009] usa le radici dell'unità per risolvere problemi di geometria e di conteggio. Stillwell [@stillwell2010] racconta la storia delle costruzioni dei poligoni regolari.
