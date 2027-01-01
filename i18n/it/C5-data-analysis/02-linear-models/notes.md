---
title: Note
source: content/C5-data-analysis/02-linear-models/notes.md
source_hash: "2fbb0a16"
translator: agent
reviewed_by: ""
---

## Storia

A. M. Legendre pubblicò il metodo dei minimi quadrati nel 1805, in un'appendice sulle orbite delle comete [@legendre1805]. C. F. Gauss gli diede una base probabilistica nel 1809, con errori normali, e affermò di averlo usato dal 1795 [@gauss1809]. Entrambi risolsero le equazioni normali per eliminazione, il metodo fu usato per 150 anni fino alle riflessioni di Householder del 1958 [@householder1958] e al metodo QR di Golub del 1965 [@golub1965b].

Le spline entrarono nella regressione attraverso la teoria dell'approssimazione. La ricorsione dell'@eq:linm-cox-de-boor fu trovata nel 1972 da M. G. Cox [@cox1972] e indipendentemente da C. de Boor [@deboor1972], e il lavoro di de Boor fece delle B-spline la base standard per il calcolo con le spline [@deboor1978]. L'identità di Marsden nell'@exr:linm-bases-same è del 1970 [@marsden1970].

P. J. Huber fondò la statistica robusta con il suo articolo del 1964 [@huber1964]. Chiese quale stimatore di posizione si comportasse meglio nel caso peggiore vicino al modello normale, e trovò $\rho_c$ (@exr:linm-huber). F. R. Hampel definì il punto di rottura nella sua tesi del 1968 e in un articolo del 1971 [@hampel1971], e P. J. Rousseeuw propose nel 1984 gli stimatori con la minima mediana dei quadrati e con i minimi quadrati troncati, con punto di rottura vicino a $1/2$ nella regressione [@rousseeuw1984].

R. Koenker e G. Bassett definirono i quantili di regressione nel 1978 [@koenker1978]. I minimi valori assoluti sono più antichi: R. J. Boscovich vi adattò una retta nel 1757 a misure della forma della Terra [@stigler1986].

## Dove porta

Il Capitolo 3 trova le direzioni di massima varianza nei predittori (@sec:eym-svd). Il Capitolo 4 aggiunge penalità ai minimi quadrati: la regressione ridge e il lasso, le cui soluzioni si trovano agli angoli come i quantili di regressione. Il Capitolo 6 sceglie tra modelli, come il grado di un polinomio o il numero di nodi, con validazione incrociata. Il Capitolo 8 riempie i sei valori di potenza mancanti con EM, e il Capitolo 11 sostituisce un'espansione in una base con un kernel, che può usare infinite funzioni di base.

## Altri libri

Hastie, Tibshirani e Friedman [@hastie2009] trattano espansioni in base, spline e lisciamento con molti esempi. Seber e Lee [@seber2003] danno la teoria del modello lineare in modo completo, con diagnostiche. Huber [@huber1981] è il classico sulla statistica robusta, e de Boor [@deboor2001] il classico sul calcolo con le spline.
