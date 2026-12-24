---
title: "Altri specchi e altri centri"
source: content/S17-functions-and-graphs/03-symmetry/05-eo-other-centres.md
source_hash: "454c7c4f"
translator: agent
reviewed_by: ""
---

La parabola $y = x^2 - 4x + 1$ non è pari, ma ha uno specchio: il suo asse, la retta $x = 2$. La cubica $y = x^3 - 6x^2 + 9x - 4$ non è dispari, ma ha un centro: un punto rispetto al quale il mezzo giro manda il grafico in sé stesso. In questa sezione troviamo questi specchi e questi centri. L'idea è di traslare il grafico, come nel Capitolo 2, finché lo specchio è l'asse $y$ o il centro è l'origine.

## Uno specchio verticale

Lo specchio rispetto alla retta verticale $x = m$ manda il punto $(m + t, q)$ in $(m - t, q)$. Un grafico è simmetrico rispetto alla retta $x = m$ quando questo specchio lo manda in sé stesso.

::: theorem thm:eo-line (Simmetria rispetto a una retta verticale)
Sia $f$ una funzione e $m$ un numero, e supponi che $m - t$ sia nel dominio di $f$ ogni volta che $m + t$ lo è. I tre enunciati seguenti sono equivalenti.

1. Il grafico di $f$ è simmetrico rispetto alla retta $x = m$.
2. $f(m - t) = f(m + t)$ per ogni $t$ con $m + t$ nel dominio.
3. La funzione $g(t) = f(t + m)$ è pari.
:::

::: proof
Gli enunciati 2 e 3 dicono la stessa cosa, perché $g(-t) = f(m - t)$ e $g(t) = f(m + t)$. Il grafico di $g$ è il grafico di $f$ traslato di $m$ verso sinistra (@thm:tr-horizontal). Questa traslazione manda la retta $x = m$ sull'asse $y$, e manda una coppia di punti speculari rispetto a $x = m$ in una coppia di punti speculari rispetto all'asse $y$. Quindi l'enunciato 1 vale per $f$ esattamente quando il grafico di $g$ è simmetrico rispetto all'asse $y$. Per il @thm:eo-even-graph, questo vale esattamente quando $g$ è pari.
:::

::: example ex:eo-parabola-axis
Sia $f(x) = x^2 - 4x + 1$. Allora $g(t) = f(t + 2) = (t + 2)^2 - 4(t + 2) + 1 = t^2 - 3$, che è pari. Quindi il grafico di $f$ è simmetrico rispetto alla retta $x = 2$. La @fig:eo-axis mostra le coppie $(0, 1)$ e $(4, 1)$, e $(1, -2)$ e $(3, -2)$. Questo è l'asse di simmetria di S15: per $y = ax^2 + bx + c$ è la retta $x = -\frac{b}{2a}$ (@thm:par-vertex).
:::

::: figure fig:eo-axis {fig=s17-eo-axis width=1}
(a) La parabola $y = x^2 - 4x + 1$ è simmetrica rispetto alla retta $x = 2$ (tratteggiata). Le coppie di punti alla stessa altezza si trovano alla stessa distanza dalla retta. (b) Il grafico di $y = |x - 3| + 1$ è simmetrico rispetto alla retta $x = 3$.
:::

::: example ex:eo-abs-axis
Il grafico di $y = |x - 3| + 1$ è il grafico della funzione pari $|x| + 1$ traslato di 3 verso destra. Quindi è simmetrico rispetto alla retta $x = 3$. Il pannello (b) della @fig:eo-axis lo mostra.
:::

## Un centro di simmetria

Il mezzo giro rispetto al punto $(m, c)$ manda $(m + t, c + s)$ in $(m - t, c - s)$. Un grafico è simmetrico rispetto a $(m, c)$ quando questo mezzo giro lo manda in sé stesso.

::: theorem thm:eo-centre (Simmetria rispetto a un punto)
Sia $f$ una funzione e $(m, c)$ un punto, e supponi che $m - t$ sia nel dominio di $f$ ogni volta che $m + t$ lo è. I tre enunciati seguenti sono equivalenti.

1. Il grafico di $f$ è simmetrico rispetto al punto $(m, c)$.
2. $f(m - t) + f(m + t) = 2c$ per ogni $t$ con $m + t$ nel dominio.
3. La funzione $g(t) = f(t + m) - c$ è dispari.
:::

::: proof
L'enunciato 3 dice $f(-t + m) - c = -\big(f(t + m) - c\big)$ per ogni $t$ di questo tipo, cioè $f(m - t) + f(m + t) = 2c$. Questo è l'enunciato 2. Il grafico di $g$ è il grafico di $f$ traslato di $m$ verso sinistra e di $c$ verso il basso (@prop:tr-shifts-commute). Questa traslazione manda il punto $(m, c)$ nell'origine, e manda una coppia di punti simmetrici rispetto a $(m, c)$ in una coppia simmetrica rispetto all'origine. Quindi l'enunciato 1 vale per $f$ esattamente quando il grafico di $g$ è simmetrico rispetto all'origine. Per il @thm:eo-odd-graph, questo vale esattamente quando $g$ è dispari.
:::

L'enunciato 2 ha una rappresentazione grafica. Il punto $(m, c)$ è il punto medio del segmento che va da $(m - t, f(m - t))$ a $(m + t, f(m + t))$. La media delle due altezze è $c$.

## Ogni cubica ha un centro

::: proposition prop:eo-cubic-centre (Il centro di una cubica)
Sia $f(x) = x^3 + px^2 + qx + r$, e poni $m = -\frac p3$. Allora il grafico di $f$ è simmetrico rispetto al punto $(m, f(m))$.
:::

::: proof
Sviluppa $f(t + m)$:
$$ (t + m)^3 + p(t + m)^2 + q(t + m) + r = t^3 + (3m + p)t^2 + (3m^2 + 2pm + q)t + (m^3 + pm^2 + qm + r). $$
Con $m = -\frac p3$ il coefficiente $3m + p$ di $t^2$ è 0. Il termine noto è $f(m)$. Quindi $f(t + m) - f(m) = t^3 + kt$ per il numero $k = 3m^2 + 2pm + q$. Questo è un polinomio dispari (@prop:eo-polynomial). Per il @thm:eo-centre, il grafico è simmetrico rispetto a $(m, f(m))$.
:::

::: example ex:eo-cubic-centre
Sia $f(x) = x^3 - 6x^2 + 9x - 4$. Qui $p = -6$, quindi $m = 2$ e $f(2) = 8 - 24 + 18 - 4 = -2$. Il centro è $(2, -2)$. Verifica con una coppia: $f(0) = -4$ e $f(4) = 64 - 96 + 36 - 4 = 0$. La media delle altezze è $\frac{-4 + 0}{2} = -2$. La @fig:eo-centre mostra il grafico e la coppia. La stessa cubica è comparsa nel Capitolo 2, come grafico di $y = x^3 - 3x$ spostato di 2 verso destra e di 2 verso il basso.
:::

::: figure fig:eo-centre {fig=s17-eo-centre width=0.8}
La cubica $y = x^3 - 6x^2 + 9x - 4$ è simmetrica rispetto al punto $(2, -2)$. I punti $(0, -4)$ e $(4, 0)$ formano una coppia: il centro è il punto medio del segmento che li unisce.
:::

::: example ex:eo-fraction-centre
Nel Capitolo 2 abbiamo scritto $\frac{x + 1}{x - 2} = 1 + \frac{3}{x - 2}$. Con $m = 2$ e $c = 1$, la funzione $g(t) = \frac{3}{t}$ è dispari. Quindi il grafico di $\frac{x + 1}{x - 2}$ è simmetrico rispetto al punto $(2, 1)$. Questo punto non sta sul grafico: è il punto d'incontro delle due rette $x = 2$ e $y = 1$ a cui il grafico si avvicina.
:::

::: pitfall pit:eo-centre-on-graph (Il centro può non stare sul grafico)
Per una funzione definita in $m$, l'enunciato 2 con $t = 0$ dà $2f(m) = 2c$, quindi il centro è $(m, f(m))$ e sta sul grafico. Per una funzione non definita in $m$, come nell'@ex:eo-fraction-centre, il centro non è un punto del grafico.
:::

::: check chk:eo-centres
1. Dimostra che il grafico di $y = x^2 + 6x + 2$ è simmetrico rispetto alla retta $x = -3$.
2. Trova il centro di simmetria di $y = x^3 + 3x^2$.
3. Il grafico di $f$ è simmetrico rispetto alla retta $x = 1$, e $f(5) = 7$. Trova un altro valore di $f$.
4. Il grafico di $f$ è simmetrico rispetto al punto $(1, 2)$, e $f(4) = 0$. Trova $f(-2)$ e $f(1)$, se 1 è nel dominio.
:::
