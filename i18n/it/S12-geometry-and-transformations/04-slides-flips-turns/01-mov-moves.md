---
title: I movimenti del piano
source: content/S12-geometry-and-transformations/04-slides-flips-turns/01-mov-moves.md
source_hash: "f1134b45"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 di S7 hai piegato un disegno lungo una retta e hai ruotato una copia di una figura attorno a un punto. Ogni volta guardavi solo la figura. Ora guardiamo tutta la pagina. Ricalca su un foglio di carta velina un triangolo $ABC$ e un punto $P$ esterno, e punta uno spillo in un punto $O$. Fai ruotare il foglio attorno allo spillo, come nella @fig:mov-tracing. Ogni punto del ricalco si muove, non solo i vertici del triangolo. Si muove anche il punto $P$, e lo spillo $O$ resta dov'è.

::: figure fig:mov-tracing {fig=s12-mov-tracing width=0.9}
Un movimento dell'intera pagina. In (a) un triangolo $ABC$ e un punto $P$ sono ricalcati su un foglio tenuto da uno spillo in $O$. In (b) il foglio ruota attorno allo spillo. Ogni punto ricalcato va in un nuovo punto della pagina, e $O$ non si muove.
:::

## Una regola per ogni punto

Un movimento della carta velina dà una regola: per ogni punto $P$ della pagina, ci dice dove va il ricalco di $P$.

::: definition def:mov-transformation (Trasformazione, immagine)
Una **trasformazione** del piano è una regola che assegna, a ogni punto $P$ del piano, esattamente un punto $P'$ del piano. Il punto $P'$ è l'**immagine del punto** $P$. Scriviamo $P \mapsto P'$ e diciamo «$P$ va in $P'$». L'immagine di una figura è la figura formata dalle immagini di tutti i suoi punti.
:::

Chiamiamo una trasformazione anche un movimento. L'apice in $P'$ si legge «$P$ primo». Indica l'immagine di $P$, quindi $A'$ è l'immagine di $A$ e $B'$ è l'immagine di $B$. Un movimento può lasciare un punto dov'è. Allora $P' = P$, e diciamo che $P$ è fisso. Nella @fig:mov-tracing lo spillo $O$ è fisso.

Un movimento con le coordinate è una regola sulle coordinate. Per esempio, la regola $(x, y) \mapsto (x + 3, y)$ porta ogni punto di 3 unità a destra. Il punto $(1, 2)$ va in $(4, 2)$, e il punto $(-5, 0)$ va in $(-2, 0)$.

## Isometrie

La carta velina non si allunga. Se due punti del ricalco distano 3 cm, anche le loro immagini distano 3 cm.

::: definition def:mov-rigid (Isometria)
Un movimento è un'**isometria** quando conserva la distanza tra due punti qualsiasi. Cioè, per tutti i punti $P$ e $Q$, la distanza da $P'$ a $Q'$ è uguale alla distanza da $P$ a $Q$. In breve, $P'Q' = PQ$.
:::

Non ogni movimento è un'isometria. La regola $(x, y) \mapsto (2x, y)$ raddoppia la larghezza del piano. Nella @fig:mov-not-rigid trasforma un quadrato di lato 2 in un rettangolo di lati 4 e 2. Il lato $AB$ raddoppia, e il lato $AD$ conserva la sua lunghezza. La diagonale $AC$ forma un angolo di $45^\circ$ con $AB$, ma la sua immagine $A'C'$ forma un angolo minore con $A'B'$. Questo movimento cambia lunghezze e angoli, quindi non è un'isometria.

::: figure fig:mov-not-rigid {fig=s12-mov-not-rigid width=0.8}
La regola $(x, y) \mapsto (2x, y)$ non è un'isometria. In (a) un quadrato $ABCD$ di lato 2. In (b) la sua immagine, un rettangolo di lati 4 e 2. Il lato $AB$ e la diagonale $AC$ cambiano lunghezza.
:::

Questo capitolo studia tre tipi di isometria: traslazioni, simmetrie assiali e rotazioni. Su carta le realizzi con un ricalco. Una traslazione fa scorrere il ricalco sulla pagina senza ruotarlo. Una simmetria assiale lo ribalta, con la faccia in giù. Una rotazione tiene fermo un punto con uno spillo e fa ruotare il ricalco attorno a esso. Prendiamo un fatto su di esse come punto di partenza.

::: proposition prop:mov-basic (Il fatto fondamentale dei movimenti)
Le traslazioni, le simmetrie assiali e le rotazioni sono isometrie. Conservano anche l'ampiezza di ogni angolo: se un movimento porta $A$, $B$, $C$ in $A'$, $B'$, $C'$, allora l'angolo $A'B'C'$ ha la stessa misura dell'angolo $ABC$.
:::

Non dimostriamo questo fatto. È ciò che mostra un ricalco: ha le stesse lunghezze e gli stessi angoli della pagina sotto di esso, ovunque lo metti. In S16 costruisci la geometria a partire da un breve elenco di fatti fondamentali, e questo è uno dei fatti che lì potrai usare. In questo capitolo lo usiamo per dimostrare altri fatti.

::: example ex:mov-fixed (Quali punti restano fissi?)
Trova i punti fissi del movimento $(x, y) \mapsto (x, -y)$.

Passo 1. Un punto $(x, y)$ è fisso quando $(x, -y) = (x, y)$, cioè quando $-y = y$.

Passo 2. L'equazione $-y = y$ dà $2y = 0$, quindi $y = 0$. Il numero $x$ può essere qualsiasi numero.

Passo 3. I punti fissi sono i punti $(x, 0)$: tutti i punti dell'asse $x$, e nessun altro punto.
:::

::: pitfall pit:mov-whole-plane (Un movimento muove tutto il piano)
Uno studente dice: «La rotazione muove il triangolo, quindi il punto $P$ esterno al triangolo resta dov'è.» Questo non è corretto. Un movimento è una regola per ogni punto del piano, e tutto il foglio di carta velina si muove, come nella @fig:mov-tracing. Restano dove sono solo i punti fissi della regola.
:::

::: check chk:mov-moves
1. Un movimento porta $A$ in $A'$. Che cosa ti dice l'apice in $A'$?
2. Il movimento $(x, y) \mapsto (x - 2, y + 1)$ porta $(3, 3)$ in quale punto? Quale punto va in $(0, 0)$?
3. Il movimento $(x, y) \mapsto (x, 3y)$ è un'isometria? Verificalo con i punti $(0, 0)$ e $(0, 1)$.
4. Trova i punti fissi del movimento $(x, y) \mapsto (-x, y)$.
:::
