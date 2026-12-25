---
title: L'integrale come funzione del suo estremo superiore
source: content/N1-calculus/11-fundamental-theorem-calculus/01-ftc-integral-function.md
source_hash: "1bc42f21"
translator: agent
reviewed_by: ""
---

Nel Capitolo 10 gli estremi di un intervallo di integrazione erano fissi. Qui l'estremo superiore varia. In tutto il capitolo, $f$ è integrabile su $[a, b]$. Per l'additività (@thm:integral-properties) è allora integrabile su ogni intervallo $[a, x]$ con $a < x \le b$, quindi la definizione seguente ha senso.

::: definition def:integral-function (Funzione integrale)
Sia $f$ integrabile su $[a, b]$. La **funzione integrale** di $f$ con punto base $a$ è la funzione $F : [a, b] \to \mathbb{R}$ data da
$$ F(x) = \int_a^x f(t) \, dt . $$ {#eq:ftc-integral-function}
In particolare $F(a) = 0$.
:::

La lettera $t$ nell'@eq:ftc-integral-function è una variabile muta, come l'indice $k$ di una somma $\sum_{k=1}^{n} a_k$. Il valore $F(x)$ dipende da $x$, ma non dal nome della variabile di integrazione. Un altro punto base $c$ in $[a, b]$ dà la funzione $x \mapsto \int_c^x f$, che per l'@eq:ri-additivity-any-order vale $F(x) - F(c)$. Essa differisce da $F$ per una costante.

::: example ex:ftc-integral-functions (Due funzioni integrali)
1. Per $f(t) = t$ su $[0, b]$, la funzione integrale è $F(x) = \int_0^x t \, dt = x^2/2$, per l'@exr:ri-integral-x.
2. Sia $f(t) = -1$ per $t < 0$ e $f(t) = 1$ per $t \ge 0$, su $[-1, 1]$. Per $x \le 0$, $F(x) = \int_{-1}^x (-1) \, dt = -(x + 1)$. Per $x > 0$, l'additività dà $F(x) = F(0) + \int_0^x 1 \, dt = -1 + x$. Quindi $F(x) = |x| - 1$. La funzione $f$ ha un salto in 0, ma $F$ è continua in quel punto, con un punto angoloso.
:::

Il secondo esempio mostra un fatto generale: l'integrazione rende una funzione più regolare, e un salto di $f$ diventa un punto angoloso di $F$. La proposizione seguente afferma che $F$ è sempre continua e dà una stima della variazione di $F$.

::: proposition prop:integral-function-continuous (La funzione integrale è continua)
Sia $f$ integrabile su $[a, b]$, con $|f(t)| \le B$ per ogni $t \in [a, b]$, e sia $F$ la sua funzione integrale. Allora
$$ |F(y) - F(x)| \le B \, |y - x| \qquad\text{per ogni } x, y \in [a, b] . $$ {#eq:ftc-lipschitz}
In particolare $F$ è uniformemente continua su $[a, b]$.
:::

::: proof
Sia $x < y$. Per additività, $F(y) - F(x) = \int_x^y f$. Su $[x, y]$ si ha $-B \le f(t) \le B$, quindi per l'@eq:ri-integral-bounds
$$ -B(y - x) \le \int_x^y f \le B(y - x) , $$
cioè l'@eq:ftc-lipschitz. Per $x > y$ si scambiano i due punti, e per $x = y$ entrambi i membri valgono 0. Dato $\varepsilon > 0$, prendiamo $\delta = \varepsilon/B$ se $B > 0$, e un qualsiasi $\delta > 0$ se $B = 0$. Allora $|y - x| < \delta$ implica $|F(y) - F(x)| < \varepsilon$, quindi $F$ è uniformemente continua.
:::

::: lean prop:integral-function-continuous
:::

La stima @eq:ftc-lipschitz ha una rappresentazione grafica. La regione tra $x$ e $y$ è contenuta in un rettangolo di larghezza $|y - x|$ e altezza $B$ sopra e sotto l'asse, quindi la sua area con segno è in valore assoluto al massimo $B |y - x|$.

::: pitfall pit:ftc-dummy-variable
Non scrivere $\int_a^x f(x) \, dx$. La lettera $x$ indicherebbe allora sia l'estremo superiore, un numero fisso, sia la variabile che varia da $a$ a $x$. Nell'@eq:ftc-integral-function i due ruoli hanno lettere distinte. La stessa regola vale per le somme: $\sum_{k=1}^{k} a_k$ non ha senso.
:::

::: check chk:ftc-integral-function
1. Trova la funzione integrale di $f(t) = 2t + 1$ su $[0, 3]$. Usa la linearità e l'@exr:ri-integral-x.
2. Sia $f(t) = 1$ per $t \le 1$ e $f(t) = 3$ per $t > 1$, su $[0, 2]$. Trova la sua funzione integrale $F$ e il più piccolo $B$ per cui vale l'@eq:ftc-lipschitz.
3. La funzione di Dirichlet $D$ è limitata su $[0, 1]$. Ammette una funzione integrale?
:::
