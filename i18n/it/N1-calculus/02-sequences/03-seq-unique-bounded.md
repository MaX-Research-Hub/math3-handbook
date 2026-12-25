---
title: Unicità e limitatezza
source: content/N1-calculus/02-sequences/03-seq-unique-bounded.md
source_hash: "ad8cb8fe"
translator: agent
reviewed_by: ""
---

La notazione $\lim a_n = L$ tratta il limite come un unico numero. Prima di usarla dobbiamo sapere che una successione non può tendere a due numeri diversi.

::: theorem thm:limit-unique (Unicità del limite)
Se $a_n \to L$ e $a_n \to M$, allora $L = M$.
:::

::: proof
Supponiamo che $L \neq M$ e sia $\varepsilon = \lvert L - M \rvert / 2 > 0$. Poiché $a_n \to L$, esiste un $N_1$ tale che $\lvert a_n - L \rvert < \varepsilon$ per $n \ge N_1$. Poiché $a_n \to M$, esiste un $N_2$ tale che $\lvert a_n - M \rvert < \varepsilon$ per $n \ge N_2$. Prendiamo $n = \max(N_1, N_2)$. Per la disuguaglianza triangolare,
$$ \lvert L - M \rvert \le \lvert L - a_n \rvert + \lvert a_n - M \rvert < 2 \varepsilon = \lvert L - M \rvert , $$
il che è impossibile. Quindi $L = M$.
:::

::: lean thm:limit-unique
:::

La @fig:seq-limit-unique mostra l'idea. Le due fasce di semiampiezza $\lvert L - M \rvert / 2$ non si intersecano, e una coda della successione non può stare in entrambe contemporaneamente.

::: figure fig:seq-limit-unique {fig=n1-limit-unique width=1}
Due limiti candidati $L = 1$ e $M = 2$ con le fasce aperte di semiampiezza $\tfrac12$ attorno a ciascuno; le fasce hanno in comune solo il bordo, la retta di quota $1.5$, che non appartiene a nessuna delle due. La successione $a_n = 1 + 1/n$ sta nella fascia attorno a $L$ da $n = 3$ in poi, quindi nessuna sua coda sta nella fascia attorno a $M$.
:::

## Successioni limitate

::: definition def:bounded-sequence (Successione limitata)
Una successione $(a_n)$ è una **successione limitata** se esiste un numero $M$ tale che $\lvert a_n \rvert \le M$ per ogni $n$. È limitata superiormente se esiste un $B$ tale che $a_n \le B$ per ogni $n$, e limitata inferiormente se esiste un $b$ tale che $a_n \ge b$ per ogni $n$.
:::

Quindi $(a_n)$ è limitata esattamente quando il suo insieme dei valori è un insieme limitato nel senso della @def:reals-bounded. Le successioni $1/n$ e $(-1)^n$ sono limitate, con $M = 1$. La successione $n^2$ è limitata inferiormente da 0 ma non limitata superiormente.

::: proposition prop:convergent-bounded (Le successioni convergenti sono limitate)
Ogni successione convergente è limitata.
:::

::: proof
Sia $a_n \to L$. Prendiamo $\varepsilon = 1$ nella definizione: esiste un $N$ tale che $\lvert a_n - L \rvert < 1$ per $n \ge N$. Per questi $n$,
$$ \lvert a_n \rvert = \lvert (a_n - L) + L \rvert \le \lvert a_n - L \rvert + \lvert L \rvert < 1 + \lvert L \rvert . $$
Restano solo i termini $a_1, \dots, a_{N-1}$, che sono in numero finito. Sia
$$ M = \max \bigl( \lvert a_1 \rvert, \dots, \lvert a_{N-1} \rvert, \; 1 + \lvert L \rvert \bigr) . $$
Allora $\lvert a_n \rvert \le M$ per ogni $n$.
:::

::: example ex:seq-bound-numbers (La limitazione con i numeri)
Sia $a_n = 1 + 6(-1)^n/n$. I suoi termini sono $-5, 4, -1, 2.5, -0.2, 2, \dots$ e $a_n \to 1$, poiché $\lvert a_n - 1 \rvert = 6/n$. Con $\varepsilon = 1$ serve $6/n < 1$, quindi $N = 7$, e da lì in poi $\lvert a_n \rvert < 2$. I sei termini precedenti hanno valori assoluti $5, 4, 1, 2.5, 0.2, 2$, quindi la dimostrazione dà $M = 5$. La @fig:seq-bounded-sequence mostra la fascia e la limitazione.
:::

::: figure fig:seq-bounded-sequence {fig=n1-bounded-sequence width=1}
La limitazione della @prop:convergent-bounded per $a_n = 1 + 6(-1)^n/n$. Da $N = 7$ in poi ogni termine sta nella fascia da $L - 1 = 0$ a $L + 1 = 2$. I sei termini precedenti sono trattati uno per uno, e il più grande dei loro valori assoluti, 5, dà la limitazione $M = 5$.
:::

Il viceversa non vale: $(-1)^n$ è limitata e diverge (@ex:seq-alternating-diverges). La forma contronominale è utile come criterio: una successione non limitata diverge, quindi $n^2$, $2^n$ e $(-1)^n n$ divergono tutte.

::: check chk:seq-unique-bounded
1. In quale punto della dimostrazione del @thm:limit-unique si usa che $\varepsilon > 0$?
2. Trova una limitazione $M$ per $a_n = (n + 10)/(2n - 1)$ con il metodo della dimostrazione, con $L = \tfrac12$.
3. Dai un esempio di successione limitata, non convergente, che assume tre valori.
:::
