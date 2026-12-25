---
title: Dati e componenti principali
source: content/A1-linear-algebra/14-data-pca/index.md
source_hash: "6156a7a8"
translator: agent
reviewed_by: ""
---

All'inizio degli anni Trenta il botanico Edgar Anderson misurò 150 fiori di iris di tre specie [@anderson1935]. Per ogni fiore annotò quattro lunghezze in centimetri: la lunghezza e la larghezza di un sepalo, e la lunghezza e la larghezza di un petalo. Il risultato è una tabella con 150 righe e 4 colonne, una matrice $150 \times 4$. La @fig:pca-opening rappresenta due delle sue colonne, una in funzione dell'altra. La nuvola di punti è allungata e stretta, ed è inclinata.

::: figure fig:pca-opening {fig=a1-pca-opening width=0.8}
I 150 fiori di iris di Anderson, con la lunghezza del petalo sull'asse orizzontale e la lunghezza del sepalo sull'asse verticale, entrambi in cm. La freccia colorata è la prima direzione principale e la freccia nera la seconda, disegnate a partire dalla media; ciascuna ha la lunghezza di due deviazioni standard dei dati lungo di essa. L'ellisse è l'insieme dei punti a due deviazioni standard dalla media.
:::

Due numeri descrivono l'asse lungo di una simile nuvola: una direzione e la dispersione dei punti lungo di essa. Una seconda direzione, perpendicolare alla prima, descrive l'asse corto. Questo capitolo trova tali direzioni per una nuvola in un numero qualsiasi di dimensioni. Sono gli autovettori di una matrice simmetrica costruita a partire dai dati, la matrice di covarianza, quindi vale il teorema spettrale del Capitolo 12. Sono anche i vettori singolari destri della matrice dei dati, quindi la SVD del Capitolo 13 li calcola. Il metodo si chiama analisi delle componenti principali, o PCA.

La PCA risponde a tre domande su una tabella di numeri. Quali combinazioni delle colonne variano di più? Quanti numeri per ogni riga servono per conservare la maggior parte delle informazioni? Quale retta, piano o sottospazio è più vicino alle righe? Le tre domande hanno una sola risposta, e il teorema di Eckart-Young del Capitolo 13 la dimostra. Alla fine del capitolo applichiamo la PCA a tutte e quattro le colonne della tabella iris, in Go, ed esaminiamo i casi in cui la PCA dà un'idea sbagliata.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere un insieme di dati come matrice, centrarlo e standardizzarlo;
- calcolare la matrice di covarianza campionaria e spiegare perché è semidefinita positiva;
- trovare le direzioni principali, le varianze lungo di esse e i punteggi, a mano per due o tre caratteristiche;
- calcolare la PCA dalla SVD dei dati centrati, e dire perché è meglio di un programma sugli autovalori applicato alla matrice di covarianza;
- dimostrare che le prime $k$ direzioni principali generano il sottospazio più vicino ai dati, e confrontare la retta migliore con la retta di regressione;
- eseguire la PCA in Go sui dati iris, leggere il risultato e riconoscere i dati in cui la PCA inganna.

## Prerequisiti

Ti servono la [[transpose|transpose]], il [[trace|traccia]] e il [[rank-of-matrix|rango]], e dal Capitolo 10 la [[orthogonal-projection|proiezione ortogonale]] con la sua proprietà di migliore approssimazione. Dal Capitolo 11 ti serve la [[regression-line|retta di regressione]]. Il Capitolo 12 dà il [[spectral-decomposition|teorema spettrale]], le matrici [[positive-semidefinite|semidefinite positive]] e il [[rayleigh-quotient|quoziente di Rayleigh]]. Il Capitolo 13 dà la [[svd|decomposizione ai valori singolari]] e il teorema di Eckart-Young sulla [[frobenius-norm|norma di Frobenius]] dell'errore di una matrice di rango inferiore. I programmi in Go usano il pacchetto del Capitolo 13.
