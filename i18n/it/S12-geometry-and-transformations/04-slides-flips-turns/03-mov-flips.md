---
title: Simmetrie assiali
source: content/S12-geometry-and-transformations/04-slides-flips-turns/03-mov-flips.md
source_hash: "e6a57a3e"
translator: agent
reviewed_by: ""
---

Una simmetria assiale ribalta il ricalco lungo una retta, con la faccia in giù. È la piega di S7, Capitolo 4, trasformata in un movimento dell'intera pagina: un punto da una parte della piega finisce su un punto dell'altra parte. In S7 hai trovato tre fatti. Un punto $A$ e la sua immagine $A'$ sono alla stessa distanza dalla linea della piega, e il segmento $AA'$ incontra la linea ad angolo retto. I punti della linea non si muovono. Prendiamo questi tre fatti come definizione.

::: definition def:mov-flip (Simmetria assiale, o riflessione)
Sia $m$ una retta. La **simmetria assiale** rispetto a $m$ è la trasformazione che lascia ogni punto di $m$ dov'è, e che porta ogni punto $P$ fuori da $m$ nel punto $P'$ con queste due proprietà:

1. il segmento $PP'$ è perpendicolare a $m$;
2. la retta $m$ incontra $PP'$ nel suo punto medio.

La retta $m$ è l'asse della simmetria. Questo movimento si chiama simmetria assiale, o anche riflessione rispetto a una retta.
:::

La @fig:mov-flip-def mostra la definizione. Il segmento $PP'$ incontra $m$ nel punto $M$, ad angolo retto, e $PM = MP'$. Il punto $Q$ sta su $m$, quindi $Q' = Q$.

::: figure fig:mov-flip-def {fig=s12-mov-flip-def width=0.6}
La simmetria assiale rispetto alla retta $m$. Il segmento $PP'$ è perpendicolare a $m$, e $m$ lo incontra nel suo punto medio $M$. Il punto $Q$ su $m$ non si muove.
:::

Le due proprietà dicono che $m$ è l'asse del segmento $PP'$, la retta della @def:ruc-perpendicular-bisector. Quindi se conosci un punto $P$ e la sua immagine $P'$, puoi trovare l'asse di simmetria: è l'asse del segmento $PP'$. La @sec:ruc-bisectors mostra come disegnarlo con riga e compasso.

Se applichi due volte la simmetria assiale rispetto alla stessa retta $m$, ogni punto va dall'altra parte e poi torna indietro. Quindi la simmetria assiale rispetto a $m$ si annulla da sé.

## Simmetrie assiali rispetto agli assi

In S10, Capitolo 11 hai trovato le immagini simmetriche di un punto rispetto agli assi. Ora possiamo dimostrarle partendo dalla definizione.

::: proposition prop:mov-flip-axes (Simmetrie assiali rispetto agli assi)
La simmetria assiale rispetto all'asse $x$ è la trasformazione $(x, y) \mapsto (x, -y)$. La simmetria assiale rispetto all'asse $y$ è la trasformazione $(x, y) \mapsto (-x, y)$.
:::

::: proof
Prendiamo un punto $P(x, y)$ con $y \ne 0$, quindi $P$ sta fuori dall'asse $x$, e sia $Q = (x, -y)$. I punti $P$ e $Q$ hanno la stessa prima coordinata, quindi il segmento $PQ$ è verticale. L'asse $x$ è orizzontale, quindi $PQ$ gli è perpendicolare. Il punto medio di $PQ$ è il punto $(x, 0)$, perché $y$ e $-y$ sono alla stessa distanza da 0. Questo punto sta sull'asse $x$. Quindi $Q$ ha le due proprietà dell'immagine di $P$, e $Q = P'$. Se $y = 0$, allora $P$ sta sull'asse e $(x, -0) = (x, 0) = P$, come richiede la definizione. La dimostrazione per l'asse $y$ è la stessa, con $x$ e $y$ scambiati.
:::

La @fig:mov-flip-axes mostra il triangolo $A(1, 1)$, $B(4, 2)$, $C(2, 4)$ e le sue immagini. Nella simmetria assiale rispetto all'asse $x$ l'immagine è $A'(1, -1)$, $B'(4, -2)$, $C'(2, -4)$, ribaltata sotto l'asse. Nella simmetria assiale rispetto all'asse $y$ l'immagine è $A'(-1, 1)$, $B'(-4, 2)$, $C'(-2, 4)$.

::: figure fig:mov-flip-axes {fig=s12-mov-flip-axes width=0.85}
Simmetrie assiali rispetto agli assi. In (a) la simmetria assiale rispetto all'asse $x$ cambia il segno della seconda coordinata. In (b) la simmetria assiale rispetto all'asse $y$ cambia il segno della prima coordinata.
:::

## La simmetria assiale rispetto alla retta $y = x$

La retta $y = x$ passa per i punti $(0, 0)$, $(1, 1)$, $(2, 2)$ e così via. Sulla carta a quadretti attraversa ogni quadrato da un angolo all'angolo opposto. In S7, Capitolo 4 hai completato figure rispetto a una retta di questo tipo contando i quadratini.

::: proposition prop:mov-flip-diagonal (La simmetria assiale rispetto alla retta y = x)
La simmetria assiale rispetto alla retta $y = x$ è la trasformazione $(x, y) \mapsto (y, x)$: scambia le due coordinate.
:::

::: proof
Prendiamo un punto $P(x, y)$ con $x \ne y$, quindi $P$ sta fuori dalla retta, e sia $Q = (y, x)$. Il punto medio di $PQ$ è $M = \bigl(\tfrac{x + y}{2}, \tfrac{x + y}{2}\bigr)$. Le sue due coordinate sono uguali, quindi $M$ sta sulla retta $y = x$.

Per andare da $P$ a $Q$ ti sposti di $y - x$ verso destra e di $x - y$ verso l'alto. Questi due numeri sono opposti, quindi il segmento $PQ$ va verso destra tanto quanto scende, oppure verso sinistra tanto quanto sale. Sulla carta a quadretti segue le diagonali dei quadratini che scendono verso destra. La retta $y = x$ segue le altre diagonali, che salgono verso destra. Le due diagonali di un quadrato sono perpendicolari: piega il quadrato lungo una diagonale, e l'altra diagonale si ripiega su sé stessa, quindi incontra la piega ad angolo retto. Quindi $PQ$ è perpendicolare alla retta $y = x$, e $Q = P'$. Un punto con $x = y$ sta sulla retta, e $(y, x) = (x, y)$ lo lascia dov'è.
:::

::: example ex:mov-flip-diagonal (Due punti rispetto alla retta y = x)
Applica la simmetria assiale rispetto alla retta $y = x$ ai punti $P(4, 1)$ e $Q(5, 3)$.

Passo 1. Scambia le coordinate: $P' = (1, 4)$ e $Q' = (3, 5)$.

Passo 2. Controlla $P'$ con il punto medio di $PP'$. È $\bigl(\tfrac{4 + 1}{2}, \tfrac{1 + 4}{2}\bigr) = (2.5, 2.5)$, che sta sulla retta.

La @fig:mov-flip-diagonal (a) mostra entrambi i punti. Il punto $R(2, 2)$ sta sulla retta, quindi $R' = R$.
:::

::: figure fig:mov-flip-diagonal {fig=s12-mov-flip-diagonal width=0.85}
La simmetria assiale rispetto alla retta $y = x$. In (a) $P(4, 1)$ va in $P'(1, 4)$ e $Q(5, 3)$ va in $Q'(3, 5)$. Il segmento $PP'$ è perpendicolare alla retta. In (b) il punto $W(-2, 1)$, trovato andando in orizzontale verso sinistra, non è l'immagine di $P$.
:::

::: pitfall pit:mov-straight-across (Non andare in orizzontale)
Con un asse di simmetria obliquo, uno studente va da $P(4, 1)$ in orizzontale verso sinistra, incontra la retta $y = x$ in $(1, 1)$, e prosegue di altrettanto fino a $W(-2, 1)$. Questo è l'errore della @fig:mov-flip-diagonal (b). Il segmento $PW$ è orizzontale, quindi non incontra l'asse di simmetria ad angolo retto. L'immagine va trovata lungo la perpendicolare all'asse di simmetria, ed è $P'(1, 4)$.
:::

::: check chk:mov-flips
1. Applica la simmetria assiale al punto $(3, -5)$ rispetto all'asse $x$, rispetto all'asse $y$ e rispetto alla retta $y = x$.
2. Una simmetria assiale porta $(2, 6)$ in $(2, -6)$. Qual è il suo asse di simmetria?
3. Una simmetria assiale porta $(-1, 4)$ in $(4, -1)$. Quale punto sta sul suo asse di simmetria: $(1, 1)$ o $(1, -1)$?
4. Quali punti lascia fermi la simmetria assiale rispetto all'asse $y$?
:::
