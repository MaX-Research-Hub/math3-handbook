---
title: Potenze di un numero complesso
source: content/S23-vectors-and-complex-numbers/09-de-moivre/01-powers.md
source_hash: "c8706997"
translator: agent
reviewed_by: ""
---

Per un numero complesso $z$ e un intero positivo $n$, la potenza $z^n$ è il prodotto di $n$ fattori $z$. Come per i numeri reali, $z^0 = 1$, e per $z \ne 0$ la potenza negativa $z^{-n}$ è $1/z^n$. Le regole abituali $z^m z^n = z^{m + n}$ e $(z^m)^n = z^{mn}$ valgono per interi $m$ e $n$, con le stesse dimostrazioni dei numeri reali.

## La formula

Il @thm:polar-product moltiplica i moduli e somma gli argomenti. Una potenza moltiplica lo stesso numero per sé tante volte.

::: theorem thm:moivre-formula (Formula di De Moivre)
Sia $z = r(\cos\theta + i\sin\theta)$ con $r > 0$. Per ogni intero $n$,
$$ z^n = r^n(\cos n\theta + i\sin n\theta). $$ {#eq:moivre-power}
In particolare, $(\cos\theta + i\sin\theta)^n = \cos n\theta + i\sin n\theta$.
:::

La seconda formula, il caso $r = 1$, è la **formula di De Moivre**. Idea della dimostrazione: induzione su $n$ per $n \ge 0$, usando il @thm:polar-product nel passo induttivo, e poi la regola del quoziente per $n$ negativo.

::: proof
Per $n = 0$ i due membri valgono $1$. Supponiamo che la formula valga per un certo $n \ge 0$. Per il @thm:polar-product,
$$ z^{n + 1} = z^n \cdot z = r^n(\cos n\theta + i\sin n\theta) \cdot r(\cos\theta + i\sin\theta) = r^{n + 1}\big(\cos(n + 1)\theta + i\sin(n + 1)\theta\big). $$
Quindi la formula vale per ogni $n \ge 0$.

Ora sia $n = -m$ con $m > 0$. Allora $z^m = r^m(\cos m\theta + i\sin m\theta)$, e per la @prop:polar-quotient,
$$ z^{-m} = \frac{1}{z^m} = r^{-m}\big(\cos(-m\theta) + i\sin(-m\theta)\big). $$
Questa è l'@eq:moivre-power per $n = -m$.
:::

::: lean thm:moivre-formula
:::

Quindi, per elevare un numero alla potenza $n$, si eleva il modulo alla potenza $n$ e si moltiplica l'argomento per $n$. L'angolo $n\theta$ è un argomento di $z^n$, ma spesso non è quello principale.

::: example ex:moivre-powers
Poiché $\sqrt{3} + i = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$,
$$ (\sqrt{3} + i)^6 = 2^6(\cos\pi + i\sin\pi) = -64. $$
Per $1 - i = \sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$ e $n = -4$, si ottiene $(\sqrt{2})^{-4}(\cos\pi + i\sin\pi) = -\frac{1}{4}$. Verifica: $(1 - i)^2 = -2i$, quindi $(1 - i)^4 = (-2i)^2 = -4$.
:::

## Potenze sulla circonferenza goniometrica

Quando $|z| = 1$, tutte le potenze di $z$ stanno sulla circonferenza goniometrica, e ogni potenza fa un passo in più.

::: example ex:moivre-unit-powers
Sia $w = \cos 40^\circ + i\sin 40^\circ$. Le sue potenze $w$, $w^2$, $w^3$, e così via, ruotano di $40^\circ$ ogni volta (@fig:moivre-powers-unit). Poiché $9 \cdot 40^\circ = 360^\circ$,
$$ w^9 = \cos 360^\circ + i\sin 360^\circ = 1. $$
Quindi $w^{10} = w$, $w^{11} = w^2$, e le potenze si ripetono con periodo $9$. I nove numeri $1, w, \dots, w^8$ sono i vertici di un poligono regolare di nove lati. Il Capitolo 10 studia questi numeri.
:::

::: figure fig:moivre-powers-unit {fig=s23-moivre-powers-unit width=0.5}
Le potenze di $w = \cos 40^\circ + i\sin 40^\circ$. Ogni potenza ruota di $40^\circ$ in più, e $w^9 = 1$. I punti sono i vertici di un poligono regolare di nove lati.
:::

::: remark rem:moivre-spiral
Per l'@eq:moivre-power, $|z^n| = |z|^n$. Se $|z| > 1$, le potenze si allontanano da $0$ lungo una spirale. Se $|z| = 1$, restano sulla circonferenza goniometrica. Se $|z| < 1$, si avvicinano a $0$ (@fig:moivre-spiral).
:::

::: figure fig:moivre-spiral {fig=s23-moivre-spiral width=0.95}
Le potenze $z^0, z^1, \dots, z^{12}$ per $\arg z = 30^\circ$ e tre moduli. (a) $|z| = 1.1$: le potenze si dispongono su una spirale che si allontana. (b) $|z| = 1$: restano sulla circonferenza goniometrica. (c) $|z| = 0.9$: si dispongono su una spirale che si avvicina a $0$.
:::

## Solo esponenti interi

::: pitfall pit:moivre-integer-only (Solo esponenti interi)
Il @thm:moivre-formula vale per $n$ intero. Non dà un unico valore per $n = 1/2$. Per esempio, $1 = \cos 0 + i\sin 0$ e anche $1 = \cos 2\pi + i\sin 2\pi$. Dimezzando gli angoli si ottiene $\cos 0 + i\sin 0 = 1$ e $\cos\pi + i\sin\pi = -1$. Entrambi i numeri elevati al quadrato danno $1$. Gli angoli $\theta$ e $\theta + 2\pi$ danno lo stesso numero, ma $\theta/2$ e $\theta/2 + \pi$ danno numeri diversi. Per $n$ intero questo non accade, poiché $n\theta$ e $n\theta + 2\pi n$ danno lo stesso numero.
:::

Quindi un numero ha due radici quadrate, e più radici di ordine superiore. Il Capitolo 10 le trova tutte.

::: check chk:moivre-powers
1. Calcola $\left(\cos\frac{\pi}{12} + i\sin\frac{\pi}{12}\right)^6$.
2. Calcola $(1 - i)^8$.
3. Calcola $\left(2\left(\cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)\right)^{-5}$.
4. $(-1 + i)^{10}$ è un numero reale?
:::
