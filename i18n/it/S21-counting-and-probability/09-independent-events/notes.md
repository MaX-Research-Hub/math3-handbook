---
title: Note
source: content/S21-counting-and-probability/09-independent-events/notes.md
source_hash: "5117b611"
translator: agent
reviewed_by: ""
---

## Storia

Nell'estate del 1654 Blaise Pascal e Pierre de Fermat si scrissero cinque lettere a proposito di giochi d'azzardo [@oconnor1996p]. Uno dei problemi era stabilire quante volte si deve lanciare una coppia di dadi per aspettarsi un doppio sei. In una lettera a Fermat del luglio 1654, Pascal raccontò la storia di de Méré [@fermat1679, p. 181]. De Méré sapeva che scommettere su un sei con un dado in 4 lanci dà un vantaggio di 671 a 625. Sapeva anche che scommettere su un doppio sei con due dadi in 24 lanci è svantaggioso, benché 24 stia a 36 come 4 sta a 6. Secondo Pascal, questo fu il suo grande scandalo: lo spinse a dire che le proposizioni non erano costanti e che l'aritmetica si contraddiceva [@fermat1679, p. 181]. I numeri 671 e 625 sono il numeratore di $1 - \left(\frac{5}{6}\right)^4$ e di $\left(\frac{5}{6}\right)^4$, su 1296.

Abraham de Moivre diede le definizioni a parole nell'introduzione della sua *Doctrine of Chances* [@demoivre1738]. Per lui, due eventi sono indipendenti «quando non hanno nessuna connessione l'uno con l'altro». Allora «il verificarsi dell'uno non favorisce né ostacola il verificarsi dell'altro». Gli eventi dipendenti sono quelli in cui «la probabilità che uno si verifichi viene alterata dal verificarsi dell'altro». Moltiplicò poi le probabilità di eventi indipendenti, come nella @sec:idp-repeat.

Andrej Kolmogorov diede la definizione tramite la regola del prodotto, per due eventi e per un numero finito qualsiasi di eventi, nel libro del 1933 che fondò la probabilità su assiomi [@kolmogorov1933]. Sono la @def:idp-independent e la @def:idp-mutual.

## Dove porta questo capitolo

Il Capitolo 10 usa la probabilità condizionata per invertire la notizia. Lì il risultato di un test medico dipende dalla malattia, e deve essere così: i due eventi non sono indipendenti. Il Capitolo 12 conta i cammini di un albero di $n$ prove indipendenti, come nell'@ex:idp-three-shots, e trova la distribuzione binomiale. In P1, *Probabilità*, la definizione della @def:idp-mutual è alla base dell'indipendenza per uno spazio di probabilità qualsiasi, la stessa regola del prodotto definisce variabili aleatorie indipendenti, e le prove indipendenti diventano spazi prodotto.

## Altri libri

Grinstead e Snell trattano gli eventi indipendenti nel capitolo sulla probabilità condizionata, con molti esercizi [@grinstead1997]. Blitzstein e Hwang trattano l'indipendenza degli eventi nel Capitolo 2, e avvertono che l'indipendenza a due a due non basta [@blitzstein2019]. Feller tratta la probabilità condizionata e l'indipendenza nel Capitolo V, e le prove indipendenti ripetute subito dopo [@feller1968].
