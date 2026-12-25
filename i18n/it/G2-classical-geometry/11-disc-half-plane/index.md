---
title: Il disco di Poincaré e il semipiano
source: content/G2-classical-geometry/11-disc-half-plane/index.md
source_hash: "e62dc23e"
translator: agent
reviewed_by: ""
---

L'iperboloide del Capitolo 10 contiene il piano iperbolico, ma vive in uno spazio di tre dimensioni, e un disegno su carta ne piega gli angoli. Proiettiamolo dal punto $(0, 0, -1)$ sul piano $x_3 = 0$. L'immagine è il disco unitario aperto, e lì gli angoli sono veri. Le rette diventano archi di circonferenza che incontrano il bordo ad angolo retto, e le piastrelle della @fig:pdh-opening sono tutte congruenti.

::: figure fig:pdh-opening {fig=g2-pdh-opening width=0.62}
La tassellazione regolare $\{7, 3\}$ del disco di Poincaré: eptagoni congruenti, tre in ogni vertice, fino a cinque riflessioni dalla piastrella centrale. Ogni lato sta su una circonferenza che incontra la circonferenza unitaria ad angolo retto. Le piastrelle sembrano più piccole vicino al bordo, ma ciascuna ha area $\pi / 3$.
:::

Nel disco, la riflessione rispetto a una retta è un'inversione rispetto a una circonferenza. Cominciamo quindi dall'inversione, un'applicazione del piano che manda circonferenze in circonferenze e conserva gli angoli. I prodotti di inversioni sono le applicazioni $z \mapsto (az + b)/(cz + d)$ e le loro coniugate, e queste applicazioni portano il disco in un secondo modello, il semipiano superiore. Lì le isometrie sono le matrici reali di determinante $1$.

Con i due modelli possiamo misurare lunghezze e aree. Dimostriamo che un segmento di retta è la curva più breve tra i suoi estremi e che l'area di un triangolo è uguale al suo difetto, come annunciato nel Capitolo 10. Incontriamo poi le curve che non hanno cugine euclidee, gli orocicli e le curve equidistanti, e le tassellazioni regolari $\{p, q\}$. Un programma Go disegna la tassellazione della @fig:pdh-opening per riflessioni e ne conta le piastrelle.

## Obiettivi

Dopo questo capitolo saprai:

- invertire punti, rette e circonferenze rispetto a una circonferenza, e scrivere ogni inversione come una formula in una variabile complessa;
- scrivere ogni prodotto di inversioni e riflessioni come $z \mapsto (az + b)/(cz + d)$ oppure $z \mapsto (a\overline{z} + b)/(c\overline{z} + d)$;
- spostare punti, rette e distanze tra iperboloide, disco di Poincaré e semipiano;
- trovare le isometrie del disco e del semipiano, e calcolare distanze in entrambi;
- calcolare lunghezze e aree, e dimostrare che l'area di un triangolo è il suo difetto;
- descrivere orocicli, curve equidistanti e le tassellazioni regolari $\{p, q\}$, e costruire una tassellazione al computer.

## Prerequisiti

Da S23 servono il piano complesso (@def:plane-complex-plane), il modulo (@def:plane-modulus), il coniugato (@def:cx-conjugate, @prop:cx-conj-rules) e le circonferenze come $|z - c| = r$ (@prop:plane-circle). Da S16 servono le tangenti (@thm:cir-tangent-radius) e la potenza di un punto (@def:cir-power, @prop:cir-power). Da N1 servono $\cosh$ e $\sinh$ (@def:cosh, @def:sinh) e gli integrali impropri (@def:improper-integral). Da A3 servono i sottogruppi generati (@def:cos-generated). Dal Capitolo 2 servono le similitudini in forma complessa (@prop:ipl-complex-form), dal Capitolo 7 la proiezione stereografica (@def:sph-stereographic) e dal Capitolo 9 il birapporto (@def:pmap-cross-ratio). Il Capitolo 10 è la base dell'intero capitolo: il modello dell'iperboloide (@def:hyb-hyperboloid), le sue rette (@def:hyb-line), gli angoli (@def:hyb-angle), le isometrie (@thm:hyb-isometries), i punti ideali (@def:hyb-ideal-point) e il difetto (@def:hyb-defect).
