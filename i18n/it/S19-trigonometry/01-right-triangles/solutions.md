---
title: Soluzioni
source: content/S19-trigonometry/01-right-triangles/solutions.md
source_hash: "ee3f4bec"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rtt-sides
1. L'ipotenusa è $PR$, opposta all'angolo retto. Il lato opposto a $P$ è $QR$. Il lato adiacente a $R$ è il cateto $QR$, poiché $RP$ è l'ipotenusa.
2. Il rapporto tra altezza e ombra è $\frac{2}{3}$ in entrambi i casi, quindi l'edificio è alto $\frac23 \cdot 27 = 18$ m.
3. Per il @thm:rtt-ratios il rapporto tra il cateto opposto e l'ipotenusa è $\frac34$ in entrambi i triangoli. Quindi il lato è $\frac34 \cdot 10 = 7.5$.
:::

::: answer chk:rtt-ratios
1. L'ipotenusa è $\sqrt{64 + 225} = 17$. Quindi $\sin A = \frac{8}{17}$, $\cos A = \frac{15}{17}$ e $\tan A = \frac{8}{15}$.
2. $\sin^2 A = 1 - 0.36 = 0.64$ e $\sin A > 0$, quindi $\sin A = 0.8$. Allora $\tan A = \frac{0.8}{0.6} = \frac43$.
3. Sì: il triangolo rettangolo con cateti 3 e 1 ha $\tan A = 3$ per l'angolo opposto al cateto 3. No: per la @prop:rtt-basic, $\sin A < 1$ per ogni angolo acuto.
:::

::: answer chk:rtt-complement
1. $\cos 72^\circ = \sin 18^\circ$, e $\tan 25^\circ = \frac{1}{\tan 65^\circ}$.
2. $\cos 20^\circ = \sin 70^\circ$, quindi per la @prop:rtt-increasing l'ordine è $\sin 20^\circ < \sin 50^\circ < \cos 20^\circ$.
3. Per la @prop:rtt-complement, $\tan A \cdot \tan(90^\circ - A) = \tan A \cdot \frac{1}{\tan A} = 1$.
:::

::: answer chk:rtt-solve
1. I cateti sono $20 \sin 35^\circ \approx 11.47$ e $20 \cos 35^\circ \approx 16.38$.
2. L'angolo opposto al cateto 7 ha $\tan A = \frac79$, quindi $A \approx 37.87^\circ$. L'altro angolo è $90^\circ - A \approx 52.13^\circ$.
3. L'aquilone si trova a $60 \sin 50^\circ \approx 45.96$ m sopra la mano, quindi circa 47.46 m sopra il suolo.
:::

## Esercizi

::: solution exr:rtt-name
L'ipotenusa è $XZ = y$. Il lato opposto a $X$ è $YZ = x$. I cateti in $Z$ sono $ZY$ e l'ipotenusa, quindi il lato adiacente a $Z$ è $YZ = x$. Quindi $\sin X = \frac{x}{y}$, $\cos X = \frac{z}{y}$, $\tan X = \frac{x}{z}$, $\sin Z = \frac{z}{y}$ e $\tan Z = \frac{z}{x}$.
:::

::: solution exr:rtt-compute
L'ipotenusa è $\sqrt{25 + 144} = 13$. Per l'angolo opposto a 5: $\sin = \frac{5}{13}$, $\cos = \frac{12}{13}$, $\tan = \frac{5}{12}$. Per l'angolo opposto a 12: $\sin = \frac{12}{13}$, $\cos = \frac{5}{13}$, $\tan = \frac{12}{5}$.
:::

::: solution exr:rtt-hyp-leg
L'altro cateto è $\sqrt{625 - 49} = \sqrt{576} = 24$. Quindi $\sin A = \frac{7}{25}$, $\cos A = \frac{24}{25}$ e $\tan A = \frac{7}{24}$.
:::

::: solution exr:rtt-calc
(a) $\sin 25^\circ \approx 0.4226$, $\cos 63^\circ \approx 0.4540$ e $\tan 78^\circ \approx 4.7046$.

(b) $A \approx 23.58^\circ$, $B \approx 31.79^\circ$ e $C \approx 63.43^\circ$.
:::

::: solution exr:rtt-sides-from
(a) I cateti sono $12 \sin 28^\circ \approx 5.63$ e $12 \cos 28^\circ \approx 10.60$.

(b) Il lato opposto è $8 \tan 40^\circ \approx 6.71$. Da $8 = c \cos 40^\circ$, l'ipotenusa è $c = \frac{8}{\cos 40^\circ} \approx 10.44$.
:::

::: solution exr:rtt-one-ratio
Prendi i cateti 7 e 24. L'ipotenusa è $\sqrt{49 + 576} = 25$. Quindi $\sin A = \frac{7}{25}$ e $\cos A = \frac{24}{25}$.
:::

::: solution exr:rtt-shadow-angle
L'angolo $\alpha$ del sole ha $\tan \alpha = \frac{1.8}{2.5} = 0.72$, quindi $\alpha \approx 35.75^\circ$. Il pennone ha lo stesso rapporto tra altezza e ombra, quindi è alto $0.72 \cdot 15 = 10.8$ m. La seconda domanda non richiede l'angolo, solo il rapporto, come nell'@ex:rtt-shadow.
:::

::: solution exr:rtt-ladder-rule
Il piede dista $6 \cos 75^\circ \approx 1.55$ m dal muro, e la cima è alta $6 \sin 75^\circ \approx 5.80$ m.
:::

::: solution exr:rtt-rhombus
Le diagonali dividono il rombo in quattro triangoli rettangoli con cateti 5 e 12. Quindi il lato è $\sqrt{25 + 144} = 13$. In uno di questi triangoli, l'angolo all'estremità della diagonale lunga ha $\tan = \frac{5}{12}$, quindi è circa $22.62^\circ$, e l'angolo del rombo in quel vertice è circa $45.24^\circ$. L'altro angolo del rombo è $180^\circ - 45.24^\circ \approx 134.76^\circ$.
:::

::: solution exr:rtt-hill
(a) La strada è l'ipotenusa, quindi il dislivello è $2000 \sin 6^\circ \approx 209$ m.

(b) $\tan A = \frac{10}{100} = 0.1$, quindi $A \approx 5.71^\circ$. Una pendenza del 10% è meno ripida di un angolo di $10^\circ$.
:::

::: solution exr:rtt-order
(a) Per la @prop:rtt-basic, $\tan A = \frac{\sin A}{\cos A}$ con $0 < \cos A < 1$ e $\sin A > 0$. Dividere un numero positivo per un numero tra 0 e 1 lo rende maggiore, quindi $\tan A > \sin A$.

(b) Per la @prop:rtt-complement, $\cos 80^\circ = \sin 10^\circ$ e $\cos 25^\circ = \sin 65^\circ$. Per la @prop:rtt-increasing, $\sin 10^\circ < \sin 25^\circ < \sin 65^\circ < \sin 70^\circ$. Quindi $\cos 80^\circ < \sin 25^\circ < \cos 25^\circ < \sin 70^\circ$.
:::

::: solution exr:rtt-iso-area
L'altezza dal vertice superiore divide il triangolo in due triangoli rettangoli con ipotenusa 8 e angolo $20^\circ$ in alto. La semibase è $8 \sin 20^\circ \approx 2.74$, quindi la base è circa 5.47. L'altezza è $8 \cos 20^\circ \approx 7.52$. L'area è $\frac12 \cdot 5.47 \cdot 7.52 \approx 20.57$.
:::

::: solution exr:rtt-pentagon
I cinque triangoli con un vertice nel centro sono isosceli, con l'angolo $\frac{360^\circ}{5} = 72^\circ$ al centro. L'altezza di uno di essi lo divide in due triangoli rettangoli con angolo $36^\circ$ al centro e lato opposto 5. Quindi la distanza da un lato è $\frac{5}{\tan 36^\circ} \approx 6.88$. L'area è $5 \cdot \frac12 \cdot 10 \cdot 6.88 \approx 172.0$.
:::

::: solution exr:rtt-square-sum
$(\sin A + \cos A)^2 = \sin^2 A + 2 \sin A \cos A + \cos^2 A = 1 + 2 \sin A \cos A$ per la @prop:rtt-basic. La seconda equazione è la stessa con il segno meno. Per $A = 30^\circ$: $(0.5 + 0.8660)^2 \approx 1.8660$ e $1 + 2 \cdot 0.5 \cdot 0.8660 = 1.8660$; $(0.5 - 0.8660)^2 \approx 0.1340$ e $1 - 0.8660 = 0.1340$.
:::

::: hint exr:rtt-altitude
Usa la somma degli angoli nel triangolo $BCH$. Poi considera i triangoli rettangoli $ACH$ e $BCH$, con ipotenuse $AC = \cos A$ e $BC = \sin A$.
:::

::: solution exr:rtt-altitude
(a) Il triangolo $BCH$ ha l'angolo retto in $H$ e l'angolo $B = 90^\circ - A$. Il suo terzo angolo è $180^\circ - 90^\circ - (90^\circ - A) = A$.

(b) $AC = 1 \cdot \cos A$ e $BC = \sin A$. Il triangolo $ACH$ è rettangolo in $H$ con angolo $A$ e ipotenusa $AC$, quindi $AH = AC \cos A = \cos^2 A$ e $CH = AC \sin A = \sin A \cos A$. Il triangolo $BCH$ è rettangolo in $H$ con angolo $A$ in $C$ e ipotenusa $BC$. Il lato $HB$ è opposto a questo angolo, quindi $HB = BC \sin A = \sin^2 A$.

(c) Il piede $H$ si trova tra $A$ e $B$ per il @lem:pyt-foot-between. Quindi $AH + HB = AB$, cioè $\cos^2 A + \sin^2 A = 1$. Questa è l'idea della prima dimostrazione del teorema di Pitagora in S16.
:::

::: hint exr:rtt-perimeter
Scrivi entrambi i cateti con $c$ e $A$. Per (b), trova $\sin A$ e $\cos A$ da un triangolo con cateti 5 e 12.
:::

::: solution exr:rtt-perimeter
(a) I cateti sono $c \sin A$ e $c \cos A$, quindi il perimetro è $c + c \sin A + c \cos A$.

(b) Da $\tan A = \frac{5}{12}$ si ottiene $\sin A = \frac{5}{13}$ e $\cos A = \frac{12}{13}$. Quindi $c \left(1 + \frac{17}{13}\right) = \frac{30c}{13} = 30$, e $c = 13$. I cateti sono $13 \cdot \frac{5}{13} = 5$ e 12.
:::

::: hint exr:rtt-bounds
Eleva al quadrato la somma. Per il limite superiore, usa $(\sin A - \cos A)^2 \ge 0$.
:::

::: solution exr:rtt-bounds
Poni $s = \sin A$ e $c = \cos A$, entrambi positivi. Per l'@exr:rtt-square-sum, $(s + c)^2 = 1 + 2sc > 1$, e $s + c > 0$, quindi $s + c > 1$.

Inoltre $(s - c)^2 = 1 - 2sc \ge 0$, quindi $2sc \le 1$ e $(s + c)^2 = 1 + 2sc \le 2$. Quindi $s + c \le \sqrt2$. L'uguaglianza richiede $s = c$, cioè $\sin A = \cos A = \sin(90^\circ - A)$. Per il @cor:rtt-one-angle, $A = 90^\circ - A$, quindi $A = 45^\circ$. Allora $s + c = 2 \cdot \frac{\sqrt2}{2} = \sqrt2$ per l'@ex:rtt-forty-five.
:::

::: hint exr:rtt-chord
Il triangolo $OPQ$ è isoscele. La sua altezza da $O$ dimezza la corda e l'angolo in $O$.
:::

::: solution exr:rtt-chord
Il triangolo $OPQ$ ha $OP = OQ = r$. Sia $M$ il punto medio di $PQ$. In un triangolo isoscele, la mediana $OM$ è anche l'altezza e la bisettrice dell'angolo in $O$. Quindi il triangolo $OMP$ ha l'angolo retto in $M$, l'angolo $A$ in $O$ e ipotenusa $r$. Allora $PM = r \sin A$ e $PQ = 2r \sin A$.

Per $r = 1$ e $2A = 60^\circ$, la corda è $2 \sin 30^\circ = 1$. Infatti, il triangolo $OPQ$ è isoscele con angolo $60^\circ$ in $O$, quindi i suoi altri angoli sono anch'essi $60^\circ$, ed è equilatero: $PQ = OP = 1$.
:::

::: hint exr:rtt-cube
La diagonale del cubo, una diagonale della faccia inferiore e uno spigolo verticale formano un triangolo rettangolo.
:::

::: solution exr:rtt-cube
Sia la diagonale che va da un vertice inferiore $P$ al vertice superiore $R$ sopra il vertice inferiore opposto $Q$. Il triangolo $PQR$ è rettangolo in $Q$, con $PQ = \sqrt2$ (una diagonale della faccia inferiore) e $QR = 1$ (uno spigolo). L'angolo in $P$ ha $\tan = \frac{1}{\sqrt2} \approx 0.7071$, quindi è circa $35.26^\circ$.
:::

::: hint exr:rtt-half-tangent
In (b), trova $CD$ da (a) e $CD + DB = a$. Poi usa il triangolo rettangolo $ACD$, il cui angolo in $A$ è $\frac{A}{2}$.
:::

::: solution exr:rtt-half-tangent
(a) Per il teorema della bisettrice, $\frac{CD}{DB} = \frac{AC}{AB} = \frac{b}{c} = \cos A$.

(b) Da $\frac{CD}{DB} = \frac{b}{c}$ e $CD + DB = a$ si ottiene $CD = \frac{ab}{b + c}$. Il triangolo $ACD$ è rettangolo in $C$, con angolo $\frac{A}{2}$ in $A$. Quindi
$$ \tan \frac{A}{2} = \frac{CD}{AC} = \frac{a}{b + c} = \frac{a/c}{b/c + 1} = \frac{\sin A}{1 + \cos A} . $$

(c) $\tan 15^\circ = \dfrac{\frac12}{1 + \frac{\sqrt3}{2}} = \dfrac{1}{2 + \sqrt3} = \dfrac{2 - \sqrt3}{(2 + \sqrt3)(2 - \sqrt3)} = 2 - \sqrt3$. Una calcolatrice dà $\tan 15^\circ \approx 0.2679$ e $2 - \sqrt 3 \approx 0.2679$.
:::
