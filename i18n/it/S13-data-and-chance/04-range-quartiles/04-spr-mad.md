---
title: La distanza media dalla media
source: content/S13-data-and-chance/04-range-quartiles/04-spr-mad.md
source_hash: "84858b7f"
translator: agent
reviewed_by: ""
---

Il campo di variazione usa due valori e lo scarto interquartile usa la metà centrale. Mai vuole un indice di dispersione che usi ogni valore. La sua idea è di misurare quanto ogni valore è lontano dalla media e di fare la media di queste distanze. La @fig:spr-mad mostra le distanze per due gruppi piccoli con la stessa media, 6.

::: figure fig:spr-mad {fig=s13-spr-mad width=1}
La distanza di ogni valore dalla media 6. Il gruppo A ha le distanze 2, 1, 0, 1, 2 e la loro media è 1.2. Il gruppo B ha le distanze 4, 3, 0, 3, 4 e la loro media è 2.8.
:::

## Distanze dalla media

::: definition def:spr-mad (Scarto medio assoluto) {lean="none: the school name for the mean of the distances of the data values from their mean"}
La distanza di un valore $x$ dalla media $m$ è $x - m$ quando $x \geq m$, e $m - x$ quando $x < m$. Lo **scarto medio assoluto** di dati quantitativi è la media delle distanze di tutti i valori dalla media dei dati.
:::

Una distanza non è mai negativa. La parola «assoluto» dice che ignoriamo il segno: un valore 3 sotto la media e un valore 3 sopra di essa sono entrambi alla distanza 3.

::: example ex:spr-mad-buses (Le linee di autobus)
Calcola lo scarto medio assoluto dei ritardi della linea A e della linea B.

Passo 1. Entrambe le medie sono 6.

Passo 2. Linea A: 5, 5, 6, 6, 6, 6, 6, 7, 7. Le distanze sono 1, 1, 0, 0, 0, 0, 0, 1, 1. La loro somma è 4 e la loro media è $4 \div 9 \approx 0.44$ minuti.

Passo 3. Linea B: 1, 2, 4, 5, 6, 8, 8, 10, 10. Le distanze sono 5, 4, 2, 1, 0, 2, 2, 4, 4. La loro somma è 24 e la loro media è $24 \div 9 \approx 2.67$ minuti.

Passo 4. In media, un autobus della linea A si scosta meno di mezzo minuto dal suo ritardo medio, e un autobus della linea B più di 2.5 minuti.
:::

::: example ex:spr-not-signed (Un controesempio: differenze con i loro segni)
Sam prende le differenze $x - m$ con i loro segni. Per il gruppo A sono $-2, -1, 0, 1, 2$ e la loro media è 0. Per il gruppo B sono $-4, -3, 0, 3, 4$ e anche la loro media è 0. Questo non è un indice di dispersione. Come abbiamo imparato in S8, i valori sopra la media bilanciano quelli sotto, quindi la somma di queste differenze è sempre 0.
:::

::: proposition prop:spr-mad-zero (Quando lo scarto medio assoluto è 0)
Lo scarto medio assoluto non è mai negativo e non è mai maggiore del campo di variazione. È 0 esattamente quando tutti i dati sono uguali.
:::

::: proof
Ogni distanza è 0 o positiva, quindi la loro media è 0 o positiva. La media si trova tra il valore minore e il valore maggiore, quindi la distanza da qualsiasi valore alla media è al massimo il campo di variazione. La media di numeri che sono tutti al massimo il campo di variazione è al massimo il campo di variazione.

Se tutti i valori sono uguali ad $a$, la media è $a$, ogni distanza è 0 e anche la loro media è 0. Viceversa, se la media delle distanze è 0, la loro somma è 0. Una somma di numeri che sono 0 o positivi è 0 solo quando ognuno di essi è 0. Quindi ogni valore è alla distanza 0 dalla media e tutti i valori sono uguali alla media.
:::

## Quale indice di dispersione?

- Il campo di variazione è veloce e mostra l'ampiezza totale dei dati. Un valore anomalo può cambiarlo molto.
- Lo scarto interquartile va con la mediana. Descrive la metà centrale e resiste ai valori anomali, quindi è adatto a dati asimmetrici.
- Lo scarto medio assoluto va con la media. Usa ogni valore, quindi è adatto a dati senza valori anomali.

Nei volumi successivi incontrerai la deviazione standard, che va anch'essa con la media: eleva al quadrato le differenze invece di ignorarne il segno.

::: pitfall pit:spr-mad-median (Distanze dal centro sbagliato)
Minh calcola le distanze dalla mediana invece che dalla media. Per dati simmetrici i due centri coincidono e anche le risposte coincidono. Per dati asimmetrici non è così. Lo scarto medio assoluto misura le distanze dalla media.
:::

::: check chk:spr-mad
1. Calcola lo scarto medio assoluto di 3, 5, 7, 9, 11.
2. Calcola lo scarto medio assoluto di 10, 10, 10, 10.
3. Due gruppi hanno scarti medi assoluti 1.5 e 4. Quale gruppo ha valori più vicini alla sua media?
4. Perché non usiamo la media delle differenze $x - m$ con i loro segni?
:::
