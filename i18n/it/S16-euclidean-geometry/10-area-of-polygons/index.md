---
title: Dall'area dei rettangoli a quella di ogni poligono
source: content/S16-euclidean-geometry/10-area-of-polygons/index.md
source_hash: "f59c0b75"
translator: agent
reviewed_by: ""
---

Tre quadrati unitari, incollati lungo i lati, formano una figura a L di area 3. Un quadrato di lato $\sqrt3$ dovrebbe avere anche lui area 3 (@fig:ara-opening). In questa frase si nascondono due domande. Prima: che cosa significa che un quadrato di lato $\sqrt3$ ha area 3? Né il quadrato unitario né un quadratino il cui lato è una frazione dell'unità sta un numero intero di volte lungo quel lato, quindi non possiamo contare i quadrati. Seconda: possiamo tagliare la L in pezzi e ricomporli come il quadrato? Aree uguali suggeriscono che si può fare, ma un suggerimento non è una dimostrazione.

::: figure fig:ara-opening {fig=s16-ara-opening width=0.6}
(a) Tre quadrati unitari formano una L di area 3. (b) Un quadrato di lato $\sqrt3 \approx 1.73$. La L si può tagliare in pezzi che formano il quadrato?
:::

In S3 hai misurato l'area contando i quadrati e in S7, Capitolo 7, hai trovato le aree di un parallelogramma, di un triangolo e di un trapezio ritagliando e spostando pezzi. I Capitoli 6 e 7 di questo libro hanno usato quelle formule. Questo capitolo le fonda sugli assiomi. L'Assioma 7 elenca quattro proprietà dell'area, e da queste dimostriamo le formule, i vecchi fatti sui triangoli compresi tra rette parallele e nuovi risultati. Alla fine rispondiamo alla seconda domanda. Due poligoni con la stessa area si possono sempre tagliare negli stessi pezzi. È il teorema di Bolyai e Gerwien, e non vale nello spazio, come ha mostrato Max Dehn nel 1900 [@oconnor2014d].

## Obiettivi

Dopo questo capitolo saprai:

1. enunciare gli assiomi dell'area e dire perché l'area di un rettangolo si prende come assioma;
2. dimostrare le formule dell'area del parallelogramma, del triangolo e del trapezio a partire dagli assiomi, senza triangoli simili;
3. dimostrare che triangoli sulla stessa base fra le stesse parallele hanno aree uguali, e usare l'inverso;
4. dimostrare fatti su lunghezze e aree usando le aree, come il fatto che una mediana dimezza un triangolo;
5. trovare l'area di un qualsiasi poligono dividendolo in triangoli;
6. dividere un triangolo in pezzi che formano un rettangolo, e spiegare il teorema di Bolyai e Gerwien.

## Che cosa ti serve

Da questo libro ti servono i criteri di congruenza (@def:cgr-axiom-sas, @thm:cgr-asa, @thm:cgr-sss e il criterio IC, @thm:iso-rhs) e la distanza da un punto a una retta (@def:iso-distance-to-line). Ti servono anche le proprietà e i criteri del parallelogramma (@thm:pgm-properties e @thm:pgm-tests), il fatto che le rette parallele sono equidistanti (@cor:pgm-parallel-segments) e il teorema della corda dei punti medi (@thm:pgm-midpoint). Da S7, Capitolo 7, ti servono le formule dell'area come fatti, e da S12, Capitolo 7, le radici quadrate.

::: note {for=teachers}
Il Capitolo 6 ha dimostrato il teorema di Talete con la formula del triangolo, e il Capitolo 7 l'ha usata nelle dimostrazioni di Euclide e Garfield. Entrambi promettevano che qui avremmo dimostrato la formula dagli assiomi dell'area, senza usare i loro risultati. Mantieni la promessa in classe. Le dimostrazioni della @sec:ara-formulas usano solo i Capitoli 1-5, e la @sec:ara-same-base usa solo quelle dimostrazioni. Dopo, i triangoli simili e il teorema di Pitagora si possono di nuovo usare liberamente. Le Sezioni 1 e 2 richiedono una lezione ciascuna. Le Sezioni 3 e 4 stanno in una lezione, e così la Sezione 5. La @sec:ara-bolyai è per le classi più preparate: il passo da un triangolo a un rettangolo è una buona lezione di carta piegata per tutti, e il resto della dimostrazione si può raccontare invece che scrivere.
:::
