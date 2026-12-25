---
title: Il piano intero
source: content/S10-integers-and-rational-numbers/11-coordinate-plane/01-the-full-plane.md
source_hash: "cf5c98e9"
translator: agent
reviewed_by: ""
---

Una retta dei numeri associa a ogni numero un punto, e a ogni punto un numero. Questo basta per un termometro o per una strada, dove ci si muove avanti e indietro lungo una sola direzione. Una mappa, uno schermo o una scacchiera hanno bisogno di due direzioni. Per trovare un luogo su un foglio di carta servono due numeri: uno per «in orizzontale» e uno per «in verticale». Per questo prendiamo due rette dei numeri e le incrociamo.

::: definition def:quad-plane (Piano cartesiano) {lean="none: the school picture of the plane as two crossed number lines; Mathlib models the plane as the product type ℚ × ℚ or ℝ × ℝ of pairs"}
Disegna una retta dei numeri orizzontale, con i numeri positivi a destra dello 0. Disegna una retta dei numeri verticale che passa per il suo 0, con i numeri positivi sopra lo 0, e usa la stessa unità su entrambe le rette. Le due rette insieme, con tutti i punti del piano attorno, formano il **piano cartesiano**. La retta orizzontale è l'asse $x$, la retta verticale è l'asse $y$, e il punto in cui si incrociano è l'origine.
:::

I due assi sono rette dei numeri nel senso del Capitolo 1. Ognuno ha una metà positiva e una metà negativa. Sull'asse $x$ i numeri negativi sono a sinistra dell'origine. Sull'asse $y$ i numeri negativi sono sotto l'origine. Qui $x$ e $y$ sono solo i nomi dei due assi. S11 userà le lettere per i numeri.

## Le coordinate di un punto

Prendi un punto $A$ del piano. Disegna la retta verticale per $A$: incontra l'asse $x$ in un numero, diciamo $a$. Disegna la retta orizzontale per $A$: incontra l'asse $y$ in un numero, diciamo $b$. Scriviamo $A(a, b)$, oppure $A = (a, b)$. Il numero $a$ è la prima coordinata di $A$, e $b$ è la seconda coordinata. L'origine è il punto $(0, 0)$.

La @fig:quad-plot mostra il punto $A(-2, 3)$. La retta verticale per $A$ incontra l'asse $x$ in $-2$, e la retta orizzontale per $A$ incontra l'asse $y$ in 3. La prima coordinata dice quanto è lontano il punto in orizzontale, a destra o a sinistra. La seconda coordinata dice quanto è in alto o in basso.

::: figure fig:quad-plot {fig=s10-quad-plot width=0.62}
Il punto $A(-2, 3)$: parti dall'origine, spostati di 2 unità a sinistra, poi di 3 unità in alto. Il punto $B(3, -1)$: spostati di 3 unità a destra, poi di 1 unità in basso.
:::

::: proposition prop:quad-one-pair (Un punto, una coppia)
Ogni punto del piano cartesiano ha esattamente una coppia di coordinate $(a, b)$. Ogni coppia di numeri razionali $(a, b)$ indica esattamente un punto.
:::

::: proof
Prendiamo un punto $A$. Per $A$ passa una sola retta verticale, che incontra l'asse $x$ in un solo punto. A quel punto dell'asse $x$ corrisponde un solo numero $a$, perché una retta dei numeri associa a ogni punto un numero. Allo stesso modo, l'unica retta orizzontale per $A$ dà un solo numero $b$ sull'asse $y$. Quindi $A$ ha esattamente una coppia $(a, b)$. Ora prendiamo una coppia $(a, b)$. Il numero $a$ ha un posto sull'asse $x$, e per quel punto passa una retta verticale. Il numero $b$ ha un posto sull'asse $y$, e per quel punto passa una retta orizzontale. Una retta verticale e una retta orizzontale si incrociano in un solo punto, che è il punto di coordinate $(a, b)$.
:::

La proposizione dice che tra i punti del piano e le coppie c'è una corrispondenza uno a uno. Quindi possiamo parlare del punto $(-2, 3)$ come se fosse la coppia, e possiamo fare calcoli con le coppie per conoscere i punti.

::: example ex:quad-plane (Punti e loro coordinate)
1. L'origine è $O(0, 0)$.
2. Il punto $C(4, 0)$ sta sull'asse $x$, 4 unità a destra dell'origine. Ogni punto sull'asse $x$ ha seconda coordinata 0.
3. Il punto $D(0, -2)$ sta sull'asse $y$, 2 unità sotto l'origine. Ogni punto sull'asse $y$ ha prima coordinata 0.
4. Il punto $E(-1.5, -2.5)$ è 1.5 unità a sinistra e 2.5 unità in basso. Le coordinate possono essere anche numeri decimali e frazioni.
5. Il punto $(\tfrac{1}{2}, -\tfrac{3}{4})$ è mezza unità a destra e tre quarti di unità in basso.
:::

::: example ex:quad-plane-non (Un controesempio)
Mia dice che $(2, 3)$ e $(3, 2)$ sono lo stesso punto, perché entrambi usano i numeri 2 e 3. Non lo sono. Il punto $(2, 3)$ è 2 unità a destra e 3 unità in alto. Il punto $(3, 2)$ è 3 unità a destra e 2 unità in alto. L'ordine dei due numeri fa parte della coppia. Le coppie $(2, 3)$ e $(3, 2)$ sarebbero uguali solo se $2 = 3$ e $3 = 2$, che è falso.
:::

Due coppie $(a, b)$ e $(c, d)$ indicano lo stesso punto solo quando $a = c$ e $b = d$. Questo segue dalla proposizione: un punto ha una sola coppia.

## Un metodo per segnare un punto

::: example ex:quad-method-plot (Segnare un punto passo per passo)
Segna il punto $A(-2, 3)$.

Passo 1. Parti dall'origine.

Passo 2. Leggi la prima coordinata, $-2$. È negativa, quindi spostati di 2 unità a sinistra lungo l'asse $x$. Ora sei sul numero $-2$ sull'asse $x$.

Passo 3. Leggi la seconda coordinata, 3. È positiva, quindi spostati di 3 unità in alto, parallelamente all'asse $y$.

Passo 4. Segna il punto e scrivi il suo nome: $A(-2, 3)$.

Passo 5. Controlla: disegna una retta verticale da $A$ fino all'asse $x$. Incontra l'asse in $-2$. Disegna una retta orizzontale da $A$ fino all'asse $y$. Incontra l'asse in 3.
:::

Per leggere le coordinate di un punto già disegnato, fai il percorso inverso. Dal punto vai in verticale fino all'asse $x$ e leggi la prima coordinata. Poi vai in orizzontale fino all'asse $y$ e leggi la seconda coordinata.

::: pitfall pit:quad-order (Prima in orizzontale, poi in verticale)
La prima coordinata è sempre lo spostamento in orizzontale, lungo l'asse $x$. La seconda è sempre lo spostamento in alto o in basso. Un buon modo per ricordarlo: prima cammini lungo il corridoio, poi sali le scale. Se vai prima in alto, $(-2, 3)$ diventa $(3, -2)$, che è un punto diverso.
:::

::: check chk:quad-the-full-plane
1. Scrivi le coordinate dell'origine e del punto sull'asse $x$ che sta 5 unità alla sua sinistra.
2. Descrivi come raggiungere il punto $(4, -3)$ dall'origine.
3. Quali di questi punti stanno sull'asse $y$: $(0, 7)$, $(7, 0)$, $(0, -1)$?
4. $(-1, 4)$ e $(4, -1)$ sono lo stesso punto? Spiega perché.
:::
