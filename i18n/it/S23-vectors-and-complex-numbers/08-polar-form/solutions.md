---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/08-polar-form/solutions.md
source_hash: "6887c737"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:polar-argument
1. $\arg(3i) = \pi/2$, $\arg(-5) = \pi$ e $\arg(1 - i) = -\pi/4$.
2. Qui $a < 0$ e $b > 0$, quindi $\arg z = \arctan(-\sqrt{3}) + \pi = -\pi/3 + \pi = 2\pi/3$.
3. No. Il numero $-\pi$ è un argomento di $-2$, ma non appartiene a $(-\pi, \pi]$. L'argomento principale è $\arg(-2) = \pi$.
4. Per esempio $\pi/2$, $5\pi/2$ e $-3\pi/2$.
:::

::: answer chk:polar-form
1. $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$, $-3 = 3(\cos\pi + i\sin\pi)$ e $-2i = 2\left(\cos\left(-\frac{\pi}{2}\right) + i\sin\left(-\frac{\pi}{2}\right)\right)$.
2. $6\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right) = 3 + 3\sqrt{3}\,i$.
3. No, per via del segno meno. È $3\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$.
4. $\overline{z} = 2\left(\cos\left(-\frac{\pi}{5}\right) + i\sin\left(-\frac{\pi}{5}\right)\right)$ e $-z = 2\left(\cos\frac{6\pi}{5} + i\sin\frac{6\pi}{5}\right)$. Con l'argomento principale, $-z = 2\left(\cos\left(-\frac{4\pi}{5}\right) + i\sin\left(-\frac{4\pi}{5}\right)\right)$.
:::

::: answer chk:polar-product
1. $6\left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right) = 6i$.
2. $|3 + 4i| \cdot |5 - 12i| = 5 \cdot 13 = 65$.
3. La moltiplicazione per $-2$ è un mezzo giro attorno a $0$ e una dilatazione del fattore $2$. La moltiplicazione per $3i$ è un quarto di giro in senso antiorario e una dilatazione del fattore $3$.
4. $\arg z + \arg w = -\pi/2 - \pi/2 = -\pi$. Ma $zw = (-i)^2 = -1$, quindi $\arg(zw) = \pi$. I due angoli differiscono di $2\pi$.
:::

::: answer chk:polar-rotations
1. $3\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right) = \frac{3}{2} + \frac{3\sqrt{3}}{2}\,i$.
2. Il mezzo giro attorno a $1$ manda $z$ in $2 \cdot 1 - z = 2 - (2 + i) = -i$.
3. Con $a = 0$ e $b = 2$: $b + i(b - a) = 2 + 2i$ e $a + i(b - a) = 2i$.
:::

## Esercizi

::: solution exr:polar-args-basic
(a) $0$. (b) $-\pi/2$. (c) Secondo quadrante: $\arctan(-1) + \pi = 3\pi/4$. (d) Quarto quadrante, $a > 0$: $\arctan(-1/\sqrt{3}) = -\pi/6$. (e) Terzo quadrante: $\arctan\sqrt{3} - \pi = \pi/3 - \pi = -2\pi/3$.
:::

::: solution exr:polar-to-cartesian
(a) $\sqrt{2} + \sqrt{2}\,i$. (b) $-3$. (c) $4\left(\frac{\sqrt{3}}{2} - \frac{1}{2}\,i\right) = 2\sqrt{3} - 2i$. (d) $-\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$.
:::

::: solution exr:polar-to-polar
(a) $5\left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right)$. (b) $2(\cos\pi + i\sin\pi)$. (c) $\sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$. (d) $2\left(\cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}\right)$.

(e) Il modulo è $\sqrt{27 + 9} = 6$. Il numero sta nel terzo quadrante, quindi l'argomento è $\arctan\frac{1}{\sqrt{3}} - \pi = \frac{\pi}{6} - \pi = -\frac{5\pi}{6}$. Quindi $-3\sqrt{3} - 3i = 6\left(\cos\left(-\frac{5\pi}{6}\right) + i\sin\left(-\frac{5\pi}{6}\right)\right)$.
:::

::: solution exr:polar-multiply-basic
$zw = 8\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right) = 4 + 4\sqrt{3}\,i$, poiché $\frac{\pi}{12} + \frac{\pi}{4} = \frac{\pi}{3}$. Inoltre $w/z = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right) = \sqrt{3} + i$, poiché $\frac{\pi}{4} - \frac{\pi}{12} = \frac{\pi}{6}$.
:::

::: solution exr:polar-times-i-basic
$iz = -5 + 2i$, un quarto di giro in senso antiorario. $-z = -2 - 5i$, un mezzo giro. $-iz = 5 - 2i$, un quarto di giro in senso orario. I quattro punti sono i vertici di un quadrato con centro $0$.
:::

::: solution exr:polar-arg-traps
(a) In questo libro $\arg(-i) = -\pi/2$ e $\arg(-1 - i) = -3\pi/4$. Con l'intervallo $[0, 2\pi)$ i valori sono $3\pi/2$ e $5\pi/4$.

(b) Il numero $-2 - 2\sqrt{3}\,i$ sta nel terzo quadrante, ma $\arctan\sqrt{3} = \pi/3$ è un angolo del primo quadrante. L'arcotangente dà la direzione del numero opposto $2 + 2\sqrt{3}\,i$. Per l'@eq:polar-arg-formula, il valore corretto è $\pi/3 - \pi = -2\pi/3$.

(c) Per l'@ex:polar-convert, $\arg z = 5\pi/6$, quindi $\arg z + \arg w = 5\pi/3$. Il prodotto è $zw = 3 - 2\sqrt{3}\,i + i^2 = 2 - 2\sqrt{3}\,i$. Sta nel quarto quadrante, e $\arg(zw) = \arctan(-\sqrt{3}) = -\pi/3$. I due angoli differiscono di $5\pi/3 - (-\pi/3) = 2\pi$.

(d) Per i numeri reali negativi. Lì $\overline{z} = z$ e $\arg \overline{z} = \pi$, ma $-\arg z = -\pi$. Per ogni altro $z \ne 0$, $-\arg z$ è un argomento di $\overline{z}$ per l'@eq:polar-conjugate, e appartiene a $(-\pi, \pi)$.
:::

::: solution exr:polar-not-polar
(a) Un mezzo giro elimina il segno meno: $3\left(\cos\frac{6\pi}{5} + i\sin\frac{6\pi}{5}\right)$. Con l'argomento principale $\frac{6\pi}{5} - 2\pi = -\frac{4\pi}{5}$, si ottiene $3\left(\cos\left(-\frac{4\pi}{5}\right) + i\sin\left(-\frac{4\pi}{5}\right)\right)$.

(b) $2\left(\cos\left(-\frac{\pi}{7}\right) + i\sin\left(-\frac{\pi}{7}\right)\right)$.

(c) $\sin\frac{\pi}{3} = \cos\frac{\pi}{6}$ e $\cos\frac{\pi}{3} = \sin\frac{\pi}{6}$, quindi il numero è $4\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$.
:::

::: solution exr:polar-exact-cos
Sviluppando: $(\sqrt{3} + i)(1 + i) = \sqrt{3} + \sqrt{3}\,i + i - 1 = (\sqrt{3} - 1) + (\sqrt{3} + 1)i$. In forma trigonometrica, $\sqrt{3} + i = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$ e $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$, quindi il prodotto è $2\sqrt{2}\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right)$. Confronta le parti reali e le parti immaginarie:
$$ \cos\frac{5\pi}{12} = \frac{\sqrt{3} - 1}{2\sqrt{2}} = \frac{\sqrt{6} - \sqrt{2}}{4}, \qquad \sin\frac{5\pi}{12} = \frac{\sqrt{3} + 1}{2\sqrt{2}} = \frac{\sqrt{6} + \sqrt{2}}{4}. $$
:::

::: solution exr:polar-modulus-product
Il modulo di un prodotto è il prodotto dei moduli, e il modulo di un quoziente è il quoziente dei moduli. Con $|1 + 2i| = \sqrt{5}$, $|3 - 4i| = 5$ e $|2 - i| = \sqrt{5}$, il risultato è $\dfrac{(\sqrt{5})^3 \cdot 5}{(\sqrt{5})^2} = 5\sqrt{5}$.
:::

::: solution exr:polar-rotate-point
Qui $z - c = 3 - i$, con modulo $\sqrt{10}$.

(a) $i(3 - i) = 1 + 3i$, quindi $z' = 2 + 5i$.

(b) $-(3 - i) = -3 + i$, quindi $z' = -2 + 3i$.

(c) $\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right)(3 - i) = \frac{3 + \sqrt{3}}{2} + \frac{3\sqrt{3} - 1}{2}\,i$, quindi $z' = \frac{5 + \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i$.

In ogni caso $z' - c$ è $z - c$ moltiplicato per un numero di modulo $1$, quindi $|z' - c| = \sqrt{10}$.
:::

::: solution exr:polar-square
Qui $b - a = 3 + i$ e $i(b - a) = -1 + 3i$. Il quadrato a sinistra della freccia da $a$ a $b$ ha vertici $b + i(b - a) = 3 + 5i$ e $a + i(b - a) = 4i$. Il quadrato a destra ha vertici $b - i(b - a) = 5 - i$ e $a - i(b - a) = 2 - 2i$.
:::

::: solution exr:polar-region
(a) La semiretta da $0$ con angolo $\pi/3$, escluso il punto $0$. La semiretta opposta ha argomento principale $\pi/3 - \pi = -2\pi/3$, quindi non fa parte dell'insieme.

(b) Una parte di corona circolare: i punti compresi tra le circonferenze di raggio $1$ e $2$ centrate in $0$, e tra le semirette con angoli $\pi/4$ e $3\pi/4$, bordo incluso.

(c) I punti con $\pi/2 < \arg z \le \pi$: il secondo quadrante senza l'asse immaginario, insieme al semiasse reale negativo.
:::

::: hint exr:polar-arg-sum-rule
Un numero con parte reale positiva ha argomento principale in $(-\pi/2, \pi/2)$.
:::

::: solution exr:polar-arg-sum-rule
Sia $\arg z$ sia $\arg w$ appartengono a $(-\pi/2, \pi/2)$, quindi la loro somma appartiene a $(-\pi, \pi)$. Per il @cor:polar-mod-arg la somma è un argomento di $zw$. L'argomento principale è l'unico argomento in $(-\pi, \pi]$, quindi $\arg(zw) = \arg z + \arg w$.

Per l'esempio, sia $z = 1 + i$ e $w = -\sqrt{3} + i$, con $\arg z = \pi/4$ e $\arg w = 5\pi/6$. La somma è $13\pi/12 > \pi$. Il prodotto è $zw = (-1 - \sqrt{3}) + (1 - \sqrt{3})i$, nel terzo quadrante, e $\arg(zw) = 13\pi/12 - 2\pi = -11\pi/12$.
:::

::: hint exr:polar-two-rotations
Scrivi entrambe le rotazioni con l'@eq:polar-rotate-about e sostituisci il risultato della prima nella seconda. Il mezzo giro attorno a $c$ manda $z$ in $2c - z$.
:::

::: solution exr:polar-two-rotations
(a) La prima rotazione manda $z$ in $iz$. La seconda manda $p$ in $1 + i(p - 1)$. Insieme, $z$ va in $1 + i(iz - 1) = 1 - z - i = -z + (1 - i)$.

(b) il mezzo giro attorno a $c$ manda $z$ in $2c - z$. È la trasformazione del punto (a) quando $2c = 1 - i$, quindi $c = \frac{1}{2} - \frac{1}{2}\,i$. Gli angoli delle rotazioni si sommano, $\pi/2 + \pi/2 = \pi$, come per due rotazioni attorno a $0$, ma il centro si sposta.
:::

::: hint exr:polar-equilateral-test
Il triangolo è equilatero esattamente quando $w = uz$ oppure $w = \overline{u}z$, con $u = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$. Dimostra che $u$ e $\overline{u}$ sono le due radici di $t^2 - t + 1 = 0$, e poni $t = w/z$.
:::

::: solution exr:polar-equilateral-test
Per prima cosa, il triangolo $0$, $z$, $w$ è equilatero esattamente quando $w = uz$ oppure $w = \overline{u}z$. Se $w = uz$, allora $|w| = |z|$, e $|w - z| = |u - 1|\,|z| = |z|$, perché $u - 1 = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ ha modulo $1$. Il caso $w = \overline{u}z$ è analogo. Viceversa, in un triangolo equilatero l'angolo in $0$ è $\pi/3$ e $|w| = |z|$, quindi $w$ è $z$ ruotato attorno a $0$ di $\pi/3$ oppure di $-\pi/3$.

Inoltre, $u + \overline{u} = 2\cos\frac{\pi}{3} = 1$ e $u\overline{u} = |u|^2 = 1$. Quindi $(t - u)(t - \overline{u}) = t^2 - t + 1$, e le radici di $t^2 - t + 1 = 0$ sono esattamente $u$ e $\overline{u}$. Poni $t = w/z$ e moltiplica per $z^2 \ne 0$: $w = uz$ oppure $w = \overline{u}z$ esattamente quando $w^2 - zw + z^2 = 0$.
:::

::: hint exr:polar-cosine-rule
Usa $|p|^2 = p\,\overline{p}$, e $q + \overline{q} = 2\operatorname{Re} q$ per $q = z\overline{w}$.
:::

::: solution exr:polar-cosine-rule
Si ha $|z + w|^2 = (z + w)(\overline{z} + \overline{w}) = z\overline{z} + w\overline{w} + z\overline{w} + \overline{z}w$. Qui $z\overline{z} = r^2$ e $w\overline{w} = s^2$. Il numero $\overline{z}w$ è il coniugato di $z\overline{w}$, quindi gli ultimi due termini hanno somma $2\operatorname{Re}(z\overline{w})$. Per l'@eq:polar-conjugate e il @thm:polar-product, $z\overline{w} = rs\big(\cos(\alpha - \beta) + i\sin(\alpha - \beta)\big)$, quindi $\operatorname{Re}(z\overline{w}) = rs\cos(\alpha - \beta)$.

Questa è la relazione $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v}$ del @thm:dot-cosine del Capitolo 3, poiché $\alpha - \beta$ è un angolo tra le frecce di $z$ e $w$.
:::

::: hint exr:polar-arctan-sum
Poiché $\operatorname{Re}(2 + i) > 0$, $\arg(2 + i) = \arctan\frac{1}{2}$. Poi usa l'@exr:polar-arg-sum-rule.
:::

::: solution exr:polar-arctan-sum
$(2 + i)(3 + i) = 6 + 2i + 3i + i^2 = 5 + 5i$, quindi $\arg\big((2 + i)(3 + i)\big) = \pi/4$. Entrambi i fattori hanno parte reale positiva, con $\arg(2 + i) = \arctan\frac{1}{2}$ e $\arg(3 + i) = \arctan\frac{1}{3}$. Per l'@exr:polar-arg-sum-rule, $\arctan\frac{1}{2} + \arctan\frac{1}{3} = \arg(5 + 5i) = \frac{\pi}{4}$.
:::

::: hint exr:polar-napoleon
Siano i vertici $a$, $b$, $c$ disposti in senso antiorario, e sia $v = \cos\left(-\frac{\pi}{3}\right) + i\sin\left(-\frac{\pi}{3}\right)$. Il triangolo esterno sul lato $ab$ ha terzo vertice $a + v(b - a)$, e il suo centro è la media dei tre vertici. Calcola i tre centri e verifica la condizione dell'@exr:polar-equilateral-test per due lati del loro triangolo. Le identità $v^2 = v - 1$ e $v^3 = -1$ sono utili.
:::
