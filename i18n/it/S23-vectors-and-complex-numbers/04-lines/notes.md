---
title: Note
source: content/S23-vectors-and-complex-numbers/04-lines/notes.md
source_hash: "e89bcdd5"
translator: agent
reviewed_by: ""
---

## Storia

Che un'equazione del primo grado in $x$ e $y$ descriva una retta è uno dei primi risultati della geometria analitica. Pierre de Fermat lo dimostrò in un breve lavoro scritto intorno al 1636, e René Cartesio pubblicò la sua *Géométrie* nel 1637 [@stillwell2010, Capitolo 7]. Entrambi indicavano i punti con dei numeri, ma nessuno dei due usò vettori. Una retta era l'insieme dei punti i cui numeri soddisfano un'equazione, come nella @prop:line-normal-equation.

La forma vettoriale $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ arrivò due secoli dopo, con il calcolo vettoriale. Hermann Grassmann faceva calcoli con punti e segmenti orientati nel suo libro del 1844 [@crowe1967]. Josiah Willard Gibbs scrisse il prodotto scalare con un punto, come facciamo noi. Fece stampare in proprio i suoi *Elements of Vector Analysis* nel 1881 e nel 1884, per i suoi studenti a Yale [@crowe1967]. Da lì la notazione di questo capitolo passò nei manuali di fisica e di ingegneria.

## Dove porta questo capitolo

Nel Capitolo 5 l'equazione vettoriale di una retta funziona nello spazio senza modifiche: i vettori ricevono una terza componente. L'equazione $n_1 x + n_2 y = c$ non resta una retta nello spazio. Con un terzo termine, $n_1 x + n_2 y + n_3 z = c$ descrive un piano, e la dimostrazione del @thm:distance-point-line dà la distanza da un punto a un piano.

In fisica, $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ è un moto a velocità costante $\mathbf{d}$, come per la nave. Nell'analisi, la posizione $\mathbf{r}(t)$ può dipendere da $t$ in altri modi, e il punto si muove allora lungo una curva. La grafica al computer manda raggi di luce dall'occhio lungo le rette $\mathbf{a} + t\mathbf{d}$ con $t \ge 0$, e trova dove ogni raggio incontra per la prima volta un oggetto. In A1, *Algebra lineare*, le rette e i piani per l'origine diventano i primi esempi di sottospazi, e il piede della perpendicolare diventa la proiezione su un sottospazio.

## Altri libri

Gelfand, Glagoleva e Kirillov [@gelfand1990] insegnano le coordinate nel piano e nello spazio a studenti delle superiori, con molti problemi. Strang e Herman [@strang2016, Sezione 2.5] trattano rette e piani in forma vettoriale, nello spazio come nel piano. Rusczyk [@rusczyk2009] contiene problemi su rette e vettori a livello di gare di matematica. Coxeter e Greitzer [@coxeter1967] dimostrano fatti sulle rette di un triangolo senza coordinate; l'@exr:bisectors-meet ne dimostra uno con i vettori.
