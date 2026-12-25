---
title: "L'ellisse"
source: content/S24-precalculus/04-conic-sections/02-con-ellipse.md
source_hash: "cdf5d8c5"
translator: agent
reviewed_by: ""
---

Un giardiniere che vuole un'aiuola ovale conficca due paletti nel terreno e vi lega i due capi di una corda. La corda è più lunga della distanza tra i paletti. Con un bastone premuto contro la corda e la corda sempre tesa, il giardiniere fa un giro attorno ai paletti, e il bastone traccia un ovale nel terreno. Ogni punto dell'ovale ha la stessa proprietà: le sue distanze dai due paletti hanno per somma la lunghezza della corda.

## La definizione

::: definition def:con-ellipse (Ellisse)
Siano $F_1$ e $F_2$ due punti del piano alla distanza $2c$ tra loro, e sia $a > c$. L'**ellisse** con i fuochi $F_1$ e $F_2$ e la costante $2a$ è l'insieme dei punti $P$ tali che
$$ PF_1 + PF_2 = 2a. $$
I punti $F_1$ e $F_2$ sono i fuochi dell'ellisse. Ognuno di essi è un **fuoco**.
:::

La condizione $a > c$ è necessaria. Se $2a = 2c$, i punti con $PF_1 + PF_2 = 2c$ formano il segmento $F_1F_2$, per la disuguaglianza triangolare di S12. Se $2a < 2c$, non esistono punti di questo tipo. Se $c = 0$, i due fuochi coincidono in un solo punto $F$, e l'ellisse è la circonferenza di centro $F$ e raggio $a$.

La @fig:con-string mostra il metodo sulla carta. Per trovare un'equazione, mettiamo i fuochi sull'asse $x$, in $F_1 = (-c, 0)$ e $F_2 = (c, 0)$, così che il punto medio di $F_1F_2$ sia l'origine.

::: figure fig:con-string {fig=s24-con-string width=0.75}
Il metodo del giardiniere con due puntine in $F_1$ e $F_2$ e uno spago di lunghezza 6 legato alle puntine. Una matita in $P$ tiene teso lo spago, quindi $PF_1 + PF_2 = 6$ in ogni punto che traccia.
:::

::: theorem thm:con-ellipse-equation (L'equazione di un'ellisse)
Siano $0 \le c < a$ e $b = \sqrt{a^2 - c^2}$. L'ellisse con i fuochi $(\pm c, 0)$ e la costante $2a$ è la curva
$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} = 1. $$
Per un punto $(x, y)$ di essa, le distanze dai fuochi sono $PF_1 = a + \frac{c}{a}x$ e $PF_2 = a - \frac{c}{a}x$.
:::

::: proof
Sia $P = (x, y)$, e poniamo $r_1 = PF_1$ e $r_2 = PF_2$. Per la formula della distanza, $r_1^2 = (x + c)^2 + y^2$ e $r_2^2 = (x - c)^2 + y^2$. Sottraendo, quasi tutti i termini si cancellano:
$$ r_1^2 - r_2^2 = 4cx. $$

Supponiamo prima che $P$ stia sull'ellisse, quindi $r_1 + r_2 = 2a$. Poiché $r_1^2 - r_2^2 = (r_1 + r_2)(r_1 - r_2)$, si ottiene $r_1 - r_2 = \frac{4cx}{2a} = \frac{2c}{a}x$. Sommando e sottraendo questa relazione e $r_1 + r_2 = 2a$ si ha $r_1 = a + \frac{c}{a}x$ e $r_2 = a - \frac{c}{a}x$. Ora eleviamo al quadrato la prima:
$$ (x + c)^2 + y^2 = a^2 + 2cx + \frac{c^2}{a^2}x^2. $$
I termini $2cx$ si cancellano, e quello che resta è $x^2\left(1 - \frac{c^2}{a^2}\right) + y^2 = a^2 - c^2$, cioè $\frac{b^2}{a^2}x^2 + y^2 = b^2$. Dividiamo per $b^2$.

Viceversa, sia $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$. Allora $x^2 \le a^2$, quindi $|x| \le a$, e $y^2 = b^2 - \frac{b^2}{a^2}x^2$. Sostituiamo, usando $b^2 = a^2 - c^2$:
$$ r_1^2 = x^2 + 2cx + c^2 + a^2 - c^2 - \frac{a^2 - c^2}{a^2}x^2 = \frac{c^2}{a^2}x^2 + 2cx + a^2 = \left(a + \frac{c}{a}x\right)^2. $$
Poiché $|x| \le a$ e $c < a$, si ha $\frac{c}{a}|x| < a$, quindi $a + \frac{c}{a}x > 0$ e $r_1 = a + \frac{c}{a}x$. Allo stesso modo $r_2 = a - \frac{c}{a}x$, e $r_1 + r_2 = 2a$.
:::

La dimostrazione ha due parti, e servono tutte e due. La prima mostra che ogni punto dell'ellisse soddisfa l'equazione. La seconda mostra che ogni soluzione dell'equazione è un punto dell'ellisse, quindi l'equazione non ha punti in più. Elevare al quadrato può aggiungere soluzioni, come in S17, e la seconda parte verifica che qui non è successo.

## Le parti di un'ellisse

L'equazione $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ non cambia quando si sostituisce $x$ con $-x$, oppure $y$ con $-y$. Quindi l'ellisse è simmetrica rispetto a entrambi gli assi e rispetto all'origine, che è il suo centro. Incontra l'asse $x$ nei vertici $(\pm a, 0)$ e l'asse $y$ in $(0, \pm b)$. Il segmento da $(-a, 0)$ ad $(a, 0)$ è l'**asse maggiore**, di lunghezza $2a$, e il segmento da $(0, -b)$ a $(0, b)$ è l'asse minore, di lunghezza $2b$. I numeri $a$ e $b$ sono i semassi. I fuochi stanno sull'asse maggiore.

I tre numeri $a$, $b$ e $c$ sono legati da $a^2 = b^2 + c^2$, e la @fig:con-ellipse-parts mostra il perché. L'estremo $(0, b)$ dell'asse minore è equidistante dai due fuochi, quindi ciascuna distanza vale $a$. Il triangolo rettangolo con vertici $(0, 0)$, $(c, 0)$ e $(0, b)$ ha allora ipotenusa $a$, e il teorema di Pitagora dà $b^2 + c^2 = a^2$. A parole: la distanza dall'estremo dell'asse minore a un fuoco è il semiasse maggiore.

::: figure fig:con-ellipse-parts {fig=s24-con-ellipse-parts width=0.8}
L'ellisse $\frac{x^2}{25} + \frac{y^2}{9} = 1$, con l'asse maggiore (spesso) da $(-5, 0)$ a $(5, 0)$, l'asse minore da $(0, -3)$ a $(0, 3)$ e i fuochi $(\pm 4, 0)$. Il triangolo rettangolo colorato ha i cateti $b$ e $c$ e l'ipotenusa $a$.
:::

::: example ex:con-ellipse-read (Leggere un'ellisse)
Disegna $9x^2 + 25y^2 = 225$ e trova i suoi fuochi. Dividi per 225: $\frac{x^2}{25} + \frac{y^2}{9} = 1$. Quindi $a = 5$ e $b = 3$, i vertici sono $(\pm 5, 0)$ e gli estremi dell'asse minore sono $(0, \pm 3)$. Allora $c^2 = 25 - 9 = 16$, quindi i fuochi sono $(\pm 4, 0)$. Questa è l'ellisse della @fig:con-ellipse-parts. Una verifica: il punto $(4, \frac{9}{5})$ sta sulla curva, poiché $\frac{16}{25} + \frac{81}{25 \cdot 9} = \frac{16}{25} + \frac{9}{25} = 1$. Le sue distanze dai fuochi sono $\frac{9}{5}$ e $\sqrt{64 + \frac{81}{25}} = \frac{41}{5}$, con somma $10 = 2a$.
:::

::: example ex:con-ellipse-upright (Un'ellisse verticale)
L'equazione $\frac{x^2}{4} + \frac{y^2}{13} = 1$ ha il denominatore più grande sotto $y^2$. Quindi l'asse maggiore sta sull'asse $y$, da $(0, -\sqrt{13})$ a $(0, \sqrt{13})$, e i semassi sono $a = \sqrt{13}$ e $b = 2$. Allora $c^2 = 13 - 4 = 9$, e i fuochi sono $(0, \pm 3)$. I ruoli di $x$ e $y$ sono scambiati, ma i fuochi stanno sempre sull'asse più lungo.
:::

::: example ex:con-ellipse-find (Trovare l'equazione)
Trova l'ellisse con i fuochi $(\pm 3, 0)$ che passa per $(0, 4)$. Il punto $(0, 4)$ è l'estremo dell'asse minore, quindi $b = 4$, e $a^2 = b^2 + c^2 = 16 + 9 = 25$. L'ellisse è $\frac{x^2}{25} + \frac{y^2}{16} = 1$, con costante $2a = 10$: il giardiniere ha bisogno di una corda di 10 metri e di due paletti distanti 6 metri.
:::

::: pitfall pit:con-ellipse-sign (Il segno in $c^2 = a^2 - b^2$)
Per un'ellisse, il fuoco sta dentro la curva, quindi $c < a$, e $c^2 = a^2 - b^2$. Scrivere $c^2 = a^2 + b^2$ mette i fuochi fuori dall'ellisse. Nell'@ex:con-ellipse-read darebbe $c = \sqrt{34} \approx 5.8$, oltre il vertice $(5, 0)$. Un controllo rapido è il triangolo della @fig:con-ellipse-parts: $a$ è la sua ipotenusa, quindi $a$ è il più grande dei tre numeri.
:::

Un'ellisse è una circonferenza dilatata in una direzione. La dilatazione $(x, y) \mapsto \left(x, \frac{b}{a}y\right)$ della @sec:nfo-transformations manda la circonferenza $x^2 + y^2 = a^2$ in $x^2 + \left(\frac{a}{b}y\right)^2 = a^2$, cioè $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$. L'ellisse è una circonferenza quando $b = a$, cioè quando $c = 0$ e i due fuochi coincidono.

## Le sfere di Dandelin

Ora abbiamo due ellissi: le sezioni chiuse di un cono nella @sec:con-slices, e le curve del giardiniere. Nel 1822 Germinal Dandelin, un matematico che lavorava in Belgio, dimostrò, senza alcuna equazione, che sono la stessa cosa. Serve un fatto sulle sfere: i segmenti di tangente condotti da un punto $P$ esterno a una sfera hanno tutti la stessa lunghezza. Infatti, se $PT$ tocca la sfera in $T$, il raggio $OT$ è perpendicolare a $PT$, e il teorema di Pitagora dà $PT^2 = PO^2 - r^2$. Questo valore è lo stesso per ogni tangente da $P$, come nel @thm:cir-equal-tangents per una circonferenza. La @fig:con-dandelin mostra le due sfere della dimostrazione.

::: figure fig:con-dandelin {fig=s24-con-dandelin width=0.6}
Le sfere di Dandelin per una sezione con inclinazione $20^\circ$ di un cono con semiapertura $30^\circ$, vista di lato. La sfera piccola tocca il piano in $F_1$ e la grande in $F_2$. Ognuna tocca il cono lungo una circonferenza, qui vista di taglio come una corda orizzontale tratteggiata.
:::

::: proposition prop:con-dandelin (Le sfere di Dandelin)
Una sezione chiusa di un cono fatta con un piano è un'ellisse. I suoi fuochi sono i punti in cui due sfere interne al cono, ciascuna tangente al cono e al piano, toccano il piano.
:::

::: proof
Supponiamo che il piano tagli il cono secondo una curva chiusa. Una sfera con il centro sull'asse tocca il cono lungo una circonferenza orizzontale. Fai crescere una sfera di questo tipo sotto il piano finché tocca anche il piano, in un punto $F_1$, e fai crescere una seconda sopra il piano finché tocca il piano in $F_2$, come nella @fig:con-dandelin. Siano $K_1$ e $K_2$ le due circonferenze lungo cui le sfere toccano il cono.

Prendiamo un punto qualsiasi $P$ della sezione e tracciamo la generatrice del cono per $P$. Incontra $K_1$ in un punto $Q_1$ e $K_2$ in $Q_2$, e $P$ sta tra i due. I segmenti $PF_1$ e $PQ_1$ toccano entrambi la sfera inferiore, $PF_1$ perché sta nel piano tangente e $PQ_1$ perché sta lungo il cono. Quindi $PF_1 = PQ_1$, e allo stesso modo $PF_2 = PQ_2$. Allora
$$ PF_1 + PF_2 = PQ_1 + PQ_2 = Q_1Q_2. $$
La lunghezza $Q_1Q_2$ è la distanza misurata lungo una generatrice tra due circonferenze orizzontali, ed è la stessa per ogni generatrice. Quindi $PF_1 + PF_2$ è lo stesso per ogni punto $P$ della sezione.
:::

La dimostrazione chiarisce il ruolo del punto $D$ del @pit:con-circle-only. I fuochi della sezione sono i punti in cui le sfere toccano il piano, e non hanno niente a che fare con l'asse del cono.

::: check chk:con-ellipse
1. Trova i vertici, gli estremi dell'asse minore e i fuochi di $4x^2 + y^2 = 16$.
2. Trova l'equazione dell'ellisse con i fuochi $(\pm 5, 0)$ e i vertici $(\pm 13, 0)$.
3. Un punto $P$ dell'ellisse $\frac{x^2}{25} + \frac{y^2}{9} = 1$ ha $x = 2.5$. A che distanza sta da ciascun fuoco?
4. Due paletti distano 8 metri tra loro, e la corda è lunga 10 metri. Quanto è larga l'aiuola?
:::
