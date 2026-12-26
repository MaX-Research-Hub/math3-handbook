---
title: Note
source: content/F6-category-theory/01-categories/notes.md
source_hash: "34fd3c4d"
translator: agent
reviewed_by: ""
---

## Storia

Samuel Eilenberg e Saunders Mac Lane definirono le categorie, i funtori e le trasformazioni naturali nel 1945 [@eilenbergmaclane1945]. Il loro obiettivo era la parola «naturale»: volevano spiegare perché l'isomorfismo di uno spazio a dimensione finita con il suo biduale è naturale, mentre quello con il suo duale non lo è. I funtori erano necessari per enunciarlo, e le categorie erano necessarie come sorgenti e destinazioni dei funtori. In seguito dissero di aver definito la categoria per poter definire il funtore, e il funtore per poter definire la trasformazione naturale. Il loro articolo contiene già la categoria dei gruppi, la categoria degli spazi, la categoria opposta, il prodotto di due categorie e la dualità delle frecce, e segnala il problema della grandezza che la @sec:cat-size discute.

Nel 1950 Mac Lane capì che gran parte della teoria dei gruppi può essere enunciata solo con le frecce [@maclane1950]. Scrisse il prodotto diretto e il prodotto libero di gruppi come nozioni duali, e cercò gli assiomi che una categoria di gruppi soddisfa. Nei vecchi libri di algebra le parole «monomorfismo» ed «epimorfismo» significavano un omomorfismo iniettivo e uno suriettivo. I significati tramite cancellazione della @def:cat-mono-epi arrivarono con lo studio delle categorie, e i due significati si separarono quando comparvero esempi come il @thm:cat-epi-ring.

La questione se ogni epimorfismo di gruppi sia suriettivo rimase aperta per alcuni anni. Una dimostrazione tramite prodotti liberi con amalgama era nota, e nel 1970 C. E. Linderholm diede la breve dimostrazione tramite permutazioni delle classi laterali che il @thm:cat-epi-grp usa [@linderholm1970]. Nello stesso anno Peter Freyd dimostrò che la categoria omotopica degli spazi puntati non ammette un funtore fedele verso gli insiemi [@freyd1970]. Quindi una categoria può essere importante e spontanea senza che le sue frecce siano applicazioni tra insiemi. L'@exr:cat-freyd-outline presenta in sintesi il suo ragionamento.

Grothendieck introdusse gli universi all'inizio degli anni Sessanta, per le categorie grandi di fasci della geometria algebrica. Essi risolvono il problema della grandezza della @sec:cat-size al prezzo di cardinali inaccessibili.

## Dove porta questo capitolo

Il Capitolo 2 definisce i funtori, le frecce tra categorie e le trasformazioni naturali, le frecce tra funtori. I funtori dimenticanti da $\mathsf{Grp}$ e $\mathsf{Top}$ a $\mathsf{Set}$ spiegano l'osservazione della @sec:cat-opening che il gruppo libero ha due tipi di frecce. Il Capitolo 3 chiede quando due categorie hanno la stessa forma, e mostra che $\mathrm{Mat}_K$ e gli spazi vettoriali a dimensione finita ce l'hanno. Il Capitolo 4 dimostra il lemma di Yoneda e riduce i quattro triangoli della @fig:cat-opening a un solo enunciato, una rappresentazione di un funtore. Il Capitolo 5 definisce i limiti sulle categorie piccole della @sec:cat-small, e il Capitolo 6 tratta le aggiunzioni. I monomorfismi e gli epimorfismi tornano nel Capitolo 9, dove una categoria abeliana è una categoria in cui ogni monomorfismo è un nucleo e ogni epimorfismo un conucleo.

Il pacchetto `fincat` è usato dai programmi dei capitoli successivi, che aggiungono funtori, trasformazioni naturali e limiti di categorie finite. In Mathlib [@mathlib2026], una struttura di categoria su un tipo `C` è `CategoryTheory.Category C`, con la composizione scritta `f ≫ g` nell'ordine del diagramma e le leggi `Category.assoc` e `Category.id_comp`. Un isomorfismo è una struttura `CategoryTheory.Iso` e la proprietà è `CategoryTheory.IsIso`. I monomorfismi e gli epimorfismi sono le classi `CategoryTheory.Mono` e `CategoryTheory.Epi`, e quelli scissi sono `CategoryTheory.SplitMono` e `CategoryTheory.SplitEpi`. La categoria opposta è `Cᵒᵖ`, il prodotto è `CategoryTheory.prod`, la categoria slice è `CategoryTheory.Over X`, un gruppoide è `CategoryTheory.Groupoid`, e una sottocategoria piena è `CategoryTheory.ObjectProperty.FullSubcategory`.

## Altri libri

[@maclane1998, Capitolo I] è il testo classico per questo capitolo. È breve, presuppone un lettore che conosca gruppi, anelli e spazi e contiene molti esempi. [@riehl2016, Capitolo 1] tratta gli stessi argomenti con più esempi di topologia e discute la grandezza in dettaglio. [@leinster2014, Capitolo 1] è scritto per un lettore che incontra le categorie per la prima volta e ha un buon insieme di esercizi. Tutti e tre contengono i fatti sugli epimorfismi di anelli e gruppi che gli esercizi di questo capitolo richiedono.
