---
title: Convergenza uniforme su intervalli più piccoli
source: content/N1-calculus/15-power-series/02-ps-uniform.md
source_hash: "1f9b4963"
translator: agent
reviewed_by: ""
---

Per la serie geometrica l'errore della somma parziale $s_n(x) = 1 + x + \dots + x^n$ è
$$ \frac{1}{1 - x} - s_n(x) = \frac{x^{n+1}}{1 - x} \qquad\text{per } |x| < 1 . $$
Su $[-\tfrac12, \tfrac12]$ l'errore è al massimo $(\tfrac12)^{n+1}/(1 - \tfrac12) = 2^{-n}$ in ogni punto, quindi un solo $n$ vale per tutto l'intervallo. Su $(-1, 1)$ nessun $n$ basta: per $x \to 1$ l'errore tende a $\infty$ per ogni $n$ fissato. Con le parole del Capitolo 14, le somme parziali convergono uniformemente su $[-\tfrac12, \tfrac12]$ ma non su $(-1, 1)$.

Lo stesso vale per ogni serie di potenze: la convergenza uniforme è valida su ogni intervallo chiuso $[-r, r]$ con $r < R$.

::: theorem thm:ps-uniform (Convergenza uniforme dentro il raggio)
Sia $\sum c_n x^n$ una serie di potenze con raggio di convergenza $R > 0$ e somma $f$ su $(-R, R)$, e sia $0 < r < R$.

1. Le somme parziali $s_n(x) = \sum_{k=0}^n c_k x^k$ convergono a $f$ uniformemente su $[-r, r]$, e
$$ |f(x) - s_n(x)| \le \sum_{k=n+1}^\infty |c_k| r^k \qquad\text{per } |x| \le r . $$ {#eq:ps-tail-bound}
2. La funzione $f$ è continua su $(-R, R)$.
:::

::: proof
Per il punto 1, poniamo $M_k = |c_k| r^k$. Per $|x| \le r$ si ha $|c_k x^k| \le M_k$. La serie $\sum M_k$ converge, poiché $r < R$ e la serie converge assolutamente in $x = r$ per la @prop:ps-radius. Il criterio M di Weierstrass (@thm:weierstrass-m-test) dà la convergenza uniforme su $[-r, r]$. La stima dell'@eq:ps-tail-bound segue da $|f(x) - s_n(x)| = \bigl|\sum_{k > n} c_k x^k\bigr| \le \sum_{k > n} M_k$.

Per il punto 2, sia $|x_0| < R$ e scegliamo $r$ con $|x_0| < r < R$. Ciascuna $s_n$ è un polinomio, quindi è continua. Per il punto 1 e il @thm:uniform-limit-continuous, $f$ è continua su $[-r, r]$. Poiché $x_0$ appartiene a $(-r, r)$, la funzione $f$ è continua in $x_0$ come funzione su $(-R, R)$.
:::

::: lean thm:ps-uniform
:::

La continuità vale in un punto alla volta, quindi basta la convergenza uniforme in un intorno di ogni punto.

::: example ex:ps-uniform-examples (Quando la convergenza è uniforme e quando no)
1. $\sum x^n/n^2$ ha $R = 1$, e $|x^n/n^2| \le 1/n^2$ su $[-1, 1]$. Il criterio M dà la convergenza uniforme su $[-1, 1]$, quindi lì la somma è continua.
2. $\sum x^n$ ha $R = 1$, ma non converge uniformemente su $(-1, 1)$: per ogni $n$, l'errore $x^{n+1}/(1 - x)$ supera 1 in punti vicini a 1.
:::

La stima dell'@eq:ps-tail-bound è una regola di arresto: se la coda di $\sum |c_k| r^k$ è minore della tolleranza, allora $s_n$ dista da $f$ meno della tolleranza su tutto $[-r, r]$.

::: example ex:ps-exp-terms (Quanti termini su un intervallo)
Quanti termini di $E(x) = \sum_{k=0}^\infty x^k/k!$ servono per un errore al massimo $10^{-6}$ per ogni $x \in [-1, 1]$? Il Capitolo 16 mostra che $E(x) = e^x$.

Prendi $r = 1$ nell'@eq:ps-tail-bound. Per $k \ge n + 1$ si ha $k! \ge (n + 1)! \, (n + 2)^{k - n - 1}$, quindi la coda è al massimo una serie geometrica:
$$ \sum_{k=n+1}^\infty \frac{1}{k!} \le \frac{1}{(n + 1)!} \Bigl(1 + \frac{1}{n + 2} + \frac{1}{(n + 2)^2} + \cdots\Bigr) = \frac{1}{(n + 1)!} \cdot \frac{n + 2}{n + 1} . $$
Per $n = 8$ la stima è $3.06 \times 10^{-6}$, troppo grande, mentre per $n = 9$ è $3.03 \times 10^{-7}$. Quindi $s_9$, un polinomio di grado 9, dista da $E$ meno di $10^{-6}$ su tutto $[-1, 1]$. La serie geometrica richiede $n = 20$ su $[-\tfrac12, \tfrac12]$, ma $n = 152$ su $[-0.9, 0.9]$.
:::

::: pitfall pit:ps-uniform-closed
La convergenza uniforme su $[-r, r]$ per ogni $r < R$ è più debole della convergenza uniforme su $(-R, R)$. Basta per la continuità, ma il numero di termini che servono per una data tolleranza può crescere senza limite al variare di $r \to R$.
:::

::: check chk:ps-uniform
1. Dai una stima per $\bigl|\frac{1}{1 - x} - (1 + x + x^2 + x^3)\bigr|$ su $[-0.2, 0.2]$.
2. La serie $\sum x^n/n$ converge uniformemente su $[-\tfrac12, \tfrac12]$? Su $[-1, 0]$? Usa il criterio M per la prima; per la seconda, usa la stima dell'@eq:ser-alternating-bound del criterio delle serie a segni alterni.
3. Perché il @thm:ps-uniform non dimostra che la somma di $\sum x^n/n$ è continua in $x = -1$?
:::
