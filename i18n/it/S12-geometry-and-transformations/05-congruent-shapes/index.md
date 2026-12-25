---
title: "Stessa forma, stesse dimensioni: la congruenza"
source: content/S12-geometry-and-transformations/05-congruent-shapes/index.md
source_hash: "64eb8a3f"
translator: agent
reviewed_by: ""
---

Una costruttrice realizza telai con aste e bulloni. Un telaio di tre aste è rigido: spingilo su un vertice e conserva la sua forma. Un telaio di quattro aste non è rigido. Una leggera spinta su un vertice trasforma il quadrato in una forma obliqua con gli stessi quattro lati, come nella @fig:cng-opening.

::: figure fig:cng-opening {fig=s12-cng-opening width=0.85}
Telai di aste con un bullone a ciascun vertice. Il triangolo di aste 4, 3 e 3 conserva la sua forma. Il quadrato di quattro aste di 3 può essere spinto fino a diventare una forma obliqua con gli stessi quattro lati.
:::

Perché tre aste fissano la forma, mentre quattro no? Le lunghezze dei tre lati di un triangolo fissano tutti i suoi angoli. Questo è un teorema, e in questo capitolo lo dimostriamo. Ponti, tetti e gru usano triangoli d'acciaio proprio per questo motivo.

Nel Capitolo 3 hai costruito triangoli a partire da tre lati, da due lati e l'angolo compreso, e da un lato e due angoli. Ogni volta si otteneva un solo triangolo. In questo capitolo dimostri che due triangoli con tali parti uguali sono copie l'una dell'altra. Poi usi questi criteri per dimostrare le costruzioni del Capitolo 3 e le proprietà dei quadrilateri che hai misurato in S7.

::: note {for=teachers}
Due figure sono congruenti quando traslazioni, simmetrie assiali e rotazioni portano l'una sull'altra. Il capitolo prende come dati due fatti: i movimenti conservano lunghezze e angoli (Capitolo 4), e il fatto del goniometro (Capitolo 1). Con i movimenti dimostra i criteri LAL e ALA, seguendo la Proposizione I.4 di Euclide. Poi dimostra con il criterio LAL gli angoli alla base di un triangolo isoscele, la proprietà dell'asse del segmento e il criterio LLL. Gli errori più comuni sono leggere le lettere di $ABC \cong DEF$ nell'ordine sbagliato, usare AAA o LLA come criterio, e considerare congruenti due triangoli solo perché si assomigliano. Kiselev [@kiselev2006] presenta gli stessi criteri nello stesso ordine, e Jacobs [@jacobs2003] propone molti esercizi con figure già segnate.
:::

## Obiettivi

Dopo questo capitolo saprai:

- dire quando due figure sono congruenti e nominare i lati e gli angoli corrispondenti dall'ordine delle lettere;
- dimostrare che due triangoli sono congruenti con i criteri LAL, ALA e LLL, e spiegare perché AAA e LLA non sono criteri;
- dimostrare che gli angoli alla base di un triangolo isoscele sono uguali, e l'inverso;
- dimostrare che un punto appartiene all'asse del segmento $AB$ esattamente quando è equidistante da $A$ e da $B$, e usare questo per spiegare le costruzioni del Capitolo 3;
- dimostrare proprietà relative a lati, angoli e diagonali di parallelogrammi, rettangoli, rombi e aquiloni.

## Prima di cominciare

Dal Capitolo 4 ti servono le [[rigid-motion|isometrie]]: la [[translation|traslazione]], la [[reflection-in-a-line|simmetria assiale]] e la [[rotation-about-a-point|rotazione]]. Ti serve anche il fatto che conservano lunghezze e angoli (@prop:mov-basic). Dal Capitolo 1 ti servono gli [[alternate-angles|angoli alterni interni]] su rette parallele e il fatto del goniometro. Dal Capitolo 3 ti servono l'[[perpendicular-bisector|asse del segmento]], il [[midpoint|punto medio]] e la [[angle-bisector|bisettrice]]. Da S7, Capitolo 3 ti servono il [[isosceles-triangle|triangolo isoscele]], il [[parallelogram|parallelogramma]], il [[rectangle|rettangolo]], il [[rhombus|rombo]] e il [[kite|aquilone]].
