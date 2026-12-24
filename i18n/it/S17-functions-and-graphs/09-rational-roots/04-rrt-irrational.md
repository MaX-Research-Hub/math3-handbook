---
title: Dimostrazioni di irrazionalità
source: content/S17-functions-and-graphs/09-rational-roots/04-rrt-irrational.md
source_hash: "90329d6d"
translator: agent
reviewed_by: ""
---

In F1 abbiamo dimostrato che $\sqrt{2}$ è irrazionale (@thm:no-rational-square-two). La dimostrazione usava i numeri pari e dispari, e funziona solo per il numero 2. Ora guardiamo $\sqrt{2}$ in un altro modo. È una radice del polinomio $x^2 - 2$, che è monico a coefficienti interi. Per il @cor:rrt-monic, una radice razionale di $x^2 - 2$ è un intero che divide 2, quindi è $\pm 1$ oppure $\pm 2$. I quadrati di questi numeri sono 1 e 4, non 2. Quindi $x^2 - 2$ non ha radici razionali e $\sqrt{2}$ è irrazionale.

Questa dimostrazione ha tre righe e funziona per molti numeri. Per dimostrare che un numero è irrazionale, troviamo un polinomio a coefficienti interi che ha quel numero come radice. Poi verifichiamo che nessun candidato sia una radice.

## Numeri algebrici

::: definition def:rrt-algebraic (Numero algebrico)
Un numero reale $\alpha$ è un **numero algebrico** quando è una radice di un polinomio non nullo a coefficienti interi.
:::

La lettera $\alpha$ è la lettera greca alpha. Ogni numero razionale $\frac{p}{q}$ è algebrico, poiché è una radice di $qx - p$. I numeri $\sqrt{2}$ e $\sqrt[3]{5}$ sono algebrici, come radici di $x^2 - 2$ e $x^3 - 5$. Più avanti vediamo che $\sqrt{2} + \sqrt{3}$ e $1 + \sqrt{2}$ sono anch'essi algebrici. Esistono numeri reali che non sono algebrici. Per esempio, è un teorema che $\pi$ non è algebrico, ma la sua dimostrazione va ben oltre questo libro.

Quindi per un numero algebrico abbiamo un criterio: se un polinomio a coefficienti interi ha quel numero come radice e nessun candidato di quel polinomio è una radice, allora il numero è irrazionale.

## Radici di numeri interi

::: theorem thm:rrt-roots (Radici di numeri interi)
Siano $m \ge 2$ e $n \ge 1$ numeri interi. Allora il numero positivo $\sqrt[m]{n}$ è un intero oppure è irrazionale.
:::

::: proof
Il numero $\alpha = \sqrt[m]{n}$ soddisfa $\alpha^m = n$, quindi è una radice di $x^m - n$. Questo polinomio è monico a coefficienti interi. Se $\alpha$ è razionale, allora per il @cor:rrt-monic è un intero. Quindi $\alpha$ è un intero oppure non è razionale.
:::

Quindi per stabilire se $\sqrt[m]{n}$ è razionale basta verificare se $n$ è una potenza $m$-esima di un numero intero.

::: example ex:rrt-roots-examples (Radici quadrate e radici cubiche)
(a) $\sqrt{5}$ è irrazionale. Abbiamo $2^2 = 4 < 5 < 9 = 3^2$, quindi $2 < \sqrt{5} < 3$ e $\sqrt{5}$ non è un intero. Per il @thm:rrt-roots è irrazionale.

(b) $\sqrt[3]{10}$ è irrazionale, poiché $2^3 = 8 < 10 < 27 = 3^3$.

(c) $\sqrt{49} = 7$ e $\sqrt[3]{64} = 4$ sono interi, quindi sono razionali.

(d) Le radici quadrate $\sqrt{2}, \sqrt{3}, \ldots, \sqrt{17}$ sono irrazionali, tranne $\sqrt{4} = 2$, $\sqrt{9} = 3$ e $\sqrt{16} = 4$. Ci sono solo tre quadrati tra 2 e 17.
:::

La @fig:rrt-roots mostra l'idea con i grafici. Una parabola $y = x^2 - n$ interseca l'asse $x$ in interi solo quando $n$ è un quadrato. Il grafico di $x^3 - 2$ interseca l'asse una volta, tra i candidati 1 e 2.

::: figure fig:rrt-roots {fig=s17-rrt-roots width=1}
(a) Le parabole $y = x^2 - n$ per $n = 2, 3, 4, 5$. Solo la parabola con $n = 4$ interseca l'asse $x$ in interi, in $\pm 2$. (b) Il grafico di $y = x^3 - 2$, con i valori nei candidati $\pm 1$ e $\pm 2$. Nessuno è 0 e l'unica radice reale $\sqrt[3]{2}$ è irrazionale.
:::

## Somme di radici

Per una somma come $\sqrt{2} + \sqrt{3}$ ci serve prima un polinomio. Eliminiamo le radici quadrate una alla volta, spostando termini ed elevando al quadrato.

::: example ex:rrt-sqrt-sum (La somma di due radici quadrate)
Sia $\alpha = \sqrt{2} + \sqrt{3}$. Allora
$$ \alpha^2 = 2 + 2\sqrt{6} + 3 = 5 + 2\sqrt{6}, \qquad \text{quindi} \qquad \alpha^2 - 5 = 2\sqrt{6}. $$
Eleviamo di nuovo al quadrato: $\left(\alpha^2 - 5\right)^2 = 24$, quindi $\alpha^4 - 10\alpha^2 + 25 = 24$. Quindi $\alpha$ è una radice di
$$ f(x) = x^4 - 10x^2 + 1. $$
Questo polinomio è monico con coefficienti interi. I suoi candidati sono $\pm 1$, e $f(\pm 1) = 1 - 10 + 1 = -8$. Quindi $f$ non ha radici razionali, e $\sqrt{2} + \sqrt{3}$ è irrazionale. La @fig:rrt-sqrt-sum mostra il grafico. Le altre radici sono $\sqrt{2} - \sqrt{3}$, $-\sqrt{2} + \sqrt{3}$ e $-\sqrt{2} - \sqrt{3}$, e lo stesso ragionamento dimostra che anche queste sono irrazionali.
:::

::: figure fig:rrt-sqrt-sum {fig=s17-rrt-sqrt-sum width=0.8}
Il grafico di $f(x) = x^4 - 10x^2 + 1$. Interseca l'asse $x$ nei quattro numeri $\pm\sqrt{2} \pm \sqrt{3}$, vicino a $\pm 0.32$ e $\pm 3.15$. La radice più grande è $\sqrt{2} + \sqrt{3}$. I candidati sono solo $\pm 1$ e lì il valore è $-8$.
:::

L'elevazione al quadrato nell'esempio può aggiungere radici, ma non può perderne. Se $\alpha$ è una radice della prima equazione, è una radice anche dell'equazione elevata al quadrato. Questo basta per la dimostrazione: ci serve solo un polinomio che abbia $\alpha$ come radice.

Per una somma di un numero razionale e uno irrazionale non serve un polinomio.

::: proposition prop:rrt-sum-rational (Razionale e irrazionale insieme)
Sia $\alpha$ irrazionale e sia $c$ razionale. Allora $\alpha + c$ è irrazionale e, se $c \ne 0$, anche $c\alpha$ è irrazionale.
:::

::: proof
Supponiamo che $\alpha + c = d$ sia razionale. Allora $\alpha = d - c$ è una differenza di due numeri razionali, quindi è razionale. È una contraddizione. Allo stesso modo, se $c\alpha = d$ fosse razionale, allora $\alpha = \frac{d}{c}$ sarebbe razionale.
:::

Per esempio, $3 - \sqrt{5}$ e $\frac{\sqrt{2}}{7}$ sono irrazionali.

::: example ex:rrt-product-rational (Un controesempio: due numeri irrazionali)
La somma e il prodotto di due numeri irrazionali possono essere razionali. Per esempio,
$$ \sqrt{2} \cdot \sqrt{2} = 2, \qquad \sqrt{2} + \left(-\sqrt{2}\right) = 0, \qquad \sqrt{8} \cdot \sqrt{2} = \sqrt{16} = 4. $$
Quindi il fatto che $\sqrt{2}$ e $\sqrt{3}$ siano irrazionali non dimostra che $\sqrt{2} + \sqrt{3}$ sia irrazionale. Ci serviva il polinomio dell'@ex:rrt-sqrt-sum. Nella @prop:rrt-sum-rational uno dei due numeri deve essere razionale.
:::

::: pitfall pit:rrt-integer-coeffs (Il criterio richiede coefficienti interi)
Il numero $\sqrt{2}$ è una radice di $x - \sqrt{2}$ e né 1 né $-1$ sono radici di questo polinomio. Questo non dimostra nulla, perché il coefficiente $-\sqrt{2}$ non è un intero. Il teorema delle radici razionali richiede coefficienti interi. Richiede inoltre di verificare ogni candidato. Se il termine noto è $-9$, una verifica di $\pm 1$ non basta: bisogna verificare anche i candidati $\pm 3$ e $\pm 9$.
:::

::: check chk:rrt-irrational
1. Quali tra $\sqrt{12}$, $\sqrt[3]{27}$, $\sqrt[3]{30}$ e $\sqrt[4]{16}$ sono irrazionali?
2. Trova un polinomio a coefficienti interi che abbia come radice $1 + \sqrt{3}$. Dimostra in due modi che $1 + \sqrt{3}$ è irrazionale.
3. Il prodotto $\sqrt{3} \cdot \sqrt{12}$ è razionale? E la somma $\sqrt{3} + \sqrt{12}$?
:::
