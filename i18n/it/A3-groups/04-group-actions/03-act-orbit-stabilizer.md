---
title: Il teorema orbita-stabilizzatore
source: content/A3-groups/04-group-actions/03-act-orbit-stabilizer.md
source_hash: "bbead7e8"
translator: agent
reviewed_by: ""
---

Il gruppo $D_4$ agisce sugli angoli di un quadrato, con $r = (1\ 2\ 3\ 4)$ e $s = (2\ 4)$. Lo stabilizzatore dell'angolo 1 è $\{e, s\}$. I due elementi $r$ e $rs$ mandano entrambi l'angolo 1 nell'angolo 2, poiché $s$ fissa 1. Allo stesso modo ogni classe laterale sinistra di $\{e, s\}$ manda l'angolo 1 in un angolo, e classi diverse lo mandano in angoli diversi (@fig:act-orbit-stabilizer). Quindi il numero degli angoli è pari al numero delle classi laterali: $4 = 8/2$.

::: figure fig:act-orbit-stabilizer {fig=a3-act-orbit-stabilizer width=0.7}
L'azione di $D_4$ sugli angoli di un quadrato. Lo stabilizzatore dell'angolo 1 è $\{e, s\}$. I due elementi di ogni classe laterale $g\{e, s\}$ mandano l'angolo 1 nello stesso angolo $g(1)$, e le quattro classi corrispondono ai quattro angoli.
:::

## Il teorema

::: theorem thm:act-orbit-stabilizer (Teorema orbita-stabilizzatore)
Sia $G$ un gruppo che agisce su un insieme $X$ e sia $x \in X$. L'applicazione
$$ g G_x \mapsto g \cdot x $$
è una biiezione ben definita dall'insieme delle classi laterali sinistre dello stabilizzatore $G_x$ all'orbita $G \cdot x$. Quindi $|G \cdot x| = [G : G_x]$, e se $G$ è finito,
$$ |G| = |G \cdot x| \cdot |G_x| . $$ {#eq:act-orbit-stabilizer}
:::

::: proof
Per $g, h \in G$,
$$ g \cdot x = h \cdot x \iff (h^{-1}g) \cdot x = x \iff h^{-1}g \in G_x \iff gG_x = hG_x . $$
Leggendola da destra a sinistra, questa dice che l'applicazione è ben definita: due nomi della stessa classe laterale danno lo stesso punto. Leggendola da sinistra a destra, dice che l'applicazione è iniettiva. È suriettiva per definizione di orbita. Quindi l'orbita ha tanti punti quante sono le classi laterali sinistre di $G_x$, cioè l'indice $[G : G_x]$ (@def:cos-index). Per $G$ finito, il teorema di Lagrange (@thm:cos-lagrange) dà $|G| = [G : G_x] \cdot |G_x|$.
:::

::: corollary cor:act-orbit-divides (Le dimensioni delle orbite dividono l'ordine)
Se un gruppo finito $G$ agisce su un insieme, la dimensione di ogni orbita divide $|G|$.
:::

Quindi $S_4$, di ordine 24, non ha orbite di dimensione 5 su alcun insieme. Un gruppo di ordine 15 che agisce su un insieme di 7 punti ha solo orbite di dimensione 1, 3 e 5. Poiché 7 non è una somma di 3 e 5, l'azione fissa almeno un punto.

## Contare le simmetrie

Il teorema conta le simmetrie a partire da un'orbita e da uno stabilizzatore. Diamo per noti due fatti. Le rotazioni di ciascun solido qui sotto portano una faccia qualsiasi in un'altra qualsiasi. E le rotazioni che lasciano fissa una faccia sono i giri attorno all'asse passante per il suo centro. G2 dimostra questi fatti.

::: example ex:act-solids (Le rotazioni dei solidi platonici)
1. Il tetraedro regolare ha 4 facce, ognuna un triangolo. Le rotazioni che fissano una faccia sono i 3 giri di multipli di $2\pi/3$ attorno al suo asse. Quindi il tetraedro ha $4 \cdot 3 = 12$ rotazioni.
2. Il cubo ha 6 facce, ognuna un quadrato, e 4 giri fissano una faccia: $6 \cdot 4 = 24$ rotazioni (@fig:act-opening).
3. Il dodecaedro regolare ha 12 facce, ognuna un pentagono regolare, e 5 giri fissano una faccia: $12 \cdot 5 = 60$ rotazioni.
:::

Le altre orbite danno gli stessi conteggi, e questo è un controllo. Il cubo ha 8 vertici e 3 rotazioni fissano un vertice, le rotazioni attorno alla diagonale principale che passa di lì: $8 \cdot 3 = 24$. Ha 12 spigoli e 2 rotazioni fissano uno spigolo, l'identità e il mezzo giro attorno all'asse per il suo punto medio: $12 \cdot 2 = 24$. Il dodecaedro ha 20 vertici con 3 rotazioni ciascuno e 30 spigoli con 2 ciascuno: $20 \cdot 3 = 30 \cdot 2 = 60$.

Gli assi ordinano inoltre le 24 rotazioni per tipo (@fig:act-cube-axes). Questo elenco ci permette di determinare il gruppo. Le rotazioni permutano le 4 diagonali principali del cubo, quindi esiste un omomorfismo dal gruppo delle rotazioni a $S_4$.

::: figure fig:act-cube-axes {fig=a3-act-cube-axes width=0.95}
Gli assi delle rotazioni di un cubo. Per i centri di facce opposte: 3 assi, ciascuno con 3 rotazioni diverse dall'identità. Per angoli opposti: 4 assi con 2 ciascuno. Per i punti medi di spigoli opposti: 6 assi con 1 ciascuno. Con l'identità, $1 + 9 + 8 + 6 = 24$.
:::

::: example ex:act-cube-s4 (Le rotazioni di un cubo formano $S_4$)
Verifichiamo che nessuna rotazione diversa dall'identità fissi tutte e quattro le diagonali. Un quarto di giro attorno a un asse di faccia sposta le quattro diagonali in un ciclo di lunghezza 4. Un mezzo giro attorno a un asse di faccia le scambia a coppie. Un giro attorno a una diagonale principale fissa quella diagonale e sposta le altre tre in un ciclo di lunghezza 3. Un mezzo giro attorno a un asse per spigoli fissa le due diagonali perpendicolari al suo asse e scambia le altre due. Quindi l'azione sulle diagonali è fedele, e il gruppo delle rotazioni è isomorfo a un sottogruppo di $S_4$ di ordine 24, che è tutto $S_4$.
:::

I tipi di rotazione corrispondono alle classi della @fig:act-classes-s4 nella @sec:act-class-equation. Ci sono 6 quarti di giro e 6 4-cicli, 3 mezzi giri rispetto a una faccia e 3 prodotti di due trasposizioni, 8 rotazioni attorno ai vertici e 8 3-cicli, 6 mezzi giri rispetto agli spigoli e 6 trasposizioni. Il test `TestCubeDiagonals` del pacchetto `orbit` costruisce le 24 rotazioni come permutazioni dei vertici e verifica che producano 24 permutazioni distinte delle diagonali.

::: check chk:act-orbit-stabilizer
1. Un gruppo di ordine 12 agisce transitivamente su un insieme di 4 punti. Qual è l'ordine di uno stabilizzatore?
2. Le rotazioni del cubo agiscono sui 3 assi per i centri di facce opposte. Trova l'orbita e lo stabilizzatore dell'asse verticale, e verifica l'@eq:act-orbit-stabilizer.
3. Un gruppo di ordine 8 può agire transitivamente su un insieme di 6 punti?
:::
