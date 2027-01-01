---
title: Esercizi
source: content/C1-numerical-analysis/06-quadrature/exercises.md
source_hash: "f38e4e96"
translator: agent
reviewed_by: ""
---

::: exercise exr:qdr-central-sin {level=1}
Calcola la differenza centrale $\frac{\sin(1 + h) - \sin(1 - h)}{2h}$ per $h = 0.1$, $0.01$ e $0.001$, e l'errore rispetto a $\cos 1$. Verifica che gli errori siano vicini a $-\frac{h^{2}}{6} \cos 1$, come prevede la @prop:qdr-central-error.
:::

::: exercise exr:qdr-midpoint-degree {level=1}
La regola del punto medio su $[a, b]$ è $(b - a) f(\frac{a + b}{2})$.

1. Trova il suo grado di esattezza.
2. Dimostra che è la regola di Gauss-Legendre con un nodo, dopo il cambio di variabile a $[-1, 1]$.
:::

::: exercise exr:qdr-two-point-gauss {level=1}
La regola di Gauss-Legendre con due nodi è $f(-1/\sqrt{3}) + f(1/\sqrt{3})$.

1. Verifica per calcolo diretto che è esatta per $1, x, x^{2}, x^{3}$.
2. Applicala a $x^{4}$ e confronta con $\int_{-1}^{1} x^{4} = \frac{2}{5}$.
3. Applicala a $e^{x}$ e trova l'errore.
:::

::: exercise exr:qdr-second-difference-step {level=2}
La seconda differenza $\frac{f(x + h) - 2f(x) + f(x - h)}{h^{2}}$ approssima $f''(x)$.

1. Con le ipotesi della @prop:qdr-best-step e $\lvert f^{(4)} \rvert \le M_4$, dimostra che il valore calcolato ha un errore al più $\frac{M_4 h^{2}}{12} + \frac{4 \varepsilon M_0}{h^{2}}$.
2. Trova il passo ottimale e il valore minimo della stima. Dimostra che è dell'ordine di $\sqrt{\varepsilon}$.
3. Valuta entrambi per $e^{x}$ in $1$ a doppia precisione.
:::

::: exercise exr:qdr-open-two {level=2}
Dividi $[a, b]$ in tre parti uguali di ampiezza $h$, e usa i due punti interni $a + h$ e $a + 2h$ come nodi.

1. Trova la regola interpolatoria. Dimostra che è $\frac{3h}{2} \bigl( f(a + h) + f(a + 2h) \bigr)$.
2. Trova il suo grado di esattezza.
3. Trova il suo nucleo di Peano di ordine 1 su $[0, 3]$, dimostra che ha segno costante, e deduci $E(f) = \frac{3h^{3}}{4} f''(\xi)$.
:::

::: exercise exr:qdr-midpoint-kernel {level=2}
Trova il nucleo di Peano di ordine 1 della regola del punto medio su $[0, 1]$. Dimostra che è $\frac{t^{2}}{2}$ per $t \le \frac{1}{2}$ e $\frac{(1 - t)^{2}}{2}$ per $t \ge \frac{1}{2}$, che $\int_0^1 K = \frac{1}{24}$, e deduci $E(f) = \frac{1}{24} f''(\xi)$.
:::

::: exercise exr:qdr-simpson-kernel {level=2}
1. Per la regola di Simpson su $[-1, 1]$, dimostra che il nucleo di ordine 3 è $K(t) = -\frac{(1 - t)^{3}(1 + 3t)}{72}$ per $0 \le t \le 1$.
2. Dimostra che $K$ è pari, e che $\int_{-1}^{1} K = -\frac{1}{90}$.
:::

::: exercise exr:qdr-bernoulli-small {level=2}
1. Usa l'@eq:qdr-bernoulli-recurrence per calcolare $B_1, B_2, B_3, B_4$.
2. Trova $B_4(x)$ da $B_4(x) = \sum_j \binom{4}{j} B_j x^{4 - j}$, e verifica che $\int_0^1 B_4 = 0$.
3. Prosegui la ricorrenza per trovare $B_6$.
:::

::: exercise exr:qdr-three-point-gauss {level=2}
1. Trova gli zeri di $P_3(x) = \frac{1}{2}(5x^{3} - 3x)$.
2. Trova i pesi dalle equazioni dei momenti per $1$ e $x^{2}$, usando la simmetria.
3. Applica la regola a $\int_{-1}^{1} e^{x} \, dx$ e trova l'errore.
:::

::: exercise exr:qdr-gauss-weights {level=2}
La @prop:qdr-gauss-weights-positive dà $w_j = \int \omega \ell_j^{2}$, e la definizione di una regola interpolatoria dà $w_j = \int \omega \ell_j$.

1. Verifica entrambe le formule per Gauss-Legendre con $n = 2$.
2. Per la regola di Simpson su $[-1, 1]$, calcola $\int_{-1}^{1} \ell_0$ e $\int_{-1}^{1} \ell_0^{2}$, dove $\ell_0$ appartiene al nodo $-1$. Perché differiscono?
:::

::: exercise exr:qdr-adaptive-hand {level=2}
Esegui a mano, o con una calcolatrice, l'@alg:qdr-adaptive-simpson su $\int_0^1 \sqrt{x} \, dx = \frac{2}{3}$ con $\mathit{tol} = 10^{-3}$, per due livelli.

1. Calcola $S_1$ e $S_2$ su $[0, 1]$ e decidi se dividere.
2. Fai lo stesso su $[0, \frac{1}{2}]$ e su $[\frac{1}{2}, 1]$ con la tolleranza $5 \cdot 10^{-4}$, e forma il risultato.
3. Confronta l'errore reale con la tolleranza, e spiega la differenza con l'@eq:qdr-adaptive-estimate.
:::

::: exercise exr:qdr-midpoint-euler-maclaurin {level=3}
Sia $M_n(f) = h \sum_{k = 0}^{n - 1} f(a + (k + \frac{1}{2})h)$ la regola del punto medio composta con $h = (b - a)/n$.

1. Dimostra che $M_n = 2T_{2n} - T_n$.
2. Usa il @thm:qdr-euler-maclaurin per dimostrare che
$$ M_n(f) - \int_a^b f = \sum_{k = 1}^{m} \frac{(2^{1 - 2k} - 1) B_{2k}}{(2k)!} \, h^{2k} \bigl( f^{(2k - 1)}(b) - f^{(2k - 1)}(a) \bigr) + R , $$
con $\lvert R \rvert \le 3 C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$.
3. Deduci che gli errori principali delle regole del punto medio e dei trapezi hanno segni opposti, e che il primo è la metà del secondo.
:::

::: exercise exr:qdr-no-degree-2n {level=3}
1. Dimostra che nessuna regola $\sum_{j = 1}^{n} w_j f(x_j)$ con $n$ nodi è esatta per tutti i polinomi di grado $2n$ su $[a, b]$ con un peso positivo $\omega$.
2. Dimostra che se una regola con $n$ nodi è esatta per il grado $2n - 1$, allora il polinomio nodale $\prod_j (x - x_j)$ è ortogonale a ogni polinomio di grado inferiore a $n$, quindi la regola è la regola di Gauss.
:::

::: exercise exr:qdr-golub-welsch-weights {level=3}
Dimostra la formula per i pesi nella @prop:qdr-golub-welsch.

1. Applica la regola di Gauss a $\pi_k \pi_l$ con $k, l < n$, e dimostra che la matrice $P$ con elementi $P_{kj} = \sqrt{w_j} \, \pi_k(x_j)$ soddisfa $P P^{T} = I$.
2. Deduci $P^{T} P = I$, e quindi $w_j \sum_{k = 0}^{n - 1} \pi_k(x_j)^{2} = 1$.
3. Concludi $w_j = (\int \omega) (v^{(j)}_1)^{2}$ per l'autovettore di norma 1 $v^{(j)} = \pi(x_j)/\lVert \pi(x_j) \rVert$.
:::

::: exercise exr:qdr-complex-step-error {level=3}
Sia $f$ analitica nel disco $\lvert z - x \rvert < r$, con $\lvert f \rvert \le M$ lì, e reale sull'asse reale.

1. Dimostra che $\operatorname{Im} f(x + ih)/h = f'(x) - \frac{h^{2}}{6} f'''(x) + \frac{h^{4}}{120} f^{(5)}(x) - \dots$ per $0 < h < r$.
2. Usa le stime di Cauchy $\lvert f^{(k)}(x) \rvert \le M k!/r^{k}$ per dimostrare che l'errore è al più $\frac{M h^{2}}{r^{3}(1 - h^{2}/r^{2})}$.
:::

::: exercise exr:qdr-gauss-vs-cc-source {level=4 source=trefethen2008}
Leggi l'articolo di Trefethen sulla quadratura di Gauss e Clenshaw-Curtis. Spiega con l'aliasing perché Clenshaw-Curtis è quasi accurato quanto Gauss per funzioni analitiche in un'ellisse di Bernstein, e riporta le sue stime per entrambe le regole in termini di $\rho$.
:::

::: exercise exr:qdr-jacobi-source {level=4 source=golub1969}
Leggi Golub e Welsch. Scrivi le matrici di Jacobi per il peso di Laguerre $e^{-x}$ su $[0, \infty)$ e per il peso di Hermite $e^{-x^{2}}$ sulla retta reale, e calcola le loro regole di Gauss per $n = 10$. Spiega perché servono solo le prime componenti degli autovettori.
:::

::: exercise exr:qdr-compute-gauss-cc {level=2 compute=true}
Esegui l'esempio Go del pacchetto `quad`, che stampa gli errori di Gauss-Legendre con $n$ nodi e di Clenshaw-Curtis con $n + 1$ punti per $\int_{-1}^{1} \frac{dx}{1 + 16x^{2}} = \frac{1}{2} \arctan 4$.

1. Estendi la tabella a $n = 64$ e $128$.
2. I poli di $f$ sono in $\pm i/4$. Trova il parametro $\rho$ dell'ellisse di Bernstein che li contiene, e confronta il decadimento di entrambi gli errori con $\rho^{-2n}$ e $\rho^{-n}$.
:::

## Approfondimenti

- Un amico dice: «La regola di Simpson è esatta per i polinomi di terzo grado, e Gauss con due nodi è anch'essa esatta per i polinomi di terzo grado, quindi si equivalgono.» Che cosa risponderesti?
- Perché un programma adattivo che dà risultati corretti su ogni integrale di prova non offre comunque alcuna garanzia? Che cosa ti farebbe fidare del suo risultato?
- Le differenze finite perdono metà delle cifre, mentre il passo complesso non ne perde nessuna. Perché il passo complesso non è usato ovunque?
- Piccolo progetto: scrivi un programma adattivo di Gauss-Kronrod con la coppia di 7 e 15 nodi e una lista globale di intervalli, prendendo i nodi e i pesi da una tabella pubblicata. Confrontalo con metodo di Simpson adattivo sui cinque integrali del test Go e sul picco della @fig:qdr-spike-miss.
