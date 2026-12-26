---
title: Note
source: content/A5-galois-theory/08-radicals/notes.md
source_hash: "f5142713"
translator: agent
reviewed_by: ""
---

## Storia

Scipione del Ferro risolse l'equazione di terzo grado $x^3 + px = q$ intorno al 1515 e tenne segreto il metodo. Tartaglia la riscoprì nel 1535 e la comunicò a Cardano nel 1539 sotto forma di un poema. Cardano la pubblicò nell'Ars Magna del 1545 [@cardano1545], insieme alla soluzione dell'equazione di quarto grado dovuta al suo allievo Ferrari (@exr:kumm-ars-magna). Cardano lavorava con numeri positivi, quindi aveva bisogno di una regola distinta per ogni disposizione dei termini. Bombelli incontrò l'equazione di terzo grado $x^3 = 15x + 4$ nella sua Algebra del 1572. Capì che la formula dà la radice 4 attraverso le radici cubiche di $2 \pm 11i$ (@ex:kumm-bombelli), e scrisse regole per calcolare con numeri di questo tipo.

Lagrange [@lagrange1771] e Vandermonde [@vandermonde1771] si chiesero nel 1771 perché i metodi funzionassero. Lagrange trovò le risolventi della @def:kumm-resolvent. Dimostrò che ogni equazione risolubile ammette un'equazione ausiliaria di grado inferiore, le cui radici sono funzioni delle radici che assumono poche valori sotto le permutazioni (@exr:kumm-lagrange-quartic). Per l'equazione di quinto grado le equazioni ausiliarie hanno grado 6 o superiore, e Lagrange dubitò che esistesse una formula. Galois [@galois1846] trasformò il dubbio in un criterio. Associò un gruppo a ogni equazione e mostrò come l'aggiunta di una radice $p$-esima agisca su di esso. Quando sono presenti le radici $p$-esime dell'unità, la nuova radice riduce il gruppo a un sottogruppo normale di indice 1 oppure $p$. La sua memoria fu scritta nel 1830 e pubblicata solo nel 1846.

Kummer [@kummer1847] studiò i campi generati dalle radici dell'unità e dalle loro radici $p$-esime, nel suo lavoro sull'ultimo teorema di Fermat. Le estensioni della @def:kumm-kummer portano il suo nome. Il rapporto di Hilbert sui campi numerici [@hilbert1897] raccolse la teoria del suo tempo, e il suo novantesimo teorema è il @thm:kumm-hilbert90. Artin e Schreier trovarono le estensioni della @prop:kumm-artin-schreier nel 1927, nel loro lavoro sui campi reali chiusi.

## Dove porta questo capitolo

Il Capitolo 9 usa il criterio di Galois per dimostrare che l'equazione generale di grado 5 non è risolubile per radicali, e presenta polinomi di quinto grado su $\mathbb{Q}$ con gruppo $S_5$. Il Capitolo 10 calcola i gruppi di Galois dei polinomi di terzo e di quarto grado mediante il discriminante e la risolvente cubica, il polinomio dell'@exr:kumm-lagrange-quartic. I campi ciclotomici del Capitolo 7 forniscono le radici dell'unità di cui hanno bisogno i passi di Kummer. In teoria dei numeri, la teoria di Kummer descrive tutte le estensioni abeliane di esponente $n$ di un campo che contiene le radici $n$-esime dell'unità. Il Teorema 90 di Hilbert diventa l'annullarsi di un primo gruppo di coomologia.

Il pacchetto `radicals` implementa la formula di Cardano, il metodo di Ferrari e la risolvente di Lagrange in virgola mobile complessa, e li confronta con il metodo di Newton. Calcola inoltre la serie derivata dei gruppi $F_{20}$, $S_4$ e $S_5$ come gruppi di permutazioni. In Mathlib [@mathlib2026], `solvableByRad F E` è il campo intermedio degli elementi di $E$ che sono risolubili per radicali su $F$. Un verso del @thm:kumm-criterion è `isSolvable_gal_of_irreducible`, che afferma questo: se una radice di un polinomio irriducibile $q$ è risolubile per radicali, allora il gruppo di Galois di $q$ è risolubile. `gal_X_pow_sub_C_isSolvable` e `gal_X_pow_sub_one_isSolvable` affermano che i gruppi di $x^n - a$ e $x^n - 1$ sono risolubili (@exr:kumm-lean-x5-minus-2). Per la teoria di Kummer, `isCyclic_of_isSplittingField_X_pow_sub_C` è il @thm:kumm-pure quando $x^n - a$ è irriducibile, `autEquivRootsOfUnity` identifica quindi il gruppo con le radici $n$-esime dell'unità, e `isCyclic_tfae` combina il @thm:kumm-pure con il @thm:kumm-cyclic. Il Teorema 90 di Hilbert è `groupCohomology.isMulCoboundary₁_of_isMulCocycle₁_of_aut_to_units`, nel linguaggio dei cocicli.

## Altri libri

[@dummitfoote2004, Sezioni 14.6 e 14.7] calcolano i gruppi di Galois dei polinomi di terzo e di quarto grado e dimostrano il criterio di risolubilità per radicali, con le risolventi di Lagrange e la teoria di Kummer. Artin [@artin1944] dimostra il Teorema 90 di Hilbert e la teoria delle estensioni di Kummer mediante l'indipendenza dei caratteri, come fa la @sec:kumm-cyclic.
