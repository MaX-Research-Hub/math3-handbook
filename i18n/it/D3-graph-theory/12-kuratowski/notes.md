---
title: Note
source: content/D3-graph-theory/12-kuratowski/notes.md
source_hash: "f3f6b144"
translator: agent
reviewed_by: ""
---

## Storia

K. Kuratowski pubblicò il suo teorema nel 1930 [@kuratowski1930], con una dimostrazione nel linguaggio della topologia del piano. K. Wagner diede la forma con i minori nel 1937 [@wagner1937]. C. Thomassen dimostrò nel 1980 che un grafo 3-connesso diverso da $K_4$ ha un arco la cui contrazione lo mantiene 3-connesso, e lo usò per una breve dimostrazione [@thomassen1980]. Nel 1981 diede tre brevi dimostrazioni del teorema [@thomassen1981], e la Sezione 3 segue quella con le contrazioni.

I. Fáry dimostrò nel 1948 che bastano archi rettilinei [@fary1948]. W. T. Tutte trovò il disegno baricentrico nel 1963 [@tutte1963], in un articolo intitolato «How to draw a graph». G. Demoucron, Y. Malgrange e R. Pertuiset pubblicarono il loro test nel 1964 [@demoucron1964], e J. Hopcroft e R. Tarjan diedero il primo test lineare nel 1974 [@hopcroft1974]. La dimostrazione del @thm:kur-dmp si trova in [@bondymurty1976, Sezione 9.8].

Il problema dei quattro colori risale al 1852. A. B. Kempe pubblicò una dimostrazione nel 1879 [@kempe1879], e P. J. Heawood mostrò nel 1890 che contiene una lacuna [@heawood1890]. Nello stesso articolo Heawood dimostrò la stima $H(g)$ per le superfici. P. Wernicke trovò il suo insieme inevitabile nel 1904 [@wernicke1904], e G. D. Birkhoff iniziò lo studio delle configurazioni riducibili nel 1913 [@birkhoff1913]. K. Appel e W. Haken completarono la dimostrazione nel 1976 [@appel1977], e N. Robertson, D. Sanders, P. Seymour e R. Thomas diedero la seconda dimostrazione nel 1997 [@robertson1997]. G. Ringel e J. W. T. Youngs calcolarono il genere di $K_n$ nel 1968 [@ringel1968], il che risolse il problema di Heawood per tutte le superfici di genere $g \ge 1$. G. Gonthier e B. Werner completarono la dimostrazione formale in Coq nel 2005 [@gonthier2008].

## Dove porta

I grafi planari formano una famiglia chiusa per minori con due minori esclusi. N. Robertson e P. Seymour dimostrarono che ogni famiglia chiusa per minori ha una lista finita di minori esclusi [@robertson2004]. Per esempio, i grafi che si trovano su una data superficie hanno una lista di questo tipo, anche se per il toro la lista è lunga e non è nota per intero. D10 Teoria strutturale dei grafi tratta i minori e questo teorema.

Nella Sezione 7 abbiamo usato i sistemi di rotazione, senza dimostrare i fatti di topologia sulle superfici. Lo scaffale G definisce le superfici, e G5 Topologia algebrica dimostra la loro classificazione: ogni superficie chiusa orientabile è una sfera con $g$ manici. F1, Capitolo 12, e F4 mostrano come le dimostrazioni vengono verificate in Lean, come nella Sezione 8.

## Altri libri

[@diestel2017, Capitolo 4] dimostra il teorema di Kuratowski con il metodo di Thomassen, e dimostra i fatti sui disegni che questo capitolo enuncia. [@bondymurty1976, Capitolo 9] dà il test di planarità della Sezione 5 con la sua dimostrazione completa, e il problema dei quattro colori.
