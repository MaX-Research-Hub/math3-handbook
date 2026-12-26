---
title: Note
source: content/N7-functional-analysis/07-weak-topologies/notes.md
source_hash: "08faa919"
translator: agent
reviewed_by: ""
---

## Storia

Hilbert usò la convergenza debole nel 1906, nella quarta comunicazione sulle equazioni integrali, per le forme limitate in infinite variabili [@hilbert1906]. Riesz dimostrò nel 1909 che i funzionali limitati su $C[a, b]$ sono integrali di Stieltjes [@riesz1909], quindi la convergenza debole\* della Sezione 7.4 divenne una convergenza di funzioni a variazione limitata. Helly dimostrò nel 1912 che una successione limitata di funzioni monotone ha una sottosuccessione convergente in ogni punto [@helly1912]. Con il teorema di Riesz, questa è una forma della @prop:wtop-sequential per $C[a, b]^*$.

Il libro di Banach del 1932 studiò la convergenza debole di successioni e la convergenza debole\* di funzionali, e dimostrò che una successione limitata di funzionali su uno spazio separabile ha una sottosuccessione debolmente\* convergente [@banach1932]. Mazur dimostrò nel 1933 che gli insiemi chiusi e convessi sono separati dai punti esterni, e ne ricavò le conseguenze per gli insiemi chiusi e convessi [@mazur1933]. Tychonoff dimostrò nel 1935 che ogni prodotto di spazi compatti è compatto [@tychonoff1935].

Goldstine dimostrò nel 1938 che l'immagine della palla è debolmente\* densa nella palla del biduale [@goldstine1938]. Alaoglu dimostrò nel 1940 che la palla duale è compatta nella topologia debole\* [@alaoglu1940]. Krein e Milman dimostrarono nello stesso anno che un insieme convesso compatto nella topologia debole\* in uno spazio duale è l'inviluppo convesso chiuso dei suoi punti estremi [@kreinmilman1940]. De Branges diede la dimostrazione del teorema di Stone-Weierstrass della Sezione 7.7 nel 1959 [@debranges1959].

## Dove porta

Il Capitolo 9 mostra che un operatore compatto manda successioni debolmente convergenti in successioni convergenti in norma. Il Capitolo 11 mette la topologia debole\* sull'insieme dei caratteri di un'algebra di Banach commutativa, e il teorema di Banach-Alaoglu ne fa uno spazio compatto. Il Capitolo 12 colloca le topologie debole e debole\* tra gli spazi localmente convessi.

Le misure invarianti della Sezione 7.5 sono l'inizio della teoria ergodica, in N16. Il metodo diretto della Sezione 7.6 è un primo passo verso le soluzioni deboli delle equazioni ellittiche di N11.

## Altri libri

[@brezis2011, Capitolo 3] tratta le topologie debole e debole\*, il teorema di Banach-Alaoglu, gli spazi riflessivi e separabili e il lemma di Mazur, con le applicazioni alla minimizzazione. [@folland1999, Sezione 5.4] dimostra il teorema di Alaoglu con il teorema di Tychonoff, come nella Sezione 7.5. [@albiackalton2016, Capitolo 2] dimostra il teorema di Schur su $\ell^1$.

Mathlib ha la topologia debole di uno spazio come `WeakSpace` e la topologia debole\* del duale come `WeakDual` [@mathlib2026]. Il teorema di Banach-Alaoglu è `WeakDual.isCompact_closedBall`, con la forma polare `WeakDual.isCompact_polar` e l'insieme polare `WeakDual.polar`. Per uno spazio separabile, `WeakDual.isSeqCompact_closedBall` dà la compattezza sequenziale della @prop:wtop-sequential. L'inviluppo convesso chiuso è `closedConvexHull`, e i punti estremi di un insieme sono `Set.extremePoints`. Il teorema di Krein-Milman è `closure_convexHull_extremePoints`, con `IsCompact.extremePoints_nonempty` per l'esistenza di un punto estremo. Mathlib lo enuncia in ogni spazio di Hausdorff localmente convesso, che contiene entrambi i casi del @thm:wtop-krein-milman.
