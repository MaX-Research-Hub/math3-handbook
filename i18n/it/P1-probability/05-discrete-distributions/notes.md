---
title: Note
source: content/P1-probability/05-discrete-distributions/notes.md
source_hash: "5d639e87"
translator: agent
reviewed_by: ""
---

## Storia

La legge binomiale è vecchia quanto la teoria della probabilità. Jacob Bernoulli ci lavorò per vent'anni e il suo libro «Ars conjectandi» apparve nel 1713, otto anni dopo la sua morte [@bernoulli1713]. Calcola le probabilità binomiali per prove con una qualsiasi probabilità di successo. Dimostra inoltre la prima legge dei grandi numeri: la frazione di successi in $n$ prove è vicina a $p$ con una probabilità che tende a 1. Il Capitolo 10 dimostra di nuovo questa legge con la disuguaglianza di Chebyshev.

Siméon Denis Poisson trovò il limite del @thm:poisson-limit nel 1837, in un libro sulla probabilità delle sentenze dei tribunali [@poisson1837]. Per lui era una piccola osservazione sulle somme binomiali. Il suo uso arrivò sessant'anni dopo. Nel 1898 Ladislaus von Bortkiewicz raccolse conteggi di eventi rari, come i suicidi di bambini e le morti per il calcio di un cavallo, e mostrò che la legge di Poisson li descrive bene [@bortkiewicz1898]. La chiamò la legge dei piccoli numeri. La sua tabella sui calci di cavallo divenne l'esempio classico della legge, e la @sec:dl-rare-events ripete il suo adattamento.

Nel 1960 Lucien Le Cam diede una maggiorazione per l'errore dell'approssimazione di Poisson che vale per ogni $n$ [@lecam1960]. La sua maggiorazione copre anche prove con probabilità di successo diverse. Così la «legge degli eventi rari» diventò un teorema con un errore esplicito, non solo un limite.

## Dove porta

Il Capitolo 6 dà le versioni continue di queste leggi: la legge esponenziale è il limite della legge geometrica, e la legge gamma ha lo stesso ruolo per la legge binomiale negativa. Il Capitolo 7 dimostra che le varianze di variabili indipendenti si sommano, e così completa la varianza della legge binomiale negativa. Dimostra inoltre che le somme di variabili di Poisson indipendenti sono di Poisson. Il Capitolo 9 dà la funzione generatrice di ogni legge nella tabella della @sec:dl-table. Il Capitolo 11 mostra che la legge binomiale, centrata e riscalata, tende alla legge normale. Un corso di statistica trasforma il confronto della @sec:dl-rare-events in un test di adattamento.

## Altri libri

William Feller (1968) tratta tutte e sei le leggi, con il problema della scatola di fiammiferi e molti altri esempi di tempi di attesa [@feller1968]. Joseph Blitzstein e Jessica Hwang (2019) mettono in relazione le leggi con delle storie, come nella @sec:dl-table [@blitzstein2019]. Charles Grinstead e Laurie Snell (1997) simulano le leggi binomiale e di Poisson [@grinstead1997]. Geoffrey Grimmett e David Stirzaker (2020) dimostrano il limite di Poisson e le proprietà del processo di Poisson [@grimmett2020].

## Lean

Mathlib definisce le leggi come misure su $\mathbb{N}$. La legge binomiale è `ProbabilityTheory.binomial n p`, l'immagine di $n$ prove indipendenti con il conteggio dei successi. Esiste anche `PMF.binomial`, una funzione di massa su `Fin (n + 1)`. La legge geometrica `ProbabilityTheory.geometricMeasure p` conta i insuccessi prima del primo successo, quindi i suoi valori partono da 0, come avverte il @pit:dl-geometric-conventions. La legge di Poisson è `ProbabilityTheory.poissonMeasure r`. Il limite di Poisson è il teorema `ProbabilityTheory.tendsto_choose_mul_pow_of_tendsto_mul_atTop`, usato nell'@exr:dl-lean-poisson-limit. Il suo enunciato è un limite di numeri reali, con l'esponente $n - k$ nei numeri naturali, che vale 0 quando $n < k$.
