---
title: Note
source: content/G9-differential-topology/08-cobordism/notes.md
source_hash: "a991b318"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré ebbe nel 1895 l'idea di un bordo come relazione. In *Analysis situs* alcune sottovarietà di una varietà sono omologhe a zero se formano insieme il bordo di una sottovarietà di una dimensione superiore [@poincare1895]. L'omologia come si usa oggi ha sostituito le sottovarietà con le catene. Il cobordismo risale alle varietà e trascura lo spazio che le circonda.

Pontryagin usò sottovarietà con framing per calcolare i gruppi di omotopia delle sfere. Il suo libro sulle varietà lisce tratta le applicazioni da $S^{n+1}$ e $S^{n+2}$ in $S^n$ in questo modo [@pontryagin1959]. L'applicazione di Hopf è più antica: Hopf dimostrò nel 1931 con i numeri di allacciamento che non è omotopa a un'applicazione costante [@hopf1931]. Arf trovò il suo invariante in algebra, come l'ultimo numero necessario a classificare le forme quadratiche su un campo di caratteristica $2$ [@arf1941].

Rokhlin dimostrò nel 1951 che ogni 3-varietà chiusa orientabile è un bordo [@rohlin1951]. Tre anni dopo Thom invertì la direzione della costruzione di Pontryagin [@thom1954]. Calcolò tutti i gruppi $\mathfrak{N}_n$ e i gruppi $\Omega_n$ a meno di elementi di ordine finito. Dold diede i generatori in dimensioni dispari [@dold1956]. Wall trovò gli elementi di ordine finito in $\Omega_n$ e dimostrò che i numeri caratteristici decidono [@wall1960b]. Atiyah scrisse gli assiomi delle teorie di campo nel 1988, e in essi i cobordismi sono le frecce [@atiyah1988].

## Dove porta

Il Capitolo 9 considera un cobordismo speciale $W$ da $M$ a $M'$, in cui le inclusioni di tutti e due gli estremi sono equivalenze omotopiche. Per le varietà semplicemente connesse di dimensione almeno $5$ è un cilindro. Il Capitolo 10 usa il @thm:cobd-signature e l'@eq:cobd-l-genus per mostrare che alcune sfere di dimensione $7$ hanno un'altra struttura liscia.

G10 definisce i gruppi di omotopia in tutte le dimensioni e ne calcola altri. Dà $\pi_{n+1}(S^n)$ e $\pi_{n+2}(S^n)$ con altri metodi. La biiezione del @thm:cobd-thom è lì il primo esempio di uno spettro, i cui gruppi di omotopia formano una teoria di omologia di un punto. G11 costruisce le classi di Stiefel-Whitney e le classi di Pontryagin, e calcola la coomologia delle grassmanniane. Con tutti e due si possono calcolare gli anelli di cobordismo (il @thm:cobd-ring). G28 pone una domanda più fine della nostra: si può modificare un'applicazione tra varietà in un'equivalenza omotopica con chirurgie? La segnatura è la prima ostruzione.

Mathlib [@mathlib2026] ha gli oggetti di una teoria di cobordismo: `SingularManifold` è una varietà chiusa con un'applicazione a uno spazio. Non ha la relazione di cobordismo, né i gruppi $\mathfrak{N}_n$, né gli spazi di Thom. Ha anche i numeri di quadrati positivi e di quadrati negativi di una forma quadratica, `sigPos` e `sigNeg`. La soluzione dell'@exr:cobd-lean dimostra l'algebra del @lem:cobd-half.

## Altri libri

Milnor [@milnor1965, Sezione 7] dimostra il teorema di Pontryagin in poche pagine, e tratta il caso dei punti e il teorema di Hopf. Hirsch [@hirsch1976, Capitolo 7] ha i gruppi senza e con orientazione e il teorema di Thom. Kosinski [@kosinski1993, Capitolo 9] tratta le varietà con framing e la costruzione di Pontryagin. Milnor e Stasheff [@milnorstasheff1974, Sezioni 4, 17 e 18] sono la fonte per i numeri caratteristici e per l'anello orientato.
