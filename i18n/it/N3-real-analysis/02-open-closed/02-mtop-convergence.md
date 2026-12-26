---
title: Successioni convergenti
source: content/N3-real-analysis/02-open-closed/02-mtop-convergence.md
source_hash: "bdd2d6dc"
translator: agent
reviewed_by: ""
---

Una successione in $X$ è un elenco $x_1, x_2, x_3, \dots$ di punti di $X$, scritta $(x_n)$. N1 ha definito il limite di una successione di numeri con la distanza $|a_n - L|$ (@def:sequence-limit). La stessa definizione funziona con la distanza di $X$.

::: definition def:mtop-limit (Limite di una successione)
Una successione $(x_n)$ in $X$ converge a $x \in X$ quando $d(x_n, x) \to 0$: per ogni $\varepsilon > 0$ esiste un $N$ tale che $d(x_n, x) < \varepsilon$ per ogni $n \ge N$. Il punto $x$ è allora il **limite** della successione, e scriviamo $x_n \to x$ oppure $\lim_{n \to \infty} x_n = x$.
:::

::: lean def:mtop-limit
:::

A parole, ogni palla $B(x, \varepsilon)$ contiene tutti i termini $x_n$ da un certo indice in poi. Poiché ogni insieme aperto che contiene $x$ contiene una palla intorno a $x$, una forma equivalente è: ogni insieme aperto che contiene $x$ contiene $x_n$ per ogni $n$ abbastanza grandi. Questa forma usa solo gli insiemi aperti e nessun numero, e il Capitolo 5 e G1 si basano su di essa.

::: proposition prop:mtop-limit-unique (Il limite è unico)
Una successione in uno spazio metrico ha al più un limite. Una successione convergente è limitata.
:::

::: proof
Sia $x_n \to x$ e $x_n \to y$. Per ogni $n$, $d(x, y) \le d(x, x_n) + d(x_n, y)$, e il secondo membro tende a 0. Quindi $d(x, y) \le \varepsilon$ per ogni $\varepsilon > 0$, da cui $d(x, y) = 0$ e $x = y$. Se $x_n \to x$, esiste un $N$ tale che $d(x_n, x) < 1$ per $n \ge N$. I finiti termini precedenti a $x_N$ sono a distanza finita da $x$, quindi tutti i termini appartengono a una palla $B(x, R)$ con $R = 1 + \max_{n < N} d(x_n, x)$.
:::

::: lean prop:mtop-limit-unique
:::

La dimostrazione dell'unicità usa la positività: $d(x, y) = 0$ solo per $x = y$. Una funzione che soddisfa le altre due regole ma ha $d(x, y) = 0$ per qualche $x \ne y$ permette a una successione di avere due limiti.

## Convergenza negli esempi

::: example ex:mtop-convergence (Convergenza negli spazi del Capitolo 1)
1. In $\mathbb{R}^m$ con $d_\infty$, una successione converge esattamente quando converge ogni coordinata, poiché $|x_{n,k} - x_k| \le d_\infty(x_n, x)$ per ogni coordinata $k$, e $d_\infty(x_n, x)$ è il massimo di $m$ numeri così definiti. Per l'@eq:ms-plane-comparison e la sua forma per $\mathbb{R}^m$, le metriche $d_1$ e $d_2$ danno le stesse successioni convergenti.
2. Nella metrica discreta, $x_n \to x$ esattamente quando $x_n = x$ per ogni $n$ abbastanza grandi: la palla $B(x, \tfrac12)$ è $\{x\}$.
3. In $\mathbb{Q}$ con la distanza 2-adica, $2^n \to 0$, poiché $|2^n|_2 = 2^{-n}$. Sulla retta la stessa successione non ha limite.
4. In $B(X)$ con la distanza uniforme, $f_n \to f$ è la convergenza uniforme su $X$. Le funzioni $x^n$ convergono a $0$ in $B([0, \tfrac12])$, poiché $d_\infty(x^n, 0) = 2^{-n}$.
:::

In $\ell^\infty$, come in $\mathbb{R}^m$, una successione convergente converge in ogni coordinata. Scriviamo $x_n = (x_{n,1}, x_{n,2}, \dots)$ per i termini di una successione in $\ell^\infty$. Se $x_n \to x$, allora $|x_{n,k} - x_k| \le d_\infty(x_n, x)$ per ogni $k$, quindi $x_{n,k} \to x_k$ per ogni $k$. Il viceversa non vale. Sia $e^{(n)}$ la successione con un 1 in posizione $n$ e 0 altrove, come nell'@ex:ms-sequence-spaces. Ogni coordinata di $e^{(n)}$ è 0 per $n$ maggiore della sua posizione, quindi le coordinate convergono a quelle di $0$. Ma $d_\infty(e^{(n)}, 0) = 1$ per ogni $n$, e $e^{(n)}$ non converge a $0$. Non ha affatto un limite: un limite avrebbe le coordinate di $0$, quindi sarebbe $0$. La stessa successione mostra lo stesso fatto in $\ell^1$ e $\ell^2$. Con infinite coordinate, la convergenza di ogni coordinata è una condizione più debole della convergenza nella metrica.

## Sottosuccessioni

Una sottosuccessione di $(x_n)$ è una successione $(x_{n_k})$ con $n_1 < n_2 < n_3 < \cdots$ (@def:subsequence). Come in N1, se $x_n \to x$ allora ogni sottosuccessione converge a $x$, poiché $n_k \ge k$. Una successione con due sottosuccessioni che convergono a punti diversi non ha limite. In $\mathbb{R}$, il teorema di Bolzano-Weierstrass garantisce a ogni successione limitata una sottosuccessione convergente (@thm:bolzano-weierstrass). In uno spazio metrico ciò può non valere: $e^{(n)}$ è limitata in $\ell^\infty$, e poiché $d_\infty(e^{(m)}, e^{(n)}) = 1$ per $m \ne n$, nessuna sua sottosuccessione converge. Il Capitolo 4 studia gli spazi in cui ogni successione ha una sottosuccessione convergente.

::: check chk:mtop-convergence
1. Nel piano con $d_1$, trova il limite di $x_n = (1/n, \, 2 - 1/n^2)$ e un $N$ tale che $d_1(x_n, (0, 2)) < 0.01$ per $n \ge N$.
2. In $\ell^\infty$, la successione $x_n = (1/n, 1/n, 1/n, \dots)$ converge? E $y_n = (1/n, 1/(2n), 1/(3n), \dots)$?
3. In $\mathbb{Q}$ con la distanza 3-adica, trova il limite di $1 + 3 + 9 + \dots + 3^{n-1}$.
:::
