---
title: Note
source: content/G9-differential-topology/11-immersions-h-principle/notes.md
source_hash: "97220d4b"
translator: agent
reviewed_by: ""
---

## Storia

Whitney dimostrò il @thm:hpri-whitney-graustein nel 1937 [@whitney1937]. Lì afferma che il teorema e una dimostrazione diretta gli furono suggeriti da Graustein, e questo spiega il secondo nome. Lo stesso articolo calcola il numero di rotazione di una curva a partire dai suoi incroci.

Smale classificò le immersioni della sfera bidimensionale [@smale1959] e poi le immersioni di tutte le sfere in spazi euclidei di dimensione maggiore [@smale1959b]. Tutti e due gli articoli apparvero nel 1959. Il risultato per $S^2$ in $\mathbb{R}^3$ afferma che la sfera si può girare al rovescio, ma l'articolo non mostra un'eversione. Nello stesso anno Hirsch estese la classificazione a tutte le varietà, per codomini di dimensione maggiore [@hirsch1959].

Dimostrare l'esistenza di un'eversione era un problema distinto. I primi furono progettati a mano. Arnold Shapiro ne trovò una la cui fase centrale è la superficie di Boy, coperta due volte. Francis e Morin la descrissero successivamente [@francismorin1980]. La superficie stessa è un'immersione del piano proiettivo del 1903 [@boy1903]. Phillips pubblicò disegni di un'altra eversione nel 1966 [@phillips1966], e Morin ne trovò una con una fase centrale di simmetria quadrupla. La formula nella @sec:hpri-computing ha una fase centrale con questa simmetria, e segue un articolo di Bednorz e Bednorz [@bednorz2019]. Nel 1994 un film del Geometry Center mostrò un'eversione con corrugazioni, a partire da un'idea di Thurston. La rassegna di Sullivan [@sullivan1999] racconta questa storia con immagini.

Phillips dimostrò il teorema sulle submersioni di varietà aperte nel 1967 [@phillips1967]. L'articolo di Nash del 1954 [@nash1954] e quello di Kuiper del 1955 [@kuiper1955] sono precedenti a tutto questo, e già usano onde piccole e rapide. Gromov colse l'idea comune. Introdusse l'integrazione convessa per relazioni del primo ordine [@gromov1973], e il suo libro del 1986 è la fonte standard [@gromov1986]. La formula della @prop:hpri-corrugation è dovuta a Theillière [@theilliere2022]. Sostituisce l'integrale lungo una linea coordinata nella dimostrazione di Gromov.

## Dove porta

Il numero di rotazione delle curve piane appartiene anche a G3, dove viene studiato insieme alla curvatura. G10 ritorna agli embedding isometrici. Lì il caso liscio è rigido in molte situazioni in cui il caso $C^1$ del @thm:hpri-nash-kuiper è flessibile. G36 tratta il confine tra problemi flessibili e rigidi, con le varietà simplettiche e di contatto come campo principale.

In questo libro il capitolo è un punto d'arrivo: i Capitoli 9 e 10 non lo usano. L'approssimazione olonoma nel libro di Eliashberg e Mishachev è un secondo percorso verso i teoremi della @sec:hpri-flexible.

Van Doorn, Massot e Nash dimostrarono in Lean una forma locale del @thm:hpri-ample, per applicazioni tra spazi vettoriali e con parametri, e ne dedussero l'eversione della sfera [@massotnashvandoorn2023]. La loro dimostrazione usa la corrugazione di Theillière, come la nostra. Nel 2026 il progetto contiene anche il teorema globale. Non fa parte di Mathlib [@mathlib2026]. Mathlib ha gli inviluppi convessi, le partizioni dell'unità e gli integrali di cui una dimostrazione così ha bisogno, e ha le immersioni di varietà. Non ha getti, non ha relazioni e non ha omotopie regolari.

## Altri libri

Eliashberg e Mishachev [@eliashberg2002] è il miglior libro successivo: breve, con molte immagini e applicazioni. Gromov [@gromov1986] è una monografia di ricerca e si legge con fatica. Hirsch [@hirsch1976] dimostra l'approssimazione per immersioni nel suo Capitolo 2, senza l'h-principio.
