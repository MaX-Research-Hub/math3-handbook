---
title: Esercizi
source: content/N1-calculus/03-completeness/exercises.md
source_hash: "4eeecb4a"
translator: agent
reviewed_by: ""
---

::: exercise exr:cpl-recursions {level=1}
Dimostra che ciascuna successione è monotona e limitata, e trova il suo limite. Segui i tre passi dell'@ex:cpl-sqrt-recursion.

1. $a_1 = 1$ e $a_{n+1} = (a_n + 6)/3$.
2. $a_1 = 0$ e $a_{n+1} = \sqrt{6 + a_n}$.
3. $a_1 = \tfrac12$ e $a_{n+1} = a_n^2$.
:::

::: exercise exr:cpl-divergence {level=1}
Dimostra che ciascuna successione diverge. Trova due sottosuccessioni con limiti diversi, oppure una sottosuccessione non limitata.

1. $a_n = (-1)^n \, n / (n + 1)$.
2. $a_n = \cos(2 n \pi / 3)$.
3. $a_n = \sin(n \pi / 4) + 1/n$.
4. $a_n = n \sin^2(n \pi / 2)$.
:::

::: exercise exr:cpl-limsup-compute {level=1}
Per ogni successione trova $\sup_n a_n$, $\inf_n a_n$, $\limsup a_n$ e $\liminf a_n$. Di' se l'estremo superiore e l'estremo inferiore sono termini della successione.

1. $a_n = (-1)^n (2 - 1/n)$.
2. $a_n = (-1)^{n(n+1)/2}$.
3. $a_n = r_n (1 + 1/n)$, dove $r_n \in \{0, 1, 2\}$ è il resto della divisione di $n$ per 3.
:::

::: exercise exr:cpl-cauchy-check {level=1}
Stabilisci, usando la @def:cauchy-sequence oppure la @prop:cpl-geometric-steps, quali successioni sono di Cauchy.

1. $a_n = (n + 1)/n$.
2. $a_n = (-1)^n$.
3. $a_n = \sum_{k=1}^{n} 1/k!$. Usa $(n+1)! \ge 2^n$.
4. $a_n = \sum_{k=1}^{n} 1/\sqrt{k}$.
:::

::: exercise exr:cpl-e-variants {level=2}
Trova ogni limite usando la @def:euler-number e l'algebra dei limiti.

1. $(1 + 1/n)^{2n}$.
2. $(1 + 1/n)^{n + 5}$.
3. $(1 - 1/n)^n$. Scrivi $1 - 1/n = (n - 1)/n$ e confronta con $f_{n-1}$.
4. $(1 + 1/(2n))^n$. Eleva al quadrato e usa l'@exr:seq-root-limit.
:::

::: exercise exr:cpl-e-bounds {level=2}
1. Usa $e_n < e < f_n$ per dimostrare che $2.5 < e < 3$. Quale $n$ serve per ciascuna delle due stime?
2. Per quali $n$ l'@eq:cpl-e-bounds approssima $e$ a meno di $10^{-3}$?
3. Dimostra che $e$ non è uguale né a $f_n$ né a $e_n$ per nessun $n$.
:::

::: exercise exr:cpl-heron-compute {level=2 compute=true}
Usa l'iterazione di Erone con frazioni esatte, a mano o con `Heron` della @sec:cpl-monotone.

1. Calcola $x_1, \dots, x_4$ per $c = 10$ e $x_1 = 3$, e i difetti $x_n^2 - 10$.
2. Fai lo stesso per $c = 5$ e $x_1 = 2$.
3. Parti da $x_1 = 1$ per $c = 10$. Perché $x_2$ è molto peggio di $x_1$, e quanti passi servono per scendere sotto $3.2$?
4. Usa l'@eq:cpl-heron-error per dimostrare che $x_{n+1} - \sqrt{c} \le (x_n - \sqrt{c})^2 / (2 \sqrt{c})$ per $n \ge 2$. Per $c = 10$, quante cifre decimali corrette ha $x_4$?
:::

::: exercise exr:cpl-pell-recursion {level=2}
Sia $a_1 = 0$ e $a_{n+1} = 1/(2 + a_n)$.

1. Calcola $a_1$ fino ad $a_6$ come frazioni. La successione è monotona?
2. Dimostra che $0 \le a_n \le \tfrac12$ e $\lvert a_{n+1} - a_n \rvert \le \tfrac14 \lvert a_n - a_{n-1} \rvert$ per $n \ge 2$.
3. Usa la @prop:cpl-geometric-steps per dimostrare che $(a_n)$ converge, e trova il suo limite.
:::

::: exercise exr:cpl-nested-roots {level=2}
Sia $c > 0$, $a_1 = \sqrt{c}$ e $a_{n+1} = \sqrt{c + a_n}$. Dimostra che $(a_n)$ converge a $\tfrac12 (1 + \sqrt{1 + 4c})$. Per $c = 2$ questo è l'@ex:cpl-sqrt-recursion con un altro punto di partenza. Qual è il limite per $c = 6$ e per $c = 12$?
:::

::: exercise exr:cpl-subsequence-tests {level=2}
1. Sia $(a_n)$ monotona e sia una sua sottosuccessione convergente a $L$. Dimostra che $a_n \to L$.
2. Sia $(a_n)$ limitata e supponi che ogni sottosuccessione convergente tenda allo stesso $L$. Dimostra che $a_n \to L$. Suggerimento: se non fosse così, trova un $\varepsilon > 0$ e una sottosuccessione che resta a distanza almeno $\varepsilon$ da $L$, e applicale il @thm:bolzano-weierstrass.
3. Dimostra con un esempio che la parte 2 non vale per successioni non limitate.
:::

::: exercise exr:cpl-limsup-sum {level=3}
Siano $(a_n)$ e $(b_n)$ limitate.

1. Dimostra che $\limsup (a_n + b_n) \le \limsup a_n + \limsup b_n$.
2. Fai un esempio in cui la disuguaglianza è stretta.
3. Dimostra che l'uguaglianza vale se $(b_n)$ converge.
4. Dimostra che $\liminf a_n = -\limsup (-a_n)$.
:::

::: exercise exr:cpl-subsequential-limits {level=3}
Sia $(a_n)$ limitata e sia $E$ l'insieme di tutti i limiti delle sottosuccessioni convergenti di $(a_n)$.

1. Trova $E$ per $a_n = (-1)^n (1 + 1/n)$, per $a_n = 1/n$ e per la successione dell'@exr:cpl-limsup-compute, parte 3.
2. Dimostra che $\limsup a_n$ è il massimo elemento di $E$.
3. Dimostra che $E$ è chiuso: se $x_k \in E$ per ogni $k$ e $x_k \to x$, allora $x \in E$.
4. Trova una successione con $E = [0, 1]$.
:::

::: exercise exr:cpl-mct-implies-complete {level=3}
Sia $F$ un campo ordinato con la proprietà archimedea, in cui ogni successione crescente limitata superiormente converge. Dimostra che $F$ è completo: ogni insieme non vuoto $A \subseteq F$ limitato superiormente ha un estremo superiore.
:::

::: exercise exr:cpl-cauchy-implies-complete {level=3}
Sia $F$ un campo ordinato con la proprietà archimedea, in cui ogni successione di Cauchy converge. Dimostra che $F$ è completo. Usa gli intervalli dell'@exr:cpl-mct-implies-complete.
:::

::: exercise exr:cpl-root-test-limsup {level=3}
Sia $a_n \ge 0$ e $q = \limsup \sqrt[n]{a_n}$, con $q$ finito.

1. Dimostra che $\sum a_n$ converge se $q < 1$ e diverge se $q > 1$. Usa la @prop:limsup-characterization.
2. Sia $a_n = 2^{-n}$ per $n$ pari e $a_n = 3^{-n}$ per $n$ dispari. Dimostra che $\sqrt[n]{a_n}$ non ha limite, trova $q$ e stabilisci se $\sum a_n$ converge.
:::

::: exercise exr:cpl-sin-n-dense {level=4 source=hardy2008}
Dimostra che ogni numero $y \in [-1, 1]$ è il limite di una sottosuccessione di $(\sin n)$. In particolare $\limsup \sin n = 1$ e $\liminf \sin n = -1$. Puoi usare il fatto che $\pi$ è irrazionale, come dimostra il Capitolo 16. Il passo principale è un caso del teorema di Kronecker del 1884 [@hardy2008, Capitolo 23]: i numeri $n - 2\pi m$, per interi $n \ge 1$ e $m$, si avvicinano arbitrariamente a ogni numero reale. Parti dal principio dei cassetti: tra le parti frazionarie di $k / (2\pi)$ per $k = 1, \dots, N + 1$, due distano meno di $1/N$.
:::

## Parliamone

- Spiega a un amico perché il teorema della convergenza monotona non vale in $\mathbb{Q}$. Usa come esempio i numeri di Erone $\tfrac32, \tfrac{17}{12}, \tfrac{577}{408}$.
- L'interesse composto dà $(1 + 1/n)^n$. Discuti quanto paga la banca se accredita gli interessi ogni secondo, e perché l'importo non cresce senza limite.
- La dimostrazione del @thm:bolzano-weierstrass per bisezione non fornisce un metodo per calcolare il limite. Discuti se una dimostrazione di questo tipo sia altrettanto utile di una che calcola. Un computer può eseguire la dimostrazione?
- Confronta le tre forme di completezza di questo capitolo: convergenza monotona, Bolzano-Weierstrass e criterio di Cauchy. Quale sceglieresti come assioma, e perché?
- Un piccolo progetto: esegui l'iterazione di Erone in virgola mobile per $\sqrt{2}$ e osserva l'errore $x_n^2 - 2$. Dopo quanti passi smette di diminuire, e perché?
