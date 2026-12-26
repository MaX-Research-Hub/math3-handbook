---
title: Successioni di Cauchy in uno spazio metrico
source: content/N3-real-analysis/03-complete-spaces/01-cmpl-cauchy.md
source_hash: "654e3dd9"
translator: agent
reviewed_by: ""
---

Una successione converge quando i suoi termini si avvicinano a un punto. La definizione di successione di Cauchy chiede meno: i termini devono avvicinarsi tra loro. Non si menziona alcun limite, così possiamo verificarla dentro lo spazio senza conoscere un punto candidato. In questo capitolo $(X, d)$ è uno spazio metrico.

::: definition def:cmpl-cauchy (Successione di Cauchy)
Una successione $(x_n)$ in $X$ è una **successione di Cauchy** quando per ogni $\varepsilon > 0$ esiste un $N$ tale che
$$ d(x_m, x_n) < \varepsilon \quad \text{per ogni } m, n \ge N . $$
:::

::: lean def:cmpl-cauchy
:::

Per la distanza usuale su $\mathbb{R}$ questa è la definizione di N1 (@def:cauchy-sequence). A parole, la coda della successione da $N$ in poi ha diametro al più $\varepsilon$. In particolare, tutti i termini $x_n$ con $n \ge N$ appartengono alla palla di raggio $\varepsilon$ centrata in $x_N$, come nella @fig:cmpl-cauchy-tail.

::: figure fig:cmpl-cauchy-tail {fig=n3-cmpl-cauchy-tail width=0.6}
Una successione di Cauchy nel piano. I termini ruotano attorno a un punto e convergono verso di esso. Dall'indice $N$ in poi, tutti i termini appartengono alla palla colorata di raggio $\varepsilon$ centrata in $x_N$, e per un $\varepsilon$ più piccolo funziona un $N$ più grande.
:::

I primi fatti sulle successioni di Cauchy di numeri reali valgono in ogni spazio metrico, con le stesse dimostrazioni.

::: proposition prop:cmpl-cauchy-bounded (Successioni di Cauchy e limiti)
Sia $(x_n)$ una successione in $X$.

1. Se $(x_n)$ converge, allora è una successione di Cauchy.
2. Se $(x_n)$ è una successione di Cauchy, allora l'insieme dei suoi termini è limitato.
3. Se $(x_n)$ è una successione di Cauchy e una sua sottosuccessione converge a $x$, allora $x_n \to x$.
:::

::: proof
Per il punto 1, sia $x_n \to x$ e $\varepsilon > 0$. Esiste un $N$ tale che $d(x_n, x) < \varepsilon/2$ per $n \ge N$. Per $m, n \ge N$ la disuguaglianza triangolare dà $d(x_m, x_n) \le d(x_m, x) + d(x, x_n) < \varepsilon$.

Per il punto 2, prendiamo $\varepsilon = 1$ e un $N$ che funzioni per esso. Allora $d(x_n, x_N) < 1$ per $n \ge N$. Sia $r$ maggiore di $1$ e maggiore di ciascuno dei finiti numeri $d(x_n, x_N)$ con $n < N$. Tutti i termini appartengono a $B(x_N, r)$.

Per il punto 3, sia $x_{n_k} \to x$ e $\varepsilon > 0$. Scegliamo $N$ tale che $d(x_m, x_n) < \varepsilon/2$ per $m, n \ge N$, e poi $k$ tale che $n_k \ge N$ e $d(x_{n_k}, x) < \varepsilon/2$. Per $n \ge N$ si ottiene $d(x_n, x) \le d(x_n, x_{n_k}) + d(x_{n_k}, x) < \varepsilon$.
:::

::: lean prop:cmpl-cauchy-bounded
:::

Il viceversa del punto 1 non vale in molti spazi, e questa mancanza è l'oggetto del capitolo.

::: example ex:cmpl-cauchy-examples (Successioni di Cauchy con e senza limiti)
1. In $\mathbb{Q}$ con la distanza usuale, sia $a_n$ l'approssimazione decimale di $\sqrt 2$ per difetto con $n - 1$ cifre dopo la virgola, come nella @fig:cmpl-opening. Allora $a_n \le a_m < a_n + 10^{1 - n}$ per $m \ge n$, quindi $|a_m - a_n| < 10^{1-n}$, e $(a_n)$ è una successione di Cauchy in $\mathbb{Q}$. In $\mathbb{R}$ converge a $\sqrt 2$. Se avesse un limite $q$ in $\mathbb{Q}$, allora $q$ sarebbe anche il suo limite in $\mathbb{R}$, e per l'unicità del limite $q = \sqrt 2$. Questo contraddice il @thm:no-rational-square-two. Quindi $(a_n)$ non ha limite in $\mathbb{Q}$.
2. In uno spazio discreto, prendiamo $\varepsilon = 1$. Una successione di Cauchy soddisfa allora $d(x_m, x_n) < 1$, cioè $x_m = x_n$, per $m, n \ge N$. Quindi le successioni di Cauchy sono le successioni che sono costanti da un certo punto in poi, e ciascuna di esse converge.
3. In $\mathbb{Q}$ con la distanza 2-adica, le somme parziali $s_n = 2^n - 1$ dell'@ex:ms-2-adic-series hanno $|s_m - s_n|_2 = |2^n (2^{m - n} - 1)|_2 = 2^{-n}$ per $m > n$. Quindi $(s_n)$ è una successione di Cauchy, e converge a $-1$.
4. Su $\mathbb{R}$ prendiamo la metrica $d(x, y) = |\arctan x - \arctan y|$. La successione $x_n = n$ ha $d(x_m, x_n) \le \tfrac{\pi}{2} - \arctan N$ per $m, n \ge N$, quindi è una successione di Cauchy rispetto a $d$. Non ha limite: un limite $x$ richiederebbe $\arctan n \to \arctan x$, mentre $\arctan n \to \tfrac{\pi}{2}$ e $\arctan x < \tfrac{\pi}{2}$.
:::

Il punto 4 mostra che le successioni di Cauchy dipendono dalla metrica e non soltanto dai suoi insiemi aperti. La metrica $d$ di quel punto è equivalente alla metrica usuale (@exr:mtop-arctan-metric), quindi le due metriche hanno le stesse successioni convergenti, ma $x_n = n$ è una successione di Cauchy solo rispetto a $d$. Metriche confrontabili si comportano meglio. Se $c\, d \le d' \le C\, d$ come nell'@eq:ms-comparable, allora $d'(x_m, x_n) < \varepsilon$ segue da $d(x_m, x_n) < \varepsilon / C$. Quindi ogni successione di Cauchy rispetto a $d$ è una successione di Cauchy rispetto a $d'$, e il viceversa vale nello stesso modo. In particolare, le metriche $d_1$, $d_2$ e $d_\infty$ su $\mathbb{R}^m$ hanno le stesse successioni di Cauchy.

Una successione i cui passi decrescono come una successione geometrica è una successione di Cauchy. Questo criterio è spesso il modo più rapido per dimostrare la proprietà, e ritorna per i numeri 5-adici della @sec:cmpl-reals-padics e nelle contrazioni del Capitolo 8.

::: proposition prop:cmpl-geometric-steps (Passi geometrici)
Siano $C \ge 0$ e $0 \le r < 1$, e sia $d(x_n, x_{n+1}) \le C r^n$ per ogni $n$. Allora $(x_n)$ è una successione di Cauchy, e $d(x_n, x_m) \le C r^n / (1 - r)$ per $m > n$.
:::

::: proof
Per $m > n$, applicando la disuguaglianza triangolare $m - n - 1$ volte e usando la somma di una serie geometrica si ottiene
$$ d(x_n, x_m) \le \sum_{k=n}^{m-1} d(x_k, x_{k+1}) \le C \sum_{k=n}^{m-1} r^k \le \frac{C r^n}{1 - r} . $$
Il secondo membro tende a $0$ al crescere di $n$, quindi per ogni $\varepsilon > 0$ esiste un $N$ tale che $C r^N / (1 - r) < \varepsilon$, e allora $d(x_n, x_m) < \varepsilon$ per $m > n \ge N$.
:::

::: lean prop:cmpl-geometric-steps
:::

Il criterio chiede che la somma delle limitazioni sui passi sia finita. Passi piccoli non bastano: le somme parziali $1 + \tfrac12 + \dots + \tfrac1n$ della serie armonica hanno passi $\tfrac{1}{n+1} \to 0$, e non formano una successione di Cauchy in $\mathbb{R}$.

::: check chk:cmpl-cauchy
1. $x_n = \sqrt n$ è una successione di Cauchy in $\mathbb{R}$? I suoi passi $\sqrt{n+1} - \sqrt n$ tendono a $0$.
2. In $\mathbb{Q}$ con la distanza 3-adica, è $x_n = 3^n$ una successione di Cauchy? E $y_n = 3^{-n}$?
3. In $C[0, 1]$ con la distanza uniforme, dimostra che $f_n(x) = \sum_{k=1}^n x^k / k!$ è una successione di Cauchy usando la @prop:cmpl-geometric-steps o una limitazione diretta.
:::
