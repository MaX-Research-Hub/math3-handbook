---
title: Soluzioni
source: content/S13-data-and-chance/04-range-quartiles/solutions.md
source_hash: "6d9b14c1"
translator: agent
reviewed_by: ""
---

::: answer chk:spr-range
1. Il valore massimo è 19 e quello minimo è 3, quindi il campo di variazione è $19 - 3 = 16$.
2. Il valore massimo è uguale al valore minimo, quindi tutti i valori sono uguali.
3. Ogni massa aumenta di 1 kg, quindi per la @prop:spr-range-shift il campo di variazione resta 4 kg.
4. Per esempio 1, 4, 7 e 2, 3, 3, 5, 6, 8.
:::

::: answer chk:spr-quartiles
1. Ci sono 8 valori, quindi la mediana è $(10 + 12) \div 2 = 11$. La metà inferiore è 4, 7, 8, 10, quindi $Q_1 = (7 + 8) \div 2 = 7.5$. La metà superiore è 12, 15, 16, 19, quindi $Q_3 = (15 + 16) \div 2 = 15.5$.
2. Ci sono 9 valori, quindi la mediana è il quinto valore, cioè 6. La metà inferiore è 2, 3, 3, 5, quindi $Q_1 = 3$. La metà superiore è 8, 9, 11, 14, quindi $Q_3 = (9 + 11) \div 2 = 10$.
3. Sì. I dati 1, 1, 1, 1, 5 hanno mediana 1, e la metà inferiore 1, 1 ha mediana 1.
4. Circa metà dei dati.
:::

::: answer chk:spr-iqr
1. Dalla prima domanda dell'ultima verifica, $Q_1 = 7.5$ e $Q_3 = 15.5$, quindi lo scarto interquartile è $15.5 - 7.5 = 8$.
2. $Q_3 = 35 + 18 = 53$.
3. Il campo di variazione passa da 8 a 48. I quartili restano 3 e 9, quindi lo scarto interquartile resta 6.
4. Per la @prop:spr-order, $Q_1$ è almeno il valore minimo e $Q_3$ è al massimo il valore massimo.
:::

::: answer chk:spr-mad
1. La media è 7. Le distanze sono 4, 2, 0, 2, 4, con somma 12. Lo scarto medio assoluto è $12 \div 5 = 2.4$.
2. La media è 10, e tutte le distanze sono 0, quindi lo scarto medio assoluto è 0.
3. Il gruppo con 1.5. In media, i suoi valori si trovano a 1.5 dalla media.
4. Le differenze con segno danno sempre somma 0, quindi la loro media è sempre 0. Non ci dicono nulla sulla dispersione.
:::

::: solution exr:spr-range-find
Il valore massimo è 52 e quello minimo è 18. Il campo di variazione è $52 - 18 = 34$.
:::

::: solution exr:spr-quart-odd
Ci sono 7 valori, quindi la mediana è il quarto valore, cioè 6. La metà inferiore è 1, 3, 4, quindi $Q_1 = 3$. La metà superiore è 7, 9, 12, quindi $Q_3 = 9$. Lo scarto interquartile è $9 - 3 = 6$.
:::

::: solution exr:spr-quart-even
Ci sono 8 valori, quindi la mediana è $(12 + 14) \div 2 = 13$. La metà inferiore è 5, 8, 9, 12, quindi $Q_1 = (8 + 9) \div 2 = 8.5$. La metà superiore è 14, 15, 18, 21, quindi $Q_3 = (15 + 18) \div 2 = 16.5$. Lo scarto interquartile è $16.5 - 8.5 = 8$.
:::

::: solution exr:spr-unsorted
In ordine: 3, 4, 6, 8, 9, 11, 12, 15, 17, 20. Il campo di variazione è $20 - 3 = 17$. La mediana è $(9 + 11) \div 2 = 10$. La metà inferiore è 3, 4, 6, 8, 9, quindi $Q_1 = 6$. La metà superiore è 11, 12, 15, 17, 20, quindi $Q_3 = 15$.
:::

::: solution exr:spr-mad-small
La somma è 35, quindi la media è 7. Le distanze da 7 sono 4, 2, 1, 2, 5, con somma 14. Lo scarto medio assoluto è $14 \div 5 = 2.8$.
:::

::: solution exr:spr-bonus
1. Aggiungere 5 a ogni voto sposta ogni valore di 5, quindi per la @prop:spr-range-shift il campo di variazione resta 35. Anche i quartili si spostano di 5, quindi lo scarto interquartile resta 14.
2. Raddoppiare ogni voto raddoppia la distanza tra due qualsiasi voti. Il nuovo campo di variazione è $2 \times 35 = 70$, e il nuovo scarto interquartile è $2 \times 14 = 28$.
:::

::: solution exr:spr-which-more
Entrambe le somme sono 72, quindi entrambe le medie sono $72 \div 6 = 12$. Il campo di variazione del gruppo A è $14 - 10 = 4$, e quello del gruppo B è $18 - 6 = 12$. Il gruppo B ha dati più dispersi, anche se le medie sono uguali.
:::

::: solution exr:spr-make
Per esempio 2, 5, 7, 9, 12. La mediana è il terzo valore, cioè 7, e il campo di variazione è $12 - 2 = 10$.
:::

::: solution exr:spr-same-range
Per esempio 0, 10, 10, 10, 12, 12, 12, 20. Il campo di variazione è 20, $Q_1 = 10$ e $Q_3 = 12$, quindi lo scarto interquartile è 2.

Per esempio 0, 0, 0, 0, 20, 20, 20, 20. Il campo di variazione è 20, $Q_1 = 0$ e $Q_3 = 20$, quindi lo scarto interquartile è 20.
:::

::: solution exr:spr-table
Ci sono 20 alunni. Il numero 35 occupa i posti da 1 a 3, il 36 i posti da 4 a 7, il 37 i posti da 8 a 13, il 38 i posti da 14 a 18, e il 39 i posti 19 e 20.

Il campo di variazione è $39 - 35 = 4$. La mediana usa i posti 10 e 11, che contengono entrambi 37, quindi la mediana è 37.

La metà inferiore occupa i posti da 1 a 10. La sua mediana usa i posti 5 e 6, entrambi 36, quindi $Q_1 = 36$. La metà superiore occupa i posti da 11 a 20. La sua mediana usa i posti 15 e 16, entrambi 38, quindi $Q_3 = 38$. Lo scarto interquartile è $38 - 36 = 2$.
:::

::: solution exr:spr-outlier-effect
1. La somma è 148, quindi la media è $148 \div 8 = 18.5$. Il campo di variazione è $25 - 12 = 13$. La metà inferiore è 12, 15, 16, 18 con $Q_1 = 15.5$, e la metà superiore è 19, 21, 22, 25 con $Q_3 = 21.5$. Lo scarto interquartile è 6.
2. La somma ora è 184, quindi la media è 23. Il campo di variazione è $61 - 12 = 49$. I quartili restano 15.5 e 21.5, quindi lo scarto interquartile resta 6.
3. La media e il campo di variazione sono cambiati. Il valore massimo è aumentato di 36, quindi il campo di variazione è aumentato di 36, come dice la @prop:spr-iqr-resists. Ci sono 8 valori, almeno 6, quindi lo scarto interquartile non è cambiato. Come nel Capitolo 3, la media si sposta verso un valore anomalo: qui di $36 \div 8 = 4.5$.
:::

::: solution exr:spr-players
Kim: la somma è 50, quindi la media è 10. Le distanze sono 2, 0, 2, 0, 0, quindi lo scarto medio assoluto è $4 \div 5 = 0.8$.

Ben: la somma è 50, quindi la media è 10. Le distanze sono 8, 8, 4, 4, 0, quindi lo scarto medio assoluto è $24 \div 5 = 4.8$.

Le medie sono uguali, ma i punteggi di Kim restano molto più vicini alla sua media. Kim è la più regolare.
:::

::: solution exr:spr-five
1. Il campo di variazione è $48 - 12 = 36$, e lo scarto interquartile è $31 - 20 = 11$.
2. Circa metà dei dati si trova tra 20 e 31, e circa un quarto è sopra 31.
3. Sì. Il quarto superiore va da 31 a 48, un'ampiezza di 17. Il quarto inferiore va da 12 a 20, un'ampiezza di 8.
:::

::: solution exr:spr-fourth
Se il quarto pacco pesa più di 8 kg, il campo di variazione è la sua massa meno 3, quindi la sua massa è $3 + 9 = 12$ kg. Se la sua massa è tra 3 kg e 8 kg, il campo di variazione è $8 - 3 = 5$ kg, non 9 kg. Se pesa meno di 3 kg, il campo di variazione è 8 meno la sua massa, quindi peserebbe $8 - 9 = -1$ kg. Una massa non può essere negativa. Quindi il quarto pacco pesa 12 kg.
:::

::: solution exr:spr-mad-shift
Per 2, 4, 6, 8, 10, la media è 6 e le distanze sono 4, 2, 0, 2, 4. Lo scarto medio assoluto è $12 \div 5 = 2.4$.

Per 6, 8, 10, 12, 14, la media è 10 e le distanze sono 4, 2, 0, 2, 4. Lo scarto medio assoluto è di nuovo 2.4.

Aggiungere $k$ a ogni valore aggiunge $k$ alla media, come nel Capitolo 3. Ogni differenza $(x + k) - (m + k)$ è uguale a $x - m$, quindi ogni distanza resta la stessa, e lo stesso vale per la loro media.
:::

::: solution exr:spr-choose
1. Lo scarto interquartile. I prezzi delle case sono spesso asimmetrici, con pochi prezzi molto alti ben sopra gli altri, e lo scarto interquartile non ne è influenzato. Si abbina anche bene alla mediana.
2. Lo scarto medio assoluto. Misura le distanze dalla media e, senza valori anomali, usa tutti i voti allo stesso modo.
3. Il campo di variazione. La differenza tra la temperatura più alta e quella più bassa è facile da trovare e facile da capire.
:::

::: solution exr:spr-quarter
Ci sono 7 valori, quindi la mediana è 4 e la metà inferiore è 1, 2, 3. Quindi $Q_1 = 2$. Solo un valore, 1, è sotto 2, e questo è un settimo dei dati, non un quarto. Un quarto di 7 valori è 1.75 valori, che non è un numero intero. I quartili dividono i dati in quattro parti con circa lo stesso numero di valori, ma non sempre esattamente un quarto ciascuno.
:::

::: hint exr:spr-quartile-shift
Aggiungere $k$ non cambia l'ordine dei valori. Quali valori formano la metà inferiore?
:::

::: solution exr:spr-quartile-shift
Aggiungere $k$ a ogni valore mantiene gli stessi valori nello stesso ordine, quindi la metà inferiore è formata dagli stessi posti di prima, e lo stesso vale per la metà superiore. Ogni valore della metà inferiore è aumentato di $k$. La mediana di questi valori è quello centrale, oppure la media dei due centrali. In entrambi i casi aumenta anch'essa di $k$, come nel Capitolo 3. Quindi il nuovo quartile inferiore è $Q_1 + k$, e nello stesso modo il nuovo quartile superiore è $Q_3 + k$. Il nuovo scarto interquartile è $(Q_3 + k) - (Q_1 + k) = Q_3 - Q_1$, lo stesso di prima.
:::

::: hint exr:spr-small-n
Con 5 valori, quanti valori ha la metà superiore? Quali posti usa la sua mediana?
:::

::: solution exr:spr-small-n
Prendi 1, 2, 3, 4, 5. La metà superiore è 4, 5, quindi $Q_3 = 4.5$. Se il valore massimo diventa 15, la metà superiore è 4, 15, e $Q_3 = 9.5$. Il quartile superiore è cambiato.

Con 5 valori, la metà superiore ha solo 2 valori, e la sua mediana usa l'ultimo posto. Con 6 o più valori, la metà superiore ha almeno 3 valori. La sua mediana usa solo il suo posto centrale o i suoi posti centrali, e questi non sono mai l'ultimo posto. Quindi il valore massimo non viene mai usato, e $Q_3$ non cambia.
:::

::: hint exr:spr-two-values
Prima trova la media $m$. Poi trova la distanza da $a$ a $m$ e da $b$ a $m$.
:::

::: solution exr:spr-two-values
Ci sono $p + q$ valori con somma $p \times a + q \times b$, quindi la media è
$$
m = \frac{p \times a + q \times b}{p + q}.
$$
La media si trova tra $a$ e $b$. La distanza da $a$ a $m$ è $m - a = \dfrac{q \times (b - a)}{p + q}$, e la distanza da $m$ a $b$ è $b - m = \dfrac{p \times (b - a)}{p + q}$. La somma di tutte le distanze è $p \times (m - a) + q \times (b - m) = \dfrac{2 \times p \times q \times (b - a)}{p + q}$. Dividendo per il numero di valori $p + q$ si ottiene la formula.

Per $p + q = 10$ e $b - a = 1$, lo scarto medio assoluto è $\dfrac{2 \times p \times q}{100}$. I prodotti $p \times q$ per $p = 1, 2, 3, 4, 5$ sono 9, 16, 21, 24, 25, e per $p$ più grandi si ottengono di nuovo gli stessi prodotti. Quindi $p = 5$ lo rende massimo, con valore 0.5. I dati sono più dispersi possibile quando metà dei valori sta a ciascun estremo.
:::
