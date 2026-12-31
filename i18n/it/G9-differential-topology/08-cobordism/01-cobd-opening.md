---
title: Un paio di pantaloni
source: content/G9-differential-topology/08-cobordism/01-cobd-opening.md
source_hash: "d4f47098"
translator: agent
reviewed_by: ""
---

La circonferenza $M$ e le due circonferenze di $M'$ nella @fig:cobd-opening sono varietà diverse, e nessuna equivalenza omotopica le collega. Ma la superficie $W$ mette in relazione una con l'altra. Diciamo che due varietà chiuse della stessa dimensione sono *cobordanti* se formano insieme il bordo di una varietà compatta. Quanto dimentica questa relazione, e quanto conserva?

## Quanto dimentica

Dimentica il numero delle componenti, come mostrano i pantaloni. Dimentica anche il gruppo fondamentale. Taglia un toro lungo una circonferenza che non lo separa e chiudi i due fori con dischi. Il risultato è una sfera. Se facciamo questo processo lentamente, il toro e la sfera sono gli estremi di una 3-varietà compatta. Per vederla, prendi la palla con un manico, il cui bordo è il toro, e togli da essa una palla aperta piccola.

Dimentica perfino che la circonferenza ci sia. Una circonferenza è il bordo di un disco. Quindi una circonferenza è cobordante alla varietà vuota, che non ha punti. Lo stesso vale per ogni sfera e per ogni varietà chiusa che è il bordo di una compatta.

## Quanto conserva

Un singolo punto non è il bordo di una 1-varietà compatta, poiché ogni 1-varietà compatta ha un numero pari di punti di bordo (@prop:pou-one-manifolds). Quindi un punto e nessun punto non sono cobordanti. Questo è il conteggio modulo 2 del Capitolo 3. Con un segno in ogni punto, il conteggio del Capitolo 4 è conservato come intero.

In dimensione 2 il primo esempio è il piano proiettivo. Non è il bordo di una 3-varietà compatta: la [[euler-characteristic-of-manifold|caratteristica di Eulero]] di un bordo è pari, come abbiamo visto dopo il @thm:hndl-duality, e $\chi(\mathbb{R}P^2) = 1$. In dimensione 4 il piano $\mathbb{C}P^2$ non è nemmeno un bordo lui. Una varietà chiusa orientabile di dimensione $4k$ ha un secondo numero, la segnatura della sua forma di intersezione. Vedremo che questo numero è $0$ per ogni bordo.

Quindi la relazione è grossolana, ma non rende tutte le varietà uguali. Il vantaggio è che possiamo calcolare con essa, poiché le classi in ogni dimensione formano un gruppo abeliano. I gruppi sono finiti se dimentichiamo le orientazioni, e sono tutti noti.

## Due modi di usarla

Ci sono due motivi per studiare una relazione così grossolana. Il primo riguarda gli invarianti. Un numero che è additivo e non cambia per cobordismo va calcolato solo sui generatori del gruppo. Hirzebruch dimostrò il suo teorema della segnatura in questo modo, e il Capitolo 10 ha bisogno di questo teorema in dimensione 8.

Il secondo motivo è una traduzione. Le classi di omotopia di applicazioni in una sfera sono classi di cobordismo di sottovarietà con framing (Sezione 8.4). Thom lesse questo nella direzione opposta e calcolò i gruppi di cobordismo a partire dalle classi di omotopia di applicazioni in uno spazio speciale (Sezione 8.5).

::: check chk:cobd-opening
1. Descrivi una superficie compatta il cui bordo abbia due circonferenze in alto e due in basso. Può avere due componenti? Può essere connessa?
2. Tre punti e un punto sono cobordanti. Disegna una 1-varietà compatta che lo mostri. Quante componenti ha?
3. Perché il nastro di Möbius non è un cobordismo tra due circonferenze? Di quali 1-varietà chiuse è un cobordismo?
:::
