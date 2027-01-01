---
title: Note
source: content/C5-data-analysis/06-model-selection/notes.md
source_hash: "1e201795"
translator: agent
reviewed_by: ""
---

## Storia

M. Stone nel 1974 rese la validazione incrociata un metodo, sia per scegliere un predittore sia per valutarlo [@stone1974]. C. Mallows utilizzava la sua statistica $C_p$ fin dagli anni Sessanta per confrontare sottoinsiemi di regressori e pubblicò la sua presentazione nel 1973 [@mallows1973].

H. Akaike derivò il suo criterio dalla divergenza di Kullback-Leibler nel 1974, come stima della log-verosimiglianza attesa di un modello adattato su nuovi dati [@akaike1974]. G. Schwarz derivò il BIC nel 1978 dai termini dominanti di una soluzione bayesiana per campioni grandi, con una penalità che cresce come $\log n$ [@schwarz1978].

P. Craven e G. Wahba introdussero la validazione incrociata generalizzata nel 1979 per scegliere il peso di una spline di lisciamento e dimostrarono che è vicina al peso ottimale per campioni grandi [@craven1979]. Nello stesso anno G. Golub, M. Heath e G. Wahba la utilizzarono per la regressione ridge e mostrarono che corrisponde all'errore leave-one-out dopo una rotazione dei dati [@golub1979].

B. Efron introdusse il bootstrap nel 1979 [@efron1979]. Nel 1983 lo applicò al tasso di errore di una regola di previsione e propose lo stimatore .632 [@efron1983]. Nel 1986 scrisse l'ottimismo come somma di covarianze [@efron1986] e nel 2004 confrontò queste penalità di covarianza con la validazione incrociata [@efron2004b]. Con R. Tibshirani propose lo stimatore .632+ nel 1997 [@efron1997].

C. Ambroise e G. McLachlan mostrarono nel 2002 che i tassi di errore pubblicati per classificatori su dati di espressione genica erano troppo piccoli, perché i geni erano stati selezionati su tutti i tessuti prima della validazione incrociata [@ambroise2002].

## Dove porta

Il Capitolo 8 sui modelli mistura sceglie il numero di componenti con il BIC. Una mistura con troppe componenti si trova sul confine del modello più grande, dove le condizioni di regolarità del @thm:msel-bic-consistent non sono soddisfatte, quindi il teorema non copre questo utilizzo. La regressione kernel ridge del Capitolo 11 è un lisciatore lineare, quindi il @thm:msel-smoother-loocv e la GCV si applicano a essa. Il Capitolo 12 nasconde alcuni elementi osservati di una matrice per scegliere il peso della norma nucleare.

Per la classificazione del Capitolo 5 le stesse idee valgono con il tasso di errore come funzione di perdita.

## Altri libri

T. Hastie, R. Tibshirani e J. Friedman trattano tutti i metodi di questo capitolo nel loro capitolo sulla valutazione e selezione del modello [@hastie2009]. Danno anche un esempio di selezione su rumore come quello della @sec:msel-pitfalls.
