---
title: Note
source: content/A1-linear-algebra/11-least-squares/notes.md
source_hash: "627869e9"
translator: agent
reviewed_by: ""
---

## Storia

Adrien-Marie Legendre pubblicò il metodo nel 1805, in un'appendice a un libro sulle orbite delle comete, e gli diede il nome di «méthode des moindres quarrés» [@legendre1805]. Lo presentò come una regola per risolvere un sistema con più equazioni che incognite, scrisse le equazioni normali e osservò che per un'incognita la regola dà la media. Carl Friedrich Gauss pubblicò il metodo nel 1809 nel suo libro sul moto dei pianeti [@gauss1809]. Lì scrisse che lo aveva usato dal 1795. Diede anche un motivo in termini di probabilità: se gli errori di misura seguono la legge che oggi chiamiamo normale, i minimi quadrati forniscono i valori più probabili delle incognite. Legendre protestò contro la rivendicazione di priorità. Stephen Stigler [@stigler1981] esamina le prove e conclude che Gauss probabilmente usò il metodo prima del 1805, ma che Legendre fu il primo a pubblicarlo e a mostrare quanto sia utile.

L'uso più noto arrivò presto. Giuseppe Piazzi scoprì il pianeta nano Cerere il 1º gennaio 1801 e lo seguì per circa sei settimane, su un piccolo arco della sua orbita, finché scomparve nella luce del Sole. Gauss calcolò un'orbita da queste poche osservazioni, e alla fine del 1801 gli astronomi ritrovarono Cerere vicino a dove lui l'aveva previsto. Il suo metodo per l'orbita va oltre i minimi quadrati, ma l'adattamento di un modello a più osservazioni che incognite ne è il centro. La @fig:orbit-fit usa osservazioni simulate, non quelle di Piazzi.

Le serie di Fourier derivano dal lavoro di Joseph Fourier sul calore nei primi decenni dell'Ottocento. La forma discreta della @sec:approximation, con somme su campioni al posto di integrali, è la forma che usano i computer. La trasformata rapida di Fourier calcola tutti i coefficienti di $N$ campioni con circa $N\log_2 N$ operazioni invece di $N^2$.

Il lato numerico arrivò molto più tardi. Peter Läuchli diede la sua matrice nel 1961 per mostrare la perdita di accuratezza nelle equazioni normali. Gene Golub mostrò nel 1965 come risolvere i problemi ai minimi quadrati con riflessioni di Householder, e quel metodo, con la sua analisi degli errori, divenne quello standard [@bjorck1996]. La stima della @prop:lsq-sensitivity con una variazione solo di $\mathbf{b}$ è la parte semplice della teoria. La teoria completa, con variazioni di $A$ e il termine $\kappa(A)^2\tan\theta$, si trova in [@higham2002, Chapter 20].

## Dove porta questo capitolo

Il Capitolo 12 mostra che $A^{\mathsf T}A$ è simmetrica e semidefinita positiva, e definita positiva esattamente quando le colonne di $A$ sono indipendenti. Quel capitolo dà anche la fattorizzazione di Cholesky, il modo rapido di risolvere le equazioni normali quando $\kappa(A)$ è piccolo. Il Capitolo 13 dà la decomposizione ai valori singolari. Con essa, il numero di condizionamento della @sec:conditioning riceve la sua definizione, $\kappa(A^{\mathsf T}A) = \kappa(A)^2$ riceve la sua dimostrazione, e la pseudoinversa dà la soluzione ai minimi quadrati di lunghezza minima quando le colonne di $A$ sono dipendenti, come nell'@ex:lsq-normal-dependent.

In statistica, la retta di regressione e l'adattamento polinomiale sono regressione lineare. Il volume di statistica aggiunge un modello degli errori e dimostra che sotto ipotesi semplici i minimi quadrati danno gli stimatori lineari non distorti di varianza minima. I volumi di analisi numerica e algebra lineare numerica studiano gli algoritmi della @sec:least-squares-qr per matrici grandi e sparse. Il volume di ottimizzazione tratta i problemi ai minimi quadrati con vincoli e modelli non lineari nelle incognite, come la vera distanza da una circonferenza nella @sec:fitting. L'analisi continua la @sec:approximation con le serie di Fourier di funzioni e la loro convergenza.

## Altri libri

[@strang2023, Chapter 4] tratta i minimi quadrati come una proiezione, con la retta di regressione e molte figure. [@trefethenbau1997, Lectures 11 and 18] risolve problemi ai minimi quadrati con QR e con la decomposizione ai valori singolari e ne analizza il condizionamento con l'angolo $\theta$ della @sec:conditioning. [@bjorck1996] è il testo di riferimento sui metodi numerici per i minimi quadrati, con problemi pesati, vincolati e sparsi. [@huber1981] studia stime meno sensibili ai valori anomali dei minimi quadrati, come i minimi valori assoluti dell'@ex:lsq-other-measures.
