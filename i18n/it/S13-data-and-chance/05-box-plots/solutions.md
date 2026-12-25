---
title: Soluzioni
source: content/S13-data-and-chance/05-box-plots/solutions.md
source_hash: "90fdbc86"
translator: agent
reviewed_by: ""
---

::: answer chk:box-five
1. In ordine: 1, 3, 5, 7, 8, 9, 12. La mediana è 7, la metà inferiore 1, 3, 5 dà $Q_1 = 3$, e la metà superiore 8, 9, 12 dà $Q_3 = 9$. La sintesi a cinque numeri è 1, 3, 7, 9, 12.
2. La mediana è $(7 + 9) \div 2 = 8$. La metà inferiore 4, 6, 6, 7 dà $Q_1 = 6$, e la metà superiore 9, 10, 11, 15 dà $Q_3 = (10 + 11) \div 2 = 10.5$. La sintesi a cinque numeri è 4, 6, 8, 10.5, 15.
3. Ogni lunghezza è moltiplicata per 10, quindi per la @prop:box-scale la sintesi a cinque numeri è 120, 150, 180, 220, 300 mm.
4. Il campo di variazione è $20 - 3 = 17$, e lo scarto interquartile è $14 - 8 = 6$.
:::

::: answer chk:box-plots
1. La sintesi a cinque numeri è 12, 20, 26, 35, 50. Lo scarto interquartile è $35 - 20 = 15$.
2. Circa un quarto dei valori va da 12 a 20, e circa tre quarti vanno da 20 a 50.
3. No. Ogni baffo contiene circa un quarto dei valori. I valori nel baffo destro sono più dispersi.
4. No. Nella @fig:box-same, nessun valore dei dati A si ripete più di un altro, mentre i dati B hanno due mode, 2 e 8. Eppure i diagrammi a scatola sono uguali.
:::

::: answer chk:box-outliers
1. Lo scarto interquartile è 6, e $1.5 \times 6 = 9$. Le soglie sono $10 - 9 = 1$ e $16 + 9 = 25$.
2. I valori 0 e 30. I valori 3 e 24 sono dentro le soglie.
3. La mediana è 6.5, $Q_1 = 5.5$ e $Q_3 = 8.5$. Lo scarto interquartile è 3, e le soglie sono 1 e 13. Il valore 30 è un valore anomalo, e il baffo destro si ferma a 9.
4. Allora $Q_1 = Q_3$, e tutte e due le soglie sono uguali a questo numero. Ogni valore diverso è un valore anomalo.
:::

::: answer chk:box-compare
1. Il gruppo Q ha la mediana maggiore, 22 contro 18. Il gruppo Q ha anche lo scarto interquartile maggiore, $26 - 15 = 11$ contro $21 - 14 = 7$.
2. La mediana di Q, 22, è maggiore di $Q_3$ di P, 21. Quindi almeno metà dei valori di Q è maggiore di 21.
3. Su due scale diverse, lo stesso punto sulla pagina corrisponde a valori diversi, quindi l'occhio confronta le cose sbagliate.
4. Per esempio: «I due gruppi hanno la stessa mediana, ma i valori del secondo gruppo sono più dispersi.»
:::

::: solution exr:box-five-odd
In ordine: 9, 11, 13, 14, 17, 19, 20, 22, 25. La mediana è il quinto valore, 17. La metà inferiore 9, 11, 13, 14 dà $Q_1 = (11 + 13) \div 2 = 12$. La metà superiore 19, 20, 22, 25 dà $Q_3 = (20 + 22) \div 2 = 21$. La sintesi a cinque numeri è 9, 12, 17, 21, 25.
:::

::: solution exr:box-five-even
In ordine: 26, 28, 29, 30, 31, 33, 35, 38, 40, 45. La mediana è $(31 + 33) \div 2 = 32$. La metà inferiore 26, 28, 29, 30, 31 dà $Q_1 = 29$, e la metà superiore 33, 35, 38, 40, 45 dà $Q_3 = 38$. La sintesi a cinque numeri è 26, 29, 32, 38, 45.
:::

::: solution exr:box-draw-one
Disegna una scala da 5 a 30 con passi uguali. Sopra di essa, disegna una scatola da 12 a 21 con una linea al suo interno a 17. Disegna un baffo da 9 a 12 e un baffo da 21 a 25. Il baffo destro è un po' più lungo di quello sinistro.
:::

::: solution exr:box-read
La sintesi a cinque numeri è 4, 9, 11, 15, 24. Il campo di variazione è $24 - 4 = 20$, e lo scarto interquartile è $15 - 9 = 6$.
:::

::: solution exr:box-fences-find
Lo scarto interquartile è 8, e $1.5 \times 8 = 12$. Le soglie sono $20 - 12 = 8$ e $28 + 12 = 40$. I valori anomali sarebbero 6, sotto 8, e 41, sopra 40. I valori 9 e 39 sono dentro le soglie.
:::

::: solution exr:box-grams
Un grammo è 0.001 kg, quindi ogni numero è moltiplicato per 0.001, per la @prop:box-scale. La sintesi a cinque numeri è 0.15, 0.18, 0.2, 0.23, 0.26 kg.
:::

::: solution exr:box-true-false
1. Vero. La scatola va da $Q_1$ a $Q_3$, e circa metà dei valori è compresa tra i quartili.
2. Falso. Ogni baffo contiene circa un quarto dei valori. Un baffo più lungo ha valori più dispersi.
3. Falso. La linea è sulla mediana.
:::

::: solution exr:box-outliers-data
In ordine: 2, 12, 15, 16, 17, 18, 18, 19, 20, 21, 35. La mediana è il sesto valore, 18. La metà inferiore 2, 12, 15, 16, 17 dà $Q_1 = 15$, e la metà superiore 18, 19, 20, 21, 35 dà $Q_3 = 20$. La sintesi a cinque numeri è 2, 15, 18, 20, 35.

Lo scarto interquartile è 5, e $1.5 \times 5 = 7.5$. Le soglie sono $15 - 7.5 = 7.5$ e $20 + 7.5 = 27.5$. Quindi 2 e 35 sono valori anomali.

Nel diagramma a scatola, la scatola va da 15 a 20 con la mediana a 18. Il baffo sinistro va da 12 a 15, e quello destro da 20 a 21. I valori 2 e 35 sono punti separati.
:::

::: solution exr:box-make-two
Per esempio 1, 3, 5, 5, 6, 7, 7, 9, 12 e 1, 4, 4, 4, 6, 8, 8, 8, 12. In entrambi, la mediana è il quinto valore, 6. Le metà inferiori 1, 3, 5, 5 e 1, 4, 4, 4 hanno entrambe mediana 4, e le metà superiori 7, 7, 9, 12 e 8, 8, 8, 12 hanno entrambe mediana 8.
:::

::: solution exr:box-typo
Con 25 al posto di 35, i dati in ordine sono 2, 12, 15, 16, 17, 18, 18, 19, 20, 21, 25. La mediana e i quartili restano 18, 15 e 20. Cambia solo il valore massimo, da 35 a 25. Le soglie restano 7.5 e 27.5, quindi 25 non è un valore anomalo, mentre 2 lo è ancora. Nel diagramma a scatola, il baffo destro ora va da 20 a 25, e non c'è un punto a destra.
:::

::: solution exr:box-tests
La mediana di 8A, 61, è un po' maggiore della mediana di 8B, 58. I voti di 8A sono molto più dispersi: il suo scarto interquartile è 18 contro 7, e il suo campo di variazione è 53 contro 37. La scatola di 8B, da 55 a 62, è dentro la scatola di 8A, da 52 a 70, quindi le metà centrali si sovrappongono molto.
:::

::: solution exr:box-plants
1. Con il fertilizzante, la mediana è 28, $Q_1 = (22 + 25) \div 2 = 23.5$ e $Q_3 = (31 + 33) \div 2 = 32$. La sintesi a cinque numeri è 18, 23.5, 28, 32, 35. Lo scarto interquartile è 8.5, e $1.5 \times 8.5 = 12.75$, quindi le soglie sono 10.75 e 44.75. Non ci sono valori anomali.

    Senza fertilizzante, la mediana è 20, $Q_1 = (15 + 17) \div 2 = 16$ e $Q_3 = (24 + 25) \div 2 = 24.5$. La sintesi a cinque numeri è 12, 16, 20, 24.5, 40. Lo scarto interquartile è 8.5, quindi le soglie sono 3.25 e 37.25. Il valore 40 è un valore anomalo.
2. Disegna entrambi i diagrammi a scatola sopra una scala da 10 a 40. Per le piante senza fertilizzante, il baffo destro si ferma a 25, e 40 è un punto separato.
3. La mediana delle piante con fertilizzante, 28, è maggiore di $Q_3$ delle piante senza fertilizzante, 24.5. Quindi almeno metà delle piante con fertilizzante è più alta di 24.5 cm. Infatti lo sono 7 su 9, e senza fertilizzante solo 2.
:::

::: solution exr:box-count
Ogni parte contiene circa un quarto dei 40 alunni, quindi circa 10 alunni. Circa 10 alunni hanno impiegato più di 12 minuti, e circa 10 hanno impiegato da 10 a 12 minuti. Circa tre quarti, 30 alunni, hanno impiegato più di 7 minuti.
:::

::: solution exr:box-shape
Il baffo sinistro e la scatola sono corti, e il baffo destro, da 12 a 30, è lungo. I dati sono asimmetrici a destra: la maggior parte dei valori è piccola, e alcuni valori grandi sono molto dispersi. Come nel Capitolo 3, i valori grandi tirano verso l'alto la media, quindi ci aspettiamo che la media sia maggiore della mediana.
:::

::: solution exr:box-cities
Entrambe le città hanno mediana 25 gradi. Nella città X, lo scarto interquartile è $27 - 22 = 5$ e il campo di variazione è $31 - 18 = 13$. Nella città Y, sono $30 - 19 = 11$ e $38 - 10 = 28$. Le temperature della città X cambiano molto meno, quindi Leo preferirebbe vivere nella città X.
:::

::: solution exr:box-iqr-zero
La metà inferiore 5, 5, 5, 5 dà $Q_1 = 5$, la mediana è 5, e la metà superiore 5, 5, 5, 9 dà $Q_3 = 5$. La sintesi a cinque numeri è 5, 5, 5, 5, 9. Lo scarto interquartile è 0, quindi entrambe le soglie sono 5, e il valore 9 è un valore anomalo. In un certo senso la risposta è giusta: 9 è l'unico valore diverso dagli altri. Ma la regola segnalerebbe anche 6. Quando la metà centrale non ha alcuna dispersione, la regola non è una buona guida.
:::

::: solution exr:box-metres
Un centimetro è 0.01 m, quindi per la @prop:box-scale ogni numero è moltiplicato per 0.01. La sintesi a cinque numeri è 1.28, 1.42, 1.52, 1.63, 1.82 m. Le soglie di 7A in centimetri sono 110.5 e 194.5, quindi in metri sono 1.105 e 1.945. Nessun salto è un valore anomalo, in metri o in centimetri, come dice la @prop:box-units.
:::

::: hint exr:box-five-unique
Chiama i valori in ordine $a, b, c, d, e$. Quali di essi sono i cinque numeri, o come li trovi?
:::

::: solution exr:box-five-unique
Siano i valori in ordine $a, b, c, d, e$. Il valore minimo è $a = 2$, il massimo è $e = 12$, e la mediana è il terzo valore, $c = 7$. La metà inferiore è $a, b$, quindi $Q_1 = (2 + b) \div 2 = 4$, e $b = 6$. La metà superiore è $d, e$, quindi $Q_3 = (d + 12) \div 2 = 10$, e $d = 8$. Quindi i dati devono essere 2, 6, 7, 8, 12. Con 5 valori, i cinque numeri fissano ogni valore, quindi due insiemi di dati diversi con 5 valori non hanno mai lo stesso diagramma a scatola. La dimostrazione della @prop:box-same-plot richiede più valori.
:::

::: hint exr:box-half-inside
Il quartile inferiore è la mediana della metà inferiore. Quanti valori della metà inferiore sono almeno $Q_1$? Usa la dimostrazione della @prop:box-median-above.
:::

::: solution exr:box-half-inside
La metà inferiore e la metà superiore abbiano $h$ valori ciascuna. Come nella dimostrazione della @prop:box-median-above, almeno metà dei valori della metà inferiore, quindi almeno $\dfrac{h}{2}$ valori, è maggiore o uguale alla sua mediana $Q_1$. Questi valori sono anche al massimo la mediana dei dati, che è al massimo $Q_3$. Allo stesso modo, almeno $\dfrac{h}{2}$ valori della metà superiore sono al massimo $Q_3$, e sono almeno la mediana, quindi almeno $Q_1$. Insieme, almeno $h$ valori vanno da $Q_1$ a $Q_3$.

Quando il numero di valori $n$ è pari, $h = \dfrac{n}{2}$, cioè metà dei valori. Quando $n$ è dispari, $h = \dfrac{n - 1}{2}$, e la mediana stessa si trova anch'essa tra $Q_1$ e $Q_3$. Allora almeno $\dfrac{n + 1}{2}$ valori si trovano lì, più della metà.

Un valore da $Q_1$ a $Q_3$ non è mai un valore anomalo, perché la soglia inferiore è al massimo $Q_1$ e la soglia superiore è almeno $Q_3$. Quindi almeno metà dei valori non è anomala, e al massimo metà può esserlo.
:::

::: hint exr:box-mean-outside
Prendi molti valori uguali e un valore lontano.
:::

::: solution exr:box-mean-outside
Prendi 1, 1, 1, 1, 1, 1, 1, 100. La metà superiore è 1, 1, 1, 100, quindi $Q_3 = 1$, e tutta la scatola è a 1. La media è $107 \div 8$, circa 13.4, che è maggiore di $Q_3$. Un solo valore grande trascina la media molto a destra della scatola.

La mediana non può mai stare fuori dalla scatola. Come nel Capitolo 4, $Q_1 \leq$ la mediana $\leq Q_3$.
:::
