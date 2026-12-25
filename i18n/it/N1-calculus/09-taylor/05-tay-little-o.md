---
title: Piccolo o e il resto di Peano
source: content/N1-calculus/09-taylor/05-tay-little-o.md
source_hash: "85a3c1c3"
translator: agent
reviewed_by: ""
---

Vicino ad $a$ le potenze $(x - a)^n$ diventano piccole tanto più in fretta quanto più grande è $n$, come mostra la @fig:tay-little-o. Una notazione breve confronta la grandezza di una funzione con queste potenze. Ci permette di enunciare il teorema di Taylor con un'ipotesi più debole e rende brevi i calcoli con i polinomi di Taylor.

::: figure fig:tay-little-o {fig=n1-little-o width=0.9}
(a) Le potenze $h$, $h^2$ e $h^3$ su $[-1, 1]$. (b) Le stesse potenze su $[-0.1, 0.1]$. Sull'intervallo piccolo $h^2$ e $h^3$ sono quasi 0 rispetto a $h$: sono piccolo o di $h$.
:::

::: definition def:little-o-at-point (Piccolo o e grande O in un punto)
Siano $f$ e $g$ definite su un insieme $D$, e sia $a$ un punto tale che ogni intervallo $(a - r, a + r)$ con $r > 0$ contenga un punto di $D$ diverso da $a$, come nella @def:function-limit. Diciamo che $f$ è **piccolo o** di $g$ per $x \to a$, e scriviamo $f(x) = o(g(x))$, quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ |f(x)| \le \varepsilon\, |g(x)| \quad \text{per ogni } x \in D \text{ con } 0 < |x - a| < \delta . $$
Diciamo che $f$ è **grande O** di $g$ per $x \to a$, e scriviamo $f(x) = O(g(x))$, quando esistono $C > 0$ e $\delta > 0$ tali che $|f(x)| \le C |g(x)|$ per ogni $x \in D$ con $0 < |x - a| < \delta$.
:::

Se $g(x) \ne 0$ per $x \ne a$ vicino ad $a$, allora $f(x) = o(g(x))$ significa che $f(x)/g(x) \to 0$ per $x \to a$, e $f(x) = O(g(x))$ significa che $f/g$ è limitata vicino ad $a$. La scrittura $o(g(x))$ non indica una funzione fissata. Il segno $=$ qui è un modo breve per dire «è del tipo». Scriviamo $f(x) = h(x) + o(g(x))$ quando $f(x) - h(x) = o(g(x))$. Con questa notazione, $f$ è derivabile in $a$ se e solo se $f(x) = f(a) + f'(a)(x - a) + o(x - a)$, per la @prop:linear-approximation.

::: proposition prop:tay-o-rules (Regole per il piccolo o)
Siano $m$ e $n$ numeri naturali, e tutte le affermazioni si riferiscano a $x \to a$.

1. Se $f(x) = o\big((x - a)^n\big)$ e $g(x) = o\big((x - a)^n\big)$, allora $f(x) + g(x) = o\big((x - a)^n\big)$.
2. Se $f(x) = o\big((x - a)^n\big)$ e $g(x) = O\big((x - a)^m\big)$, allora $f(x)\, g(x) = o\big((x - a)^{m+n}\big)$.
3. Se $m > n$, allora $(x - a)^m = o\big((x - a)^n\big)$, e $f(x) = o\big((x - a)^m\big)$ implica $f(x) = o\big((x - a)^n\big)$.
:::

::: proof
1. Dato $\varepsilon > 0$, prendiamo un $\delta$ per $f$ e uno per $g$, entrambi relativi a $\varepsilon/2$, e scegliamo il più piccolo dei due. Allora $|f + g| \le \varepsilon |x - a|^n$.
2. Sia $|g(x)| \le C |x - a|^m$ per $0 < |x - a| < \delta_1$. Dato $\varepsilon > 0$, prendiamo $\delta_2$ con $|f(x)| \le (\varepsilon/C) |x - a|^n$. Se $|x - a|$ è minore di entrambi, $|f g| \le \varepsilon |x - a|^{m+n}$.
3. Abbiamo $|x - a|^m = |x - a|^{m-n} |x - a|^n \le \varepsilon |x - a|^n$ quando $|x - a| < \min(1, \varepsilon)$, poiché $m - n \ge 1$. La seconda parte segue, poiché $|x - a|^m \le |x - a|^n$ per $|x - a| < 1$.
:::

::: lean prop:tay-o-rules
:::

Per ogni $n$ la forma di Lagrange dà $R_n(x) = O\big((x - a)^{n+1}\big)$ quando $f^{(n+1)}$ è limitata vicino ad $a$, e quindi $R_n(x) = o\big((x - a)^n\big)$. Il teorema seguente arriva alla stessa conclusione usando solo $n$ derivate, e l'ultima solo nel punto $a$.

::: theorem thm:taylor-peano (Teorema di Taylor con il resto di Peano)
Sia $n \ge 1$, sia $f$ derivabile $n - 1$ volte su un intervallo aperto $I$ che contiene $a$, ed esista $f^{(n)}(a)$. Allora
$$ f(x) = T_n(x) + o\big((x - a)^n\big) \quad \text{per } x \to a . $$ {#eq:tay-peano}
:::

::: proof
Procediamo per induzione su $n$. Per $n = 1$ l'enunciato è $f(x) - f(a) - f'(a)(x - a) = o(x - a)$, che è la definizione di $f'(a)$.

Sia $n \ge 2$, e supponiamo che il teorema valga per $n - 1$ e per tutte le funzioni. Allora $f$ è derivabile su $I$, la funzione $f'$ è derivabile $n - 2$ volte su $I$, ed esiste $(f')^{(n-1)}(a) = f^{(n)}(a)$. Deriviamo l'@eq:tay-polynomial termine a termine: la derivata di $T_n$ di $f$ è $T_{n-1}$ di $f'$. Quindi $R_n' = f' - T_{n-1} f'$ è il resto di ordine $n - 1$ di $f'$, e il teorema per $n - 1$ dà $R_n'(t) = o\big((t - a)^{n-1}\big)$.

Sia $\varepsilon > 0$. Prendiamo $\delta > 0$ con $|R_n'(t)| \le \varepsilon |t - a|^{n-1}$ per $0 < |t - a| < \delta$. Sia $0 < |x - a| < \delta$. Poiché $R_n(a) = 0$, il @thm:mean-value fornisce un $\xi$ strettamente compreso tra $a$ e $x$ con $R_n(x) = R_n'(\xi)(x - a)$. Allora
$$ |R_n(x)| \le \varepsilon |\xi - a|^{n-1} |x - a| \le \varepsilon |x - a|^n . $$
Quindi $R_n(x) = o\big((x - a)^n\big)$.
:::

La forma di Peano non dà nessuna stima per un dato $x$. Dice solo quanto in fretta $R_n(x)$ tende a 0 per $x \to a$. In cambio chiede meno: per $n = 2$ la funzione $f'$ deve essere derivabile solo in $a$.

Un polinomio che approssima $f$ a meno di $o\big((x - a)^n\big)$ è il polinomio di Taylor. Questo ci permette di trovare i polinomi di Taylor senza derivate.

::: proposition prop:taylor-uniqueness (Unicità del polinomio di Taylor)
Siano $p$ e $q$ polinomi di grado al massimo $n$ tali che $p(x) - q(x) = o\big((x - a)^n\big)$ per $x \to a$. Allora $p = q$. In particolare, se $f$ soddisfa le ipotesi del @thm:taylor-peano e $f(x) = p(x) + o\big((x - a)^n\big)$, allora $p = T_n$.
:::

::: proof
Scriviamo $p(x) - q(x) = \sum_{k=0}^{n} c_k (x - a)^k$, e supponiamo che qualche $c_k \ne 0$. Sia $m$ il più piccolo $k$ con $c_k \ne 0$. Allora
$$ \frac{p(x) - q(x)}{(x - a)^m} = c_m + c_{m+1}(x - a) + \dots + c_n (x - a)^{n-m} \to c_m \ne 0 $$
per $x \to a$. Ma il membro di sinistra è $(x - a)^{n-m} \big(p(x) - q(x)\big)/(x - a)^n$, che tende a 0. È una contraddizione, quindi $p = q$. Per la seconda affermazione, $p - T_n = (f - T_n) - (f - p) = o\big((x - a)^n\big)$ per il @thm:taylor-peano e la @prop:tay-o-rules.
:::

::: example ex:tay-uniqueness (Polinomi di Taylor senza derivate)
1. Poni $u = -x^2$ in $1/(1 - u) = 1 + u + \dots + u^m + u^{m+1}/(1 - u)$. Allora
$$ \frac{1}{1 + x^2} = 1 - x^2 + x^4 - \dots + (-1)^m x^{2m} + (-1)^{m+1} \frac{x^{2m+2}}{1 + x^2} . $$
L'ultimo termine è $o(x^{2m+1})$. Per la @prop:taylor-uniqueness la somma è $T_{2m+1}$ in 0, e quindi $f^{(2m)}(0) = (-1)^m (2m)!$ e $f^{(2m+1)}(0) = 0$. Un calcolo diretto di queste derivate è lungo.
2. Per l'@ex:tay-polynomials e il @thm:taylor-peano, $\sqrt{1 + x} = 1 + \tfrac12 x - \tfrac18 x^2 + o(x^2)$ e $1/(1 - x) = 1 + x + x^2 + o(x^2)$. Moltiplica, e fai rientrare tutti i termini di grado 3 e 4 in $o(x^2)$ per la @prop:tay-o-rules:
$$ \frac{\sqrt{1 + x}}{1 - x} = 1 + \frac32 x + \frac{11}{8} x^2 + o(x^2) . $$
Quindi questo polinomio è $T_2$ del quoziente in 0.
:::

::: example ex:tay-limit (Limiti dai polinomi di Taylor)
Per l'@ex:tay-uniqueness, $\sqrt{1 + x} - 1 - x/2 = -\tfrac18 x^2 + o(x^2)$. Quindi
$$ \lim_{x \to 0} \frac{\sqrt{1 + x} - 1 - x/2}{x^2} = \lim_{x \to 0} \Big( -\frac18 + \frac{o(x^2)}{x^2} \Big) = -\frac18 . $$
L'@ex:mvt-lhopital ha trovato questo limite con la regola di L'Hôpital in due passi. Il polinomio di Taylor mostra subito quale termine decide il limite.
:::

::: check chk:tay-little-o
1. La funzione $x^2 \sin(1/x)$ è $o(x)$ per $x \to 0$? È $O(x^2)$?
2. Trova $T_2$ di $(1 + x)^2 / (1 - x)$ in 0 con la @prop:taylor-uniqueness.
3. Trova $\lim_{x \to 0} \big(1/(1 - x) - 1 - x\big)/x^2$.
:::
