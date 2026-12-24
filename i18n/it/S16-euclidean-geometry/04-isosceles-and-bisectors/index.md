---
title: Triangoli isosceli e asse del segmento
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/index.md
source_hash: "f347225f"
translator: agent
reviewed_by: ""
---

Due città $A$ e $B$ si trovano dalla stessa parte di una ferrovia rettilinea. La società delle ferrovie vuole una stazione $S$ sulla linea, alla stessa distanza dalle due città (@fig:iso-opening). Dove la deve mettere? Si può sempre costruire? E quale punto della ferrovia è più vicino alla città $A$?

::: figure fig:iso-opening {fig=s16-iso-opening width=0.8}
Due città $A$ e $B$ e una ferrovia rettilinea $r$. La linea tratteggiata è l'insieme dei punti equidistanti da $A$ e $B$. La stazione $S$ è dove questa linea incontra la ferrovia, e $SA = SB$.
:::

Puoi trovare $S$ per tentativi: fai scorrere un punto lungo la ferrovia e misura. Questo capitolo dà una risposta migliore. I punti equidistanti da $A$ e $B$ formano una retta, e $S$ è dove questa retta incontra la ferrovia. Lungo la strada il capitolo dimostra l'inverso del teorema sugli angoli alla base e confronta i lati e gli angoli di un triangolo. Mostra inoltre che la perpendicolare è il percorso più breve da un punto a una retta. E dimostra la disuguaglianza triangolare: in un triangolo, ogni lato è più corto della somma degli altri due.

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare che un triangolo con due angoli uguali è isoscele;
2. ordinare i lati di un triangolo in base ai suoi angoli, e gli angoli in base ai suoi lati;
3. dimostrare la disuguaglianza triangolare e usarla per stabilire se tre lunghezze formano un triangolo;
4. dimostrare che la perpendicolare da un punto a una retta è il segmento più breve verso la retta, e usare il criterio IC (ipotenusa-cateto) per i triangoli rettangoli;
5. descrivere l'asse del segmento e la bisettrice come luoghi geometrici, e dimostrare per ciascuno tutti e due i versi.

## Che cosa ti serve

Ti servono i Capitoli 1-3. Dal Capitolo 1: i quattro assiomi, le dimostrazioni su due colonne e l'inverso di un enunciato. Dai Capitoli 2 e 3: l'assioma LAL, i criteri ALA, LLL e AAL, il teorema sugli angoli alla base, la disuguaglianza dell'angolo esterno e la somma degli angoli di un triangolo. Da S12 Geometria e trasformazioni ti servono i termini asse del segmento, bisettrice e punto medio, e la costruzione dell'asse del segmento con riga e compasso.

::: note {for=teachers}
Il capitolo segue Euclide I.6 e I.18-I.20 [@heath1908], con la notazione di Kiselev [@kiselev2006]. Le prime tre sezioni riguardano un triangolo; le ultime tre riguardano distanze e luoghi geometrici. La dimostrazione della disuguaglianza triangolare nella Sezione 3 è breve, ma gli studenti trovano difficile inventare il punto ausiliario $D$. Chiedi loro prima perché un percorso rettilineo dovrebbe essere più breve, e fa' vedere loro che è un fatto sugli angoli. Nelle Sezioni 5 e 6 insisti sui due versi di una dimostrazione su un luogo geometrico (@pit:iso-one-direction). La condizione sui piedi nel teorema della bisettrice può essere lasciata agli studenti più forti. Le Sezioni 1 e 2 stanno in una lezione, le Sezioni 3 e 4 una lezione ciascuna, e le Sezioni 5 e 6 una lezione insieme.
:::
