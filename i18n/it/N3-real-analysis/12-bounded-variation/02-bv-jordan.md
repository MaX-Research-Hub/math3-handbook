---
title: Decomposizione di Jordan
source: content/N3-real-analysis/12-bounded-variation/02-bv-jordan.md
source_hash: "e97aee3e"
translator: agent
reviewed_by: ""
---

Nella @fig:bv-opening le salite meno le discese danno $f(3) - f(0)$. Se contiamo le salite fino a $x$ in una funzione crescente e le discese fino a $x$ in un'altra, allora $f$ è la loro differenza più $f(0)$. Questa sezione rende precisa l'idea per ogni funzione a variazione limitata.

## La funzione di variazione

::: definition def:bv-variation-function (Funzione variazione)
Sia $f \in BV[a, b]$. La sua **funzione variazione** è $v(x) = V_a^x(f)$ per $a < x \le b$, con $v(a) = 0$.
:::

::: lean def:bv-variation-function
:::

Per la @prop:bv-additive, $v(y) - v(x) = V_x^y(f)$ per $a \le x < y \le b$. Quindi $v$ è crescente, e cresce almeno di quanto si sposta $f$:
$$ |f(y) - f(x)| \le V_x^y(f) = v(y) - v(x) . $$ {#eq:bv-variation-dominates}
Per una funzione crescente $f$, la funzione di variazione è $f - f(a)$. Per $f(x) = |x|$ su $[-1, 1]$ si ha $v(x) = x + 1$, poiché $|x|$ scende di $1$ e poi sale di $1$.

## Teorema di Jordan

::: theorem thm:bv-jordan (Decomposizione di Jordan)
Una funzione $f \colon [a, b] \to \mathbb{R}$ ha variazione limitata esattamente quando è la differenza di due funzioni crescenti. Per $f \in BV[a, b]$ con funzione di variazione $v$, le funzioni
$$ p = \tfrac12 (v + f - f(a)) , \qquad n = \tfrac12 (v - f + f(a)) $$ {#eq:bv-jordan}
sono crescenti, si annullano in $a$ e soddisfano $f = f(a) + p - n$ e $p + n = v$.
:::

::: proof
Se $f = g - h$ con $g$ e $h$ crescenti, allora $V_a^b(f) \le V_a^b(g) + V_a^b(h) = g(b) - g(a) + h(b) - h(a)$, che è finito. Viceversa, sia $f \in BV[a, b]$ e $x < y$. Per l'@eq:bv-variation-dominates,
$$ 2 \big( p(y) - p(x) \big) = v(y) - v(x) + f(y) - f(x) \ge 0 , $$
e nello stesso modo $2 (n(y) - n(x)) = v(y) - v(x) - (f(y) - f(x)) \ge 0$. Quindi $p$ e $n$ sono crescenti. Le identità seguono dall'@eq:bv-jordan, e $v(a) = 0$ dà $p(a) = n(a) = 0$.
:::

::: lean thm:bv-jordan
:::

La coppia $(p, n)$ è la **decomposizione di Jordan** di $f$. La funzione $p$ è la variazione positiva, l'aumento totale di $f$ fino a $x$, e $n$ è la variazione negativa, la diminuzione totale. La @fig:bv-jordan le mostra per la funzione dell'introduzione. La decomposizione non è unica: aggiungendo la stessa funzione crescente a $p$ e a $n$ si ottiene un'altra coppia. È la coppia minima in un senso che l'@exr:bv-jordan-minimal rende preciso.

::: figure fig:bv-jordan {fig=n3-bv-jordan width=0.85}
La funzione $f(x) = \sin(\pi x) + x/2$ su $[0, 3]$ (tratto pieno), la sua variazione positiva $p$ (tratteggiata) e la sua variazione negativa $n$ (punteggiata). Dove $f$ sale, $p$ sale con lei e $n$ resta costante. Dove $f$ scende, $n$ sale. Alla fine $p(3) = 3.79$, $n(3) = 2.29$ e $f(3) = p(3) - n(3) = 1.5$.
:::

Grazie al teorema, alcuni fatti sulle funzioni crescenti si estendono a tutte le funzioni di $BV[a, b]$. Hanno limiti unilaterali in ogni punto (@prop:cont-monotone-one-sided), hanno al più una quantità numerabile di punti di discontinuità (@prop:monotone-discontinuities-countable) e sono integrabili secondo Riemann (@thm:monotone-integrable).

## Continuità della funzione variazione

Una funzione continua a variazione limitata dovrebbe avere una funzione variazione continua: una funzione non può guadagnare variazione in un punto in cui non salta.

::: proposition prop:bv-variation-continuous (La funzione variazione in un punto di continuità)
Sia $f \in BV[a, b]$ con funzione di variazione $v$, e sia $x \in [a, b]$. Allora $v$ è continua in $x$ esattamente quando $f$ è continua in $x$. Quindi una funzione continua a variazione limitata è la differenza di due funzioni crescenti continue.
:::

::: proof
Se $v$ è continua in $x$, lo è anche $f$, per l'@eq:bv-variation-dominates. Viceversa, sia $f$ continua in $x < b$ e sia $\varepsilon > 0$. Dimostriamo che $v(y) - v(x) < 2 \varepsilon$ per $y > x$ vicino a $x$. Scegliamo $\delta > 0$ tale che $|f(y) - f(x)| < \varepsilon$ per $|y - x| < \delta$, e una partizione $P$ di $[x, b]$ con $V(f, P) > V_x^b(f) - \varepsilon$. Per l'@eq:bv-refinement possiamo aggiungere un punto a $P$, in modo che il suo primo punto $x_1$ dopo $x$ soddisfi $x_1 < x + \delta$. Allora
$$ V_x^b(f) - \varepsilon < V(f, P) = |f(x_1) - f(x)| + V(f, P \cap [x_1, b]) < \varepsilon + V_{x_1}^b(f) . $$
Per la @prop:bv-additive, $v(x_1) - v(x) = V_x^b(f) - V_{x_1}^b(f) < 2 \varepsilon$. Poiché $v$ è crescente, $v(y) - v(x) < 2\varepsilon$ per $x < y \le x_1$. Quindi $v$ è continua a destra in $x$. La dimostrazione a sinistra è identica, con le partizioni di $[a, x]$. L'ultima affermazione segue dall'@eq:bv-jordan, poiché $p$ e $n$ sono allora continue.
:::

::: check chk:bv-jordan
1. Trova la funzione variazione e la decomposizione di Jordan di $f(x) = \cos x$ su $[0, 2\pi]$.
2. Scrivi $f(x) = x^2 - 2x$ su $[0, 3]$ come differenza di due funzioni crescenti in due modi diversi.
3. Sia $f$ uguale a $0$ su $[0, 1)$ e a $1$ su $[1, 2]$. Trova la sua funzione variazione e verifica la @prop:bv-variation-continuous in $x = 1$.
:::
