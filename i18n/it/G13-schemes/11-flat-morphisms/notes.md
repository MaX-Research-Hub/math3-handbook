---
title: Note
source: content/G13-schemes/11-flat-morphisms/notes.md
source_hash: "bcf83ee5"
translator: agent
reviewed_by: ""
---

## Storia

I moduli piatti compaiono nell'articolo di Serre del 1956 sulla geometria algebrica e analitica [@serre1956]. La sua appendice li definisce con prodotti tensoriali e successioni esatte. Studia anche le «coppie piatte» $(A, B)$, dove $B$ e $B/A$ sono piatti su $A$. L'esempio principale è questo: l'anello locale di una varietà complessa e l'anello dei germi di funzioni olomorfe formano una coppia di questo tipo.

Gli Éléments costruiscono la geometria dei morfismi piatti [@grothendieck1965]. Lì il Teorema 2.4.6 è il @thm:flm-open, il Corollario 6.1.2 è la formula per le dimensioni e il Teorema 6.9.1 è la piattezza generica. La Proposizione 2.8.1 è il teorema sulle chiusure piatte, per moduli quasicoerenti su una base regolare di dimensione $1$.

Il complesso della @sec:flm-descent prende il nome da un articolo di Amitsur del 1959 sulle algebre semplici e i gruppi di coomologia dei campi [@amitsur1959]. L'Exposé VIII del seminario SGA 1 ha per titolo «Descente fidèlement plate» [@grothendieck1971]. Il suo Teorema 1.1 è il @thm:flm-descent per fasci quasicoerenti e per tutti i morfismi quasicompatti fedelmente piatti. Il seminario chiama discesa di Galois per estensioni di Galois «la discesa di Galois di Weil» (prima del Corollario 7.6).

## Dove porta

Per i moduli questo capitolo continua il Capitolo 5 di A6 e i Capitoli 9 e 12 di A7.

Una famiglia di sottoschemi chiusi di $\mathbb{P}^n$ che è piatta su $T$ è un punto a valori in $T$ dello schema di Hilbert. Per il @thm:flm-hilbert questo schema è un'unione disgiunta, con una parte per ogni polinomio di Hilbert (Capitolo 12). In una famiglia piatta proiettiva la caratteristica di Eulero delle fibre è costante, e questa è una seconda dimostrazione del @thm:flm-hilbert, con la coomologia. La discesa funziona anche per gli schemi, quando sono affini o possiedono un fibrato in rette ampio compatibile. Le forme di uno spazio proiettivo sono le varietà di Severi-Brauer, e un gruppo di coomologia del gruppo di Galois le classifica. La conica $Q$ è il primo esempio.

In Mathlib [@mathlib2026] i morfismi piatti sono `AlgebraicGeometry.Flat`, con `AlgebraicGeometry.Flat.iff_flat_stalkMap` per gli anelli locali, e `Module.FaithfullyFlat` è la nozione per i moduli. Il teorema `PrimeSpectrum.isOpenMap_comap_of_hasGoingDown_of_finitePresentation` dà il @thm:flm-open, e `AlgebraicGeometry.Smooth.of_smooth_fiberToSpecResidueField` è una metà del @thm:flm-smooth. L'altra metà è un'istanza. Esiste una nozione generale di dati di discesa, `CategoryTheory.Pseudofunctor.DescentData`. Non vi abbiamo trovato la libertà generica, i limiti piatti, il complesso di Amitsur oltre le sue prime due applicazioni, né la discesa di Galois per spazi vettoriali.

## Altri libri

Hartshorne tratta i morfismi piatti nel Capitolo III, Sezione 9, con i limiti piatti e il teorema sui polinomi di Hilbert [@hartshorne1977]. Eisenbud e Harris hanno molte figure ed esempi di limiti piatti nel loro Capitolo II [@eisenbudharris2000]. Per l'algebra leggi i Capitoli 6 e 14 di Eisenbud [@eisenbud1995]. Görtz e Wedhorn trattano i morfismi piatti e la discesa nel Capitolo 14 [@gortzwedhorn2010]. Vakil ha un capitolo sulla piattezza con buoni esercizi [@vakil2025].
