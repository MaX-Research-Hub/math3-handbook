---
title: Note
source: content/S23-vectors-and-complex-numbers/09-de-moivre/notes.md
source_hash: "5b9a4f53"
translator: agent
reviewed_by: ""
---

## Storia

Le formule per $\cos n\theta$ e $\sin n\theta$ sono anteriori ai numeri complessi nel piano. Nel 1593 il matematico olandese Adriaan van Roomen propose una sfida: un'equazione di grado 45. François Viète capì che l'equazione nasceva dallo scrivere $\sin 45\theta$ in termini di $\sin\theta$, e la risolse con questa relazione. Pubblicò la soluzione nel 1595 [@oconnor2000a]. L'@exr:moivre-viete mostra l'idea per $\sin 5\theta$.

Abraham de Moivre era un matematico francese che visse a Londra. Diede una formula correlata in un articolo del 1707, e la formula del @thm:moivre-formula appare in un articolo del 1722 [@oconnor2004m]. Non aveva la figura del Capitolo 8: l'immagine geometrica dei numeri complessi arrivò solo nel 1797.

Leonhard Euler scrisse $e^{ix} = \cos x + i\sin x$ nel suo libro *Introductio in analysin infinitorum* del 1748 [@nahin2010].

## Dove porta questo capitolo

Il Capitolo 10 risolve $z^n = w$. La formula di De Moivre mostra che le soluzioni sono $n$ punti su una circonferenza, ai vertici di un poligono regolare. Il Capitolo 11 usa le potenze $z^n$ su una circonferenza grande per dimostrare che ogni polinomio ha una radice.

Le somme del @thm:moivre-cos-sum sono i primi esempi di somme di Fourier, che scrivono un segnale periodico come somma di coseni e seni. Con $e^{i\theta}$ queste somme diventano serie geometriche. In analisi, le formule dell'@ex:moivre-cos-cubed aiutano a integrare potenze di $\cos\theta$, e la funzione $e^{(a + bi)t}$ con $a < 0$ descrive una vibrazione che si attenua lentamente.

In Mathlib, la formula di De Moivre è `Complex.cos_add_sin_mul_I_pow`. La definizione dell'esponenziale complesso usa una serie di potenze, e `Complex.exp_mul_I` è l'@eq:moivre-euler.

## Altri libri

Needham [@needham2023, Capitolo 1] usa $e^{i\theta}$ fin dall'inizio e lo spiega con la velocità dell'@rem:moivre-derivative. Andreescu e Andrica [@andreescu2005] hanno molti problemi su potenze, angoli multipli e somme di coseni. Nahin [@nahin2010] racconta la storia della formula di De Moivre e di quella di Eulero, e dà molte applicazioni. Stillwell [@stillwell2010] colloca queste formule nella storia dell'algebra e della trigonometria.
