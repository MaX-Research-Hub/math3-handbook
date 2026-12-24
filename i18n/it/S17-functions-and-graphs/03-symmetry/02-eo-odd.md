---
title: "Funzioni dispari"
source: content/S17-functions-and-graphs/03-symmetry/02-eo-odd.md
source_hash: "f6d755d1"
translator: agent
reviewed_by: ""
---

Il grafico di $y = x^3$ non è simmetrico rispetto all'asse $y$: si trova sotto l'asse a sinistra e sopra a destra. Esiste però un'altra simmetria. I punti $(2, 8)$ e $(-2, -8)$ gli appartengono e l'origine è il punto medio del segmento che li unisce. Se il grafico fa mezzo giro attorno all'origine, torna su sé stesso. Il motivo è la regola $(-x)^3 = -x^3$.

## La definizione

::: definition def:eo-odd (Funzione dispari)
Sia $f$ una funzione con dominio $D$ simmetrico. Allora $f$ è dispari quando $f(-x) = -f(x)$ per ogni $x$ in $D$.
:::

Le funzioni di questo tipo sono **funzioni dispari**. Le funzioni $x$, $x^3$, $x^5$, $\frac1x$ e $\frac{1}{x^3}$ sono dispari. Per esempio, $\frac{1}{-x} = -\frac1x$ per ogni $x \ne 0$. La funzione $mx$ è dispari per ogni numero $m$, quindi ogni retta per l'origine è il grafico di una funzione dispari, tranne la retta verticale.

## Il grafico di una funzione dispari

Il mezzo giro attorno all'origine manda $(p, q)$ in $(-p, -q)$. Un insieme di punti è simmetrico rispetto all'origine quando il mezzo giro lo porta in sé stesso.

::: theorem thm:eo-odd-graph (Grafico di una funzione dispari)
Sia $f$ una funzione con dominio simmetrico. Allora $f$ è dispari esattamente quando il suo grafico è simmetrico rispetto all'origine: per ogni punto $(p, q)$ del grafico, il punto $(-p, -q)$ appartiene anche lui al grafico.
:::

::: proof
Supponi che $f$ sia dispari e sia $(p, q)$ un punto del grafico, quindi $q = f(p)$. Il numero $-p$ appartiene al dominio e $f(-p) = -f(p) = -q$. Quindi $(-p, -q)$ è sul grafico.

Viceversa, supponi che il grafico abbia questa proprietà e sia $x$ un punto del dominio. Il punto $(x, f(x))$ è sul grafico, quindi anche $(-x, -f(x))$ è sul grafico. Il punto del grafico sopra $-x$ ha ordinata $f(-x)$. Quindi $f(-x) = -f(x)$ e $f$ è dispari.
:::

Nel linguaggio del Capitolo 2, $f$ è dispari esattamente quando $-f(-x) = f(x)$, cioè quando il mezzo giro del grafico coincide con il grafico stesso.

::: example ex:eo-cubic
Sia $f(x) = x^3 - 3x$. Allora $f(-x) = -x^3 + 3x = -(x^3 - 3x) = -f(x)$. Quindi $f$ è dispari. La @fig:eo-odd mostra il grafico. Il punto $(1, -2)$ gli appartiene, quindi anche $(-1, 2)$ gli appartiene. Le radici sono $0$ e $\pm\sqrt3$, da $x(x^2 - 3) = 0$. Il grafico ha un punto di massimo a sinistra dell'asse e un punto di minimo a destra, e il mezzo giro li scambia.
:::

::: figure fig:eo-odd {fig=s17-eo-odd width=0.8}
La funzione dispari $y = x^3 - 3x$. Il mezzo giro attorno all'origine manda il grafico in sé stesso. I punti $(1, -2)$ e $(-1, 2)$ formano una coppia e l'origine è il punto medio del segmento che li unisce.
:::

## Una funzione dispari passa per l'origine

::: proposition prop:eo-odd-zero (Valore in zero)
Sia $f$ dispari e sia 0 nel suo dominio. Allora $f(0) = 0$.
:::

::: proof
Poni $x = 0$ in $f(-x) = -f(x)$. Si ottiene $f(0) = -f(0)$, quindi $2f(0) = 0$ e $f(0) = 0$.
:::

La proposizione dà un controllo rapido. La funzione $x^3 + 1$ vale 1 in 0, quindi non è dispari. La funzione $\frac1x$ è dispari e il suo grafico non tocca l'origine, ma 0 non appartiene al suo dominio. La @fig:eo-reciprocal mostra entrambi i casi.

::: figure fig:eo-reciprocal {fig=s17-eo-reciprocal width=1}
(a) La funzione dispari $y = \frac1x$: i suoi due rami si scambiano con il mezzo giro. (b) La funzione $y = x^3 + 1$ non è dispari: passa per $(0, 1)$ e il grafico dopo il mezzo giro (tratteggiato) è una curva diversa.
:::

::: example ex:eo-range-odd
Una funzione dispari assume il valore $-q$ ogni volta che assume il valore $q$. Quindi l'immagine di una funzione dispari è un insieme simmetrico. Nel Capitolo 1 abbiamo trovato che l'immagine di $\frac{x}{x^2 + 1}$ è $\left[-\frac12, \frac12\right]$ (la @prop:dom-range-discriminant). La funzione è dispari: $\frac{-x}{(-x)^2 + 1} = -\frac{x}{x^2 + 1}$. Quindi la simmetria dell'immagine non è casuale.
:::

## Pari, dispari o nessuna delle due

La maggior parte delle funzioni non è né pari né dispari. La funzione $x^2 + x$ ha $f(1) = 2$ e $f(-1) = 0$. Allora $f(-1) \ne f(1)$, quindi non è pari, e $f(-1) \ne -f(1)$, quindi non è dispari. Una sola regola è sia pari sia dispari.

::: proposition prop:eo-both (Pari e dispari)
Sia $f$ una funzione con dominio simmetrico $D$. Se $f$ è sia pari sia dispari, allora $f(x) = 0$ per ogni $x$ in $D$.
:::

::: proof
Per $x$ in $D$, il fatto che $f$ è pari dà $f(-x) = f(x)$ e il fatto che è dispari dà $f(-x) = -f(x)$. Quindi $f(x) = -f(x)$ e $f(x) = 0$.
:::

::: pitfall pit:eo-not-opposite (Non pari non significa dispari)
Queste parole vengono dai numeri, dove ogni intero è pari o dispari. Per le funzioni questo non vale: $x^2 + x$ non è né pari né dispari. Per dimostrare che una funzione è dispari, dimostra che $f(-x) = -f(x)$. Non basta dire che non è pari.
:::

::: check chk:eo-odd
1. Quali di queste sono dispari nel loro dominio naturale: $5x^3 - x$, $x^3 + x^2$, $\frac{x}{x^2 - 4}$, $x^3 - 2$, $\frac{1}{x}$?
2. Una funzione dispari $f$ ha $f(3) = 4$. Trova $f(-3)$. Se 0 appartiene al dominio, quanto vale $f(0)$?
3. Il grafico di una funzione dispari passa per $(-2, 5)$. Indica un altro punto del grafico.
4. Stabilisci se $f(x) = x|x|$ è pari, dispari o nessuna delle due.
:::
