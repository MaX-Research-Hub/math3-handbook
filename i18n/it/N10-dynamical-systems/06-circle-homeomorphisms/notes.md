---
title: Note
source: content/N10-dynamical-systems/06-circle-homeomorphisms/notes.md
source_hash: "54d37f59"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré incontrò le applicazioni della circonferenza nella terza parte della sua memoria sulle curve definite da equazioni differenziali [@poincare1885]. Un flusso sul toro senza punti di equilibrio ha una curva chiusa che ogni curva integrale attraversa, e l'applicazione di ritorno su questa curva è un omeomorfismo della circonferenza. Poincaré definì la sua rotazione media, dimostrò che non dipende dal punto iniziale e mostrò che è razionale se e solo se esiste una curva integrale chiusa. Per un numero irrazionale dimostrò che le orbite sono ordinate come quelle di una rotazione, e si chiese se l'insieme limite di un'orbita sia sempre tutta la circonferenza.

Denjoy rispose alla domanda nel 1932 [@denjoy1932]. Dimostrò che la risposta è affermativa quando l'applicazione di ritorno ha una derivata a variazione limitata, e costruì un'applicazione di classe $C^1$ con un intervallo errante, per la quale la risposta è negativa. La dimostrazione del @thm:rotn-denjoy segue la sua idea di confrontare le derivate di $f^q$ sugli archi fino al ritorno più vicino.

Arnold tornò alle applicazioni della circonferenza nel 1961 [@arnold1961], nell'articolo che avviò il suo lavoro sui denominatori piccoli. Studiò la famiglia $x \mapsto x + \omega + \varepsilon \sin 2\pi x$ e tracciò le regioni del numero di rotazione razionale che ora si chiamano lingue di Arnold. Dimostrò che un'applicazione analitica vicina a una rotazione con numero di rotazione diofanteo le è coniugata in modo analitico. Herman eliminò la condizione di vicinanza per le applicazioni lisce in una lunga memoria [@herman1979]. Yoccoz completò il quadro negli anni ottanta, con la condizione aritmetica esatta e con le applicazioni che hanno punti critici [@demelo1993]. Per $K = 1$ la scala della famiglia di Arnold è completa: Świątek dimostrò che i parametri con numero di rotazione irrazionale hanno misura $0$ [@swiatek1988].

Il teorema delle tre distanze fu congetturato da Steinhaus. Vera Sós, Stanisław Świerczkowski e altri lo dimostrarono intorno al 1958 [@swierczkowski1958], e da allora ne esistono molte dimostrazioni.

## Dove porta

Il Capitolo 5 incontra di nuovo la circonferenza, come circonferenza invariante nata in una biforcazione di Neimark-Sacker, e l'applicazione su quella circonferenza ha un numero di rotazione. La famiglia di Arnold è il modello più semplice di un oscillatore forzato, e le sue lingue ricompaiono ovunque due ritmi interagiscano, dal cuore ai circuiti elettronici. Il Capitolo 11 dimostra che una rotazione irrazionale è unicamente ergodica: ogni orbita passa in un arco una frazione di tempo uguale alla sua lunghezza. Con il @thm:rotn-poincare, lo stesso vale per ogni omeomorfismo della circonferenza con numero di rotazione irrazionale. Le frazioni continue della @sec:rotn-link-t1 ricompaiono nei denominatori piccoli della teoria di Kolmogorov, Arnold e Moser per le applicazioni a torsione del Capitolo 12.

## Altri libri

[@devaney2003] tratta gli omeomorfismi della circonferenza, il numero di rotazione e il teorema di Denjoy al livello di questo capitolo, con la famiglia di Arnold come esempio. [@strogatz2018, Sezione 8.6] studia i flussi sul toro e l'aggancio di fase di due oscillatori accoppiati, con molte applicazioni. [@demelo1993, Capitolo I] è la monografia di riferimento: dimostra il teorema di Denjoy, il teorema di Yoccoz per applicazioni con punti critici e i risultati sulla regolarità della coniugazione.

Mathlib ha i sollevamenti delle applicazioni della circonferenza di grado $1$ come tipo `CircleDeg1Lift`, con il numero di traslazione `CircleDeg1Lift.translationNumber`, il numero $\rho(F)$ della @def:rotn-rotation-number [@mathlib2026]. `translationNumber_conj_eq` è la @prop:rotn-conjugacy per i sollevamenti, `translationNumber_pow` dà $\rho(F^n) = n\rho(F)$, e `translationNumber_eq_of_dist_bounded` dice che due sollevamenti le cui iterate restano a distanza limitata hanno lo stesso numero di traslazione, come nell'@exr:rotn-semiconjugate-rho. `translationNumber_eq_rat_iff` è la prima parte del @thm:rotn-rational, e `translationNumber_mono` è la prima parte della @prop:rotn-continuity. L'@exr:rotn-lean usa `translationNumber_translate`. La classificazione di Poincaré e il teorema di Denjoy non sono in Mathlib.
