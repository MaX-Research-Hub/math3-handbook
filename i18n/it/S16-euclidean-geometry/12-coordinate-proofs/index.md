---
title: "Le coordinate dimostrano anche questo"
source: content/S16-euclidean-geometry/12-coordinate-proofs/index.md
source_hash: "669e1a33"
translator: agent
reviewed_by: ""
---

Traccia gli assi su carta quadrettata e disegna il triangolo con vertici $A = (0, 6)$, $B = (-2, 0)$ e $C = (3, 0)$ (@fig:cop-opening). Il Capitolo 9 dava a questo triangolo tre centri: il circocentro $O$, il baricentro $G$ e l'ortocentro $H$. Ecco i loro valori: $O = (\tfrac12, \tfrac52)$, $G = (\tfrac13, 2)$ e $H = (0, 1)$. Da $H$ a $G$ le coordinate crescono di $\tfrac13$ e $1$, e da $G$ a $O$ di $\tfrac16$ e $\tfrac12$, cioè la metà nello stesso verso. Quindi i tre punti sono allineati e $GH = 2\,OG$. Questa è la retta di Eulero del Capitolo 9, trovata con le frazioni e senza triangoli simili.

::: figure fig:cop-opening {fig=s16-cop-opening width=0.5}
Il triangolo con vertici $A = (0, 6)$, $B = (-2, 0)$ e $C = (3, 0)$. Il suo circocentro $O$, il suo baricentro $G$ e il suo ortocentro $H$ stanno su un'unica retta, quella tratteggiata.
:::

Un solo triangolo, con i suoi numeri, non dimostra nulla sugli altri triangoli. Ma se al posto dei numeri scriviamo delle lettere, lo stesso calcolo vale per ogni triangolo. L'algebra può dimostrare in questo modo i teoremi di questo libro? E una dimostrazione con l'algebra è buona quanto una dimostrazione con i triangoli congruenti?

Questo capitolo risponde a entrambe le domande. Prima costruisce gli assi a partire dai nostri assiomi, così le coordinate di un punto e la formula della distanza del Capitolo 7 poggiano sulla stessa base del resto del libro. Poi descrive le rette con le equazioni e dimostra i criteri di parallelismo e di perpendicolarità con i coefficienti angolari. Con questi strumenti dimostriamo di nuovo i teoremi dei Capitoli 5-9: le diagonali del parallelogramma, il teorema della corda dei punti medi, il teorema di Varignon, il baricentro, l'ortocentro e la retta di Eulero. L'equazione della circonferenza dà le tangenti e l'angolo in una semicirconferenza. L'ultima sezione confronta i due tipi di dimostrazione e ripercorre il libro.

## Obiettivi

Dopo questo capitolo saprai:

1. spiegare come nascono dagli assiomi gli assi e le coordinate, e usare le formule della distanza, del punto medio e del rapporto di divisione;
2. scrivere l'equazione di una retta e stabilire dai coefficienti angolari se due rette sono parallele o perpendicolari, con una dimostrazione del criterio;
3. scegliere gli assi che rendono breve una dimostrazione con le coordinate senza perdere casi, e contare le lettere di cui ha bisogno una figura generica;
4. dimostrare con le coordinate i teoremi sui parallelogrammi, sui punti medi e sui centri di un triangolo;
5. trovare da un'equazione il centro e il raggio di una circonferenza, e la tangente in un suo punto;
6. stabilire, per un dato teorema, se lo strumento migliore è la dimostrazione con le coordinate oppure quella con i triangoli congruenti e simili.

## Che cosa ti serve

Dal Capitolo 1 ti servono l'assioma del righello (@def:prf-axiom-ruler), la definizione di punto compreso tra altri due (@def:prf-between) e la perpendicolare in un punto (@thm:prf-perpendicular-unique). Dal Capitolo 3 ti servono la perpendicolare da un punto (@thm:pll-perpendicular-exists) e i fatti sulle rette parallele e perpendicolari (@cor:pll-corresponding-parallel e @cor:pll-perp-to-parallel). Dai Capitoli 4 e 5 ti servono la disuguaglianza triangolare (@thm:iso-triangle-inequality), il teorema dell'asse del segmento (@thm:iso-perp-bisector) e le proprietà e i criteri del parallelogramma (@thm:pgm-properties e @thm:pgm-tests). Dal Capitolo 7 ti servono il teorema di Pitagora, il suo inverso e la formula della distanza (@thm:pyt-similar, @thm:pyt-converse e @cor:pyt-distance). Dai volumi precedenti ti servono il coefficiente angolare di una retta e l'equazione $y = mx + k$ (S14, Capitoli 2-5). Ti servono anche il completamento del quadrato, il discriminante e il prodotto delle radici di un'equazione di secondo grado (S15, Capitoli 7, 8 e 11).

Le Sezioni 1-3 e la Sezione 6 hanno bisogno solo dei Capitoli 1-7, tranne la parte finale della Sezione 3, sulle aree, che usa il Capitolo 10. La Sezione 4 dimostra di nuovo i fatti del Capitolo 9 e ne usa i nomi, e la Sezione 5 usa la tangente e la potenza di un punto del Capitolo 8. Chi arriva qui subito dopo il Capitolo 7 può leggere le Sezioni 4 e 5 tenendo a portata di mano le definizioni di quei capitoli.

::: note {for=teachers}
Il capitolo ha due scopi. Il primo è colmare una lacuna: i volumi precedenti hanno dato per scontate le coordinate, e il Capitolo 7 le ha usate per la formula della distanza. La @sec:cop-axes le costruisce dagli assiomi dei Capitoli 1-3, e la @sec:cop-lines ne dimostra l'equazione della retta e i criteri sui coefficienti angolari. Una classe può leggere queste due sezioni in fretta, ma il criterio sui coefficienti angolari per le rette perpendicolari (@thm:cop-perpendicular) merita una lezione tutta sua, perché lega il teorema di Pitagora all'algebra di S14. Il secondo scopo è il metodo in sé, nella @sec:cop-choosing e nella @sec:cop-centres. La regola sul contare le lettere nel @pit:cop-special-position aiuta gli studenti a vedere quando una scelta degli assi perde dei casi. Le dimostrazioni dell'ortocentro e della retta di Eulero nella @sec:cop-centres vanno messe a confronto con quelle del Capitolo 9: chiedete agli studenti quale trovano più convincente e perché. La @sec:cop-compare è una lezione di discussione. Le Sezioni 1 e 2 occupano due lezioni, le Sezioni 3 e 4 due lezioni, la Sezione 5 una lezione e la Sezione 6 una lezione.
:::
