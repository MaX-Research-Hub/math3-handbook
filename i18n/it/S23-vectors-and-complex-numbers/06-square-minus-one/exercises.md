---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/exercises.md
source_hash: "82a44d9a"
translator: agent
reviewed_by: ""
---

::: exercise exr:cx-parts {level=1}
Indica la parte reale e la parte immaginaria di ciascun numero. Di' se è reale, puramente immaginario o né l'uno né l'altro.

(a) $6 - i$ (b) $-4$ (c) $7i$ (d) $\frac{2 + i}{3}$ (e) $i^2$ (f) $0$
:::

::: exercise exr:cx-compute {level=1}
Calcola.

(a) $(4 + i) + (2 - 3i)$ (b) $(4 + i) - (2 - 3i)$ (c) $(4 + i)(2 - 3i)$ (d) $(1 + 2i)^2$ (e) $(2 - i)(2 + i)$ (f) $i(1 - i)$ (g) $(1 + i)^3$
:::

::: exercise exr:cx-powers {level=1}
Calcola.

(a) $i^9$ (b) $i^{15}$ (c) $i^{42}$ (d) $(-i)^5$ (e) $i + i^2 + i^3 + \dots + i^8$ (f) $\frac{1}{i^3}$
:::

::: exercise exr:cx-conjugates {level=1}
Sia $z = 2 - 5i$ e $w = -1 + 3i$. Calcola $\overline{z}$, $\overline{w}$, $z\overline{z}$, $z + \overline{z}$ e $z - \overline{z}$. Poi calcola $\overline{zw}$ e $\overline{z}\,\overline{w}$, e confronta i risultati.
:::

::: exercise exr:cx-solve-simple {level=1}
Risolvi in $\mathbb{C}$.

(a) $z^2 = -16$ (b) $z^2 = -7$ (c) $z^2 + 9 = 0$ (d) $z^2 + 2z + 2 = 0$
:::

::: exercise exr:cx-root-pitfall {level=1}
(a) Calcola $\sqrt{-3} \cdot \sqrt{-12}$ e $\sqrt{(-3)(-12)}$.

(b) Calcola $\sqrt{-3} \cdot \sqrt{12}$ e $\sqrt{(-3) \cdot 12}$.

(c) In quale caso la regola $\sqrt{a}\sqrt{b} = \sqrt{ab}$ non vale? Spiega perché in una frase.
:::

::: exercise exr:cx-divide {level=2}
Calcola, e verifica (a) con una moltiplicazione.

(a) $\frac{1 + 3i}{1 - i}$ (b) $\frac{4 - 2i}{i}$ (c) $\frac{5}{2 - i}$ (d) $\frac{2 + i}{3 + 4i}$
:::

::: exercise exr:cx-equal-solve {level=2}
Trova i numeri reali $x$ e $y$.

(a) $(2x - y) + (x + y)i = 1 + 5i$ (b) $(x + yi)(1 + 2i) = 7 + 4i$
:::

::: exercise exr:cx-real-condition {level=2}
Per quali numeri reali $t$ il numero $(1 + ti)(2 + i)$ è reale? Per quali è puramente immaginario?
:::

::: exercise exr:cx-quadratics {level=2}
Risolvi e verifica (c) con le formule di Viète.

(a) $z^2 - 6z + 13 = 0$ (b) $3z^2 - 2z + 1 = 0$ (c) $z^2 + z + 1 = 0$
:::

::: exercise exr:cx-from-roots {level=2}
(a) Trova un'equazione di secondo grado a coefficienti reali che abbia $-1 + 4i$ come soluzione.

(b) Trova un'equazione di secondo grado che abbia $2i$ e $-2i$ come soluzioni.

(c) Esiste un'equazione di secondo grado a coefficienti reali che abbia $i$ e $1 + i$ come soluzioni? Spiega.
:::

::: exercise exr:cx-sqrt {level=2}
Trova le radici quadrate di $-5 + 12i$ e di $2i$, come nell'@ex:cx-sqrt-3-4i. Verifica una radice di ciascuna elevandola al quadrato.
:::

::: exercise exr:cx-false-proof {level=2}
Un amico scrive
$$ -1 = i \cdot i = \sqrt{-1} \cdot \sqrt{-1} = \sqrt{(-1)(-1)} = \sqrt{1} = 1. $$
Indica il passo errato e spiega l'errore al tuo amico.
:::

::: exercise exr:cx-cardano-use {level=2}
Usa l'@eq:cx-cardano per trovare una soluzione reale di $x^3 = 6x + 6$. Verificala senza calcolatrice: poni $u = \sqrt[3]{4}$ e $v = \sqrt[3]{2}$, e calcola $uv$ e $u^3 + v^3$.
:::

::: exercise exr:cx-bombelli-other {level=2}
Dividi $x^3 - 15x - 4$ per $x - 4$, e trova le altre due soluzioni di $x^3 = 15x + 4$. Confronta con la @fig:cx-opening.
:::

::: exercise exr:cx-associative {level=3}
Sia $z = a + bi$, $w = c + di$ e $u = e + fi$. Dimostra $(zw)u = z(wu)$ usando l'@eq:cx-product. Questo completa la dimostrazione della @prop:cx-rules (b).
:::

::: exercise exr:cx-sqrt-general {level=3}
Siano $a$ e $b$ numeri reali con $b \ne 0$, e sia $(x + yi)^2 = a + bi$ con $x$ e $y$ reali.

(a) Dimostra che $x^2 + y^2 = \sqrt{a^2 + b^2}$.

(b) Trova $x^2$ e $y^2$. Dimostra che $a + bi$ ha esattamente due radici quadrate, e che sono opposte.

(c) Usa le tue formule per $3 + 4i$, e confronta con l'@ex:cx-sqrt-3-4i.
:::

::: exercise exr:cx-complex-coefficients {level=3}
Risolvi $z^2 - 3z + (3 - i) = 0$. Le due soluzioni sono coniugate? Perché il @thm:cx-quadratic non si applica?
:::

::: exercise exr:cx-depress {level=3}
(a) Dimostra che la sostituzione $x = y + 2$ trasforma $x^3 - 6x^2 + 9x - 4 = 0$ in $y^3 = 3y + 2$.

(b) Risolvi $y^3 = 3y + 2$ con l'@eq:cx-cardano, e trova una soluzione $x$ della prima equazione.

(c) Spiega perché la sostituzione $x = y - \frac{b}{3}$ trasforma ogni cubica $x^3 + bx^2 + cx + d = 0$ in una cubica senza termine in $y^2$.
:::

::: exercise exr:cx-conj-poly {level=3}
Sia $p(z) = z^3 + bz^2 + cz + d$ con $b$, $c$ e $d$ numeri reali.

(a) Dimostra che $p(\overline{z}) = \overline{p(z)}$ per ogni numero complesso $z$.

(b) Deduci che se $z$ è una soluzione di $p(z) = 0$, allora anche $\overline{z}$ è una soluzione.

(c) Verifica che $1 + i$ è una soluzione di $z^3 - 4z^2 + 6z - 4 = 0$, e trova tutte e tre le soluzioni.
:::

::: exercise exr:cx-z-squared-conj {level=4 source=andreescu2005}
Trova tutti i numeri complessi $z$ tali che $z^2 = \overline{z}$.
:::

## Parliamone

1. Un amico dice: «L'equazione $x^2 + 1 = 0$ non ha soluzioni.» Un altro amico dice: «Ne ha due.» Chi ha ragione? Trovate una frase che sia vera in ogni caso.
2. Per molto tempo parecchi matematici non accettarono neppure i numeri negativi. Discutete che cosa rende accettabile un nuovo tipo di numero: regole che funzionano, una rappresentazione grafica o l'uso nei problemi.
3. Perché possiamo sommare numeri complessi parte per parte, ma non dividerli parte per parte? Usa la @fig:cx-product-grid nella tua risposta.
4. Progetto: approfondisci la gara del 1535 e la lite tra Tartaglia e Cardano, e racconta la storia alla classe. Indica quali parti sono certe e quali provengono da una sola fonte.
