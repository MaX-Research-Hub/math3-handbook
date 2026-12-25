---
title: Note
source: content/S22-statistics/07-least-squares-line/notes.md
source_hash: "2058c07d"
translator: agent
reviewed_by: ""
---

## Storia

Il metodo dei minimi quadrati nasce dall'astronomia. Gli astronomi avevano più osservazioni di una cometa o di un pianeta delle incognite, e le osservazioni non erano del tutto concordi. Nel 1805 Adrien-Marie Legendre aggiunse un'appendice a un libro sulle orbite delle comete [@legendre1805]. Vi propose di scegliere le incognite in modo che la somma dei quadrati degli errori fosse minima e diede al metodo il suo nome. Lo applicò ai dati della misura del meridiano di Parigi.

Nel 1809 Carl Friedrich Gauss pubblicò il metodo nel suo libro sul moto dei pianeti [@gauss1809]. Scrisse di averlo usato a partire dal 1795. Legendre si arrabbiò e i due litigarono per anni sulla priorità. Stigler studiò le lettere e i quaderni di Gauss. Trovò motivi per credere che Gauss avesse usato il metodo prima del 1805. Ma Gauss non lo aveva pubblicato, e la prima pubblicazione fu di Legendre [@stigler1981]. Gauss mise inoltre il metodo in relazione con la curva normale del Capitolo 4, e questa connessione diede ai minimi quadrati un posto in statistica.

La parola regressione viene da Francis Galton. Nel 1886 confrontò l'altezza dei figli adulti con l'altezza media dei loro genitori [@galton1886]. Vide che genitori alti avevano figli alti, ma in media i figli erano meno alti dei genitori. Chiamò questo fatto «regressione verso la mediocrità» e tracciò la retta dei valori medi dei gruppi. Stigler racconta come questa retta divenne la retta dei minimi quadrati di Legendre e Gauss, attraverso il lavoro di Edgeworth, Pearson e Yule [@stigler1986]. Il nome retta di regressione è rimasto, benché la retta non c'entri nulla con il tornare indietro.

Nel 1973 Frank Anscombe usò i suoi quattro gruppi di dati per mostrare che la stessa retta può adattarsi a dati di forme diverse [@anscombe1973]. Il suo consiglio di disegnare i residui è ormai la regola.

## Dove porta questo capitolo

In A1 la retta dei minimi quadrati è una proiezione: il vettore dei valori di $y$ viene proiettato sul piano generato dal vettore con tutti 1 e dal vettore dei valori di $x$. Le equazioni normali di quel capitolo sono le due condizioni del @thm:lsl-residuals. Lo stesso metodo trova la parabola migliore, oppure un piano in molte variabili. In P1 le coppie provengono da variabili casuali, e la retta diventa la migliore previsione lineare di una variabile a partire da un'altra. I test del Capitolo 10 chiedono se ciò che si vede in un campione è un effetto reale o soltanto il caso.

## Altri libri

Freedman, Pisani e Purves [@freedman2007] dedicano tre capitoli alla regressione. Tracciano il grafico delle medie, discutono la fallacia della regressione con molti esempi reali e danno alla deviazione standard dei residui il nome di errore quadratico medio. Diez, Çetinkaya-Rundel e Barr [@diez2019] trattano la retta, i grafici dei residui e $r^2$ nel loro Capitolo 8, con dati reali e software. Stigler [@stigler1986] racconta la storia completa dei minimi quadrati e della regressione.
