---
title: Note
source: content/G2-classical-geometry/06-conics-quadrics/notes.md
source_hash: "60dc67bf"
translator: agent
reviewed_by: ""
---

## Storia

Menaecmo scoprì le sezioni coniche intorno al $350$ a.C. e Apollonio di Perga compose i otto libri dei suoi *Conici* intorno al $200$ a.C. [@heath1896]. Apollonio tagliò con dei piani un cono circolare obliquo e diede alle tre curve i nomi che vengono dalla proprietà dell'@exr:cnq-apollonius. Pappo di Alessandria dimostrò la proprietà del fuoco e della direttrice per tutte e tre le curve intorno al $300$ d.C.

Germinal Pierre Dandelin presentò la sua memoria sulle sfere del @thm:cnq-dandelin all'Accademia di Bruxelles nel 1822 [@dandelin1822]. James Joseph Sylvester dimostrò la legge d'inerzia nel 1852 [@sylvester1852]. Con essa, la coppia di segnature della @sec:cnq-affine divenne un invariante e la classificazione delle coniche e delle quadriche una parte dell'algebra lineare.

## Dove porta questo capitolo

Il Capitolo 9 aggiunge al piano i punti all'infinito del Capitolo 8. Allora l'ellisse, la parabola e l'iperbole diventano un'unica conica proiettiva. La polarità della @sec:cnq-five-points trasforma ogni teorema sui punti di una conica in uno sulle sue rette tangenti, così come trasforma il teorema di Pascal in quello di Brianchon. Il Capitolo 10 costruisce il piano iperbolico su un ramo dell'iperboloide $x^2 + y^2 - z^2 = -1$ della @sec:cnq-quadrics. Il Volume G3 studia le quadriche come superfici, con la loro curvatura, e incontra di nuovo le superfici rigate del @thm:cnq-rulings.

## Altri libri

[@brannan2012, Capitolo 1] tratta le coniche tramite fuoco e direttrice, le sfere di Dandelin, le proprietà di riflessione e il tipo di una conica dalla sua equazione, e la Sezione 2.5 applica le trasformazioni affini alle coniche. [@glaeser2016] è un libro ampio e ricco sulle coniche nel piano e nello spazio. [@bergerpansu1984], nei capitoli sulle quadriche proiettive, sulle quadriche affini e sulle coniche euclidee, propone problemi sugli argomenti di questo capitolo, con le soluzioni.

In Mathlib una forma quadratica è `QuadraticForm`, un caso particolare di `QuadraticMap`, e due forme legate da un'applicazione lineare invertibile sono `QuadraticMap.Equivalent` [@mathlib2026]. La legge di Sylvester compare come `QuadraticForm.equivalent_signType_weighted_sum_squared`, che scrive una forma reale come somma di quadrati con i segni $1$, $-1$ e $0$, contati da `QuadraticForm.sigPos` e `QuadraticForm.sigNeg`. Gli autovalori di una matrice simmetrica sono `Matrix.IsHermitian.eigenvalues`, con `Matrix.IsHermitian.spectral_theorem`, e `Matrix.det_fin_three` sviluppa un determinante $3 \times 3$. Non abbiamo trovato in Mathlib un enunciato del teorema di Dandelin né della classificazione delle coniche o delle quadriche.
