---
title: Esercizi
source: content/S24-precalculus/05-focus-directrix/exercises.md
source_hash: "08ab622d"
translator: agent
reviewed_by: ""
---

::: exercise exr:fdx-focus-read {level=1}
Trova il fuoco e la direttrice di (a) $y = \frac{x^2}{12}$, (b) $y^2 = -8x$ e (c) $x^2 = 2y$. Disegna ogni parabola con i due punti alla stessa altezza del fuoco.
:::

::: exercise exr:fdx-from-data {level=1}
Trova l'equazione della parabola con (a) fuoco $(0, 3)$ e direttrice $y = -3$, e (b) fuoco $(2, 1)$ e direttrice $y = -3$.
:::

::: exercise exr:fdx-vertex-form {level=1}
Trova il vertice, il fuoco e la direttrice di $y = x^2 - 4x + 7$.
:::

::: exercise exr:fdx-ecc-read {level=1}
Trova l'eccentricità, i fuochi e le direttrici di (a) $\frac{x^2}{169} + \frac{y^2}{144} = 1$ e (b) $\frac{x^2}{9} - \frac{y^2}{16} = 1$.
:::

::: exercise exr:fdx-name-e {level=1}
Il fuoco è $(0, 0)$ e la direttrice è $x = -2$. Di che tipo è la conica per $e = \frac{1}{3}$, $e = 1$ ed $e = 3$? Trova l'equazione della parabola.
:::

::: exercise exr:fdx-tangent-slope {level=2}
Usa il @lem:fdx-bisector-tangent per trovare la tangente a $x^2 = 8y$ nel punto $(4, 2)$. Verifica che la retta incontra la parabola in un solo punto.
:::

::: exercise exr:fdx-headlamp {level=2}
Lo specchio di un faro è una calotta parabolica larga 20 cm e profonda 6 cm. A che distanza dal fondo va posta la lampadina?
:::

::: exercise exr:fdx-focal-chord {level=2}
Dimostra che la corda di $y^2 = 4fx$ passante per il fuoco e parallela alla direttrice ha lunghezza $4f$. Usa questo risultato per disegnare $y^2 = 12x$ con tre punti.
:::

::: exercise exr:fdx-ellipse-from-data {level=2}
Trova l'ellisse con fuochi $(\pm 3, 0)$ e direttrici $x = \pm 12$. Qual è la sua eccentricità?
:::

::: exercise exr:fdx-hyperbola-from-data {level=2}
Trova l'iperbole con centro $(0, 0)$, eccentricità 2 e direttrici $x = \pm\frac{1}{2}$.
:::

::: exercise exr:fdx-e-two {level=2}
Trova la conica con fuoco $(0, 0)$, direttrice $x = -3$ ed $e = 2$. Porta l'equazione nella forma di un'iperbole e trova il centro e l'altro fuoco.
:::

::: exercise exr:fdx-mars {level=2}
Marte ha $a = 227.9$ milioni di km ed $e = 0.0934$. Trova la sua distanza minima e massima dal Sole e il rapporto $\frac{b}{a}$ della sua orbita.
:::

::: exercise exr:fdx-gallery {level=2}
Una stanza ha un pavimento a forma di ellisse lungo 20 m e largo 16 m. Dove devono mettersi due persone per parlarsi sottovoce? Quanta strada fa ogni eco?
:::

::: exercise exr:fdx-isosceles {level=3}
La tangente a $x^2 = 4fy$ in $P = (x_0, y_0)$, con $x_0 \neq 0$, incontra l'asse in $T$. Dimostra che $T = (0, -y_0)$ e che $FT = FP$. Deduci la proprietà di riflessione (@thm:fdx-reflection) dal triangolo isoscele $FPT$.
:::

::: exercise exr:fdx-semi-latus {level=3}
La corda dell'ellisse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ passante per il fuoco $F_2$ e perpendicolare all'asse maggiore ha lunghezza $2\ell$. Dimostra che $\ell = \frac{b^2}{a}$ in due modi: dall'equazione e dalla direttrice, come $e$ volte la distanza da $F_2$ alla direttrice.
:::

::: exercise exr:fdx-comet {level=3}
Una cometa arriva a 0.5 ua dal Sole e si allontana fino a 31.5 ua. Trova $a$, $e$ e $b$ della sua orbita e il periodo dalla terza legge di Keplero.
:::

::: exercise exr:fdx-hyperbola-reflect {level=4}
Sia $P$ un punto sul ramo destro di un'iperbole con fuochi $F_1$ e $F_2$, non un vertice, e sia $m$ la retta che divide a metà l'angolo $F_1PF_2$. Dimostra che ogni punto $Q \neq P$ di $m$ soddisfa $|QF_1 - QF_2| < 2a$, così che $m$ incontra l'iperbole solo in $P$. (È la tangente in $P$, quindi un raggio diretto a $F_2$ che colpisce il ramo dall'esterno viene riflesso verso $F_1$.)
:::

::: exercise exr:fdx-two-tangents {level=4}
Una corda di $x^2 = 4fy$ passa per il fuoco. Dimostra che le tangenti nei suoi due estremi sono perpendicolari e che si incontrano sulla direttrice. (Scrivi gli estremi come $(2ft, ft^2)$.)
:::

## Parliamone

1. Un'antenna a forma di calotta sferica è più facile da costruire di una parabolica. Perché raccoglie i raggi in un punto solo in modo approssimato? Quando l'errore è piccolo?
2. Una circonferenza ha eccentricità 0. Perché non ha direttrice? Che cosa succede alle direttrici $x = \pm\frac{a}{e}$ di un'ellisse quando $e$ tende a 0?
3. Un compagno di classe dice che un'eccentricità maggiore significa un'ellisse più grande. Rispondigli con due esempi.

Progetto: Piega una parabola come nella @fig:fdx-fold, con 20 o più pieghe su un foglio di carta forno. Poi piega un'ellisse: disegna una circonferenza di raggio 10 cm con centro $F_1$, segna un punto $F_2$ al suo interno e piega i punti della circonferenza su $F_2$, uno alla volta. Spiega perché ogni piega è tangente all'ellisse di fuochi $F_1$ e $F_2$ con $2a = 10$ cm, usando la dimostrazione della @prop:fdx-ellipse-reflection. Che cosa succede se $F_2$ è esterno alla circonferenza?
