---
title: "Espressioni nelle radici"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/03-vieta-symmetric.md
source_hash: "c89fbf18"
translator: agent
reviewed_by: ""
---

Le radici di $x^2 - 5x + 3 = 0$ sono $\frac{5 \pm \sqrt{13}}{2}$. Qual è la somma dei loro quadrati? Possiamo elevare al quadrato le due radici e sommare, con un po' di calcoli sui radicali. Le formule di Viète danno la risposta più in fretta, senza calcolare le radici.

## Espressioni simmetriche

::: definition def:vieta-symmetric (Espressione simmetrica)
Un'espressione in due lettere $r$ e $s$ è un'**espressione simmetrica** se non cambia quando si scambiano $r$ e $s$.
:::

La somma $r + s$ e il prodotto $rs$ sono simmetrici. Lo sono anche $r^2 + s^2$, $\frac1r + \frac1s$, $(r - s)^2$ e $r^2s + rs^2$. La differenza $r - s$ non è simmetrica: lo scambio dà $s - r$, che è un numero diverso quando $r \ne s$. Anche $r + 2s$ non è simmetrica.

Perché le espressioni simmetriche sono quelle giuste per le formule di Viète? I coefficienti di un'equazione non dicono quale radice sia $r$ e quale sia $s$. La somma $S$ e il prodotto $P$ determinano la coppia, ma non il suo ordine. Nella @fig:vieta-swap la retta $x + y = 5$ e la curva $xy = 3$ si incontrano in due punti, $(r, s)$ e $(s, r)$, simmetrici rispetto alla retta $y = x$. Un numero che calcoliamo solo da $S$ e $P$ deve essere lo stesso nei due ordini.

::: figure fig:vieta-swap {fig=s15-vieta-swap width=0.8}
I punti $(x, y)$ con somma $x + y = 5$ (una retta) e prodotto $xy = 3$ (una curva con due rami). I due punti comuni sono $(r, s)$ e $(s, r)$, simmetrici rispetto alla retta tratteggiata $y = x$.
:::

## Le formule principali

Sia $S = r + s$ e $P = rs$. Il quadrato di una somma (@thm:sp-square-sum) dà $S^2 = r^2 + 2rs + s^2$. Quindi
$$ r^2 + s^2 = S^2 - 2P. $$
La @fig:vieta-square-sum lo mostra con le aree, per $r$ e $s$ positivi.

::: figure fig:vieta-square-sum {fig=s15-vieta-square-sum width=0.6}
Il quadrato di lato $r + s$ ha area $S^2$. È composto dai quadrati $r^2$ e $s^2$ e da due rettangoli di area $rs$. Quindi $r^2 + s^2 = S^2 - 2P$.
:::

Altre formule si ottengono allo stesso modo.

::: proposition prop:vieta-symmetric (Formule con la somma e il prodotto)
Sia $S = r + s$ e $P = rs$. Allora
$$ r^2 + s^2 = S^2 - 2P, \qquad (r - s)^2 = S^2 - 4P, \qquad r^3 + s^3 = S^3 - 3PS, $$
e, quando $r$ e $s$ non sono 0,
$$ \frac1r + \frac1s = \frac{S}{P}, \qquad \frac{r}{s} + \frac{s}{r} = \frac{S^2 - 2P}{P}. $$
:::

::: proof
La prima formula è quella qui sopra. Per la seconda, $(r - s)^2 = r^2 + s^2 - 2rs = (S^2 - 2P) - 2P = S^2 - 4P$. Per la terza, il cubo di una somma (@prop:sp-cube-sum) dà $S^3 = r^3 + 3r^2s + 3rs^2 + s^3 = r^3 + s^3 + 3rs(r + s)$, quindi $r^3 + s^3 = S^3 - 3PS$. Per la quarta, $\frac1r + \frac1s = \frac{s + r}{rs} = \frac{S}{P}$. Per l'ultima, $\frac{r}{s} + \frac{s}{r} = \frac{r^2 + s^2}{rs} = \frac{S^2 - 2P}{P}$.
:::

::: example ex:vieta-symmetric
Siano $r$ e $s$ le radici di $x^2 - 5x + 3 = 0$. Il discriminante è $25 - 12 = 13 > 0$, quindi le radici esistono, e $S = 5$, $P = 3$. Allora
$$ r^2 + s^2 = 25 - 6 = 19, \qquad \frac1r + \frac1s = \frac53, \qquad r^3 + s^3 = 125 - 45 = 80. $$
:::

La seconda formula della @prop:vieta-symmetric dà la distanza tra le radici.

::: proposition prop:vieta-distance (La distanza tra le radici)
Se $ax^2 + bx + c = 0$ ha discriminante $D \ge 0$ e radici $r$ e $s$, allora
$$ (r - s)^2 = \frac{D}{a^2} \quad \text{e} \quad |r - s| = \frac{\sqrt{D}}{|a|}. $$
:::

::: proof
Per il @thm:vieta-formulas e la @prop:vieta-symmetric, $(r - s)^2 = \frac{b^2}{a^2} - \frac{4c}{a} = \frac{b^2 - 4ac}{a^2} = \frac{D}{a^2}$. Il numero $|r - s|$ non è negativo, e il suo quadrato è $\frac{D}{a^2}$. Quindi $|r - s| = \sqrt{\frac{D}{a^2}} = \frac{\sqrt{D}}{|a|}$.
:::

Per $x^2 - 5x + 3 = 0$ le radici distano $\sqrt{13}$. Questo è coerente con la formula: le radici $\frac{5 + \sqrt{13}}{2}$ e $\frac{5 - \sqrt{13}}{2}$ differiscono di $\sqrt{13}$.

::: pitfall pit:vieta-square-of-sum (La somma dei quadrati)
La somma dei quadrati non è il quadrato della somma. Per le radici di $x^2 - 5x + 3 = 0$, $r^2 + s^2 = 19$, ma $(r + s)^2 = 25$. Non dimenticare il termine $-2P$.
:::

## Equazioni nuove da equazioni vecchie

Con queste formule possiamo scrivere un'equazione le cui radici sono costruite a partire dalle radici di un'altra equazione, senza calcolare le radici stesse.

::: example ex:vieta-new-equation
Siano $r$ e $s$ le radici di $x^2 - 5x + 3 = 0$. Trova un'equazione con radici $r^2$ e $s^2$.

Le nuove radici hanno somma $r^2 + s^2 = 19$ e prodotto $r^2s^2 = (rs)^2 = 9$. Per la @prop:vieta-converse, sono le radici di $t^2 - 19t + 9 = 0$.
:::

## Potenze delle radici

Sia $p_n = r^n + s^n$ per $n = 0, 1, 2, \ldots$. Quindi $p_0 = 2$, $p_1 = S$ e $p_2 = S^2 - 2P$. Il risultato successivo calcola tutti i $p_n$ passo per passo.

::: proposition prop:vieta-power-sums (Somme di potenze)
Sia $S = r + s$ e $P = rs$, e sia $p_n = r^n + s^n$. Allora per ogni $n \ge 2$
$$ p_n = S\,p_{n-1} - P\,p_{n-2}. $$
:::

::: proof
Sviluppa il membro di destra:
$$ (r + s)(r^{n-1} + s^{n-1}) - rs(r^{n-2} + s^{n-2}) = r^n + rs^{n-1} + sr^{n-1} + s^n - r^{n-1}s - rs^{n-1}. $$
I termini centrali si eliminano, e resta $r^n + s^n = p_n$.
:::

Per $x^2 - 5x + 3 = 0$, con $S = 5$ e $P = 3$:
$$ p_3 = 5 \cdot 19 - 3 \cdot 5 = 80, \qquad p_4 = 5 \cdot 80 - 3 \cdot 19 = 343. $$
Il valore di $p_3$ è coerente con l'@ex:vieta-symmetric. Ogni $p_n$ è un intero, anche se le radici non lo sono. L'@exr:vieta-power-sums usa questo fatto per l'equazione $x^2 - x - 1 = 0$.

Gli esempi suggeriscono un fatto generale. Ogni polinomio simmetrico in $r$ e $s$ si può scrivere come polinomio in $S$ e $P$. Non dimostriamo qui questo fatto. È un teorema di algebra superiore, e vale per un numero qualsiasi di lettere.

::: check chk:vieta-symmetric
1. Quali espressioni sono simmetriche? (a) $r^2s + rs^2$ (b) $r^2 - s^2$ (c) $(r + 1)(s + 1)$ (d) $\frac{r}{s}$.
2. Siano $r$ e $s$ le radici di $x^2 - 6x + 4 = 0$. Calcola $r^2 + s^2$, $\frac1r + \frac1s$ e $|r - s|$.
3. Scrivi $(r + 1)(s + 1)$ con $S$ e $P$.
4. Siano $r$ e $s$ le radici di $x^2 - 3x + 1 = 0$. Calcola $r^4 + s^4$.
:::
