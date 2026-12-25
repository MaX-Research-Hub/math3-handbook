---
title: Una funzione continua senza derivata
source: content/N1-calculus/14-function-series/06-fs-nowhere-differentiable.md
source_hash: "283f5fc4"
translator: agent
reviewed_by: ""
---

La funzione $|x|$ è continua e non ha derivata in 0. Aggiungendo copie traslate, come in $|x| + |x - 1| + |x - 2|$, si ottengono più angoli, ma in numero finito. Fino a metà del XIX secolo molti matematici credevano che una funzione continua avesse una derivata nella maggior parte dei punti. Weierstrass diede un controesempio nel 1872: la somma di una serie di onde del coseno, a ogni passo più fitte e più basse. La @fig:fs-weierstrass-function mostra le somme parziali.

::: figure fig:fs-weierstrass-function {fig=n1-weierstrass-function width=1}
Somme parziali della funzione di Weierstrass $W(x) = \sum_{k \ge 0} 2^{-k} \cos(3^k \pi x)$ su $[0, 2]$. (a) Le somme dei primi 1 (tratteggiato), 2 (tratteggiato) e 3 (continuo) termini. Ogni nuovo termine aggiunge onde tre volte più fitte e alte la metà. (b) La somma dei primi 6 termini. I termini rimanenti danno in tutto al massimo $2^{-6} + 2^{-7} + \cdots = 2^{-5}$, quindi questo grafico è entro $0.032$ dal grafico di $W$.
:::

Il criterio M con $M_k = 2^{-k}$ mostra subito che $W$ è continua. La dimostrazione che non ha derivata è più difficile (@exr:fs-weierstrass-nowhere). Dimostriamo lo stesso risultato per una funzione costruita con un dente di sega al posto del coseno: lì le pendenze si contano facilmente. Sia $s(x)$ la distanza di $x$ dall'intero più vicino. Allora $s(x) = x$ su $[0, \tfrac12]$, $s(x) = 1 - x$ su $[\tfrac12, 1]$, e $s(x + 1) = s(x)$. Su ogni intervallo $[\tfrac m2, \tfrac{m+1}2]$ con $m$ intero, $s$ è lineare con pendenza $1$ o $-1$.

::: definition def:fs-takagi (Funzione di Takagi)
La **funzione di Takagi** è
$$ T(x) = \sum_{k=0}^\infty \frac{s(2^k x)}{2^k} , \qquad x \in \mathbb{R} . $$ {#eq:fs-takagi}
:::

I termini soddisfano $0 \le s(2^k x)/2^k \le 2^{-k-1}$, e $\sum_{k \ge 0} 2^{-k-1} = 1$, quindi la serie converge in ogni $x$ e $0 \le T(x) \le 1$. Ogni termine è continuo, poiché $|s(x) - s(y)| \le |x - y|$: per ogni intero $m$, $|x - m| \le |x - y| + |y - m|$, quindi $s(x) \le |x - y| + s(y)$, e analogamente con $x$ e $y$ scambiati. Per il @cor:fs-termwise, $T$ è continua su ogni $[a, b]$, quindi su $\mathbb{R}$. Il suo grafico è nella @fig:fs-blancmange.

::: example ex:fs-takagi-values (Valori della funzione di Takagi)
1. $T(0) = 0$, e $T(x + 1) = T(x)$, poiché $2^k$ è un intero.
2. $T(\tfrac12) = s(\tfrac12) = \tfrac12$, poiché $2^k \cdot \tfrac12$ è un intero per $k \ge 1$. Allo stesso modo $T(\tfrac14) = s(\tfrac14) + \tfrac12 s(\tfrac12) = \tfrac14 + \tfrac14 = \tfrac12$.
3. $T(\tfrac13) = \tfrac23$. Per ogni $k$, il numero $2^k$ dà resto 1 o 2 nella divisione per 3, quindi $s(2^k/3) = \tfrac13$, e $T(\tfrac13) = \tfrac13 \sum_{k \ge 0} 2^{-k} = \tfrac23$. Questo è il valore massimo di $T$ [@allaart2012].
:::

::: figure fig:fs-blancmange {fig=n1-blancmange width=1}
Funzione di Takagi. (a) Le somme $T_1$, $T_2$ e $T_3$ dei primi 1, 2 e 3 termini dell'@eq:fs-takagi (tratteggiata, punteggiata, a tratto e punto) e $T$ (continua). Ogni somma parziale è una spezzata; gli angoli non finiscono mai. (b) $T$ su $[\tfrac14, \tfrac12]$. Lì $T(\tfrac14 + \tfrac t4) = \tfrac12 + \tfrac14 T(t)$ per $t \in [0, 1]$, quindi la finestra contiene una copia dell'intero grafico, alta un quarto, sulla linea tratteggiata all'altezza $\tfrac12$.
:::

Per mostrare che $T$ non ha derivata, confrontiamo le pendenze delle corde. Una corda di una funzione derivabile con gli estremi dalle due parti di $x$ ha una pendenza vicina a $f'(x)$.

::: lemma lem:fs-straddle (Corde a cavallo di un punto)
Sia $f$ derivabile in $x$, e siano $u_n \le x \le v_n$ con $u_n < v_n$ e $v_n - u_n \to 0$. Allora
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} \to f'(x) . $$
:::

::: proof
Per $y \ne x$ poniamo $r(y) = \dfrac{f(y) - f(x)}{y - x} - f'(x)$ e $r(x) = 0$. Per la @def:derivative, $r(y) \to 0$ per $y \to x$, e $f(y) = f(x) + f'(x)(y - x) + r(y)(y - x)$ per ogni $y$. Sottraiamo l'uguaglianza in $y = u_n$ da quella in $y = v_n$ e dividiamo per $v_n - u_n$:
$$ \frac{f(v_n) - f(u_n)}{v_n - u_n} - f'(x) = r(v_n)\frac{v_n - x}{v_n - u_n} + r(u_n)\frac{x - u_n}{v_n - u_n} . $$
Entrambe le frazioni stanno in $[0, 1]$, quindi il valore assoluto del membro di destra è al massimo $|r(v_n)| + |r(u_n)|$. Poiché $|v_n - x| \le v_n - u_n$ e $|x - u_n| \le v_n - u_n$, sia $u_n$ sia $v_n$ tendono a $x$, quindi $r(u_n) \to 0$ e $r(v_n) \to 0$ per il @cor:cont-sequential.
:::

::: lean lem:fs-straddle
:::

::: theorem thm:fs-takagi-nowhere (La funzione di Takagi non ha derivata)
La funzione di Takagi $T$ è continua su $\mathbb{R}$, e non è derivabile in nessun punto di $\mathbb{R}$.
:::

::: proof
La continuità è stata dimostrata sopra. Fissa $x \in \mathbb{R}$, e per $n \ge 1$ sia $j_n$ l'intero tale che $u_n = j_n/2^n \le x < (j_n + 1)/2^n = v_n$. Sia $D_n$ la pendenza di $T$ tra $u_n$ e $v_n$. Per l'@eq:fs-takagi,
$$ D_n = \frac{T(v_n) - T(u_n)}{2^{-n}} = \sum_{k=0}^\infty 2^{n-k} \big( s(2^k v_n) - s(2^k u_n) \big) . $$
Per $k \ge n$ i numeri $2^k u_n$ e $2^k v_n$ sono interi, quindi il termine è 0. Per $k < n$ i punti $2^k u_n$ e $2^k v_n$ sono multipli consecutivi di $2^{k-n}$. Ogni semintero $\tfrac m2$ è un multiplo di $2^{k-n}$, poiché $n - k \ge 1$, quindi nessun semintero sta strettamente tra i due punti. Quindi $s$ è lineare sull'intervallo tra loro, con pendenza $\pm 1$, e $s(2^k v_n) - s(2^k u_n) = \pm 2^{k-n}$. Così
$$ D_n = \sum_{k=0}^{n-1} (\pm 1) , $$
una somma di $n$ termini, ciascuno $1$ o $-1$. Una tale somma è un intero pari quando $n$ è pari e un intero dispari quando $n$ è dispari. Quindi $D_{n+1} - D_n$ è un intero dispari, e $|D_{n+1} - D_n| \ge 1$ per ogni $n$. La successione $(D_n)$ non è una successione di Cauchy, quindi non ha limite. Se $T$ avesse una derivata in $x$, il @lem:fs-straddle darebbe $D_n \to T'(x)$. Quindi $T$ non ha derivata in $x$.
:::

Per $x = \tfrac13$ le prime pendenze sono $D_1, \dots, D_6 = 1, 0, 1, 0, 1, 0$, e per $x = 0$ sono $D_n = n$. In entrambi i casi le corde vicine a $x$ non si stabilizzano su un'unica pendenza. Ogni finestra del grafico contiene una copia dell'intero grafico, come nella @fig:fs-blancmange (b), quindi gli angoli si ripetono a ogni scala.

::: pitfall pit:fs-chord-straddle
Il @lem:fs-straddle richiede corde con gli estremi dalle due parti di $x$. Per corde su un solo lato le pendenze possono non tendere a $f'(x)$. Sia $f(x) = x^2 \sin(1/x)$ per $x \ne 0$ e $f(0) = 0$, con $\sin$ dal Capitolo 16. Allora $|f(x)| \le x^2$ dà $f'(0) = 0$. Per $u_n = 1/(2\pi n + \pi/2)$ e $v_n = 1/(2\pi n - \pi/2)$, entrambi positivi, $f(u_n) = u_n^2$ e $f(v_n) = -v_n^2$, e le pendenze delle corde tendono a $-2/\pi$, non a 0 (@exr:fs-one-sided-chords). Quindi nella dimostrazione sopra i punti $u_n \le x < v_n$ devono stare a cavallo di $x$.
:::

::: check chk:fs-nowhere-differentiable
1. Calcola $T(\tfrac18)$ e $T(\tfrac34)$.
2. Calcola le pendenze $D_1$, $D_2$ e $D_3$ della dimostrazione per $x = 0$.
3. Perché il criterio M mostra che la funzione di Weierstrass $W$ della @fig:fs-weierstrass-function è continua?
:::
