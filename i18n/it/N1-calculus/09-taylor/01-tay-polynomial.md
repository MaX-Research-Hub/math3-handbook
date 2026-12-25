---
title: Polinomi di Taylor
source: content/N1-calculus/09-taylor/01-tay-polynomial.md
source_hash: "271d3a5f"
translator: agent
reviewed_by: ""
---

La retta tangente $t(x) = f(a) + f'(a)(x - a)$ è il polinomio di grado al massimo 1 con lo stesso valore e la stessa derivata di $f$ in $a$. Un polinomio di grado $n$ ha $n + 1$ coefficienti, quindi può coincidere con $f$ e con le sue prime $n$ derivate in $a$. I coefficienti si scrivono in forma compatta come potenze di $x - a$.

::: lemma lem:tay-coefficients (Coefficienti dalle derivate)
Sia $p(x) = \sum_{k=0}^{n} c_k (x - a)^k$. Allora $p^{(k)}(a) = k!\, c_k$ per $0 \le k \le n$, e $p^{(k)} = 0$ per $k > n$.
:::

::: proof
Per la @prop:power-rule e la regola della catena, la derivata di ordine $k$ di $(x - a)^j$ è $j(j - 1) \cdots (j - k + 1)(x - a)^{j - k}$ per $k \le j$, e 0 per $k > j$. In $x = a$ questa vale 0 tranne che per $k = j$, e per $k = j$ vale $k!$. Quindi solo il termine con $j = k$ contribuisce a $p^{(k)}(a)$, e dà $k!\, c_k$.
:::

::: lean lem:tay-coefficients
:::

Quindi $c_k = p^{(k)}(a)/k!$, e un polinomio di grado al massimo $n$ è determinato dal suo valore e dalle sue prime $n$ derivate in un punto. Questo ci dà il polinomio che cerchiamo.

::: definition def:taylor-polynomial (Polinomio di Taylor)
Sia $f$ dotata di derivate fino all'ordine $n$ in $a$. Il **polinomio di Taylor** di grado $n$ di $f$ in $a$ è
$$ T_n(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!} (x - a)^k = f(a) + f'(a)(x - a) + \frac{f''(a)}{2} (x - a)^2 + \dots + \frac{f^{(n)}(a)}{n!} (x - a)^n . $$ {#eq:tay-polynomial}
:::

Scriviamo $T_n f$ o $T_{n, a} f$ quando la funzione o il punto non sono chiari dal contesto. Per il @lem:tay-coefficients, $T_n$ è l'unico polinomio $p$ di grado al massimo $n$ tale che $p^{(k)}(a) = f^{(k)}(a)$ per $k = 0, 1, \dots, n$. Il polinomio $T_1$ è la retta tangente, e $T_{n+1} = T_n + \frac{f^{(n+1)}(a)}{(n+1)!}(x - a)^{n+1}$: ogni grado aggiunge un termine. Il grado di $T_n$ è minore di $n$ quando $f^{(n)}(a) = 0$.

::: definition def:taylor-remainder (Resto di Taylor)
Il **resto di Taylor** di ordine $n$ di $f$ in $a$ è l'errore $R_n(x) = f(x) - T_n(x)$.
:::

Il resto del capitolo riguarda la grandezza di $R_n(x)$. Prima, però, qualche polinomio di Taylor.

::: example ex:tay-polynomials (I polinomi e la serie geometrica)
1. Sia $f$ un polinomio di grado al massimo $n$. Allora $f - T_n$ è un polinomio di grado al massimo $n$ le cui prime $n$ derivate in $a$ sono nulle, quindi è il polinomio nullo per il @lem:tay-coefficients. Quindi $T_n = f$ e $R_n = 0$. Per esempio, in $a = 1$ il polinomio $x^3$ è $1 + 3(x - 1) + 3(x - 1)^2 + (x - 1)^3$, poiché le sue derivate in 1 sono $1$, $3$, $6$ e $6$.
2. Sia $f(x) = 1/(1 - x)$ su $(-\infty, 1)$ e $a = 0$. Per induzione, $f^{(k)}(x) = k!/(1 - x)^{k+1}$, quindi $f^{(k)}(0)/k! = 1$ e $T_n(x) = 1 + x + x^2 + \dots + x^n$. La somma geometrica dà esattamente il resto: $R_n(x) = x^{n+1}/(1 - x)$. Tende a 0 per $n \to \infty$ quando $|x| < 1$, ed è grande per $x$ vicino a 1.
3. Sia $f(x) = \sqrt{1 + x}$ su $(-1, \infty)$ e $a = 0$. Allora $f'(x) = \tfrac12 (1 + x)^{-1/2}$, $f''(x) = -\tfrac14 (1 + x)^{-3/2}$ e $f'''(x) = \tfrac38 (1 + x)^{-5/2}$. Quindi
$$ T_3(x) = 1 + \frac x2 - \frac{x^2}{8} + \frac{x^3}{16} . $$
:::

Gli esempi di questo capitolo usano anche le funzioni $\exp$, $\sin$ e $\cos$. Il Capitolo 16 le definisce e dimostra i fatti che ci servono: $\exp' = \exp$, $\exp(0) = 1$, $\exp(x) > 0$ per ogni $x$, e $\exp(1) = e$; $\sin' = \cos$, $\cos' = -\sin$, $\sin 0 = 0$, $\cos 0 = 1$, e $|\sin x| \le 1$, $|\cos x| \le 1$. Nessun teorema di questo capitolo dipende da tali fatti.

::: example ex:tay-exp-sin (L'esponenziale, il seno e il coseno)
1. Tutte le derivate di $\exp$ sono $\exp$, con valore 1 in 0. Quindi il polinomio di Taylor di $\exp$ in 0 è
$$ T_n(x) = 1 + x + \frac{x^2}{2!} + \dots + \frac{x^n}{n!} , $$
come nella @fig:tay-polys-exp.
2. Le derivate di $\sin$ sono $\cos$, $-\sin$, $-\cos$, $\sin$, e poi il ciclo si ripete. In 0 assumono i valori $1, 0, -1, 0$. Quindi i termini di grado pari si annullano, e
$$ T_{2m+1}(x) = T_{2m+2}(x) = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \dots + (-1)^m \frac{x^{2m+1}}{(2m+1)!} . $$
La @fig:tay-polys-sin mostra questi polinomi.
3. Allo stesso modo, il polinomio di Taylor di $\cos$ in 0 ha solo termini di grado pari: $T_{2m}(x) = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \dots + (-1)^m \frac{x^{2m}}{(2m)!}$.
:::

::: figure fig:tay-polys-sin {fig=n1-taylor-polys-sin width=0.8}
Il grafico di $\sin$ su $[-7, 7]$, in nero, e i suoi polinomi di Taylor di grado 1, 3, 5, 7 e 9 in 0, a colori. Il polinomio di grado 9 segue il seno per più di un periodo, poi si allontana.
:::

::: check chk:tay-polynomial
1. Trova il polinomio di Taylor di grado 3 di $x^3 - 2x$ in $a = 2$.
2. Trova $T_2$ di $1/x$ in $a = 1$.
3. Trova $T_4$ di $\cos$ in 0, e $T_4$ di $1/(1 - x)$ in 0.
:::
