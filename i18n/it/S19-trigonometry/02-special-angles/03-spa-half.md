---
title: "Angoli di metà: 15° e 22,5°"
source: content/S19-trigonometry/02-special-angles/03-spa-half.md
source_hash: "3b5b3785"
translator: agent
reviewed_by: ""
---

Conosciamo i rapporti di $30^\circ$ e $45^\circ$. Possiamo trovare i rapporti della metà di questi angoli? Lo strumento è un triangolo isoscele. Trasforma l'angolo di un triangolo rettangolo in un angolo che ne è la metà, e mantiene tutte le lunghezze esatte.

## Metà di un angolo con un triangolo isoscele

::: lemma lem:spa-half (Metà di un angolo)
Sia $ABC$ un triangolo con l'angolo retto in $C$ e l'angolo acuto $A$. Prolunga il cateto $CA$ oltre $A$ fino a un punto $D$ con $AD = AB$. Allora $\angle ADB = \frac{A}{2}$, e
$$ \tan \frac{A}{2} = \frac{BC}{AB + AC} = \frac{\sin A}{1 + \cos A} . $$
:::

::: proof
Il triangolo $ABD$ ha $AD = AB$, quindi i suoi angoli alla base in $D$ e in $B$ sono uguali (@thm:cgr-base-angles). L'angolo $BAC$ è un angolo esterno del triangolo $ABD$, quindi è la somma dei due angoli interni non adiacenti (@cor:pll-exterior-angle). Dunque $A = 2 \angle ADB$, e $\angle ADB = \frac{A}{2}$.

Il triangolo $DCB$ ha l'angolo retto in $C$ e l'angolo $\frac{A}{2}$ in $D$. Il cateto opposto a questo angolo è $BC$, e il cateto adiacente è $DC = DA + AC = AB + AC$. Questo dà la prima forma di $\tan \frac{A}{2}$. Dividi numeratore e denominatore per $AB$, e usa $\frac{BC}{AB} = \sin A$ e $\frac{AC}{AB} = \cos A$. Questo dà la seconda forma.
:::

La seconda forma è la regola dell'@exr:rtt-half-tangent, che hai dimostrato lì con il teorema della bisettrice. Questa è una seconda dimostrazione, senza bisettrice. La @fig:spa-fifteen mostra la costruzione per gli angoli $30^\circ$ e $45^\circ$.

::: figure fig:spa-fifteen {fig=s19-spa-fifteen width=1}
(a) Il triangolo con gli angoli $30^\circ$ e $60^\circ$, il cateto $BC = 1$ e l'ipotenusa $AB = 2$. Il cateto $CA$ viene prolungato con $AD = 2$ e l'angolo in $D$ è $15^\circ$. (b) La stessa costruzione con la metà di un quadrato, i cateti 1 e l'ipotenusa $\sqrt2$. L'angolo in $D$ è $22.5^\circ$.
:::

## Gli angoli 15° e 75°

Usa il @lem:spa-half con la metà di un triangolo equilatero, come nella @fig:spa-fifteen (a). Allora $BC = 1$, $AC = \sqrt3$ e $AB = AD = 2$, quindi $DC = 2 + \sqrt3$. L'ipotenusa $DB$ del triangolo $DCB$ si ottiene dal teorema di Pitagora:
$$ DB^2 = 1^2 + (2 + \sqrt3)^2 = 1 + 4 + 4\sqrt3 + 3 = 8 + 4\sqrt3 . $$
Questa radice ha una forma più semplice. Poiché $(\sqrt6 + \sqrt2)^2 = 6 + 2\sqrt{12} + 2 = 8 + 4\sqrt3$, e $\sqrt6 + \sqrt2$ è positivo, $DB = \sqrt6 + \sqrt2$.

::: proposition prop:spa-fifteen (I rapporti di 15° e 75°)
$$ \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4}, \qquad \cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}, \qquad \tan 15^\circ = 2 - \sqrt3 . $$
I rapporti di $75^\circ$ sono gli stessi numeri, con il seno e il coseno scambiati, e $\tan 75^\circ = 2 + \sqrt3$.
:::

::: proof
Nel triangolo $DCB$ l'angolo in $D$ è $15^\circ$, il cateto opposto è 1, il cateto adiacente è $2 + \sqrt3$ e l'ipotenusa è $\sqrt6 + \sqrt2$. Dunque
$$ \tan 15^\circ = \frac{1}{2 + \sqrt3} = \frac{2 - \sqrt3}{(2 + \sqrt3)(2 - \sqrt3)} = \frac{2 - \sqrt3}{4 - 3} = 2 - \sqrt3, $$
e $\sin 15^\circ = \frac{1}{\sqrt6 + \sqrt2} = \frac{\sqrt6 - \sqrt2}{6 - 2} = \frac{\sqrt6 - \sqrt2}{4}$.

Per il coseno, $\cos^2 15^\circ = 1 - \sin^2 15^\circ = 1 - \frac{8 - 4\sqrt3}{16} = \frac{8 + 4\sqrt3}{16}$, e questo è il quadrato di $\frac{\sqrt6 + \sqrt2}{4}$. Il coseno è positivo, quindi $\cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$.

L'angolo $75^\circ$ è il complementare di $15^\circ$, quindi la @prop:rtt-complement dà i suoi rapporti. In particolare $\tan 75^\circ = \frac{1}{2 - \sqrt3} = 2 + \sqrt3$.
:::

Una verifica con la calcolatrice: $\frac{\sqrt6 - \sqrt2}{4} \approx \frac{2.4495 - 1.4142}{4} \approx 0.2588$, e $\sin 15^\circ \approx 0.2588$.

::: pitfall pit:spa-roots (Le radici non si spezzano su una somma)
$\sqrt{8 + 4\sqrt3}$ non è $\sqrt8 + \sqrt{4\sqrt3}$, e $\sqrt{a + b}$ non è $\sqrt a + \sqrt b$ (@prop:surd-sum). Per verificare un'affermazione come $\sqrt{8 + 4\sqrt3} = \sqrt6 + \sqrt2$, eleva al quadrato il membro di destra e confronta. Entrambi i membri devono anche essere positivi.
:::

## L'angolo 22.5°

La stessa costruzione con il quadrato a metà dà la metà di $45^\circ$. Nella @fig:spa-fifteen (b), $BC = AC = 1$ e $AB = AD = \sqrt2$, quindi $DC = 1 + \sqrt2$. Allora
$$ \tan 22.5^\circ = \frac{1}{1 + \sqrt2} = \frac{\sqrt2 - 1}{(\sqrt2 + 1)(\sqrt2 - 1)} = \sqrt2 - 1 \approx 0.4142 . $$ {#eq:spa-tan-22}
L'ipotenusa è $DB = \sqrt{1 + (1 + \sqrt2)^2} = \sqrt{4 + 2\sqrt2}$. Questa radice non ha una forma più semplice, e il seno e il coseno risultano radici dentro radici:
$$ \sin 22.5^\circ = \frac{\sqrt{2 - \sqrt2}}{2}, \qquad \cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2} . $$ {#eq:spa-sin-22}
L'@exr:spa-twenty-two ti chiede di dimostrarle. Confrontale con $\cos 45^\circ = \frac{\sqrt2}{2}$: un'ulteriore bisezione introduce un'altra radice. L'@exr:spa-half-cos spiega il perché.

## Un poligono regolare di dodici lati

::: example ex:spa-dodecagon (Il dodecagono regolare)
Un poligono regolare di 12 lati ha i vertici su una circonferenza di raggio 1 e centro $O$. Trova il suo lato, il suo perimetro e la sua area.

Unisci $O$ ai 12 vertici. Questo divide il poligono in 12 triangoli isosceli, ciascuno con i lati uguali di lunghezza 1 e l'angolo $\frac{360^\circ}{12} = 30^\circ$ in $O$. Per l'@exr:rtt-chord, il lato è $2 \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{2} \approx 0.5176$. Il perimetro è $6(\sqrt6 - \sqrt2) \approx 6.212$.

Per l'area di un triangolo $OPQ$, prendi $OP$ come base. L'altezza da $Q$ alla retta $OP$ è il cateto opposto a $30^\circ$ in un triangolo rettangolo con ipotenusa $OQ = 1$, quindi è $\sin 30^\circ = \frac12$. L'area di un triangolo è $\frac12 \cdot 1 \cdot \frac12 = \frac14$, e l'area del poligono è $12 \cdot \frac14 = 3$.
:::

La circonferenza di raggio 1 ha lunghezza $2\pi \approx 6.283$ e area $\pi \approx 3.142$. Il poligono di 12 lati è vicino alla circonferenza, quindi il suo perimetro e la sua area sono vicini a questi numeri. Archimede trovò stime per $\pi$ con poligoni di questo tipo: dimezzò l'angolo più volte, fino a 96 lati.

::: check chk:spa-half
1. Usa il @lem:spa-half con il triangolo 3, 4, 5 per trovare la tangente della metà dell'angolo opposto al lato 3.
2. Trova $\tan 75^\circ$ e $\tan 15^\circ$, e verifica che il loro prodotto sia 1. Perché deve essere 1?
3. $\sin 15^\circ$ è la metà di $\sin 30^\circ$? Confronta i decimali.
:::
