---
title: Simmetrie di una figura
source: content/A3-groups/01-symmetries/01-grp-symmetries.md
source_hash: "e4f6728c"
translator: agent
reviewed_by: ""
---

Un quadrato appare uguale dopo un quarto di giro, e anche dopo una riflessione rispetto a una diagonale. Questa sezione conta tali movimenti per un quadrato, un triangolo e un fiocco di neve. Poi dispone i movimenti del triangolo in una tabella, e la tabella mostra le regole che la sezione successiva trasforma negli assiomi di un gruppo.

## Movimenti che lasciano una figura al suo posto

Ritaglia un quadrato di carta e inseriscilo in un foro quadrato della stessa dimensione. In quanti modi puoi prenderlo e rimetterlo in modo che riempia di nuovo il foro? Puoi ruotarlo di $0$, $90$, $180$ o $270$ gradi. Puoi anche girarlo, e allora compaiono altre quattro posizioni. Per distinguere le posizioni, scrivi i numeri da 1 a 4 agli angoli. Il foro ha quattro posti fissi, e un movimento manda l'angolo di ogni posto in un altro posto.

::: definition def:grp-symmetry (Simmetria di una figura)
Sia $F$ un insieme di punti del piano. Una **simmetria** di $F$ è una biiezione $g$ del piano in sé che conserva tutte le distanze, $|g(P) - g(Q)| = |P - Q|$ per ogni coppia di punti $P$ e $Q$, e che manda $F$ su $F$.
:::

Le biiezioni del piano sono le funzioni che hanno un'inversa (@thm:bijective-iff-inverse). Una simmetria muove tutto il piano, non solo la figura. Una rotazione del quadrato di $90$ gradi attorno al suo centro è una simmetria, così come la riflessione rispetto a una delle sue diagonali. Una traslazione del piano porta il quadrato fuori dal suo posto, quindi non è una simmetria del quadrato.

La figura all'inizio del capitolo, la @fig:grp-opening, disegna le otto simmetrie del quadrato. Chiamiamo $r$ la rotazione di $90$ gradi in senso antiorario e $s$ la riflessione rispetto alla diagonale per il posto 1. Leggi i nomi sotto i quadrati come istruzioni: $rs$ significa prima $s$, poi $r$. Questo ordine è l'ordine della composizione $f \circ g$ di funzioni (@def:composition), dove $g$ agisce per prima.

Perché sono esattamente otto? Una simmetria conserva le distanze, quindi conserva anche i segmenti del piano. Infatti un punto $M$ appartiene al segmento da $A$ a $B$ esattamente quando $|A - M| + |M - B| = |A - B|$, e questa equazione usa solo distanze. Un angolo del quadrato è un punto del quadrato che non è interno a nessun segmento contenuto nel quadrato. Quindi una simmetria manda angoli in angoli. Due angoli sono vicini quando la loro distanza è la lunghezza del lato, non quella della diagonale, quindi una simmetria manda anche vicini in vicini.

Ora conta. L'angolo 1 può andare in uno dei quattro posti. Il suo vicino 2 deve allora andare in uno dei due vicini di quel posto. Dopo queste due scelte anche l'immagine dell'angolo 3 è fissata: è l'altro vicino dell'immagine di 2. La @sec:grp-dihedral mostra che tre angoli non allineati fissano l'intera simmetria. Quindi ci sono al più $4 \cdot 2 = 8$ simmetrie, e la @fig:grp-opening ne mostra otto.

## Composizione di due simmetrie

Se $g$ e $h$ sono simmetrie di $F$, anche la loro composta $gh = g \circ h$ lo è. È una biiezione (@cor:fun-comp-bijective), conserva le distanze poiché le conservano $g$ e $h$, e manda $F$ su $F$. L'inversa $g^{-1}$ di una simmetria è ancora una simmetria. L'applicazione identità $e$ del piano è una simmetria di ogni figura.

Ora componi due simmetrie di un triangolo equilatero. Numera i suoi posti 1, 2, 3 in senso antiorario a partire dal vertice superiore. Sia $r$ la rotazione di $120$ gradi in senso antiorario e sia $s$ la riflessione rispetto all'asse verticale per il posto 1. La @fig:grp-compose-symmetries esegue $r$ e poi $s$. Il risultato lascia il vertice nel posto 2 dov'è e scambia gli altri due. Quindi $sr$ è la riflessione rispetto all'asse per il posto 2.

::: figure fig:grp-compose-symmetries {fig=a3-grp-compose-symmetries width=0.95}
Una rotazione seguita da una riflessione è una riflessione. Riga superiore: la rotazione $r$ di $120$ gradi, poi la riflessione $s$ rispetto all'asse verticale fisso. Riga inferiore: la riflessione rispetto all'asse per il posto 2 dà lo stesso triangolo in un solo passo, quindi $sr$ è quella riflessione. È uguale a $r^2 s$.
:::

L'altro ordine dà una simmetria diversa. Prima $s$ scambia i posti 2 e 3; poi $r$ ruota. Il vertice che era in 3 si trova nel posto 2 dopo $s$, e $r$ lo porta nel posto 3. Il vertice 1 va nel posto 2, e il vertice 2 nel posto 1. Quindi $rs$ fissa il vertice 3 ed è la riflessione rispetto all'asse per il posto 3. Quindi $rs \neq sr$: l'ordine dei movimenti conta.

::: example ex:grp-triangle-six (Le sei simmetrie di un triangolo)
L'argomento per il quadrato funziona anche per il triangolo. Ogni angolo è vicino a ogni altro angolo, quindi l'angolo 1 ha tre posti dove andare, e poi l'angolo 2 ne ha due. Le simmetrie sono quindi al più $3 \cdot 2 = 6$. Se ne trovano sei: le rotazioni $e$, $r$, $r^2$ di $0$, $120$ e $240$ gradi, e le tre riflessioni $s$, $rs$, $r^2 s$, una per l'asse di ciascun angolo.
:::

## La tabella del triangolo

Ogni prodotto di due delle sei simmetrie è ancora una delle sei. Una tabella elenca tutti i 36 prodotti in una volta. La @fig:grp-triangle-table mette il prodotto $ab$ nella riga di $a$ e nella colonna di $b$, con $b$ eseguito per primo.

::: figure fig:grp-triangle-table {fig=a3-grp-triangle-table width=0.6}
La tabella delle sei simmetrie di un triangolo equilatero. La riga $a$ e la colonna $b$ contengono $ab$, prima $b$ e poi $a$. Le rotazioni sono in blu e le riflessioni in arancione. Ogni riga e ogni colonna contengono ogni simmetria una volta, e la tabella non è simmetrica rispetto alla diagonale. La riga $s$ e la colonna $r$ contengono $r^2 s$, e la riga $r$ e la colonna $s$ contengono $rs$.
:::

La tabella mostra quattro regole, e ognuna vale per le simmetrie di ogni figura.

1. Ogni prodotto di due simmetrie è una simmetria.
2. Il risultato di tre movimenti di seguito non dipende da come li raggruppiamo: $(ab)c = a(bc)$. Entrambi i membri sono la composta delle tre applicazioni, e la composizione di funzioni è associativa (@prop:fun-comp-assoc).
3. L'identità $e$ non cambia nulla: la sua riga e la sua colonna ripetono le intestazioni.
4. Ogni simmetria si può annullare: ogni riga contiene $e$ una volta, e la colonna di quella $e$ è l'inversa.

La tabella mostra anche ciò che non è una regola. Il prodotto $ab$ può essere diverso da $ba$, come hanno mostrato $rs$ e $sr$. Una rotazione seguita da una rotazione è una rotazione, una riflessione seguita da una riflessione è una rotazione, e una rotazione e una riflessione danno una riflessione. Questo è lo schema a blocchi nella @fig:grp-triangle-table.

## Un fiocco di neve

Un fiocco di neve cresce con sei bracci uguali. La @fig:grp-snowflake ne disegna uno ideale. Le sue simmetrie sono le sei rotazioni di $0, 60, 120, 180, 240$ e $300$ gradi, e le sei riflessioni rispetto agli assi tratteggiati nella figura: tre lungo i bracci e tre a metà tra un braccio e l'altro. In tutto sono dodici. Il conteggio funziona come prima: la punta di un braccio può andare in sei posti, e poi il fiocco di neve può mostrare una faccia o l'altra.

::: figure fig:grp-snowflake {fig=a3-grp-snowflake width=0.45}
Un fiocco di neve ideale e i suoi sei assi di riflessione: tre lungo i bracci (blu) e tre tra i bracci (arancione). La rotazione di $60$ gradi manda il fiocco di neve su sé stesso, quindi le sue sei rotazioni e sei riflessioni danno dodici simmetrie.
:::

Il quadrato, il triangolo e il fiocco di neve danno tre insiemi di movimenti con le stesse quattro regole. La @sec:grp-dihedral tratta tutti i poligoni regolari in una volta. La sezione successiva prende le quattro regole come definizione di gruppo.

::: check chk:grp-symmetries
1. Quante simmetrie ha un rettangolo che non è un quadrato? Descrivile.
2. Nella notazione della @fig:grp-opening, quale simmetria è $s r$? Usa la figura, e ricorda che $s$ agisce dopo $r$.
3. La lettera Z, disegnata nel piano, ha una simmetria diversa da $e$?
:::
