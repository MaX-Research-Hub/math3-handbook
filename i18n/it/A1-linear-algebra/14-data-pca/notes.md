---
title: Note
source: content/A1-linear-algebra/14-data-pca/notes.md
source_hash: "e8c78876"
translator: agent
reviewed_by: ""
---

## Storia

Karl Pearson pose il problema della @sec:best-subspace nel 1901, in un articolo sulle rette e i piani che meglio approssimano punti nello spazio [@pearson1901]. Voleva una retta che trattasse tutte le coordinate allo stesso modo, a differenza delle rette di regressione del suo tempo. La trovò attraverso gli assi dell'ellissoide costruito dai secondi momenti dei punti. Trent'anni dopo Harold Hotelling, che lavorava sui punteggi dei test scolastici, chiese le combinazioni di molte variabili che contengono la maggior parte della loro varianza [@hotelling1933]. Le chiamò componenti principali, lavorò con la matrice di correlazione e diede un metodo iterativo per calcolarle, vicino al metodo delle potenze della @sec:power-method. I due problemi, il sottospazio più vicino e la varianza massima, hanno una sola risposta, come mostra l'@eq:pca-distance.

Nel 1936, nel primo volume della rivista Psychometrika, Carl Eckart e Gale Young dimostrarono che la SVD troncata è la migliore approssimazione di rango inferiore [@eckart1936]. Il loro obiettivo era lo stesso di Hotelling: spiegare una tabella di punteggi dei test con pochi fattori. Nello stesso anno Fisher pubblicò le misure degli iris di Edgar Anderson [@anderson1935] in un articolo sull'analisi discriminante [@fisher1936]. Lì non usò le componenti principali; usò le etichette delle specie per trovare la combinazione che separa meglio. La tabella divenne uno dei insiemi di dati più usati in statistica e nell'apprendimento automatico, e i piccoli errori che si sono infiltrati nelle sue copie elettroniche sono documentati in [@bezdek1999].

La PCA si diffuse con il computer. Dagli anni Settanta la SVD dei dati centrati, calcolata in modo stabile, è diventata la strada standard. Nel 1991 Matthew Turk e Alex Pentland applicarono la PCA a immagini di volti, con una caratteristica per ogni pixel, e usarono i primi punteggi per riconoscere le persone [@turk1991]. Le loro direzioni principali, disegnate come immagini, sono gli «autovolti» (*eigenfaces*) dell'@exr:pca-eigenfaces.

## Dove porta questo capitolo

La statistica della PCA appartiene ai volumi sulla probabilità e sulla statistica. Lì i dati sono un campione da un vettore casuale, $S$ stima la sua matrice di covarianza, e la domanda diventa quanto le direzioni calcolate siano lontane da quelle vere. Il fattore $1/(N - 1)$ della @def:sample-covariance trova lì la sua spiegazione.

Il volume sull'algebra lineare numerica tratta la SVD di grandi matrici di dati. Presenta il metodo di Golub e Kahan, metodi per matrici sparse e i metodi randomizzati del Capitolo 13 che calcolano solo le prime $k$ direzioni. Molti metodi dell'apprendimento automatico partono dalla PCA, o ne modificano una parte. La PCA con nucleo (kernel) sostituisce i prodotti scalari dei campioni con un'altra funzione, e così trova parte della struttura curva della @fig:pca-fails. La PCA robusta separa i dati in una matrice di rango basso e pochi errori grandi, per difendersi dai valori anomali della stessa figura. L'analisi fattoriale, una parente venuta dalla psicologia, aggiunge un errore separato a ogni caratteristica.

## Altri libri

La monografia standard è Jolliffe [@jolliffe2002]. I suoi primi capitoli danno le proprietà delle componenti principali, e i capitoli successivi trattano la scelta di $k$, i valori anomali e molte applicazioni. Jolliffe e Cadima hanno scritto una breve rassegna che si legge liberamente [@jolliffe2016]. Strang presenta la PCA e la SVD insieme, con l'algebra lineare della scienza dei dati intorno a esse [@strang2019].
