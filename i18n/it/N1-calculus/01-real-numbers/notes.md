---
title: Note
source: content/N1-calculus/01-real-numbers/notes.md
source_hash: "f47e9b11"
translator: agent
reviewed_by: ""
---

## Storia

I Greci conoscevano il buco della @sec:rationals-not-enough. I pitagorici scoprirono che il lato e la diagonale di un quadrato non hanno una misura comune, ed Eudosso, nel IV secolo a.C., costruì una teoria dei rapporti tra lunghezze che funziona per tali coppie. La sua definizione di rapporti uguali, che Euclide dà nel Libro V degli *Elementi*, confronta due rapporti attraverso tutte le frazioni che stanno sotto e sopra di essi. È vicina all'idea di un taglio. La proprietà archimedea è anteriore ad Archimede: egli la attribuisce a geometri precedenti, ed Euclide la enuncia come Definizione 4 del Libro V.

Per duemila anni i matematici usarono i numeri reali senza una definizione. Simon Stevin scrisse i decimali nel 1585 e trattò ogni lunghezza come un numero. L'analisi nel XVII e XVIII secolo prese la retta come data. Augustin-Louis Cauchy fondò l'analisi sui limiti nel 1821, ma suppose senza dimostrazione che una successione i cui termini si avvicinano tra loro abbia un limite. Bernard Bolzano dimostrò nel 1817 che un insieme limitato ha un estremo superiore, con una dimostrazione che supponeva anch'essa ciò che voleva dimostrare. La storia di questi tentativi è raccontata in [@oconnor2005a].

Le definizioni arrivarono in un solo anno. Nel 1872 Richard Dedekind pubblicò i suoi tagli [@dedekind1872], e Georg Cantor, Eduard Heine e Charles Méray (che aveva già la sua versione nel 1869) diedero la costruzione per successioni di razionali. La dimostrazione di Cantor che $\mathbb{R}$ non è numerabile seguì nel 1874 [@cantor1874]. Apparve in un articolo sui numeri algebrici, e il suo risultato principale era che i numeri algebrici sono numerabili, quindi esistono numeri trascendenti. David Hilbert elencò gli assiomi di un campo ordinato completo nel 1900 e chiese una dimostrazione che non si contraddicano a vicenda.

## Dove porta questo capitolo

Il Capitolo 2 usa il valore assoluto e la proprietà archimedea in ogni dimostrazione di un limite: la distanza $\lvert a_n - L \rvert$ deve diventare minore di ogni $\varepsilon > 0$. Il Capitolo 3 trasforma la completezza in teoremi sulle successioni. Una successione limitata crescente converge al suo estremo superiore, una successione limitata ha una sottosuccessione convergente, e una successione i cui termini si avvicinano tra loro converge. Il Capitolo 6 usa di nuovo la completezza per il teorema dei valori intermedi, la cui dimostrazione è una bisezione come l'@alg:reals-bisection-sqrt, e per il teorema secondo cui una funzione continua su $[a, b]$ ha un massimo. Nei volumi successivi il completamento di $\mathbb{Q}$ per successioni di Cauchy diventa il completamento di uno spazio metrico qualsiasi, e il taglio diventa uno strumento della teoria dell'ordine.

## Altri libri

[@abbott2015, Capitolo 1] comincia, come questo capitolo, dall'irrazionalità di $\sqrt{2}$, e contiene una sezione chiara sull'argomento di Cantor. [@spivak2008, Capitoli 1, 8 e 27-29] enuncia con cura gli assiomi del campo ordinato, dimostra le conseguenze in dettaglio, e costruisce $\mathbb{R}$ per tagli alla fine del libro. [@rudin1976, Capitolo 1] è breve e completo, e la sua appendice svolge la costruzione per tagli che l'@exr:reals-dedekind richiede.
