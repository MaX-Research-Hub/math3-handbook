---
title: Note
source: content/N1-calculus/04-series/notes.md
source_hash: "9e3c88ac"
translator: agent
reviewed_by: ""
---

## Storia

Le somme di infiniti termini sono antiche. Archimede trovò l'area di un segmento parabolico mediante una serie geometrica di ragione $\tfrac14$, e ragionò con somme finite e una stima del resto, che è il metodo della @prop:ser-tail. Nicole Oresme, a Parigi intorno al 1350, lavorò sulle serie infinite. Diede il raggruppamento della @prop:harmonic-diverges, con blocchi di 2, 4, 8 termini, ciascuno dei quali aggiunge almeno $\tfrac12$ [@oconnor2003o]. La dimostrazione fu dimenticata e riscoperta nel Seicento.

Nel Settecento Eulero e i suoi contemporanei facevano calcoli con le serie con grande libertà. Eulero trovò $\sum 1/n^2 = \pi^2/6$ nel 1734, e scrisse anche somme per serie divergenti come $1 - 1 + 1 - \cdots = \tfrac12$. Augustin-Louis Cauchy pose fine a questa pratica nel suo *Cours d'analyse* del 1821, scritto per gli studenti dell'École Polytechnique [@bradley2009]. Definì la somma di una serie come il limite delle sue somme parziali e chiamò divergente una serie priva di tale limite. Dimostrò il criterio della radice, il criterio del rapporto, il criterio di condensazione e il teorema sui prodotti di serie assolutamente convergenti [@oconnor1997c]. I criteri di questo capitolo sono in gran parte suoi. Il criterio della @prop:ser-cauchy compare anch'esso nel *Cours*, ma senza una dimostrazione completa; una dimostrazione richiede la completezza dei numeri reali, che fu resa precisa circa cinquant'anni dopo.

Il riordinamento della @sec:series-absolute che dimezza la somma della serie armonica a segni alterni è dovuto a Dirichlet nel 1837. Bernhard Riemann dimostrò il @thm:riemann-rearrangement nella sua tesi di abilitazione del 1854 sulla rappresentazione delle funzioni mediante serie trigonometriche, pubblicata dopo la sua morte [@oconnor1998r]. Franz Mertens dimostrò la forma più forte del teorema sul prodotto nel 1875 [@mertens1875].

L'@exr:ser-primes, di livello 4, risale a Eulero, che nel 1737 notò che la somma dei reciproci dei numeri primi diverge. La breve dimostrazione seguita dall'esercizio è di Paul Erdős (1938) ed è una delle dimostrazioni raccolte in [@aigner2018, Capitolo 1].

## Dove porta questo capitolo

Il Capitolo 12 trasforma il confronto della @fig:ser-harmonic-integral nel criterio dell'integrale, che confronta una serie con un integrale improprio. Il Capitolo 14 studia serie i cui termini sono funzioni e si chiede quando la somma di funzioni continue è continua. Il Capitolo 15 costruisce le serie di potenze $\sum a_n x^n$ e si chiede per quali $x$ convergono; i criteri del rapporto e della radice della @sec:series-ratio-root danno la risposta, un raggio di convergenza. Il Capitolo 16 definisce $\exp$, $\sin$ e $\cos$ mediante serie di potenze, dimostra $E(x)E(y) = E(x + y)$ con il @thm:cauchy-product come nell'@ex:ser-cauchy-exp, e dimostra le somme $\ln 2$ e $\pi/4$ che questo capitolo si limita a citare. Le stime dell'errore dell'@alg:series-sum e del criterio delle serie a segni alterni riappaiono nel Capitolo 13 e ovunque un programma calcoli una funzione dalla sua serie.

## Altri libri

[@abbott2015, Capitolo 2] tratta le serie insieme alle successioni, e la sua prima sezione si apre con il riordinamento della serie armonica a segni alterni come avvertimento. [@rudin1976, Capitolo 3] è più breve e enuncia i criteri della radice e del rapporto con il limite superiore, così che valgano anche quando i limiti di questo capitolo non esistono. [@knopp1990] è un vasto libro classico sulle serie, con molti criteri ed esempi in più. [@hairer2008, Capitolo III] racconta la storia delle serie con i calcoli originali di Eulero e Cauchy.
