---
title: Esercizi
source: content/N3-real-analysis/03-complete-spaces/exercises.md
source_hash: "6eeb6da6"
translator: agent
reviewed_by: ""
---

::: exercise exr:cmpl-cauchy-practice {level=1}
Per ciascuna successione, decidi se è una successione di Cauchy nello spazio dato e se vi converge.

1. $x_n = 1/n$ in $\mathbb{R}$, in $(0, 1]$ e in $\mathbb{R}$ con la metrica discreta.
2. $x_n = (1 + 1/n)^n$ in $\mathbb{Q}$ e in $\mathbb{R}$.
3. $x_n = \sum_{k=1}^n 1/k^2$ in $\mathbb{R}$.
4. $x_n = (-1)^n$ in $\mathbb{R}$, e $x_n = 3^n$ in $\mathbb{Q}$ con la distanza 3-adica.
:::

::: exercise exr:cmpl-complete-subsets {level=1}
Decidi quali di questi sottoinsiemi di $\mathbb{R}$ sono completi rispetto alla distanza usuale: $[0, \infty)$, $\mathbb{Q} \cap [0, 1]$, $\{ 1/n : n \ge 1 \}$, $\{0\} \cup \{ 1/n : n \ge 1 \}$, $\mathbb{Z}$, $(0, 1)$ e $\{ \sqrt n : n \ge 1 \}$.
:::

::: exercise exr:cmpl-ramps-distance {level=1}
Siano $f_n$ le rampe della @prop:cmpl-l1-incomplete.

1. Per $m > n$, calcola $d_1(f_n, f_m)$ e $d_\infty(f_n, f_m)$.
2. Dimostra che $(f_n)$ non è una successione di Cauchy rispetto a $d_\infty$.
3. Calcola $d_1(f_n, h)$ per il gradino $h$ che vale $0$ su $[0, \tfrac12]$ e $1$ su $(\tfrac12, 1]$, con l'integrale di N1.
:::

::: exercise exr:cmpl-open-interval {level=2}
Sia $\varphi(x) = \tan\big(\pi (x - \tfrac12)\big)$ per $0 < x < 1$, e sia $d'(x, y) = |\varphi(x) - \varphi(y)|$ su $(0, 1)$.

1. Dimostra che $(0, 1)$ non è completo rispetto alla metrica usuale.
2. Dimostra che $d'$ è una metrica su $(0, 1)$, e che $(0, 1)$ è completo rispetto a $d'$.
3. Dimostra che $d'$ è equivalente alla metrica usuale. Usa il fatto che $\varphi$ e la sua inversa sono continue.
:::

::: exercise exr:cmpl-l1-complete {level=2}
Dimostra che $\ell^1$ è completo, seguendo la dimostrazione della @prop:cmpl-l2-complete.
:::

::: exercise exr:cmpl-nested-intervals {level=2}
1. Deduci dal @thm:cmpl-cantor-intersection che intervalli chiusi e limitati $[a_n, b_n]$ con $[a_{n+1}, b_{n+1}] \subseteq [a_n, b_n]$ e $b_n - a_n \to 0$ hanno esattamente un punto in comune.
2. Sia $F$ un campo ordinato con la proprietà archimedea in cui ogni successione di Cauchy converge. Sia $A \subseteq F$ non vuoto e superiormente limitato. Dimezza più e più volte un intervallo $[a, b]$, con $b$ maggiorante di $A$ e $a$ no, e dimostra che $A$ ha un estremo superiore in $F$.
:::

::: exercise exr:cmpl-c0-closed {level=2}
Sia $c_0$ l'insieme delle successioni reali che tendono a $0$, e sia $c_{00}$ l'insieme delle successioni con solo un numero finito di termini non nulli. Entrambi sono sottoinsiemi di $\ell^\infty$.

1. Dimostra che $c_0$ è un insieme chiuso di $\ell^\infty$, e dunque che è completo.
2. Dimostra che $c_{00}$ non è completo, e che il suo completamento è $c_0$.
:::

::: exercise exr:cmpl-cauchy-metric-dependence {level=2}
Su $\mathbb{N} = \{1, 2, 3, \dots\}$ sia $d(m, n) = |1/m - 1/n|$.

1. Dimostra che $d$ è una metrica i cui insiemi aperti sono tutti i sottoinsiemi di $\mathbb{N}$, come per la metrica discreta.
2. Dimostra che $(n)$ è una successione di Cauchy rispetto a $d$ ma senza limite, mentre la metrica discreta rende $\mathbb{N}$ completo.
3. Trova un completamento di $(\mathbb{N}, d)$.
:::

::: exercise exr:cmpl-closed-lean {level=2 lean=true}
In Mathlib, `CompleteSpace X` afferma che ogni successione di Cauchy di `X` converge, e `IsComplete s` afferma lo stesso per un insieme `s`. Dimostra in Lean che un insieme chiuso `s` di uno spazio metrico completo è completo, con `IsClosed.isComplete`, e che il sottotipo di `s` è uno spazio completo, con `IsClosed.completeSpace_coe`. Poi mostra che `Set.Icc (0 : ℝ) 1` è completo.
:::

::: lean exr:cmpl-closed-lean
:::

::: exercise exr:cmpl-hensel-compute {level=2 compute=true}
1. Scrivi un programma per l'@alg:cmpl-hensel, e calcola le prime 20 cifre in base 5 di entrambe le radici quadrate di $-1$ in $\mathbb{Q}_5$.
2. Verifica che le due stringhe di cifre si sommino, cifra per cifra con riporti, a $0$ modulo $5^{20}$.
3. Calcola le prime 15 cifre in base 7 delle radici quadrate di $2$ in $\mathbb{Q}_7$, partendo da $3^2 = 9 \equiv 2 \pmod 7$.
:::

::: exercise exr:cmpl-completion-details {level=3}
Completa i dettagli della costruzione della @sec:cmpl-completion.

1. Dimostra che $\sim$ è transitiva, e che $\widehat{d}$ soddisfa la disuguaglianza triangolare.
2. Dimostra che $\widehat{d}([x_n], [y_n]) = 0$ solo quando $(x_n) \sim (y_n)$.
3. Dimostra che $\iota$ è suriettiva esattamente quando $X$ è completo.
4. Dimostra che il completamento di $\widehat{X}$ è $\widehat{X}$ stesso, con l'applicazione identità.
:::

::: exercise exr:cmpl-nested-converse {level=3}
Sia $X$ uno spazio metrico in cui ogni successione $F_1 \supseteq F_2 \supseteq \cdots$ di insiemi chiusi non vuoti con $\operatorname{diam} F_n \to 0$ ha un punto in comune. Dimostra che $X$ è completo. Usa le chiusure delle code $\{ x_m : m \ge n \}$ di una successione di Cauchy.
:::

::: exercise exr:cmpl-squares-qp {level=3}
1. Dimostra che $-1$ non ha radice quadrata in $\mathbb{Q}_3$. Usa il fatto che una radice quadrata $\xi$ soddisferebbe $|\xi|_3 = 1$ e che un intero vicino a $\xi$ risolverebbe $x^2 + 1 \equiv 0 \pmod 3$.
2. Dimostra che $6$ ha radice quadrata in $\mathbb{Q}_5$, e calcola le sue prime tre cifre.
3. Dimostra che $x^2 + 1$ ha esattamente due radici in $\mathbb{Q}_5$.
4. Sia $p$ un primo dispari. Dimostra che $1 - p$ ha radice quadrata in $\mathbb{Q}_p$, con il metodo della @prop:cmpl-hensel-five, e deduci che $\mathbb{Q}_p$ non è un campo ordinato.
:::

::: exercise exr:cmpl-qp-field {level=3}
Sia $p$ un primo, e sia $\mathbb{Q}_p$ il completamento di $\mathbb{Q}$ rispetto alla distanza $p$-adica.

1. Dimostra che le somme e i prodotti di successioni di Cauchy sono successioni di Cauchy, e che le classi delle somme e dei prodotti dipendono solo dalle classi dei termini.
2. Dimostra che $|\xi|_p = \lim |x_n|_p$ per $\xi = [x_n]$, e che la successione $|x_n|_p$ è costante da un certo punto in poi quando $\xi \ne 0$.
3. Dimostra che ogni $\xi \ne 0$ ha un inverso, la classe di $(1/x_n)$ con i termini $x_n = 0$ esclusi.
4. Deduci che $\mathbb{Q}_p$ è un campo con $|\xi \eta|_p = |\xi|_p |\eta|_p$.
:::

::: exercise exr:cmpl-completion-examples {level=3}
1. Dimostra che il completamento di $\mathbb{Z}$ rispetto alla distanza $2$-adica è $\mathbb{Z}_2$, e che ogni elemento di $\mathbb{Z}_2$ è la somma di esattamente una serie $\sum_{k \ge 0} c_k 2^k$ con cifre $c_k \in \{0, 1\}$.
2. Trova le cifre $2$-adiche di $\tfrac13$, e dimostra che $\tfrac13$ appartiene a $\mathbb{Z}_2$.
3. Dimostra che il completamento di $\mathbb{Q} \cap [0, 1]$ è $[0, 1]$, e che il completamento dell'insieme dei polinomi su $[0, 1]$ a coefficienti razionali, rispetto alla distanza uniforme, è $C[0, 1]$.
:::

::: exercise exr:cmpl-kuratowski-embedding {level=4 source=kuratowski1935}
Sia $(X, d)$ uno spazio metrico non vuoto, e fissa un punto $a \in X$. Per $x \in X$ poni $f_x(y) = d(x, y) - d(a, y)$.

1. Dimostra che $f_x$ è una funzione limitata su $X$, e che $d_\infty(f_x, f_{x'}) = d(x, x')$.
2. Deduci che $x \mapsto f_x$ è un'immersione isometrica di $X$ in $B(X)$.
3. Dimostra che la chiusura dell'insieme $\{ f_x : x \in X \}$ in $B(X)$ è un completamento di $X$. Questo fornisce il completamento senza classi di successioni.
:::

::: exercise exr:cmpl-hensel-lemma {level=4 source=koblitz1984}
Sia $P$ un polinomio a coefficienti interi, $p$ un primo, e $x_1$ un intero tale che $P(x_1) \equiv 0 \pmod p$ e $P'(x_1) \not\equiv 0 \pmod p$.

1. Dimostra che $P(x + t p^k) \equiv P(x) + t p^k P'(x) \pmod{p^{k+1}}$ per interi $x$ e $t$ e $k \ge 1$.
2. Dimostra che esistono interi $x_k$ con $P(x_k) \equiv 0 \pmod{p^k}$ e $x_{k+1} \equiv x_k \pmod{p^k}$, e che il loro limite $\xi \in \mathbb{Z}_p$ è una radice di $P$.
3. Dimostra che $\xi$ è l'unica radice di $P$ in $\mathbb{Z}_p$ con $\xi \equiv x_1 \pmod p$.
4. Applica il risultato a $P(x) = x^{p-1} - 1$, e concludi che $\mathbb{Z}_p$ contiene $p - 1$ radici dell'unità di ordine divisore di $p - 1$.
:::
