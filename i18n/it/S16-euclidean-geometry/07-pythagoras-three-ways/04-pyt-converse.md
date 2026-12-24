---
title: L'inverso
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/04-pyt-converse.md
source_hash: "ad9f3e59"
translator: agent
reviewed_by: ""
---

La corda dell'introduzione è un triangolo con lati 3, 4 e 5, e $3^2 + 4^2 = 5^2$. Il teorema di Pitagora non dice che il suo angolo è retto. Il teorema va da un angolo retto a un'equazione, e la corda ha bisogno del percorso inverso, dall'equazione all'angolo retto. Un enunciato e il suo inverso sono enunciati diversi (@pit:prf-converse-used), quindi abbiamo bisogno di una dimostrazione. Euclide la dà come Proposizione 48 del Libro I, subito dopo il teorema [@heath1908].

::: theorem thm:pyt-converse (Teorema inverso di Pitagora)
Sia $ABC$ un triangolo con lati $a = BC$, $b = CA$ e $c = AB$. Se $a^2 + b^2 = c^2$, allora l'angolo in $C$ è retto.
:::

La dimostrazione costruisce un secondo triangolo che sappiamo essere rettangolo e mostra che è una copia del primo (@fig:pyt-converse).

::: figure fig:pyt-converse {fig=s16-pyt-converse width=0.85}
(a) Un triangolo $ABC$ con $a^2 + b^2 = c^2$. (b) Il triangolo rettangolo $DEF$ con cateti $FE = a$ e $FD = b$. La sua ipotenusa è $c$ per il teorema di Pitagora, quindi i due triangoli sono congruenti per il criterio LLL.
:::

::: proof
Disegna un angolo retto con vertice $F$ (Assioma 4) e sui suoi lati scegli i punti $E$ e $D$ con $FE = a$ e $FD = b$ (Assioma 2), come nella @fig:pyt-converse (b).

| Enunciato | Motivo |
| --- | --- |
| 1. $DE^2 = a^2 + b^2$ | il teorema di Pitagora (@thm:pyt-similar) in $\triangle DEF$, che ha un angolo retto in $F$ |
| 2. $DE^2 = c^2$ | 1, e l'equazione data $a^2 + b^2 = c^2$ |
| 3. $DE = c$ | 2, ed entrambe le lunghezze sono positive |
| 4. $\triangle ABC \cong \triangle DEF$ | $BC = EF$, $CA = FD$, $AB = DE$, e LLL (@thm:cgr-sss) |
| 5. $\angle C = \angle F = 90^\circ$ | 4, angoli corrispondenti di triangoli congruenti |
:::

La dimostrazione usa il teorema stesso, nel triangolo $DEF$. Questo non è circolare: usiamo il teorema, che è dimostrato, per dimostrare un enunciato diverso, il suo inverso.

::: example ex:pyt-rope (La corda e i muratori)
La corda di @fig:pyt-opening ha lati 3, 4 e 5, e $9 + 16 = 25$, quindi per il @thm:pyt-converse l'angolo opposto al lato 5 è retto. Un muratore che controlla l'angolo di una stanza segna 3 m su una parete e 4 m sull'altra. Se i punti distano 5 m, l'angolo è retto. Se distano 5.1 m, l'angolo è maggiore di un angolo retto, come mostra il teorema successivo. Per un edificio grande, il muratore usa un multiplo: 6 m, 8 m e 10 m, oppure 9 m, 12 m e 15 m.
:::

## Acutangolo o ottusangolo

Il teorema e il suo inverso dicono: l'angolo in $C$ è retto esattamente quando $c^2 = a^2 + b^2$. Quando l'angolo non è retto, il valore di $c^2$ ci dice di più. La dimostrazione traccia un perpendicolare da $A$ alla retta $BC$, come nella @fig:pyt-acute-obtuse.

::: theorem thm:pyt-acute-obtuse (Acutangolo, retto o ottusangolo)
In un triangolo $ABC$ con lati $a = BC$, $b = CA$ e $c = AB$:

(a) se $\angle C$ è acuto, allora $c^2 < a^2 + b^2$;

(b) se $\angle C$ è ottuso, allora $c^2 > a^2 + b^2$.

Quindi l'angolo in $C$ è acuto, retto o ottuso esattamente quando $c^2$ è minore, uguale o maggiore di $a^2 + b^2$.
:::

::: figure fig:pyt-acute-obtuse {fig=s16-pyt-acute-obtuse width=0.95}
Il piede $H$ della perpendicolare da $A$ alla retta $BC$, con $x = CH$. (a) Se $\angle C$ è acuto, $H$ appartiene alla semiretta $CB$. (b) Se $\angle C$ è ottuso, $H$ appartiene alla semiretta opposta a $CB$.
:::

::: proof
Sia $H$ il piede della perpendicolare da $A$ alla retta $BC$, sia $x = CH$ e $y = AH$. Poiché $\angle C$ non è retto, $H \ne C$, quindi $x > 0$. Per il teorema di Pitagora nel triangolo rettangolo $ACH$, $b^2 = x^2 + y^2$.

(b) Sia $\angle C$ ottuso, come nella @fig:pyt-acute-obtuse (b). Se $H$ fosse sulla semiretta $CB$, il triangolo $ACH$ avrebbe un angolo ottuso in $C$ e un angolo retto in $H$, in contrasto con la somma degli angoli. Quindi $H$ sta sulla semiretta opposta a $CB$, e $C$ è compreso tra $H$ e $B$, quindi $HB = x + a$. Nel triangolo rettangolo $AHB$,
$$ c^2 = y^2 + (x + a)^2 = (x^2 + y^2) + a^2 + 2ax = a^2 + b^2 + 2ax > a^2 + b^2 . $$

(a) Sia $\angle C$ acuto, come nella @fig:pyt-acute-obtuse (a). Se $H$ fosse sulla semiretta opposta a $CB$, l'angolo $\angle ACH$ formerebbe con $\angle ACB$ una coppia di angoli adiacenti e sarebbe ottuso, il che è impossibile nel triangolo rettangolo $ACH$. Quindi $H$ sta sulla semiretta $CB$, e $HB = |a - x|$. Se $H = B$ allora $c = y$ e la formula che segue vale comunque. Nel triangolo rettangolo $AHB$,
$$ c^2 = y^2 + (a - x)^2 = (x^2 + y^2) + a^2 - 2ax = a^2 + b^2 - 2ax < a^2 + b^2 . $$

Per l'ultima frase: i tre casi per l'angolo si escludono a vicenda, e lo stesso vale per i tre casi per i numeri. Ogni caso dell'angolo dà un caso per i numeri, per (a), per (b) e per il @thm:pyt-similar, quindi ogni caso per i numeri deriva da esattamente un caso dell'angolo.
:::

Le due formule $c^2 = a^2 + b^2 \pm 2ax$ mostrano quanto $c^2$ si discosta da $a^2 + b^2$. In S19 la lunghezza $x$ diventa $b$ volte il coseno dell'angolo in $C$, e le formule si fondono in un'unica legge per tutti i triangoli, il teorema del coseno.

::: example ex:pyt-classify (Che tipo di triangolo)
Un triangolo ha lati 7, 8 e 11. Solo il lato maggiore può essere opposto a un angolo retto o ottuso (@thm:iso-larger-side), quindi confronta $11^2 = 121$ con $7^2 + 8^2 = 113$. Poiché $121 > 113$, l'angolo opposto al lato 11 è ottuso. Un triangolo con lati 6, 7 e 9 ha $81 < 36 + 49 = 85$, quindi il suo angolo maggiore è acuto, e il triangolo è acutangolo.
:::

::: pitfall pit:pyt-largest-side (Verifica il lato maggiore)
Per verificare se un triangolo è rettangolo, poni il lato maggiore al posto di $c$. I lati 5, 12 e 13 danno $5^2 + 13^2 = 194 \ne 144 = 12^2$. Questo dimostra solo che l'angolo opposto al lato 12 non è retto. Infatti è acuto. La verifica con il lato maggiore, $25 + 144 = 169 = 13^2$, mostra che il triangolo ha un angolo retto opposto al lato 13.
:::

::: check chk:pyt-converse
1. Quali di queste terne sono i lati di un triangolo rettangolo: 8, 15, 17; 6, 9, 11; 1.5, 2, 2.5; 1, 1, $\sqrt2$?
2. Classifica i triangoli con lati 4, 5, 6 e 4, 5, 7 come acutangoli o ottusangoli.
3. Nella dimostrazione del @thm:pyt-converse, dove entra l'equazione data $a^2 + b^2 = c^2$?
:::
