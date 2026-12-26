---
title: Note
source: content/A3-groups/04-group-actions/notes.md
source_hash: "0a32e1af"
translator: agent
reviewed_by: ""
---

## Storia

Nel suo articolo del 1854 che definì per la prima volta un gruppo astratto [@cayley1854], Cayley osservò che le righe della tabella di un gruppo sono permutazioni dei suoi elementi, e che elementi diversi danno permutazioni diverse. Non affermò esplicitamente che questa corrispondenza conserva i prodotti, e il libro di Burnside attribuisce il teorema a Jordan [@burnside1897]. Il nome teorema di Cayley è ormai standard.

Cauchy dimostrò nel 1845 che un gruppo di permutazioni il cui ordine è divisibile per un primo $p$ contiene un elemento di ordine $p$. La breve dimostrazione della @sec:act-cauchy, con le $p$-tuple da ruotare, apparve in una nota di una pagina di McKay nel 1959 [@mckay1959].

Il conteggio delle orbite come numero medio di punti fissi era noto a Cauchy nel 1845. Frobenius lo usò nel 1887 [@frobenius1887], e Burnside lo dimostrò nel suo libro del 1897 [@burnside1897], con un riferimento a Frobenius. Quindi il nome lemma di Burnside è improprio, e alcuni autori lo chiamano lemma di Cauchy-Frobenius o il lemma che non è di Burnside. Pólya trasformò il conteggio in un metodo generale per contare colorazioni e composti chimici nel 1937 [@polya1937]; l'@exr:act-polya segue l'inizio del suo articolo. La nota di Gustafson del 1973 [@gustafson1973] dimostrò il limite $5/8$ dell'@exr:act-commuting-probability.

## Dove porta questo capitolo

Il Capitolo 5 è l'applicazione di questo capitolo. I teoremi di Sylow derivano dai gruppi che agiscono sui loro sottoinsiemi e sui loro sottogruppi per coniugio. Ogni conteggio nelle loro dimostrazioni è un conteggio di punti fissi modulo $p$, come nella @prop:act-fixed-points-mod-p. Il Capitolo 6 determina le classi di coniugio di $S_n$ e $A_n$, dimostra che $A_n$ è semplice per $n \geq 5$, e usa l'algoritmo delle orbite con il suo vettore di Schreier come primo passo dell'algoritmo di Schreier-Sims. Il Capitolo 7 usa le azioni per automorfismi per costruire prodotti semidiretti. Il Capitolo 12 usa l'equazione delle classi e l'azione su classi laterali per elencare i gruppi di ordine piccolo. G2 studia le azioni dei gruppi di simmetria del piano e dello spazio, e D2 approfondisce il metodo di Pólya.

## Altri libri

[@dummitfoote2004, Capitolo 4] tratta le azioni, il teorema di Cayley, l'equazione delle classi e i teoremi di Sylow in un unico capitolo. [@rotman1995, Capitolo 3] tratta le azioni come $G$-insiemi e conta le orbite con il lemma di Burnside.
