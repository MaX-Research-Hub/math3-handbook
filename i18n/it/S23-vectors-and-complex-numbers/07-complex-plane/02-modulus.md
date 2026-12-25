---
title: Il modulo
source: content/S23-vectors-and-complex-numbers/07-complex-plane/02-modulus.md
source_hash: "e313be77"
translator: agent
reviewed_by: ""
---

Il punto $z = a + bi$ dista $\sqrt{a^2 + b^2}$ da 0, per il teorema di Pitagora (@prop:coord-length). Questa distanza è la grandezza di un numero complesso.

::: definition def:plane-modulus (Modulo)
Il **modulo** del numero complesso $z = a + bi$ è il numero reale
$$ |z| = \sqrt{a^2 + b^2}. $$
È la distanza da $0$ al punto $z$, e il [[length>|modulo]] del vettore $(a, b)$.
:::

::: lean def:plane-modulus
:::

Per esempio $|3 + 4i| = \sqrt{9 + 16} = 5$ (@fig:plane-modulus (a)), $|-5 + 12i| = 13$, $|-2i| = 2$ e $|1 + i| = \sqrt{2}$. Per un numero reale $a = a + 0i$ il modulo è $\sqrt{a^2}$, il valore assoluto di $a$. Quindi il simbolo $|z|$ significa la stessa cosa di prima quando $z$ è reale.

::: pitfall pit:plane-modulus-i (Niente $i$ sotto la radice)
$|3 + 4i|$ non è $\sqrt{3^2 + (4i)^2} = \sqrt{9 - 16}$. La formula usa la parte immaginaria, che è il numero reale 4 (@pit:cx-imaginary-part). Un modulo non è mai negativo, ed è 0 solo per $z = 0$.
:::

I numeri complessi non hanno un ordine (@pit:cx-no-order), ma i loro moduli sono numeri reali, e quelli sì. Quindi $|1 + 2i| < |3 + 4i|$ ha senso: il punto $1 + 2i$ è più vicino a 0. Molti numeri hanno lo stesso modulo. Tutti i punti con $|z| = 5$ stanno sulla circonferenza di centro 0 e raggio 5.

## Regole del modulo

::: proposition prop:plane-modulus-rules (Regole del modulo)
Per tutti i numeri complessi $z$ e $w$:

(a) $|z|^2 = z\overline{z}$;

(b) $|\overline{z}| = |z|$ e $|-z| = |z|$;

(c) $|zw| = |z|\,|w|$;

(d) $\left|\frac{z}{w}\right| = \frac{|z|}{|w|}$ se $w \ne 0$;

(e) $|\operatorname{Re} z| \le |z|$ e $|\operatorname{Im} z| \le |z|$.
:::

::: proof
Sia $z = a + bi$. (a) Per la @prop:cx-conj-rules (b), $z\overline{z} = a^2 + b^2 = |z|^2$. (b) $\overline{z} = a - bi$ e $-z = -a - bi$, e i quadrati di $\pm a$ e $\pm b$ sono $a^2$ e $b^2$.

(c) Per la (a) e la @prop:cx-conj-rules (c), $|zw|^2 = zw\,\overline{zw} = z\overline{z}\,w\overline{w} = |z|^2 |w|^2$. Sia $|zw|$ sia $|z|\,|w|$ non sono negativi, quindi sono uguali.

(d) Per il punto (c), $|w| \left|\frac{z}{w}\right| = \left|w \cdot \frac{z}{w}\right| = |z|$. Dividiamo per $|w| > 0$.

(e) $a^2 \le a^2 + b^2$ e $b^2 \le a^2 + b^2$. Estraiamo le radici quadrate.
:::

::: lean prop:plane-modulus-rules
:::

La regola (c) fa risparmiare lavoro. Senza sviluppare, $|(1 + 2i)^4| = |1 + 2i|^4 = (\sqrt{5})^4 = 25$. Verifica: $(1 + 2i)^2 = -3 + 4i$ e $(-3 + 4i)^2 = -7 - 24i$, e $\sqrt{49 + 576} = 25$. Per la regola (d), $\left|\frac{3 + 4i}{5 - 12i}\right| = \frac{5}{13}$.

::: example ex:plane-sqrt
Trova le radici quadrate di $8 - 6i$.

Sia $(x + yi)^2 = 8 - 6i$. Uguagliando le parti si ha $x^2 - y^2 = 8$ e $2xy = -6$. La regola (c) dà una terza equazione: $|x + yi|^2 = |8 - 6i| = 10$, quindi $x^2 + y^2 = 10$. Sommando e sottraendo: $x^2 = 9$ e $y^2 = 1$. Poiché $xy = -3 < 0$, $x$ e $y$ hanno segni opposti. Le radici quadrate sono $3 - i$ e $-3 + i$. Verifica: $(3 - i)^2 = 9 - 6i - 1 = 8 - 6i$.
:::

È il metodo più rapido promesso nella @sec:quadratics: il modulo dà subito $x^2 + y^2$, senza equazione di grado 4.

## Distanza

La freccia dal punto $w$ al punto $z$ è il vettore di $z - w$ (Sezione 1). Il suo modulo è la distanza tra i due punti. Quindi per $z = a + bi$ e $w = c + di$,
$$ \text{la distanza tra } z \text{ e } w = |z - w| = \sqrt{(a - c)^2 + (b - d)^2}. $$ {#eq:plane-distance}
Questa è la formula della distanza del Capitolo 2 (@eq:coord-distance). Poiché $|w - z| = |-(z - w)| = |z - w|$, l'ordine non conta.

::: figure fig:plane-modulus {fig=s23-plane-modulus width=0.85}
(a) Il modulo di $z = 3 + 4i$ è l'ipotenusa di un triangolo rettangolo con cateti 3 e 4. (b) La distanza tra $z = 1 + 4i$ e $w = 5 + i$ è $|z - w| = |-4 + 3i| = 5$.
:::

## La disuguaglianza triangolare

I tre punti $0$, $z$ e $z + w$ sono i vertici di un triangolo, con lati di lunghezza $|z|$, $|w|$ e $|z + w|$ (@fig:plane-triangle). Un lato di un triangolo non è più lungo della somma degli altri due lati, come abbiamo osservato per i vettori nel Capitolo 1. Con i numeri complessi possiamo dimostrarlo con un calcolo.

::: theorem thm:plane-triangle (Disuguaglianza triangolare)
Per tutti i numeri complessi $z$ e $w$,
$$ |z + w| \le |z| + |w|. $$ {#eq:plane-triangle}
L'uguaglianza vale esattamente quando $z = 0$, oppure quando $w = tz$ per un numero reale $t \ge 0$.
:::

::: proof
Per la @prop:plane-modulus-rules (a) e la @prop:cx-conj-rules (c),
$$ |z + w|^2 = (z + w)(\overline{z} + \overline{w}) = |z|^2 + |w|^2 + \overline{z}w + z\overline{w}. $$
Il numero $z\overline{w}$ è il coniugato di $\overline{z}w$, quindi gli ultimi due termini danno $2\operatorname{Re}(\overline{z}w)$. Per le regole (e), (c) e (b), $\operatorname{Re}(\overline{z}w) \le |\overline{z}w| = |z|\,|w|$. Quindi
$$ |z + w|^2 \le |z|^2 + |w|^2 + 2|z|\,|w| = (|z| + |w|)^2, $$
ed estraendo le radici quadrate si ottiene l'@eq:plane-triangle. L'uguaglianza vale esattamente quando $\operatorname{Re}(\overline{z}w) = |\overline{z}w|$, cioè quando $\overline{z}w$ è un numero reale $s \ge 0$. Se $z \ne 0$, moltiplichiamo $\overline{z}w = s$ per $z$: allora $|z|^2 w = sz$, quindi $w = tz$ con $t = \frac{s}{|z|^2} \ge 0$. Viceversa, $w = tz$ con $t \ge 0$ dà $\overline{z}w = t|z|^2 \ge 0$.
:::

::: lean thm:plane-triangle
:::

::: figure fig:plane-triangle {fig=s23-plane-triangle width=0.8}
(a) Per $z = 3 + i$ e $w = 1 + 2i$, il lato $|z + w| = 5$ è più corto di $|z| + |w| = \sqrt{10} + \sqrt{5} \approx 5.40$. (b) Per $w = 2z$ il triangolo è degenere, e $|z + w| = |z| + |w|$.
:::

::: example ex:plane-triangle
Sia $|z| = 2$. Quanto può valere al massimo, e quanto al minimo, $|z + 3 - 4i|$?

Per il @thm:plane-triangle, $|z + (3 - 4i)| \le |z| + |3 - 4i| = 2 + 5 = 7$. Inoltre $3 - 4i = (z + 3 - 4i) + (-z)$, quindi $5 \le |z + 3 - 4i| + 2$, e $|z + 3 - 4i| \ge 3$. Tutti e due i valori si raggiungono: $z = \frac{2}{5}(3 - 4i)$ dà 7, e $z = -\frac{2}{5}(3 - 4i)$ dà 3.
:::

::: remark rem:plane-dot (Il prodotto scalare dentro un prodotto)
Sia $z = a + bi$ e $w = c + di$. Allora
$$ \overline{z}w = (a - bi)(c + di) = (ac + bd) + (ad - bc)i. $$
La parte reale $ac + bd$ è il [[dot-product>|prodotto scalare]] dei vettori $(a, b)$ e $(c, d)$ (Capitolo 3). Quindi le frecce di $z \ne 0$ e $w \ne 0$ sono perpendicolari esattamente quando $\overline{z}w$ è puramente immaginario. La parte immaginaria $ad - bc$ è il numero dell'@eq:coord-parallel, quindi le frecce sono parallele esattamente quando $\overline{z}w$ è reale.
:::

::: check chk:plane-modulus
1. Calcola $|6 - 8i|$, $|-7|$, $|5i|$ e $|2 + 3i|$.
2. Calcola $|(3 - 4i)^3|$ e $\left|\frac{1 + i}{1 - i}\right|$ senza sviluppare.
3. Trova la distanza tra $2 - i$ e $-1 + 3i$.
4. Le frecce di $2 + i$ e $-1 + 2i$ sono perpendicolari?
:::
