---
title: Quadranti
source: content/S10-integers-and-rational-numbers/11-coordinate-plane/02-quadrants.md
source_hash: "1ef32377"
translator: agent
reviewed_by: ""
---

Sulla mappa della città, la scuola $(3, 2)$ si trova a nord-est del municipio e lo stagno $(-2, -3)$ a sud-ovest. Le due strade dividono la città in quattro quartieri. Per sapere in quale quartiere si trova un luogo non serve l'indirizzo esatto: bastano i segni dei due numeri, est o ovest, nord o sud.

::: definition def:quad-quadrant (Quadrante) {lean="none: the school name for the four open parts of the plane by the signs of the coordinates; in Mathlib each is a set of pairs given by the signs of p.1 and p.2"}
I due assi dividono il piano cartesiano in quattro parti. Ciascuna parte, senza i punti sugli assi, è un **quadrante**. I quadranti hanno i numeri I, II, III e IV. Il quadrante I è in alto a destra. I numeri proseguono in senso antiorario: il II è in alto a sinistra, il III in basso a sinistra e il IV in basso a destra.
:::

La @fig:quad-quadrants mostra i quattro quadranti. Di solito si usano i numeri romani. A voce si dice anche «il primo quadrante», «il secondo quadrante» e così via.

::: figure fig:quad-quadrants {fig=s10-quad-quadrants width=0.62}
I quattro quadranti e i segni delle coordinate in ciascuno: I $(+, +)$, II $(-, +)$, III $(-, -)$, IV $(+, -)$. I punti $A(-3, 2)$ e $B(2, -1)$ stanno nei quadranti II e IV. Il punto $C(3, 0)$ sta sull'asse $x$ e in nessun quadrante.
:::

::: proposition prop:quad-signs (I segni indicano il quadrante)
Sia $(a, b)$ un punto che non sta su un asse. Allora il punto sta nel quadrante I quando $a > 0$ e $b > 0$, nel quadrante II quando $a < 0$ e $b > 0$, nel quadrante III quando $a < 0$ e $b < 0$, e nel quadrante IV quando $a > 0$ e $b < 0$. Un punto con $a = 0$ oppure $b = 0$ sta su un asse e in nessun quadrante.
:::

::: proof
L'asse $y$ è la retta verticale formata dai punti con prima coordinata 0. I punti alla sua destra hanno prima coordinata positiva, e quelli alla sua sinistra hanno prima coordinata negativa. L'asse $x$ è la retta orizzontale formata dai punti con seconda coordinata 0. I punti sopra l'asse hanno seconda coordinata positiva, e quelli sotto hanno seconda coordinata negativa. Il quadrante I è la parte a destra dell'asse $y$ e sopra l'asse $x$, quindi i suoi punti hanno $a > 0$ e $b > 0$. Gli altri tre quadranti si trovano nello stesso modo, dalla loro posizione. Un punto con $a = 0$ sta sull'asse $y$, e un punto con $b = 0$ sta sull'asse $x$. I quadranti non contengono gli assi, quindi un punto così non sta in nessun quadrante.
:::

Ogni punto del piano sta in un quadrante, nella parte positiva o negativa di un asse, oppure nell'origine. Infatti ciascuno dei numeri $a$ e $b$ è positivo, negativo o 0, quindi ci sono $3 \times 3 = 9$ casi di segni. Quattro casi danno i quadranti, quattro danno le metà degli assi, e il caso $a = 0$, $b = 0$ dà l'origine.

::: example ex:quad-quadrant (Trovare il quadrante)
1. $A(-3, 2)$: la prima coordinata è negativa e la seconda è positiva, quindi $A$ sta nel quadrante II.
2. $B(2, -1)$: positiva, poi negativa, quindi $B$ sta nel quadrante IV.
3. $(-0.5, -7)$: entrambe negative, quindi il punto sta nel quadrante III.
4. $(\tfrac{1}{3}, 100)$: entrambe positive, quindi il punto sta nel quadrante I. È vicino all'asse $y$, ma non ci sta sopra.
:::

::: example ex:quad-quadrant-non (Un controesempio)
Tom dice che il punto $C(3, 0)$ sta nel quadrante I, perché 3 è positivo e 0 «non è negativo». Ma 0 non è né positivo né negativo. Il punto $C$ sta sull'asse $x$, sulla retta che separa il quadrante I dal quadrante IV. Non sta in nessun quadrante.
:::

## Un metodo per il quadrante

::: example ex:quad-method-quadrant (Decidere il quadrante passo per passo)
In quale quadrante sta il punto $P(-1.2, -0.4)$?

Passo 1. Controlla se c'è uno 0. Nessuna delle due coordinate è 0, quindi $P$ non sta su un asse.

Passo 2. Scrivi il segno della prima coordinata: $-1.2 < 0$, quindi il segno è $-$. Il punto sta a sinistra dell'asse $y$.

Passo 3. Scrivi il segno della seconda coordinata: $-0.4 < 0$, quindi il segno è $-$. Il punto sta sotto l'asse $x$.

Passo 4. Confronta la coppia di segni $(-, -)$ con l'elenco: I $(+, +)$, II $(-, +)$, III $(-, -)$, IV $(+, -)$. Quindi $P$ sta nel quadrante III.
:::

Il metodo funziona anche al contrario. Se un punto sta nel quadrante IV e la sua prima coordinata è 5, allora la sua seconda coordinata è negativa. Può essere $-1$, $-\tfrac{1}{2}$ oppure $-100$, ma non 0 né 2.

::: pitfall pit:quad-turn (L'ordine dei quadranti)
I quadranti sono numerati attorno all'origine in senso antiorario, a partire da quello in alto a destra. Non sono numerati come le righe di un libro, da sinistra a destra e poi verso il basso. Con quell'ordine sbagliato, la parte in basso a sinistra sarebbe per caso il quadrante III, ma quella in alto a sinistra sarebbe il quadrante I. Ricorda che nel quadrante I tutte e due le coordinate sono positive.
:::

::: check chk:quad-quadrants
1. Indica il quadrante di $(5, -2)$, $(-5, -2)$ e $(-5, 2)$.
2. In quali quadranti la prima coordinata è negativa?
3. Dove sta il punto $(0, -4)$?
4. Un punto sta nel quadrante II e la sua seconda coordinata è 6. Scrivi due valori possibili per la prima coordinata.
:::
