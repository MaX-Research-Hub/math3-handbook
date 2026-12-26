---
title: Note
source: content/N10-dynamical-systems/07-logistic-family/notes.md
source_hash: "c8bd1820"
translator: agent
reviewed_by: ""
---

## Storia

L'applicazione logistica entrò in biologia come modello di popolazioni che si riproducono a stagioni. La rassegna di May del 1976 [@may1976] mostrò agli ecologi che il più semplice di questi modelli ha cicli di ogni periodo e orbite senza nessun periodo, e chiese di insegnare presto questa matematica. Il diagramma di biforcazione della @fig:logi-opening divenne una delle immagini più note della materia.

Sharkovskii pubblicò il suo teorema nel 1964, in russo, su una rivista ucraina [@sharkovskii1964], e rimase poco noto fuori dall'Unione Sovietica per un decennio. Li e Yorke trovarono per conto loro il caso del periodo tre [@li1975], con gli insiemi rimescolati, e il loro titolo diede alla parola caos il suo uso matematico. La dimostrazione con i cammini di intervalli, quella dello schema nella @sec:logi-sharkovskii, è dovuta a Štefan.

Metropolis, Stein e Stein [@metropolis1973] calcolarono i parametri superstabili di diverse famiglie con un massimo e scoprirono che le parole dei loro cicli compaiono nello stesso ordine in ciascuna. Singer [@singer1978] dimostrò che una derivata di Schwarz negativa permette al più un ciclo attrattivo per ogni punto critico, e questo spiegò perché il calcolatore trova un attrattore per ogni parametro. Milnor e Thurston scrissero la loro teoria del kneading in un preprint del 1977, pubblicato nel 1988 [@milnor1988], con la monotonia della successione di kneading per la famiglia logistica.

Feigenbaum trovò la costante $\delta$ nel 1975 con una calcolatrice programmabile, prima per la famiglia logistica e poi per $\mu \sin(\pi x)$, e spiegò l'universalità con l'operatore di rinormalizzazione [@feigenbaum1978]. Coullet e Tresser trovarono per conto loro la stessa spiegazione. Lanford dimostrò l'esistenza del punto fisso e la sua iperbolicità con un calcolatore [@lanford1982]. La monografia di de Melo e van Strien [@demelo1993] raccoglie la teoria reale delle applicazioni unimodali fino ai primi anni novanta.

## Dove porta

Il Capitolo 5 studia la biforcazione flip e la sella-nodo in famiglie generali a un parametro, e questo spiega la nascita dei cicli della @sec:logi-period-doubling e della finestra del periodo tre. Per $\mu > 4$ i punti che restano in $[0, 1]$ formano un insieme di Cantor sul quale l'applicazione logistica è coniugata allo shift su due simboli, e il Capitolo 8 sviluppa gli strumenti per questo. Il Capitolo 10 misura il caos della famiglia logistica con la sua entropia topologica e il suo esponente di Ljapunov, e incontra i parametri con una misura invariante assolutamente continua. Il volume sulla biologia matematica usa l'applicazione logistica e le sue parenti come modelli di popolazioni con generazioni separate.

## Altri libri

[@devaney2003] tratta la famiglia logistica, il teorema di Sharkovskii, la derivata di Schwarz e il kneading al livello di questo capitolo, con molte figure. [@strogatz2018, Capitolo 10] introduce l'applicazione logistica, il raddoppio del periodo e le costanti di Feigenbaum attraverso esperimenti numerici, con la rinormalizzazione spiegata da un calcolo. [@demelo1993] è il riferimento per la teoria delle applicazioni unimodali: la teoria del kneading, il teorema di Singer, l'assenza di intervalli erranti e la rinormalizzazione.

Mathlib ha i punti periodici di un'applicazione come `Function.IsPeriodicPt` e il periodo minimo come `Function.minimalPeriod`, che è $0$ per un punto non periodico [@mathlib2026]. `Function.IsPeriodicPt.minimalPeriod_dvd` dice che ogni periodo è un multiplo del minimo, come nel @lem:orb-prime-period. `Function.minimalPeriod_eq_prime` dice che un punto che non è fisso e ritorna dopo un numero primo $p$ di passi ha periodo minimo $p$. L'@exr:logi-lean lo usa. Gli intervalli nella dimostrazione del @thm:logi-period-three vengono da `intermediate_value_Icc`. Il teorema di Sharkovskii, il teorema di Singer e le costanti di Feigenbaum non sono in Mathlib.
