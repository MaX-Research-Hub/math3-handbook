---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/08-polar-form/exercises.md
source_hash: "012905fd"
translator: agent
reviewed_by: ""
---

::: exercise exr:polar-args-basic {level=1}
Trova l'argomento principale. Disegna prima ogni numero.

(a) $4$ (b) $-4i$ (c) $-3 + 3i$ (d) $\sqrt{3} - i$ (e) $-1 - \sqrt{3}\,i$
:::

::: exercise exr:polar-to-cartesian {level=1}
Scrivi nella forma $a + bi$.

(a) $2\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$ (b) $3(\cos\pi + i\sin\pi)$ (c) $4\left(\cos\left(-\frac{\pi}{6}\right) + i\sin\left(-\frac{\pi}{6}\right)\right)$ (d) $\cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}$
:::

::: exercise exr:polar-to-polar {level=1}
Scrivi in forma trigonometrica con l'argomento principale.

(a) $5i$ (b) $-2$ (c) $1 - i$ (d) $-1 + \sqrt{3}\,i$ (e) $-3\sqrt{3} - 3i$
:::

::: exercise exr:polar-multiply-basic {level=1}
Sia $z = 2\left(\cos\frac{\pi}{12} + i\sin\frac{\pi}{12}\right)$ e $w = 4\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$. Calcola $zw$ e $w/z$ in forma trigonometrica, e poi nella forma $a + bi$.
:::

::: exercise exr:polar-times-i-basic {level=1}
Sia $z = 2 + 5i$. Calcola $iz$, $-z$ e $-iz$, e disegna i quattro numeri. Descrivi ogni moltiplicazione come una rotazione.
:::

::: exercise exr:polar-arg-traps {level=2}
Questo esercizio serve a evitare gli errori del @pit:polar-arg-range.

(a) Trova $\arg(-i)$ e $\arg(-1 - i)$ in questo libro, e in un libro che usa l'intervallo $[0, 2\pi)$.

(b) Sam calcola $\arg(-2 - 2\sqrt{3}\,i) = \arctan\sqrt{3} = \pi/3$. Spiega l'errore a Sam e trova il valore corretto.

(c) Sia $z = w = -\sqrt{3} + i$. Calcola $\arg z + \arg w$, il prodotto $zw$, e $\arg(zw)$. Quale multiplo di $2\pi$ separa i due angoli?

(d) Per quali $z \ne 0$ si ha $\arg \overline{z} \ne -\arg z$?
:::

::: exercise exr:polar-not-polar {level=2}
Nessuna di queste espressioni è una forma trigonometrica. Riscrivi ciascuna come forma trigonometrica con l'argomento principale.

(a) $-3\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)$ (b) $2\left(\cos\frac{\pi}{7} - i\sin\frac{\pi}{7}\right)$ (c) $4\left(\sin\frac{\pi}{3} + i\cos\frac{\pi}{3}\right)$
:::

::: exercise exr:polar-exact-cos {level=2}
Calcola $(\sqrt{3} + i)(1 + i)$ in due modi: sviluppando, e in forma trigonometrica. Deduci i valori esatti di $\cos\frac{5\pi}{12}$ e $\sin\frac{5\pi}{12}$.
:::

::: exercise exr:polar-modulus-product {level=2}
Senza sviluppare, calcola
$$ \left| \frac{(1 + 2i)^3 (3 - 4i)}{(2 - i)^2} \right|. $$
:::

::: exercise exr:polar-rotate-point {level=2}
Ruota $z = 4 + i$ attorno a $c = 1 + 2i$ di (a) $\pi/2$, (b) $\pi$, (c) $\pi/3$. Controlla ogni risultato: la distanza da $c$ deve restare $\sqrt{10}$.
:::

::: exercise exr:polar-square {level=2}
I punti $a = 1 + i$ e $b = 4 + 2i$ sono vertici consecutivi di un quadrato. Trova gli altri due vertici, per tutti e due i quadrati di lato $ab$. Disegnali.
:::

::: exercise exr:polar-region {level=2}
Colora l'insieme dei punti $z$ nel piano complesso.

(a) $\arg z = \pi/3$ (b) $\pi/4 \le \arg z \le 3\pi/4$ e $1 \le |z| \le 2$ (c) $\arg z > \pi/2$

Nel caso (a), spiega perché l'insieme è una semiretta e non una retta intera.
:::

::: exercise exr:polar-arg-sum-rule {level=3}
Sia $\operatorname{Re} z > 0$ e $\operatorname{Re} w > 0$. Dimostra che $\arg(zw) = \arg z + \arg w$. Trova un esempio con $\operatorname{Re} z > 0$ e $\operatorname{Re} w < 0$ in cui la regola non vale.
:::

::: exercise exr:polar-two-rotations {level=3}
Ruota prima il piano attorno a $0$ di $\pi/2$, e poi ruotalo attorno a $1$ di $\pi/2$.

(a) Dimostra che le due rotazioni insieme mandano $z$ in $-z + (1 - i)$.

(b) Dimostra che si tratta di una rotazione di $\pi$ attorno a un punto, e trova il punto.
:::

::: exercise exr:polar-equilateral-test {level=3}
Siano $z$ e $w$ numeri complessi diversi da $0$. Dimostra che il triangolo di vertici $0$, $z$, $w$ è equilatero esattamente quando $z^2 - zw + w^2 = 0$.
:::

::: exercise exr:polar-cosine-rule {level=3}
Sia $z = r(\cos\alpha + i\sin\alpha)$ e $w = s(\cos\beta + i\sin\beta)$. Dimostra che
$$ |z + w|^2 = r^2 + s^2 + 2rs\cos(\alpha - \beta). $$
Quale risultato del Capitolo 3 riconosci?
:::

::: exercise exr:polar-arctan-sum {level=3}
Calcola $(2 + i)(3 + i)$ e usa il @thm:polar-product per dimostrare che
$$ \arctan\frac{1}{2} + \arctan\frac{1}{3} = \frac{\pi}{4}. $$
:::

::: exercise exr:polar-napoleon {level=4 source=coxeter1967}
Su ogni lato di un triangolo costruiamo, verso l'esterno, un triangolo equilatero. Dimostra che i centri dei tre triangoli equilateri sono i vertici di un triangolo equilatero. È il teorema di Napoleone.
:::

## Parliamone

1. La tua calcolatrice dà gli angoli in $(-180^\circ, 180^\circ]$, mentre quella di un amico li dà in $[0^\circ, 360^\circ)$. Discutete quando le due risposte differiscono e come passare dall'una all'altra.
2. Spiega perché il numero $0$ non ha argomento, e perché dobbiamo scrivere $z \ne 0$ in ogni enunciato su $\arg z$.
3. Spiega a un amico perché la moltiplicazione per $i$ è un quarto di giro. Dai una spiegazione con la forma trigonometrica e una con le componenti $i(a + bi) = -b + ai$.
4. Progetto: disegna un triangolo su carta quadrettata, moltiplica i suoi vertici per $1 + 2i$, e disegna l'immagine. Misura l'angolo della rotazione e il fattore di dilatazione, e confrontali con $\arg(1 + 2i)$ e $|1 + 2i|$.
