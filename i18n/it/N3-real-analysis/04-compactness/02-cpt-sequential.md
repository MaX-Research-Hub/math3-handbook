---
title: Compattezza sequenziale
source: content/N3-real-analysis/04-compactness/02-cpt-sequential.md
source_hash: "0629fcd4"
translator: agent
reviewed_by: ""
---

Le dimostrazioni in N1 che usano $[a, b]$ non usano ricoprimenti. Prendono una successione in $[a, b]$ ed estraggono una sottosuccessione convergente. Questa sezione trasforma quel passaggio in una definizione.

Una sottosuccessione di una successione $(x_n)$ in $X$ è una successione $(x_{n_k})$ con $n_1 < n_2 < n_3 < \cdots$, come in N1 (@def:subsequence). Se $x_n \to x$, allora ogni sottosuccessione converge a $x$.

::: definition def:cpt-sequentially-compact (Insieme sequenzialmente compatto)
Un sottoinsieme $K$ di uno spazio metrico $X$ è **sequenzialmente compatto** quando ogni successione di punti di $K$ ammette una sottosuccessione che converge a un punto di $K$.
:::

::: lean def:cpt-sequentially-compact
:::

Il limite deve appartenere a $K$. L'intervallo $(0, 1]$ non è sequenzialmente compatto: la successione $1/n$ converge a $0$ in $\mathbb{R}$, quindi lo stesso fa ogni sua sottosuccessione, e $0$ non appartiene a $(0, 1]$. Come per la compattezza, la definizione usa solo le distanze tra punti di $K$. Perciò $K$ è sequenzialmente compatto in $X$ esattamente quando lo spazio metrico $K$ è sequenzialmente compatto.

## Gli insiemi chiusi e limitati di $\mathbb{R}^m$

::: proposition prop:cpt-rm-sequential (Bolzano-Weierstrass in $\mathbb{R}^m$)
Ogni sottoinsieme chiuso e limitato $K$ di $\mathbb{R}^m$, con una qualunque delle metriche $d_1$, $d_2$ e $d_\infty$, è sequenzialmente compatto.
:::

::: proof
Le tre metriche hanno le stesse successioni convergenti e gli stessi insiemi limitati, quindi usiamo $d_\infty$. Sia $(x_n)$ una successione in $K$, con coordinate $x_n = (x_{n,1}, \dots, x_{n,m})$. Poiché $K$ è limitato, esiste un $R$ tale che $|x_{n,j}| \le R$ per ogni $n$ e $j$.

Per il @thm:bolzano-weierstrass, le prime coordinate $(x_{n,1})$ ammettono una sottosuccessione convergente. Passiamo a quella. Le seconde coordinate sono di nuovo limitate, quindi ammettono una sottosuccessione convergente, e passiamo a quella. Una sottosuccessione di una successione convergente è ancora convergente, quindi le prime coordinate continuano a convergere. Dopo $m$ passaggi abbiamo una sottosuccessione $(x_{n_k})$ in cui ogni coordinata converge, diciamo a $y_j$. Allora $d_\infty(x_{n_k}, y) \to 0$ con $y = (y_1, \dots, y_m)$, poiché un massimo di $m$ quantità che tendono a $0$ tende a $0$. Poiché $K$ è chiuso, $y \in K$ per il @thm:mtop-closed-sequential.
:::

::: lean prop:cpt-rm-sequential
:::

Per $m = 1$ e $K = [a, b]$ questo è il teorema di N1 insieme al fatto che i limiti conservano le disuguaglianze $a \le x_n \le b$. Il viceversa vale in ogni spazio metrico, come mostra la proposizione seguente.

::: proposition prop:cpt-sequential-closed-bounded (Gli insiemi sequenzialmente compatti sono chiusi e limitati)
Ogni insieme sequenzialmente compatto $K$ di uno spazio metrico $X$ è chiuso e limitato.
:::

::: proof
Sia $x_n \in K$ con $x_n \to x$ in $X$. Una sottosuccessione converge a un punto di $K$ e converge anche a $x$, quindi $x \in K$ poiché i limiti sono unici. Per il @thm:mtop-closed-sequential, $K$ è chiuso.

Supponiamo che $K$ non sia limitato e fissiamo $a \in X$. Per ogni $n$ scegliamo $x_n \in K$ con $d(x_n, a) > n$. Se una sottosuccessione convergesse a $y$, allora $d(x_{n_k}, a) \le d(x_{n_k}, y) + d(y, a)$ resterebbe limitata. Ma $d(x_{n_k}, a) > n_k \ge k$. Quindi nessuna sottosuccessione converge, una contraddizione.
:::

::: lean prop:cpt-sequential-closed-bounded
:::

## Due strumenti

Le dimostrazioni di questo capitolo usano più volte due fatti sulle sottosuccessioni. Il primo descrive i limiti delle sottosuccessioni tramite palle.

::: lemma lem:cpt-cluster (Limiti di sottosuccessioni)
Sia $(x_n)$ una successione in $X$ e sia $x \in X$. Una qualche sottosuccessione di $(x_n)$ converge a $x$ esattamente quando ogni palla $B(x, r)$ contiene $x_n$ per infiniti indici $n$.
:::

::: proof
Se $x_{n_k} \to x$, allora ogni palla $B(x, r)$ contiene $x_{n_k}$ per ogni $k$ abbastanza grande, e questi sono infiniti indici. Viceversa, scegliamo $n_1$ con $x_{n_1} \in B(x, 1)$. Dato $n_k$, la palla $B(x, 1/(k + 1))$ contiene $x_n$ per infiniti $n$, quindi per qualche $n_{k+1} > n_k$. Allora $d(x_{n_k}, x) < 1/k$, dunque $x_{n_k} \to x$.
:::

::: lean lem:cpt-cluster
:::

Il secondo strumento collega la compattezza sequenziale alla completezza.

::: proposition prop:cpt-sequential-complete (Gli spazi sequenzialmente compatti sono completi)
Ogni spazio metrico sequenzialmente compatto è completo. In particolare, ogni insieme sequenzialmente compatto di uno spazio metrico è completo rispetto alla metrica indotta.
:::

::: proof
Sia $(x_n)$ una successione di Cauchy dello spazio sequenzialmente compatto $K$. Una sottosuccessione converge a un punto $x \in K$. Per il punto 3 della @prop:cmpl-cauchy-bounded, l'intera successione converge a $x$.
:::

::: lean prop:cpt-sequential-complete
:::

## Successioni limitate senza sottosuccessioni convergenti

In $\ell^1$, $\ell^2$ e $\ell^\infty$, sia $e^{(n)}$ la successione con $1$ in posizione $n$ e $0$ altrove. Per $m \ne n$ le distanze sono $d_1(e^{(m)}, e^{(n)}) = 2$, $d_2(e^{(m)}, e^{(n)}) = \sqrt 2$ e $d_\infty(e^{(m)}, e^{(n)}) = 1$. In ciascuno dei tre spazi la successione è limitata, poiché sta nella palla unitaria chiusa centrata in $0$.

Nessuna sottosuccessione di $(e^{(n)})$ converge. Una sottosuccessione convergente sarebbe una successione di Cauchy per la @prop:cmpl-cauchy-bounded, e i suoi termini sarebbero a distanza inferiore a $\tfrac12$ l'uno dall'altro, il che non avviene. Perciò le palle unitarie chiuse di $\ell^1$, $\ell^2$ e $\ell^\infty$ sono chiuse, limitate e non sequenzialmente compatte. La dimostrazione della @prop:cpt-rm-sequential non funziona perché passa a una sottosuccessione una volta per ogni coordinata. Con infinite coordinate il processo non termina. La @sec:cpt-products mostra che il ragionamento diagonale può concludere quando le coordinate sono limitate in modo più stretto.

In $C[0, 1]$ con la distanza uniforme esiste una successione analoga. Sia $f_n$ la funzione a tenda che vale $0$ fuori dall'intervallo $[2^{-n-1}, 2^{-n}]$, cresce linearmente fino a $1$ nel suo punto medio e poi torna a $0$. Gli intervalli non si sovrappongono, quindi $d_\infty(f_m, f_n) = 1$ per $m \ne n$, e nessuna sottosuccessione di $(f_n)$ converge. Perciò anche la palla unitaria chiusa di $C[0, 1]$ non è sequenzialmente compatta.

::: check chk:cpt-sequential
1. Dimostra che $\mathbb{Z}$ non è sequenzialmente compatto. Quali successioni in $\mathbb{Z}$ hanno una sottosuccessione convergente?
2. Sia $x_n = (\cos n, \sin n)$ nel piano. Perché $(x_n)$ ha una sottosuccessione convergente, e perché il suo limite appartiene alla circonferenza unitaria?
3. Dimostra che una successione in $\ell^2$ i cui termini sono a due a due a distanza almeno $\delta > 0$ non ha sottosuccessioni convergenti.
:::
