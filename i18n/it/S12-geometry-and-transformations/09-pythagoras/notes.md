---
title: Note
source: content/S12-geometry-and-transformations/09-pythagoras/notes.md
source_hash: "63d2e6a3"
translator: agent
reviewed_by: ""
---

## Storia

Il teorema è molto più antico di Pitagora. Gli scribi di Babilonia lo usavano tra il 1900 a.C. e il 1600 a.C. La tavoletta YBC 7289 mostra un quadrato con la sua diagonale e un valore di $\sqrt{2}$. La tavoletta Plimpton 322 ha una tabella di numeri che derivano da terne pitagoriche, come 119, 120 e 169 [@oconnor2000py]. Gli scribi non danno nessuna dimostrazione.

In Cina, i *Nove capitoli sull'arte matematica* hanno un capitolo intero sui triangoli rettangoli. Il nome cinese del teorema è *gougu*, dai nomi del cateto corto (*gou*) e del cateto lungo (*gu*). Il capitolo ha problemi come quello del bambù spezzato dell'@exr:pyth-bamboo. Nell'anno 263, Liu Hui spiegò la regola ritagliando quadrati e spostando i pezzi [@shen1999].

Pitagora visse nell'isola greca di Samo e nell'Italia meridionale nel VI secolo a.C. Nessun suo scritto è giunto fino a noi; sono autori successivi a dire che dimostrò il teorema. Gli attribuiscono anche la regola per i numeri dispari della @prop:pyth-odd, e attribuiscono a Platone una regola per i numeri pari come quella dell'@exr:pyth-even-rule [@heath1921v1]. La dimostrazione più antica che abbiamo è negli *Elementi* di Euclide, intorno al 300 a.C. La Proposizione 47 del Libro I è il teorema, e la Proposizione 48 è il suo inverso [@joyce1996c; @heath1908]. La dimostrazione di Euclide usa anche i quadrati sui tre lati, ma divide il quadrato sull'ipotenusa in due rettangoli.

::: note {for=history}
Lo sapevi? Esistono centinaia di dimostrazioni diverse del teorema. La dimostrazione con il trapezio dell'@exr:pyth-trapezoid è metà della figura della @fig:pyth-proof.
:::

## Dove porta questo capitolo

Il Capitolo 10 usa il teorema per trovare la distanza tra due punti nel piano cartesiano, e la diagonale di un parallelepipedo rettangolo. Il Capitolo 12 lo usa per trovare l'apotema di un cono e il volume di una sfera. In S14, la distanza di un punto da una retta è la lunghezza della perpendicolare, perché la perpendicolare è il percorso più breve (@prop:pyth-shortest). In S15, la spirale della @fig:pyth-spiral disegna ogni radice $\sqrt{n}$ come una lunghezza, e le regole dei radicali rendono più semplici le risposte di questo capitolo. Un libro successivo di trigonometria scrive il teorema come $\sin^2 x + \cos^2 x = 1$, e un libro di vettori lo scrive con il prodotto scalare. La questione dei numeri interi con $a^n + b^n = c^n$ per $n \ge 3$ è l'Ultimo Teorema di Fermat, dimostrato solo nel 1995.

Nella libreria Lean Mathlib, il teorema `EuclideanGeometry.dist_sq_eq_dist_sq_add_dist_sq_iff_angle_eq_pi_div_two` riguarda un triangolo con due lati in un vertice. Dice che il quadrato del terzo lato è la somma dei loro quadrati esattamente quando l'angolo nel vertice è un angolo retto. È il @thm:pyth-theorem e il @thm:pyth-converse insieme. Il predicato `PythagoreanTriple` descrive le terne della @def:pyth-triple, e Mathlib dimostra una formula che le dà tutte [@mathlib2026].

## Altri libri

Kodaira [@kodaira1992b] dimostra il teorema nel libro giapponese per la terza media con quadrati e aree, e poi lo usa in figure piane e in solidi. Kiselev [@kiselev2006] lo dimostra con triangoli simili, con un metodo che nel suo libro viene più tardi. Jacobs [@jacobs2003] ha un capitolo sul teorema con molti problemi.
