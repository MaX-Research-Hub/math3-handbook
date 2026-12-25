---
title: Allungare le frecce
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/03-stretching-arrows.md
source_hash: "304c72c8"
translator: agent
reviewed_by: ""
---

Un'automobile si muove verso est a 50 km/h. In un'ora compie uno spostamento $\mathbf{v}$, 50 km verso est. In due ore compie lo spostamento $\mathbf{v} + \mathbf{v}$, 100 km verso est: stessa direzione, lunghezza doppia. Scriviamo $2\mathbf{v}$. In mezz'ora compie uno spostamento di 25 km verso est, che scriviamo $\tfrac{1}{2}\mathbf{v}$. Un'automobile che si muove verso ovest a 50 km/h compie lo spostamento $-\mathbf{v}$ in un'ora, e $-2\mathbf{v}$ in due ore. Un numero che moltiplica un vettore allunga o accorcia la freccia, e un numero negativo la capovolge anche.

## Multipli di un vettore

::: definition def:multiple-of-vector (Multiplo di un vettore)
Sia $\mathbf{v}$ un vettore e sia $t$ un numero reale. Se $t = 0$ oppure $\mathbf{v} = \mathbf{0}$, allora $t\mathbf{v} = \mathbf{0}$. Altrimenti $t\mathbf{v}$ è il vettore di modulo $|t| \, \lVert \mathbf{v} \rVert$ che ha la stessa direzione e verso di $\mathbf{v}$ quando $t > 0$ e il verso opposto quando $t < 0$.
:::

::: lean def:multiple-of-vector
:::

In questo ruolo un numero reale si chiama **scalare**, perché cambia la scala della freccia. Il vettore $t\mathbf{v}$ è un [[scalar-multiple>|multiplo scalare]] di $\mathbf{v}$. La @fig:multiples mostra alcuni multipli di un vettore. La definizione dà la regola del modulo
$$ \lVert t\mathbf{v} \rVert = |t| \, \lVert \mathbf{v} \rVert, $$ {#eq:length-of-multiple}
che vale in ogni caso, anche quando $t = 0$ oppure $\mathbf{v} = \mathbf{0}$.

::: figure fig:multiples {fig=s23-multiples width=0.5}
Multipli di un vettore $\mathbf{v}$, ciascuno disegnato da un punto sulla retta tratteggiata. Uno scalare positivo mantiene la direzione di $\mathbf{v}$, uno scalare negativo ne inverte il verso, e il modulo viene moltiplicato per $|t|$.
:::

Due osservazioni collegano tutto questo a ciò che già sai. Il multiplo $2\mathbf{v}$ è $\mathbf{v} + \mathbf{v}$: due frecce uguali a $\mathbf{v}$ messe una in coda all'altra stanno su una stessa retta, puntano nello stesso verso e insieme sono lunghe il doppio. Il multiplo $(-1)\mathbf{v}$ ha il modulo di $\mathbf{v}$ e il verso opposto, quindi è il vettore opposto $-\mathbf{v}$ della @def:opposite-vector.

Un multiplo di $\mathbf{v}$ di modulo 1 è utile: se $\mathbf{v} \ne \mathbf{0}$, allora $\frac{1}{\lVert \mathbf{v} \rVert}\mathbf{v}$ ha la direzione e il verso di $\mathbf{v}$ e modulo $\frac{1}{\lVert \mathbf{v} \rVert} \lVert \mathbf{v} \rVert = 1$. Un vettore di modulo 1 è un [[unit-vector>|versore]]. Un versore dà una direzione e nient'altro.

::: definition def:parallel-vectors (Vettori paralleli)
Due vettori non nulli $\mathbf{u}$ e $\mathbf{v}$ sono **paralleli** se $\mathbf{v} = t\mathbf{u}$ per un certo numero reale $t$.
:::

::: lean def:parallel-vectors
:::

Il numero $t$ non è $0$, poiché $\mathbf{v} \ne \mathbf{0}$, quindi è anche $\mathbf{u} = \frac{1}{t}\mathbf{v}$. Le frecce di due vettori paralleli stanno su rette parallele, oppure su un'unica retta. Non diciamo che il vettore nullo è parallelo a qualcosa; alcuni testi lo dicono parallelo a ogni vettore.

## Regole dei multipli

Le regole seguenti permettono di calcolare con i multipli come con i numeri.

::: proposition prop:multiple-rules (Regole dei multipli)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori e siano $s$ e $t$ numeri reali. Allora

(a) $(s + t)\mathbf{v} = s\mathbf{v} + t\mathbf{v}$;

(b) $s(t\mathbf{v}) = (st)\mathbf{v}$;

(c) $t(\mathbf{u} + \mathbf{v}) = t\mathbf{u} + t\mathbf{v}$;

(d) $1\mathbf{v} = \mathbf{v}$, $(-1)\mathbf{v} = -\mathbf{v}$ e $0\mathbf{v} = \mathbf{0}$.
:::

::: proof
Idea: nella (a) e nella (b) tutti i vettori sono multipli di $\mathbf{v}$, quindi agiscono su un'unica retta, e una retta dei numeri li trasforma in somme e prodotti di numeri. Per la (c) usiamo triangoli simili.

La (d) vale per definizione e per l'osservazione che la precede. Per la (a) e la (b), sia $\mathbf{v} \ne \mathbf{0}$ (se $\mathbf{v} = \mathbf{0}$, entrambi i membri sono $\mathbf{0}$). Disegna $\mathbf{v}$ da un punto $O$ e prendiamo la retta di questa freccia come retta dei numeri, con $O$ in $0$, l'estremo della freccia in $1$ e unità di lunghezza $\lVert \mathbf{v} \rVert$. Per definizione, $t\mathbf{v}$ porta $O$ al punto $t$ e porta ogni punto $x$ della retta in $x + t$. Allora $s\mathbf{v} + t\mathbf{v}$ porta $O$ prima in $s$ e poi in $s + t$, come fa $(s + t)\mathbf{v}$. Questo dimostra la (a). Nella (b), $t\mathbf{v}$ è la freccia da $0$ a $t$; moltiplicandola per $s$ si ottiene la freccia da $0$ a $st$, che è $(st)\mathbf{v}$.

Per la (c), sia prima $t > 0$. Disegna $\mathbf{u} = \overrightarrow{OA}$ e $\mathbf{v} = \overrightarrow{AB}$, così che $\mathbf{u} + \mathbf{v} = \overrightarrow{OB}$. Siano $A'$ e $B'$ i punti tali che $\overrightarrow{OA'} = t\mathbf{u}$ e $\overrightarrow{OB'} = t\overrightarrow{OB}$. Se $O$, $A$ e $B$ non stanno su un'unica retta, i triangoli $OAB$ e $OA'B'$ hanno lo stesso angolo in $O$, e i lati uscenti da $O$ stanno in rapporto $t$. Quindi sono simili, $A'B'$ è parallela ad $AB$, ha lo stesso verso ed è $t$ volte più lunga. Questo dice che $\overrightarrow{A'B'} = t\mathbf{v}$, e quindi $t\mathbf{u} + t\mathbf{v} = \overrightarrow{OA'} + \overrightarrow{A'B'} = \overrightarrow{OB'} = t(\mathbf{u} + \mathbf{v})$. Se $O$, $A$ e $B$ stanno su un'unica retta, usiamo su di essa una retta dei numeri come nella (a): una dilatazione del fattore $t$ da $O$ moltiplica tutti i numeri per $t$, e $t(a + b) = ta + tb$. Per $t = 0$ entrambi i membri sono $\mathbf{0}$. Per $t < 0$, scriviamo $t = -r$ con $r > 0$. Per la (b) e la (d), $t\mathbf{w} = -(r\mathbf{w})$ per ogni vettore $\mathbf{w}$, quindi $t(\mathbf{u} + \mathbf{v}) = -(r\mathbf{u} + r\mathbf{v})$. Il vettore $-(r\mathbf{u}) - (r\mathbf{v})$ sommato a $r\mathbf{u} + r\mathbf{v}$ dà $\mathbf{0}$, quindi è il vettore opposto $-(r\mathbf{u} + r\mathbf{v})$, e coincide con $t\mathbf{u} + t\mathbf{v}$.
:::

::: lean prop:multiple-rules
:::

Con queste regole e con le regole dell'addizione puoi risolvere equazioni in un vettore incognito come risolvi equazioni in un numero incognito.

::: example ex:solve-for-vector
Trova il vettore $\mathbf{x}$ tale che $3(\mathbf{x} - \mathbf{u}) = \mathbf{x} + \mathbf{v}$. Sviluppa il primo membro con la (c): $3\mathbf{x} - 3\mathbf{u} = \mathbf{x} + \mathbf{v}$. Aggiungi $3\mathbf{u} - \mathbf{x}$ a entrambi i membri: $2\mathbf{x} = 3\mathbf{u} + \mathbf{v}$. Moltiplica per $\tfrac{1}{2}$ e usa la (b): $\mathbf{x} = \tfrac{3}{2}\mathbf{u} + \tfrac{1}{2}\mathbf{v}$. Verifica: $3(\tfrac{1}{2}\mathbf{u} + \tfrac{1}{2}\mathbf{v}) = \tfrac{3}{2}\mathbf{u} + \tfrac{3}{2}\mathbf{v}$, e anche $\mathbf{x} + \mathbf{v} = \tfrac{3}{2}\mathbf{u} + \tfrac{3}{2}\mathbf{v}$.
:::

## Punti su un'unica retta

I multipli descrivono i punti di una retta. La @fig:collinear mostra l'idea: le frecce da $A$ lungo la retta $AB$ sono i multipli di $\overrightarrow{AB}$, e una freccia da $A$ a un punto fuori dalla retta non lo è.

::: proposition prop:collinear-points (Punti su una retta)
Siano $A$ e $B$ due punti distinti. Un punto $C$ sta sulla retta $AB$ se e solo se $\overrightarrow{AC} = t\overrightarrow{AB}$ per un certo numero reale $t$. Il numero $t$ è allora unico.
:::

::: proof
Poniamo una retta dei numeri sulla retta $AB$ con $A$ in $0$ e $B$ in $1$; allora $\overrightarrow{AB}$ è la freccia da $0$ a $1$. Se $C$ sta sulla retta, sia $t$ il suo numero. La freccia da $0$ a $t$ ha modulo $|t|$ unità, cioè $|t| \, \lVert \overrightarrow{AB} \rVert$, e ha la direzione e il verso di $\overrightarrow{AB}$ quando $t > 0$ e il verso opposto quando $t < 0$. Quindi $\overrightarrow{AC} = t\overrightarrow{AB}$. Viceversa, se $\overrightarrow{AC} = t\overrightarrow{AB}$, la freccia di $t\overrightarrow{AB}$ che parte da $A$ arriva al punto $t$ della retta dei numeri, e per la @prop:arrow-from-any-point questo estremo è $C$. Quindi $C$ sta sulla retta. Il numero $t$ è unico perché numeri diversi danno punti diversi della retta.
:::

::: lean prop:collinear-points
:::

::: figure fig:collinear {fig=s23-collinear width=0.6}
Punti della retta $AB$: $\overrightarrow{AC} = 2.5\,\overrightarrow{AB}$ e $\overrightarrow{AD} = -\overrightarrow{AB}$. Il punto $P$ è fuori dalla retta, e $\overrightarrow{AP}$ non è multiplo di $\overrightarrow{AB}$.
:::

Il numero $t$ ti dice dove si trova $C$. Per $0 < t < 1$ il punto $C$ sta tra $A$ e $B$, per $t > 1$ sta oltre $B$, e per $t < 0$ sta dall'altra parte di $A$.

::: example ex:three-points-on-a-line
Siano $\overrightarrow{AB} = \mathbf{u} + 2\mathbf{v}$ e $\overrightarrow{AC} = 3\mathbf{u} + 6\mathbf{v}$. Per le regole dei multipli, $3\mathbf{u} + 6\mathbf{v} = 3(\mathbf{u} + 2\mathbf{v})$, quindi $\overrightarrow{AC} = 3\overrightarrow{AB}$ e $A$, $B$ e $C$ stanno su un'unica retta. Poiché $t = 3 > 1$, il punto $B$ sta tra $A$ e $C$. Da $\overrightarrow{BC} = \overrightarrow{AC} - \overrightarrow{AB} = 2\overrightarrow{AB}$ si ricava $BC = 2AB$, quindi $B$ divide $AC$ nel rapporto $1 : 2$.
:::

::: pitfall pit:parallel-both-ways (Paralleli anche con verso opposto)
Vettori paralleli possono avere versi opposti: $\mathbf{v}$ e $-3\mathbf{v}$ sono paralleli. Per stabilire se due vettori sono paralleli, cerca un numero $t$ tale che $\mathbf{v} = t\mathbf{u}$; il segno di $t$ non conta. Vettori uguali sono paralleli, ma vettori paralleli sono uguali solo quando $t = 1$.
:::

::: pitfall pit:length-of-multiple (Il modulo di un multiplo negativo)
Il modulo di $t\mathbf{v}$ è $|t| \, \lVert \mathbf{v} \rVert$, non $t \lVert \mathbf{v} \rVert$. Se $\lVert \mathbf{v} \rVert = 3$, allora $\lVert -2\mathbf{v} \rVert = 6$, non $-6$. Un modulo non è mai negativo; il segno meno riguarda il verso.
:::

::: check chk:stretching-arrows
1. Sia $\lVert \mathbf{v} \rVert = 2$. Trova $\lVert -3\mathbf{v} \rVert$ e $\lVert \tfrac{1}{4}\mathbf{v} \rVert$.
2. I vettori $2\mathbf{u} - 6\mathbf{v}$ e $-\mathbf{u} + 3\mathbf{v}$ sono paralleli (con $\mathbf{u}$, $\mathbf{v}$ non paralleli)?
3. Semplifica $2(\mathbf{u} + 3\mathbf{v}) - 3(\mathbf{u} - \mathbf{v})$.
4. $\overrightarrow{AC} = -2\overrightarrow{AB}$. Dove si trova $C$?
:::
