---
title: Note
source: content/F6-category-theory/02-functors/notes.md
source_hash: "ed46fb22"
translator: agent
reviewed_by: ""
---

## Storia

Il lavoro di Eilenberg e Mac Lane del 1945 si intitola «General theory of natural equivalences» [@eilenbergmaclane1945]. Il suo oggetto è la trasformazione naturale, e le categorie e i funtori entrano come strumenti necessari per enunciarla. I loro primi esempi sono quelli del @thm:fnt-double-dual e dell'@exr:fnt-character-dual: uno spazio a dimensione finita e il suo biduale, un gruppo abeliano finito e il gruppo dei caratteri dei suoi caratteri. Sono isomorfi in un modo che non richiede scelte, mentre uno spazio e il suo duale sono isomorfi solo dopo una scelta di base. Avevano anche la categoria di funtori da una categoria a un'altra, con le trasformazioni naturali come morfismi.

Nel 1945 i funtori contravarianti furono definiti separatamente da quelli covarianti. Il lavoro introduceva già la categoria duale, e osservava che un funtore contravariante è un funtore covariante sulla categoria duale, come nella @def:fnt-contravariant. I funtori Hom e i funtori di due variabili del @thm:fnt-bifunctor si trovano anch'essi nel primo lavoro. Il prodotto tensoriale e il gruppo degli omomorfismi della topologia algebrica erano gli esempi di cui Eilenberg e Mac Lane avevano bisogno. Le regole per comporre trasformazioni naturali con funtori, e la legge di scambio del @thm:fnt-interchange, diventarono strumenti standard negli anni successivi. Il libro di Mac Lane [@maclane1998] è l'esposizione classica di tutto questo materiale.

## Dove porta questo capitolo

Il Capitolo 3 si chiede quando un funtore rende due categorie uguali a meno di isomorfismo naturale. Il funtore $\mathrm{Mat}_K \to \mathsf{Vect}_K$ della @prop:fnt-mat-vect è il primo esempio: è pienamente fedele, non è un isomorfismo di categorie, e il Capitolo 3 mostra che è un'equivalenza. Il Capitolo 4 studia i funtori Hom della @def:fnt-hom-functors e dimostra il lemma di Yoneda, che descrive le trasformazioni naturali uscenti da un funtore Hom. La categoria di funtori $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ dei prefasci è l'ambiente di quel capitolo. Il Capitolo 5 definisce un limite mediante i coni su un funtore da una categoria piccola, un diagramma come nell'@ex:fnt-diagrams. Il Capitolo 6 definisce i funtori aggiunti, come i funtori liberi e i funtori dimenticanti della @sec:fnt-functors. Il Capitolo 13 ritorna alla 2-categoria delle categorie, dei funtori e delle trasformazioni naturali.

Il pacchetto `functors` verifica le leggi di un funtore tra categorie finite, conta le trasformazioni naturali e decide se un funtore è pieno o fedele. I capitoli successivi lo usano per funtori rappresentabili, limiti e aggiunzioni di categorie finite.

In Mathlib [@mathlib2026] un funtore è `CategoryTheory.Functor`, scritto `C ⥤ D`, con `F.obj` e `F.map` e le leggi `Functor.map_id` e `Functor.map_comp`. Una trasformazione naturale è `CategoryTheory.NatTrans`, un morfismo `F ⟶ G` della categoria di funtori `CategoryTheory.Functor.category`, con la legge `NatTrans.naturality`. Un isomorfismo naturale è un isomorfismo `F ≅ G` della categoria di funtori, e `NatIso.ofComponents` lo costruisce a partire dalle componenti come nel @thm:fnt-componentwise-iso. La composizione orizzontale è `NatTrans.hcomp`, e la legge di scambio è `NatTrans.exchange`. I funtori pienamente fedeli sono le classi `Functor.Faithful` e `Functor.Full`, e `Functor.FullyFaithful` è la struttura che fornisce le applicazioni inverse sugli insiemi Hom. Una categoria concreta è `CategoryTheory.ConcreteCategory`, il funtore dimenticante è `CategoryTheory.forget`, il bifuntore Hom dell'@ex:fnt-hom-bifunctor è `Functor.hom`, e la categoria delle categorie piccole è `CategoryTheory.Cat`. La categoria $\mathsf{B}M$ di un monoide è `CategoryTheory.SingleObj`, la categoria delle azioni di un gruppo è `Action`. L'applicazione naturale di uno spazio al suo biduale è `Module.Dual.eval`, e in dimensione finita è l'isomorfismo `Module.evalEquiv`.

## Altri libri

[@maclane1998, Capitoli I e II] definisce i funtori e le trasformazioni naturali, la categoria delle categorie e le categorie di funtori, e contiene molti esempi da algebra e topologia. [@riehl2016, Capitolo 1] ha lo stesso materiale con più esempi, e presenta in dettaglio il biduale e altri esempi di naturalità. [@leinster2014, Capitolo 1] è il più accessibile dei tre, con molti brevi esercizi su funtori e naturalità.
