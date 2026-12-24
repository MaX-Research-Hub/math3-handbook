---
title: Usare gli schemi dei segni
source: content/S17-functions-and-graphs/12-sign-charts/05-sgn-uses.md
source_hash: "bfbd6caf"
translator: agent
reviewed_by: ""
---

Molte domande a prima vista non sembrano disequazioni. Per quali $x$ una formula con una radice quadrata ha un valore? Dove un grafico sta sopra un altro? Quanto può essere grande una scatola? In questa sezione ciascuna di queste domande diventa una disequazione, e uno schema dei segni dà la risposta.

## Domini naturali

Il dominio naturale di una formula è l'insieme di tutti i valori di $x$ per cui la formula ha un valore (@def:dom-natural). Un denominatore non deve essere 0, e il numero sotto una radice quadrata non deve essere negativo. Con una radice quadrata di un polinomio o di un quoziente, questo porta a una disequazione della Sezione 2 o della Sezione 3.

::: example ex:sgn-domain (Tre domini naturali)
Trova i domini naturali di
$$ f(x) = \sqrt{x^3 - x^2 - 6x}, \qquad g(x) = \sqrt{\frac{x - 1}{x + 3}}, \qquad h(x) = \frac{1}{\sqrt{4 - x^2}}. $$

Per $f$ serve $x^3 - x^2 - 6x \ge 0$. Poiché $x^3 - x^2 - 6x = x(x - 3)(x + 2)$, con le radici $-2$, 0 e 3 e il coefficiente 1, i segni da destra a sinistra sono $+$, $-$, $+$, $-$. Quindi il dominio naturale è $[-2, 0] \cup [3, \infty)$.

Per $g$ serve $\frac{x - 1}{x + 3} \ge 0$ e $x \ne -3$. Per la @prop:sgn-rational il quoziente è positivo su $(-\infty, -3)$ e su $(1, \infty)$, e vale 0 in 1. Quindi il dominio naturale è $(-\infty, -3) \cup [1, \infty)$.

Per $h$ serve $4 - x^2 \ge 0$ per la radice, e $\sqrt{4 - x^2} \ne 0$ per il denominatore. In tutto serve $4 - x^2 > 0$, cioè $(x - 2)(x + 2) < 0$. Quindi il dominio naturale è $(-2, 2)$.
:::

## Un grafico sopra un altro

Il punto $(x, f(x))$ sta sopra il punto $(x, g(x))$ esattamente quando $f(x) > g(x)$, cioè quando $f(x) - g(x) > 0$. Quindi l'insieme degli $x$ per cui il grafico di $f$ sta sopra il grafico di $g$ è l'insieme delle soluzioni di $f(x) - g(x) > 0$. I due grafici si incontrano dove $f(x) - g(x) = 0$. Abbiamo incontrato questa idea nella @fig:sgn-compare e nella @fig:sgn-sqrt.

::: example ex:sgn-above (Una cubica e una retta)
Dove il grafico di $y = x^3$ sta sopra la retta $y = 4x$?

Risolviamo $x^3 - 4x > 0$. Poiché $x^3 - 4x = x(x - 2)(x + 2)$, con le radici $-2$, 0 e 2, i segni da destra a sinistra sono $+$, $-$, $+$, $-$. Quindi la cubica sta sopra la retta su $(-2, 0) \cup (2, \infty)$, e sotto la retta su $(-\infty, -2) \cup (0, 2)$. I grafici si incontrano in $x = -2$, 0 e 2.
:::

## Recinzioni e scatole

::: example ex:sgn-fence (Una recinzione)
Un agricoltore ha 40 m di recinzione per un recinto rettangolare. Per quali lunghezze di un lato l'area è di almeno 96 m²?

Sia $x$ la lunghezza di un lato in metri. Due lati consecutivi misurano insieme metà della recinzione, 20 m, quindi l'altro lato è $20 - x$ metri, con $0 < x < 20$. Serve $x(20 - x) \ge 96$, cioè $x^2 - 20x + 96 \le 0$. Poiché $x^2 - 20x + 96 = (x - 8)(x - 12)$, l'insieme delle soluzioni è $[8, 12]$. Questo intervallo è contenuto in $(0, 20)$. Quindi il lato deve essere da 8 m a 12 m.
:::

::: example ex:sgn-box (La scatola più grande)
Da un foglio di cartone di 16 cm per 10 cm si ritaglia un quadrato di lato $x$ cm in ogni angolo. Poi si ripiegano i bordi per ottenere una scatola aperta. Il suo volume è
$$ V(x) = x(16 - 2x)(10 - 2x) \text{ cm}^3, \qquad 0 < x < 5. $$
(a) Dimostra che $V(x) \le 144$, con uguaglianza solo per $x = 2$. (b) Per quali $x$ vale $V(x) \ge 112$?

(a) Sviluppiamo: $V(x) = 4x^3 - 52x^2 + 160x$. Allora
$$ V(x) - 144 = 4(x^3 - 13x^2 + 40x - 36). $$
Il valore del polinomio tra parentesi in 2 è $8 - 52 + 80 - 36 = 0$. Con la regola di Ruffini per $x - 2$ si ottiene il quoziente $x^2 - 11x + 18 = (x - 2)(x - 9)$. Quindi
$$ V(x) - 144 = 4(x - 2)^2(x - 9). $$
Per $0 < x < 5$ il fattore $x - 9$ è negativo, e $(x - 2)^2 \ge 0$. Quindi $V(x) - 144 \le 0$, con uguaglianza solo quando $x = 2$. Il volume massimo è 144 cm³, per $x = 2$ cm.

(b) Allo stesso modo, $V(x) - 112 = 4(x^3 - 13x^2 + 40x - 28)$, e il polinomio tra parentesi ha la radice 1. Con la regola di Ruffini si ottiene il quoziente $x^2 - 12x + 28$, con radici $6 \pm 2\sqrt{2}$ dalla formula risolutiva. Quindi
$$ V(x) - 112 = 4(x - 1)\left(x - 6 + 2\sqrt{2}\right)\left(x - 6 - 2\sqrt{2}\right). $$
Le radici sono $1 < 6 - 2\sqrt{2} < 6 + 2\sqrt{2}$, circa 1, 3.17 e 8.83, e i segni da destra a sinistra sono $+$, $-$, $+$, $-$. In $(0, 5)$ l'insieme delle soluzioni è $[1, 6 - 2\sqrt{2}]$. Quindi il volume è di almeno 112 cm³ quando $x$ va da 1 cm a circa 3.17 cm. La @fig:sgn-box mostra entrambe le parti.
:::

::: figure fig:sgn-box {fig=s17-sgn-box width=0.8}
Il volume $V(x) = x(16 - 2x)(10 - 2x)$ della scatola per $0 < x < 5$. Il grafico tocca la retta $V = 144$ in $x = 2$ ed sta sotto la retta in tutti gli altri punti. È sopra la retta $V = 112$ per $x$ da 1 a $6 - 2\sqrt{2} \approx 3.17$.
:::

::: pitfall pit:sgn-model-domain (Soluzioni che non corrispondono al problema)
Nell'@ex:sgn-box (b), la disequazione $V(x) \ge 112$ su tutta la retta ha anche le soluzioni $x \ge 6 + 2\sqrt{2} \approx 8.83$. Per esempio, $V(10) = 10 \cdot (-4) \cdot (-10) = 400$. Ma per $x = 10$ i lati $16 - 2x$ e $10 - 2x$ sono negativi e non esiste alcuna scatola. In un problema applicato, scrivi prima le condizioni su $x$, qui $0 < x < 5$. Poi tieni solo le soluzioni che le soddisfano.
:::

## Le due medie

Nell'@ex:sgn-fence, il recinto quadrato di lato 10 m ha l'area massima, 100 m². È un caso della disuguaglianza tra due medie.

::: definition def:sgn-means (Media geometrica)
Siano $a \ge 0$ e $b \ge 0$. La **media geometrica** di $a$ e $b$ è $\sqrt{ab}$. La media $\frac{a + b}{2}$ si chiama anche media aritmetica di $a$ e $b$.
:::

Per esempio, la media geometrica di 4 e 9 è $\sqrt{36} = 6$, e la loro media è 6.5. In S15 abbiamo dimostrato che la media non è mai minore della media geometrica (@prop:mm-mean): $\frac{a + b}{2} \ge \sqrt{ab}$, con uguaglianza esattamente quando $a = b$. La dimostrazione è breve: $\frac{a + b}{2} - \sqrt{ab} = \frac{1}{2}\left(\sqrt{a} - \sqrt{b}\right)^2 \ge 0$. Uno schema dei segni porta a una disuguaglianza simile.

::: proposition prop:sgn-reciprocal (Un numero e il suo reciproco)
Per ogni $x > 0$, $x + \frac{1}{x} \ge 2$, con uguaglianza solo per $x = 1$. Per ogni $x < 0$, $x + \frac{1}{x} \le -2$, con uguaglianza solo per $x = -1$.
:::

::: proof
Per $x \ne 0$,
$$ x + \frac{1}{x} - 2 = \frac{x^2 - 2x + 1}{x} = \frac{(x - 1)^2}{x}. $$
Il numeratore è positivo per $x \ne 1$ e vale 0 per $x = 1$. Per la @prop:sgn-quotient il quoziente ha il segno di $x$ quando $x \ne 1$. Quindi per $x > 0$ non è negativo, e vale 0 solo per $x = 1$. Per $x < 0$, applichiamo questo risultato a $-x > 0$: $(-x) + \frac{1}{-x} \ge 2$, con uguaglianza solo per $-x = 1$. Moltiplichiamo per $-1$ (@prop:ine-moves).
:::

Il caso $x > 0$ è anche la disuguaglianza delle medie per $a = x$ e $b = \frac{1}{x}$, poiché allora $\sqrt{ab} = 1$.

::: example ex:sgn-means-non (Controesempio: numeri negativi)
La disuguaglianza delle medie richiede $a \ge 0$ e $b \ge 0$. Per $a = b = -4$, il numero $\sqrt{ab} = \sqrt{16} = 4$ ha un valore, ma la media è $-4 < 4$. Allo stesso modo, $x + \frac{1}{x} \ge 2$ è falsa per $x = -1$, dove il membro di sinistra è $-2$. Questa è la seconda parte della @prop:sgn-reciprocal.
:::

::: check chk:sgn-uses
1. Trova il dominio naturale di $\sqrt{x^2 - 5x + 4}$.
2. Dove il grafico di $y = x^2$ sta sopra la retta $y = x + 2$?
3. Un recinto appoggiato a un lungo muro è chiuso sugli altri tre lati, con 30 m di recinzione in tutto. I due lati perpendicolari al muro misurano $x$ metri. Per quali $x$ l'area è di almeno 100 m²?
:::
