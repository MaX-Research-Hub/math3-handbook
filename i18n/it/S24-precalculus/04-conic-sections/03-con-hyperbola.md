---
title: "L'iperbole"
source: content/S24-precalculus/04-conic-sections/03-con-hyperbola.md
source_hash: "88118adb"
translator: agent
reviewed_by: ""
---

Due microfoni distano 2 chilometri. Un fuoco d'artificio esplode da qualche parte e il botto arriva al primo microfono 3 secondi prima del secondo. Il suono si propaga a circa 340 metri al secondo, quindi il fuoco d'artificio è più vicino al primo microfono che al secondo di 1020 metri. Questo non determina un punto, ma determina una curva: i punti le cui distanze dai due microfoni differiscono di 1020 metri. L'ellisse nasceva da una somma di due distanze. Questa curva nasce da una differenza.

## La definizione

::: definition def:con-hyperbola (Iperbole)
Siano $F_1$ e $F_2$ due punti del piano alla distanza $2c$, e sia $0 < a < c$. L'**iperbole** con fuochi $F_1$ e $F_2$ e costante $2a$ è l'insieme dei punti $P$ tali che
$$ |PF_1 - PF_2| = 2a. $$
:::

Qui la condizione è $a < c$, il contrario dell'ellisse. La disuguaglianza triangolare dà $|PF_1 - PF_2| \le F_1F_2 = 2c$, quindi non esistono punti con una differenza maggiore di $2c$. I punti con $PF_1 - PF_2 = 2a$ formano un ramo, più vicino a $F_2$. I punti con $PF_2 - PF_1 = 2a$ formano l'altro ramo, più vicino a $F_1$.

::: theorem thm:con-hyperbola-equation (L'equazione di un'iperbole)
Siano $0 < a < c$ e $b = \sqrt{c^2 - a^2}$. L'iperbole con fuochi $(\pm c, 0)$ e costante $2a$ è la curva
$$ \frac{x^2}{a^2} - \frac{y^2}{b^2} = 1. $$
Per un punto $(x, y)$ di essa, le distanze dai fuochi sono $PF_1 = \left|\frac{c}{a}x + a\right|$ e $PF_2 = \left|\frac{c}{a}x - a\right|$.
:::

::: proof
Come per l'ellisse, $r_1 = PF_1$ e $r_2 = PF_2$ soddisfano $r_1^2 - r_2^2 = 4cx$. Sia $P$ sul ramo con $r_1 - r_2 = 2a$. Allora $r_1 + r_2 = \frac{4cx}{2a} = \frac{2c}{a}x$, quindi $r_1 = \frac{c}{a}x + a$ e $r_2 = \frac{c}{a}x - a$. Elevando al quadrato la prima,
$$ (x + c)^2 + y^2 = \frac{c^2}{a^2}x^2 + 2cx + a^2, $$
e, cancellati i termini $2cx$, $x^2\left(\frac{c^2}{a^2} - 1\right) - y^2 = c^2 - a^2$. Questo vuol dire $\frac{b^2}{a^2}x^2 - y^2 = b^2$, e dividendo per $b^2$ si ottiene l'equazione. L'altro ramo, con $r_2 - r_1 = 2a$, dà la stessa equazione con gli stessi passi.

Viceversa, sia $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$. Allora $y^2 = \frac{b^2}{a^2}x^2 - b^2$, e con $b^2 = c^2 - a^2$,
$$ r_1^2 = x^2 + 2cx + c^2 + \frac{c^2 - a^2}{a^2}x^2 - c^2 + a^2 = \frac{c^2}{a^2}x^2 + 2cx + a^2 = \left(\frac{c}{a}x + a\right)^2. $$
Quindi $r_1 = \left|\frac{c}{a}x + a\right|$, e nello stesso modo $r_2 = \left|\frac{c}{a}x - a\right|$. L'equazione impone $x^2 \ge a^2$. Se $x \ge a$, allora $\frac{c}{a}x \ge c > a$, tutte e due le espressioni sono positive, e $r_1 - r_2 = 2a$. Se $x \le -a$, entrambe sono negative, $r_1 = -\frac{c}{a}x - a$ e $r_2 = -\frac{c}{a}x + a$, e $r_2 - r_1 = 2a$.
:::

L'iperbole ha le stesse simmetrie dell'ellisse: rispetto a entrambi gli assi e rispetto al centro $(0, 0)$. Incontra l'asse $x$ nei vertici $(\pm a, 0)$, ma non incontra mai l'asse $y$, poiché $x = 0$ richiederebbe $y^2 = -b^2$. Il segmento tra i vertici è l'asse trasverso, di lunghezza $2a$. Per l'iperbole i tre numeri sono legati da $c^2 = a^2 + b^2$, quindi ora $c$ è il più grande.

## Gli asintoti

La @fig:con-hyperbola suggerisce che lontano dal centro i rami seguono da vicino due rette, le diagonali del rettangolo con vertici $(\pm a, \pm b)$. Queste sono le rette $y = \pm\frac{b}{a}x$.

::: figure fig:con-hyperbola {fig=s24-con-hyperbola width=0.85}
L'iperbole $\frac{x^2}{4} - \frac{y^2}{9/4} = 1$, con $a = 2$, $b = \frac{3}{2}$ e fuochi $(\pm\frac{5}{2}, 0)$. Gli asintoti $y = \pm\frac{3}{4}x$ sono le diagonali del rettangolo tratteggiato con vertici $(\pm a, \pm b)$. Per il punto $P$, $PF_1 - PF_2 = 4$.
:::

::: proposition prop:con-asymptotes (Gli asintoti di un'iperbole)
L'iperbole $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ ha come asintoti le rette $y = \frac{b}{a}x$ e $y = -\frac{b}{a}x$. Più precisamente, per il punto $\left(x, \frac{b}{a}\sqrt{x^2 - a^2}\right)$ della parte superiore destra, con $x \ge a$,
$$ 0 < \frac{b}{a}x - \frac{b}{a}\sqrt{x^2 - a^2} \le \frac{ab}{x}. $$
:::

::: proof
Moltiplichiamo e dividiamo per $x + \sqrt{x^2 - a^2}$, che è positivo:
$$ x - \sqrt{x^2 - a^2} = \frac{x^2 - (x^2 - a^2)}{x + \sqrt{x^2 - a^2}} = \frac{a^2}{x + \sqrt{x^2 - a^2}}. $$
La frazione è positiva, e il suo denominatore è almeno $x$, quindi la frazione è al massimo $\frac{a^2}{x}$. Moltiplichiamo per $\frac{b}{a}$. Le altre tre parti della curva seguono per simmetria.
:::

Al crescere di $x$, $\frac{ab}{x}$ tende a 0, e la curva si avvicina alla retta quanto si vuole senza toccarla. È l'[[slant-asymptote|asintoto obliquo]] di S17, ma per una curva che non è il grafico di un'unica funzione. Per disegnare bene un'iperbole, comincia dal rettangolo e dalle sue diagonali. Poi traccia i rami, che passano per i vertici e si accostano alle diagonali.

::: example ex:con-hyperbola-read (Leggere un'iperbole)
Disegna $9x^2 - 16y^2 = 144$. Dividi per 144: $\frac{x^2}{16} - \frac{y^2}{9} = 1$. Quindi $a = 4$, $b = 3$, e $c^2 = 16 + 9 = 25$. I vertici sono $(\pm 4, 0)$, i fuochi $(\pm 5, 0)$, e gli asintoti $y = \pm\frac{3}{4}x$. Il rettangolo ha vertici $(\pm 4, \pm 3)$. Per $x = 8$ la curva ha $y = \frac{3}{4}\sqrt{48} \approx 5.20$, mentre l'asintoto ha $y = 6$: la distanza è $0.80$, minore della stima $\frac{ab}{x} = 1.5$.
:::

::: pitfall pit:con-hyperbola-axis (In che direzione si apre?)
L'iperbole si apre lungo l'asse del quadrato positivo. Quindi $\frac{y^2}{9} - \frac{x^2}{16} = 1$ si apre in alto e in basso, con vertici $(0, \pm 3)$ e fuochi $(0, \pm 5)$, anche se 16 è il numero più grande. Per l'ellisse è il denominatore più grande a decidere la direzione. Per l'iperbole la decide il segno.
:::

::: example ex:con-microphones (Localizzare un suono)
Torniamo ai microfoni dell'inizio della sezione. Mettiamoli in $(-1, 0)$ e $(1, 0)$, in chilometri, quindi $c = 1$. Il fuoco d'artificio è più vicino al primo microfono di $1.02$ km, quindi si trova sul ramo vicino a $(-1, 0)$ con $2a = 1.02$, cioè $a = 0.51$. Allora $b^2 = 1 - 0.2601 = 0.7399$, e il fuoco d'artificio si trova su
$$ \frac{x^2}{0.2601} - \frac{y^2}{0.7399} = 1, \qquad x < 0. $$
Un terzo microfono dà una seconda iperbole, e il fuoco d'artificio è dove le due curve si incontrano. Nel XX secolo le navi usavano questo principio per trovare la propria posizione con i segnali radio.
:::

## La curva $y = \frac{1}{x}$

S17 ha chiamato iperbole il grafico di $y = \frac{1}{x}$. Ha gli assi coordinati come asintoti e non è della forma $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$. È comunque un'iperbole, ruotata di $45^\circ$, come mostra la @fig:con-xy.

::: figure fig:con-xy {fig=s24-con-xy width=0.5}
La curva $xy = 1$ è un'iperbole con vertici $(1, 1)$ e $(-1, -1)$ sulla retta $y = x$, fuochi $\left(\pm\sqrt{2}, \pm\sqrt{2}\right)$ e assi coordinati come asintoti.
:::

::: example ex:con-xy (L'iperbole $xy = 1$)
Misura la posizione di un punto lungo la retta $y = x$ e in direzione perpendicolare, con le nuove coordinate $u = \frac{x + y}{\sqrt{2}}$ e $v = \frac{y - x}{\sqrt{2}}$. Queste sono le coordinate in assi ruotati di $45^\circ$, una [[rotation-about-a-point|rotazione]] attorno all'origine, quindi le distanze si conservano. Allora
$$ u^2 - v^2 = \frac{(x + y)^2 - (y - x)^2}{2} = \frac{4xy}{2} = 2xy. $$
Quindi $xy = 1$ diventa $u^2 - v^2 = 2$, cioè $\frac{u^2}{2} - \frac{v^2}{2} = 1$. Questa è un'iperbole con $a = b = \sqrt{2}$ e $c = 2$. I suoi vertici sono in $u = \pm\sqrt{2}$, $v = 0$, che sono i punti $(1, 1)$ e $(-1, -1)$. I suoi fuochi sono in $u = \pm 2$ sulla retta $y = x$, che sono $\left(\sqrt{2}, \sqrt{2}\right)$ e $\left(-\sqrt{2}, -\sqrt{2}\right)$.
:::

Un'iperbole con $a = b$ ha asintoti perpendicolari tra loro, e si dice equilatera. Ogni grafico $y = \frac{k}{x}$ con $k > 0$ è un'iperbole equilatera.

::: check chk:con-hyperbola
1. Trova i vertici, i fuochi e gli asintoti di $\frac{x^2}{9} - \frac{y^2}{16} = 1$.
2. Trova l'equazione dell'iperbole con fuochi $(\pm 13, 0)$ e vertici $(\pm 5, 0)$.
3. In che direzione si apre $y^2 - 4x^2 = 4$? Trova i suoi fuochi.
4. Trova i vertici e i fuochi dell'iperbole $xy = 8$.
:::
