---
title: Note
source: content/A3-groups/01-symmetries/notes.md
source_hash: "000ff32f"
translator: agent
reviewed_by: ""
---

## Storia

I gruppi furono usati molto prima di essere definiti. La rassegna di Kleiner [@kleiner1986] fa risalire l'idea a quattro fonti: la teoria delle equazioni, con le permutazioni delle radici; la teoria dei numeri, con i resti modulo $n$; la geometria, con moti e simmetrie; e l'analisi. In ciascuna di queste aree i gruppi erano insiemi di oggetti concreti: permutazioni, resti o trasformazioni. Gli assiomi di questo capitolo arrivarono dopo, quando i matematici si resero conto che le stesse regole valgono in tutti e quattro i casi.

Arthur Cayley diede la prima definizione astratta di gruppo nel 1854 [@cayley1854]. Il suo gruppo è un insieme di simboli con un prodotto, in cui il prodotto di due simboli qualsiasi è di nuovo un simbolo dell'insieme. Egli scrisse i prodotti in una tabella quadrata, le prime tabelle di Cayley. Scoprì che esistono due gruppi di ordine 4 e dimostrò che ce ne sono esattamente due di ordine 6, i risultati dell'@exr:grp-cayley-1854.

L'aggettivo abeliano onora il matematico norvegese Niels Henrik Abel. Felix Klein chiamò il gruppo di ordine 4 con tre elementi di ordine 2 la Vierergruppe, il gruppo di quattro, nelle sue lezioni sull'icosaedro del 1884 [@klein1884]. La lettera $V$ in $V_4$ deriva da quel nome.

## Dove porta questo capitolo

Il Capitolo 2 studia i sottogruppi di un gruppo e dimostra il teorema di Lagrange: l'ordine di un elemento divide l'ordine del gruppo. Il Capitolo 3 estende gli isomorfismi agli omomorfismi, applicazioni che seguono l'@eq:grp-hom-rule ma possono non essere biiezioni, e costruisce il gruppo quoziente $\mathbb{Z}/n$ a partire da $\mathbb{Z}$. Il Capitolo 4 fa agire i gruppi su insiemi, conta le orbite e conta le rotazioni del cubo a partire da una faccia. Il Capitolo 6 ritorna ai gruppi simmetrici e al cubo di Rubik, e il Capitolo 12 elenca tutti i gruppi di ordine al più 15. I pacchetti `perm` e `cayley` di questo capitolo tornano nei Capitoli 2, 4, 6, 10 e 12. Fuori da questo volume, A4 parte da $\mathbb{Z}/n$ con entrambe le operazioni, e G2 studia i gruppi di simmetria del piano e dello spazio.

## Altri libri

[@armstrong1988, Capitoli 1-7] parte, come noi, dalle simmetrie di solidi e poligoni, e tratta gli assiomi, i gruppi diedrali, le permutazioni e gli isomorfismi con molte figure. [@rotman1995, Capitolo 1] offre un trattamento conciso degli assiomi, delle permutazioni, degli isomorfismi e dei primi esempi, a un ritmo più sostenuto.
