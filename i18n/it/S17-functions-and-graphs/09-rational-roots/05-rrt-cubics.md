---
title: Cubiche senza radici razionali
source: content/S17-functions-and-graphs/09-rational-roots/05-rrt-cubics.md
source_hash: "0c28b36a"
translator: agent
reviewed_by: ""
---

La ricerca della Sezione 3 può terminare senza radici, come per $x^3 - 3x + 1$. Per un'equazione di secondo grado, la formula di S15 (@thm:qf-formula) dà le radici con una radice quadrata. Esiste una formula di questo tipo per ogni cubica? Nel Cinquecento i matematici italiani ne trovarono una, con radici quadrate e radici cubiche. Le note alla fine del capitolo raccontano la storia. In questa sezione ricaviamo la formula per una forma speciale di cubica e la confrontiamo con la ricerca delle radici razionali.

Usiamo radici cubiche reali. Per ogni numero reale $c$ c'è esattamente un numero reale $u$ tale che $u^3 = c$, e scriviamo $u = \sqrt[3]{c}$. Per esempio, $\sqrt[3]{-8} = -2$, perché $(-2)^3 = -8$.

## Eliminare il termine di secondo grado

::: definition def:rrt-depressed (Cubica ridotta)
Una **cubica ridotta** è un polinomio $t^3 + pt + q$, con coefficiente direttore 1 e senza termine in $t^2$.
:::

In questa sezione le lettere $p$ e $q$ sono i due coefficienti di una cubica ridotta, non un numeratore e un denominatore. La proposizione seguente mostra che ogni equazione cubica può essere trasformata in una cubica ridotta. L'idea è la stessa del completamento del quadrato per i polinomi di secondo grado in S15.

::: proposition prop:rrt-depress (Ogni cubica si può ridurre)
Sia $a \ne 0$ e sia $h = \frac{b}{3a}$. La sostituzione $x = t - h$ trasforma $ax^3 + bx^2 + cx + d$ in $a\left(t^3 + pt + q\right)$ per opportuni numeri $p$ e $q$.
:::

::: proof
Sviluppiamo $(t - h)^3 = t^3 - 3ht^2 + 3h^2t - h^3$ e $(t - h)^2 = t^2 - 2ht + h^2$. In
$$ a(t - h)^3 + b(t - h)^2 + c(t - h) + d $$
il termine $t^3$ proviene solo dalla prima parte, con coefficiente $a$. I termini in $t^2$ provengono dalle prime due parti, con coefficiente $-3ah + b$. Per $h = \frac{b}{3a}$ questo vale $-b + b = 0$. Quindi il risultato è $at^3 + Pt + Q$ per opportuni numeri $P$ e $Q$. Con $p = \frac{P}{a}$ e $q = \frac{Q}{a}$ si ottiene $a\left(t^3 + pt + q\right)$.
:::

Le radici $x$ della cubica e le radici $t$ della cubica ridotta sono legate da $x = t - h$. Quindi, se risolviamo la cubica ridotta, risolviamo la cubica.

::: example ex:rrt-depress-example (Una cubica ridotta)
Sia $f(x) = x^3 - 6x^2 + 18x - 40$. Qui $h = \frac{-6}{3} = -2$, quindi poniamo $x = t + 2$:
$$ (t + 2)^3 - 6(t + 2)^2 + 18(t + 2) - 40 = \left(t^3 + 6t^2 + 12t + 8\right) - \left(6t^2 + 24t + 24\right) + 18t + 36 - 40. $$
I termini in $t^2$ si annullano e si ottiene $t^3 + 6t - 20$. Quindi $p = 6$ e $q = -20$.
:::

## La formula di Cardano

Da dove viene una formula per $t^3 + pt + q$? Proviamo con $t = u + v$, con due incognite $u$ e $v$. Per lo sviluppo del cubo di un binomio,
$$ (u + v)^3 = u^3 + v^3 + 3uv(u + v). $$
Quindi $t = u + v$ è una radice di $t^3 - 3uv\,t - \left(u^3 + v^3\right)$. Questa è la nostra cubica se $uv = -\frac{p}{3}$ e $u^3 + v^3 = -q$. Allora $u^3$ e $v^3$ hanno somma $-q$ e prodotto $-\left(\frac{p}{3}\right)^3$. Per le formule di Vieta (@thm:vieta-formulas), sono le radici di $z^2 + qz - \left(\frac{p}{3}\right)^3$. La formula risolutiva dà
$$ z = -\frac{q}{2} \pm \sqrt{D}, \qquad D = \left(\frac{q}{2}\right)^2 + \left(\frac{p}{3}\right)^3. $$
Questo ragionamento suggerisce la formula. Il teorema la enuncia e la sua dimostrazione la verifica direttamente.

::: theorem thm:rrt-cardano (La formula di Cardano)
Siano $p$ e $q$ numeri reali con $D = \left(\frac{q}{2}\right)^2 + \left(\frac{p}{3}\right)^3 \ge 0$. Allora
$$ t_0 = \sqrt[3]{-\frac{q}{2} + \sqrt{D}} + \sqrt[3]{-\frac{q}{2} - \sqrt{D}} $$
è una radice di $t^3 + pt + q$.
:::

::: proof
Sia $u = \sqrt[3]{-\frac{q}{2} + \sqrt{D}}$ e $v = \sqrt[3]{-\frac{q}{2} - \sqrt{D}}$. Allora $u^3 + v^3 = -q$ e
$$ (uv)^3 = u^3v^3 = \left(-\frac{q}{2} + \sqrt{D}\right)\left(-\frac{q}{2} - \sqrt{D}\right) = \left(\frac{q}{2}\right)^2 - D = -\left(\frac{p}{3}\right)^3 = \left(-\frac{p}{3}\right)^3. $$
Due numeri reali con lo stesso cubo sono uguali. Infatti, se $a \ne b$, allora
$$ a^3 - b^3 = (a - b)\left(a^2 + ab + b^2\right), \qquad a^2 + ab + b^2 = \left(a + \frac{b}{2}\right)^2 + \frac{3b^2}{4}. $$
L'ultima somma è positiva, poiché è 0 solo per $a = b = 0$. Quindi $a^3 \ne b^3$. Quindi $uv = -\frac{p}{3}$. Ora
$$ t_0^3 = (u + v)^3 = u^3 + v^3 + 3uv(u + v) = -q - p\,t_0, $$
quindi $t_0^3 + pt_0 + q = 0$.
:::

::: example ex:rrt-cardano-example (La formula nasconde un intero)
Per $t^3 + 6t - 20$ si ha $\frac{q}{2} = -10$ e $\frac{p}{3} = 2$, quindi $D = 100 + 8 = 108$. La formula dà
$$ t_0 = \sqrt[3]{10 + \sqrt{108}} + \sqrt[3]{10 - \sqrt{108}}. $$
Una calcolatrice dà circa $2.732 - 0.732 = 2$. Infatti $\sqrt{108} = 6\sqrt{3}$ e
$$ \left(1 + \sqrt{3}\right)^3 = 1 + 3\sqrt{3} + 9 + 3\sqrt{3} = 10 + 6\sqrt{3}, \qquad \left(1 - \sqrt{3}\right)^3 = 10 - 6\sqrt{3}. $$
Quindi $t_0 = \left(1 + \sqrt{3}\right) + \left(1 - \sqrt{3}\right) = 2$, un intero. La ricerca delle radici razionali la trova più velocemente: $2^3 + 12 - 20 = 0$. Per la cubica $x^3 - 6x^2 + 18x - 40$ dell'@ex:rrt-depress-example, la radice è $x = t_0 + 2 = 4$. Anche la ricerca trova 4 tra i divisori di 40.
:::

## Una radice o tre

La formula dà una radice. Il teorema di Ruffini dà le altre: si divide per $t - t_0$ e si risolve un'equazione di secondo grado. Per $D > 0$ quest'ultima non ha radici reali.

::: proposition prop:rrt-one-root (Un D positivo dà una radice reale)
Se $D > 0$, allora il numero $t_0$ del @thm:rrt-cardano è l'unica radice reale di $t^3 + pt + q$.
:::

::: proof
Poiché $t_0^3 + pt_0 + q = 0$, si ha $q = -t_0^3 - pt_0$. Sviluppiamo il prodotto e usiamo questa uguaglianza:
$$ (t - t_0)\left(t^2 + t_0t + t_0^2 + p\right) = t^3 + pt - t_0^3 - pt_0 = t^3 + pt + q. $$
Una radice reale diversa da $t_0$ è una radice del fattore di secondo grado. Il suo discriminante è $t_0^2 - 4\left(t_0^2 + p\right) = -3t_0^2 - 4p$. Con $t_0 = u + v$ e $p = -3uv$ dalla dimostrazione del teorema, questo vale
$$ -3(u + v)^2 + 12uv = -3(u - v)^2. $$
Se $D > 0$, allora $u^3 - v^3 = 2\sqrt{D} \ne 0$, quindi $u \ne v$ e il discriminante è negativo. Per il @thm:qf-discriminant, il fattore di secondo grado non ha radici reali.
:::

Per $t^3 + 6t - 20 = (t - 2)\left(t^2 + 2t + 10\right)$, il fattore di secondo grado ha discriminante $4 - 40 = -36$. Quindi 2 è l'unica radice reale, come nella @fig:rrt-cubics (a).

::: figure fig:rrt-cubics {fig=s17-rrt-cubics width=1}
(a) Il grafico di $t^3 + 6t - 20$, con $D = 108 > 0$, interseca l'asse una volta, in 2. (b) Il grafico di $x^3 - 15x - 4$, con $D = -121 < 0$, interseca l'asse tre volte: in 4 e in $-2 \pm \sqrt{3}$.
:::

::: example ex:rrt-negative-d (Un controesempio: un D negativo)
Sia $f(x) = x^3 - 15x - 4$. Questa è una cubica ridotta con $p = -15$ e $q = -4$, quindi
$$ D = (-2)^2 + (-5)^3 = 4 - 125 = -121 < 0. $$
La formula richiede $\sqrt{-121}$, che non è un numero reale. Quindi il @thm:rrt-cardano non si applica. Ma la ricerca delle radici razionali funziona: i candidati sono $\pm 1$, $\pm 2$ e $\pm 4$, e $f(4) = 64 - 60 - 4 = 0$. La regola di Ruffini dà
$$ x^3 - 15x - 4 = (x - 4)\left(x^2 + 4x + 1\right), $$
e la formula risolutiva dà le radici $-2 \pm \sqrt{3}$. Quindi $f$ ha tre radici reali e la formula non ne trova nessuna. La @fig:rrt-cubics (b) mostra il grafico.
:::

La cubica $x^3 - 3x + 1$ dell'@ex:rrt-monic ha anche lei $D = \frac{1}{4} - 1 = -\frac{3}{4} < 0$. Le sue tre radici reali sono irrazionali, quindi la ricerca non trova nulla e la formula non si applica. In S23 i numeri complessi danno un significato a $\sqrt{-121}$ e la formula funziona di nuovo. Nell'@exr:rrt-negative-d puoi provare con $x^3 - 15x - 4$.

::: pitfall pit:rrt-one-formula-root (La formula dà una sola radice)
Sia $f(t) = t^3 - 12t - 16$. Qui $D = 64 - 64 = 0$ e la formula dà $t_0 = \sqrt[3]{8} + \sqrt[3]{8} = 4$. È facile fermarsi qui. Ma il teorema di Ruffini dà
$$ t^3 - 12t - 16 = (t - 4)\left(t^2 + 4t + 4\right) = (t - 4)(t + 2)^2, $$
quindi anche $-2$ è una radice. Dopo la formula, dividi sempre per $t - t_0$ e studia il quoziente.
:::

::: check chk:rrt-cubics
1. Poni $x = t + 1$ in $x^3 - 3x^2 + 4x - 2$. Quale cubica ridotta ottieni? Trova una radice della cubica.
2. Calcola $D$ per $t^3 - 6t + 4$. Puoi usare il @thm:rrt-cardano? Trova una radice razionale.
3. Dimostra che $\left(1 + \sqrt{2}\right)^3 = 7 + 5\sqrt{2}$. Usalo per calcolare la radice che la formula dà per $t^3 + 3t - 14$.
:::
