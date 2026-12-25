---
title: Angoli multipli
source: content/S23-vectors-and-complex-numbers/09-de-moivre/02-multiple-angles.md
source_hash: "1adce967"
translator: agent
reviewed_by: ""
---

La formula di De Moivre dà lo stesso numero in due modi. Scriviamo $c = \cos\theta$ e $s = \sin\theta$. Allora
$$ \cos n\theta + i\sin n\theta = (c + is)^n. $$
Il primo membro è in forma cartesiana. Sviluppiamo il secondo membro con il teorema del binomio e confrontiamo le parti reali e le parti immaginarie. Otteniamo così formule per $\cos n\theta$ e $\sin n\theta$ in termini di $c$ e $s$.

## Coseno e seno di $3\theta$

::: proposition prop:moivre-triple (Angolo triplo)
Per ogni reale $\theta$,
$$ \cos 3\theta = 4\cos^3\theta - 3\cos\theta, $$ {#eq:moivre-cos3}
$$ \sin 3\theta = 3\sin\theta - 4\sin^3\theta. $$ {#eq:moivre-sin3}
:::

::: proof
Per il @thm:moivre-formula e il teorema del binomio, con $i^2 = -1$ e $i^3 = -i$,
$$ \cos 3\theta + i\sin 3\theta = (c + is)^3 = c^3 + 3c^2(is) + 3c(is)^2 + (is)^3 = (c^3 - 3cs^2) + i(3c^2 s - s^3). $$
Due numeri complessi sono uguali quando le loro parti reali e le loro parti immaginarie sono uguali. Quindi $\cos 3\theta = c^3 - 3cs^2$ e $\sin 3\theta = 3c^2 s - s^3$. Con $s^2 = 1 - c^2$ la prima dà $c^3 - 3c(1 - c^2) = 4c^3 - 3c$. Con $c^2 = 1 - s^2$ la seconda dà $3(1 - s^2)s - s^3 = 3s - 4s^3$.
:::

::: lean prop:moivre-triple
:::

Lo stesso metodo va bene per ogni $n$. Lo sviluppo di $(c + is)^n$ ha $n + 1$ termini, e i termini con potenze pari di $i$ sono reali.

::: example ex:moivre-cos4
Per $n = 4$,
$$ (c + is)^4 = c^4 + 4ic^3 s - 6c^2 s^2 - 4ics^3 + s^4. $$
La parte reale è $\cos 4\theta = c^4 - 6c^2 s^2 + s^4$. Con $s^2 = 1 - c^2$ questa diventa
$$ c^4 - 6c^2(1 - c^2) + (1 - c^2)^2 = 8c^4 - 8c^2 + 1. $$
Verifica per $\theta = 0$: entrambi i membri valgono $1$. Verifica per $\theta = \pi/4$: $\cos\pi = -1$ e $8 \cdot \frac{1}{4} - 8 \cdot \frac{1}{2} + 1 = -1$.
:::

## Un'equazione di terzo grado

L'@eq:moivre-cos3 trasforma una questione sugli angoli in un'equazione di terzo grado.

::: example ex:moivre-cos20
Sia $x = \cos 20^\circ$. Poiché $\cos 60^\circ = \frac{1}{2}$, l'@eq:moivre-cos3 con $\theta = 20^\circ$ dà $4x^3 - 3x = \frac{1}{2}$, quindi
$$ 8x^3 - 6x - 1 = 0. $$
Anche gli angoli $100^\circ$ e $140^\circ$ soddisfano $\cos 3\theta = \frac{1}{2}$, poiché $300^\circ$ e $420^\circ$ indicano le stesse direzioni di $-60^\circ$ e $60^\circ$. Quindi le tre radici di questa equazione sono $\cos 20^\circ$, $\cos 100^\circ$ e $\cos 140^\circ$ (@fig:moivre-triple-angle). Sono tre numeri reali diversi.
:::

::: figure fig:moivre-triple-angle {fig=s23-moivre-triple-angle width=0.7}
La curva $y = 4x^3 - 3x$ e la retta $y = \frac{1}{2}$. Si incontrano in $x = \cos 20^\circ$, $\cos 100^\circ$ e $\cos 140^\circ$, le tre radici reali di $8x^3 - 6x - 1 = 0$.
:::

Questa equazione ha tre radici reali. Nel Capitolo 6 abbiamo visto che la formula per le equazioni di terzo grado dà radici come queste solo passando per i numeri complessi. Qui invece le abbiamo trovate con un coseno.

## Potenze di coseni

Possiamo anche fare il contrario, e scrivere $\cos^n\theta$ con i coseni di $n\theta$, $(n - 2)\theta$, e così via. Formule di questo tipo aiutano a integrare $\cos^n\theta$ in analisi. Lo strumento è la proposizione seguente.

::: proposition prop:moivre-z-plus-inverse (Somme con l'inverso)
Sia $z = \cos\theta + i\sin\theta$. Per ogni intero $n$,
$$ z^n + \frac{1}{z^n} = 2\cos n\theta \quad\text{e}\quad z^n - \frac{1}{z^n} = 2i\sin n\theta. $$ {#eq:moivre-z-plus-inverse}
:::

::: proof
Per il @thm:moivre-formula, $z^n = \cos n\theta + i\sin n\theta$ e $z^{-n} = \cos(-n\theta) + i\sin(-n\theta) = \cos n\theta - i\sin n\theta$. Sommiamo e sottraiamo queste due equazioni.
:::

::: lean prop:moivre-z-plus-inverse
:::

Quindi $z^n$ e $z^{-n}$ sono immagini simmetriche rispetto all'asse reale, e la loro somma è reale (@fig:moivre-z-plus-inverse).

::: figure fig:moivre-z-plus-inverse {fig=s23-moivre-z-plus-inverse width=0.55}
Per $|z| = 1$ i punti $z$ e $1/z = \bar z$ sono immagini simmetriche rispetto all'asse reale. La loro somma è il quarto vertice di un rombo, il numero reale $2\cos\theta$.
:::

::: example ex:moivre-cos-cubed
Sia $z = \cos\theta + i\sin\theta$, quindi $2\cos\theta = z + z^{-1}$. Per il teorema del binomio,
$$ (z + z^{-1})^3 = z^3 + 3z + 3z^{-1} + z^{-3} = (z^3 + z^{-3}) + 3(z + z^{-1}). $$
Per l'@eq:moivre-z-plus-inverse questo dice $8\cos^3\theta = 2\cos 3\theta + 6\cos\theta$, quindi
$$ \cos^3\theta = \tfrac{1}{4}(\cos 3\theta + 3\cos\theta). $$
Allo stesso modo, $(z + z^{-1})^4 = (z^4 + z^{-4}) + 4(z^2 + z^{-2}) + 6$ dà
$$ \cos^4\theta = \tfrac{1}{8}(\cos 4\theta + 4\cos 2\theta + 3). $$
:::

::: check chk:moivre-multiple
1. Se $\cos\theta = \frac{1}{3}$, quanto vale $\cos 3\theta$?
2. Usa l'@eq:moivre-sin3 per calcolare $\sin 3\theta$ con $\theta = \pi/6$, e confronta con $\sin(\pi/2)$.
3. Sviluppa $(z - z^{-1})^3$ per dimostrare che $\sin^3\theta = \frac{1}{4}(3\sin\theta - \sin 3\theta)$.
:::
