---
title: Punti e vettori posizione
source: content/S23-vectors-and-complex-numbers/02-coordinates/02-position-vectors.md
source_hash: "d407ba0f"
translator: agent
reviewed_by: ""
---

Un punto ha una posizione, un vettore no (@pit:vector-has-no-place). Eppure l'origine $O$ permette di accoppiarli. Per ogni punto $A$ c'è esattamente un vettore che porta $O$ ad $A$, il vettore $\overrightarrow{OA}$, e ogni vettore porta $O$ a esattamente un punto.

::: definition def:coord-position-vector (Vettore posizione)
Sia $O$ l'origine. Il **vettore posizione** di un punto $A$ è il vettore $\overrightarrow{OA}$. Lo indichiamo con la lettera del punto, minuscola e in grassetto: $\mathbf{a} = \overrightarrow{OA}$, $\mathbf{b} = \overrightarrow{OB}$, e così via.
:::

::: lean def:coord-position-vector
:::

La proposizione seguente è il motivo per cui punti e vettori condividono le stesse coppie di numeri.

::: proposition prop:coord-position (Le componenti di un vettore posizione)
Se il punto $A$ ha coordinate $(a_1, a_2)$, allora il suo vettore posizione è $\mathbf{a} = (a_1, a_2)$.
:::

::: proof
Sia $A_1$ il punto $(a_1, 0)$ sull'asse $x$. Lo spostamento da $O$ ad $A_1$ è di $a_1$ unità lungo l'asse $x$, quindi $\overrightarrow{OA_1} = a_1\mathbf{e}_1$. Lo spostamento da $A_1$ ad $A$ è di $a_2$ unità nella direzione dell'asse $y$, quindi $\overrightarrow{A_1A} = a_2\mathbf{e}_2$. Per la regola del triangolo, $\mathbf{a} = \overrightarrow{OA_1} + \overrightarrow{A_1A} = a_1\mathbf{e}_1 + a_2\mathbf{e}_2$.
:::

::: lean prop:coord-position
:::

Ora possiamo trovare il vettore tra due punti qualsiasi.

::: theorem thm:coord-arrow (Punta meno coda)
Siano $A$ e $B$ punti con vettori posizione $\mathbf{a}$ e $\mathbf{b}$. Allora
$$ \overrightarrow{AB} = \mathbf{b} - \mathbf{a}. $$ {#eq:coord-arrow}
In coordinate: se $A = (a_1, a_2)$ e $B = (b_1, b_2)$, allora $\overrightarrow{AB} = (b_1 - a_1, b_2 - a_2)$.
:::

::: proof
Per la regola del triangolo, $\overrightarrow{OA} + \overrightarrow{AB} = \overrightarrow{OB}$, cioè $\mathbf{a} + \overrightarrow{AB} = \mathbf{b}$. Aggiungiamo $-\mathbf{a}$ a entrambi i membri. La forma in coordinate segue dalla @prop:coord-position e dalla @prop:coord-rules.
:::

::: lean thm:coord-arrow
:::

Questa è la regola «punto finale meno punto iniziale», cioè [punta meno coda]{.idx}. È la stessa dell'@eq:difference del Capitolo 1 con $O$ come punto comune. La @fig:coord-position la illustra.

::: figure fig:coord-position {fig=s23-coord-position width=0.6}
I punti $A = (1, 3)$ e $B = (5, 4)$ con i loro vettori posizione $\mathbf{a}$ e $\mathbf{b}$. La freccia da $A$ a $B$ è $\mathbf{b} - \mathbf{a} = (4, 1)$, perché $\mathbf{a} + (\mathbf{b} - \mathbf{a}) = \mathbf{b}$.
:::

::: example ex:coord-fourth-vertex
I punti $A = (1, 1)$, $B = (5, 2)$ e $C = (6, 5)$ sono tre vertici di un parallelogramma $ABCD$. Trova $D$.

Nel parallelogramma $ABCD$ i lati $AB$ e $DC$ sono uguali e puntano nella stessa direzione, quindi $\overrightarrow{DC} = \overrightarrow{AB}$. Per l'@eq:coord-arrow, $\mathbf{c} - \mathbf{d} = \mathbf{b} - \mathbf{a}$, quindi
$$ \mathbf{d} = \mathbf{a} + \mathbf{c} - \mathbf{b} = (1 + 6 - 5, \ 1 + 5 - 2) = (2, 4). $$
Verifica: $\overrightarrow{AD} = (1, 3)$ e $\overrightarrow{BC} = (1, 3)$, come richiede un parallelogramma.
:::

## Un punto e un vettore con gli stessi numeri

La coppia $(3, 1)$ può indicare il punto di coordinate 3 e 1. Può anche indicare il vettore $3\mathbf{e}_1 + \mathbf{e}_2$. Sono oggetti diversi. Il vettore $(3, 1)$ ha una freccia da ogni punto del piano, e solo una di queste frecce parte da $O$ e arriva al punto $(3, 1)$ (@fig:coord-same-vector).

::: figure fig:coord-same-vector {fig=s23-coord-same-vector width=0.65}
Quattro frecce dello stesso vettore $(3, 1)$. Solo la freccia da $O$ arriva al punto $(3, 1)$; è il vettore posizione di quel punto. La freccia da $(1, 2)$ arriva a $(4, 3)$.
:::

::: pitfall pit:coord-point-or-vector (Un punto e un vettore possono avere gli stessi numeri)
Il vettore $(3, 1)$ non sta «nel» punto $(3, 1)$. Se $A = (1, 2)$ e $\overrightarrow{AB} = (3, 1)$, allora $B$ è il punto $(4, 3)$, non il punto $(3, 1)$. Per passare da un punto a un vettore, usa il vettore posizione. Per trovare l'estremo di una freccia, somma il suo vettore al vettore posizione del suo punto iniziale: $\mathbf{b} = \mathbf{a} + \overrightarrow{AB}$.
:::

Possiamo quindi sommare un vettore a un punto, sommandolo al vettore posizione, e possiamo sottrarre due punti, per l'@eq:coord-arrow. Sommare due punti non ha senso: il risultato dipende da dove poniamo $O$. La somma $\mathbf{a} + \mathbf{b}$ di due vettori posizione è un vettore, ma il punto che esso determina si sposta quando spostiamo l'origine.

::: pitfall pit:coord-head-tail (L'ordine in «punta meno coda»)
$\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$, punto finale meno punto iniziale. L'ordine $\mathbf{a} - \mathbf{b}$ dà $\overrightarrow{BA}$, il vettore opposto. Controlla con un piccolo disegno: da $A = (0, 0)$ a $B = (2, 0)$ il vettore deve puntare a destra, e $(2, 0) - (0, 0) = (2, 0)$ lo fa.
:::

## Vettori paralleli in componenti

Nel Capitolo 1 due vettori sono paralleli quando uno è un multiplo dell'altro (@def:parallel-vectors). Con le componenti c'è un criterio che non richiede di indovinare il multiplo.

::: proposition prop:coord-parallel (Un criterio per vettori paralleli)
Siano $\mathbf{u} = (u_1, u_2)$ e $\mathbf{v} = (v_1, v_2)$ vettori diversi da $\mathbf{0}$. Allora $\mathbf{u}$ e $\mathbf{v}$ sono paralleli esattamente quando
$$ u_1 v_2 - u_2 v_1 = 0. $$ {#eq:coord-parallel}
:::

::: proof
Se $\mathbf{v} = t\mathbf{u}$, allora $v_1 = t u_1$ e $v_2 = t u_2$, quindi $u_1 v_2 - u_2 v_1 = t u_1 u_2 - t u_2 u_1 = 0$.

Ora supponiamo $u_1 v_2 = u_2 v_1$. Poiché $\mathbf{u} \ne \mathbf{0}$, uno tra $u_1$ e $u_2$ non è 0. Sia $u_1 \ne 0$ e poniamo $t = v_1 / u_1$. Allora $v_1 = t u_1$, e $v_2 = u_2 v_1 / u_1 = t u_2$. Quindi $\mathbf{v} = t\mathbf{u}$. Il caso $u_2 \ne 0$ è analogo con le componenti scambiate.
:::

::: lean prop:coord-parallel
:::

Il numero $u_1 v_2 - u_2 v_1$ ritorna in A1, *Algebra lineare*, come determinante dei due vettori. L'@exr:coord-area mostra che questo numero misura un'area.

::: example ex:coord-collinear
I punti $A = (-1, 2)$, $B = (2, 3)$ e $C = (8, 5)$ sono allineati?

Per la @prop:collinear-points del Capitolo 1 verifichiamo se $\overrightarrow{AB}$ e $\overrightarrow{AC}$ sono paralleli. Abbiamo $\overrightarrow{AB} = (3, 1)$ e $\overrightarrow{AC} = (9, 3)$, e $3 \cdot 3 - 1 \cdot 9 = 0$. Quindi i punti sono allineati. Infatti $\overrightarrow{AC} = 3\overrightarrow{AB}$.
:::

::: check chk:coord-position
1. Trova $\overrightarrow{PQ}$ per $P = (2, -1)$ e $Q = (-3, 4)$.
2. La freccia di $(2, 5)$ parte da $(1, -1)$. Dove arriva?
3. I vettori $(4, -6)$ e $(-6, 9)$ sono paralleli?
:::
