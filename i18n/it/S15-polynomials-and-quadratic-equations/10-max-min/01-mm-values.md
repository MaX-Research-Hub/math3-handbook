---
title: Il valore massimo e il valore minimo
source: content/S15-polynomials-and-quadratic-equations/10-max-min/01-mm-values.md
source_hash: "38dadb66"
translator: agent
reviewed_by: ""
---

Una funzione può avere un valore massimo, un valore minimo, entrambi o nessuno dei due. Per una funzione quadratica è il vertice della sua parabola a decidere. In questa sezione rendiamo precise queste nozioni e dimostriamo la risposta per ogni funzione quadratica.

## Valore massimo e valore minimo

::: definition def:mm-values (Valore massimo e valore minimo)
Sia $f$ una funzione e sia $S$ un insieme di numeri in cui $f$ è definita.

1. Un numero $M$ è il **valore massimo** di $f$ su $S$ se $f(x) \le M$ per ogni $x$ in $S$, e $f(x_0) = M$ per almeno un $x_0$ in $S$.
2. Un numero $m$ è il **valore minimo** di $f$ su $S$ se $f(x) \ge m$ per ogni $x$ in $S$, e $f(x_0) = m$ per almeno un $x_0$ in $S$.

Quando $S$ non è specificato, $S$ è l'insieme di tutti i numeri reali.
:::

La definizione ha due parti, ed entrambe sono necessarie. Per $f(x) = x^2$, ogni valore è almeno $-1$, ma $-1$ non è il valore minimo: nessun $x$ dà $x^2 = -1$. Il valore minimo è $0$, in $x = 0$.

La risposta a un problema di massimo o minimo ha due parti: il valore e il punto in cui si ottiene. Nel problema di apertura del capitolo, l'area massima è $200\ \text{m}^2$, e si ottiene per la larghezza $x = 10$ m.

::: pitfall pit:mm-value-place
Non confondere il valore con il punto in cui si ottiene. Per $f(x) = (x - 3)^2 + 2$, il valore minimo è $2$, e si ottiene in $x = 3$. Rispondere «il valore minimo è 3» è sbagliato.
:::

## Funzioni quadratiche

Nel Capitolo 7 abbiamo trovato il valore minimo di $a(x - h)^2 + k$ per $a > 0$ (@prop:cs-least). Ora aggiungiamo la forma generale e ci chiediamo che cosa succede dall'altra parte.

::: theorem thm:mm-quadratic-extreme (Valori estremi di una funzione quadratica)
Sia $f(x) = ax^2 + bx + c$ con $a \ne 0$, sia $D = b^2 - 4ac$ e sia $h = -\frac{b}{2a}$.

1. Se $a > 0$, allora il valore minimo di $f$ è $f(h) = -\frac{D}{4a}$, e si ottiene solo in $x = h$. La funzione $f$ non ha valore massimo.
2. Se $a < 0$, allora il valore massimo di $f$ è $f(h) = -\frac{D}{4a}$, e si ottiene solo in $x = h$. La funzione $f$ non ha valore minimo.
:::

::: proof
Per la @prop:cs-general-form, $f(x) = a(x - h)^2 + k$ con $k = -\frac{D}{4a}$, e $f(h) = k$.

1. Sia $a > 0$. Per la @prop:cs-least, $f(x) \ge k$ per ogni $x$, con uguaglianza solo in $x = h$. Quindi $k$ è il valore minimo. Supponi che $f$ abbia un valore massimo $M$. Allora $M \ge f(h) = k$. Sia $t = \sqrt{\frac{M - k}{a}} + 1$. Allora $t > \sqrt{\frac{M - k}{a}} \ge 0$, quindi $t^2 > \frac{M - k}{a}$, e
$$ f(h + t) = at^2 + k > (M - k) + k = M. $$
Questo è impossibile, perché $M$ è il valore massimo. Quindi $f$ non ha valore massimo.

2. Sia $a < 0$. Allora $-f(x) = (-a)x^2 - bx - c$ ha coefficiente direttore $-a > 0$ e lo stesso $h$. Per la parte 1, $-f$ ha valore minimo $-k$, solo in $h$, e nessun valore massimo. Quindi $f$ ha valore massimo $k$, solo in $h$, e nessun valore minimo.
:::

Il teorema dice ciò che mostra la @fig:mm-values. Una parabola con concavità verso l'alto ha un punto più basso, il suo vertice, e sale senza fine su entrambi i lati. Una parabola con concavità verso il basso ha un punto più alto e scende senza fine.

::: figure fig:mm-values {fig=s15-mm-values width=1}
(a) Per $a > 0$, il vertice è il punto più basso, e la retta tratteggiata $y = k$ sta sotto tutto il grafico tranne nel vertice. Il grafico sale senza limite superiore. (b) Per $a < 0$, il vertice è il punto più alto.
:::

Per trovare in pratica il valore estremo, calcola $h = -\frac{b}{2a}$ e poi calcola direttamente $f(h)$. La formula $-\frac{D}{4a}$ dà lo stesso numero, ma con il calcolo diretto si rischiano meno errori di segno.

::: example ex:mm-find
(a) $f(x) = x^2 - 6x + 11$. Qui $a = 1 > 0$ e $h = 3$. Il valore minimo è $f(3) = 9 - 18 + 11 = 2$, in $x = 3$. Non c'è valore massimo.

(b) $g(x) = -3x^2 + 12x - 5$. Qui $a = -3 < 0$ e $h = \frac{-12}{-6} = 2$. Il valore massimo è $g(2) = -12 + 24 - 5 = 7$, in $x = 2$. Non c'è valore minimo.

(c) $p(x) = (x - 1)(x - 5)$. Le radici sono $1$ e $5$, quindi per la @prop:par-factored-axis il vertice è in $x = 3$. Il valore minimo è $p(3) = 2 \cdot (-2) = -4$.
:::

## Una sostituzione

Lo stesso teorema aiuta con alcune funzioni che non sono quadratiche.

::: example ex:mm-quartic
Trova il valore minimo di $q(x) = x^4 - 4x^2 + 1$.

Poni $t = x^2$. Allora $q(x) = t^2 - 4t + 1 = (t - 2)^2 - 3$. Quindi $q(x) \ge -3$ per ogni $x$, con uguaglianza quando $t = x^2 = 2$, cioè quando $x = \sqrt2$ oppure $x = -\sqrt2$. Il valore minimo è $-3$, e si ottiene in due punti.
:::

::: example ex:mm-quartic-edge
Trova il valore minimo di $r(x) = x^4 + 2x^2 + 3$.

Con $t = x^2$: $r = t^2 + 2t + 3 = (t + 1)^2 + 2$. Il vertice di questa parabola in $t$ è in $t = -1$. Ma $t = x^2$ non è mai negativo, quindi $t = -1$ non è ammesso. Per $t \ge 0$ si ha $(t + 1)^2 \ge 1$, quindi $r \ge 3$, con uguaglianza in $t = 0$, cioè in $x = 0$. Il valore minimo è $3$, non $2$.
:::

::: pitfall pit:mm-forbidden-vertex
Dopo una sostituzione, verifica che il vertice sia un valore ammesso della nuova variabile. Nell'@ex:mm-quartic-edge il vertice $t = -1$ non è un valore di $x^2$, e la risposta $2$ sarebbe sbagliata. La Sezione 5 tratta in generale queste restrizioni.
:::

::: check chk:mm-values
1. Trova il valore massimo o il valore minimo, e dove si ottiene: (a) $x^2 + 10x$ (b) $-x^2 + 4x + 5$ (c) $2x^2 - 2x + 1$.
2. La funzione $f(x) = 7 - 2x^2$ ha un valore minimo? Un valore massimo?
3. Il numero $-1$ è minore di ogni valore di $x^2 + 1$. Perché non è il valore minimo di $x^2 + 1$?
4. Trova il valore minimo di $(x^2 - 3)^2 + 1$ e di $(x^2 + 3)^2 + 1$.
:::
