---
title: Funzioni convesse
source: content/N1-calculus/08-mean-value/07-mvt-convex.md
source_hash: "d48a4add"
translator: agent
reviewed_by: ""
---

Il grafico di $x^2$ si piega verso l'alto: ogni corda sta sopra il grafico. Questa proprietà si chiama convessità. Si può definire senza derivate e, per una funzione derivabile due volte, significa $f'' \ge 0$.

::: definition def:convex-function (Funzione convessa)
Sia $I$ un intervallo. Una funzione $f : I \to \mathbb{R}$ è **convessa** quando
$$ f\big(tx + (1 - t)y\big) \le t f(x) + (1 - t) f(y) $$ {#eq:mvt-convex}
per ogni $x, y \in I$ e per ogni $t \in [0, 1]$. È **concava** quando $-f$ è convessa. È strettamente convessa quando la disuguaglianza è stretta per $x \ne y$ e $0 < t < 1$.
:::

Quando $t$ cresce da 0 a 1, il punto $tx + (1 - t)y$ percorre il segmento da $y$ a $x$. Il membro di destra dell'@eq:mvt-convex è l'altezza della corda da $(x, f(x))$ a $(y, f(y))$ sopra quel punto. Quindi $f$ è convessa quando il grafico sta sotto ciascuna delle sue corde, come nella @fig:mvt-convex-chord. Una funzione lineare $mx + c$ è sia convessa sia concava, con l'uguaglianza nell'@eq:mvt-convex.

::: figure fig:mvt-convex-chord {fig=n1-convex-chord width=0.8}
Una funzione convessa $f(x) = \tfrac14 x^2 - \tfrac12 x + 1$ e la sua corda da $x = 0$ a $y = 3$. Per $t = \tfrac13$ in $z = tx + (1 - t)y = 2$ il grafico ha altezza $f(z) = 1$, minore dell'altezza $t f(x) + (1 - t) f(y) = \tfrac32$ della corda.
:::

La convessità si può leggere nelle pendenze delle corde. Per $x < y$ in $I$, sia $s(x, y) = \big(f(y) - f(x)\big)/(y - x)$ la pendenza della corda.

::: lemma lem:mvt-three-chords (Pendenze delle corde)
Sia $f$ convessa su $I$ e siano $x < z < y$ punti di $I$. Allora
$$ s(x, z) \le s(x, y) \le s(z, y) . $$
Viceversa, se $s(x, z) \le s(z, y)$ per tutti questi punti, allora $f$ è convessa.
:::

::: proof
Poniamo $z = tx + (1 - t)y$ con $t = (y - z)/(y - x) \in (0, 1)$. Allora $z - x = (1 - t)(y - x)$ e $y - z = t(y - x)$. La convessità dice che $f(z) \le t f(x) + (1 - t) f(y)$. Sottraiamo $f(x)$ da entrambi i lati: $f(z) - f(x) \le (1 - t)\big(f(y) - f(x)\big)$. Dividiamo per $z - x = (1 - t)(y - x)$ e otteniamo $s(x, z) \le s(x, y)$. Sottraiamo invece la disuguaglianza da $f(y)$: $f(y) - f(z) \ge t\big(f(y) - f(x)\big)$. Dividiamo per $y - z = t(y - x)$ e otteniamo $s(x, y) \le s(z, y)$. Per il viceversa, la disuguaglianza $s(x, z) \le s(z, y)$ moltiplicata per $t(1 - t)(y - x)$ diventa $t\big(f(z) - f(x)\big) \le (1 - t)\big(f(y) - f(z)\big)$, cioè $f(z) \le t f(x) + (1 - t) f(y)$.
:::

::: lean lem:mvt-three-chords
:::

::: proposition prop:convex-second-derivative (Convessità e derivate)
Sia $f$ derivabile su un intervallo aperto $I$.

1. $f$ è convessa su $I$ se e solo se $f'$ è crescente su $I$.
2. Se $f$ è due volte derivabile su $I$, allora $f$ è convessa su $I$ se e solo se $f''(x) \ge 0$ per ogni $x \in I$.
3. Se $f$ è convessa su $I$, allora $f(x) \ge f(c) + f'(c)(x - c)$ per ogni $x, c \in I$: il grafico sta sopra ciascuna retta tangente.
:::

::: proof
1. Sia $f$ convessa e siano $x < y$ in $I$. Per il @lem:mvt-three-chords, $s(x, z) \le s(x, y)$ per $x < z < y$. Per $z \to x^+$ il membro di sinistra tende a $f'(x)$, quindi $f'(x) \le s(x, y)$, perché i limiti conservano le disuguaglianze deboli. Allo stesso modo, da $s(x, y) \le s(z, y)$ e $z \to y^-$ segue $s(x, y) \le f'(y)$. Quindi $f'(x) \le f'(y)$. Viceversa, sia $f'$ crescente e siano $x < z < y$. Per il @thm:mean-value, $s(x, z) = f'(\xi_1)$ e $s(z, y) = f'(\xi_2)$ con $\xi_1 < z < \xi_2$. Quindi $s(x, z) \le s(z, y)$, e $f$ è convessa per il @lem:mvt-three-chords.
2. Applicando la @prop:derivative-sign-monotone a $f'$, la derivata $f'$ è crescente su $I$ se e solo se $f'' \ge 0$ su $I$. Poi basta usare il punto 1.
3. Per $x > c$, la dimostrazione del punto 1 dà $f'(c) \le s(c, x)$; moltiplichiamo per $x - c > 0$. Per $x < c$ essa dà $s(x, c) \le f'(c)$; moltiplichiamo per $x - c < 0$, il che inverte la disuguaglianza. In entrambi i casi $f(x) - f(c) \ge f'(c)(x - c)$.
:::

Il punto 3 dice che un grafico convesso sta sopra le sue rette tangenti, come nella @fig:mvt-convex-tangent.

::: figure fig:mvt-convex-tangent {fig=n1-convex-tangent width=0.8}
La funzione convessa della @fig:mvt-convex-chord con le sue rette tangenti in $-1$, $1$ e $3$, disegnate a colori. Ciascuna retta tangente sta sotto il grafico e lo tocca in un punto.
:::

Con il punto 2 si riconosce la convessità di molte funzioni. Le funzioni $x^2$ e $x^4$ sono convesse su $\mathbb{R}$, perché $2 \ge 0$ e $12x^2 \ge 0$. La funzione $1/x$ è convessa su $(0, \infty)$, con $(1/x)'' = 2/x^3 > 0$, e concava su $(-\infty, 0)$. La funzione $\sqrt x$ è concava su $(0, \infty)$, con $(\sqrt x)'' = -\tfrac14 x^{-3/2} < 0$. La funzione $|x|$ è convessa, per la disuguaglianza triangolare, ma non ha derivata in 0. Quindi la @def:convex-function è più generale del criterio.

La disuguaglianza della convessità si estende da due punti a molti. Una somma $t_1 x_1 + \dots + t_n x_n$ con $t_i \ge 0$ e $t_1 + \dots + t_n = 1$ è una media ponderata dei numeri $x_i$. La media sta tra il più piccolo e il più grande degli $x_i$, e quindi appartiene a ogni intervallo che contiene tutti gli $x_i$.

::: proposition prop:jensen-finite (Disuguaglianza di Jensen)
Sia $f$ convessa su un intervallo $I$. Siano $x_1, \dots, x_n \in I$ e siano $t_1, \dots, t_n \ge 0$ con $t_1 + \dots + t_n = 1$. Allora
$$ f\Big(\sum_{i=1}^{n} t_i x_i\Big) \le \sum_{i=1}^{n} t_i f(x_i) . $$
:::

::: proof
Per induzione su $n$. Per $n = 1$ entrambi i membri valgono $f(x_1)$. Sia $n \ge 2$ e supponiamo valida la tesi per $n - 1$ punti. Se $t_n = 1$, gli altri pesi sono 0 ed entrambi i membri valgono $f(x_n)$. Altrimenti $s = 1 - t_n > 0$. Poniamo $y = \sum_{i < n} (t_i/s) x_i$, una media ponderata di $x_1, \dots, x_{n-1}$, quindi $y \in I$. Allora $\sum_i t_i x_i = s y + t_n x_n$ con $s + t_n = 1$. Per la @def:convex-function e poi per la tesi con $n - 1$ punti,
$$ f(s y + t_n x_n) \le s f(y) + t_n f(x_n) \le s \sum_{i < n} \frac{t_i}{s} f(x_i) + t_n f(x_n) = \sum_{i=1}^{n} t_i f(x_i) . $$
:::

::: example ex:mvt-jensen (Medie e disuguaglianza di Jensen)
Prendi tutti i pesi $t_i = 1/n$.

1. Per $f(x) = x^2$, la disuguaglianza di Jensen dà $\big(\tfrac1n \sum x_i\big)^2 \le \tfrac1n \sum x_i^2$: il quadrato della media è al massimo la media dei quadrati.
2. Per $f(x) = 1/x$ su $(0, \infty)$ e per numeri positivi $x_i$, si ottiene $n / \sum x_i \le \tfrac1n \sum 1/x_i$. Prendendo i reciproci, la disuguaglianza diventa $n / \sum (1/x_i) \le \tfrac1n \sum x_i$. Il membro di sinistra è la media armonica, quindi la media armonica è al massimo la media aritmetica.
:::

Con la funzione concava $\ln$ del Capitolo 16, la stessa idea dà la disuguaglianza tra la media aritmetica e la media geometrica; l'@exr:mvt-jensen-amgm la sviluppa.

::: check chk:mvt-convex
1. $x^4 - x$ è convessa su $\mathbb{R}$?
2. Su quali intervalli $x^3 - 3x$ è convessa, e su quali è concava?
3. Dimostra che $(a + b + c)^2 \le 3(a^2 + b^2 + c^2)$ per tutti i reali $a, b, c$.
:::
