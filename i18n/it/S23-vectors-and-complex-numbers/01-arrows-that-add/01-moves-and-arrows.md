---
title: Movimenti e frecce
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/01-moves-and-arrows.md
source_hash: "f68e5255"
translator: agent
reviewed_by: ""
---

Disegna un triangolo $ABC$ su un foglio di carta da lucido e fai scorrere il foglio sul tavolo senza ruotarlo. Ogni punto del triangolo si muove, e la @fig:same-move mostra dove vanno $A$, $B$ e $C$. Le tre frecce da $A$ ad $A'$, da $B$ a $B'$ e da $C$ a $C'$ sono parallele, hanno la stessa lunghezza e puntano nella stessa direzione. Lo stesso vale per ogni altro punto del foglio. Quindi una sola freccia ti descrive tutto il movimento: se sai dove va $A$, sai dove va ogni punto.

::: figure fig:same-move {fig=s23-same-move width=0.7}
Una traslazione del piano sposta ogni punto con la stessa freccia. Le frecce da $A$, $B$ e $C$ alle loro immagini sono parallele, di uguale lunghezza e puntano nella stessa direzione.
:::

Conosci questo movimento dalla geometria: è una [traslazione]{.idx}. Una traslazione sposta ogni punto del piano della stessa distanza nella stessa direzione. Ci bastano tre fatti sulle traslazioni, presi dai volumi di geometria:

1. Per due punti qualsiasi $A$ e $B$ esiste esattamente una traslazione che porta $A$ in $B$.
2. Una traslazione porta ogni segmento in un segmento parallelo della stessa lunghezza.
3. Una traslazione seguita da un'altra traslazione è ancora una traslazione.

## Segmenti orientati e vettori

Una freccia è un segmento con un punto iniziale e uno finale. Diamole un nome.

::: definition def:directed-segment (Segmento orientato)
Siano $A$ e $B$ punti del piano. Il **segmento orientato** da $A$ a $B$ è il segmento $AB$ con una direzione: $A$ è il suo punto iniziale e $B$ è il suo punto finale. Lo disegniamo come una freccia da $A$ a $B$. Quando $A = B$, il segmento orientato è il singolo punto $A$.
:::

::: lean def:directed-segment
:::

Un segmento orientato ha una posizione: parte da un punto. Il movimento che descrive non ha posizione: agisce su tutto il piano. Questo movimento è quello che chiamiamo vettore.

::: definition def:vector-of-segment (Il vettore di un segmento orientato)
Siano $A$ e $B$ punti. Il vettore $\overrightarrow{AB}$ è la traslazione del piano che porta $A$ in $B$. Due segmenti orientati, da $A$ a $B$ e da $C$ a $D$, danno lo stesso vettore quando questa traslazione porta $C$ in $D$; allora scriviamo $\overrightarrow{AB} = \overrightarrow{CD}$.
:::

::: lean def:vector-of-segment
:::

Quindi un [[vector>|vettore]] è un movimento del piano, e ogni segmento orientato da un punto alla sua immagine ne è un disegno, una [freccia]{.idx} del vettore. Un vettore ha infinite frecce, una da ciascun punto del piano. Indichiamo i vettori con lettere in grassetto: $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$. Quando scrivi a mano, metti una piccola freccia sopra la lettera, $\vec{v}$, oppure una linea sotto.

La traslazione che porta $A$ in $A$ non sposta nessun punto. È il [[zero-vector>|vettore nullo]], scritto $\mathbf{0}$, e $\overrightarrow{AA} = \overrightarrow{BB} = \mathbf{0}$ per tutti i punti $A$ e $B$.

Il [modulo]{.idx sub="di un vettore"} di un vettore $\mathbf{v}$ è la lunghezza di una qualsiasi delle sue frecce; per il fatto 2 tutte le sue frecce hanno la stessa lunghezza. Lo scriviamo $\lVert \mathbf{v} \rVert$. Il vettore nullo ha modulo $0$, e ogni altro vettore ha modulo positivo.

::: example ex:arrows-on-a-grid
La @fig:arrows-grid mostra quattro segmenti orientati su una griglia di punti. Per andare da $A$ a $B$ ti sposti di 3 passi a destra e 2 in alto, e lo stesso vale da $C$ a $D$. La traslazione che porta $A$ in $B$ sposta ogni punto di 3 a destra e 2 in alto, quindi porta $C$ in $D$, e $\overrightarrow{AB} = \overrightarrow{CD}$. Entrambe le frecce hanno lunghezza $\sqrt{3^2 + 2^2} = \sqrt{13}$ passi.

Da $E$ a $F$ ti sposti di 2 a destra e 3 in alto. Anche questa freccia ha lunghezza $\sqrt{13}$, ma punta in un'altra direzione, quindi $\overrightarrow{EF} \ne \overrightarrow{AB}$: la stessa lunghezza non basta. Da $G$ a $H$ ti sposti di 3 a sinistra e 2 in basso. Questa freccia è parallela ad $AB$ e lunga quanto essa, ma punta in verso opposto, quindi anche $\overrightarrow{GH} \ne \overrightarrow{AB}$.
:::

::: figure fig:arrows-grid {fig=s23-arrows-grid width=0.75}
$\overrightarrow{AB} = \overrightarrow{CD}$: lo stesso movimento, disegnato in due posizioni. $EF$ ha la stessa lunghezza ma un'altra direzione, e $GH$ punta in verso opposto.
:::

## Quando due frecce danno lo stesso vettore

In un disegno, $\overrightarrow{AB} = \overrightarrow{CD}$ significa che $ABDC$ è un parallelogramma. Nota l'ordine delle lettere: vai da $A$ a $B$, poi a $D$, poi torni passando per $C$. Le diagonali di questo parallelogramma sono $AD$ e $BC$, e le diagonali di un parallelogramma si tagliano a metà. Questo dà un criterio che funziona in ogni caso, anche quando i quattro punti stanno su una stessa retta (@fig:equal-arrows).

::: figure fig:equal-arrows {fig=s23-equal-arrows width=0.85}
Il criterio per frecce uguali. (a) Quando $\overrightarrow{AB} = \overrightarrow{CD}$, le diagonali $AD$ e $BC$ del parallelogramma $ABDC$ si incontrano nel loro punto medio comune $M$. (b) Su una stessa retta vale lo stesso: $AD$ e $BC$ hanno lo stesso punto medio $M$.
:::

::: proposition prop:equal-arrows-midpoint (Frecce uguali e punti medi)
Siano $A$, $B$, $C$ e $D$ punti. Allora $\overrightarrow{AB} = \overrightarrow{CD}$ se e solo se i segmenti $AD$ e $BC$ hanno lo stesso punto medio.
:::

::: proof
Sia $t$ la traslazione che porta $A$ in $B$. Distinguiamo due casi.

Primo caso: supponiamo che i quattro punti non stiano tutti su una stessa retta. Se $t$ porta $C$ in $D$, allora $AB$ e $CD$ sono frecce di una stessa traslazione, quindi sono parallele, di uguale lunghezza e puntano nella stessa direzione. Se $C$ stesse sulla retta $AB$, allora ci starebbe anche $D$, perché $t$ fa scorrere la retta $AB$ su sé stessa. Ma questo è escluso, quindi $ABDC$ è un quadrilatero, e i suoi lati opposti $AB$ e $DC$ sono paralleli e uguali. Un quadrilatero così è un parallelogramma, e le diagonali $AD$ e $BC$ di un parallelogramma si tagliano a metà. Quindi hanno lo stesso punto medio. Viceversa, supponiamo che $AD$ e $BC$ abbiano lo stesso punto medio $M$. Allora $A \ne D$, $B \ne C$, e le rette $AD$ e $BC$ sono diverse: altrimenti tutti e quattro i punti starebbero su una retta per $M$. Un quadrilatero le cui diagonali si tagliano a metà è un parallelogramma, quindi $ABDC$ è un parallelogramma, e $CD$ è parallelo ad $AB$, della stessa lunghezza e con lo stesso verso. La traslazione $t$ porta $C$ nel punto a quella distanza in quella direzione, che è $D$.

Secondo caso: supponiamo che i quattro punti stiano su una retta. Fissiamo sulla retta un sistema di ascisse e siano $a$, $b$, $c$ e $d$ i numeri di $A$, $B$, $C$ e $D$. La traslazione $t$ porta ogni punto $x$ della retta in $x + (b - a)$. Quindi $t$ porta $C$ in $D$ esattamente quando $d = c + b - a$, cioè quando $a + d = b + c$. Dividiamo per 2: questo dice che $\tfrac{a + d}{2} = \tfrac{b + c}{2}$, quindi i punti medi di $AD$ e $BC$ coincidono.
:::

::: lean prop:equal-arrows-midpoint
:::

Puoi ruotare il parallelogramma: $ABDC$ è un parallelogramma esattamente quando $ACDB$ lo è. In termini di vettori, $\overrightarrow{AB} = \overrightarrow{CD}$ esattamente quando $\overrightarrow{AC} = \overrightarrow{BD}$. La proposizione dimostra anche questo, perché entrambi gli enunciati dicono che $AD$ e $BC$ hanno lo stesso punto medio.

Il fatto seguente dice che puoi disegnare un vettore a partire da un punto qualsiasi, e che il punto finale è allora determinato.

::: proposition prop:arrow-from-any-point (Una freccia da ogni punto)
Sia $\mathbf{v}$ un vettore e sia $P$ un punto. Esiste esattamente un punto $Q$ tale che $\overrightarrow{PQ} = \mathbf{v}$.
:::

::: proof
Il vettore $\mathbf{v}$ è una traslazione. Sia $Q$ l'immagine di $P$ in questa traslazione. Il vettore $\overrightarrow{PQ}$ è la traslazione che porta $P$ in $Q$, e per il fatto 1 ce n'è una sola, quindi $\overrightarrow{PQ} = \mathbf{v}$. Se anche $\overrightarrow{PR} = \mathbf{v}$, allora $\mathbf{v}$ porta $P$ in $R$; una traslazione porta $P$ in un solo punto, quindi $R = Q$.
:::

::: lean prop:arrow-from-any-point
:::

Diciamo che $\mathbf{v}$ porta $P$ in $Q$, o che disegniamo $\mathbf{v}$ a partire da $P$.

::: pitfall pit:vector-has-no-place (Un vettore non ha posizione)
Un punto ha una posizione ma nessuna direzione. Un vettore ha una direzione e un modulo ma nessuna posizione. La domanda «dove si trova il vettore $\mathbf{v}$?» non ha risposta; la domanda «dove $\mathbf{v}$ porta il punto $P$?» ne ha esattamente una. Nella @fig:arrows-grid, le frecce da $A$ a $B$ e da $C$ a $D$ sono due segmenti orientati diversi, ma un solo vettore. Se pensi a $\overrightarrow{AB}$ come «la freccia che sta in $A$», non ti accorgi che sta anche in $C$.
:::

::: check chk:moves-and-arrows
1. Nella @fig:arrows-grid, è $\overrightarrow{BA} = \overrightarrow{GH}$?
2. $ABCD$ è un parallelogramma, con i vertici in questo ordine lungo il contorno. Quali di queste sono vere: $\overrightarrow{AB} = \overrightarrow{DC}$, $\overrightarrow{AB} = \overrightarrow{CD}$, $\overrightarrow{AD} = \overrightarrow{BC}$?
3. I segmenti $PS$ e $QR$ hanno lo stesso punto medio. Quale vettore è uguale a $\overrightarrow{PQ}$?
:::
