---
title: Note
source: content/F6-category-theory/04-yoneda/notes.md
source_hash: "3b557c2f"
translator: agent
reviewed_by: ""
---

## Storia

Cayley dimostrò nel 1854 che ogni gruppo è un gruppo di permutazioni, tramite le moltiplicazioni a sinistra del @thm:yon-cayley [@cayley1854]. La dimostrazione che un oggetto è determinato dalle applicazioni verso di esso è lo stesso ragionamento in una categoria generale. Yoneda lo trovò all'inizio degli anni cinquanta. Il suo articolo del 1954 sull'omologia dei moduli definì i gruppi $\operatorname{Ext}^n$ tramite classi di successioni esatte, come nell'@exr:yon-ext, e la biiezione del @thm:yon-lemma vi compare per funtori tra moduli [@yoneda1954]. Mac Lane apprese il lemma da Yoneda a Parigi e gli diede il nome; il suo libro lo enuncia nella forma del @thm:yon-lemma [@maclane1998]. Grothendieck fece dei funtori rappresentabili uno strumento principale della geometria algebrica, dove uno spazio è studiato attraverso il funtore dei suoi punti. Kelly dimostrò il lemma per le categorie arricchite, come le categorie lineari dell'@exr:yon-enriched [@kelly1982].

Le proprietà universali sono più antiche del lemma. I gruppi liberi, i prodotti tensoriali e i campi delle frazioni dell'@ex:yon-universal furono definiti uno per uno prima del 1950, e la dimostrazione di unicità fu riscritta ogni volta. Il @thm:yon-unique è l'unica dimostrazione che li copre tutti.

## Dove porta questo capitolo

Il Capitolo 5 definisce limiti e colimiti come rappresentazioni: un limite di un diagramma rappresenta il prefascio dei coni su di esso. La categoria degli elementi della @sec:yon-elements è l'indice del colimite che costruisce un prefascio da prefasci rappresentabili. Il Capitolo 6 definisce i funtori aggiunti tramite biiezioni naturali tra insiemi Hom, e il lemma di Yoneda mostra che un aggiunto è unico a meno di isomorfismo naturale. Il Capitolo 12 studia i fasci, cioè i prefasci con una condizione di incollamento, come il prefascio delle applicazioni continue dell'@ex:yon-presheaves. Il Capitolo 13 illustra i nomi che Mathlib dà alle nozioni di questo capitolo.

Il pacchetto `yoneda` costruisce prefasci su categorie finite, elenca le trasformazioni naturali mediante una ricerca e costruisce la categoria degli elementi. Con esso, il @thm:yon-lemma e il @thm:yon-elements diventano verifiche finite.

In Mathlib [@mathlib2026] l'immersione di Yoneda è `CategoryTheory.yoneda : C ⥤ Cᵒᵖ ⥤ Type v`, e `Yoneda.fullyFaithful` afferma che è pienamente fedele, come nel @thm:yon-embedding. La biiezione del @thm:yon-lemma è `yonedaEquiv`, che manda una trasformazione nel suo valore in `𝟙 X`, e la sua naturalità in entrambe le variabili è l'isomorfismo `yonedaLemma`. Le versioni covarianti sono `coyoneda` e `coyonedaEquiv`. Una rappresentazione di un prefascio `F` tramite `X` è la struttura `F.RepresentableBy X`, con la biiezione naturale `homEquiv`, e `F.IsRepresentable` afferma che ne esiste una. Il @thm:yon-unique è `RepresentableBy.uniqueUpToIso`. La categoria degli elementi è `Functor.Elements`, con i campi `obj` e `val`. Mathlib inverte le sue frecce: per un prefascio, un morfismo di `F.Elements` da `(X, x)` a `(Y, y)` è un morfismo `Y ⟶ X` di `C`. Perciò gli oggetti terminali del @thm:yon-elements sono oggetti iniziali in Mathlib, e il teorema è `Functor.Elements.hasInitial_iff_isRepresentable`, con `Functor.Elements.isInitialOfRepresentableBy`.

## Altri libri

[@maclane1998, Sezione III.2] dimostra il lemma di Yoneda e discute gli elementi universali, e la Sezione III.1 tratta le frecce universali. [@riehl2016, Capitolo 2] è un lungo trattamento dei funtori rappresentabili, del lemma di Yoneda e della categoria degli elementi, con molti esempi. [@leinster2014, Capitolo 4] offre un'esposizione elementare con gli stessi esempi di questo capitolo. [@kelly1982] dà il lemma per le categorie arricchite.
