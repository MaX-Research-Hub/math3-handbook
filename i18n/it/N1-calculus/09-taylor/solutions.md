---
title: Soluzioni
source: content/N1-calculus/09-taylor/solutions.md
source_hash: "b3d463fc"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tay-polynomial
1. Sia $f(x) = x^3 - 2x$ e $h = x - 2$. Allora $f(2) = 4$, $f'(2) = 3 \cdot 4 - 2 = 10$, $f''(2) = 12$ e $f''' = 6$. Quindi $T_3 = 4 + 10h + 6h^2 + h^3$, e questo è $f$ stesso, per l'@ex:tay-polynomials.
2. Le derivate di $1/x$ in 1 sono $1$, $-1$ e $2$. Quindi $T_2(x) = 1 - (x - 1) + (x - 1)^2$.
3. Per $\cos$, $T_4(x) = 1 - x^2/2 + x^4/24$. Per $1/(1 - x)$, $T_4(x) = 1 + x + x^2 + x^3 + x^4$.
:::

::: answer chk:tay-remainder
1. Qui $f''(t) = 2/(1 - t)^3$, quindi l'@eq:tay-lagrange dà $R_1(x) = x^2/(1 - \xi)^3$ per un opportuno $\xi$ compreso tra 0 e $x$. Il resto esatto è $x^2/(1 - x)$. Quindi $(1 - \xi)^3 = 1 - x$, e $\xi = 1 - \sqrt[3]{1 - x}$.
2. Poiché $T_3 = T_4$, usiamo il @cor:tay-bound con $n = 4$. La quinta derivata è $\cos$, con $|\cos| \le 1$. Quindi l'errore è al massimo $|x|^5/120 \le 1/120$ su $[-1, 1]$.
3. Allora $f^{(n+1)} = 0$, quindi $R_n = 0$ e $f = T_n$. Questo è coerente con l'@ex:tay-polynomials.
:::

::: answer chk:tay-bounds
1. Serve $3/(n+1)! < 10^{-12}$. Per $n = 14$ la stima è $2.3 \times 10^{-12}$, e per $n = 15$ è $1.4 \times 10^{-13}$. Quindi $n = 15$.
2. $T_1(0.02) = 1.01$. La derivata seconda è $-\tfrac14 (1 + t)^{-3/2}$, con valore assoluto al massimo $\tfrac14$ per $t \ge 0$. Quindi l'errore è al massimo $\tfrac18 (0.02)^2 = 5 \times 10^{-5}$, e $\sqrt{1.02} < 1.01$. Il valore esatto è $1.0099505\ldots$.
3. Dà un errore di al massimo $10^5/120 > 833$. Questo è vero ma inutile, poiché $|\sin 10| \le 1$ e $T_3(10) = 10 - 1000/6 < -156$. Il polinomio $T_3$ è una buona approssimazione solo vicino a 0.
:::

::: answer chk:tay-extrema
1. $f'(x) = 4x^3 - 4x = 4x(x - 1)(x + 1)$ e $f''(x) = 12x^2 - 4$. Poiché $f''(0) = -4$, c'è un massimo locale in 0. Poiché $f''(\pm 1) = 8$, ci sono minimi locali in $-1$ e 1.
2. Abbiamo $\cos 0 = 1$, $\cos'(0) = -\sin 0 = 0$ e $\cos''(0) = -1 \ne 0$. Quindi l'ordine di contatto è 1.
3. Per esempio $-x^4$, come nella @fig:tay-second-derivative-test.
:::

::: answer chk:tay-little-o
1. Sì a entrambe. Poiché $|x^2 \sin(1/x)| \le x^2$, il rapporto con $x$ è al massimo $|x|$, che tende a 0, e il rapporto con $x^2$ è limitato da 1.
2. $(1 + x)^2/(1 - x) = (1 + 2x + x^2)\big(1 + x + x^2 + o(x^2)\big) = 1 + 3x + 4x^2 + o(x^2)$. Quindi $T_2 = 1 + 3x + 4x^2$.
3. $1/(1 - x) - 1 - x = x^2/(1 - x)$, quindi il rapporto è $1/(1 - x)$, e il limite è 1.
:::

::: answer chk:tay-flat
1. $p_1(u) = 2u^3$, e $p_2(u) = 2u^3 \cdot 2u^3 - u^2 \cdot 6u^2 = 4u^6 - 6u^4$. Quindi $f''(x) = (4x^{-6} - 6x^{-4}) \exp(-1/x^2)$.
2. No. Le derivate di $\exp(-1/x^2)$ in 0 sono tutte nulle, quindi $g$ ha la serie di Taylor di $\exp$ in 0. In $x = 1$ questa serie converge a $e$, ma $g(1) = e + 1/e$.
3. Qui $R_n(x) = f(x)$ per ogni $n$, un numero positivo fisso per $x \ne 0$. Quindi nessuna stima per $R_n(x)$ può tendere a 0. Le derivate di $f$ vicino a 0 crescono così rapidamente con $n$ che $M/(n+1)!$ non tende a 0.
:::

## Esercizi

::: solution exr:tay-polynomial-practice
Con $h = x - a$:

1. Le derivate di $x^4$ in 1 sono $1, 4, 12, 24$, quindi $T_3 = 1 + 4h + 6h^2 + 4h^3$.
2. Le derivate di $1/x$ in 1 sono $1, -1, 2, -6$, quindi $T_3 = 1 - h + h^2 - h^3$.
3. Le derivate di $\sqrt x$ in 4 sono $2$, $\tfrac14$, $-\tfrac1{32}$ e $\tfrac{3}{256}$. Quindi $T_3 = 2 + \tfrac14 h - \tfrac1{64} h^2 + \tfrac1{512} h^3$.
4. Per induzione $f^{(k)}(x) = (-1)^k (k + 1)!\, (1 + x)^{-k-2}$, quindi $f^{(k)}(0)/k! = (-1)^k (k + 1)$ e $T_3 = 1 - 2x + 3x^2 - 4x^3$.
:::

::: solution exr:tay-cbrt-bound
1. Sia $f(x) = (1 + x)^{1/3}$. Allora $f'(0) = \tfrac13$, $f''(0) = -\tfrac29$ e $T_2(x) = 1 + x/3 - x^2/9$.
2. $f'''(t) = \tfrac{10}{27} (1 + t)^{-8/3}$, che è al massimo $\tfrac{10}{27}$ per $t \ge 0$. Quindi l'errore è al massimo $\tfrac{10}{27 \cdot 6} (0.1)^3 = \tfrac{5}{81} \times 10^{-3} < 6.2 \times 10^{-5}$.
3. $T_2(0.1) = 1.0322222\ldots$, e l'errore esatto è $5.79 \times 10^{-5}$, un po' inferiore alla stima.
:::

::: solution exr:tay-second-test-practice
1. $f'(x) = 4x^3 - 12x^2 + 8x = 4x(x - 1)(x - 2)$ e $f''(x) = 12x^2 - 24x + 8$. Quindi $f''(0) = 8$, $f''(1) = -4$ e $f''(2) = 8$: minimi locali in 0 e 2, e un massimo locale in 1. Infatti $f(x) = x^2 (x - 2)^2 \ge 0$.
2. Come nell'@ex:tay-second-test: un massimo locale in $-1$ e un minimo locale in 1.
3. L'unico punto critico è 0, con $f''(0) = 0$, quindi il criterio non dà risposta. La funzione è strettamente crescente, quindi 0 non è un estremo.
4. Ancora $f''(0) = 0$ e il criterio non dà risposta. Qui 0 è un minimo, poiché $x^4 \ge 0$.
:::

::: solution exr:tay-o-practice
1. Vero: $(x^3 + x^4)/x^2 = x + x^2 \to 0$.
2. Falso: $x^2/x^3 = 1/x$ non è limitato vicino a 0.
3. Vero: $|1/(1 + x)| \le 2$ per $|x| \le \tfrac12$.
4. Vero: $|x|^{3/2}/|x| = |x|^{1/2} \to 0$.
5. Falso in generale. La funzione $|x|^{5/2}$ è $o(x^2)$ ma non $o(x^3)$. La regola corretta è $o(x^2) + o(x^3) = o(x^2)$.
:::

::: solution exr:tay-sin-cubic
1. I polinomi di Taylor di $\sin$ in 0 soddisfano $T_3 = T_4 = x - x^3/6$, e la quinta derivata è $\cos$, con $|\cos| \le 1$. Per il @cor:tay-bound con $n = 4$, l'errore è al massimo $|x|^5/120 \le 0.5^5/120 = 2.604 \times 10^{-4}$.
2. $T_3(0.5) = 0.4791667$, quindi l'errore esatto è $2.589 \times 10^{-4}$. La stima è vicina, poiché $\cos$ è vicino a 1 su $[0, 0.5]$.
3. Il termine di grado 4 è 0, quindi $T_3 = T_4$ e possiamo usare $R_4$. Il resto $R_3$ con la stima $|\sin| \le 1$ per la quarta derivata dà solo $0.5^4/24 = 2.6 \times 10^{-3}$, dieci volte tanto.
:::

::: solution exr:tay-limits
1. $\sin x = x - x^3/6 + o(x^3)$, quindi il rapporto è $-\tfrac16 + o(x^3)/x^3 \to -\tfrac16$.
2. $\cos x = 1 - x^2/2 + o(x^2)$, quindi il limite è $\tfrac12$.
3. $\exp(x) = 1 + x + x^2/2 + o(x^2)$, quindi il limite è $\tfrac12$.
4. Per l'@exr:tay-cbrt-bound, $\sqrt[3]{1 + x} = 1 + x/3 - x^2/9 + o(x^2)$, quindi il limite è $-\tfrac19$.
:::

::: solution exr:tay-derivatives-from-series
1. Per l'@ex:tay-uniqueness con $m = 5$, $T_{11} = 1 - x^2 + x^4 - x^6 + x^8 - x^{10}$. Il coefficiente di $x^{10}$ è $f^{(10)}(0)/10! = -1$, quindi $f^{(10)}(0) = -10! = -3628800$. Il coefficiente di $x^{11}$ è 0, quindi $f^{(11)}(0) = 0$.
2. Con $u = x^3$ nella somma geometrica, $g(x) = x^2 + x^5 + x^8 + x^{11}/(1 - x^3)$. L'ultimo termine è $o(x^9)$, quindi $T_9 = x^2 + x^5 + x^8$ per la @prop:taylor-uniqueness. Il coefficiente di $x^8$ è 1, quindi $g^{(8)}(0) = 8! = 40320$.
:::

::: solution exr:tay-inequalities
1. Per il @thm:taylor-lagrange con $n = 1$ in 0, $\exp(x) = 1 + x + \exp(\xi) x^2/2$. L'ultimo termine è positivo per $x \ne 0$.
2. Con $n = 1$ per $\cos$ in 0, $\cos x = 1 - \cos(\xi) x^2/2$. Poiché $\cos \xi \le 1$, questo è almeno $1 - x^2/2$.
3. Con $n = 2$ per $\sin$ in 0, $T_2(x) = x$ e la terza derivata è $-\cos$. Quindi $\sin x = x - \cos(\xi) x^3/6 \ge x - x^3/6$ per $x \ge 0$, poiché $\cos \xi \le 1$.
:::

::: solution exr:tay-compute-e
In Python:

```python
from fractions import Fraction
from math import factorial

n = 0
while Fraction(3, factorial(n + 1)) >= Fraction(1, 10**51):
    n += 1
s = sum(Fraction(1, factorial(k)) for k in range(n + 1))
hi = s + Fraction(3, factorial(n + 1))
digits = lambda q: str(q.numerator * 10**55 // q.denominator)
print(n, digits(s), digits(hi))
```

Il ciclo si ferma a $n = 42$. I due numeri coincidono nelle prime 51 cifre decimali, e quindi
$$ e = 2.71828182845904523536028747135266249775724709369995\ldots $$
con 50 cifre decimali dimostrate. Per la parte 4: un errore inferiore a $10^{-50}$ non determina la 50ª cifra decimale quando le cifre successive sono vicine a $000\ldots$ o $999\ldots$. Con $n = 41$ la stima dal basso e quella dall'alto differiscono nella 50ª cifra decimale. Quindi bisogna verificare che le due stime abbiano le stesse cifre.
:::

::: hint exr:tay-higher-test
Per il @thm:taylor-peano, $f(x) - f(c) = \big(f^{(n)}(c)/n!\big) (x - c)^n + o\big((x - c)^n\big)$. Scegli $\delta$ in modo che il termine $o\big((x - c)^n\big)$ sia in valore assoluto minore della metà del primo termine. Allora $f(x) - f(c)$ ha il segno di $f^{(n)}(c) (x - c)^n$ per $0 < |x - c| < \delta$. Per la parte 4, $x^5 - x^4$ ha $f^{(4)}(0) = -24$, un massimo locale, e $x^3 + x^5$ ha $f'''(0) = 6$, nessun estremo.
:::

::: hint exr:tay-e-irrational
Per il punto 1, $n!/k!$ è un intero per $k \le n$. Per il punto 2, moltiplica l'@eq:tay-e-error per $n!$. Per il punto 3, $n!\, e = n!\, p/q$ è un intero poiché $q \le n$. Quindi $n!(e - s_n)$ è un intero nell'intervallo $(0, 3/(n + 1))$, e $3/(n + 1) \le 1$ per $n \ge 2$.
:::

::: hint exr:tay-log-series
Per il punto 2, la forma di Lagrange dà $|R_n(x)| = |x|^{n+1}/\big((n + 1)(1 + \xi)^{n+1}\big) \le 1/(n + 1)$. Per il punto 3, il punto $\xi$ può trovarsi vicino a $-0.9$, e allora la stima è circa $9^{n+1}/(n + 1)$. Per il punto 4, la forma di Cauchy dà $|R_n(x)| = |x| \big((\xi - x)/(1 + \xi)\big)^n/(1 + \xi)$ con $x < \xi < 0$. Dimostra che $(\xi - x)/(1 + \xi) \le |x|$, e usa $1 + \xi > 1 + x$.
:::

::: hint exr:tay-bump
Per il punto 1, dimostra per induzione che $g^{(k)}(x) = q_k(1/x) \exp(-1/x)$ per $x > 0$ con polinomi $q_k$, e usa $\exp(s) > s^m/m!$ con $s = 1/x$. Per $x < 0$ tutte le derivate sono 0. Per il punto 2, usa la regola del prodotto e la regola della catena. Per il punto 3, il denominatore è positivo ovunque, poiché $x > 0$ oppure $1 - x > 0$. Usa la regola del quoziente.
:::

::: hint exr:tay-borel
Sia $H$ la funzione dell'@exr:tay-bump, e sia $\varphi(x) = H(2 - 2|x|)$. Allora $\varphi$ è liscia, $\varphi = 1$ su $[-\tfrac12, \tfrac12]$, e $\varphi = 0$ fuori da $(-1, 1)$. Sia $f_k(x) = a_k \varphi(\lambda_k x) x^k/k!$. Allora $f_k^{(j)}(0)$ è $a_k$ per $j = k$ e 0 per $j \ne k$. Scegli $\lambda_k$ abbastanza grande affinché $|f_k^{(j)}(x)| \le 2^{-k}$ per ogni $x$ e ogni $j < k$. Allora $f = \sum_k f_k$ e la serie delle sue derivate converge uniformemente. Il Capitolo 14 mostra che $f$ è liscia e che possiamo derivare termine a termine.
:::
