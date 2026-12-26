---
title: Gli insiemi connessi della retta
source: content/N3-real-analysis/06-connectedness/02-mcon-intervals.md
source_hash: "42ba3349"
translator: agent
reviewed_by: ""
---

N1 chiama convesso un insieme $S \subseteq \mathbb{R}$ quando $x < z < y$ con $x, y \in S$ comporta sempre $z \in S$. Lì, dopo il @cor:int-image-interval, si mostra che gli insiemi non vuoti con questa proprietà sono esattamente gli intervalli della @def:reals-interval. Qui troviamo che sono anche gli insiemi connessi.

::: theorem thm:mcon-intervals (Gli insiemi connessi della retta)
Un sottoinsieme non vuoto di $\mathbb{R}$ è connesso esattamente quando è un intervallo.
:::

::: proof
*Gli insiemi connessi sono intervalli.* Sia $A \subseteq \mathbb{R}$ connesso. Prendiamo $x, y \in A$ e $z$ con $x < z < y$. Se $z \notin A$, allora gli insiemi aperti $(-\infty, z)$ e $(z, \infty)$ separano $A$: sono disgiunti, coprono $A$ e contengono rispettivamente $x$ e $y$. Quindi $z \in A$ e $A$ è un intervallo.

*Gli intervalli sono connessi.* Sia $I$ un intervallo e supponiamo che $(U, V)$ sia una separazione del sottospazio $I$. Prendiamo $a \in U$ e $b \in V$. Se $b < a$, scambiamo i nomi di $U$ e $V$, in modo che $a < b$. Allora $[a, b] \subseteq I$. Sia
$$ S = \{ t \in [a, b] : [a, t] \subseteq U \} . $$
L'insieme $S$ contiene $a$ ed è limitato superiormente da $b$, quindi ha un estremo superiore $s$ per la @def:reals-supremum, e $a \le s \le b$. Quindi $s \in I$, e $s$ appartiene a $U$ oppure a $V$. Poiché $U$ e $V$ sono aperti in $I$, esiste un $\varepsilon > 0$ tale che i punti di $[a, b]$ in $(s - \varepsilon, s + \varepsilon)$ appartengono tutti allo stesso insieme di $s$. La @fig:mcon-supremum-proof mostra i due casi.

*Il caso $s \in U$.* Allora $s < b$, poiché $b \in V$. Per la @prop:reals-sup-approx esiste un $t \in S$ con $t > s - \varepsilon$, e quindi $[a, t] \subseteq U$. I punti di $[t, s']$, con $s' = \min(s + \varepsilon/2, b)$, appartengono a $(s - \varepsilon, s + \varepsilon)$, e quindi a $U$. Dunque $[a, s'] \subseteq U$ e $s' \in S$. Ma $s' > s$, e $s$ è un maggiorante di $S$.

*Il caso $s \in V$.* Allora $s > a$, poiché $a \in U$. Per la @prop:reals-sup-approx esiste un $t \in S$ con $s - \varepsilon < t \le s$. Poiché $t \in S$, il punto $t$ appartiene a $U$. Poiché $t \in [a, b] \cap (s - \varepsilon, s + \varepsilon)$, appartiene a $V$. Ma $U$ e $V$ sono disgiunti.

Entrambi i casi sono impossibili, quindi $I$ non ammette separazioni.
:::

::: lean thm:mcon-intervals
:::

::: figure fig:mcon-supremum-proof {fig=n3-mcon-supremum-proof width=0.85}
I due casi della dimostrazione. Il segmento spesso da $a$ a $s$ è l'insieme $S$, che sta in $U$. In alto: se $s \in U$, un intorno di $s$ sta in $U$ e $S$ oltrepassa $s$. In basso: se $s \in V$, un intorno di $s$ sta in $V$ e incontra $S$.
:::

La dimostrazione usa la completezza di $\mathbb{R}$ tramite l'estremo superiore. Lo stesso insieme $S$ in $\mathbb{Q}$ può non avere un estremo superiore in $\mathbb{Q}$, e l'@ex:mcon-not-connected ha trovato una separazione di $\mathbb{Q}$ in $\sqrt 2$.

In particolare $\mathbb{R}$ è connesso. Quindi gli unici sottoinsiemi di $\mathbb{R}$ che sono aperti e chiusi sono $\emptyset$ e $\mathbb{R}$, per la @prop:mcon-two-values. Un singolo punto è un intervallo $[a, a]$, ed è connesso.

Il teorema dei valori intermedi ora vale su ogni spazio connesso. La dimostrazione usa solo la definizione, senza estremo superiore.

::: corollary cor:mcon-ivt (Teorema dei valori intermedi)
Sia $X$ uno spazio metrico connesso e sia $f \colon X \to \mathbb{R}$ continua. Se $x, y \in X$ e $c$ è compreso tra $f(x)$ e $f(y)$, allora $f(z) = c$ per qualche $z \in X$.
:::

::: proof
Supponiamo che $f$ non assuma il valore $c$. Gli insiemi
$$ U = f^{-1}\big( (-\infty, c) \big) , \qquad V = f^{-1}\big( (c, \infty) \big) $$
sono aperti per il @thm:mcont-open-preimage, sono disgiunti e coprono $X$. Uno di essi contiene $x$ e l'altro contiene $y$, a meno che $c = f(x)$ oppure $c = f(y)$, e in tal caso $c$ è un valore di $f$. Quindi $(U, V)$ è una separazione di $X$, il che è impossibile.
:::

::: lean cor:mcon-ivt
:::

Con $X = [a, b]$, che è connesso per il @thm:mcon-intervals, si ottiene il @thm:intermediate-value di N1. Il lavoro della dimostrazione di N1 è ora nel teorema sugli intervalli, e il corollario stesso è un breve ragionamento con le controimmagini.

Il corollario non vale senza connessione. Su $X = \{ x \in \mathbb{Q} : 0 \le x \le 2 \}$ la funzione continua $f(x) = x^2$ assume i valori $0$ e $4$, ma non il valore $2$.

::: check chk:mcon-intervals
1. Quali di questi insiemi sono connessi: $\{ 0 \}$, $\mathbb{Q} \cap [0, 1]$, $[0, 1] \setminus \{ \tfrac12 \}$, $\mathbb{R} \setminus \mathbb{Q}$?
2. Nella dimostrazione del @thm:mcon-intervals, perché $s$ è un punto di $I$?
3. Sia $f \colon [0, 1] \to \mathbb{R}$ continua con $f(0) = -1$ e $f(1) = 1$. Usa il @cor:mcon-ivt per dimostrare che $f(x) = 0$ per qualche $x$.
:::
