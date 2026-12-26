---
title: Note
source: content/F6-category-theory/06-adjunctions/notes.md
source_hash: "80d78dab"
translator: agent
reviewed_by: ""
---

## Storia

Kan introdusse i funtori aggiunti nel 1958 [@kan1958]. Il suo esempio principale era la coppia data dal prodotto tensoriale e da Hom di gruppi abeliani, come nell'@exr:adj-kan, e descrisse limiti e colimiti come aggiunti del funtore diagonale. I gruppi liberi, i moduli liberi e l'abelianizzazione erano più antichi, ma ciascuno aveva la sua proprietà universale. La definizione di Kan mostrò che tutte hanno la stessa forma.

Le connessioni di Galois sono più antiche delle aggiunzioni. Ore diede loro il nome nel 1944 e studiò gli operatori di chiusura e gli elementi chiusi che essi danno [@ore1944]. La corrispondenza della teoria di Galois tra sottogruppi e campi intermedi è il primo esempio, e la polarità di una relazione nell'@exr:adj-polarity è la forma generale. Birkhoff usò le polarità per costruire reticoli completi negli stessi anni.

Lawvere sostenne che l'aggiunzione è una nozione fondamentale dei fondamenti della matematica [@lawvere1969]. Lesse i quantificatori $\exists$ e $\forall$ come l'aggiunto sinistro e l'aggiunto destro della sostituzione, come nell'@exr:adj-lawvere, e descrisse la comprensione della teoria degli insiemi mediante un'aggiunzione. Freyd dimostrò il teorema generale del funtore aggiunto nel suo libro sulle categorie abeliane [@freyd1964]. Mostrò inoltre che alcune categorie naturali non hanno un funtore fedele in $\mathsf{Set}$ [@freyd1970], quindi un funtore dimenticante non è sempre disponibile. Il libro di Mac Lane fece delle aggiunzioni la nozione centrale della materia, con il motto che i funtori aggiunti compaiono ovunque [@maclane1998].

## Dove porta questo capitolo

Il Capitolo 7 dimostra i teoremi del funtore aggiunto: un funtore che conserva i limiti e soddisfa una condizione di grandezza ha un aggiunto sinistro. Costruisce in questo modo i gruppi liberi e la compattificazione di Stone-Čech della @prop:adj-stone-cech, senza parole e senza cubi. Il Capitolo 8 mostra che ogni aggiunzione dà una monade $G F$, e gli operatori di chiusura della @sec:adj-galois sono le monadi su un insieme parzialmente ordinato. Il Capitolo 10 studia le categorie in cui $- \times Y$ ha un aggiunto destro, come nella @prop:adj-exponential, e l'aggiunzione tensore-Hom dei moduli in una categoria monoidale. Il Capitolo 11 definisce le estensioni di Kan come aggiunti della restrizione lungo un funtore, e il Capitolo 12 costruisce il fascio di un prefascio come riflessione.

Il pacchetto `galois` calcola l'aggiunto inferiore e l'aggiunto superiore di applicazioni monotone tra insiemi parzialmente ordinati finiti mediante l'@alg:adj-galois e l'operatore di chiusura di una connessione di Galois. Verifica inoltre le identità triangolari di un'aggiunzione tra categorie finite. I suoi test verificano la funzione parte intera, le immagini di applicazioni tra insiemi finiti, la chiusura di Kuratowski di tutte le topologie su $3$ punti e l'aggiunzione del monoide libero su parole brevi.

## Mathlib

In Mathlib [@mathlib2026] un'aggiunzione `F ⊣ G` è la struttura `CategoryTheory.Adjunction`, con i campi `unit` e `counit` e le identità triangolari `left_triangle_components` e `right_triangle_components` della @def:adj-unit-counit. La biiezione tra insiemi Hom della @def:adj-adjunction è `Adjunction.homEquiv`, e `Adjunction.homEquiv_unit` e `Adjunction.homEquiv_counit` sono l'@eq:adj-transpose. Le due costruzioni del @thm:adj-unit-counit sono `Adjunction.mkOfHomEquiv` e `Adjunction.mkOfUnitCounit`. Il @thm:adj-unique è `Adjunction.leftAdjointUniq`, la @prop:adj-compose è `Adjunction.comp`, e il @thm:adj-preserves-limits è `Adjunction.rightAdjoint_preservesLimits` con `Adjunction.leftAdjoint_preservesColimits`. L'aggiunzione del gruppo libero è `GrpCat.adj`, l'abelianizzazione è `abelianizeAdj`, e la @prop:adj-discrete-indiscrete è `TopCat.adj₁` con `TopCat.adj₂`. Una sottocategoria riflessiva è la classe `CategoryTheory.Reflective` sull'inclusione, e `compHausToTop.reflective` è la @prop:adj-stone-cech, con la riflessione `topToCompHaus`. Una connessione di Galois è `GaloisConnection`, e `GaloisConnection.adjunction` la trasforma in un'aggiunzione di preordini. L'applicazione currificata della @prop:adj-exponential è `ContinuousMap.curry`. Il @thm:adj-adjoint-equivalence è la costruzione `Equivalence.toAdjunction`, insieme a `Equivalence.adjointifyη`, che sostituisce l'unità con una che soddisfa le identità triangolari.

## Altri libri

[@maclane1998, Capitolo IV] definisce le aggiunzioni tramite insiemi Hom, tramite unità e counità e tramite frecce universali, e dimostra il @thm:adj-adjoint-equivalence e il @thm:adj-preserves-limits. [@riehl2016, Capitolo 4] contiene molti esempi e dimostra l'unicità degli aggiunti mediante il lemma di Yoneda, come nel @thm:adj-unique. [@leinster2014, Capitolo 2] è un'introduzione elementare, con i funtori liberi e le connessioni di Galois di questo capitolo.
