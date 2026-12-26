---
title: Note
source: content/N7-functional-analysis/09-compact-fredholm/notes.md
source_hash: "4b4dd8d7"
translator: agent
reviewed_by: ""
---

## Storia

Fredholm risolse nel 1903 le equazioni integrali del secondo tipo con nucleo continuo, con determinanti, come limiti di sistemi lineari finiti [@fredholm1903]. L'@exr:fred-fredholm1903 segue il suo determinante. Hilbert trattò i nuclei simmetrici nel 1904, sviluppando le funzioni nelle loro autofunzioni [@hilbert1904]. Riesz studiò l'equazione $x - T x = y$ per un $T$ compatto sulle funzioni continue con la norma del sup, senza prodotto scalare [@riesz1918]. Il suo lemma sugli elementi quasi ortogonali dà la teoria della Sezione 9.4.

Schauder dimostrò nel 1930 che l'aggiunto di un operatore compatto è compatto [@schauder1930b], e nello stesso volume dimostrò il suo teorema del punto fisso [@schauder1930]. Nyström sostituì l'integrale con una formula di quadratura nello stesso anno [@nystrom1930]. Aronszajn e Smith trovarono i sottospazi invarianti degli operatori compatti nel 1954 [@aronszajnsmith1954], e Lomonosov estese il loro risultato nel 1973 [@lomonosov1973]. Nello stesso anno Enflo costruì uno spazio di Banach separabile senza la proprietà di approssimazione [@enflo1973]. [@pietsch2007] racconta la storia degli operatori compatti e di Fredholm.

## Dove porta

Il Capitolo 10 dimostra il teorema spettrale per gli operatori compatti autoaggiunti. Diagonalizza $K$ con le autofunzioni $\sin(n \pi x)$ della Sezione 9.6, e ricava l'alternativa di Fredholm dagli autovalori. La sua ultima sezione collega l'alternativa della Sezione 9.5 ai problemi al contorno di N4. N1 ha dimostrato che un'applicazione continua di un intervallo chiuso in se stesso ha un punto fisso (@prop:fixed-point-interval). Questo è il teorema di Brouwer per $n = 1$, e la Sezione 9.8 lo porta in dimensione infinita.

## Altri libri

[@brezis2011, Capitolo 6] tratta gli operatori compatti, la teoria di Riesz-Fredholm e lo spettro degli operatori compatti, con il teorema di Schauder sull'aggiunto.

Mathlib ha gli operatori compatti come `IsCompactOperator`, e il sottospazio di questi come `compactOperator` [@mathlib2026]. La proprietà di ideale è `IsCompactOperator.comp_clm`, e `isClosed_setOfPred_isCompactOperator` e `isCompactOperator_of_tendsto` danno i limiti. Per un operatore compatto su uno spazio di Banach, `IsCompactOperator.hasEigenvalue_or_mem_resolventSet` è la parte 1 del @thm:fred-spectrum, con `IsCompactOperator.hasEigenvalue_iff_mem_spectrum` e `IsCompactOperator.antilipschitz_of_not_hasEigenvalue`. Gli operatori di Fredholm sono `ContinuousLinearMap.IsFredholm`, con un nucleo complementato nella definizione. L'indice di un prodotto è `ContinuousLinearMap.IsFredholm.index_comp`, e `ContinuousLinearMap.isOpen_setOfPred_isFredholm` e `ContinuousLinearMap.IsFredholm.eventually_nhds_index_eq` danno la @prop:fred-open.
