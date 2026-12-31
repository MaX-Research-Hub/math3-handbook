---
title: Note
source: content/G3-curves-and-surfaces/08-geodesics/notes.md
source_hash: "4d4a9a28"
translator: agent
reviewed_by: ""
---

## Storia

Le linee più brevi sulle superfici nascono dalle misure della Terra. Johann Bernoulli ed Eulero le avevano studiate su superfici generali, ed Eulero aveva trovato le loro equazioni differenziali. Nel 1733 Clairaut lesse una memoria all'Accademia di Parigi sulla linea che Cassini aveva tracciato perpendicolarmente al meridiano di Parigi [@clairaut1733]. Dimostrò che il metodo dei topografi traccia una curva in cui ogni nuovo lato e il prolungamento del lato precedente stanno in un piano perpendicolare al suolo. Una linea di questo tipo è la più breve tra i suoi punti e su una superficie di rotazione soddisfa la relazione del @thm:geo-clairaut (@exr:geo-clairaut1733).

Le Disquisitiones di Gauss del 1827 fecero delle linee più brevi uno strumento per la geometria intrinseca delle superfici [@gauss1827]. Nell'Articolo 15 dimostra che la linea che unisce gli estremi delle linee più brevi di uguale lunghezza da un punto incontra ognuna di queste linee ad angolo retto: è il lemma del @thm:geo-gauss-lemma. Nell'Articolo 19 prende queste linee e il loro angolo come coordinate, scrive la metrica come $dp^2 + m^2\,dq^2$ e trova $k = -m_{pp}/m$ (@exr:geo-gauss1827). Nell'Articolo 20 integra questa espressione su un triangolo di linee più brevi, e il Capitolo 9 continua da qui.

Nel 1847 Liouville pubblicò una dimostrazione del Theorema Egregium sulla sua rivista. Bertrand la trovò troppo lunga per l'insegnamento e nel 1848 diede la dimostrazione con la lunghezza di una piccola circonferenza geodetica [@bertrand1848] (@exr:geo-bertrand1848). Nello stesso volume Diguet calcolò la lunghezza della circonferenza e l'area del disco [@diguet1848], e Puiseux diede una terza dimostrazione in una lettera a Liouville [@puiseux1848]. La formula dell'@eq:geo-liouville per la curvatura geodetica in una carta ortogonale è di Liouville. La pubblicò nelle sue note alla quinta edizione del libro *Application de l'analyse à la géométrie* di Monge [@liouville1850]. Alla fine della nota precedente Liouville scrive di aver proposto il nome curvatura geodetica. Bonnet usò il nome nella sua memoria del 1848 sul Journal de l'École Polytechnique [@nabonnand1995, p. 165]. Il teorema di Minding sulle superfici a curvatura costante [@minding1839] usa le coordinate polari della @sec:geo-polar-curvature.

La derivata covariante e il trasporto parallelo arrivarono molto più tardi. I simboli di Christoffel del 1869 e il calcolo differenziale assoluto di Ricci e Levi-Civita nel 1900 diedero le formule. Nel 1917 Levi-Civita capì che descrivono il trasporto di un vettore lungo una curva senza rotazione, per lo spazio-tempo curvo della relatività generale. Il teorema di Hopf-Rinow, del 1931, disse quando esistono curve più brevi su una superficie completa.

## Dove porta

Il Capitolo 9 integra la curvatura geodetica lungo una curva chiusa e $K$ sulla regione che racchiude. Ne ricava il teorema di Gauss-Bonnet locale, che spiega l'angolo con cui il trasporto parallelo ruota un vettore, come nell'@exr:geo-holonomy. Il Capitolo 10 rende il teorema globale, e il Capitolo 12 dimostra il teorema di Minding con il @thm:geo-jacobi-polar. In G8 la derivata covariante diventa la connessione di Levi-Civita di una varietà riemanniana, e l'applicazione esponenziale, il lemma di Gauss e l'equazione di Jacobi valgono in qualsiasi dimensione. Lì il teorema di Hopf-Rinow dà geodetiche più brevi su varietà complete. La prima variazione dell'energia è l'inizio del calcolo delle variazioni, e le geodetiche di una superficie sono i cammini di una particella libera sulla superficie.

## Altri libri

[@docarmo2016, Sezioni 4-4, 4-6 e 4-7] tratta il materiale di questo capitolo, con il teorema di Minding. La sua Sezione 5-3 dimostra il teorema di Hopf-Rinow. [@pressley2010, Capitolo 9] ha gli stessi argomenti con molti esempi. Mathlib ha la derivata di un prodotto scalare, che l'@exr:geo-lean usa, e il teorema di Picard-Lindelöf come `IsPicardLindelof` [@mathlib2026]. Non definisce le geodetiche di una superficie.
