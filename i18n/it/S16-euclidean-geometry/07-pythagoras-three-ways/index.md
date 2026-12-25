---
title: Il teorema di Pitagora dimostrato in tre modi
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/index.md
source_hash: "04f15634"
translator: agent
reviewed_by: ""
---

Prendi una corda e fai 12 nodi alla stessa distanza, in modo che, chiusa ad anello, abbia 12 pezzi uguali. Tienila per tre nodi in modo che i lati del triangolo abbiano 3, 4 e 5 pezzi, e tendila (@fig:pyt-opening). L'angolo tra i lati 3 e 4 è un angolo retto. Gli edili usano lo stesso trucco ancora oggi con un metro a nastro. Segnano 3 m lungo una parete e 4 m lungo l'altra, e le pareti formano un angolo retto quando i due segni distano 5 m. Perché funziona? E perché funziona con 3, 4 e 5, e non con 4, 5 e 6?

::: figure fig:pyt-opening {fig=s16-pyt-opening width=0.6}
Un anello di corda con 12 pezzi uguali, teso su tre nodi a formare un triangolo con lati 3, 4 e 5. L'angolo tra i lati 3 e 4 è un angolo retto.
:::

La risposta è il teorema di Pitagora e il suo inverso. In S12, Capitolo 9, hai incontrato il teorema: in un triangolo rettangolo, il quadrato dell'ipotenusa è uguale alla somma dei quadrati dei due cateti. Lì lo hai verificato con quadrati di carta e hai visto una dimostrazione. In questo capitolo lo dimostriamo a partire dai nostri assiomi, in tre modi. Il primo usa i triangoli simili del Capitolo 6. Il secondo è la dimostrazione di Euclide con quadrati e aree. Il terzo, di un americano che poi divenne presidente, usa un trapezio. Poi il capitolo dimostra l'inverso, che spiega la corda, e applica il teorema alle distanze, ad alcuni triangoli speciali e ai triangoli con i lati interi.

Perché dimostrare un teorema tre volte? Ogni dimostrazione mostra un motivo diverso per il fatto, e ciascuna usa una parte diversa della teoria. Una dimostrazione con i triangoli simili mostra che il teorema è un fatto sulle proporzioni. Una dimostrazione con le aree mostra che è un fatto sui pezzi del piano. E le tre dimostrazioni portano a sviluppi diversi nei capitoli successivi.

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare il teorema di Pitagora con i triangoli simili, e usare le relazioni tra i lati, l'altezza e le parti dell'ipotenusa di un triangolo rettangolo;
2. seguire la dimostrazione di Euclide con i quadrati e quella di Garfield con un trapezio, e dire quali fatti sulle aree ciascuna usa;
3. dimostrare l'inverso del teorema, e stabilire dai tre lati se un triangolo è acutangolo, rettangolo o ottusangolo;
4. trovare la distanza tra due punti a partire dalle loro coordinate;
5. trovare i lati dei triangoli con angoli $45^\circ$, $45^\circ$, $90^\circ$ e $30^\circ$, $60^\circ$, $90^\circ$, e costruire terne pitagoriche con la formula di Euclide.

## Che cosa ti serve

Da questo libro ti servono i criteri di congruenza LAL e LLL (@def:cgr-axiom-sas e @thm:cgr-sss), la somma degli angoli di un triangolo (@thm:pll-angle-sum) e i suoi corollari (@cor:pll-angle-facts). Ti servono anche i fatti sui triangoli equilateri (@cor:iso-equilateral), le proprietà del parallelogramma (@thm:pgm-properties) e il criterio AA per i triangoli simili (@thm:smr-aa). Da S7, Capitolo 7, ti servono le aree di un rettangolo, di un triangolo e di un trapezio. Da S10, Capitolo 11, ti servono i punti con le coordinate, e da S12, Capitoli 7-9, le radici quadrate e il teorema di Pitagora come fatto già noto.

::: note {for=teachers}
Le tre dimostrazioni si basano su parti diverse della teoria. La dimostrazione nella @sec:pyt-similar usa il criterio AA del Capitolo 6 e non ha bisogno di aree, se non nella dimostrazione del teorema di Talete. La dimostrazione di Euclide nella @sec:pyt-euclid e quella di Garfield nella @sec:pyt-garfield usano le formule delle aree di S7, Capitolo 7. Il Capitolo 10 dimostra quelle formule a partire dagli assiomi delle aree, e le sue dimostrazioni non usano questo capitolo, quindi non c'è un circolo vizioso. Dillo in classe: gli studenti devono vedere che una dimostrazione vale quanto i fatti che cita. L'inverso nella @sec:pyt-converse è il teorema dietro la corda della pagina iniziale, ed è una buona occasione per richiamare il @pit:prf-converse-used. Le Sezioni 1 e 4 richiedono una lezione ciascuna. Le Sezioni 2 e 3 stanno in una lezione, se gli studenti costruiscono prima la figura della dimostrazione di Euclide con riga e squadretta. Le Sezioni 5 e 6 stanno in una lezione.
:::
