---
title: Prodotti di serie
source: content/N1-calculus/04-series/07-series-cauchy-product.md
source_hash: "1e40fc88"
translator: agent
reviewed_by: ""
---

Due somme finite si moltiplicano secondo la regola «ogni termine con ogni termine». Per due serie dobbiamo anche decidere l'ordine in cui sommare gli infiniti prodotti. I polinomi suggeriscono un ordine. Moltiplica $1 + x + x^2 + \cdots$ per sé stessa e raccogli le potenze di $x$:
$$ (1 + x + x^2 + \cdots)(1 + x + x^2 + \cdots) = 1 + 2x + 3x^2 + 4x^3 + \cdots , $$
perché $x^n$ nasce come $x^k \cdot x^{n-k}$ per $k = 0, 1, \dots, n$, cioè in $n + 1$ modi. Per $|x| < 1$ il membro di sinistra è $1/(1 - x)^2$ per la @prop:ser-geometric. Se il prodotto delle serie è la serie dei prodotti raccolti, allora
$$ \sum_{n=0}^\infty (n + 1) x^n = \frac{1}{(1 - x)^2} \quad\text{per } |x| < 1 . $$
Per $x = \tfrac12$ ciò dice $1 + \tfrac22 + \tfrac34 + \tfrac48 + \cdots = 4$, e le somme parziali $1, 2, 2.75, 3.25, 3.5625, \dots$ si avvicinano effettivamente a 4. Questa sezione dimostra che la regola è corretta quando entrambe le serie convergono assolutamente.

::: definition def:cauchy-product (Prodotto di Cauchy)
Il **prodotto di Cauchy** delle serie $\sum_{n=0}^\infty a_n$ e $\sum_{n=0}^\infty b_n$ è la serie $\sum_{n=0}^\infty c_n$ con
$$ c_n = \sum_{k=0}^{n} a_k b_{n-k} = a_0 b_n + a_1 b_{n-1} + \dots + a_n b_0 . $$
:::

Le serie qui partono da $n = 0$, come per le serie di potenze. La @fig:ser-cauchy-grid mostra i prodotti $a_i b_j$ come punti di una griglia. Il termine $c_n$ raccoglie i punti sulla diagonale $i + j = n$, e la somma parziale $c_0 + \dots + c_N$ raccoglie il triangolo $i + j \le N$.

::: figure fig:ser-cauchy-grid {fig=n1-cauchy-product-grid width=0.5}
Il punto $(i, j)$ rappresenta il prodotto $a_i b_j$. Il termine $c_n$ del prodotto di Cauchy è la somma lungo la diagonale $i + j = n$, che contiene $n + 1$ punti; sono disegnate le diagonali $c_0, \dots, c_4$.
:::

::: theorem thm:cauchy-product (Prodotto di Cauchy di serie assolutamente convergenti)
Siano $\sum_{n=0}^\infty a_n = A$ e $\sum_{n=0}^\infty b_n = B$ assolutamente convergenti. Allora il loro prodotto di Cauchy $\sum c_n$ converge assolutamente, e $\sum_{n=0}^\infty c_n = AB$.
:::

::: proof
Siano $A_N$, $B_N$ e $C_N$ le somme parziali fino all'indice $N$, e siano $\bar A = \sum |a_n|$ e $\bar B = \sum |b_n|$. Il prodotto $A_N B_N$ è la somma dei $a_i b_j$ sul quadrato $0 \le i, j \le N$, mentre $C_N$ è la somma sul triangolo $i + j \le N$. Quindi $A_N B_N - C_N$ è la somma sui punti del quadrato con $i + j > N$. In ciascuno di tali punti, $i > N/2$ oppure $j > N/2$. Quindi
$$ |A_N B_N - C_N| \le \Bigl(\sum_{i > N/2} |a_i|\Bigr) \bar B + \bar A \Bigl(\sum_{j > N/2} |b_j|\Bigr) . $$
Le due code tendono a 0 per $N \to \infty$ per la @prop:ser-tail. Poiché $A_N B_N \to AB$ per il @thm:limit-algebra, anche $C_N \to AB$.

Quanto alla convergenza assoluta, $|c_n| \le \sum_{k=0}^n |a_k| |b_{n-k}|$, quindi $\sum_{n=0}^N |c_n|$ è al massimo la somma degli $|a_i||b_j|$ sul triangolo, che è al massimo $\bar A \bar B$. Per la @prop:ser-nonneg-bounded la serie $\sum |c_n|$ converge.
:::

::: lean thm:cauchy-product
:::

::: example ex:ser-cauchy-geometric (Due serie geometriche)
Per $|x| < 1$ e $|y| < 1$, il prodotto di Cauchy di $\sum x^n$ e $\sum y^n$ ha termini $c_n = \sum_{k=0}^n x^k y^{n-k}$. Entrambe le serie convergono assolutamente, quindi $\sum c_n = \frac{1}{(1 - x)(1 - y)}$. Con $y = x$ si ottiene la serie $\sum (n + 1)x^n$ dell'inizio della sezione, ora dimostrata.
:::

::: example ex:ser-cauchy-exp (La serie esponenziale)
Sia $E(x) = \sum_{n=0}^\infty \frac{x^n}{n!}$, che converge assolutamente per ogni $x$ reale per il criterio del rapporto. Il prodotto di Cauchy di $E(x)$ ed $E(y)$ ha termini
$$ c_n = \sum_{k=0}^n \frac{x^k}{k!} \frac{y^{n-k}}{(n - k)!} = \frac{1}{n!} \sum_{k=0}^n \binom{n}{k} x^k y^{n-k} = \frac{(x + y)^n}{n!} $$
per il teorema del binomio. Quindi $E(x)E(y) = E(x + y)$. Nel Capitolo 16 la funzione $E$ è la funzione esponenziale, $E(x) = e^x$, e questa identità è la regola $e^x e^y = e^{x+y}$.
:::

::: example ex:ser-cauchy-fails (Un prodotto che diverge)
Sia $a_n = b_n = \frac{(-1)^n}{\sqrt{n + 1}}$. La serie $\sum a_n$ converge per il @thm:alternating-series-test, ma solo condizionalmente. Il suo prodotto di Cauchy con sé stessa ha termini
$$ c_n = (-1)^n \sum_{k=0}^n \frac{1}{\sqrt{(k + 1)(n - k + 1)}} . $$
I due fattori $k + 1$ e $n - k + 1$ hanno somma $n + 2$, quindi il loro prodotto è al massimo $\bigl(\frac{n + 2}{2}\bigr)^2$. Perciò ciascuna delle $n + 1$ frazioni è almeno $\frac{2}{n + 2}$, e $|c_n| \ge \frac{2(n + 1)}{n + 2} \ge 1$. I termini non tendono a 0, e il prodotto diverge. Non si può rinunciare alla convergenza assoluta per tutte e due le serie.
:::

::: remark rem:ser-mertens
Franz Mertens dimostrò nel 1875 che basta che una delle due serie converga assolutamente e l'altra converga: allora il prodotto di Cauchy converge ad $AB$ [@mertens1875]. Il prodotto può allora convergere solo condizionalmente. L'@exr:ser-mertens-check chiede di verificare un caso.
:::

::: pitfall pit:ser-product-termwise
Il prodotto di due serie non è la serie dei prodotti $a_n b_n$. Per $\sum \frac{1}{2^n} = 2$ (a partire da $n = 0$), la serie $\sum \frac{1}{2^n}\cdot\frac{1}{2^n} = \sum \frac{1}{4^n}$ ha somma $\tfrac43$, non $4$. Il prodotto di due somme deve contenere tutti i prodotti $a_i b_j$, non solo quelli con $i = j$.
:::

::: check chk:ser-cauchy-product
1. Scrivi $c_0, c_1, c_2, c_3$ per il prodotto di Cauchy di $\sum a_n$ e $\sum b_n$.
2. Trova il prodotto di Cauchy di $\sum_{n=0}^\infty x^n$ e $\sum_{n=0}^\infty (-x)^n$ per $|x| < 1$, e confrontalo con $\frac{1}{1 - x^2}$.
3. Quali prodotti $a_i b_j$ stanno nel quadrato $i, j \le 4$ ma non nel triangolo $i + j \le 4$? Quanti sono?
:::
