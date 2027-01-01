---
title: Componenti principali e teorema di Eckart-Young-Mirsky
source: content/C5-data-analysis/03-pca/index.md
source_hash: "1a1e219d"
translator: agent
reviewed_by: ""
---

La @fig:eym-opening mostra 1797 immagini di cifre scritte a mano, ciascuna immagine un vettore di 64 livelli di grigio, disegnate come punti nel piano. Due numeri per ogni immagine collocano gli zeri in basso, i quattro a destra e gli uni e i sette in alto.

::: figure fig:eym-opening {fig=c5-eym-opening width=0.9}
Le 1797 cifre della @sec:eym-opening sulle loro primi due punteggi principali $z_1$ e $z_2$, un colore e un segno per ogni cifra, con il numero al centro dei punteggi della propria classe. Le due componenti contengono il 14.89 e il 13.62 per cento della varianza, il 28.51 per cento insieme. Gli zeri hanno punteggi medi $(2.0, -21.1)$ e i quattro $(22.3, 0.6)$. Su questi due punteggi, il 61.77 per cento delle immagini si trova più vicino alla media della propria classe. Su 13 punteggi la quota è 89.26 per cento, e su tutti i 64 è 90.48 per cento.
:::

I due numeri sono i primi due punteggi principali del Capitolo 14 di A1. Questo capitolo porta le componenti principali da strumento di algebra lineare a metodo di analisi dei dati. Le calcola con la SVD dei dati centrati, stabilisce quante tenerne e dimostra che esse forniscono la migliore approssimazione di rango basso in ogni norma unitariamente invariante. Questo ultimo risultato è il teorema di Eckart-Young-Mirsky, il traguardo del volume.

La dimostrazione usa tre passaggi. Prima, una norma unitariamente invariante è una funzione di gauge simmetrica dei valori singolari. Poi, una funzione di gauge cresce con i valori assoluti delle sue componenti. Infine, la disuguaglianza di Weyl confronta i valori singolari di $A - B$ con quelli di $A$. Il capitolo chiede poi quanto le direzioni campionarie possano allontanarsi da quelle vere. Colloca anche punti quando si conosce solo una tabella delle loro distanze, e conclude con il biplot, un modello probabilistico e il fallimento delle componenti principali in presenza di un valore anomalo.

I programmi sono in `examples/C5/pca/`.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare i punteggi e i carichi di una matrice dei dati con la SVD sottile dei dati centrati, e spiegare perché un programma non forma la covarianza campionaria;
- scegliere il numero di componenti dalla quota di varianza, dallo scree plot, dalla regola di Kaiser e dall'analisi parallela;
- enunciare e dimostrare il teorema di Eckart-Young-Mirsky in ogni norma unitariamente invariante, e l'unicità della migliore approssimazione nella norma di Frobenius;
- limitare l'angolo tra sottospazi principali campionali e veri con il divario tra autovalori;
- stabilire se una matrice di distanze deriva da punti, e collocare i punti con lo scaling classico;
- disegnare e leggere un biplot, enunciare il modello probabilistico delle componenti principali e mostrare l'effetto di un valore anomalo.

## Prerequisiti

Da A1 servono la [[data-matrix|matrice dei dati]], i [[centred-data|dati centrati]] e la [[sample-covariance|covarianza campionaria]], le [[principal-direction|direzioni principali]] e le [[principal-score|punteggi]] (@def:principal-direction, @def:principal-score), la [[explained-variance|varianza spiegata]] (@def:explained-variance) e i tre teoremi del Capitolo 14 (@thm:pca-variance, @thm:pca-svd, @thm:best-subspace). Servono anche la [[svd|SVD]], le norme dai valori singolari (@thm:norm-sigma), il teorema di Eckart e Young (@thm:eckart-young) e la disuguaglianza di Weyl (@lem:weyl-singular). Da A2 serve il teorema di Courant e Fischer (@thm:man-courant-fischer) e il teorema di Weyl per matrici simmetriche (@cor:man-weyl). Da C3 servono le [[unitarily-invariant-norm|norme unitariamente invarianti]] (@def:cond-unitarily-invariant), le norme [[schatten-norm|di Schatten]] e [[ky-fan-norm|di Ky Fan]] (@def:cond-schatten), la [[truncated-svd|SVD troncata]] (@eq:svdc-ak), il teorema di Mirsky (@thm:svdc-mirsky) e il teorema di Davis e Kahan (@thm:ept-davis-kahan). Da P2 serve la [[multivariate-normal-distribution|distribuzione normale multivariata]], lo [[maximum-likelihood-estimator|stimatore di massima verosimiglianza]] e il [[bootstrap|bootstrap]]. Il Capitolo 1 di questo volume dà gli insiemi di dati, i dati standardizzati e la matrice di centratura $J$.
