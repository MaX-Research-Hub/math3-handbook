---
title: Note
source: content/N9-partial-differential-equations/05-heat-equation/notes.md
source_hash: "f3cc9d6c"
translator: agent
reviewed_by: ""
---

## Storia

Il libro di Joseph Fourier del 1822 diede l'equazione del calore e la risolse con serie per corpi finiti e con integrali per una retta infinita [@fourier1822]. Jean-Marie Duhamel studiò un corpo in un ambiente la cui temperatura varia nel tempo, e costruì la soluzione a partire dalle soluzioni per ambiente costante [@duhamel1833]. Il principio che oggi porta il suo nome è più generale.

Thomson presentò il suo articolo sul raffreddamento della Terra a Edimburgo nel 1862 [@thomson1862]. La sua stima era di circa $100$ milioni di anni, con ampi margini di errore, perché il punto di fusione e la diffusività della roccia non erano ben noti. Geologi e biologi avevano bisogno di più tempo per gli strati rocciosi e per l'evoluzione, e la disputa continuò per decenni. La radioattività fu scoperta nel 1896.

L'articolo di Tychonoff del 1935 contiene l'esempio della @sec:pht-tychonoff e un teorema di unicità per soluzioni che crescono al più come $e^{a|x|^2}$ [@tychonoff1935b]. È scritto in francese, e in prima pagina il suo nome ha la forma francese che usiamo noi. La condizione dell'@eq:pht-parabolic-condition si trova nell'articolo di Courant, Friedrichs e Lewy [@courant1928].

## Dove porta

Il Capitolo 7 risolve l'equazione del calore su un segmento, e poi su ogni aperto limitato, con serie di autofunzioni. Il Capitolo 8 studia l'equazione del calore con un'energia, e mostra che il passato è unico su un insieme limitato. Il Capitolo 10 usa il nucleo per le leggi di conservazione con una piccola viscosità. Il Capitolo 11 torna al nucleo con la trasformata di Fourier. Il lato probabilistico del nucleo appartiene a P4 e P6.

## Altri libri

[@evans2010, Sezione 2.3] contiene il nucleo, il principio di Duhamel, la proprietà del valor medio e il principio del massimo forte, e una dimostrazione energetica dell'unicità del passato. [@john1982, Capitolo 7] contiene l'esempio di Tychonoff con la stessa stima su una circonferenza del piano complesso, e il teorema di Widder. [@strauss2008, Capitoli 2 e 3] tratta la retta e la semiretta con molti esempi.

Mathlib contiene l'integrale gaussiano come `integral_gaussian` e la derivazione sotto il segno di integrale come `hasDerivAt_integral_of_dominated_loc_of_deriv_le` [@mathlib2026]. Il problema di Cauchy per l'equazione del calore, il suo principio del massimo e l'esempio di Tychonoff non sono in Mathlib.
