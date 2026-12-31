---
title: Note
source: content/P1-probability/11-central-limit-theorem/notes.md
source_hash: "957e98a2"
translator: agent
reviewed_by: ""
---

## Storia

Abraham de Moivre trovò la curva normale nel 1733, in un breve articolo in latino sulla somma dei termini del binomio $(1 + 1)^n$. Stampò una versione inglese nella seconda edizione di The Doctrine of Chances nel 1738 [@demoivre1738]. Per questo lavoro aveva bisogno della forma asintotica di $n!$ e James Stirling gli diede la costante $\sqrt{2\pi}$ [@stirling1730]. Pierre-Simon Laplace estese il risultato a ogni $p$ e poi a somme di errori con una legge qualsiasi. La sua dimostrazione usava ciò che oggi chiamiamo funzioni caratteristiche, ed è nel suo libro del 1812 [@laplace1812]. Gauss e Laplace usarono la legge normale per gli errori di misura, che per questo porta spesso il nome di Gauss.

Le prime dimostrazioni pienamente rigorose vennero dalla scuola di San Pietroburgo. Pafnuty Chebyshev e Andrej Markov diedero dimostrazioni con i momenti. Aleksandr Lyapunov dimostrò il teorema nel 1901 sotto la sua condizione sui momenti, con le funzioni caratteristiche [@lyapunov1901]. Jarl Waldemar Lindeberg trovò la sua condizione nel 1922 e dimostrò il teorema sostituendo una alla volta gli addendi con variabili normali [@lindeberg1922]. William Feller dimostrò nel 1935 che la condizione è necessaria anche quando nessun addendo è grande. George Pólya diede al teorema il nome di «teorema del limite centrale» nel 1920, nell'articolo che contiene la @prop:clt-polya [@polya1920].

Francis Galton costruì la sua tavola, che chiamò quincunx, negli anni 1870, e la descrisse in Natural Inheritance nel 1889 [@galton1889]. La legge normale lo colpì così tanto che la chiamò «la legge suprema dell'irrazionale». La velocità di convergenza fu trovata da Andrew Berry nel 1941 e da Carl-Gustav Esseen nel 1942, in modo indipendente [@berry1941] [@esseen1942]. La ricerca della costante migliore continua ancora; il valore $0.4748$ risale al 2011 [@shevtsova2011]. Il teorema di continuità per le funzioni generatrici dei momenti si deve a John Curtiss, nel 1942 [@curtiss1942].

## Dove porta

Il Capitolo 12 enuncia un teorema del limite centrale per le catene di Markov, dove gli addendi sono dipendenti: il tempo trascorso in uno stato è approssimativamente normale, con una varianza che tiene conto delle correlazioni. Il Capitolo 13 usa l'approssimazione normale per le barre d'errore delle simulazioni, e usa il teorema al contrario: una somma di variabili uniformi è un modo grossolano di generare variabili normali, ed esistono metodi migliori.

La statistica si fonda su questo teorema. Gli intervalli di confidenza, i test d'ipotesi e le barre d'errore della regressione sono tutti approssimazioni normali. Il teorema del limite centrale multivariato, nel Volume P3, afferma che le somme di vettori aleatori sono approssimativamente normali con la matrice di covarianza di un addendo. Il moto browniano è il limite di una passeggiata aleatoria con passi di grandezza $\frac{1}{\sqrt n}$, e per il teorema del limite centrale i suoi incrementi sono normali. In fisica, la legge normale della velocità di una molecola e la diffusione del calore derivano tutte e due da somme di molti piccoli effetti casuali.

## Altri libri

William Feller (1968) dà il teorema di de Moivre e Laplace con termini d'errore accurati, e molte applicazioni [@feller1968]. Patrick Billingsley (1995) dimostra i teoremi di continuità e i teoremi di Lindeberg e Lyapunov, e discute la maggiorazione di Berry-Esseen [@billingsley1995]. Geoffrey Grimmett e David Stirzaker (2020) danno la dimostrazione completa con le funzioni caratteristiche [@grimmett2020]. Joseph Blitzstein e Jessica Hwang (2019) spiegano il teorema con simulazioni e molti esempi di statistica [@blitzstein2019]. Charles Grinstead e Laurie Snell (1997) trattano il caso di Bernoulli e il caso generale con programmi [@grinstead1997].

## Lean

In Mathlib la convergenza in distribuzione è `MeasureTheory.TendstoInDistribution` e la legge normale standard è `ProbabilityTheory.gaussianReal 0 1`. Il teorema del limite centrale si trova nel file `Mathlib/Probability/CentralLimitTheorem.lean`. `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum` è il caso con media 0 e varianza 1. `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub` è il caso generale con secondo momento finito, che è il contenuto del @thm:clt, e l'@exr:clt-lean lo usa. La dimostrazione passa per le funzioni caratteristiche, come nella @sec:clt-general: `ProbabilityTheory.charFun_inv_sqrt_mul_sum` calcola la funzione caratteristica della somma riscalata, e il teorema di continuità di Lévy conclude. Esiste anche una versione per vettori aleatori in uno spazio a dimensione finita. La funzione generatrice dei momenti è `ProbabilityTheory.mgf` e la legge binomiale è `PMF.binomial`. Il teorema di de Moivre e Laplace e la maggiorazione di Berry-Esseen non sono in Mathlib.
