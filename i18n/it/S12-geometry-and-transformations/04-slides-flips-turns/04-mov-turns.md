---
title: Rotazioni
source: content/S12-geometry-and-transformations/04-slides-flips-turns/04-mov-turns.md
source_hash: "5fc58dc9"
translator: agent
reviewed_by: ""
---

Una rotazione fissa con uno spillo un punto della pagina e fa ruotare la pagina attorno a quel punto. In S7, Capitolo 4, hai ruotato un ricalco per verificare la [[turn-symmetry|simmetria di rotazione]]. Una rotazione ha un centro e un angolo, e dobbiamo dire anche il verso. In questo libro una rotazione è sempre antioraria, in senso contrario alle lancette di un orologio. S7, Capitolo 1, chiama questo verso [[anticlockwise|antiorario]].

::: definition def:mov-turn (Rotazione)
Sia $O$ un punto e sia $\theta$ un angolo in gradi. La **rotazione attorno a un punto** $O$ di angolo $\theta$ è la trasformazione che lascia $O$ dov'è e che porta ogni altro punto $P$ nel punto $P'$ con queste due proprietà:

1. $OP' = OP$;
2. l'angolo dalla semiretta $OP$ alla semiretta $OP'$, misurato in senso antiorario, è $\theta$.

Il punto $O$ è il **centro di rotazione**. Ogni punto gira dello stesso angolo $\theta$.
:::

Nella @fig:mov-turn-def la rotazione di $70^\circ$ porta $P$ in $P'$. Il punto $P$ si muove lungo una circonferenza di centro $O$, perché la sua distanza da $O$ resta la stessa. La lettera $\theta$ è la lettera greca theta. La usiamo per l'ampiezza di un angolo.

::: figure fig:mov-turn-def {fig=s12-mov-turn-def width=0.5}
La rotazione attorno a $O$ di $70^\circ$. I segmenti $OP$ e $OP'$ hanno la stessa lunghezza, e l'angolo da $OP$ a $OP'$, in senso antiorario, è $70^\circ$.
:::

Tre rotazioni hanno un nome. Un quarto di giro è una rotazione di un angolo retto, $90^\circ$. Un **mezzo giro** è una rotazione di $180^\circ$. Una rotazione di $360^\circ$ è un [[full-turn|giro completo]], e riporta ogni punto dove era all'inizio. Una rotazione oraria di $90^\circ$ porta ogni punto dove la porterebbe una rotazione antioraria di $270^\circ$. Quindi non abbiamo bisogno di un secondo verso.

## Il mezzo giro attorno all'origine

::: proposition prop:mov-half-turn (Il mezzo giro attorno all'origine)
Il mezzo giro attorno all'origine $O$ è la trasformazione $(x, y) \mapsto (-x, -y)$.
:::

::: proof
Prendiamo un punto $P(x, y)$ diverso da $O$, e sia $Q = (-x, -y)$. Per andare da $O$ a $P$ cammini di $x$ a destra e di $y$ in alto. Per andare da $O$ a $Q$ fai lo stesso percorso in direzione opposta: $x$ a sinistra e $y$ in basso. Quindi $Q$ sta sulla retta $PO$, dall'altra parte di $O$, e $OQ = OP$. La semiretta $OQ$ punta in direzione opposta alla semiretta $OP$, quindi l'angolo da $OP$ a $OQ$ è un angolo piatto, $180^\circ$. Quindi $Q$ ha le due proprietà dell'immagine di $P$, e $Q = P'$. L'origine va in $(-0, -0) = (0, 0)$, quindi non si muove.
:::

La dimostrazione mostra che $O$ è il punto medio di ogni segmento $PP'$. La @fig:mov-half-turn mostra un triangolo e la sua immagine. Confronta il mezzo giro con le immagini simmetriche di S10. La regola $(x, y) \mapsto (-x, -y)$ è la simmetria assiale rispetto all'asse $x$ seguita dalla simmetria assiale rispetto all'asse $y$. In S7, Capitolo 4, hai visto lo stesso fatto: due assi di simmetria perpendicolari danno un mezzo giro.

::: figure fig:mov-half-turn {fig=s12-mov-half-turn width=0.65}
Il mezzo giro attorno all'origine porta $A(2, 1)$, $B(5, 1)$, $C(3, 3)$ in $A'(-2, -1)$, $B'(-5, -1)$, $C'(-3, -3)$. Ogni segmento tratteggiato da un punto alla sua immagine ha l'origine come punto medio.
:::

## Il quarto di giro attorno all'origine

Un quarto di giro cambia le quattro direzioni della griglia. Trasforma «a destra» in «in alto», «in alto» in «a sinistra», «a sinistra» in «in basso» e «in basso» in «a destra». Lo usiamo per trovare la regola.

::: proposition prop:mov-quarter-turn (Il quarto di giro attorno all'origine)
Il quarto di giro attorno all'origine, in senso antiorario, è la trasformazione $(x, y) \mapsto (-y, x)$.
:::

::: proof
Sia $P = (x, y)$ e sia $E = (x, 0)$. Per andare da $O$ a $P$ cammini da $O$ a $E$ lungo l'asse $x$, e poi da $E$ a $P$ ad angolo retto. La rotazione trasforma questo percorso in un percorso da $O$ a $E'$ e da $E'$ a $P'$. Per il fatto fondamentale dei movimenti, le due parti hanno le stesse lunghezze, e l'angolo in $E'$ è retto.

Supponiamo prima che $x > 0$ e $y > 0$, come nella @fig:mov-quarter-turn. La prima parte va di $x$ a destra, quindi dopo la rotazione va di $x$ in alto, e $E' = (0, x)$. In $E$ il percorso gira a sinistra e va di $y$ in alto. Una rotazione non ribalta il ricalco, quindi una svolta a sinistra resta una svolta a sinistra (@prop:mov-sense). Anche in $E'$ il percorso gira a sinistra. A sinistra di «in alto» c'è «a sinistra». Quindi $P' = (0 - y, \; x) = (-y, x)$.

Se $x$ o $y$ è negativo, una parte del percorso va nella direzione opposta, e la rotazione ne cambia la direzione nello stesso modo. Per esempio, se $x < 0$ la prima parte va di $-x$ a sinistra, quindi dopo la rotazione va di $-x$ in basso, sempre in $(0, x)$. Quindi in ogni caso $P' = (-y, x)$.
:::

::: figure fig:mov-quarter-turn {fig=s12-mov-quarter-turn width=0.6}
Il quarto di giro attorno all'origine porta $P(4, 2)$ in $P'(-2, 4)$. Il percorso di 4 a destra e 2 in alto diventa il percorso di 4 in alto e 2 a sinistra. L'angolo $POP'$ è retto.
:::

Il quarto di giro porta $(1, 0)$ in $(0, 1)$, un punto sull'asse $x$ positivo in un punto sull'asse $y$ positivo. È un buon controllo per il verso. La regola $(x, y) \mapsto (y, -x)$ porta $(1, 0)$ in $(0, -1)$: è il quarto di giro orario, la rotazione antioraria di $270^\circ$.

::: pitfall pit:mov-quarter-sign (Il segno va sulla nuova prima coordinata)
Uno studente ruota $(3, 5)$ di un quarto di giro e scrive $(5, -3)$. Quello è il giro orario. Controlla con $(1, 0)$: il quarto di giro antiorario deve dare $(0, 1)$. L'immagine corretta è $(-5, 3)$: scambia le coordinate, e poi cambia il segno della nuova prima coordinata.
:::

## Una rotazione attorno a un altro punto

Il centro di una rotazione non deve essere l'origine. Porta il centro nell'origine con una traslazione, ruota lì, e trasla di nuovo.

::: example ex:mov-turn-about-p (Un quarto di giro attorno al punto (2, 1))
Ruota $A(4, 5)$ di un quarto di giro attorno a $P(2, 1)$.

Passo 1. Vai da $P$ ad $A$: $4 - 2 = 2$ a destra e $5 - 1 = 4$ in alto. Quindi il percorso da $P$ ad $A$ è $(2, 4)$.

Passo 2. Ruota il percorso di un quarto di giro: $(2, 4) \mapsto (-4, 2)$.

Passo 3. Percorri $(-4, 2)$ da $P$: $A' = (2 - 4, \; 1 + 2) = (-2, 3)$.

In generale, il quarto di giro attorno a $P(p, q)$ porta il punto $(p + u, \; q + v)$ nel punto $(p - v, \; q + u)$.
:::

## Trovare il centro

Vedi una figura e la sua immagine sotto una rotazione, ma non il centro. Dov'è? Il centro $O$ equidista da $A$ e da $A'$, perché $OA' = OA$. I punti che equidistano da $A$ e da $A'$ sono i punti dell'asse del segmento $AA'$, per la @prop:ruc-equidistant. Il Capitolo 5 dimostra questo fatto (@thm:cng-equidistant).

::: proposition prop:mov-find-centre (Il centro sta sugli assi)
Se una rotazione porta $A$ in $A'$ e $B$ in $B'$, con $A' \ne A$ e $B' \ne B$, allora il suo centro sta sull'asse del segmento $AA'$ e sull'asse del segmento $BB'$. Se i due assi si incontrano in un solo punto, il centro è quel punto.
:::

::: proof
Il centro $O$ ha $OA = OA'$, quindi sta sull'asse del segmento $AA'$ per la @prop:ruc-equidistant. Allo stesso modo sta sull'asse del segmento $BB'$. Due rette distinte che si incontrano hanno un solo punto in comune, quindi $O$ è quel punto.
:::

La @fig:mov-find-centre mostra il metodo. Disegna i segmenti $AA'$ e $BB'$, traccia i loro assi con riga e compasso, e segna il punto dove si intersecano.

::: figure fig:mov-find-centre {fig=s12-mov-find-centre width=0.7}
La rotazione che porta $ABC$ in $A'B'C'$ ha il centro $O$ sull'asse del segmento $AA'$ e sull'asse del segmento $BB'$. I due assi tratteggiati si incontrano in $O$.
:::

::: check chk:mov-turns
1. Ruota il punto $(5, -2)$ di un mezzo giro e di un quarto di giro attorno all'origine.
2. Un quarto di giro attorno all'origine porta un punto in $(-3, 7)$. Quale era il punto?
3. Quale rotazione attorno all'origine equivale a due quarti di giro? Verifica con le regole.
4. Ruota $(6, 1)$ di un quarto di giro attorno a $(3, 3)$.
:::
