---
title: Il teorema del valor medio per gli integrali
source: content/N1-calculus/10-riemann-integral/06-ri-mean-value.md
source_hash: "b6462bd4"
translator: agent
reviewed_by: ""
---

La media di $n$ numeri $y_1, \dots, y_n$ è la loro somma divisa per $n$. Una somma con pezzi uguali, $\frac{b - a}{n} \sum f(x_k)$, divisa per $b - a$, è la media di $n$ valori di $f$. Quando i pezzi diventano più sottili, queste medie tendono a $\frac{1}{b - a} \int_a^b f$. Quindi per $f$ integrabile su $[a, b]$ chiamiamo
$$ \mu = \frac{1}{b - a} \int_a^b f $$
il valor medio di $f$ su $[a, b]$. In termini di area, $\mu$ è l'altezza del rettangolo su $[a, b]$ che ha la stessa area della regione sotto il grafico, come nella @fig:ri-mean-value-integral. Se la temperatura in un ambiente è $f(t)$ al tempo $t$, la temperatura media nel corso di una giornata è $\mu$.

::: figure fig:ri-mean-value-integral {fig=n1-mean-value-integral width=0.8}
La funzione $f(x) = 1 + x - 0.3x^2$ su $[0, 3]$ ha integrale $4.8$, quindi il suo valor medio è $\mu = 1.6$. Il rettangolo tratteggiato di altezza $\mu$ su $[0, 3]$ ha la stessa area della regione colorata. Il grafico incontra l'altezza $\mu$ in $c_1 \approx 0.785$ e $c_2 \approx 2.549$.
:::

Per l'@eq:ri-integral-bounds il valor medio è compreso tra l'estremo inferiore e l'estremo superiore di $f$. Per una funzione continua entrambi sono valori assunti, e il teorema dei valori intermedi fa il resto.

::: proposition prop:mean-value-integral (Teorema del valor medio per gli integrali)
Sia $f$ continua su $[a, b]$. Allora esiste un punto $c \in [a, b]$ tale che
$$ \int_a^b f = f(c) \, (b - a) . $$
:::

::: proof
Per il @thm:continuous-integrable $f$ è integrabile. Per il teorema di Weierstrass (@thm:extreme-value) esistono punti $s, t \in [a, b]$ con $f(s) \le f(x) \le f(t)$ per ogni $x \in [a, b]$. Per l'@eq:ri-integral-bounds,
$$ f(s) \le \mu = \frac{1}{b - a} \int_a^b f \le f(t) . $$
Per il teorema dei valori intermedi (@thm:intermediate-value) sull'intervallo chiuso tra $s$ e $t$, esiste un punto $c$ tra i due con $f(c) = \mu$. Se $s = t$, prendiamo $c = s$. Allora $\int_a^b f = \mu (b - a) = f(c)(b - a)$.
:::

::: lean prop:mean-value-integral
:::

::: example ex:ri-mean-numbers (I numeri della figura)
Per $f(x) = 1 + x - 0.3x^2$ su $[0, 3]$, la linearità e gli integrali $\int_0^3 1 \, dx = 3$, $\int_0^3 x \, dx = \tfrac92$ e $\int_0^3 x^2 \, dx = 9$ (@exr:ri-integral-x) danno
$$ \int_0^3 f = 3 + \frac92 - 0.3 \cdot 9 = 4.8 , \qquad \mu = 1.6 . $$
L'equazione $1 + c - 0.3c^2 = 1.6$, cioè $0.3c^2 - c + 0.6 = 0$, ha per soluzioni $c = (1 \pm \sqrt{0.28})/0.6$, circa $0.785$ e $2.549$. Entrambe appartengono a $[0, 3]$, quindi il punto del teorema non è necessariamente unico.
:::

Per $x^2$ su $[0, 1]$ il valor medio è $\tfrac13$, e il punto è $c = 1/\sqrt3 \approx 0.577$. Non è il punto medio $\tfrac12$: il grafico è più ripido a destra, e lì i valori grandi tirano verso l'alto la media.

::: example ex:ri-mean-fails (Con un salto il teorema non vale)
Sia $f = 0$ su $[0, 1)$ e $f = 1$ su $[1, 2]$. Per l'additività e l'@exr:ri-change-one-point, $\int_0^2 f = 0 + 1 = 1$, quindi il valor medio è $\tfrac12$. La funzione non assume mai il valore $\tfrac12$, quindi non esiste alcun punto $c$. La continuità è necessaria.
:::

Una seconda forma mette un peso dentro l'integrale. Il Capitolo 13 usa questa forma per le stime d'errore dell'integrazione numerica.

::: proposition prop:ri-weighted-mean-value (Teorema del valor medio con un peso)
Siano $f$ e $g$ continue su $[a, b]$, con $g(x) \ge 0$ per ogni $x$. Allora esiste un punto $c \in [a, b]$ tale che
$$ \int_a^b f g = f(c) \int_a^b g . $$
:::

::: proof
Il prodotto $fg$ è continuo, quindi è integrabile. Sia $f(s)$ il minimo e $f(t)$ il massimo di $f$. Poiché $g \ge 0$, si ha $f(s) g(x) \le f(x) g(x) \le f(t) g(x)$ per ogni $x$, e la regola di confronto con la linearità dà
$$ f(s) \int_a^b g \le \int_a^b fg \le f(t) \int_a^b g . $$
Se $\int_a^b g = 0$, i termini esterni sono 0, quindi $\int fg = 0$, e ogni $c$ va bene. Altrimenti $\int g > 0$, e il quoziente $\int fg / \int g$ appartiene a $[f(s), f(t)]$. Per il @thm:intermediate-value è uguale a $f(c)$ per un opportuno $c$ tra $s$ e $t$.
:::

Con $g = 1$ si ritrova la @prop:mean-value-integral. Senza la condizione di non negatività su $g$ il risultato non vale: su $[-1, 1]$ con $f(x) = g(x) = x$, si ha $\int fg = \tfrac23$ per l'@exr:ri-integral-x, ma $\int g = 0$.

La proprietà seguente usa la continuità in modo diverso. Afferma che una funzione continua positiva in un punto ha integrale positivo.

::: proposition prop:ri-positive-integral (Un valore positivo dà un integrale positivo)
Sia $f$ continua su $[a, b]$ con $f(x) \ge 0$ per ogni $x$, e $f(x_0) > 0$ per un certo $x_0 \in [a, b]$. Allora $\int_a^b f > 0$.
:::

::: proof
Per la @prop:cont-sign esiste un $\delta > 0$ tale che $f(x) > f(x_0)/2$ per ogni $x \in [a, b]$ con $|x - x_0| < \delta$. Sia $[p, q]$ l'intersezione di $[a, b]$ con $[x_0 - \delta/2, x_0 + \delta/2]$; allora $p < q$, e $f(x) > f(x_0)/2$ su $[p, q]$. Sia $h = f(x_0)/2$ su $[p, q]$ e $h = 0$ altrove su $[a, b]$. Allora $f \ge h$. Per l'additività, $\int_a^b h = 0 + h \cdot (q - p) + 0 > 0$, dove l'@exr:ri-change-one-point sistema i valori in $p$ e $q$. La regola di confronto dà $\int f \ge \int h > 0$.
:::

Quindi una funzione continua $f \ge 0$ con $\int_a^b f = 0$ è la funzione nulla. L'@exr:ri-positive mostra che la continuità è necessaria.

::: check chk:ri-mean-value
1. Calcola il valor medio di $f(x) = x$ su $[a, b]$ e il punto $c$ della @prop:mean-value-integral.
2. Trova tutti i punti $c$ della @prop:mean-value-integral per $f(x) = x^2$ su $[-1, 1]$.
3. Usa la @prop:ri-weighted-mean-value con $g(x) = x$ per dimostrare che $\int_0^1 x f(x) \, dx = \tfrac12 f(c)$ per un opportuno $c \in [0, 1]$, per ogni $f$ continua.
:::
