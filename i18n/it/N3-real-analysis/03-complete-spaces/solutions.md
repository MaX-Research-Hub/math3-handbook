---
title: Soluzioni
source: content/N3-real-analysis/03-complete-spaces/solutions.md
source_hash: "97b05d50"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cmpl-cauchy
1. No. Per $m = 4n$ si ottiene $\sqrt{4n} - \sqrt n = \sqrt n$, che non è piccolo. Passi piccoli non bastano a rendere di Cauchy una successione.
2. La successione $3^n$ è di Cauchy, poiché $|3^m - 3^n|_3 = 3^{-n}$ per $m > n$, e questa tende a $0$. La successione $3^{-n}$ non lo è, poiché $|3^{-n-1} - 3^{-n}|_3 = |2 \cdot 3^{-n-1}|_3 = 3^{n+1}$ cresce.
3. I passi sono $d_\infty(f_n, f_{n+1}) = \sup_{[0, 1]} x^{n+1}/(n+1)! = 1/(n+1)!$. Poiché $(n+1)! \ge 2^n$, i passi sono al più $(\tfrac12)^n$, e la @prop:cmpl-geometric-steps si applica con $C = 1$ e $r = \tfrac12$.
:::

::: answer chk:cmpl-complete
1. Gli insiemi $[1, \infty)$ e $\mathbb{N}$ sono chiusi in $\mathbb{R}$, quindi sono completi. L'insieme $\{ 1 + 1/n \}$ non contiene il suo punto di accumulazione $1$, e $\mathbb{Q} \cap [0, 1]$ non contiene $\tfrac{1}{\sqrt 2}$, quindi nessuno dei due è chiuso né completo.
2. L'iperbole $xy = 1$ è chiusa, essendo l'insieme dei punti dove la funzione continua $xy$ assume il valore $1$, quindi è completa. Il disco aperto non è chiuso, quindi non è completo: i punti $(1 - 1/n, 0)$ formano una successione di Cauchy priva di limite nell'insieme.
3. Un insieme finito è chiuso in ogni spazio metrico, quindi è completo quando lo è lo spazio. In generale: una successione di Cauchy in un insieme finito $Y$ ha $d(y_m, y_n) < \delta$ da un certo indice in poi, dove $\delta$ è la minima distanza tra due punti distinti di $Y$. Quindi è costante da un certo indice in poi, e converge.
:::

::: answer chk:cmpl-function-spaces
1. Sì. Per $m > n$, $d_2(x^{(n)}, x^{(m)})^2 = \sum_{k=n+1}^m 1/k^2 < 1/n$. Il limite è la successione $(1/k)$, che appartiene a $\ell^2$.
2. $d_1(f_n, 0) = \tfrac{1}{n+1}$ e $d_\infty(f_n, 0) = 1$. Quindi $(f_n)$ tende a $0$ rispetto a $d_1$ ed è di Cauchy rispetto a essa. Rispetto a $d_\infty$ non lo è: $d_\infty(f_n, f_{2n}) = \max_x (x^n - x^{2n}) = \tfrac14$.
3. Una funzione limitata su un insieme di un punto è un numero reale, e $d_\infty$ è la distanza tra i due numeri. Quindi $B(X)$ è una copia di $\mathbb{R}$.
:::

::: answer chk:cmpl-nested
1. $F_n = (0, \tfrac1n]$. Questi insiemi sono chiusi in $(0, 1)$, poiché il loro complementare $(\tfrac1n, 1)$ è aperto in tale spazio. I loro diametri sono $\tfrac1n$ e la loro intersezione è vuota.
2. Ciascun $F_n$ è chiuso, come intersezione degli insiemi chiusi $\{ |x_k| \le 1 \}$ e $\{ x_k = 1 \}$, e $F_{n+1} \subseteq F_n$. L'intersezione è formata da un solo punto $(1, 1, 1, \dots)$. Ciascun diametro è $2$, come mostra la distanza tra $(1, \dots, 1, 1, 1, \dots)$ e $(1, \dots, 1, -1, -1, \dots)$. Quindi una successione incapsulata può avere un punto comune anche quando i diametri non si riducono.
3. La dimostrazione usa il fatto che $x_m \in F_n$ per $m \ge n$. Ciò dà la limitazione $d(x_m, x_n) \le \operatorname{diam} F_n$ e colloca il limite in ciascun $F_n$.
:::

::: answer chk:cmpl-completion
1. L'intervallo $[0, 1]$, chiusura di $\mathbb{Q} \cap [0, 1]$ in $\mathbb{R}$. L'insieme $\{ 2^{-n} \} \cup \{0\}$.
2. $\widehat{d}(\iota(x), \iota(y)) = d(x, y)$, che è $0$ solo per $x = y$.
3. Sia $\varepsilon > 0$ e scegli $N$ tale che $d(x_m, x_n) < \varepsilon$ per $m, n \ge N$. Per $k \ge N$ si ha $n_k \ge k \ge N$, quindi $d(x_{n_k}, x_k) < \varepsilon$. Quindi $d(x_{n_k}, x_k) \to 0$ e le due successioni sono equivalenti.
:::

::: answer chk:cmpl-extension
1. No. Un'estensione continua a $\mathbb{R}$ deve essere $x^2$, poiché $\mathbb{Q}$ è denso e i limiti sono unici. La funzione $x^2$ non è uniformemente continua su $\mathbb{R}$, poiché $(x + \delta)^2 - x^2 = 2x\delta + \delta^2$ è grande per $x$ grande. Su $\mathbb{Q} \cap [0, 1]$ si ha $|q^2 - r^2| \le 2|q - r|$, quindi la funzione è uniformemente continua e si estende a $x^2$ su $[0, 1]$.
2. I punti $a_n = 1/(2\pi n + \pi/2)$ e $b_n = 1/(2\pi n)$ tendono a $0$, mentre $\sin(1/a_n) = 1$ e $\sin(1/b_n) = 0$. Un'estensione continua dovrebbe avere entrambi i limiti uguali al suo valore in $0$.
3. Siano $x, x' \in X$ con $a_n \to x$ e $a'_n \to x'$ in $A$. Allora $d_Y(g(x), g(x')) = \lim d_Y(f(a_n), f(a'_n)) = \lim d(a_n, a'_n) = d(x, x')$, poiché la distanza è il limite delle distanze tra i termini.
:::

::: answer chk:cmpl-reals-padics
1. $|182 - 57|_5 = |125|_5 = 5^{-3}$. La radice $\xi$ coincide con $57$ nelle prime tre cifre $2, 1, 2$, e la sua cifra successiva è $1$, quindi $\xi - 57 = 5^3 + \cdots$ e $|\xi - 57|_5 = 5^{-3}$.
2. Le cifre $2, 2, 2, \dots$ danno $s_n = 3^n - 1 \to -1$. Le cifre $1, 0, 1, 0, \dots$ danno $\sum_k 9^k$, una serie geometrica con $|9|_3 < 1$ la cui somma è $1/(1 - 9) = -\tfrac18$.
3. $x_1 = 3$: $c = 2$ e $2x \equiv 1$, quindi $t = -2 \equiv 3$ e $x_2 = 18$. Poi $18^2 + 1 = 325 = 25 \cdot 13$, $2 \cdot 18 \equiv 1$, $t = -13 \equiv 2$ e $x_3 = 68$. Infatti $68 = 125 - 57$.
:::

## Esercizi

::: solution exr:cmpl-cauchy-practice
1. In $\mathbb{R}$ è una successione di Cauchy con limite $0$. In $(0, 1]$ è una successione di Cauchy priva di limite. Nella metrica discreta non è di Cauchy, poiché i suoi termini sono tutti distinti.
2. In $\mathbb{R}$ converge a $e$, quindi è di Cauchy in $\mathbb{R}$, e anche in $\mathbb{Q}$, poiché le distanze sono le stesse. Non ha limite in $\mathbb{Q}$, poiché $e$ è irrazionale.
3. I passi sono $1/(n+1)^2$ e $x_m - x_n < \sum_{k > n} 1/k^2 < 1/n$. È una successione di Cauchy, con limite $\pi^2/6$.
4. La successione $(-1)^n$ non è di Cauchy, poiché termini consecutivi sono a distanza $2$. La successione $3^n$ è di Cauchy con limite $3$-adico $0$.
:::

::: solution exr:cmpl-complete-subsets
Per il @thm:cmpl-closed-subspace un sottoinsieme di $\mathbb{R}$ è completo esattamente quando è chiuso. Gli insiemi $[0, \infty)$, $\{0\} \cup \{1/n\}$ e $\mathbb{Z}$ sono chiusi. L'insieme $\{ \sqrt n \}$ è anch'esso chiuso: un intervallo limitato contiene solo un numero finito dei suoi punti, quindi non ha punti di accumulazione. Gli insiemi $\mathbb{Q} \cap [0, 1]$, $\{1/n\}$ e $(0, 1)$ non sono chiusi, quindi non sono completi.
:::

::: solution exr:cmpl-ramps-distance
1. $d_1(f_n, f_m) = \tfrac12 (\tfrac1n - \tfrac1m)$, l'area del triangolo. La massima differenza tra i grafici è in $x = \tfrac12 + \tfrac1m$, dove $f_m = 1$ e $f_n = \tfrac{n}{m}$. Quindi $d_\infty(f_n, f_m) = 1 - \tfrac nm$.
2. Per $m = 2n$, $d_\infty(f_n, f_{2n}) = \tfrac12$ per ogni $n$.
3. $d_1(f_n, h)$ è l'area del triangolo tra la rampa e il gradino, $\tfrac{1}{2n}$. Quindi $f_n \to h$ nella distanza $L^1$ sulle funzioni integrabili limitate, ma $h$ non è continua.
:::

::: solution exr:cmpl-open-interval
1. La successione $1/n$ è di Cauchy in $(0, 1)$ e priva di limite in esso, poiché il suo limite $0$ in $\mathbb{R}$ è esterno all'intervallo.
2. La funzione $\varphi$ è crescente, quindi è iniettiva, e $d'$ è una metrica come nell'@ex:ms-metric-from-injection. $\varphi$ è una biiezione su $\mathbb{R}$, ed è un'isometria da $((0, 1), d')$ su $\mathbb{R}$. Se $(x_n)$ è di Cauchy rispetto a $d'$, allora $(\varphi(x_n))$ è di Cauchy in $\mathbb{R}$ con limite $y$, e $x_n \to \varphi^{-1}(y)$ rispetto a $d'$.
3. Sia $x_n \to x$ in $(0, 1)$ rispetto alla metrica usuale. Allora $\varphi(x_n) \to \varphi(x)$ poiché $\varphi$ è continua, quindi $x_n \to x$ rispetto a $d'$. Viceversa, se $\varphi(x_n) \to \varphi(x)$, allora $x_n = \varphi^{-1}(\varphi(x_n)) \to x$ poiché l'inversa $\varphi^{-1}(y) = \tfrac12 + \tfrac1\pi \arctan y$ è continua. Le due metriche hanno le stesse successioni convergenti, quindi sono equivalenti per la @prop:mtop-equivalent-same-open.
:::

::: solution exr:cmpl-l1-complete
Sia $(x^{(n)})$ una successione di Cauchy in $\ell^1$. Poiché $|x^{(n)}_k - x^{(m)}_k| \le d_1(x^{(n)}, x^{(m)})$, ogni coordinata converge a un $y_k$. Dato $\varepsilon > 0$, scegliamo $N$ tale che $d_1(x^{(n)}, x^{(m)}) < \varepsilon$ per $m, n \ge N$. Per $n \ge N$ e ogni $K$, $\sum_{k \le K} |x^{(n)}_k - x^{(m)}_k| < \varepsilon$, e per $m \to \infty$ si ottiene $\sum_{k \le K} |x^{(n)}_k - y_k| \le \varepsilon$. Per $K \to \infty$: la serie $\sum_k |x^{(n)}_k - y_k|$ converge con somma al più $\varepsilon$. Quindi $x^{(n)} - y \in \ell^1$, e $y = x^{(n)} - (x^{(n)} - y) \in \ell^1$ per la disuguaglianza triangolare per i valori assoluti. Infine $d_1(x^{(n)}, y) \le \varepsilon$ per $n \ge N$.
:::

::: solution exr:cmpl-nested-intervals
1. Gli intervalli sono non vuoti e chiusi nello spazio completo $\mathbb{R}$, e $\operatorname{diam}\, [a_n, b_n] = b_n - a_n \to 0$. Quindi il @thm:cmpl-cantor-intersection dà un punto comune.
2. Scegliamo un punto $x$ di $A$, poniamo $a_0 = x - 1$, e sia $b_0$ un maggiorante di $A$. Dato $[a_n, b_n]$ con $a_n$ non maggiorante e $b_n$ maggiorante, sia $c$ il punto medio. Se $c$ è un maggiorante, poniamo $[a_{n+1}, b_{n+1}] = [a_n, c]$, altrimenti $[c, b_n]$. Allora $b_n - a_n = (b_0 - a_0)/2^n$, che tende a $0$ per la proprietà archimedea, poiché $2^n \ge n$. Per $m \ge n$ sia $a_m$ sia $b_m$ appartengono a $[a_n, b_n]$, quindi $(a_n)$ e $(b_n)$ sono successioni di Cauchy e hanno un limite comune $s$. Ogni $x \in A$ soddisfa $x \le b_n$, quindi $x \le s$, e $s$ è un maggiorante. Se $u < s$, allora $u < a_n$ per qualche $n$, e $a_n$ non è un maggiorante, quindi nemmeno $u$ lo è. Quindi $s$ è l'estremo superiore di $A$.
:::

::: solution exr:cmpl-c0-closed
1. Sia $x^{(n)} \in c_0$ con $x^{(n)} \to x$ in $\ell^\infty$, e sia $\varepsilon > 0$. Scegliamo $n$ tale che $d_\infty(x^{(n)}, x) < \varepsilon/2$, e poi $K$ tale che $|x^{(n)}_k| < \varepsilon/2$ per $k \ge K$. Allora $|x_k| < \varepsilon$ per $k \ge K$, quindi $x \in c_0$. Quindi $c_0$ è chiuso nello spazio completo $\ell^\infty$, ed è completo.
2. Per $x \in c_0$, tronca dopo $n$ termini per ottenere $x^{(n)} \in c_{00}$. Allora $d_\infty(x^{(n)}, x) = \sup_{k > n} |x_k| \to 0$. Quindi $c_{00}$ è denso in $c_0$, e $c_0$ con l'inclusione è un completamento di $c_{00}$. La successione $(1, \tfrac12, \tfrac13, \dots)$ appartiene a $c_0$ ma non a $c_{00}$, quindi $c_{00}$ non è chiuso in $\ell^\infty$ e non è completo.
:::

::: solution exr:cmpl-cauchy-metric-dependence
1. L'applicazione $n \mapsto 1/n$ è iniettiva, quindi $d$ è una metrica. La palla di centro $n$ di raggio $\tfrac1n - \tfrac{1}{n+1}$ è $\{n\}$. Quindi ogni insieme è unione di palle aperte, e ogni insieme è aperto.
2. $d(m, n) = |1/m - 1/n| < 1/N$ per $m, n \ge N$, quindi $(n)$ è di Cauchy. Un limite $k$ richiederebbe $|1/n - 1/k| \to 0$, ma questo tende a $1/k > 0$. La metrica discreta rende $\mathbb{N}$ completo per il punto 2 dell'@ex:cmpl-cauchy-examples.
3. L'applicazione $n \mapsto 1/n$ è un'immersione isometrica di $(\mathbb{N}, d)$ sull'insieme $\{ 1/n \}$, che è denso nello spazio completo $\{0\} \cup \{ 1/n \}$. Quindi questo spazio è un completamento, con un nuovo punto $0$.
:::

::: solution exr:cmpl-closed-lean
I primi due fatti sono i due lemmi di Mathlib, e il terzo applica il secondo all'intervallo chiuso:

```lean
example {X : Type*} [MetricSpace X] [CompleteSpace X] {s : Set X}
    (hs : IsClosed s) : IsComplete s :=
  hs.isComplete

example {X : Type*} [MetricSpace X] [CompleteSpace X] {s : Set X}
    (hs : IsClosed s) : CompleteSpace s :=
  hs.completeSpace_coe

example : CompleteSpace (Set.Icc (0 : ℝ) 1) :=
  isClosed_Icc.completeSpace_coe
```
:::

::: solution exr:cmpl-hensel-compute
1. La radice che inizia con $2$ ha le cifre $2, 1, 2, 1, 3, 4, 2, 3, 0, 3, 2, 2, 0, 4, 1, 3, 2, 4, 0, 4$, dalla più bassa alla più alta. L'altra radice ha le cifre $3, 3, 2, 3, 1, 0, 2, 1, 4, 1, 2, 2, 4, 0, 3, 1, 2, 0, 4, 0$.
2. Le prime cifre hanno somma $5$, che lascia $0$ e produce un riporto di $1$. In ogni posizione successiva le due cifre e il riporto hanno somma $5$, come mostrano $1 + 3 + 1$ e $2 + 2 + 1$. Quindi la somma è $0$ modulo $5^{20}$, come deve essere per $\xi + (-\xi)$.
3. Da $x_1 = 3$ le cifre in base 7 sono $3, 1, 2, 6, 1, 2, 1, 2, 4, 6, 6, 2, 1, 1, 0$. Da $x_1 = 4$ sono $4, 5, 4, 0, 5, 4, 5, 4, 2, 0, 0, 4, 5, 5, 6$.
:::

::: solution exr:cmpl-completion-details
1. Se $d(x_n, y_n) \to 0$ e $d(y_n, z_n) \to 0$, allora $d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n) \to 0$. Per la disuguaglianza triangolare, $d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n)$ vale per ogni $n$, e i limiti conservano la disuguaglianza.
2. $\widehat{d}([x_n], [y_n]) = \lim d(x_n, y_n) = 0$ è la definizione di $(x_n) \sim (y_n)$.
3. Se $X$ è completo e $\xi = [x_n]$, allora $x_n \to x$ per qualche $x \in X$, quindi $d(x_n, x) \to 0$ e $\xi = \iota(x)$. Viceversa, se $\iota$ è suriettiva e $(x_n)$ è di Cauchy, allora $[x_n] = \iota(x)$ per qualche $x$, quindi $d(x_n, x) \to 0$ e $x_n \to x$.
4. Lo spazio $\widehat{X}$ è completo, quindi è chiuso in se stesso e denso in se stesso, e l'identità è un'isometria. Quindi $\widehat{X}$ con l'identità è un completamento di se stesso.
:::

::: solution exr:cmpl-nested-converse
Sia $(x_n)$ una successione di Cauchy, e sia $F_n$ la chiusura di $T_n = \{ x_m : m \ge n \}$. Gli insiemi $F_n$ sono non vuoti, chiusi e incapsulati. Il diametro della chiusura è uguale al diametro dell'insieme, per il @thm:mtop-closure-limits e la continuità della distanza, quindi $\operatorname{diam} F_n = \operatorname{diam} T_n$, che tende a $0$ poiché la successione è di Cauchy. Per ipotesi esiste un punto $x$ in tutti gli $F_n$. Per ogni $n$, il punto $x$ appartiene alla chiusura di $T_n$, quindi $d(x, x_m) < 1/n$ per qualche $m \ge n$. Scegliendo tali $m = m_n$ crescenti si ottiene una sottosuccessione che converge a $x$. Per il punto 3 della @prop:cmpl-cauchy-bounded l'intera successione converge a $x$.
:::

::: solution exr:cmpl-squares-qp
1. Sia $\xi^2 = -1$ in $\mathbb{Q}_3$. Allora $|\xi|_3^2 = 1$, quindi $|\xi|_3 = 1$. Scegliamo un razionale $q$ con $|q - \xi|_3 < \tfrac13$. Allora $|q|_3 = 1$, quindi $q = a/b$ con $3 \nmid a$ e $3 \nmid b$, e $|q^2 + 1|_3 = |(q - \xi)(q + \xi)|_3 < \tfrac13$. Sia $x$ un intero con $xb \equiv a \pmod 3$. Allora $3$ divide $a^2 + b^2$ e quindi anche $x^2 + 1$. Ma $x^2 \equiv 0$ oppure $1$ modulo $3$, quindi $x^2 + 1 \equiv 1$ oppure $2$, una contraddizione.
2. $6 \equiv 1 = 1^2 \pmod 5$ e $5 \nmid 2$, quindi il sollevamento della @prop:cmpl-hensel-five funziona. Da $x_1 = 1$ esso dà $x_2 = 16$ e $x_3 = 16$, quindi le prime cifre sono $1, 3, 0$.
3. Sia $\eta^2 = -1$. Allora $(\eta - \xi)(\eta + \xi) = \eta^2 - \xi^2 = 0$, e $\mathbb{Q}_5$ è un campo, quindi $\eta = \xi$ oppure $\eta = -\xi$. Le due radici sono distinte, poiché $\xi \ne 0$ e $2 \xi \ne 0$.
4. $1 - p \equiv 1 = 1^2 \pmod p$, e $p \nmid 2$. Il sollevamento come nella @prop:cmpl-hensel-five, con $t$ scelto da $c + 2x t \equiv 0 \pmod p$, dà una radice $\eta$ di $x^2 = 1 - p$ in $\mathbb{Q}_p$. In un campo ordinato ogni quadrato è almeno $0$. Inoltre $1 > 0$, quindi ogni intero positivo è positivo, e $1 - p = -(p - 1) < 0$. Quindi nessun ordine su $\mathbb{Q}_p$ lo rende un campo ordinato.
:::

::: solution exr:cmpl-qp-field
1. Siano $(x_n)$ e $(y_n)$ successioni di Cauchy, limitate da $M$ in $|\cdot|_p$. Allora $|x_n y_n - x_m y_m|_p \le \max\big(|x_n|_p |y_n - y_m|_p, |y_m|_p |x_n - x_m|_p\big) \le M \max(|y_n - y_m|_p, |x_n - x_m|_p)$, e le somme sono più semplici. Se $(x'_n) \sim (x_n)$, la stessa limitazione con $y_n$ al posto di $y_m$ mostra $x'_n y_n - x_n y_n \to 0$.
2. $|\xi|_p = \widehat{d}(\xi, 0) = \lim |x_n - 0|_p$. Se $\xi \ne 0$, questo limite $c$ è positivo, e per $m$ e $n$ grandi si ha $|x_n - x_m|_p < c/2 < |x_m|_p$. Il caso di uguaglianza nella regola ultrametrica dà allora $|x_n|_p = |x_m|_p$.
3. Per il punto 2, $|x_n|_p = c > 0$ per $n \ge N$. Per tali $m$ e $n$, $|1/x_n - 1/x_m|_p = |x_m - x_n|_p / c^2$, quindi $(1/x_n)$ è di Cauchy. La sua classe moltiplicata per $\xi$ è la classe della successione costante $1$.
4. Le regole di un campo valgono per i termini razionali, quindi valgono per le classi. La regola $|x_n y_n|_p = |x_n|_p |y_n|_p$ passa al limite.
:::

::: solution exr:cmpl-completion-examples
1. L'insieme $\mathbb{Z}_2$ è chiuso in $\mathbb{Q}_2$ come palla chiusa, quindi è completo. Ciascun elemento $\xi$ di esso è limite di razionali $q$ con $|q|_2 \le 1$, cioè con denominatori $b$ dispari. Per tali $q = a/b$ e ogni $k$, esiste un intero $x$ con $xb \equiv a \pmod{2^k}$, e $|q - x|_2 \le 2^{-k}$. Quindi $\mathbb{Z}$ è denso in $\mathbb{Z}_2$, e $\mathbb{Z}_2$ è il completamento di $\mathbb{Z}$. Per le cifre, gli interi che approssimano $\xi$ a meno di $2^{-k}$ formano una classe modulo $2^k$, e le cifre $c_0, \dots, c_{k-1}$ sono le cifre binarie del suo elemento non negativo più piccolo. Queste coincidono per $k$ diversi, quindi definiscono un'unica serie con somma $\xi$. Due serie di cifre diverse differiscono per la prima volta in una posizione $k$, quindi le loro somme differiscono di un elemento di valore assoluto $2^{-k}$.
2. $3 \cdot 11 = 33 \equiv 1 \pmod{32}$ e $3 \cdot 43 = 129 \equiv 1 \pmod{128}$. Le cifre sono $1, 1, 0, 1, 0, 1, 0, 1, \dots$, e infatti $1 + 2 + 2^3 + 2^5 + \cdots = 1 + 2/(1 - 4) = \tfrac13$. Il denominatore $3$ è dispari, quindi $|\tfrac13|_2 = 1$.
3. $\mathbb{Q} \cap [0, 1]$ è denso nello spazio completo $[0, 1]$. Un polinomio a coefficienti reali è limite uniforme su $[0, 1]$ di polinomi a coefficienti razionali, poiché $|\sum (a_k - q_k) x^k| \le \sum |a_k - q_k|$. Con il @thm:weierstrass-approximation, i polinomi a coefficienti razionali sono densi nello spazio completo $C[0, 1]$.
:::

::: solution exr:cmpl-kuratowski-embedding
1. Per la disuguaglianza triangolare inversa $|f_x(y)| = |d(x, y) - d(a, y)| \le d(x, a)$, quindi $f_x$ è limitata. Inoltre $|f_x(y) - f_{x'}(y)| = |d(x, y) - d(x', y)| \le d(x, x')$, con uguaglianza per $y = x'$. Quindi $d_\infty(f_x, f_{x'}) = d(x, x')$.
2. Il punto 1 afferma che l'applicazione conserva le distanze.
3. Lo spazio $B(X)$ è completo per il @thm:cmpl-bounded-functions. La chiusura dell'immagine è un sottoinsieme chiuso di esso, quindi è completa, e l'immagine è densa in essa. Con l'applicazione $x \mapsto f_x$ è un completamento di $X$.
:::

::: solution exr:cmpl-hensel-lemma
1. Per lo sviluppo di un polinomio in $x$, $P(x + h) = P(x) + h P'(x) + h^2 Q(x, h)$ con un polinomio $Q$ a coefficienti interi. Con $h = t p^k$ l'ultimo termine è divisibile per $p^{2k}$, e $2k \ge k + 1$.
2. Sia $P(x_k) = p^k c$ e $x_k \equiv x_1 \pmod p$, quindi $P'(x_k) \equiv P'(x_1) \not\equiv 0 \pmod p$. Scegliamo $t$ con $c + t P'(x_k) \equiv 0 \pmod p$ e poniamo $x_{k+1} = x_k + t p^k$. Per il punto 1, $P(x_{k+1}) \equiv p^k (c + t P'(x_k)) \equiv 0 \pmod{p^{k+1}}$. La successione è di Cauchy per la @prop:cmpl-geometric-steps, e $P(\xi)$ è il limite di $P(x_k)$, che tende a $0$.
3. Sia $\eta \equiv x_1 \pmod p$ un'altra radice in $\mathbb{Z}_p$, e supponiamo $\eta \ne \xi$. Scriviamo $P(\eta) - P(\xi) = (\eta - \xi)\big(P'(\xi) + (\eta - \xi) R\big)$ con $|R|_p \le 1$. Il primo membro è $0$. Il secondo fattore ha valore assoluto $1$, poiché $|P'(\xi)|_p = 1$ e $|\eta - \xi|_p < 1$. Quindi $\eta - \xi = 0$, una contraddizione.
4. Per il piccolo teorema di Fermat, ogni $x_1 \in \{1, \dots, p - 1\}$ è radice di $x^{p-1} - 1$ modulo $p$, e $P'(x_1) = (p - 1) x_1^{p-2} \not\equiv 0$. Quindi ciascuno si solleva a una radice in $\mathbb{Z}_p$, e le $p - 1$ radici sono distinte, poiché le loro prime cifre sono diverse.
:::
