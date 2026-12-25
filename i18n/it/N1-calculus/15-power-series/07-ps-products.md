---
title: Prodotti di serie di potenze
source: content/N1-calculus/15-power-series/07-ps-products.md
source_hash: "b83a91ec"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha elevato al quadrato la serie geometrica e ha trovato $\sum (n + 1) x^n = 1/(1 - x)^2$ (@ex:ser-cauchy-geometric), la stessa serie della derivata nella @sec:ps-termwise. La regola che c'è sotto è il prodotto di Cauchy, e per le serie di potenze vale dentro tutti e due i raggi.

::: proposition prop:ps-product (Prodotto di serie di potenze)
Sia $f(x) = \sum a_n x^n$ di raggio $R_1$ e sia $g(x) = \sum b_n x^n$ di raggio $R_2$; poniamo
$$ d_n = \sum_{k=0}^n a_k b_{n-k} = a_0 b_n + a_1 b_{n-1} + \dots + a_n b_0 . $$
Allora $\sum d_n x^n$ converge per $|x| < \min(R_1, R_2)$, con somma $f(x) g(x)$. Il suo raggio è almeno $\min(R_1, R_2)$.
:::

::: proof
Sia $|x| < \min(R_1, R_2)$. Per la @prop:ps-radius entrambe le serie convergono assolutamente in $x$. Il loro prodotto di Cauchy (@def:cauchy-product) ha termini
$$ \sum_{k=0}^n a_k x^k \, b_{n-k} x^{n-k} = d_n x^n , $$
e per il @thm:cauchy-product converge con somma $f(x) g(x)$. Poiché converge per ogni $x$ con $|x| < \min(R_1, R_2)$, il raggio è almeno questo minimo.
:::

::: lean prop:ps-product
:::

::: example ex:ps-product-examples (Prodotti)
1. Con $a_n = 1$ e $b_n = (-1)^n$: $d_n = \sum_{k=0}^n (-1)^{n-k}$, che vale 1 per $n$ pari e 0 per $n$ dispari. Quindi $\frac{1}{1 - x} \cdot \frac{1}{1 + x} = \sum x^{2n}$, che è la serie geometrica di $\frac{1}{1 - x^2}$, come deve essere.
2. Il prodotto di $\sum x^n$ e $\sum_{n \ge 1} x^n/n$ ha $d_n = 1 + \frac12 + \dots + \frac1n$, la somma armonica $H_n$, per $n \ge 1$. Quindi $\sum H_n x^n = \frac{1}{1 - x} \sum_{n \ge 1} \frac{x^n}{n}$ per $|x| < 1$. Il secondo fattore è $-L(-x) = -\ln(1 - x)$ per l'@eq:ps-log-series e il Capitolo 16.
:::

In un estremo la regola può non valere: il quadrato di $\sum (-1)^n x^n/\sqrt{n + 1}$ diverge in $x = 1$ (@ex:ser-cauchy-fails).

Il prodotto dà anche la serie di un quoziente. Supponiamo che $g(x) = \sum b_n x^n$ abbia $b_0 \ne 0$ e che $1/g$ abbia una serie $\sum e_n x^n$ vicino a 0. Allora il prodotto è la serie $1$, quindi $b_0 e_0 = 1$ e $\sum_{k=0}^n b_k e_{n-k} = 0$ per $n \ge 1$. Questo determina i coefficienti uno alla volta:
$$ e_0 = \frac{1}{b_0} , \qquad e_n = -\frac{1}{b_0} \sum_{k=1}^n b_k e_{n-k} \quad (n \ge 1) . $$ {#eq:ps-reciprocal}

::: example ex:ps-fibonacci (Una serie con coefficienti di Fibonacci)
Trova una serie di potenze per $1/(1 - x - x^2)$.

Qui $b_0 = 1$, $b_1 = b_2 = -1$ e $b_n = 0$ per $n \ge 3$. Per l'@eq:ps-reciprocal si ha $e_0 = 1$, $e_1 = e_0 = 1$ e $e_n = e_{n-1} + e_{n-2}$ per $n \ge 2$. Questi sono i numeri di Fibonacci: $e_n = F_{n+1}$, con $1, 1, 2, 3, 5, 8, 13, \dots$.

Abbiamo supposto che la serie esista, quindi dobbiamo verificarlo. Per induzione $F_{n+1} \le 2^n$, quindi $\sum F_{n+1} x^n$ converge per $|x| < \frac12$ per confronto con $\sum (2|x|)^n$. Il polinomio $1 - x - x^2$ ha raggio $\infty$, quindi per la @prop:ps-product, per $|x| < \frac12$,
$$ (1 - x - x^2) \sum_{n=0}^\infty F_{n+1} x^n = \sum_{n=0}^\infty (F_{n+1} - F_n - F_{n-1}) x^n = 1 , $$
con $F_0 = F_{-1} = 0$, per la ricorrenza. Quindi $\sum F_{n+1} x^n = 1/(1 - x - x^2)$ per $|x| < \frac12$. L'@exr:ps-fibonacci mostra che il raggio è $(\sqrt 5 - 1)/2 \approx 0.618$, lo zero di $1 - x - x^2$ più vicino a 0.
:::

::: remark rem:ps-reciprocal
Se $g$ è la somma di una serie di potenze con $g(0) \ne 0$, allora $1/g$ è la somma della serie dell'@eq:ps-reciprocal vicino a 0. La dimostrazione che il raggio è positivo stima gli $e_n$ come nell'@ex:ps-fibonacci, ed è più semplice con i numeri complessi (N5). Quindi somme, prodotti, quozienti e composizioni di funzioni analitiche sono analitiche dove sono definite.
:::

::: pitfall pit:ps-product-not-termwise
Il prodotto di due serie di potenze non è $\sum a_n b_n x^n$. Per $\sum x^n$ moltiplicata per sé stessa, quella serie è di nuovo $\sum x^n = \frac{1}{1 - x}$, non $\frac{1}{(1 - x)^2}$. Ciascun coefficiente $d_n$ del prodotto raccoglie tutte le coppie $a_k b_{n-k}$ le cui potenze hanno somma $n$.
:::

::: check chk:ps-product
1. Trova i primi quattro coefficienti del prodotto di $\sum x^n$ e $\sum x^{2n}$.
2. Usa l'@eq:ps-reciprocal per trovare i primi quattro coefficienti della serie di $1/(1 - x + x^2)$.
3. Sia $\sum a_n x^n$ di raggio 2 e $\sum b_n x^n$ di raggio 3. Che cosa puoi dire del raggio del loro prodotto?
:::
