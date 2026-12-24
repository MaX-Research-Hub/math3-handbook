---
title: Soluzioni
source: content/S19-trigonometry/02-special-angles/solutions.md
source_hash: "b2e03533"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:spa-values
1. Vedi la tabella nella Sezione 1. Nel mezzo quadrato entrambi i cateti misurano 1 e l'ipotenusa è $\sqrt2$. Nella metà di un triangolo equilatero i cateti misurano 1 e $\sqrt3$ e l'ipotenusa misura 2.
2. $\sin A = \frac{1}{\sqrt2} = \frac{\sqrt2}{2}$, quindi $A = 45^\circ$. $\tan B = \frac{\sqrt3}{3} = \tan 30^\circ$, quindi $B = 30^\circ$.
3. $\cos 30^\circ = \frac{\sqrt3}{2} \approx 0.866$ è maggiore di $\sin 30^\circ = \frac12$. Per la @prop:rtt-increasing: $\cos 30^\circ = \sin 60^\circ$, e $\sin 60^\circ > \sin 30^\circ$.
:::

::: answer chk:spa-exact
1. $\frac34 + \frac12 - 1 = \frac14$.
2. $\dfrac{2(\sqrt3 + 1)}{(\sqrt3 - 1)(\sqrt3 + 1)} = \dfrac{2(\sqrt3 + 1)}{2} = \sqrt3 + 1$.
3. Entrambi i cateti misurano $8 \cdot \frac{\sqrt2}{2} = 4\sqrt2$, e l'area è $\frac12 (4\sqrt2)^2 = 16$.
4. Il membro di sinistra è $\cos 60^\circ = \frac12$. Il membro di destra è $\sqrt3 - 1 \approx 0.732$. Sono diversi, quindi la formula è falsa.
:::

::: answer chk:spa-half
1. L'angolo $A$ opposto a 3 ha $\sin A = \frac35$ e $\cos A = \frac45$. Quindi $\tan \frac{A}{2} = \frac{3/5}{1 + 4/5} = \frac{3}{9} = \frac13$.
2. $(2 + \sqrt3)(2 - \sqrt3) = 4 - 3 = 1$. Deve essere 1 perché $\tan(90^\circ - A) = \frac{1}{\tan A}$ (@prop:rtt-complement).
3. No. $\sin 15^\circ \approx 0.2588$, e la metà di $\sin 30^\circ$ è $0.25$. Sono vicini ma non uguali. Il seno non è proporzionale all'angolo.
:::

::: answer chk:spa-golden
1. Gli angoli alla base sono uguali (@thm:cgr-base-angles), e la somma dei tre angoli è $180^\circ$. Quindi ogni angolo alla base è $\frac{180^\circ - 36^\circ}{2} = 72^\circ$.
2. $\cos^2 36^\circ = \frac{(\sqrt5 + 1)^2}{16} = \frac{6 + 2\sqrt5}{16} = \frac{3 + \sqrt5}{8}$. Inoltre $\frac{1 + \cos 72^\circ}{2} = \frac12 \left(1 + \frac{\sqrt5 - 1}{4}\right) = \frac{3 + \sqrt5}{8}$. I valori coincidono.
3. $10 \cdot \frac{1 + \sqrt5}{2} \approx 16.18$ cm, quindi circa 16.2 cm.
:::

## Esercizi

::: solution exr:spa-evaluate
(a) $2 \cdot \frac12 + 1 = 2$. (b) $\frac34 - \frac14 = \frac12$. (c) $\sqrt3 \cdot \frac{\sqrt3}{3} = 1$. (d) $\frac{\sqrt2}{2} \cdot \frac{\sqrt2}{2} = \frac12$.
:::

::: solution exr:spa-find-angle
(a) $\sin A = \frac{\sqrt3}{2}$, quindi $A = 60^\circ$. (b) $A = 45^\circ$. (c) $\cos A = \frac12$, quindi $A = 60^\circ$. (d) $\tan^2 A = \frac13$ e $\tan A > 0$, quindi $\tan A = \frac{1}{\sqrt3}$ e $A = 30^\circ$. Per il @cor:rtt-one-angle, ogni risposta è l'unica possibile.
:::

::: solution exr:spa-sides
(a) I cateti misurano $12 \sin 30^\circ = 6$ e $12 \cos 30^\circ = 6\sqrt3$.

(b) Il cateto opposto misura $5 \tan 60^\circ = 5\sqrt3$, e l'ipotenusa misura $\frac{5}{\cos 60^\circ} = 10$.

(c) L'altro cateto misura 7, poiché il triangolo è la metà di un quadrato. L'ipotenusa misura $7\sqrt2$.
:::

::: solution exr:spa-rationalize
(a) $\frac{1}{\sqrt3} = \frac{\sqrt3}{3}$. (b) $\frac{2}{\sqrt2} = \sqrt2$. (c) $1 - \frac{\sqrt3}{3} = \frac{3 - \sqrt3}{3}$, quindi il numero è $\frac{3}{3 - \sqrt3} = \frac{3(3 + \sqrt3)}{9 - 3} = \frac{3 + \sqrt3}{2}$.
:::

::: solution exr:spa-equilateral
L'altezza divide il triangolo in due triangoli rettangoli con ipotenusa $a$ e angolo di $60^\circ$ alla base. L'altezza è il cateto opposto a $60^\circ$, quindi misura $a \sin 60^\circ = \frac{\sqrt3}{2} a$. L'area è $\frac12 \cdot a \cdot \frac{\sqrt3}{2} a = \frac{\sqrt3}{4} a^2$. Per $a = 6$: l'altezza è $3\sqrt3 \approx 5.20$ e l'area è $9\sqrt3 \approx 15.59$.
:::

::: solution exr:spa-check-table
Per $30^\circ$: $\frac14 + \frac34 = 1$, e $\frac{1/2}{\sqrt3/2} = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}$. Per $45^\circ$: $\frac24 + \frac24 = 1$, e $\frac{\sqrt2/2}{\sqrt2/2} = 1$. Per $60^\circ$: $\frac34 + \frac14 = 1$, e $\frac{\sqrt3/2}{1/2} = \sqrt3$.
:::

::: solution exr:spa-ladder
Il piede dista $6 \cos 60^\circ = 3$ m dal muro. La scala arriva a $6 \sin 60^\circ = 3\sqrt3 \approx 5.20$ m.
:::

::: solution exr:spa-rhombus
La diagonale minore divide il rombo in due triangoli con due lati di 4 e un angolo di $60^\circ$ compreso tra loro. Gli altri loro angoli sono anch'essi di $60^\circ$, quindi sono equilateri, e la diagonale minore misura 4. La diagonale maggiore è il doppio dell'altezza di questi triangoli, $2 \cdot 4 \sin 60^\circ = 4\sqrt3$. L'area è l'area di due triangoli equilateri di lato 4. Per l'@exr:spa-equilateral, vale $2 \cdot \frac{\sqrt3}{4} \cdot 16 = 8\sqrt3$.
:::

::: solution exr:spa-trapezoid
Abbassa le altezze dagli estremi del lato minore. Queste tagliano via due triangoli rettangoli, ciascuno con il cateto $\frac{10 - 4}{2} = 3$ sul lato maggiore e l'angolo di $60^\circ$. Il lato obliquo misura $\frac{3}{\cos 60^\circ} = 6$, e l'altezza misura $3 \tan 60^\circ = 3\sqrt3$. L'area è $\frac{10 + 4}{2} \cdot 3\sqrt3 = 21\sqrt3$.
:::

::: solution exr:spa-test-formula
(a) Per $A = 30^\circ$: $\cos 60^\circ = \frac12$ e $\cos^2 30^\circ - \sin^2 30^\circ = \frac34 - \frac14 = \frac12$. La formula supera la prova, e il Capitolo 10 la dimostra.

(b) Per $A = 30^\circ$: $\tan 60^\circ = \sqrt3 \approx 1.732$, ma $2 \tan 30^\circ \approx 1.155$. Falsa.

(c) Per $A = 45^\circ$: $\frac{\sqrt2}{2} + \frac{\sqrt2}{2} = \sqrt2 \ne 1$. Falsa.
:::

::: solution exr:spa-seventy-five
Per la @prop:spa-fifteen, $\sin 75^\circ = \cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$ e $\cos 75^\circ = \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4}$. Quindi l'espressione è
$$ \frac{(\sqrt6 + \sqrt2)^2 + (\sqrt6 - \sqrt2)^2}{16} = \frac{(8 + 4\sqrt3) + (8 - 4\sqrt3)}{16} = 1 . $$
Il Capitolo 9 mostra che questo è $\sin(75^\circ + 15^\circ)$.
:::

::: solution exr:spa-octagon
L'ottagono è formato da 8 triangoli isosceli con i lati uguali di lunghezza 1 e l'angolo di $45^\circ$ al centro. Per l'@exr:rtt-chord il lato è $2 \sin 22.5^\circ = \sqrt{2 - \sqrt2} \approx 0.765$, con l'@eq:spa-sin-22. Prendi un lato come base di un triangolo. La sua altezza è $\sin 45^\circ = \frac{\sqrt2}{2}$, quindi l'area di un triangolo è $\frac{\sqrt2}{4}$. L'area dell'ottagono è $8 \cdot \frac{\sqrt2}{4} = 2\sqrt2 \approx 2.828$. Questa è minore di $\pi \approx 3.142$, e minore dell'area 3 del poligono di 12 lati.
:::

::: solution exr:spa-order
$\cos 15^\circ$ è compreso tra 0 e 1, e $\tan 15^\circ = \frac{\sin 15^\circ}{\cos 15^\circ}$. Dividere per un numero minore di 1 rende un numero positivo maggiore, quindi $\sin 15^\circ < \tan 15^\circ$. Inoltre $\tan 15^\circ = 2 - \sqrt3 < 2 - 1.7 = 0.3$, e $\cos 15^\circ > \cos 30^\circ = \frac{\sqrt3}{2} > 0.8$ per la @prop:rtt-increasing. Infine, $\cos 15^\circ < 1 < 2 + \sqrt3 = \tan 75^\circ$.
:::

::: solution exr:spa-product
$\sin 18^\circ \cdot \cos 36^\circ = \frac{\sqrt5 - 1}{4} \cdot \frac{\sqrt5 + 1}{4} = \frac{5 - 1}{16} = \frac14$, per il @cor:spa-golden-values.
:::

::: hint exr:spa-twenty-two
Trova $\sin^2 22.5^\circ = \frac{1}{4 + 2\sqrt2}$ dal triangolo $DCB$ della @fig:spa-fifteen (b), e razionalizza. Poi usa $\cos^2 = 1 - \sin^2$.
:::

::: solution exr:spa-twenty-two
Nel triangolo $DCB$ della @fig:spa-fifteen (b), il cateto opposto a $22.5^\circ$ misura 1 e l'ipotenusa misura $\sqrt{4 + 2\sqrt2}$. Quindi
$$ \sin^2 22.5^\circ = \frac{1}{4 + 2\sqrt2} = \frac{4 - 2\sqrt2}{16 - 8} = \frac{2 - \sqrt2}{4} . $$
Poi $\cos^2 22.5^\circ = 1 - \frac{2 - \sqrt2}{4} = \frac{2 + \sqrt2}{4}$. Entrambi i rapporti sono positivi, quindi prendiamo le radici positive: $\sin 22.5^\circ = \frac{\sqrt{2 - \sqrt2}}{2}$ e $\cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2}$.
:::

::: hint exr:spa-half-cos
Con $AB = 1$, i cateti sono $BC = \sin A$ e $AC = \cos A$, e $DC = 1 + \cos A$. Usa $\sin^2 A = 1 - \cos^2 A = (1 - \cos A)(1 + \cos A)$.
:::

::: solution exr:spa-half-cos
(a) $DB^2 = BC^2 + DC^2 = \sin^2 A + (1 + \cos A)^2 = \sin^2 A + \cos^2 A + 1 + 2 \cos A = 2 + 2 \cos A$.

(b) Nel triangolo $DCB$, $\cos \frac{A}{2} = \frac{DC}{DB}$, quindi
$$ \cos^2 \frac{A}{2} = \frac{(1 + \cos A)^2}{2(1 + \cos A)} = \frac{1 + \cos A}{2} . $$
Allo stesso modo, $\sin^2 \frac{A}{2} = \frac{BC^2}{DB^2} = \frac{(1 - \cos A)(1 + \cos A)}{2(1 + \cos A)} = \frac{1 - \cos A}{2}$. I rapporti sono positivi, quindi prendiamo le radici positive.

(c) Con $A = 22.5^\circ$ e l'@eq:spa-sin-22,
$$ \cos 11.25^\circ = \sqrt{\frac{1 + \frac12\sqrt{2 + \sqrt2}}{2}} = \frac{\sqrt{2 + \sqrt{2 + \sqrt2}}}{2} . $$
Se $\cos A = \frac{\sqrt{u}}{2}$, allora da (b) si ha $\cos \frac{A}{2} = \sqrt{\frac{2 + \sqrt u}{4}} = \frac{\sqrt{2 + \sqrt u}}{2}$. Quindi ogni bisezione inserisce la vecchia radice dentro una nuova radice.
:::

::: hint exr:spa-star
Ogni angolo del pentagono è di $108^\circ$, e $\angle ABE = \angle BCA = 36^\circ$ come nell'@ex:spa-pentagon. Trova gli angoli del triangolo $BCP$.
:::

::: solution exr:spa-star
(a) Il triangolo $ABE$ è isoscele con l'angolo al vertice di $108^\circ$ in $A$, quindi $\angle ABE = 36^\circ$. Allora $\angle PBC = 108^\circ - 36^\circ = 72^\circ$. Allo stesso modo $\angle BCP = \angle BCA = 36^\circ$. Quindi $\angle BPC = 180^\circ - 72^\circ - 36^\circ = 72^\circ$. Gli angoli in $B$ e in $P$ sono uguali, quindi $CP = CB = 1$ (@thm:iso-converse).

(b) Per l'@ex:spa-pentagon, $AC = \frac{1 + \sqrt5}{2}$. Quindi $AP = AC - CP = \frac{\sqrt5 - 1}{2} \approx 0.618$.

(c) La diagonale $BD$ incontra $AC$ in un punto $Q$. La simmetria rispetto alla retta passante per $B$ e il centro del pentagono scambia $A$ e $C$, e le diagonali $BE$ e $BD$. Quindi $AQ = CP = 1$, e $Q$ è compreso tra $P$ e $C$. Il lato del piccolo pentagono è
$$ PQ = AC - AP - QC = \frac{1 + \sqrt5}{2} - 2 \cdot \frac{\sqrt5 - 1}{2} = \frac{3 - \sqrt5}{2} \approx 0.382 . $$
:::

::: hint exr:spa-double
Sostituisci $c = \frac{\sqrt5 + 1}{4}$ nell'equazione ed espandi. Per (b), usa il valore di $c^2$ del @chk:spa-golden.
:::

::: solution exr:spa-double
(a) $c^2 = \frac{6 + 2\sqrt5}{16}$, quindi $4c^2 = \frac{3 + \sqrt5}{2}$ e $2c = \frac{\sqrt5 + 1}{2}$. Allora $4c^2 - 2c - 1 = \frac{3 + \sqrt5 - \sqrt5 - 1}{2} - 1 = 0$.

(b) $2c^2 - 1 = \frac{3 + \sqrt5}{4} - 1 = \frac{\sqrt5 - 1}{4} = \cos 72^\circ$, per il @cor:spa-golden-values.
:::

::: hint exr:spa-irrational
Supponi che $\sin 15^\circ = r$ con $r$ razionale. Moltiplica per 4 ed eleva entrambi i membri al quadrato.
:::

::: solution exr:spa-irrational
Supponi che $\sin 15^\circ = r$ sia razionale. Allora $\sqrt6 - \sqrt2 = 4r$. Eleva al quadrato entrambi i membri: $8 - 2\sqrt{12} = 16r^2$, cioè $8 - 4\sqrt3 = 16r^2$. Quindi $\sqrt3 = \frac{8 - 16r^2}{4} = 2 - 4r^2$, che è razionale. Questo è falso, quindi $\sin 15^\circ$ è irrazionale.
:::

::: hint exr:spa-euclid
Unisci il centro a due vertici consecutivi di ciascun poligono. Gli angoli al centro sono di $72^\circ$, $60^\circ$ e $36^\circ$. Usa l'@exr:rtt-chord e il @thm:spa-golden.
:::

::: solution exr:spa-euclid
(a) Per l'esagono, l'angolo al centro è di $60^\circ$. Il triangolo con due lati uguali a 1 e l'angolo di $60^\circ$ compreso tra loro è equilatero, come nell'@ex:spa-hexagon, quindi $h = 1$. Per il decagono, l'angolo al centro è di $36^\circ$. Il triangolo è un triangolo aureo con i lati uguali di lunghezza 1, quindi $t = \frac{\sqrt5 - 1}{2}$ per il @thm:spa-golden.

(b) Per il pentagono, l'angolo al centro è di $72^\circ$. Per l'@exr:rtt-chord, $p = 2 \sin 36^\circ$. Con $\sin^2 36^\circ = \frac{10 - 2\sqrt5}{16}$ dalla Sezione 4, $p^2 = \frac{10 - 2\sqrt5}{4}$.

(c) $h^2 + t^2 = 1 + \frac{6 - 2\sqrt5}{4} = \frac{10 - 2\sqrt5}{4} = p^2$. Per l'inverso del teorema di Pitagora (@thm:pyt-converse), un triangolo con lati $h$, $t$ e $p$ ha un angolo retto opposto a $p$. Questa è la Proposizione 10 del Libro XIII degli Elementi di Euclide, dove serve a costruire l'icosaedro regolare.
:::
