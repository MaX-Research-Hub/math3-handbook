---
title: La somma dei reciproci dei numeri primi
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/06-cheb-reciprocals.md
source_hash: "f1fa22c7"
translator: agent
reviewed_by: ""
---

I quadrati sono rari tra gli interi, e $\sum 1/n^2$ converge. I numeri primi sono molto più frequenti. Nel 1737 Eulero dimostrò che la somma di $1/p$ sui numeri primi è infinita, e scrisse che si comporta come il logaritmo di $\sum 1/n$ [@euler1737]. La dimostrazione qui sotto segue la sua idea e dà una stima esplicita.

::: proposition prop:cheb-reciprocals (La divergenza di Eulero)
Per ogni reale $x \geq 2$,
$$
\sum_{p \leq x} \frac{1}{p} > \log \log x - 1 .
$$
Quindi la somma di $1/p$ su tutti i numeri primi diverge.
:::

::: proof
Sia $P(x) = \prod_{p \leq x} (1 - 1/p)^{-1}$. Ogni fattore è una serie geometrica, $(1 - 1/p)^{-1} = \sum_{k \geq 0} p^{-k}$. Moltiplica queste serie, che sono in numero finito. Ogni termine del prodotto è $1/m$ per un numero $m$ i cui fattori primi sono tutti al più $x$. Per la fattorizzazione unica (@thm:fundamental-theorem-arithmetic), ogni $m$ di questo tipo compare una volta. Ogni $m \leq x$ è un numero di questo tipo, quindi per il @lem:arf-harmonic,
$$
P(x) \geq \sum_{m \leq x} \frac{1}{m} > \log x .
$$
Per $0 \leq t \leq 1/2$,
$$
-\log(1 - t) = t + \frac{t^2}{2} + \frac{t^3}{3} + \cdots \leq t + \frac{t^2}{2}(1 + t + t^2 + \cdots) = t + \frac{t^2}{2(1 - t)} \leq t + t^2 .
$$
Prendi il logaritmo di $P(x)$ e applica questa disuguaglianza con $t = 1/p$:
$$
\log \log x < \log P(x) = \sum_{p \leq x} -\log\Big(1 - \frac1p\Big) \leq \sum_{p \leq x} \frac1p + \sum_{p \leq x} \frac{1}{p^2} .
$$
L'ultima somma è minore di $\sum_{n \geq 2} \frac{1}{n(n - 1)} = 1$, e questo dimostra la stima.
:::

La @fig:cheb-reciprocals confronta la somma con $\log \log x$. La differenza si stabilizza rapidamente. È $0.342$ per $x = 10$, $0.276$ per $x = 100$ e $0.2615$ per $x = 10^6$.

::: figure fig:cheb-reciprocals {fig=t1-cheb-reciprocals width=0.85}
La somma $\sum_{p \leq x} 1/p$ per $x \leq 10^6$, su scala logaritmica in $x$, rispetto a $\log \log x + 0.2615$ (curva continua) e alla stima dal basso $\log \log x - 1$ della @prop:cheb-reciprocals (tratteggiata).
:::

Nel 1874 Mertens dimostrò che la differenza ha un limite [@mertens1874]:
$$
\sum_{p \leq x} \frac{1}{p} = \log \log x + M + E(x), \qquad |E(x)| \leq \frac{c}{\log x} ,
$$
con una costante $c$ e la costante di Meissel-Mertens $M = 0.2614972\ldots$. La somma cresce così lentamente che supera 3 per la prima volta al primo $5195977$, e supera 4 solo vicino a $x = 2 \cdot 10^{18}$.

La proposizione dà una seconda dimostrazione che i numeri primi sono infiniti. Dice di più: i numeri primi non sono tanto rari quanto i quadrati, né quanto le potenze di 2. Erdős trovò nel 1938 una dimostrazione della divergenza che si limita a contare interi [@erdos1938]. L'@exr:cheb-erdos-reciprocals la segue.

::: check chk:cheb-reciprocals
1. Calcola $\sum_{p \leq 30} 1/p$ e confrontalo con $\log \log 30 - 1$ e $\log \log 30 + M$.
2. Dimostra che $\prod_{p \leq x}(1 - 1/p) < 1/\log x$ per $x \geq 2$.
3. Perché $\sum_{p} 1/p^2$ converge?
:::
