---
title: Soluzioni
source: content/S24-precalculus/04-conic-sections/solutions.md
source_hash: "a15fb53b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:con-slices
1. Qui $90^\circ - \alpha = 45^\circ$. Il taglio è un'ellisse per $\theta < 45^\circ$ (una circonferenza per $\theta = 0^\circ$), una parabola per $\theta = 45^\circ$ e un'iperbole per $\theta > 45^\circ$.
2. Qui $k = 1$, quindi $A = \sin^2 30^\circ - \cos^2 30^\circ = -\frac{1}{2}$, $B = 2 \cdot 2 \cdot \frac{1}{2} = 2$ e $C = 4$. Il taglio è $v^2 = -\frac{1}{2}u^2 + 2u + 4$. Completando il quadrato, $\frac{1}{2}(u - 2)^2 + v^2 = 6$, cioè $\frac{(u - 2)^2}{12} + \frac{v^2}{6} = 1$: un'ellisse, come prevede $30^\circ < 45^\circ$.
3. Per $\theta = 0$, $A = -1$ e $B = 0$, quindi $u^2 + v^2 = k^2d^2$. Nella figura, ogni punto del cono all'altezza $d$ si trova alla stessa distanza $kd$ dall'asse.
4. Qui $90^\circ - \alpha = 60^\circ < 70^\circ$, quindi il taglio è formato da due rette che si incontrano nel vertice.
:::

::: answer chk:con-ellipse
1. Dividi per 16: $\frac{x^2}{4} + \frac{y^2}{16} = 1$. L'asse maggiore è verticale, con vertici $(0, \pm 4)$, e l'asse minore termina in $(\pm 2, 0)$. Poiché $c^2 = 16 - 4 = 12$, i fuochi sono $\left(0, \pm 2\sqrt{3}\right)$.
2. Qui $c = 5$ e $a = 13$, quindi $b^2 = 169 - 25 = 144$, e l'ellisse è $\frac{x^2}{169} + \frac{y^2}{144} = 1$.
3. Qui $a = 5$ e $c = 4$, quindi $PF_1 = 5 + \frac{4}{5} \cdot 2.5 = 7$ e $PF_2 = 5 - 2 = 3$.
4. Qui $2c = 8$ e $2a = 10$, quindi $b = \sqrt{25 - 16} = 3$. L'aiuola è lunga 10 metri e largo 6 metri.
:::

::: answer chk:con-hyperbola
1. Qui $a = 3$, $b = 4$ e $c = 5$. I vertici sono $(\pm 3, 0)$, i fuochi $(\pm 5, 0)$ e gli asintoti $y = \pm\frac{4}{3}x$.
2. Qui $c = 13$ e $a = 5$, quindi $b^2 = 169 - 25 = 144$, e l'iperbole è $\frac{x^2}{25} - \frac{y^2}{144} = 1$.
3. Dividi per 4: $\frac{y^2}{4} - x^2 = 1$. Il quadrato di $y$ è positivo, quindi si apre in alto e in basso. Poiché $c^2 = 4 + 1 = 5$, i fuochi sono $\left(0, \pm\sqrt{5}\right)$.
4. Con le coordinate dell'@ex:con-xy, $xy = 8$ diventa $u^2 - v^2 = 16$, quindi $a = b = 4$ e $c = 4\sqrt{2}$. I vertici sono in $u = \pm 4$ sulla retta $y = x$, cioè i punti $\left(2\sqrt{2}, 2\sqrt{2}\right)$ e $\left(-2\sqrt{2}, -2\sqrt{2}\right)$. I fuochi sono in $u = \pm 4\sqrt{2}$, cioè i punti $(4, 4)$ e $(-4, -4)$.
:::

::: answer chk:con-parabola
1. L'ingrandimento $(x, y) \mapsto (3x, 3y)$. Porta $(1, 3)$ in $(3, 9)$, e $9 = 3^2$.
2. I primi due hanno i semiassi 3 e 2, e 6 e 4. Il secondo è il primo ingrandito del fattore 2, quindi sono simili. Il terzo ha i semiassi 2 e 1, con rapporto 2 al posto di $\frac{3}{2}$, quindi non è simile ai primi due.
3. L'ellisse è $\frac{(x - 5)^2}{25} + \frac{y^2}{9} = 1$. Per $x = 1$, $y^2 = 9\left(1 - \frac{16}{25}\right) = \frac{81}{25} = 3.24$.
4. $y^2 = 8x$ ha $4f = 8$, quindi il fuoco è $(2, 0)$. $y = \frac{x^2}{8}$ è $x^2 = 8y$, quindi il fuoco è $(0, 2)$.
:::

::: answer chk:con-general
1. $(x + 3)^2 - 9 + 4(y - 1)^2 - 4 + 9 = 0$, quindi $\frac{(x + 3)^2}{4} + (y - 1)^2 = 1$. Il centro è $(-3, 1)$ e i semiassi sono 2 e 1.
2. $4(x - 1)^2 - 4 - (y + 2)^2 + 4 = 4$, quindi $(x - 1)^2 - \frac{(y + 2)^2}{4} = 1$. Il centro è $(1, -2)$, i vertici sono $(0, -2)$ e $(2, -2)$ e gli asintoti sono $y + 2 = \pm 2(x - 1)$.
3. $(x + 3)^2 - 8 = 4y$, quindi $y = \frac{1}{4}(x + 3)^2 - 2$. Il vertice è $(-3, -2)$ e l'asse è la retta $x = -3$.
4. $AC = -15 < 0$, quindi è un'iperbole o due rette incidenti.
:::

## Esercizi

::: solution exr:con-identify
Qui $90^\circ - \alpha = 70^\circ$. Per $\theta = 50^\circ$ il taglio è un'ellisse, per $70^\circ$ una parabola e per $85^\circ$ un'iperbole.
:::

::: solution exr:con-ellipse-parts
(a) $a = 4$, $b = \sqrt{7}$, $c = \sqrt{16 - 7} = 3$. I vertici sono $(\pm 4, 0)$, l'asse minore termina in $\left(0, \pm\sqrt{7}\right)$, gli assi hanno lunghezze 8 e $2\sqrt{7}$, e i fuochi sono $(\pm 3, 0)$. (b) $\frac{x^2}{4} + \frac{y^2}{25} = 1$, un'ellisse verticale con $a = 5$, $b = 2$ e $c = \sqrt{21}$. I vertici sono $(0, \pm 5)$, l'asse minore termina in $(\pm 2, 0)$, gli assi hanno lunghezze 10 e 4, e i fuochi sono $\left(0, \pm\sqrt{21}\right)$.
:::

::: solution exr:con-hyperbola-parts
(a) $a = 3$, $b = \sqrt{7}$, $c = 4$. I vertici sono $(\pm 3, 0)$, i fuochi $(\pm 4, 0)$ e gli asintoti $y = \pm\frac{\sqrt{7}}{3}x$. (b) $\frac{y^2}{4} - \frac{x^2}{16} = 1$ si apre in alto e in basso, con $a = 2$, $b = 4$ e $c = \sqrt{20} = 2\sqrt{5}$. I vertici sono $(0, \pm 2)$, i fuochi $\left(0, \pm 2\sqrt{5}\right)$ e gli asintoti $y = \pm\frac{1}{2}x$. Il rettangolo ha vertici $(\pm 4, \pm 2)$.
:::

::: solution exr:con-ellipse-data
L'asse maggiore è verticale, con $a = 4$ e $c = 2$, quindi $b^2 = 12$. L'ellisse è $\frac{x^2}{12} + \frac{y^2}{16} = 1$.
:::

::: solution exr:con-name
(a) Una circonferenza. (b) $\frac{x^2}{9} + y^2 = 1$, un'ellisse. (c) $\frac{x^2}{9} - y^2 = 1$, un'iperbole. (d) $x = 9y^2 + 9$, una parabola che si apre verso destra. (e) Nessun punto, poiché il primo membro non è mai negativo.
:::

::: solution exr:con-complete-ellipse
$9(x + 2)^2 - 36 + 4(y - 3)^2 - 36 + 36 = 0$, quindi $9(x + 2)^2 + 4(y - 3)^2 = 36$ e $\frac{(x + 2)^2}{4} + \frac{(y - 3)^2}{9} = 1$. Il centro è $(-2, 3)$. L'asse maggiore è verticale con $a = 3$, quindi i vertici sono $(-2, 0)$ e $(-2, 6)$. Poiché $c = \sqrt{9 - 4} = \sqrt{5}$, i fuochi sono $\left(-2, 3 \pm \sqrt{5}\right)$.
:::

::: solution exr:con-complete-hyperbola
$9(x - 3)^2 - 81 - 16(y + 2)^2 + 64 - 127 = 0$, quindi $9(x - 3)^2 - 16(y + 2)^2 = 144$ e $\frac{(x - 3)^2}{16} - \frac{(y + 2)^2}{9} = 1$. Il centro è $(3, -2)$, con $a = 4$, $b = 3$ e $c = 5$. I vertici sono $(-1, -2)$ e $(7, -2)$, i fuochi $(-2, -2)$ e $(8, -2)$ e gli asintoti $y + 2 = \pm\frac{3}{4}(x - 3)$.
:::

::: solution exr:con-arch
Metti il centro dell'arco nell'origine. L'arco è la metà superiore di $\frac{x^2}{100} + \frac{y^2}{36} = 1$. Un punto a 4 metri da un estremo ha $x = \pm 6$, quindi $y = 6\sqrt{1 - 0.36} = 6 \cdot 0.8 = 4.8$ metri.
:::

::: solution exr:con-focal-radii
Qui $a = 5$, $b = 4$ e $c = 3$. Per il @thm:con-ellipse-equation, $PF_1 = 5 + \frac{3}{5}x = 7$, quindi $x = \frac{10}{3}$. Poi $y^2 = 16\left(1 - \frac{100}{225}\right) = \frac{80}{9}$. I punti sono $\left(\frac{10}{3}, \pm\frac{4\sqrt{5}}{3}\right)$.
:::

::: solution exr:con-asymptotes-data
I vertici danno $a = 3$, e gli asintoti danno $\frac{b}{a} = 2$, quindi $b = 6$. L'iperbole è $\frac{x^2}{9} - \frac{y^2}{36} = 1$. Poiché $c^2 = 9 + 36 = 45$, i fuochi sono $\left(\pm 3\sqrt{5}, 0\right)$.
:::

::: solution exr:con-cut-equation
Qui $k = 1$, $A = \frac{3}{4} - \frac{1}{4} = \frac{1}{2}$, $B = 2\sin 60^\circ = \sqrt{3}$ e $C = 1$. Il taglio è $v^2 = \frac{1}{2}u^2 + \sqrt{3}\,u + 1$. Completando il quadrato, $v^2 = \frac{1}{2}\left(u + \sqrt{3}\right)^2 - \frac{1}{2}$, cioè $\left(u + \sqrt{3}\right)^2 - \frac{v^2}{1/2} = 1$. Questa è un'iperbole con centro in $u = -\sqrt{3}$, $v = 0$, e con $a = 1$ e $b = \frac{1}{\sqrt{2}}$.
:::

::: solution exr:con-microphones
Qui $c = 2$ e $2a = 2.4$, quindi $a = 1.2$ e $b^2 = 4 - 1.44 = 2.56$. Il botto si trova sul ramo di $\frac{x^2}{1.44} - \frac{y^2}{2.56} = 1$ con $x < 0$, più vicino al primo microfono. Con $y = 3$: $x^2 = 1.44\left(1 + \frac{9}{2.56}\right) = 1.44 \cdot 4.515625 = 6.5025$, quindi $x = -2.55$. Il botto è arrivato dal punto $(-2.55, 3)$.
:::

::: hint exr:con-latus
La corda per $F_1 = (-c, 0)$ sta sulla retta $x = -c$. Per il secondo metodo, osserva che $PF_1 = |y|$ per un punto $P$ di questa corda.
:::

::: solution exr:con-latus
Dall'equazione: per $x = -c$, $y^2 = b^2\left(1 - \frac{c^2}{a^2}\right) = \frac{b^2(a^2 - c^2)}{a^2} = \frac{b^4}{a^2}$, quindi $y = \pm\frac{b^2}{a}$ e la corda ha lunghezza $\frac{2b^2}{a}$. Dalla formula: un punto $P = (-c, y)$ della corda si trova direttamente sopra o sotto $F_1$, quindi $PF_1 = |y|$. Inoltre $PF_1 = a + \frac{c}{a}(-c) = \frac{a^2 - c^2}{a} = \frac{b^2}{a}$. Quindi di nuovo $|y| = \frac{b^2}{a}$.
:::

::: hint exr:con-rectangle
Un vertice $(x, y)$ nel primo quadrante dà l'area $4xy$. Applica la disuguaglianza tra le medie ai due numeri $\frac{x^2}{a^2}$ e $\frac{y^2}{b^2}$, la cui somma è 1.
:::

::: solution exr:con-rectangle
Sia $(x, y)$ con $x, y > 0$ il vertice nel primo quadrante, quindi l'area è $4xy$. Per il @thm:ieq-mean applicato a $\frac{x^2}{a^2}$ e $\frac{y^2}{b^2}$,
$$ \frac{xy}{ab} = \sqrt{\frac{x^2}{a^2} \cdot \frac{y^2}{b^2}} \le \frac{1}{2}\left(\frac{x^2}{a^2} + \frac{y^2}{b^2}\right) = \frac{1}{2}. $$
Quindi $4xy \le 2ab$. L'uguaglianza vale quando $\frac{x^2}{a^2} = \frac{y^2}{b^2} = \frac{1}{2}$, cioè nei vertici $\left(\pm\frac{a}{\sqrt{2}}, \pm\frac{b}{\sqrt{2}}\right)$. Per una circonferenza, $a = b$, il rettangolo è un quadrato di area $2a^2$.
:::

::: hint exr:con-hyperbola-param
Calcola $x + y$ e $x - y$. Per la seconda parte, un punto del ramo destro ha $x > |y|$.
:::

::: solution exr:con-hyperbola-param
Abbiamo $x + y = t$ e $x - y = \frac{1}{t}$, quindi $x^2 - y^2 = (x + y)(x - y) = 1$. Inoltre $x \ge 1$ per la disuguaglianza tra le medie, quindi il punto sta sul ramo destro. Viceversa, sia $x^2 - y^2 = 1$ con $x \ge 1$. Allora $x^2 = 1 + y^2 > y^2$, quindi $x > |y|$ e $t = x + y > 0$. Allora $x - y = \frac{1}{t}$, e sommando e sottraendo si ottengono le formule per $x$ e $y$. Il numero $t$ è $x + y$, quindi è unico.
:::

::: hint exr:con-rational
Dividi: $\frac{2x + 1}{x - 1} = 2 + \frac{3}{x - 1}$. Poi porta il centro nell'origine.
:::

::: solution exr:con-rational
Poiché $y = 2 + \frac{3}{x - 1}$, il grafico è $(x - 1)(y - 2) = 3$, la curva $XY = 3$ nelle coordinate $X = x - 1$ e $Y = y - 2$. Con il metodo dell'@ex:con-xy, $XY = 3$ diventa $u^2 - v^2 = 6$, un'iperbole equilatera con $a = b = \sqrt{6}$ e $c = 2\sqrt{3}$. Quindi il grafico è un'iperbole con centro $(1, 2)$ e asintoti $x = 1$ e $y = 2$. I suoi vertici sono in $u = \pm\sqrt{6}$ sulla retta $Y = X$, dove $X = Y = \pm\sqrt{3}$: i punti $\left(1 + \sqrt{3}, 2 + \sqrt{3}\right)$ e $\left(1 - \sqrt{3}, 2 - \sqrt{3}\right)$. I suoi fuochi sono in $u = \pm 2\sqrt{3}$, dove $X = Y = \pm\sqrt{6}$: i punti $\left(1 + \sqrt{6}, 2 + \sqrt{6}\right)$ e $\left(1 - \sqrt{6}, 2 - \sqrt{6}\right)$.
:::

::: hint exr:con-two-circles
Siano $P$ il centro e $\rho$ il raggio di $K$. Scrivi $PF_1$ e $PF_2$ in termini di $\rho$, e sommali.
:::

::: solution exr:con-two-circles
Siano $F_1 = (-3, 0)$ e $F_2 = (3, 0)$, e siano $P$ il centro e $\rho$ il raggio di $K$. Tangente esternamente a $K_1$ significa $PF_1 = \rho + 1$. Tangente internamente a $K_2$ significa $PF_2 = 9 - \rho$. Sommando, $PF_1 + PF_2 = 10$, e $\rho$ si elimina. Quindi $P$ sta sull'ellisse con fuochi $(\pm 3, 0)$ e $a = 5$, che ha $b = 4$: $\frac{x^2}{25} + \frac{y^2}{16} = 1$. Per $K_3$, tangente esternamente significa $PF_2 = \rho + 2$, quindi $PF_2 - PF_1 = 1$. Ora $P$ sta sul ramo più vicino a $F_1$ dell'iperbole con $c = 3$ e $a = \frac{1}{2}$, che ha $b^2 = 9 - \frac{1}{4} = \frac{35}{4}$: il ramo $x < 0$ di $4x^2 - \frac{4y^2}{35} = 1$.
:::

::: hint exr:con-every-ellipse
Con $k = 1$, $A = -\cos 2\theta$. Completa il quadrato nella @prop:con-cut, e confronta i due semiassi. Per la seconda parte, osserva che ogni lunghezza del taglio è proporzionale a $d$.
:::

::: solution exr:con-every-ellipse
Con $\alpha = 45^\circ$, $k = 1$ e $A = \sin^2\theta - \cos^2\theta = -\cos 2\theta$, che è negativo per $\theta < 45^\circ$. Completando il quadrato, il taglio è $\cos 2\theta\,(u - u_0)^2 + v^2 = G$ con un opportuno $G > 0$. I suoi semiassi sono $\sqrt{G/\cos 2\theta}$ lungo la pendenza e $\sqrt{G}$ perpendicolarmente. Il primo è il maggiore, quindi l'asse minore è $\sqrt{\cos 2\theta}$ volte l'asse maggiore.

Ora prendi qualsiasi ellisse con semiassi $a \ge b$, e sia $r = \frac{b}{a}$, con $0 < r \le 1$. Il numero $r^2$ sta in $(0, 1]$, quindi esiste un angolo $2\theta$ tra $0^\circ$ e $90^\circ$ tale che $\cos 2\theta = r^2$, e allora $\sqrt{\cos 2\theta} = r$. Con questa inclinazione, il taglio è un'ellisse della forma giusta. Sostituendo $d$ con $\lambda d$ si moltiplicano $u$ e $v$, e quindi entrambi gli assi, per $\lambda$, poiché $B$ è proporzionale a $d$ e $C$ a $d^2$. Un opportuno $\lambda$ dà il semiasse maggiore $a$, e allora il taglio e l'ellisse data hanno gli stessi semiassi, quindi sono congruenti.
:::
