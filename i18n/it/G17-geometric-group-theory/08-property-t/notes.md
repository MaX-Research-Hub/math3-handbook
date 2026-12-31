---
title: Note
source: content/G17-geometric-group-theory/08-property-t/notes.md
source_hash: "83580c1e"
translator: agent
reviewed_by: ""
---

## Storia

Kazhdan definì la proprietà nel 1967 e la usò per dimostrare che molti reticoli sono finitamente generati e hanno un'abelianizzazione finita [@kazhdan1967]. Il suo articolo contiene anche l'idea della proprietà relativa. Nel 1973 Margulis trovò con essa i primi espansori espliciti [@margulis1973]. Delorme dimostrò che la proprietà (T) dà punti fissi sugli spazi di Hilbert [@delorme1977], e Guichardet aveva già dimostrato il viceversa [@guichardet1972]. Watatani trovò il legame con gli alberi [@watatani1982].

Carter e Keller dimostrarono la generazione limitata per $SL(n, \mathbb{Z})$ con $n \geq 3$ [@carterkeller1983]. Burger trovò costanti esplicite per la coppia $SL(2, \mathbb{Z})$ e $\mathbb{Z}^2$ [@burger1991], e Shalom unì i due risultati in una dimostrazione diretta per $SL(n, \mathbb{Z})$ [@shalom1999]. Il criterio con il grafo link si trova nell'articolo di Żuk [@zuk2003].

L'equazione di Ozawa apparve come preprint nel dicembre 2013 [@ozawa2016], e poco dopo Netzer e Thom la risolsero per $SL(3, \mathbb{Z})$ al calcolatore [@netzerthom2015]. La Sezione 8.8 racconta il resto della storia fino al 2026.

## Dove porta

G30 usa la proprietà (T) per i reticoli nei gruppi di Lie di rango superiore, e N51 tratta i gruppi localmente compatti, per i quali $S$ è un insieme compatto. Per le rappresentazioni unitarie di gruppi compatti vedi A8. D1 tratta gli autovalori dei grafi. Il Capitolo 9 ritrova il grafo $L(X, R)$ come link di un vertice in un complesso di triangoli, con un'altra condizione.

## Altri libri

Il testo standard è quello di Bekka, de la Harpe e Valette [@bekka2008]. Tratta i gruppi localmente compatti e contiene molti più esempi. Druţu e Kapovich hanno un capitolo che vede la proprietà attraverso gli spazi metrici [@drutukapovich2018, Capitolo 19]. La rassegna [@hoory2006] mostra a che cosa servono gli espansori.

Mathlib contiene operatori unitari, operatori positivi e l'anello di gruppo come `MonoidAlgebra` [@mathlib2026]. Lì non abbiamo trovato né la proprietà (T) né le famiglie di espansori.
