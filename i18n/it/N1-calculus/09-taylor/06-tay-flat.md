---
title: Quando il resto non tende a zero
source: content/N1-calculus/09-taylor/06-tay-flat.md
source_hash: "57f6f45e"
translator: agent
reviewed_by: ""
---

Supponiamo che $f$ abbia derivate di ogni ordine in $a$. I polinomi di Taylor $T_n(x)$ sono allora le somme parziali della serie
$$ \sum_{k=0}^{\infty} \frac{f^{(k)}(a)}{k!} (x - a)^k , $$
la serie di Taylor di $f$ in $a$. Il Capitolo 15 studia queste serie di potenze. Qui ci basta un fatto: la serie converge a $f(x)$ esattamente quando $R_n(x) \to 0$ per $n \to \infty$, poiché $f(x) - T_n(x) = R_n(x)$.

Per $\exp$, $\sin$ e $\cos$ in 0 il resto tende a 0 per ogni numero reale $x$, per l'@ex:tay-exp-remainder. Per $1/(1 - x)$ in 0 tende a 0 per $|x| < 1$, e la serie diverge per $|x| \ge 1$, per l'@ex:tay-polynomials. In entrambi i casi la serie dà la funzione dove converge. L'esempio successivo mostra che non è sempre così.

::: lemma lem:tay-exp-small (L'esponenziale vince ogni potenza)
Per ogni $m \ge 0$ e ogni $x \ne 0$ reale,
$$ \exp(-1/x^2) < m!\, x^{2m} . $$
:::

::: proof
Per l'@ex:tay-exp-remainder, $\exp(s) > s^m/m!$ per ogni $s > 0$. Poniamo $s = 1/x^2$. Allora $\exp(1/x^2) > 1/(m!\, x^{2m})$, e passiamo ai reciproci.
:::

::: lean lem:tay-exp-small
:::

Quindi $|x|^{-j} \exp(-1/x^2) < m!\, |x|^{2m - j}$, e per $2m > j$ il membro di destra tende a 0 per $x \to 0$. Una potenza negativa di $|x|$ non impedisce a $\exp(-1/x^2)$ di tendere a 0.

::: example ex:tay-flat (Una funzione liscia con tutte le derivate nulle in 0)
Sia $f(x) = \exp(-1/x^2)$ per $x \ne 0$, e $f(0) = 0$. La @fig:tay-flat-function mostra il grafico. Mostriamo che $f$ ha derivate di ogni ordine su $\mathbb{R}$, e che $f^{(k)}(0) = 0$ per ogni $k$.

Per $x \ne 0$ la regola della catena dà $f'(x) = 2x^{-3} \exp(-1/x^2)$. Per induzione, per $x \ne 0$,
$$ f^{(k)}(x) = p_k(1/x) \exp(-1/x^2) , $$
con polinomi $p_k$ tali che $p_0 = 1$ e $p_{k+1}(u) = 2u^3 p_k(u) - u^2 p_k'(u)$. Il passo induttivo usa la regola del prodotto e la regola della catena, con la derivata $-1/x^2$ di $1/x$.

In 0 usiamo di nuovo l'induzione. Sia $f^{(k)}(0) = 0$. Allora
$$ \frac{f^{(k)}(x) - f^{(k)}(0)}{x} = \frac{1}{x}\, p_k(1/x) \exp(-1/x^2) . $$
Il membro di destra è una somma di multipli costanti di $x^{-j} \exp(-1/x^2)$, e ciascuno tende a 0 per il @lem:tay-exp-small. Quindi $f^{(k+1)}(0) = 0$.

Quindi tutti i polinomi di Taylor di $f$ in 0 sono nulli, e la serie di Taylor di $f$ in 0 converge a 0 per ogni $x$. Però $f(x) > 0$ per $x \ne 0$. Il resto $R_n(x) = f(x)$ non tende a 0 per nessun $x \ne 0$.
:::

::: figure fig:tay-flat-function {fig=n1-flat-function width=0.9}
(a) Il grafico di $\exp(-1/x^2)$ su $[-4, 4]$. Tende a 1 per $|x| \to \infty$. (b) Lo stesso grafico su $[-0.6, 0.6]$. Intorno a 0 è più piatto di ogni potenza $x^{2m}$ e tutte le sue derivate in 0 valgono 0.
:::

La funzione dell'@ex:tay-flat è regolare, ma i suoi valori vicino a 0 non sono determinati dalle sue derivate in 0. Aggiungi $f$ a $\exp$: la somma ha la stessa serie di Taylor di $\exp$ in 0, ma è una funzione diversa. Quindi il teorema di Taylor è un enunciato su $T_n$ e $R_n$ per un singolo $n$ alla volta. Se la serie converge a $f$ dipende dalla grandezza di $f^{(n+1)}$, come nel @cor:tay-bound, e non solo dalla sua esistenza.

Funzioni come $\exp(-1/x^2)$ servono a qualcosa. Con esse si costruiscono funzioni lisce che valgono 0 fuori da un intervallo e sono positive al suo interno, come nell'@exr:tay-bump. Queste funzioni «a campana» sono uno strumento fondamentale dell'analisi e della geometria. Inoltre le derivate in un punto di una funzione liscia possono essere una qualsiasi successione di numeri reali, come nell'@exr:tay-borel.

::: check chk:tay-flat
1. Calcola $p_1$ e $p_2$ nell'@ex:tay-flat.
2. In $x = 1$ la funzione $g(x) = \exp(-1/x^2) + \exp(x)$ è uguale alla somma della sua serie di Taylor in 0?
3. Perché il @cor:tay-bound non dà $R_n(x) \to 0$ per la funzione dell'@ex:tay-flat?
:::
