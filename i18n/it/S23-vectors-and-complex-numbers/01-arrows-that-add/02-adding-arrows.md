---
title: Sommare le frecce
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/02-adding-arrows.md
source_hash: "5c580476"
translator: agent
reviewed_by: ""
---

Cammina 300 m verso est e poi 400 m verso nord. Ti trovi a 500 m da dove sei partito, in una direzione tra est e nord. I due spostamenti insieme producono un terzo spostamento e, per il fatto 3 della @sec:moves-and-arrows, questo spostamento è di nuovo una traslazione. È così che si sommano i vettori.

::: definition def:vector-sum (Somma di due vettori)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori. La somma $\mathbf{u} + \mathbf{v}$ è la traslazione «prima $\mathbf{u}$, poi $\mathbf{v}$»: porta ogni punto $P$ nel punto in cui $\mathbf{v}$ porta l'immagine di $P$ mediante $\mathbf{u}$.
:::

::: lean def:vector-sum
:::

La definizione riguarda gli spostamenti. Il teorema seguente dice che cosa significa per le frecce, ed è la regola che usi in ogni calcolo.

::: theorem thm:triangle-rule (Regola del triangolo)
Siano $A$, $B$ e $C$ punti. Allora
$$ \overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}. $$ {#eq:triangle-rule}
:::

::: proof
Il vettore $\overrightarrow{AB}$ porta $A$ in $B$, e $\overrightarrow{BC}$ porta $B$ in $C$. Quindi la somma, prima $\overrightarrow{AB}$ e poi $\overrightarrow{BC}$, porta $A$ in $C$. La somma è una traslazione e l'unica traslazione che porta $A$ in $C$ è $\overrightarrow{AC}$.
:::

L'@eq:triangle-rule è la **regola del triangolo**. Per ricorderla, leggi le lettere: le lettere interne $B$ e $B$ si incontrano e si cancellano. Per disegnare $\mathbf{u} + \mathbf{v}$, disegna una freccia di $\mathbf{u}$, poi disegna $\mathbf{v}$ dall'estremo di quella freccia. La somma va dall'inizio della prima freccia alla fine della seconda (@fig:head-to-tail). Questo si chiama spesso metodo [punta-coda]{.idx}.

::: figure fig:head-to-tail {fig=s23-head-to-tail width=0.95}
La regola del triangolo in tre passi. (a) Due vettori $\mathbf{u}$ e $\mathbf{v}$, disegnati in un punto qualsiasi. (b) Disegna $\mathbf{v}$ dall'estremo $A$ di una freccia $\overrightarrow{OA}$ di $\mathbf{u}$. (c) La somma $\mathbf{u} + \mathbf{v}$ va da $O$ a $B$.
:::

::: lean thm:triangle-rule
:::

Il riquadro qui sopra mostra la regola del triangolo così come la enuncia l'assistente alle dimostrazioni Lean, nella libreria di questo libro, che un computer ha verificato. Non ti serve per continuare a leggere; l'appendice «Come leggere Lean» spiega la notazione se vuoi provare.

## La regola del parallelogramma

Spesso entrambi i vettori partono dallo stesso punto: due forze tirano su un anello, oppure due spostamenti partono da uno stesso luogo. Allora un parallelogramma dà la somma.

::: proposition prop:parallelogram-rule (Regola del parallelogramma)
Siano $O$, $A$ e $B$ punti non allineati, e sia $C$ il punto tale che $OACB$ sia un parallelogramma. Allora
$$ \overrightarrow{OA} + \overrightarrow{OB} = \overrightarrow{OC}. $$
:::

::: proof
Le diagonali del parallelogramma $OACB$ sono $OC$ e $AB$, e hanno lo stesso punto medio. Per la @prop:equal-arrows-midpoint, applicata ai punti $O$, $B$, $A$, $C$, questo dice che $\overrightarrow{OB} = \overrightarrow{AC}$. Quindi, per la regola del triangolo,
$$ \overrightarrow{OA} + \overrightarrow{OB} = \overrightarrow{OA} + \overrightarrow{AC} = \overrightarrow{OC}. $$
:::

::: lean prop:parallelogram-rule
:::

Questa è la **regola del parallelogramma**: la somma di due frecce da $O$ è la diagonale da $O$ del parallelogramma che le due frecce generano (@fig:parallelogram). La figura mostra un secondo fatto. Percorrendo il parallelogramma nell'altro verso, prima $\mathbf{v}$ da $O$ a $B$ e poi $\mathbf{u}$ da $B$ a $C$, si arriva comunque a $C$. Quindi $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$: l'ordine di due spostamenti non cambia il punto d'arrivo.

::: figure fig:parallelogram {fig=s23-parallelogram width=0.6}
La regola del parallelogramma. Entrambi i percorsi, $\mathbf{u}$ poi $\mathbf{v}$ e $\mathbf{v}$ poi $\mathbf{u}$, conducono da $O$ a $C$, quindi $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$ è la diagonale $\overrightarrow{OC}$.
:::

::: example ex:boat-speed
Torniamo alla barca dell'inizio del capitolo. Sia $\mathbf{b}$ lo spostamento della barca in un'ora in acqua ferma, 4 km verso l'altra sponda, e sia $\mathbf{c}$ lo spostamento dell'acqua, 3 km a valle. Le due frecce da $P$ formano un angolo retto, quindi il parallelogramma è un rettangolo di lati 4 e 3. La sua diagonale $\mathbf{b} + \mathbf{c}$ ha modulo $\sqrt{4^2 + 3^2} = 5$. La barca percorre 5 km ogni ora, cioè va a 5 km/h, lungo la diagonale.
:::

## Regole dell'addizione

I numeri seguono regole come $a + b = b + a$. I vettori seguono le stesse regole, e per questo puoi usarli nei calcoli come i numeri.

::: theorem thm:addition-rules (Regole dell'addizione)
Siano $\mathbf{u}$, $\mathbf{v}$ e $\mathbf{w}$ vettori. Allora

(a) $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;

(b) $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;

(c) $\mathbf{u} + \mathbf{0} = \mathbf{u}$.
:::

::: proof
(a) Disegna $\mathbf{u}$ e $\mathbf{v}$ da un punto $O$, come $\overrightarrow{OA}$ e $\overrightarrow{OB}$. Se $O$, $A$ e $B$ non sono allineati, sia $OACB$ il parallelogramma. Come nella dimostrazione della @prop:parallelogram-rule, $\overrightarrow{AC} = \mathbf{v}$ e $\overrightarrow{BC} = \mathbf{u}$, quindi per la regola del triangolo $\mathbf{u} + \mathbf{v} = \overrightarrow{OA} + \overrightarrow{AC} = \overrightarrow{OC}$ e $\mathbf{v} + \mathbf{u} = \overrightarrow{OB} + \overrightarrow{BC} = \overrightarrow{OC}$. Se $O$, $A$ e $B$ sono allineati, prendiamo la retta che li contiene come retta dei numeri, con $O$ in $0$, $A$ in $a$ e $B$ in $b$. Allora $\mathbf{u}$ porta ogni punto $x$ della retta in $x + a$ e $\mathbf{v}$ lo porta in $x + b$. In entrambi gli ordini, $O$ va in $a + b$, quindi entrambe le somme sono la traslazione che porta $O$ nel punto $a + b$.

(b) Disegna $\mathbf{u}$ da un punto $P$ a $P_1$, poi $\mathbf{v}$ da $P_1$ a $P_2$, poi $\mathbf{w}$ da $P_2$ a $Q$ (@fig:three-arrows). Per la regola del triangolo, $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \overrightarrow{PP_2} + \overrightarrow{P_2Q} = \overrightarrow{PQ}$, e $\mathbf{u} + (\mathbf{v} + \mathbf{w}) = \overrightarrow{PP_1} + \overrightarrow{P_1Q} = \overrightarrow{PQ}$.

(c) Prima $\mathbf{u}$, poi lo spostamento che lascia tutto fermo: il risultato è $\mathbf{u}$.
:::

::: lean thm:addition-rules
:::

::: figure fig:three-arrows {fig=s23-three-arrows width=0.75}
Tre frecce disegnate una in coda all'altra. (a) Raggruppa le prime due: la freccia tratteggiata è $\mathbf{u} + \mathbf{v}$. (b) Raggruppa le ultime due: la freccia tratteggiata è $\mathbf{v} + \mathbf{w}$. In entrambi i pannelli la somma va da $P$ a $Q$.
:::

Grazie alla (b), possiamo omettere le parentesi e scrivere $\mathbf{u} + \mathbf{v} + \mathbf{w}$. Grazie alla (a) e alla (b) insieme, una somma di molti vettori non dipende dall'ordine dei termini. Per un cammino di frecce, la regola del triangolo si estende: $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$, e così via per un numero qualsiasi di passi.

## Vettori opposti e differenze

Cammina da $A$ a $B$ e torna indietro: alla fine sei dove eri. Lo spostamento di ritorno ha un nome.

::: definition def:opposite-vector (Vettore opposto)
Sia $\mathbf{v} = \overrightarrow{AB}$ un vettore. Il **vettore opposto** di $\mathbf{v}$ è $-\mathbf{v} = \overrightarrow{BA}$. Per due vettori $\mathbf{u}$ e $\mathbf{v}$, la [differenza]{.idx sub="di due vettori"} è $\mathbf{u} - \mathbf{v} = \mathbf{u} + (-\mathbf{v})$.
:::

::: lean def:opposite-vector
:::

Il vettore opposto non dipende dalla freccia che scegli. Se $\overrightarrow{AB} = \overrightarrow{CD}$, allora $AD$ e $BC$ hanno lo stesso punto medio per la @prop:equal-arrows-midpoint, e la stessa proposizione, letta per i punti $B$, $A$, $D$, $C$, dà $\overrightarrow{BA} = \overrightarrow{DC}$. Per la regola del triangolo, $\mathbf{v} + (-\mathbf{v}) = \overrightarrow{AB} + \overrightarrow{BA} = \overrightarrow{AA} = \mathbf{0}$.

La differenza ha un disegno tutto suo quando entrambi i vettori partono dallo stesso punto.

::: proposition prop:difference-from-one-point (Differenza di due frecce da uno stesso punto)
Siano $O$, $A$ e $B$ punti. Allora
$$ \overrightarrow{OA} - \overrightarrow{OB} = \overrightarrow{BA}. $$ {#eq:difference}
:::

::: proof
Per la regola del triangolo e le regole dell'addizione, $\overrightarrow{BA} = \overrightarrow{BO} + \overrightarrow{OA} = \overrightarrow{OA} + \overrightarrow{BO} = \overrightarrow{OA} + (-\overrightarrow{OB}) = \overrightarrow{OA} - \overrightarrow{OB}$.
:::

::: lean prop:difference-from-one-point
:::

Quindi $\mathbf{u} - \mathbf{v}$ va dall'estremo di $\mathbf{v}$ all'estremo di $\mathbf{u}$, quando entrambi partono da $O$ (@fig:difference). Leggilo così: $\mathbf{u} - \mathbf{v}$ è lo spostamento che ti serve ancora dopo $\mathbf{v}$ per raggiungere l'estremo di $\mathbf{u}$, poiché $\mathbf{v} + (\mathbf{u} - \mathbf{v}) = \mathbf{u}$.

::: figure fig:difference {fig=s23-difference width=0.5}
Con $\mathbf{u}$ e $\mathbf{v}$ disegnati da $O$, la differenza $\mathbf{u} - \mathbf{v}$ va dall'estremo $B$ di $\mathbf{v}$ all'estremo $A$ di $\mathbf{u}$.
:::

::: example ex:closed-path
Siano $A$, $B$, $C$ e $D$ quattro punti qualsiasi. Allora
$$ \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA} = \overrightarrow{AA} = \mathbf{0}. $$
Un cammino che ritorna al punto di partenza dà come somma il vettore nullo. Ecco un secondo calcolo, passo per passo. Per semplificare $\overrightarrow{AB} - \overrightarrow{CB} + \overrightarrow{CD}$, sostituisci prima $-\overrightarrow{CB}$ con $\overrightarrow{BC}$. Allora la somma è $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$.
:::

::: pitfall pit:sum-of-lengths (I moduli non si sommano)
Il modulo di $\mathbf{u} + \mathbf{v}$ non è, in generale, la somma dei moduli. Nell'@ex:boat-speed i moduli sono 4 e 3, e la somma ha modulo 5, non 7. Le tre frecce della regola del triangolo formano un triangolo, e un lato di un triangolo è più corto della somma degli altri due. Quindi $\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$, con uguaglianza solo quando $\mathbf{u}$ e $\mathbf{v}$ puntano nella stessa direzione (o uno di essi è $\mathbf{0}$).
:::

::: pitfall pit:difference-direction (La direzione di una differenza)
Con $\mathbf{u} = \overrightarrow{OA}$ e $\mathbf{v} = \overrightarrow{OB}$, la differenza $\mathbf{u} - \mathbf{v}$ punta da $B$ ad $A$, verso l'estremo del primo vettore. Un errore comune è disegnarla da $A$ a $B$; quella freccia è $\mathbf{v} - \mathbf{u}$. Controlla con l'@eq:difference: le lettere $O$ si cancellano e resta $\overrightarrow{BA}$.
:::

::: check chk:adding-arrows
1. Semplifica $\overrightarrow{PQ} + \overrightarrow{QR} + \overrightarrow{RP}$.
2. Semplifica $\overrightarrow{OB} - \overrightarrow{OA}$.
3. Due forze di 6 N e 8 N tirano su un anello formando un angolo retto. Quanto vale il modulo della loro somma?
4. Due vettori di moduli 2 e 5 possono avere somma di modulo 2?
:::
