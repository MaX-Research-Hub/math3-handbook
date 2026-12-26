---
title: Note
source: content/A1-linear-algebra/13-svd/notes.md
source_hash: "e2a90be7"
translator: agent
reviewed_by: ""
---

## Storia

La decomposizione ai valori singolari fu scoperta due volte in due anni. Eugenio Beltrami, un geometra italiano, la pubblicò nel 1873 per matrici quadrate reali con valori singolari distinti, in un articolo sulle forme bilineari scritto per studenti [@beltrami1873]. Si chiese come scegliere cambi ortogonali di variabili in $\mathbf{x}$ e $\mathbf{y}$ che trasformassero la forma $\mathbf{y}^{\mathsf T}A\mathbf{x}$ in una somma $\sigma_1x_1y_1 + \dots + \sigma_nx_ny_n$, e trovò i $\sigma_i^2$ come radici di $\det(A^{\mathsf T}A - \lambda I)$, come abbiamo fatto noi. Camille Jordan giunse allo stesso risultato nel 1874 per un'altra via, vicina al massimo della @prop:ellipse, e trattò anche i valori ripetuti [@jordan1874]. Sylvester tornò sulla questione nel 1889, ed Erhard Schmidt nel 1907 la estese alle equazioni integrali, dove dà la migliore approssimazione del @thm:eckart-young [@schmidt1907]. Gilbert Stewart racconta questi inizi [@stewart1993].

Il nome valori singolari deriva dalla teoria delle equazioni integrali, e la decomposizione rimase nella matematica pura per mezzo secolo. Nel 1936 Carl Eckart e Gale Young, lavorando su dati di test psicologici, dimostrarono di nuovo che la somma troncata è la migliore approssimazione di rango inferiore [@eckart1936]. La pseudoinversa ha due padri: E. H. Moore la descrisse nel 1920 in un lungo articolo letto da poche persone, e Roger Penrose la riscoprì nel 1955 con le sue quattro equazioni [@penrose1955].

Per i computer la decomposizione divenne utile solo quando si poté calcolare in modo stabile. Magnus Hestenes propose il metodo di Jacobi unilaterale dell'@alg:svd-jacobi nel 1958 [@hestenes1958]. Gene Golub e William Kahan pubblicarono il metodo tramite matrici bidagonali nel 1965 [@golub1965]. Il programma di Golub e Christian Reinsch del 1970 è il capostipite dei programmi per la SVD di LAPACK e della maggior parte delle librerie. I metodi randomizzati alla fine della @sec:image-compression sono degli anni Duemila [@halko2011].

## Dove porta questo capitolo

Il Capitolo 14 applica la SVD a una tabella di dati. Quando le colonne della tabella sono centrate, i vettori singolari destri sono le componenti principali, e il @thm:eckart-young dice che generano il sottospazio migliore per i dati. Il volume C3 si basa sul numero di condizionamento e sulla SVD di questo capitolo: studia l'errore degli algoritmi in virgola mobile e i metodi di LAPACK. In statistica, la pseudoinversa dà la soluzione ai minimi quadrati di norma minima, e la SVD è il metodo standard per adattare un modello lineare le cui colonne sono quasi linearmente dipendenti. Nell'apprendimento automatico, l'approssimazione a basso rango compare nei sistemi di raccomandazione, dove una grande tabella di valutazioni viene sostituita da un prodotto di due matrici sottili, e nella compressione delle matrici di pesi delle reti neurali.

La SVD esiste anche per applicazioni lineari tra spazi con prodotto interno di dimensione finita, con basi ortonormali al posto delle matrici ortogonali. Per operatori su spazi di dimensione infinita diventa la decomposizione di Schmidt degli operatori compatti, un argomento di analisi funzionale.

## Altri libri

[@strang2023, Capitolo 7] colloca la SVD al centro dell'algebra lineare, con la figura dei quattro sottospazi della @fig:svd-subspaces e molte applicazioni. [@trefethenbau1997, Lezioni 4 e 5] dà una trattazione breve e chiara della SVD e dei suoi usi nel calcolo numerico, e la Lezione 31 spiega il metodo di Golub e Kahan. [@golubvanloan2013, Capitolo 8] tratta gli algoritmi in profondità, compresi i metodi di Jacobi. [@higham2002, Capitolo 7] analizza il numero di condizionamento di sistemi lineari. [@hornjohnson2013, Capitolo 7] dimostra le disuguaglianze tra valori singolari, tra cui il @lem:weyl-singular e l'alternanza dell'@exr:svd-interlacing.
