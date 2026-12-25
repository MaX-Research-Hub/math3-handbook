---
title: Esercizi
source: content/F5-computability/13-hilberts-tenth-problem/exercises.md
source_hash: "401b5be0"
translator: agent
reviewed_by: ""
---

::: exercise exr:mrdp-odd-composites {level=1}
Dimostra che l'insieme dei numeri composti dispari è diofanteo. Fornisci un'equazione polinomiale per esso.
:::

::: exercise exr:mrdp-order {level=1}
Dimostra che $x \le y$ è una relazione diofantea, e che lo sono anche $z = \max(x, y)$ e $z = \min(x, y)$.
:::

::: exercise exr:mrdp-descent {level=1}
La coppia $(97, 56)$ risolve $x^2 - 3 y^2 = 1$. Applica il passo di discesa del @thm:mrdp-pell-solutions fino a raggiungere $(1, 0)$. Quale indice $n$ ha $(97, 56)$?
:::

::: exercise exr:mrdp-coprime {level=2}
Dimostra che $\{ (a, b) : \gcd(a, b) = 1 \}$ è diofanteo. Tratta separatamente il caso $a = 0$ o $b = 0$.
:::

::: exercise exr:mrdp-not-divides {level=2}
Dimostra che la relazione «$x$ non divide $y$» è diofantea. Fai attenzione al caso $x = 0$.
:::

::: exercise exr:mrdp-double {level=2}
Usa le formule di addizione per dimostrare che $x_{2n} = 2 x_n^2 - 1$ e $y_{2n} = 2 x_n y_n$. Calcola $x_6(2)$ e $y_6(2)$ a partire da $x_3(2) = 26$ e $y_3(2) = 15$.
:::

::: exercise exr:mrdp-mod-a {level=2}
Dimostra che $x_n(a) \equiv 1 \pmod{a - 1}$ e $x_n(a) \equiv (-1)^n \pmod{a + 1}$ per ogni $n$.
:::

::: exercise exr:mrdp-power-two {level=2}
Dimostra che l'insieme dei numeri che non sono potenze di $2$ è diofanteo. Poi dimostra, con il @thm:mrdp-exponential, che le potenze di $2$ formano anch'esse un insieme diofanteo.
:::

::: exercise exr:mrdp-primes-bounded {level=2}
Dimostra che i numeri primi formano un insieme diofanteo con il @cor:mrdp-bounded e con l'@exr:mrdp-not-divides, senza il teorema di Wilson né il @thm:mrdp-mrdp.
:::

::: exercise exr:mrdp-register-small {level=2}
Il programma di una riga $\mathrm{dec}(1, 2)$ è in forma normale. Per l'ingresso $x = 3$ scrivi $s$, il minimo $K$ dell'@alg:mrdp-arithmetize, e i numeri $I$, $R_1$, $Z_1$, $L_1$, $L_2$, $M_1$. Verifica la condizione (9) della @prop:mrdp-register.
:::

::: exercise exr:mrdp-pell-units {level=3}
Fornisci una seconda dimostrazione del @thm:mrdp-pell-solutions. Dimostra che una soluzione $(x, y) \ne (1, 0)$ in $\mathbb{N}^2$ soddisfa $x + y \sqrt{d} \ge a + \sqrt{d}$. Poi dimostra che $x + y \sqrt{d}$ appartiene a un intervallo $[\varepsilon^n, \varepsilon^{n + 1})$ con $\varepsilon = a + \sqrt{d}$, e dividi per $\varepsilon^n$.
:::

::: exercise exr:mrdp-gcd-y {level=3}
Dimostra che $\gcd(y_m, y_n) = y_{\gcd(m, n)}$ per la successione di Pell con qualsiasi $a \ge 2$.
:::

::: exercise exr:mrdp-infinitely-many {level=3}
Dimostra che nessun algoritmo decide se un'equazione polinomiale a coefficienti interi ha infinite soluzioni in $\mathbb{N}$.
:::

::: exercise exr:mrdp-positive {level=3}
Dimostra che nessun algoritmo decide se un'equazione polinomiale a coefficienti interi ha una soluzione in interi positivi.
:::

::: exercise exr:mrdp-matiyasevich1970 {level=4 source=matiyasevich1970}
Matiyasevich usò i numeri di Fibonacci $F_0 = 0$, $F_1 = 1$, $F_{n + 2} = F_{n + 1} + F_n$. Dimostra che $F_{n + 1}^2 - F_{n + 1} F_n - F_n^2 = (-1)^n$, e che le soluzioni in $\mathbb{N}$ di $y^2 - xy - x^2 = \pm 1$ con $x \le y$ sono le coppie $(F_n, F_{n + 1})$. Poi dimostra che $F_n^2 \mid F_m$ implica $F_n \mid m$ per $n \ge 3$.
:::

::: exercise exr:mrdp-davis1973 {level=3 source=davis1973}
Davis dimostrò che i numeri primi sono diofantei a partire da $p > 1$ e $\gcd((p - 1)!, p) = 1$. Svolgi i dettagli con la @prop:mrdp-binomial. Dimostra che l'insieme dei $p$ tali che sia $p$ sia $p + 2$ sono primi è diofanteo. Perché ciò non decide se esistono infiniti numeri primi gemelli?
:::

::: exercise exr:mrdp-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/dioph`.

1. Esegui `CheckPell(a, 50)` per $2 \le a \le 20$. Quali parti della @prop:mrdp-congruences verifica?
2. Esegui `Arithmetize` su `EvenNormal` con gli ingressi $0, 2, \dots, 10$, e controlla con `Check` ciascun risultato. Come dipende $s$ da $x$?
3. Cambia una cifra di $R_1$ per l'ingresso $4$ ed esegui `Check`. Quale condizione fallisce?
:::

::: exercise exr:mrdp-lean {level=2 lean=true}
In Lean con Mathlib, dimostra `(26 : ℤ) ^ 2 - 3 * 15 ^ 2 = 1` con `norm_num`. Poi usa `Pell.pell_eq` per dimostrare l'identità $x_n^2 - 3 y_n^2 = 1$ per ogni coppia `Pell.xn` e `Pell.yn` con $a = 2$.
:::

::: lean exr:mrdp-lean
:::
