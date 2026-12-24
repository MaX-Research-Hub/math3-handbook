---
title: Soluzioni
source: content/S19-trigonometry/03-heights-distances/solutions.md
source_hash: "d81f76c2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hgt-elevation
1. La cima del pennone è alta $40 \tan 27^\circ + 1.5 \approx 20.38 + 1.5 = 21.88$ m.
2. L'elevazione dell'aereo dall'aeroporto è anch'essa $8^\circ$ (@prop:hgt-equal). Quindi la distanza è $\frac{1200}{\tan 8^\circ} \approx 8538$ m.
3. L'ombra è lunga $\frac{3}{\tan 45^\circ} = 3$ m, lunga quanto il palo.
:::

::: answer chk:hgt-two-angles
1. Per la @eq:hgt-two-angles, $h = \frac{50 \tan 20^\circ \tan 35^\circ}{\tan 35^\circ - \tan 20^\circ} \approx 37.90$ m.
2. Nel triangolo $AFP$, $AF = \frac{h}{\tan \alpha}$. Con la @eq:hgt-two-angles si ha $AF = \frac{d \tan \beta}{\tan \beta - \tan \alpha}$.
3. Sia $x$ la distanza e $c$ l'altezza della colonna. Allora $c = x \tan 45^\circ = x$ e $c + 3 = x \tan 50^\circ$. Sottraendo: $3 = x(\tan 50^\circ - \tan 45^\circ)$, quindi $x = \frac{3}{\tan 50^\circ - 1} \approx 15.65$ m.
:::

::: answer chk:hgt-bearings
1. Nord-est è $045^\circ$, sud-est è $135^\circ$ e sud-ovest è $225^\circ$.
2. Per la @prop:hgt-back, è $215^\circ - 180^\circ = 035^\circ$.
3. L'angolo acuto con la linea sud è $250^\circ - 180^\circ = 70^\circ$. L'aereo si trova $300 \sin 70^\circ \approx 281.9$ km a ovest e $300 \cos 70^\circ \approx 102.6$ km a sud del punto di partenza.
:::

::: answer chk:hgt-space
1. Il triangolo $AFB$ ha l'angolo retto in $F$, quindi il punto medio $N$ di $AB$ equidista da $A$, $B$ e $F$. Quindi $FN = \frac{AB}{2} \approx 47.21$ m. L'elevazione $\gamma$ soddisfa $\tan \gamma = \frac{39.06}{47.21}$, quindi $\gamma \approx 39.61^\circ$.
2. La diagonale va da un vertice della base al vertice opposto della sommità. La sua proiezione sulla base è il vertice opposto della base, alla distanza $\sqrt2$. Quindi $\tan \theta = \frac{1}{\sqrt2}$ e $\theta \approx 35.26^\circ$.
3. Con $h = 0.1$ km, la distanza è circa $\sqrt{2 \cdot 6371 \cdot 0.1} \approx 35.70$ km.
:::

## Esercizi

::: solution exr:hgt-lighthouse
L'elevazione della sommità dalla nave è $7^\circ$ (@prop:hgt-equal). La distanza è $\frac{45}{\tan 7^\circ} \approx 366.5$ m.
:::

::: solution exr:hgt-shadow
$\tan \alpha = \frac{4}{6.5}$, quindi $\alpha \approx 31.61^\circ$.
:::

::: solution exr:hgt-building
La parte sopra l'occhio è alta $60 \tan 35^\circ \approx 42.01$ m. L'edificio è alto circa $42.01 + 1.5 = 43.51$ m.
:::

::: solution exr:hgt-exact
L'altezza è $30 \tan 60^\circ = 30\sqrt3 \approx 51.96$ m. L'elevazione è $30^\circ$ alla distanza $\frac{30\sqrt3}{\tan 30^\circ} = \frac{30\sqrt3}{\sqrt3 / 3} = 90$ m.
:::

::: solution exr:hgt-bearing-names
(a) Ovest è $270^\circ$ e nord-ovest è $315^\circ$.

(b) $047^\circ + 180^\circ = 227^\circ$.

(c) $312^\circ - 180^\circ = 132^\circ$.
:::

::: solution exr:hgt-components
L'angolo acuto con la linea sud è $180^\circ - 125^\circ = 55^\circ$. La barca si trova $20 \sin 55^\circ \approx 16.38$ km a est e $20 \cos 55^\circ \approx 11.47$ km a sud del punto di partenza.
:::

::: solution exr:hgt-two-buildings
L'angolo di depressione del piede è $35^\circ$, e la sommità del primo edificio è alta 40 m sul suolo. Quindi la distanza è $d = \frac{40}{\tan 35^\circ} \approx 57.13$ m. La sommità dell'edificio più alto è $d \tan 25^\circ \approx 26.64$ m sopra la prima sommità. Quindi la sua altezza è circa $40 + 26.64 = 66.64$ m.
:::

::: solution exr:hgt-approach
Per la @eq:hgt-two-angles con $d = 400$, $\alpha = 12^\circ$ e $\beta = 18^\circ$,
$$ h = \frac{400 \tan 12^\circ \tan 18^\circ}{\tan 18^\circ - \tan 12^\circ} \approx 245.9 \text{ m} . $$
:::

::: solution exr:hgt-balloon
Sia $h$ l'altezza e $F$ il punto di $AB$ sotto il pallone. Allora $AF = \frac{h}{\tan 40^\circ}$ e $FB = \frac{h}{\tan 55^\circ}$. La loro somma è 1000 m, quindi
$$ h = \frac{1000}{\frac{1}{\tan 40^\circ} + \frac{1}{\tan 55^\circ}} \approx 528.6 \text{ m} . $$
:::

::: solution exr:hgt-ship-two
La prima distanza dal piede della scogliera è $\frac{60}{\tan 10^\circ} \approx 340.28$ m e la seconda è $\frac{60}{\tan 20^\circ} \approx 164.85$ m. La barca ha percorso circa $340.28 - 164.85 = 175.4$ m.
:::

::: solution exr:hgt-return
Gli azimut differiscono di $90^\circ$, quindi la rotta gira di un angolo retto. La distanza è $\sqrt{250^2 + 180^2} \approx 308.1$ km. L'angolo alla partenza tra la prima rotta e la linea verso l'arrivo soddisfa $\tan \varphi = \frac{180}{250}$, quindi $\varphi \approx 35.75^\circ$. L'azimut dell'arrivo dalla partenza è circa $040^\circ + 35.75^\circ = 075.75^\circ$. Per il ritorno, l'aereo vola con azimut $255.75^\circ$, circa $256^\circ$.
:::

::: solution exr:hgt-walk
La prima tratta copre $5 \sin 70^\circ \approx 4.698$ km verso est e $5 \cos 70^\circ \approx 1.710$ km verso nord. La seconda tratta ha angolo acuto $20^\circ$ con la linea sud. Copre $3 \sin 20^\circ \approx 1.026$ km verso ovest e $3 \cos 20^\circ \approx 2.819$ km verso sud. Nel complesso l'escursionista si trova $4.698 - 1.026 = 3.672$ km a est e $2.819 - 1.710 = 1.109$ km a sud del punto di partenza. La distanza è $\sqrt{3.672^2 + 1.109^2} \approx 3.84$ km. L'angolo con la linea sud soddisfa $\tan \varphi = \frac{3.672}{1.109}$, quindi $\varphi \approx 73.20^\circ$, e l'azimut è $180^\circ - 73.20^\circ \approx 106.8^\circ$.
:::

::: solution exr:hgt-room
La diagonale del pavimento è $\sqrt{5^2 + 4^2} = \sqrt{41} \approx 6.403$ m. Il filo, questa diagonale e uno spigolo verticale della stanza formano un triangolo rettangolo. Quindi il filo è lungo $\sqrt{41 + 9} = \sqrt{50} \approx 7.07$ m. L'angolo $\theta$ con il pavimento soddisfa $\tan \theta = \frac{3}{\sqrt{41}}$, quindi $\theta \approx 25.10^\circ$.
:::

::: solution exr:hgt-window
Sia $d$ la distanza dalla finestra alla torre. Il piede della torre è $a$ sotto la finestra, quindi $\tan \beta = \frac{a}{d}$ e $d = \frac{a}{\tan \beta}$. La sommità è $d \tan \alpha$ sopra la finestra. Quindi l'altezza è
$$ a + d \tan \alpha = a + \frac{a \tan \alpha}{\tan \beta} = a \, \frac{\tan \beta + \tan \alpha}{\tan \beta} . $$
:::

::: hint exr:hgt-slope
Trova quanto dista in orizzontale il piede dell'albero dalla persona e quanto è in alto rispetto alla persona. Poi usa la distanza orizzontale e l'angolo $35^\circ$.
:::

::: solution exr:hgt-slope
Il piede dell'albero dista in orizzontale $30 \cos 10^\circ \approx 29.54$ m dalla persona ed è $30 \sin 10^\circ \approx 5.21$ m più in alto. La sommità dell'albero è $29.54 \tan 35^\circ \approx 20.69$ m sopra la persona. Quindi l'albero è alto circa $20.69 - 5.21 = 15.48$ m.
:::

::: hint exr:hgt-south-west
Sia $F$ il piede della torre. Trova $FA$ e $FB$ con $h$ e usa l'angolo retto in $F$ tra sud e ovest.
:::

::: solution exr:hgt-south-west
(a) Come nell'@ex:hgt-tower-space, $FA = \frac{h}{\tan \alpha}$ e $FB = \frac{h}{\tan \beta}$. Sud e ovest formano un angolo retto in $F$, quindi
$$ d^2 = FA^2 + FB^2 = h^2 \left( \frac{1}{\tan^2 \alpha} + \frac{1}{\tan^2 \beta} \right) . $$
Dividi per l'espressione tra parentesi e prendi la radice quadrata.

(b) $\frac{1}{\tan^2 30^\circ} = 3$ e $\frac{1}{\tan^2 45^\circ} = 1$. Quindi $h = \frac{100}{\sqrt4} = 50$ m.
:::

::: hint exr:hgt-pass
Trova gli angoli del triangolo $STL$, dove $L$ è il faro. Usa l'angolo esterno in $T$.
:::

::: solution exr:hgt-pass
Sia $L$ il faro. L'angolo $TSL$ è $30^\circ$. L'angolo esterno del triangolo $STL$ in $T$ è $60^\circ$, quindi per il @cor:pll-exterior-angle, $\angle SLT = 60^\circ - 30^\circ = 30^\circ$. Quindi il triangolo è isoscele e $TL = TS = 10$ km. Quando la nave è più vicina, la linea verso il faro è perpendicolare alla rotta. Questa distanza è $TL \sin 60^\circ = 10 \cdot \frac{\sqrt3}{2} = 5\sqrt3 \approx 8.66$ km.
:::

::: hint exr:hgt-two-lights
La retta tocca la Terra in un punto $H$ tra i due fari. Ciascuna parte della retta è la distanza dell'orizzonte da una sommità.
:::

::: solution exr:hgt-two-lights
La retta da sommità a sommità tocca la Terra in $H$. Dalla prima sommità, $H$ è l'orizzonte, alla distanza $\sqrt{2 \cdot 6371 \cdot 0.04} \approx 22.58$ km. Dalla seconda sommità, è alla distanza $\sqrt{2 \cdot 6371 \cdot 0.06} \approx 27.65$ km. Quindi la luce arriva fino a circa $22.58 + 27.65 = 50.23$ km. Gli archi sulla Terra sono quasi uguali a queste lunghezze, quindi questa è anche la distanza tra i fari.
:::

::: hint exr:hgt-best-angle
Confronta ogni variazione con il valore centrale del rispettivo gruppo.
:::

::: solution exr:hgt-best-angle
(a) Per $9^\circ$, $10^\circ$ e $11^\circ$: 7.92 m, 8.82 m e 9.72 m. Per $44^\circ$, $45^\circ$ e $46^\circ$: 48.28 m, 50.00 m e 51.78 m. Per $79^\circ$, $80^\circ$ e $81^\circ$: 257.2 m, 283.6 m e 315.7 m.

(b) Intorno a $10^\circ$ l'altezza varia di circa il 10% per ogni grado. Intorno a $45^\circ$ varia di circa il 3.5%. Intorno a $80^\circ$ varia di nuovo di circa il 10%, e la variazione verso l'alto è maggiore di quella verso il basso. Quindi il posto migliore è dove l'elevazione è vicina a $45^\circ$, cioè a una distanza circa uguale all'altezza.
:::

::: hint exr:hgt-statue
Considera la circonferenza che passa per la sommità $T$ e il piede $B$ della statua e tocca il suolo in $X_0$. Trova $FX_0$, dove $F$ è il piede della colonna, con la @prop:cir-tangent-secant. Per ogni altro punto $X$ del suolo, confronta $\angle BXT$ con un angolo alla circonferenza.
:::

::: solution exr:hgt-statue
Sia $F$ il piede della colonna, $B$ il piede della statua e $T$ la sua sommità, quindi $FB = 6$ e $FT = 9$. Considera la circonferenza che passa per $B$ e $T$ e tocca il suolo in $X_0$, dal lato della persona. Per la @prop:cir-tangent-secant, $FX_0^2 = FB \cdot FT = 54$. Quindi $FX_0 = \sqrt{54} = 3\sqrt6 \approx 7.35$ m.

Sia $X \ne X_0$ un altro punto del suolo da questo lato. Il suolo tocca la circonferenza solo in $X_0$, quindi $X$ è esterno alla circonferenza. Il segmento $XT$ attraversa l'interno della circonferenza, quindi la incontra di nuovo in un punto $Y$ tra $X$ e $T$. Per il @cor:cir-same-arc, $\angle BYT = \angle BX_0T$. L'angolo $BYT$ è un angolo esterno del triangolo $BXY$, quindi è maggiore di $\angle BXY = \angle BXT$ (@thm:pll-exterior-inequality). Quindi $\angle BXT < \angle BX_0T$, e la statua appare più grande alla distanza $3\sqrt6 \approx 7.35$ m. Lì, le elevazioni di $T$ e $B$ hanno tangenti $\frac{9}{\sqrt{54}}$ e $\frac{6}{\sqrt{54}}$. Sono circa $50.77^\circ$ e $39.23^\circ$, quindi la statua occupa un angolo di $11.54^\circ$.
:::
