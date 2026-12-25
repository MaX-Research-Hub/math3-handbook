---
title: Dividere un segmento in un dato rapporto
source: content/S23-vectors-and-complex-numbers/02-coordinates/04-dividing-segments.md
source_hash: "40df0321"
translator: agent
reviewed_by: ""
---

Una mappa mostra una strada rettilinea dalla città $A = (2, 1)$ alla città $B = (11, 7)$. Un'area di sosta si trova a un terzo del percorso da $A$ a $B$. Dove si trova? Nel Capitolo 1 abbiamo trovato il punto medio di un segmento con i vettori (@prop:midpoint-vector). La stessa idea permette di trovare ogni punto del segmento.

## Punti di una retta

Sia $P$ un punto della retta $AB$. Per la @prop:collinear-points, $\overrightarrow{AP} = t\,\overrightarrow{AB}$ per un numero $t$. Con i vettori posizione, $\mathbf{p} - \mathbf{a} = t(\mathbf{b} - \mathbf{a})$, e quindi
$$ \mathbf{p} = \mathbf{a} + t(\mathbf{b} - \mathbf{a}) = (1 - t)\,\mathbf{a} + t\,\mathbf{b}. $$ {#eq:coord-point-on-line}

::: proposition prop:coord-segment (Punti di un segmento)
Siano $A \ne B$ punti con vettori posizione $\mathbf{a}$ e $\mathbf{b}$. I punti della retta $AB$ sono i punti con vettori posizione $(1 - t)\mathbf{a} + t\mathbf{b}$, uno per ogni numero $t$. Il punto appartiene al segmento $AB$ esattamente quando $0 \le t \le 1$, e in tal caso $AP = t \cdot AB$.
:::

::: proof
La prima affermazione è l'@eq:coord-point-on-line, letta in entrambi i versi. Per la seconda, $\overrightarrow{AP} = t\overrightarrow{AB}$ punta da $A$ verso $B$ quando $t \ge 0$, e $AP = |t| \cdot AB$ per l'@eq:length-of-multiple. Quindi $P$ sta tra $A$ e $B$ esattamente quando $t \ge 0$ e $t \cdot AB \le AB$, cioè $0 \le t \le 1$.
:::

::: lean prop:coord-segment
:::

Il numero $t$ funziona come un orologio. Con $t = 0$ il punto è in $A$, con $t = 1$ è in $B$, e con $t = \tfrac{1}{2}$ è nel punto medio. Per $t > 1$ il punto ha superato $B$, e per $t < 0$ si trova dall'altra parte di $A$ (@fig:coord-tline). Il Capitolo 4 usa questa idea per descrivere rette intere.

::: figure fig:coord-tline {fig=s23-coord-tline width=0.75}
I punti $(1 - t)\mathbf{a} + t\mathbf{b}$ della retta $AB$ per $t = -\tfrac{1}{2}, 0, \tfrac{1}{2}, 1, \tfrac{3}{2}$. I punti del segmento $AB$ hanno $0 \le t \le 1$.
:::

Per l'area di sosta all'inizio del capitolo, $t = \tfrac{1}{3}$, e
$$ \mathbf{p} = \tfrac{2}{3}(2, 1) + \tfrac{1}{3}(11, 7) = \left(\tfrac{4 + 11}{3}, \ \tfrac{2 + 7}{3}\right) = (5, 3). $$

## La formula del punto di divisione

Un punto $P$ del segmento $AB$ [divide il segmento nel rapporto]{.idx} $m : n$ quando $AP : PB = m : n$, con $m$ e $n$ numeri positivi. Allora $AP$ è la frazione $\frac{m}{m + n}$ dell'intero segmento.

::: theorem thm:coord-section (Formula del punto di divisione)
Sia $P$ un punto che divide il segmento $AB$ nel rapporto $m : n$. Allora
$$ \mathbf{p} = \frac{n\,\mathbf{a} + m\,\mathbf{b}}{m + n}. $$ {#eq:coord-section}
:::

::: proof
Poiché $AP : PB = m : n$ e $AP + PB = AB$, si ha $AP = \frac{m}{m + n} AB$. Quindi la @prop:coord-segment dà $t = \frac{m}{m + n}$, e $1 - t = \frac{n}{m + n}$. Sostituiamo questi valori in $(1 - t)\mathbf{a} + t\mathbf{b}$.
:::

::: lean thm:coord-section
:::

Osserva i pesi nell'@eq:coord-section. Il punto $\mathbf{a}$ riceve il peso $n$, che appartiene alla parte lontana $PB$. Così il punto $P$ è più vicino all'estremo con il peso maggiore. La @fig:coord-ratio mostra il caso $m : n = 2 : 1$.

::: figure fig:coord-ratio {fig=s23-coord-ratio width=0.7}
Il punto $P$ con $AP : PB = 2 : 1$ per $A = (1, 1)$ e $B = (7, 4)$. Il segmento è diviso in tre parti uguali, e $P$ è alla fine della seconda parte: $\mathbf{p} = \tfrac{1}{3}\mathbf{a} + \tfrac{2}{3}\mathbf{b} = (5, 3)$.
:::

::: pitfall pit:coord-ratio-order (I pesi si scambiano di posto)
Per $AP : PB = 2 : 1$ il punto è $\frac{1}{3}\mathbf{a} + \frac{2}{3}\mathbf{b}$, vicino a $B$. La formula $\frac{2\mathbf{a} + \mathbf{b}}{3}$ dà il punto vicino ad $A$, con $AP : PB = 1 : 2$. Verifica la risposta con le lunghezze: qui $AP$ è la parte maggiore, quindi $P$ deve essere lontano da $A$ e vicino a $B$.
:::

## Il baricentro in coordinate

Nel Capitolo 1, il @thm:medians-meet ha dimostrato che le mediane di un triangolo si incontrano nel punto $G$ con
$$ \mathbf{g} = \tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c}). $$
In coordinate, il [baricentro]{.idx} è la media dei tre vertici, coordinata per coordinata.

::: example ex:coord-centroid
Siano $A = (0, 0)$, $B = (6, 1)$ e $C = (3, 5)$. Allora $G = \left(\frac{0 + 6 + 3}{3}, \frac{0 + 1 + 5}{3}\right) = (3, 2)$.

Verifica su una mediana. Il punto medio di $BC$ è $M = (4.5, 3)$. Il punto della mediana $AM$ con $AG : GM = 2 : 1$ è, per l'@eq:coord-section,
$$ \tfrac{1}{3}(0, 0) + \tfrac{2}{3}(4.5, 3) = (3, 2). $$
La @fig:coord-centroid mostra le tre mediane.
:::

::: figure fig:coord-centroid {fig=s23-coord-centroid width=0.6}
Il triangolo con $A = (0, 0)$, $B = (6, 1)$ e $C = (3, 5)$, le sue tre mediane, e il baricentro $G = (3, 2)$, la media dei vertici.
:::

::: example ex:coord-diagonals
Dimostra con le coordinate che le diagonali di un parallelogramma si tagliano a metà.

Sia $ABCD$ un parallelogramma. Allora $\overrightarrow{AB} = \overrightarrow{DC}$, quindi $\mathbf{b} - \mathbf{a} = \mathbf{c} - \mathbf{d}$, e $\mathbf{a} + \mathbf{c} = \mathbf{b} + \mathbf{d}$. Dividi per 2: $\tfrac{1}{2}(\mathbf{a} + \mathbf{c}) = \tfrac{1}{2}(\mathbf{b} + \mathbf{d})$. Il primo membro è il punto medio di $AC$, e il secondo membro è il punto medio di $BD$. Quindi le due diagonali hanno lo stesso punto medio.
:::

La dimostrazione nell'@ex:coord-diagonals non ha mai usato i valori numerici delle coordinate. Funziona con i vettori posizione, ed è valida per ogni parallelogramma. Il metodo abituale è questo: scrivi i fatti come equazioni di vettori posizione, calcola e leggi il risultato come un fatto di geometria.

::: check chk:coord-dividing
1. Trova il punto medio del segmento da $(-2, 5)$ a $(4, -1)$.
2. Trova il punto $P$ del segmento da $A = (0, 3)$ a $B = (8, -1)$ con $AP : PB = 3 : 1$.
3. Trova il baricentro del triangolo con vertici $(1, 2)$, $(5, -1)$ e $(-3, 8)$.
4. Per quale valore di $t$ il punto $(1 - t)\mathbf{a} + t\mathbf{b}$ è il punto medio di $AB$?
:::
