---
title: Ciò che una trasformazione conserva
source: content/S12-geometry-and-transformations/04-slides-flips-turns/05-mov-what-stays.md
source_hash: "b7009539"
translator: agent
reviewed_by: ""
---

Una traslazione, una simmetria assiale e una rotazione conservano lunghezze e angoli. Questo è il fatto fondamentale della @sec:mov-moves. In questa sezione ne ricaviamo altri: una retta va in una retta, e rette parallele vanno in rette parallele. Poi vediamo che cosa cambia una simmetria assiale, e che cosa producono insieme due simmetrie.

## Una retta va in una retta

Prendi tre punti $A$, $B$, $C$ su una retta, con $B$ fra $A$ e $C$. Allora il percorso da $A$ a $B$ e poi a $C$ è il percorso da $A$ a $C$, quindi $AB + BC = AC$. Un'isometria conserva le tre lunghezze, quindi $A'B' + B'C' = A'C'$. La @fig:mov-line-to-line (a) mostra una rotazione di tre punti così.

::: figure fig:mov-line-to-line {fig=s12-mov-line-to-line width=0.8}
In (a) i punti $A$, $B$, $C$ stanno su una retta, e le loro immagini per una rotazione di centro $O$ stanno anch'esse su una retta. Il caso (b) non può accadere: un percorso spezzato da $A'$ per $B'$ a $C'$ è più lungo del segmento $A'C'$.
:::

Potrebbe $B'$ stare fuori dal segmento $A'C'$, come nella @fig:mov-line-to-line (b)? Allora il percorso da $A'$ per $B'$ a $C'$ è spezzato e, per la disuguaglianza triangolare (@thm:ruc-triangle-inequality), è più lungo del segmento rettilineo: $A'B' + B'C' > A'C'$. Questo contraddice $A'B' + B'C' = A'C'$. Quindi $B'$ sta sul segmento $A'C'$.

::: theorem thm:mov-line (Una trasformazione manda una retta in una retta)
Consideriamo una trasformazione che sia una traslazione, una simmetria assiale o una rotazione.

1. Se $B$ sta sul segmento $AC$, allora $B'$ sta sul segmento $A'C'$. Quindi la trasformazione manda il segmento $AC$ nel segmento $A'C'$, che ha la stessa lunghezza.
2. La trasformazione manda la retta per $A$ e $C$ nella retta per $A'$ e $C'$.
:::

::: proof
La parte 1 è il ragionamento qui sopra. Le immagini dei punti del segmento $AC$ stanno sul segmento $A'C'$. Anche ogni punto $X$ di $A'C'$ è un'immagine: la trasformazione che annulla la nostra è di nuovo una traslazione, una simmetria assiale o una rotazione. Essa manda $A'C'$ in $AC$, per il ragionamento qui sopra, e manda $X$ in un punto $Y$ di $AC$ con $Y' = X$.

Per la parte 2, prendiamo un punto $D$ sulla retta $AC$ fuori dal segmento $AC$. Uno dei tre punti $A$, $C$, $D$ sta fra gli altri due, e la parte 1 per questi tre punti mostra che $D'$ sta sulla retta $A'C'$. Ogni punto della retta $A'C'$ è immagine di un punto della retta $AC$, per la trasformazione inversa, come nella parte 1.
:::

Le trasformazioni inverse sono queste. La traslazione di vettore $(-a, -b)$ annulla la traslazione di vettore $(a, b)$. Una simmetria assiale rispetto a $m$ annulla sé stessa. La rotazione di centro $O$ di angolo $360^\circ - \theta$ annulla la rotazione di centro $O$ di angolo $\theta$.

::: corollary cor:mov-parallel (Rette parallele vanno in rette parallele)
Una traslazione, una simmetria assiale o una rotazione manda due rette parallele in due rette parallele, e due rette perpendicolari in due rette perpendicolari.
:::

::: proof
Siano $k$ e $l$ parallele, e siano $k'$ e $l'$ le loro immagini, che sono rette per il @thm:mov-line. Supponiamo che $k'$ e $l'$ si incontrino in un punto $X$. La trasformazione inversa manda $X$ in un punto $Y$ con $Y' = X$. Poiché $X$ sta su $k'$, il punto $Y$ sta su $k$, e allo stesso modo $Y$ sta su $l$. Ma $k$ e $l$ non si incontrano. Quindi $k'$ e $l'$ non si incontrano, e sono rette diverse, perché $k$ e $l$ sono diverse. Sono parallele. Due rette perpendicolari si incontrano formando un angolo retto, e la trasformazione conserva quell'angolo per il fatto fondamentale.
:::

S14 usa questo teorema per una rotazione di un quarto di giro. Una rotazione di un quarto di giro manda una retta in una retta, e per il corollario manda ogni retta in una retta perpendicolare a essa.

## Una simmetria assiale cambia il verso di rotazione

Etichetta i vertici di un triangolo $A$, $B$, $C$ in modo che il percorso da $A$ a $B$ a $C$ giri in senso antiorario. Guarda le immagini $A'$, $B'$, $C'$ nella @fig:mov-sense. Dopo una rotazione, il percorso da $A'$ a $B'$ a $C'$ gira ancora in senso antiorario. Dopo una simmetria assiale gira in senso orario.

::: figure fig:mov-sense {fig=s12-mov-sense width=0.85}
Il verso di rotazione. In (a) una rotazione conserva l'ordine antiorario dei vertici. In (b) una simmetria assiale rispetto alla retta tratteggiata lo cambia in orario.
:::

::: proposition prop:mov-sense (Le simmetrie assiali cambiano il verso)
Una traslazione e una rotazione conservano il verso di rotazione di ogni triangolo: l'antiorario resta antiorario. Una simmetria assiale lo cambia: l'antiorario diventa orario, e l'orario diventa antiorario.
:::

Lo ricaviamo dal ricalco, come il fatto fondamentale. Una traslazione e una rotazione lasciano il ricalco con la faccia in su. Una simmetria assiale lo gira con la faccia in giù, e sul retro del ricalco ogni percorso antiorario sembra orario. La proposizione spiega la copia 3 del bordo nella @fig:mov-opening. La copia 3 guarda dalla parte opposta, quindi i suoi vertici girano nell'altro verso. Nessuna traslazione e nessuna rotazione può produrla dalla copia 2.

## Due simmetrie assiali

Che cosa ottieni se fai una simmetria rispetto a una retta e poi una simmetria rispetto a una seconda retta? La @fig:mov-two-flips mostra i due casi.

::: figure fig:mov-two-flips {fig=s12-mov-two-flips width=0.85}
Due simmetrie assiali producono una trasformazione. In (a) gli assi di simmetria $m$ e $n$ sono paralleli e distano 2, e le due simmetrie producono una traslazione di lunghezza 4. In (b) le rette si incontrano in $O$ con un angolo di $40^\circ$, e le due simmetrie producono una rotazione di centro $O$ di angolo $80^\circ$.
:::

::: theorem thm:mov-two-flips (Due simmetrie assiali producono una traslazione o una rotazione)
Siano $m$ e $n$ due rette. Fai la simmetria rispetto a $m$ e poi la simmetria rispetto a $n$.

1. Se $m$ e $n$ sono parallele, a distanza $d$ una dall'altra, le due simmetrie producono una traslazione di lunghezza $2d$, perpendicolare alle rette, nel verso da $m$ a $n$.
2. Se $m$ e $n$ si incontrano in un punto $O$, e l'angolo da $m$ a $n$ in senso antiorario è $\alpha$, le due simmetrie producono la rotazione di centro $O$ di angolo $2\alpha$.
:::

::: proof
Parte 1. Scegliamo gli assi coordinati in modo che $m$ sia la retta $x = h$ e $n$ sia la retta $x = h + d$. Come per l'asse $y$, la simmetria rispetto alla retta verticale $x = h$ è la trasformazione $(x, y) \mapsto (2h - x, \; y)$: il segmento da $(x, y)$ a $(2h - x, y)$ è orizzontale, e il suo punto medio $(h, y)$ sta sulla retta. Quindi le due simmetrie danno
$$
(x, y) \mapsto (2h - x, \; y) \mapsto \bigl(2(h + d) - (2h - x), \; y\bigr) = (x + 2d, \; y).
$$
Questa è la traslazione di vettore $(2d, 0)$.

Parte 2. Il punto $O$ sta su entrambe le rette, quindi nessuna delle due simmetrie lo sposta. Prendiamo un punto $P$ diverso da $O$, e misuriamo le direzioni delle semirette uscenti da $O$ in senso antiorario a partire dalla retta $m$. La semiretta $OP$ abbia direzione $\beta$. La simmetria rispetto a $m$ conserva la distanza da $O$ e l'angolo con $m$, e pone $P_1$ dall'altra parte di $m$. Quindi $OP_1 = OP$, e la semiretta $OP_1$ ha direzione $-\beta$. La retta $n$ ha direzione $\alpha$. La semiretta $OP_1$ è $\alpha + \beta$ in senso orario da $n$, quindi la sua immagine $OP_2$ è $\alpha + \beta$ in senso antiorario da $n$: ha direzione $2\alpha + \beta$. Quindi $OP_2 = OP$, e l'angolo da $OP$ a $OP_2$ è $2\alpha$. Per la definizione di rotazione, $P_2$ è l'immagine di $P$ per la rotazione di centro $O$ di angolo $2\alpha$.
:::

Per $\alpha = 90^\circ$ otteniamo una rotazione di $180^\circ$, un mezzo giro. Questo è il fatto di S7, Capitolo 4, secondo cui due assi di simmetria perpendicolari producono un mezzo giro. Ogni simmetria assiale cambia il verso di rotazione, quindi due simmetrie lo conservano, come una traslazione e una rotazione. Il teorema funziona anche al contrario: ogni traslazione e ogni rotazione è fatta di due simmetrie assiali. Per una rotazione di centro $O$ di angolo $\theta$, prendi una qualsiasi retta $m$ per $O$ e la retta $n$ per $O$ che forma con $m$ l'angolo $\tfrac{\theta}{2}$.

## La simmetria come trasformazione

In S7, Capitolo 4, una figura aveva un asse di simmetria quando una piega la faceva coincidere con sé stessa, e simmetria di rotazione quando una rotazione la faceva coincidere con sé stessa. Ora possiamo dire entrambe le cose in una sola frase. Una simmetria di una figura è un'isometria che manda la figura in sé stessa. Un asse di simmetria della figura è l'asse di una simmetria assiale che manda la figura in sé stessa. Una simmetria di rotazione è una rotazione, minore di un giro completo, che manda la figura in sé stessa.

::: example ex:mov-square (Le simmetrie di un quadrato)
Trova tutte le simmetrie di un quadrato $ABCD$ di centro $O$.

Passo 1. Una simmetria manda i vertici in vertici, perché conserva la distanza da $O$, e i vertici sono i punti del quadrato più lontani da $O$. Conserva anche l'ordine dei vertici attorno al quadrato, perché manda i lati in lati.

Passo 2. Il vertice $A$ può andare in uno dei quattro vertici. Allora il suo vicino $B$ deve andare in uno dei due vicini di $A'$. Quindi ci sono al massimo $4 \times 2 = 8$ simmetrie.

Passo 3. Le rotazioni di centro $O$ di angolo $0^\circ$, $90^\circ$, $180^\circ$ e $270^\circ$ sono quattro simmetrie. Conservano il verso. Le simmetrie assiali rispetto ai quattro assi, le due diagonali e le due rette per i punti medi di lati opposti, sono altre quattro. Cambiano il verso, quindi sono diverse dalle rotazioni.

Quindi un quadrato ha esattamente 8 simmetrie.
:::

::: check chk:mov-what-stays
1. Una rotazione manda le rette parallele $k$ e $l$ in $k'$ e $l'$. Possono $k'$ e $l'$ incontrarsi? Perché?
2. I vertici di un triangolo girano in senso orario. Dopo una simmetria assiale e poi una rotazione, in che senso girano le immagini?
3. Fai una simmetria rispetto alla retta $x = 1$ e poi rispetto alla retta $x = 4$. Quale traslazione ottieni? Verificala con il punto $(0, 0)$.
4. Due assi di simmetria si incontrano con un angolo di $60^\circ$. Di quale angolo ruota il piano la coppia di simmetrie?
:::
