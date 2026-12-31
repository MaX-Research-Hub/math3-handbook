---
title: "Il bootstrap"
source: content/P2-statistics/09-bootstrap/index.md
source_hash: "693bc06e"
translator: agent
reviewed_by: ""
---

I dati sul sonno di Student sono dieci differenze di ore di sonno: 1.2, 2.4, 1.3, 1.3, 0.0, 1.0, 1.8, 0.8, 4.6 e 1.4 (@ex:desc-sleep-data). La loro media è 1.58 e la loro mediana è 1.3. Per la media, il Capitolo 2 dà l'errore standard $s/\sqrt{n} = 0.389$. Per la mediana non esiste una formula analoga. La formula per campioni grandi della @prop:sdist-quantile-asymptotic richiede la densità della legge nella sua mediana, e dieci numeri non ci dicono quale sia quella densità.

Il bootstrap risponde con un calcolo. Estrai dieci valori dai dati con reinserimento, in modo che alcuni valori compaiano due volte e altri mai, e calcola la statistica. Ripeti ancora e ancora. La dispersione dei risultati stima la dispersione della statistica. La @fig:boot-opening mostra tre di questi ricampionamenti e le medie di 2000 di essi. La loro deviazione standard è 0.371, vicina alla formula. Lo stesso calcolo, con la mediana al posto della media, dà un errore standard di circa 0.23 per la mediana.

::: figure fig:boot-opening {fig=p2-boot-opening width=0.82}
(a) I dati sul sonno (riga in alto) e tre campioni bootstrap, ognuno di dieci estrazioni con reinserimento dai dati. Un valore estratto due volte o più appare come una pila di punti. (b) L'istogramma delle medie di 2000 campioni bootstrap, con la media dei dati 1.58. L'istogramma ha una coda destra più lunga, dovuta al valore 4.6.
:::

L'idea è trattare i dati come la popolazione. I dati definiscono la legge empirica $F_n$, che mette la massa $\frac1n$ su ogni valore. Non possiamo estrarre nuovi campioni dalla legge ignota $F$, ma possiamo estrarre quanti campioni vogliamo da $F_n$. Se $F_n$ è vicina a $F$, il comportamento di una statistica sotto $F_n$ dovrebbe essere vicino al suo comportamento sotto $F$. Il teorema di Glivenko-Cantelli del Capitolo 1 dice che $F_n$ è vicina a $F$ per $n$ grandi.

Il capitolo inizia con il principio di sostituzione: molti parametri sono funzioni $T(F)$ della legge, e $T(F_n)$ li stima. Il bootstrap applica lo stesso principio alla distribuzione campionaria di una statistica. Calcoliamo errori standard, distorsioni e quattro tipi di intervalli da ricampionamenti, e dimostriamo che il bootstrap dà la risposta giusta per la media e una sbagliata per il massimo. Poi vengono il bootstrap parametrico, il jackknife, che è più antico, e i test con il ricampionamento.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere un parametro come funzionale $T(F)$ e trovare la sua stima per sostituzione;
- descrivere la legge bootstrap di una statistica, calcolarla esattamente per campioni piccoli e con il metodo Monte Carlo per campioni grandi, e separare l'errore statistico dall'errore Monte Carlo;
- calcolare errori standard, distorsioni e intervalli bootstrap, e scegliere il numero di ricampionamenti;
- dimostrare che il bootstrap della media è consistente, e che quello del massimo non lo è;
- usare il bootstrap parametrico, il jackknife e i test bootstrap;
- scrivere questi metodi in Go con un generatore con seme.

## Prerequisiti

Da P1 ti servono la legge della varianza totale (@thm:total-variance), la legge forte dei grandi numeri (@thm:strong-law) e il teorema del limite centrale con la maggiorazione di Berry-Esseen (@thm:clt, @prop:berry-esseen, @prop:clt-polya). Ti servono anche il limite $(1 + c_n/n)^n \to e^c$ (@lem:clt-exp-limit), gli intervalli di confidenza (@def:confidence-interval) e il metodo di Monte Carlo (@def:monte-carlo-estimator, @thm:monte-carlo-error). Dal Capitolo 1 ti servono la funzione di ripartizione empirica, gli statistiche d'ordine, i quantili campionari e il teorema di Glivenko-Cantelli (@def:desc-ecdf, @def:desc-order-statistics, @def:desc-sample-quantile, @thm:desc-glivenko-cantelli). Dal Capitolo 2 ti servono le distribuzioni campionarie, il metodo delta e il teorema di Slutsky (@def:sdist-sampling-distribution, @prop:sdist-delta-method, @thm:sdist-slutsky). Dai Capitoli 3 e 4 ti servono la distorsione, l'errore quadratico medio e lo stimatore di massima verosimiglianza (@def:pest-bias, @def:pest-mse, @def:mle-mle).
