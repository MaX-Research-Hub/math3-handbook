---
title: Note
source: content/G9-differential-topology/03-intersection-mod-2/notes.md
source_hash: "664e604c"
translator: agent
reviewed_by: ""
---

## Storia

Brouwer definì il grado di un'applicazione continua tra varietà [@brouwer1911] e lo usò per il suo teorema del punto fisso. Lo usò anche per la separazione di $\mathbb{R}^n$ con una sfera [@brouwer1911c] e per l'invarianza degli insiemi aperti [@brouwer1912]. Lefschetz definì l'intersezione di cicli su una varietà nel 1926 [@lefschetz1926]. Borsuk dimostrò il @cor:mint-common-zero nel 1933 [@borsuk1933] e scrisse che Ulam lo aveva congetturato. Lo stesso articolo contiene il teorema sugli insiemi chiusi dell'@exr:mint-lusternik, che porta spesso i nomi di Lusternik e Schnirelmann. La nota di Samelson [@samelson1969] mostra in due pagine che un'ipersuperficie di $\mathbb{R}^n$ che è un sottoinsieme chiuso è orientabile, un caso del @thm:mint-separation.

## Dove porta

Il Capitolo 4 assegna un segno a ogni intersezione se le varietà sono orientate. Allora il numero è un intero e per la diagonale è la caratteristica di Eulero, non solo la sua parità. Il Capitolo 9 chiede quando due intersezioni di segno opposto possono essere rimosse deformando la sottovarietà stessa.

G5 dimostra il teorema di Borsuk e Ulam dal prodotto cup nella @sec:cup-borsuk-ulam. Il prodotto cup è anche la forma algebrica della @def:mint-intersection-number: per sottovarietà chiuse il numero è un prodotto delle classi duale di Poincaré modulo $2$. Su $\mathbb{C}$ il teorema di Bézout dà il numero esatto di punti, con le molteplicità. G7 lo dimostra per le curve piane (@thm:bzt-bezout).

Mathlib [@mathlib2026] contiene il lemma sui gradi dispari in un grafo dell'@exr:mint-lean-parity, ma non la trasversalità, non il grado di un'applicazione liscia e non il teorema di Borsuk e Ulam.

## Altri libri

Guillemin e Pollack [@guillemin1974, Capitolo 2] trattano lo stesso ragionamento per sottovarietà di $\mathbb{R}^K$, con molti esercizi. Milnor [@milnor1965, Sezione 4] tratta il grado modulo $2$ in poche pagine. Bredon [@bredon1993, Capitolo II] tratta le varietà lisce prima dell'omologia e le unisce successivamente. Matoušek [@matousek2003] mostra che cosa dà il teorema di Borsuk e Ulam in combinatoria e geometria.
