---
title: Note
source: content/N10-dynamical-systems/10-chaos/notes.md
source_hash: "6c8e1c6a"
translator: agent
reviewed_by: ""
---

## Storia

Lorenz scoprì la dipendenza sensibile nel 1961, quando fece ripartire un modello meteorologico da numeri arrotondati a tre cifre. Il suo articolo del 1963 [@lorenz1963] ridusse un modello di convezione a tre equazioni e disegnò i massimi successivi di $z$ come nella @fig:chao-lorenz-map. Per dieci anni lo lessero i meteorologi e quasi nessun matematico. Li e Yorke [@li1975] diedero alla parola caos il suo uso matematico. La definizione di Devaney, nella prima edizione di [@devaney2003] del 1986, diventò quella dei libri di testo. Banks, Brooks, Cairns, Davis e Stacey [@banks1992] dimostrarono che la sua terza condizione segue dalle prime due.

Adler, Konheim e McAndrew [@adler1965] definirono l'entropia topologica con ricoprimenti aperti, dopo l'entropia di Kolmogorov e Sinai per le misure. Bowen [@bowen1971] e Dinaburg diedero la definizione con insiemi separati e insiemi ricoprenti che questo capitolo usa. Misiurewicz e Szlenk [@misiurewicz1980] la misero in relazione con i numeri di tratti. Adler e Weiss [@adler1970] calcolarono l'entropia dell'applicazione del gatto con una partizione di Markov.

Oseledets [@oseledets1968] dimostrò il teorema ergodico moltiplicativo, che dà gli esponenti della @def:chao-lyapunov-exponent per quasi ogni punto di una misura invariante. Ruelle e Takens [@ruelle1971] introdussero il nome «attrattore strano» parlando della turbolenza. Hénon [@henon1976] trovò la sua applicazione come modello più semplice dell'applicazione di ritorno del sistema di Lorenz. Kaplan e Yorke [@kaplan1979] proposero la loro dimensione in un volume di atti di un convegno del 1979. Bowen [@bowen1975] dimostrò lo shadowing per gli insiemi iperbolici. Tucker [@tucker2002] dimostrò che l'attrattore di Lorenz esiste, con aritmetica degli intervalli e una forma normale vicino all'origine.

## Dove porta

Il Capitolo 9 costruisce il ferro di cavallo e gli insiemi iperbolici, per i quali valgono in generale lo shadowing e l'entropia positiva. Il Capitolo 11 trasforma le medie dell'@eq:chao-mean-log in medie di Birkhoff e si chiede quando convergono. Il Capitolo 13 incontra di nuovo il caos sugli insiemi di Julia dei polinomi. L'entropia di una misura, il principio variazionale che la mette in relazione con la @def:chao-entropy e la dimostrazione del teorema di Oseledets appartengono alla teoria ergodica, in P3 e N16.

## Altri libri

[@devaney2003] tratta il caos di Devaney, lo shift, l'applicazione di Hénon e la dinamica simbolica, con molti esempi. [@strogatz2018, Capitoli 9, 10 e 12] introduce il sistema di Lorenz, la sua applicazione di ritorno, gli esponenti di Ljapunov e l'applicazione di Hénon attraverso esperimenti numerici. [@lind1995] è il riferimento per l'entropia degli shift di tipo finito. [@demelo1993] dimostra il teorema di Misiurewicz e Szlenk e tratta la teoria del kneading per l'entropia delle applicazioni unimodali. [@guckenheimer1983] discute l'attrattore geometrico di Lorenz e gli attrattori strani in generale.

Mathlib definisce l'entropia topologica di un'applicazione di uno spazio uniforme come `coverEntropy`, con ricoprimenti nello stile di Bowen e Dinaburg e con valori nei reali estesi [@mathlib2026]. `coverEntropy_eq_iSup_netEntropyEntourage` dà la versione con gli insiemi separati, e `Metric.IsSeparated` gli insiemi separati di uno spazio metrico. `coverEntropy_image_of_comap` e `coverEntropy_image_le_of_uniformContinuous` sono l'invarianza del @thm:chao-entropy-conjugacy e la disuguaglianza per i fattori. `HasDerivAt.iterate` è la regola della catena lungo un'orbita, alla base dell'@eq:chao-mean-log, usata nell'@exr:chao-lean. La dimensione di Hausdorff è `dimH`. Gli esponenti di Ljapunov, lo shadowing e la dimensione di box-counting non sono in Mathlib.
