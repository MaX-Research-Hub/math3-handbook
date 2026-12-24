---
title: "Circonferenze: corde, tangenti e angolo alla circonferenza"
source: content/S16-euclidean-geometry/08-circle-theorems/index.md
source_hash: "14e57466"
translator: agent
reviewed_by: ""
---

Disegna una circonferenza e segna due punti $A$ e $B$ su di essa. Scegli un punto $C$ sulla circonferenza sopra la retta $AB$ e misura l'angolo $\angle ACB$. Poi sposta $C$ in un'altra posizione sopra la retta e misura di nuovo. La @fig:cir-opening mostra tre tentativi: ogni volta l'angolo è di $50^\circ$. Ora metti il punto sotto la retta, in $D$. L'angolo $\angle ADB$ è di $130^\circ$ e non cambia nemmeno quando $D$ si muove sotto la retta. Nota che $50 + 130 = 180$.

::: figure fig:cir-opening {fig=s16-cir-opening width=0.6}
Tre punti $C_1$, $C_2$, $C_3$ della circonferenza sopra la corda $AB$ la vedono sotto lo stesso angolo, $50^\circ$. Il punto $D$ sotto la corda la vede sotto un angolo di $130^\circ$.
:::

Perché l'angolo resta lo stesso e perché i due valori hanno somma $180^\circ$? La risposta è il teorema dell'angolo alla circonferenza della @sec:cir-inscribed: un angolo con il vertice sulla circonferenza è la metà dell'angolo al centro sullo stesso arco. Prima di dimostrarlo, servono i fatti fondamentali sulle corde e sulle tangenti. Dopo, lo usiamo per i quadrilateri inscritti in una circonferenza e con i triangoli simili per le corde e le secanti che si intersecano.

In S7 hai imparato i nomi delle parti di una circonferenza e hai misurato la sua lunghezza e l'area del cerchio. Questo capitolo dimostra i fatti sulle circonferenze a partire dagli assiomi dei Capitoli da 1 a 3 e dai teoremi che ne seguono. Non serve alcun nuovo assioma.

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare che la perpendicolare dal centro a una corda divide a metà la corda, e trovare il centro di una circonferenza a partire da tre suoi punti;
2. dimostrare che una tangente è perpendicolare al raggio nel punto di contatto, e che le due tangenti condotte da un punto esterno a una circonferenza sono uguali;
3. dimostrare il teorema dell'angolo alla circonferenza in ciascuno dei suoi casi, e usarlo per trovare angoli;
4. dimostrare che l'angolo in una semicirconferenza è un angolo retto, e il suo inverso;
5. dimostrare che gli angoli opposti di un quadrilatero inscrittibile hanno somma $180^\circ$, e l'inverso;
6. trovare lunghezze con i prodotti dei pezzi di corde che si intersecano, di secanti e di una tangente.

## Che cosa ti serve

Dal Capitolo 1 ti servono gli assiomi del righello, delle due parti di una retta e del goniometro, e il fatto che una semiretta con origine su una retta resta da una sola parte (@lem:prf-ray-one-side). Dal Capitolo 2 ti servono il criterio LAL e gli angoli alla base di un triangolo isoscele (@thm:cgr-base-angles). Dal Capitolo 3 ti serve la disuguaglianza dell'angolo esterno (@thm:pll-exterior-inequality), la somma degli angoli (@thm:pll-angle-sum) e il teorema dell'angolo esterno (@cor:pll-exterior-angle). Dal Capitolo 4 ti servono il teorema del lato maggiore (@thm:iso-larger-side), il segmento più breve (@thm:iso-shortest), il criterio IC (@thm:iso-rhs) e l'asse del segmento (@thm:iso-perp-bisector). Dal Capitolo 5 ti servono le diagonali di un quadrilatero convesso (@lem:pgm-diagonals) e di un rettangolo (@thm:pgm-rectangle-rhombus). La @sec:cir-power usa il criterio di similitudine AA (@thm:smr-aa) del Capitolo 6, e alcuni esempi usano il teorema di Pitagora del Capitolo 7. Da S7, Capitolo 8, ti servono le parole centro, raggio, diametro e semicirconferenza.

::: note {for=teachers}
Il capitolo segue il Libro III degli *Elementi* di Euclide [@heath1908, Volume 2], con i fatti di posizione dimostrati dove Euclide li trae dalla figura. Il risultato principale è il teorema dell'angolo alla circonferenza (@thm:cir-inscribed). La sua dimostrazione ha tre casi, a seconda della posizione del centro, e una classe dovrebbe vedere tutti e tre. Una dimostrazione che copre solo il caso con il centro interno all'angolo è incompleta, come spiega il @pit:cir-one-case. Un modo breve per introdurlo è l'esperimento iniziale, con una circonferenza grande sulla lavagna e un goniometro. Il @lem:cir-inside, sui punti di una corda, contiene la maggior parte dei fatti di posizione. Una classe può accettarlo e leggerne la dimostrazione più tardi. Le Sezioni 1 e 2 occupano due lezioni, la Sezione 3 due, la Sezione 4 una e la Sezione 5 una o due. L'@exr:cir-all-isosceles chiude la falsa dimostrazione del @pit:cgr-all-isosceles del Capitolo 2.
:::
