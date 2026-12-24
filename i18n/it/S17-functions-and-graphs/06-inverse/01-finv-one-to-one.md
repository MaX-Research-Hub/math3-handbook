---
title: "Funzioni iniettive"
source: content/S17-functions-and-graphs/06-inverse/01-finv-one-to-one.md
source_hash: "0c12b949"
translator: agent
reviewed_by: ""
---

Una macchina funziona a ritroso quando ogni uscita proviene da un solo ingresso. Allora l'uscita ci dice qual era l'ingresso. In questa sezione diamo un nome a questa proprietà e impariamo due modi per verificarla: con l'algebra e con il grafico.

## Ingressi diversi, uscite diverse

::: definition def:finv-one-to-one (Funzione iniettiva)
Una funzione $f$ è iniettiva quando ingressi diversi danno uscite diverse: per ogni $x_1$ e $x_2$ nel dominio di $f$, se $x_1 \ne x_2$, allora $f(x_1) \ne f(x_2)$.
:::

Una **funzione iniettiva** non assume mai due volte lo stesso valore. La condizione nella definizione ha una forma equivalente, spesso più comoda da usare: se $f(x_1) = f(x_2)$, allora $x_1 = x_2$. Le due forme dicono la stessa cosa. Nel linguaggio di F1, la seconda è la contronominale della prima.

Per dimostrare che $f$ è iniettiva, si parte da $f(x_1) = f(x_2)$ e si mostra che $x_1 = x_2$. Per dimostrare che $f$ non è iniettiva, basta un esempio: due ingressi diversi con la stessa uscita.

::: example ex:finv-test (Tre verifiche con l'algebra)
(a) $f(x) = 2x + 3$ è iniettiva. Sia $2x_1 + 3 = 2x_2 + 3$. Sottrai 3 e dividi per 2: $x_1 = x_2$.

(b) $g(x) = x^2$ non è iniettiva, poiché $g(-3) = 9 = g(3)$ e $-3 \ne 3$.

(c) $h(x) = \frac{1}{x - 1}$ con $x \ne 1$ è iniettiva. Sia $\frac{1}{x_1 - 1} = \frac{1}{x_2 - 1}$. Nessuno dei due membri è 0, quindi possiamo prendere i reciproci: $x_1 - 1 = x_2 - 1$, e $x_1 = x_2$.
:::

La funzione cubo richiede una scomposizione.

::: proposition prop:finv-cube (Il cubo è iniettivo)
La funzione $x \mapsto x^3$ con dominio $\mathbb{R}$ è iniettiva.
:::

::: proof
Sia $x_1^3 = x_2^3$. Allora $0 = x_1^3 - x_2^3 = (x_1 - x_2)(x_1^2 + x_1 x_2 + x_2^2)$. Il secondo fattore è
$$ x_1^2 + x_1 x_2 + x_2^2 = \left(x_1 + \frac{x_2}{2}\right)^2 + \frac34 x_2^2. $$
È una somma di due quadrati, quindi è 0 solo quando $x_2 = 0$ e $x_1 + \frac{x_2}{2} = 0$, cioè quando $x_1 = x_2 = 0$. Quindi o il primo fattore è 0, oppure $x_1 = x_2 = 0$. In entrambi i casi $x_1 = x_2$.
:::

## Il criterio della retta orizzontale

Sul grafico, un'uscita $c$ è un'altezza. Gli ingressi con uscita $c$ sono le prime coordinate dei punti in cui il grafico incontra la retta orizzontale $y = c$. Ne nasce un criterio che si applica con un righello.

::: theorem thm:finv-horizontal-line (Il criterio della retta orizzontale)
Una funzione $f$ è iniettiva esattamente quando ogni retta orizzontale incontra il grafico di $f$ al più una volta.
:::

::: proof
Sia $f$ iniettiva e supponiamo che la retta $y = c$ incontri il grafico nei punti $(x_1, c)$ e $(x_2, c)$. Allora $f(x_1) = c = f(x_2)$, quindi $x_1 = x_2$, e i due punti coincidono.

Viceversa, supponiamo che ogni retta orizzontale incontri il grafico al più una volta, e sia $f(x_1) = f(x_2) = c$. I punti $(x_1, c)$ e $(x_2, c)$ stanno sul grafico e sulla retta $y = c$. Quindi sono lo stesso punto, e $x_1 = x_2$.
:::

Il criterio della retta verticale del @thm:dom-vertical-line stabilisce se una curva è il grafico di una funzione. Il criterio della retta orizzontale stabilisce se una funzione è iniettiva. La @fig:finv-hline mostra entrambi i casi. Ogni retta orizzontale incontra il grafico di $y = x^3$ esattamente una volta. La retta $y = 4$ incontra la parabola $y = x^2$ due volte, in $x = -2$ e $x = 2$.

::: figure fig:finv-hline {fig=s17-finv-hline width=1}
(a) Ogni retta orizzontale incontra il grafico di $y = x^3$ una volta, quindi il cubo è iniettivo. (b) La retta $y = 4$ incontra il grafico di $y = x^2$ in $(-2, 4)$ e $(2, 4)$, quindi il quadrato non è iniettivo.
:::

## Funzioni crescenti e decrescenti

Un grafico che sale sempre da sinistra a destra supera il criterio della retta orizzontale: dopo aver raggiunto un'altezza, sale oltre e non torna più indietro. Diciamolo in modo preciso.

::: definition def:finv-monotone (Crescente e decrescente)
Sia $I$ un insieme di numeri nel dominio di $f$. La funzione $f$ è crescente su $I$ quando per ogni $x_1$ e $x_2$ in $I$, $x_1 < x_2$ implica $f(x_1) < f(x_2)$. È decrescente su $I$ quando $x_1 < x_2$ implica $f(x_1) > f(x_2)$.
:::

Una **funzione crescente** è una funzione crescente su tutto il suo dominio, e una **funzione decrescente** è una funzione decrescente su tutto il suo dominio. Per esempio, $2x + 3$ è crescente, e $-x + 5$ è decrescente. Una funzione lineare $mx + b$ è crescente quando $m > 0$, decrescente quando $m < 0$, e né l'una né l'altra quando $m = 0$.

::: proposition prop:finv-square-increasing (Il quadrato su ogni semiasse)
La funzione $x \mapsto x^2$ è crescente su $[0, \infty)$ e decrescente su $(-\infty, 0]$.
:::

::: proof
Sia $0 \le x_1 < x_2$. Allora $x_2^2 - x_1^2 = (x_2 - x_1)(x_2 + x_1)$. Il primo fattore è positivo, e il secondo è positivo poiché $x_2 > 0$. Quindi $x_1^2 < x_2^2$.

Sia $x_1 < x_2 \le 0$. Allora $-x_1 > -x_2 \ge 0$, e la prima parte dà $(-x_2)^2 < (-x_1)^2$, cioè $x_2^2 < x_1^2$.
:::

::: proposition prop:finv-monotone (Le funzioni crescenti sono iniettive)
Una funzione crescente è iniettiva. Una funzione decrescente è iniettiva.
:::

::: proof
Sia $f$ crescente e siano $x_1 \ne x_2$ nel suo dominio. Uno dei due è più piccolo. Se $x_1 < x_2$, allora $f(x_1) < f(x_2)$. Se $x_2 < x_1$, allora $f(x_2) < f(x_1)$. In entrambi i casi $f(x_1) \ne f(x_2)$. La dimostrazione per le funzioni decrescenti è identica con le disuguaglianze tra i valori invertite.
:::

::: example ex:finv-sum-increasing (Una somma di funzioni crescenti)
Dimostra che $f(x) = x^3 + x$ è iniettiva.

Sia $x_1 < x_2$. Come nella dimostrazione della @prop:finv-cube, $x_2^3 - x_1^3 = (x_2 - x_1)(x_1^2 + x_1 x_2 + x_2^2)$. Il primo fattore è positivo. Anche il secondo fattore è positivo, poiché è 0 solo quando $x_1 = x_2 = 0$. Quindi $x_1^3 < x_2^3$, e il cubo è crescente. Inoltre $x_1 < x_2$. Somma le due disuguaglianze: $x_1^3 + x_1 < x_2^3 + x_2$. Quindi $f$ è crescente e, per la @prop:finv-monotone, è iniettiva.
:::

::: pitfall pit:finv-monotone-converse (Iniettiva ma non crescente)
Il viceversa della @prop:finv-monotone è falso. La funzione $h(x) = \frac1x$ con $x \ne 0$ è iniettiva, con lo stesso ragionamento dell'@ex:finv-test. È decrescente su $(-\infty, 0)$ e su $(0, \infty)$. Ma non è decrescente su tutto il suo dominio: $-1 < 1$ e $h(-1) = -1 < 1 = h(1)$. Non è nemmeno crescente, poiché $1 < 2$ e $h(1) > h(2)$.
:::

::: check chk:finv-one-to-one
1. Quali di queste funzioni sono iniettive? Dai una dimostrazione o due ingressi con la stessa uscita: $5 - 3x$, $x^2 - 2x$, $\frac{2}{x + 4}$ e $|x - 1|$.
2. Usa il criterio della retta orizzontale per spiegare perché una parabola $y = ax^2 + bx + c$ con $a \ne 0$ non è mai iniettiva su $\mathbb{R}$.
3. Dimostra che $f(x) = (x - 2)^2$ è crescente su $[2, \infty)$.
:::
