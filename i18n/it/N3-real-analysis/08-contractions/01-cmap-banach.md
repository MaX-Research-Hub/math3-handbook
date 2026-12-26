---
title: Contrazioni e teorema del punto fisso
source: content/N3-real-analysis/08-contractions/01-cmap-banach.md
source_hash: "df5fca65"
translator: agent
reviewed_by: ""
---

Un [punto fisso]{.idx} di un'applicazione $f \colon X \to X$ è un punto $p$ tale che $f(p) = p$. In N1 una contrazione è un'applicazione di un intervallo in sé che riduce tutte le distanze di un fattore $L < 1$ (@def:contraction). La definizione usa solo la distanza, quindi ha senso in ogni spazio metrico.

::: definition def:cmap-contraction (Contrazione)
Sia $(X, d)$ uno spazio metrico. Un'applicazione $f \colon X \to X$ è una **contrazione**, o applicazione contraente, quando esiste un numero $L$ con $0 \le L < 1$ tale che
$$ d(f(x), f(y)) \le L \, d(x, y) \qquad \text{per ogni } x, y \in X . $$ {#eq:cmap-contraction}
Un numero $L$ di questo tipo è una costante di contrazione di $f$.
:::

::: lean def:cmap-contraction
:::

Una contrazione è un'applicazione lipschitziana con costante minore di $1$ (@def:mcont-lipschitz), quindi è continua. Nella @fig:cmap-shrinking-images le immagini di un disco tramite una contrazione del piano si restringono e convergono a un punto.

::: figure fig:cmap-shrinking-images {fig=n3-cmap-shrinking-images width=0.55}
Un disco $D$ e le sue immagini $f(D), \dots, f^5(D)$ tramite l'applicazione $f$ che ruota il piano di $40^\circ$ attorno all'origine, lo riduce del fattore $0.6$ e poi lo trasla secondo il vettore $(1, 0.4)$. I raggi si riducono del fattore $0.6$ a ogni passo e i dischi convergono al punto fisso $p$ di $f$.
:::

Scriviamo $f^n$ per la composizione di $n$ copie di $f$, con $f^0$ l'identità. Per un punto $x_0$, la successione $x_n = f^n(x_0)$ è la successione delle iterate di $x_0$, e $x_{n+1} = f(x_n)$.

::: theorem thm:cmap-banach (Teorema del punto fisso di Banach)
Sia $(X, d)$ uno spazio metrico completo non vuoto e sia $f \colon X \to X$ una contrazione con costante $L$. Allora:

1. $f$ ha esattamente un punto fisso $p$;
2. per ogni $x_0 \in X$ le iterate $x_n = f^n(x_0)$ convergono a $p$;
3. per ogni $n$ vale la stima a priori
$$ d(x_n, p) \le \frac{L^n}{1 - L} \, d(x_0, x_1) . $$ {#eq:cmap-apriori}
:::

::: proof
Per $n \ge 1$, l'@eq:cmap-contraction dà $d(x_n, x_{n+1}) = d(f(x_{n-1}), f(x_n)) \le L \, d(x_{n-1}, x_n)$. Per induzione, $d(x_n, x_{n+1}) \le L^n d(x_0, x_1)$. Per la @prop:cmpl-geometric-steps con $C = d(x_0, x_1)$ e $r = L$, la successione $(x_n)$ è una successione di Cauchy, e $d(x_n, x_m) \le L^n d(x_0, x_1)/(1 - L)$ per $m > n$. Lo spazio $X$ è completo, quindi $x_n$ ha un limite $p$.

L'applicazione $f$ è continua, quindi $f(x_n) \to f(p)$. Ma $f(x_n) = x_{n+1} \to p$, e una successione ha al più un limite (@prop:mtop-limit-unique). Dunque $f(p) = p$. Se $q$ fosse un secondo punto fisso, allora $d(p, q) = d(f(p), f(q)) \le L \, d(p, q)$. Poiché $L < 1$, ciò implica $d(p, q) = 0$, quindi $q = p$. Questo dimostra i punti 1 e 2. Per il punto 3, facciamo tendere $m$ a $\infty$ nella stima per $d(x_n, x_m)$, usando la continuità della distanza.
:::

::: lean thm:cmap-banach
:::

La stima a priori dice in anticipo quanti passi servono per raggiungere una data precisione. Una seconda stima usa l'ultimo passo dell'iterazione ed è spesso molto più precisa.

::: proposition prop:cmap-a-posteriori (La stima a posteriori)
Siano $f$, $L$ e $p$ come nel @thm:cmap-banach. Allora per ogni $x \in X$
$$ d(x, p) \le \frac{d(x, f(x))}{1 - L} , $$ {#eq:cmap-distance-bound}
e le iterate soddisfano $d(x_n, p) \le \dfrac{L}{1 - L} \, d(x_{n-1}, x_n)$ per $n \ge 1$.
:::

::: proof
Per la disuguaglianza triangolare, $d(x, p) \le d(x, f(x)) + d(f(x), f(p)) \le d(x, f(x)) + L \, d(x, p)$. Portiamo l'ultimo termine a sinistra e dividiamo per $1 - L$. Per la seconda stima, $d(x_n, p) = d(f(x_{n-1}), f(p)) \le L \, d(x_{n-1}, p)$, e l'@eq:cmap-distance-bound con $x = x_{n-1}$ dà $d(x_{n-1}, p) \le d(x_{n-1}, x_n)/(1 - L)$.
:::

::: lean prop:cmap-a-posteriori
:::

Per l'@eq:cmap-distance-bound, un punto che $f$ sposta poco è vicino al punto fisso, quindi $d(x, f(x))$ permette di controllare qualunque soluzione approssimata, comunque sia stata trovata.

## Il caso dell'intervallo

Un intervallo chiuso $I$ di $\mathbb{R}$ è un insieme chiuso dello spazio completo $\mathbb{R}$, quindi è completo per il @thm:cmpl-closed-subspace. Con $X = I$, il @thm:cmap-banach e la @prop:cmap-a-posteriori danno di nuovo il @thm:contraction-fixed-point di N1. N1 ha trovato costanti di contrazione tramite derivate: se $g$ manda $I$ in se stesso e $|g'| \le L < 1$ su $I$, allora $g$ è una contrazione con costante $L$ (@prop:num-derivative-contraction).

Per $g = \cos$ su $[0, 1]$, i valori appartengono a $[\cos 1, 1] \subseteq [0, 1]$, e $|g'| = |\sin| \le \sin 1 \approx 0.8415$. La @fig:cmap-opening mostra le iterate da $x_0 = 0$, e l'@exr:cmap-cosine confronta per esse le due stime.

Lo stesso metodo funziona nel piano, con la norma del massimo $|(x, y)|_\infty = \max(|x|, |y|)$ e la distanza che essa induce.

::: example ex:cmap-plane-system (Un sistema di due equazioni)
Consideriamo il sistema
$$ x = \tfrac13 \sin(x + y) , \qquad y = \tfrac13 \cos(x - y) . $$
Sia $f(x, y) = \big( \tfrac13 \sin(x + y), \tfrac13 \cos(x - y) \big)$ su $\mathbb{R}^2$. Il seno e il coseno sono funzioni lipschitziane con costante $1$, quindi
$$ \tfrac13 |\sin(x + y) - \sin(x' + y')| \le \tfrac13 \big( |x - x'| + |y - y'| \big) \le \tfrac23 \, |(x, y) - (x', y')|_\infty , $$
e la stessa stima vale per la seconda coordinata. Dunque $f$ è una contrazione dello spazio completo $(\mathbb{R}^2, d_\infty)$ con $L = \tfrac23$, e il sistema ha esattamente una soluzione. Da $(0, 0)$ la prima iterata è $(0, \tfrac13)$, quindi la stima a priori richiede $(\tfrac23)^n \le 10^{-6}$ per un errore inferiore a $10^{-6}$, cioè $n \ge 35$. La stima a posteriori $2 \, d_\infty(x_{n-1}, x_n)$ scende sotto $10^{-6}$ per $n = 14$. La soluzione è $(0.154873, 0.328331)$, con sei cifre decimali.
:::

## Le due condizioni

Entrambe le condizioni del @thm:cmap-banach sono necessarie. L'applicazione $f(x) = x/2$ sullo spazio $(0, 1]$ è una contrazione con $L = \tfrac12$, ma non ha punto fisso, poiché le sue iterate convergono a $0$, che sta fuori dallo spazio. Lo spazio non è completo.

Il fattore $L < 1$ deve essere lo stesso per tutte le coppie di punti. Non basta che $f$ riduca ogni distanza.

::: example ex:cmap-no-fixed-point (Un'applicazione che riduce le distanze e non ha punto fisso)
Sia $f(x) = \sqrt{x^2 + 1}$ su $\mathbb{R}$. La sua derivata $x/\sqrt{x^2 + 1}$ ha modulo minore di $1$, quindi per il teorema di Lagrange si ha $|f(x) - f(y)| < |x - y|$ per $x \ne y$. Ma $f(x) > |x| \ge x$ per ogni $x$, quindi $f$ non ha punto fisso. Il rapporto $|f(x) - f(y)|/|x - y|$ tende a $1$ quando $x$ e $y$ tendono a $\infty$, quindi nessuna costante $L < 1$ funziona.
:::

La @sec:cmap-beyond mostra che su uno spazio compatto la condizione più debole $d(f(x), f(y)) < d(x, y)$ è sufficiente.

::: check chk:cmap-banach
1. La funzione $f(x) = x/2 + 1$ è una contrazione di $\mathbb{R}$? Trova il suo punto fisso e $f^n(0)$.
2. La funzione $f(x) = x^2$ è una contrazione di $[0, \tfrac13]$? E di $[0, 1]$?
3. Una contrazione con $L = \tfrac12$ sposta il punto $x$ di $d(x, f(x)) = 10^{-3}$. Stima la distanza da $x$ al punto fisso.
:::
