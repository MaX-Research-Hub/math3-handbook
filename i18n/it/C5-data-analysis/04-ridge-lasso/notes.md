---
title: Note
source: content/C5-data-analysis/04-ridge-lasso/notes.md
source_hash: "1f9e0b5c"
translator: agent
reviewed_by: ""
---

## Cenni storici

A. Tikhonov propose la penalizzazione sulla lunghezza al quadrato nel 1963 per le equazioni integrali mal poste [@tikhonov1963]. A. Hoerl e R. Kennard la portarono nella regressione nel 1970 sotto il nome di regressione ridge [@hoerl1970]. Il loro obiettivo era l'instabilità dei minimi quadrati con colonne correlate, e dimostrarono che un certo $\lambda > 0$ ha sempre un errore quadratico medio minore dei minimi quadrati, risultato del @thm:ols-ridge-mse.

R. Tibshirani introdusse il lasso nel 1996, come minimi quadrati sotto un vincolo sulla norma 1 [@tibshirani1996]. Il nome sta per least absolute shrinkage and selection operator (operatore di contrazione e selezione con i minimi valori assoluti). Tibshirani lo risolse come programma quadratico, il che era lento con molte colonne. Nel 2004 B. Efron, T. Hastie, I. Johnstone e R. Tibshirani proposero la regressione ad angolo minimo [@efron2004]. Con la modifica dell'@alg:rgl-lars essa calcola l'intero percorso al costo di circa un adattamento ai minimi quadrati. Dimostrarono inoltre che il percorso è lineare a tratti.

P. Tseng dimostrò nel 2001 che la discesa per coordinate ciclica converge per funzioni obiettivo la cui parte non liscia è una somma sulle coordinate [@tseng2001]. J. Friedman, T. Hastie e R. Tibshirani si basarono su questo risultato nel 2010 [@friedman2010]. Il loro metodo usa partenze a caldo, un insieme attivo e regole di screening, e divenne il modo standard per adattare il lasso, l'elastic net e le loro versioni per modelli lineari generalizzati.

H. Zou e T. Hastie proposero l'elastic net nel 2005 per gruppi di colonne correlate [@zou2005]. H. Zou, T. Hastie e R. Tibshirani dimostrarono nel 2007 che il numero di coefficienti non nulli è una stima non distorta dei gradi di libertà del lasso [@zou2007]. R. J. Tibshirani dimostrò nel 2013 che l'adattamento del lasso è unico, e diede le condizioni sotto cui i coefficienti sono unici [@tibshirani2013].

La teoria del recupero del supporto crebbe negli stessi anni. P. Zhao e B. Yu enunciarono la condizione di irrappresentabilità nel 2006 [@zhao2006]. M. Wainwright trovò la soglia netta per disegni gaussiani nel 2009 [@wainwright2009]. Nello stesso anno P. Bickel, Y. Ritov e A. Tsybakov introdussero la condizione di autovalore ristretto e dimostrarono il tasso veloce [@bickel2009]. I lavori collegati sul compressed sensing di E. Candès, J. Romberg, T. Tao e D. Donoho studiarono lo stesso problema senza rumore.

## Dove porta

Il Capitolo 5 sulla classificazione tratta la regressione logistica. Le stesse penalizzazioni si applicano lì, e la discesa per coordinate le adatta con un passo di minimi quadrati pesati all'interno. Il Capitolo 6 sulla selezione del modello tratta la validazione incrociata, che sceglie $\lambda$ senza un insieme di prova separato. Sostituisce l'insieme di prova della @sec:rgl-choose, che può essere usato una sola volta. Il Capitolo 12 sul completamento di matrici usa la norma nucleare di una matrice, la somma dei suoi valori singolari, al posto della norma 1 di un vettore. La soglia morbida agisce poi sui valori singolari, e riappaiono le stesse idee di una verità sparsa e di una condizione ristretta sul disegno.

I metodi del gradiente prossimale di C4 risolvono tutti questi problemi in un unico contesto, con la soglia morbida come passo prossimale.

## Altri libri

T. Hastie, R. Tibshirani e J. Friedman [@hastie2009] trattano la regressione ridge, il lasso, la regressione ad angolo minimo e l'elastic net nel loro capitolo sulla contrazione, con molti esempi su dati reali. M. Wainwright [@wainwright2019] dimostra i tassi lento e veloce, la condizione di autovalore ristretto e il recupero del supporto in un capitolo sui modelli lineari sparsi, con le costanti esplicite.
