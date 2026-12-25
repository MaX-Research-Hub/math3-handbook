---
title: Successioni di Cauchy
source: content/N1-calculus/03-completeness/04-cpl-cauchy.md
source_hash: "3c458956"
translator: agent
reviewed_by: ""
---

Per dimostrare $a_n \to L$ a partire dalla definizione, serve il numero $L$. Spesso non lo si ha. Le somme parziali di $\sum 1/k^2$ convergono, ma il loro limite $\pi^2/6$ fu trovato quando si sapeva già da un secolo che convergevano. L'idea di Cauchy è confrontare i termini tra loro invece che con un limite: una successione convergente ha termini che si avvicinano tra loro.

::: definition def:cauchy-sequence (Successione di Cauchy)
Una successione $(a_n)$ è una **successione di Cauchy** se per ogni $\varepsilon > 0$ esiste un $N$ tale che
$$ \lvert a_m - a_n \rvert < \varepsilon \quad \text{per ogni } m, n \ge N . $$
:::

A parole: da un certo indice in poi, due termini qualsiasi distano meno di $\varepsilon$. La definizione non menziona un limite. Parla solo dei termini, così si può verificare direttamente sulla successione che si ha. La @fig:cpl-cauchy-tail mostra la condizione per le somme parziali $s_n = 1 - \tfrac12 + \tfrac13 - \dots \pm \tfrac1n$ della serie armonica alternata.

::: figure fig:cpl-cauchy-tail {fig=n1-cauchy-tail width=1}
Le somme parziali $s_n$ di $1 - \tfrac12 + \tfrac13 - \tfrac14 + \dots$ per $n = 1, \dots, 30$. Con $\varepsilon = 1/10$ e $N = 10$, tutti i termini da $s_{10} \approx 0.6456$ in poi stanno tra $s_{10}$ e $s_{11} \approx 0.7365$, una fascia di altezza $1/11 < \varepsilon$. Quindi due termini qualsiasi della coda differiscono di meno di $\varepsilon$, e la figura non ha bisogno di un limite per mostrarlo.
:::

Nella figura le somme salgono e scendono con passi $\tfrac1{11}, \tfrac1{12}, \tfrac1{13}, \dots$, e ogni passo torna indietro su una parte del precedente. Questo mantiene la coda da $s_{10}$ in poi all'interno della fascia. Il Capitolo 4 dimostra questo fatto per tutte le serie alterne a termini decrescenti.

## Successioni di Cauchy e successioni convergenti

::: proposition prop:cpl-convergent-cauchy (Le successioni convergenti sono di Cauchy)
Ogni successione convergente è una successione di Cauchy.
:::

::: proof
Sia $a_n \to L$ e $\varepsilon > 0$. Prendiamo $N$ tale che $\lvert a_n - L \rvert < \varepsilon/2$ per ogni $n \ge N$. Per $m, n \ge N$ la disuguaglianza triangolare (@thm:reals-triangle) dà
$$ \lvert a_m - a_n \rvert \le \lvert a_m - L \rvert + \lvert L - a_n \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
:::

::: lean prop:cpl-convergent-cauchy
:::

::: proposition prop:cpl-cauchy-bounded (Le successioni di Cauchy sono limitate)
Ogni successione di Cauchy è limitata.
:::

::: proof
Prendiamo $\varepsilon = 1$ nella definizione. Esiste un $N$ tale che $\lvert a_n - a_N \rvert < 1$ per ogni $n \ge N$, quindi $\lvert a_n \rvert < \lvert a_N \rvert + 1$ per questi $n$. Allora $\lvert a_n \rvert \le \max\{ \lvert a_1 \rvert, \dots, \lvert a_{N-1} \rvert, \lvert a_N \rvert + 1 \}$ per ogni $n$.
:::

Il viceversa della @prop:cpl-convergent-cauchy è il risultato principale di questa sezione. Richiede la completezza.

::: theorem thm:cauchy-criterion (Criterio di Cauchy)
Una successione di numeri reali converge se e solo se è una successione di Cauchy.
:::

::: proof
Una direzione è la @prop:cpl-convergent-cauchy. Per l'altra, sia $(a_n)$ una successione di Cauchy. È limitata per la @prop:cpl-cauchy-bounded, quindi per il @thm:bolzano-weierstrass ha una sottosuccessione con $a_{n_k} \to x$ per un opportuno $x$. Mostriamo che l'intera successione tende a $x$.

Sia $\varepsilon > 0$. Prendiamo $N$ tale che $\lvert a_m - a_n \rvert < \varepsilon/2$ per ogni $m, n \ge N$, e prendiamo $K$ tale che $\lvert a_{n_k} - x \rvert < \varepsilon/2$ per ogni $k \ge K$. Scegliamo un $k \ge \max\{K, N\}$; allora $n_k \ge k \ge N$ per l'@eq:cpl-nk-ge-k. Per ogni $n \ge N$,
$$ \lvert a_n - x \rvert \le \lvert a_n - a_{n_k} \rvert + \lvert a_{n_k} - x \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
:::

La dimostrazione mostra uno schema che ritorna spesso: una successione di Cauchy con una sottosuccessione convergente converge, e allo stesso limite. I termini della successione sono vicini ai termini della sottosuccessione, e questi sono vicini a $x$.

## Usare il criterio

::: example ex:cpl-squares-cauchy (Le somme di 1/k² formano una successione di Cauchy)
Sia $s_n = \sum_{k=1}^{n} 1/k^2$. Per $k \ge 2$ si ha $1/k^2 < 1/(k(k-1)) = 1/(k-1) - 1/k$. Quindi per $m > n$ la somma è telescopica:
$$ 0 < s_m - s_n = \sum_{k=n+1}^{m} \frac{1}{k^2} < \sum_{k=n+1}^{m} \Bigl( \frac{1}{k-1} - \frac{1}{k} \Bigr) = \frac{1}{n} - \frac{1}{m} < \frac{1}{n} . $$
Dato $\varepsilon > 0$, prendiamo $N > 1/\varepsilon$. Allora $\lvert s_m - s_n \rvert < 1/N < \varepsilon$ per $m > n \ge N$. Quindi $(s_n)$ è una successione di Cauchy e converge per il @thm:cauchy-criterion. La dimostrazione colloca il limite a meno di $1/n$ da $s_n$, senza conoscerlo.
:::

::: example ex:cpl-harmonic-not-cauchy (Le somme armoniche non sono di Cauchy)
Sia $h_n = 1 + \tfrac12 + \dots + \tfrac1n$. La somma $h_{2n} - h_n$ ha $n$ termini, ciascuno almeno $1/(2n)$, quindi
$$ h_{2n} - h_n = \frac{1}{n+1} + \frac{1}{n+2} + \dots + \frac{1}{2n} \ge n \cdot \frac{1}{2n} = \frac12 . $$
Per $\varepsilon = \tfrac12$ nessun $N$ funziona, poiché $m = 2N$ e $n = N$ danno $\lvert h_m - h_n \rvert \ge \tfrac12$. Quindi $(h_n)$ non è una successione di Cauchy e diverge. È crescente, quindi tende a $\infty$ per il @cor:cpl-monotone-infinity.
:::

::: pitfall pit:cpl-steps-to-zero (Passi piccoli non bastano)
La definizione confronta tutte le coppie $m, n \ge N$, non solo i termini vicini. Nell'@ex:cpl-harmonic-not-cauchy i passi $h_{n+1} - h_n = 1/(n+1)$ tendono a 0, ma la successione diverge. Lo stesso accade per $a_n = \sqrt{n}$, dove $a_{n+1} - a_n = 1/(\sqrt{n+1} + \sqrt{n}) \to 0$.
:::

I passi piccoli bastano quando diminuiscono in fretta. Il criterio successivo copre molte successioni definite per ricorsione.

::: proposition prop:cpl-geometric-steps (Passi geometrici danno una successione di Cauchy)
Se $C \ge 0$ e $0 \le r < 1$, e $\lvert a_{n+1} - a_n \rvert \le C r^n$ per ogni $n$, allora $(a_n)$ è una successione di Cauchy. Il suo limite $L$ soddisfa $\lvert a_n - L \rvert \le C r^n / (1 - r)$.
:::

::: proof
Per $m > n$, la disuguaglianza triangolare e la somma di una progressione geometrica danno
$$ \lvert a_m - a_n \rvert \le \sum_{k=n}^{m-1} \lvert a_{k+1} - a_k \rvert \le C (r^n + r^{n+1} + \dots + r^{m-1}) < \frac{C r^n}{1 - r} . $$
Poiché $r^n \to 0$ (@prop:geometric-sequence-limit), il membro di destra è minore di $\varepsilon$ per ogni $n \ge N$ con un opportuno $N$. Facendo $m \to \infty$ in $\lvert a_m - a_n \rvert \le C r^n / (1 - r)$ si ottiene la stima per $L$, con la @prop:limit-preserves-le.
:::

## Il criterio non vale nei razionali

La definizione di successione di Cauchy ha senso anche in $\mathbb{Q}$, poiché usa solo differenze e valori assoluti. La successione di Erone $2, \tfrac32, \tfrac{17}{12}, \tfrac{577}{408}, \dots$ della @sec:cpl-monotone è una successione di numeri razionali. Converge in $\mathbb{R}$, quindi è una successione di Cauchy per la @prop:cpl-convergent-cauchy. Ma il suo limite $\sqrt{2}$ non è razionale, quindi in $\mathbb{Q}$ è una successione di Cauchy che non converge. Il criterio di Cauchy è un'altra forma di completezza. L'@exr:cpl-cauchy-implies-complete mostra che, insieme alla proprietà archimedea, implica l'assioma di completezza.

Il Capitolo 1 ha incontrato questa idea nella @sec:constructions-of-r: Cantor e Méray costruirono $\mathbb{R}$ a partire dalle successioni di Cauchy di numeri razionali, e lì la completezza diventa il teorema secondo cui ogni successione di Cauchy dei nuovi numeri ha un limite. La stessa idea completa altri spazi muniti di una distanza, e i volumi successivi la usano.

::: check chk:cpl-cauchy
1. Scrivi che cosa significa che $(a_n)$ non è una successione di Cauchy.
2. Per $a_n = 1/n$, trova un $N$ tale che $\lvert a_m - a_n \rvert < 0.01$ per ogni $m, n \ge N$.
3. Sia $a_1 = 0$ e $a_{n+1} = a_n + (-1)^n / 3^n$. Usa la @prop:cpl-geometric-steps per dimostrare che $(a_n)$ converge, e stima $\lvert a_5 - L \rvert$.
:::
