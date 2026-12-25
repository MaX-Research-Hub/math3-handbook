---
title: Traslazioni
source: content/S12-geometry-and-transformations/04-slides-flips-turns/02-mov-slides.md
source_hash: "7e780cd5"
translator: agent
reviewed_by: ""
---

Una traslazione sposta l'intera pagina lungo una retta, senza farla ruotare. Ogni punto si muove della stessa distanza nella stessa direzione. Nella @fig:mov-slide-arrows i vertici $A$, $B$, $C$ di una bandiera e un punto $P$ esterno alla bandiera si muovono lungo quattro frecce. Le quattro frecce sono copie di una sola freccia: hanno la stessa lunghezza, sono parallele e puntano nella stessa direzione.

::: figure fig:mov-slide-arrows {fig=s12-mov-slide-arrows width=0.7}
Una traslazione con la freccia $(3, 1)$. Le frecce da $A$, $B$, $C$ e $P$ alle loro immagini sono uguali e parallele. La bandiera non ruota.
:::

## La regola di una traslazione

Sul piano cartesiano descriviamo la freccia con due numeri: quanto si va a destra e quanto si va in alto.

::: definition def:mov-slide (Traslazione)
Siano $a$ e $b$ due numeri. La **traslazione** di vettore $(a, b)$ è la trasformazione
$$
(x, y) \mapsto (x + a, \; y + b).
$$
Ogni punto si sposta di $a$ unità a destra e di $b$ unità in alto. Questo spostamento si chiama traslazione.
:::

Un numero negativo sposta nella direzione opposta: $a = -2$ sposta di 2 unità a sinistra, e $b = -3$ sposta di 3 unità in basso. La traslazione di vettore $(0, 0)$ non sposta alcun punto. È la trasformazione che lascia ogni punto dov'è.

::: example ex:mov-slide-triangle (Un triangolo sulla griglia)
Trasla il triangolo con vertici $A(1, 2)$, $B(4, 2)$ e $C(1, 4)$ di vettore $(4, -3)$.

Passo 1. Aggiungi 4 a ogni prima coordinata e $-3$ a ogni seconda coordinata.

Passo 2. $A' = (1 + 4, \; 2 - 3) = (5, -1)$.

Passo 3. $B' = (4 + 4, \; 2 - 3) = (8, -1)$ e $C' = (1 + 4, \; 4 - 3) = (5, 1)$.

La @fig:mov-slide-grid mostra il triangolo e la sua immagine. La freccia da $A$ ad $A'$ va di 4 a destra e di 3 in basso.
:::

::: figure fig:mov-slide-grid {fig=s12-mov-slide-grid width=0.75}
La traslazione di vettore $(4, -3)$ porta il triangolo $A(1, 2)$, $B(4, 2)$, $C(1, 4)$ in $A'(5, -1)$, $B'(8, -1)$, $C'(5, 1)$. L'immagine ha la stessa forma e le stesse dimensioni, ed è orientata nello stesso modo.
:::

La regola funziona anche al contrario. Se conosci un punto e la sua immagine, puoi trovare la traslazione. Il punto $(2, 7)$ va in $(-1, 9)$ con la traslazione di vettore $(-1 - 2, \; 9 - 7) = (-3, 2)$. Sottrai le coordinate del punto dalle coordinate della sua immagine.

## Una traslazione conserva le lunghezze

Una traslazione è un'isometria per il fatto fondamentale. Con le coordinate possiamo anche vedere perché. Prendi due punti $P(x_1, y_1)$ e $Q(x_2, y_2)$. Per andare da $P$ a $Q$ percorri $x_2 - x_1$ a destra e $y_2 - y_1$ in alto. Dopo la traslazione di vettore $(a, b)$, per andare da $P'$ a $Q'$ percorri
$$
(x_2 + a) - (x_1 + a) = x_2 - x_1 \quad \text{a destra, e} \quad (y_2 + b) - (y_1 + b) = y_2 - y_1 \quad \text{in alto}.
$$
Il percorso da $P'$ a $Q'$ è lo stesso percorso da $P$ a $Q$. Cambia solo il punto di partenza. Quindi il segmento $P'Q'$ ha la stessa lunghezza e la stessa direzione di $PQ$. In particolare, una traslazione porta ogni retta in una retta parallela, o nella stessa retta.

## Due traslazioni

Che cosa succede se trasli di $(4, 0)$ e poi di $(-1, 3)$? La prima traslazione porta $(x, y)$ in $(x + 4, y)$. La seconda porta quel punto in $(x + 4 - 1, \; y + 0 + 3) = (x + 3, y + 3)$. La @fig:mov-two-slides mostra le frecce una in fila all'altra.

::: figure fig:mov-two-slides {fig=s12-mov-two-slides width=0.65}
Una traslazione di vettore $(4, 0)$ seguita da una traslazione di vettore $(-1, 3)$ porta la bandiera nella stessa posizione di un'unica traslazione di vettore $(3, 3)$.
:::

::: proposition prop:mov-two-slides (Due traslazioni danno una traslazione)
La traslazione di vettore $(a, b)$ seguita dalla traslazione di vettore $(c, d)$ dà la traslazione di vettore $(a + c, \; b + d)$. In particolare, la traslazione di vettore $(-a, -b)$ annulla la traslazione di vettore $(a, b)$.
:::

::: proof
La prima traslazione porta $(x, y)$ in $(x + a, y + b)$. La seconda traslazione porta questo punto in $\bigl((x + a) + c, \; (y + b) + d\bigr) = \bigl(x + (a + c), \; y + (b + d)\bigr)$. Questa è la regola della traslazione di vettore $(a + c, b + d)$. Con $c = -a$ e $d = -b$ si ottiene la traslazione di vettore $(0, 0)$, che lascia ogni punto dov'è.
:::

::: pitfall pit:mov-slide-order (Prima destra, poi in alto)
Uno studente trasla $(2, 5)$ di $(3, -2)$ e scrive $(0, 8)$. Lo studente ha aggiunto $3$ alla seconda coordinata e $-2$ alla prima. Il primo numero della traslazione si riferisce a $x$, in orizzontale, e il secondo numero si riferisce a $y$, in verticale. L'immagine è $(2 + 3, \; 5 - 2) = (5, 3)$.
:::

::: check chk:mov-slides
1. Trasla il punto $(-3, 4)$ di vettore $(5, -6)$.
2. Una traslazione porta $(1, 1)$ in $(-2, 5)$. Quale traslazione è? Dove porta $(0, 0)$?
3. Quale traslazione annulla la traslazione di vettore $(7, -2)$?
4. Una traslazione di vettore $(2, 1)$ è seguita da una traslazione di vettore $(-5, 3)$. Quale traslazione unica fa lo stesso?
:::
