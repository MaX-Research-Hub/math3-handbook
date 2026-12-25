---
title: L'algebra dei limiti
source: content/N1-calculus/02-sequences/04-seq-limit-algebra.md
source_hash: "e940d572"
translator: agent
reviewed_by: ""
---

Dimostrare ogni limite dalla definizione è lento. Le regole di questa sezione costruiscono nuovi limiti a partire da limiti noti, e così $\varepsilon$ e $N$ compaiono una volta sola, nelle dimostrazioni delle regole.

::: theorem thm:limit-algebra (L'algebra dei limiti)
Sia $a_n \to a$ e $b_n \to b$, e sia $c \in \mathbb{R}$. Allora

1. $a_n + b_n \to a + b$;
2. $c\, a_n \to c\, a$;
3. $a_n b_n \to a b$;
4. se $b \neq 0$ e $b_n \neq 0$ per ogni $n$, allora $a_n / b_n \to a / b$.
:::

::: proof
1. Sia $\varepsilon > 0$. Scegliamo $N_1$ tale che $\lvert a_n - a \rvert < \varepsilon/2$ per $n \ge N_1$, e $N_2$ tale che $\lvert b_n - b \rvert < \varepsilon/2$ per $n \ge N_2$. Per $n \ge \max(N_1, N_2)$,
$$ \lvert (a_n + b_n) - (a + b) \rvert \le \lvert a_n - a \rvert + \lvert b_n - b \rvert < \varepsilon . $$

2. Se $c = 0$ la successione è costantemente 0. Altrimenti scegliamo $N$ tale che $\lvert a_n - a \rvert < \varepsilon / \lvert c \rvert$ per $n \ge N$; allora $\lvert c a_n - c a \rvert = \lvert c \rvert \lvert a_n - a \rvert < \varepsilon$.

3. Scriviamo
$$ a_n b_n - a b = a_n (b_n - b) + b (a_n - a) . $$ {#eq:seq-product-split}
Per la @prop:convergent-bounded esiste un $M > 0$ tale che $\lvert a_n \rvert \le M$ per ogni $n$. Sia $\varepsilon > 0$. Scegliamo $N_1$ tale che $\lvert b_n - b \rvert < \varepsilon / (2M)$ per $n \ge N_1$, e $N_2$ tale che $\lvert a_n - a \rvert < \varepsilon / (2 \lvert b \rvert + 1)$ per $n \ge N_2$. Per $n \ge \max(N_1, N_2)$,
$$ \lvert a_n b_n - a b \rvert \le M \lvert b_n - b \rvert + \lvert b \rvert \lvert a_n - a \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$

4. Per la parte 3 basta dimostrare che $1/b_n \to 1/b$. Prendiamo $\varepsilon = \lvert b \rvert / 2$ nella definizione: esiste un $N_1$ tale che $\lvert b_n - b \rvert < \lvert b \rvert / 2$ per $n \ge N_1$, e allora $\lvert b_n \rvert \ge \lvert b \rvert - \lvert b - b_n \rvert > \lvert b \rvert / 2$. Per questi $n$,
$$ \left\lvert \frac{1}{b_n} - \frac{1}{b} \right\rvert = \frac{\lvert b - b_n \rvert}{\lvert b_n \rvert \lvert b \rvert} < \frac{2}{\lvert b \rvert^2} \lvert b_n - b \rvert . $$
Dato $\varepsilon > 0$, scegliamo $N_2$ tale che $\lvert b_n - b \rvert < \varepsilon \lvert b \rvert^2 / 2$ per $n \ge N_2$. Per $n \ge \max(N_1, N_2)$ il membro di sinistra è minore di $\varepsilon$.
:::

::: lean thm:limit-algebra
:::

La dimostrazione della parte 3 divide l'errore del prodotto in due pezzi, ciascuno prodotto di un fattore limitato e di uno piccolo. La @fig:seq-limit-product rappresenta l'@eq:seq-product-split come aree.

::: figure fig:seq-limit-product {fig=n1-limit-product width=0.62}
La scomposizione dell'@eq:seq-product-split come aree, con $a = 2$, $b = 1.5$, $a_n = 2.3$, $b_n = 1.7$. La differenza $a_n b_n - a b = 0.91$ è la striscia $a_n (b_n - b) = 0.46$ in alto più la striscia $b (a_n - a) = 0.45$ a destra. Quando $a_n$ è vicino ad $a$ e $b_n$ è vicino a $b$, entrambe le strisce sono sottili.
:::

Per induzione su $k$, la parte 3 dà $a_n^k \to a^k$ per ogni $k \ge 1$. Con le parti 1 e 2, $p(a_n) \to p(a)$ per ogni polinomio $p$, e con la parte 4 lo stesso vale per i quozienti di polinomi il cui denominatore non è 0 in $a$.

::: example ex:seq-rational-limit (Un quoziente di polinomi in $n$)
Sia $a_n = (3n^2 + n)/(n^2 + 5)$. Né il numeratore né il denominatore convergono, quindi la parte 4 non si applica direttamente. Dividi entrambi per $n^2$:
$$ a_n = \frac{3 + 1/n}{1 + 5/n^2} . $$
Ora $1/n \to 0$, quindi $1/n^2 = (1/n)(1/n) \to 0$ per la parte 3, il numeratore tende a 3 e il denominatore a $1 \neq 0$. Per la parte 4, $a_n \to 3$. I termini lo confermano: $a_{10} = 310/105 \approx 2.952$ e $a_{100} = 30100/10005 \approx 3.0085$.
:::

Lo stesso procedimento funziona per ogni quoziente di polinomi in $n$: dividi per la potenza più alta di $n$ che compare al denominatore. Il limite è il quoziente dei coefficienti dominanti quando i gradi sono uguali, ed è 0 quando il numeratore ha grado minore.

::: pitfall pit:seq-algebra-needs-limits
Le regole richiedono che i limiti esistano. Le successioni $a_n = (-1)^n$ e $b_n = -(-1)^n$ sono entrambe divergenti, ma $a_n + b_n = 0$ converge; quindi non puoi dedurre la convergenza di $a_n$ dalla convergenza di una somma. Le regole non dicono nulla quando una successione non è limitata: $n \cdot (1/n) = 1$, $n \cdot (1/n^2) \to 0$ e $n^2 \cdot (1/n) = n$ diverge, quindi un «prodotto di $\infty$ per 0» non ha un valore fisso. La parte 4 richiede $b \neq 0$: con $a_n = 1/n$ e $b_n = 1/n^2$ entrambi i limiti sono 0, e $a_n/b_n = n$ diverge.
:::

::: check chk:seq-limit-algebra
1. Calcola $\lim (2n^3 - n)/(5n^3 + 4n^2 + 1)$ e $\lim (n + 7)/(n^2 - 3)$.
2. Supponiamo che $a_n \to 2$ con $a_n > 0$ per ogni $n$. Calcola il limite di $(a_n^2 + 1)/(a_n + 1)$ e indica le parti del @thm:limit-algebra che usi.
3. Trova successioni $a_n$ e $b_n$ divergenti tali che $a_n b_n \to 1$.
:::
