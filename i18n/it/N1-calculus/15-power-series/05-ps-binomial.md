---
title: La serie binomiale
source: content/N1-calculus/15-power-series/05-ps-binomial.md
source_hash: "72c92956"
translator: agent
reviewed_by: ""
---

Per un numero naturale $m$ il teorema del binomio dà $(1 + x)^m = \sum_{n=0}^m \binom{m}{n} x^n$ con
$$ \binom{m}{n} = \frac{m(m - 1) \cdots (m - n + 1)}{n!} . $$
Il numeratore ha senso per ogni $m$ reale. Per $m = -1$ la frazione vale $(-1)^n$, e $\sum (-1)^n x^n = (1 + x)^{-1}$ per $|x| < 1$. Quindi la formula funziona per l'esponente $-1$ come serie infinita. Questa sezione lo dimostra per ogni esponente razionale.

::: definition def:ps-binomial-series (Serie binomiale)
Per un numero reale $\alpha$ e un intero $n \ge 0$, il coefficiente binomiale è
$$ \binom{\alpha}{n} = \frac{\alpha(\alpha - 1) \cdots (\alpha - n + 1)}{n!} , \qquad \binom{\alpha}{0} = 1 . $$
La **serie binomiale** con esponente $\alpha$ è la serie di potenze $\sum_{n=0}^\infty \binom{\alpha}{n} x^n$.
:::

Per $\alpha = \frac12$ i coefficienti sono $1, \frac12, -\frac18, \frac{1}{16}, -\frac{5}{128}, \frac{7}{256}, \dots$, e per $\alpha = -\frac12$ sono $\binom{-1/2}{n} = (-1)^n \binom{2n}{n}/4^n$, cioè $1, -\frac12, \frac38, -\frac{5}{16}, \dots$. Per un numero naturale $\alpha = m$ il fattore $m - m$ annulla tutti i coefficienti con $n > m$, e la serie è il polinomio del teorema del binomio.

::: lemma lem:ps-binomial-radius (Raggio della serie binomiale)
Se $\alpha$ non è un numero naturale, la serie binomiale ha raggio 1.
:::

::: proof
Nessun fattore $\alpha - k$ è nullo, quindi tutti i coefficienti sono $\ne 0$, e
$$ \frac{\bigl|\binom{\alpha}{n+1}\bigr|}{\bigl|\binom{\alpha}{n}\bigr|} = \frac{|\alpha - n|}{n + 1} \to 1 . $$
La @prop:ps-ratio-radius dà $R = 1$.
:::

::: lean lem:ps-binomial-radius
:::

Per un razionale $\alpha = p/q$, con interi $p$ e $q \ge 1$, e per $x > -1$, scriviamo $(1 + x)^{p/q}$ per la radice $q$-esima positiva di $(1 + x)^p$, come nella @sec:int-inverse.

::: theorem thm:binomial-series (Serie binomiale)
Sia $\alpha = p/q$ razionale, con $p$ e $q \ge 1$ interi. Allora
$$ (1 + x)^{\alpha} = \sum_{n=0}^\infty \binom{\alpha}{n} x^n \qquad\text{per } |x| < 1 . $$ {#eq:ps-binomial}
:::

::: proof
Se $\alpha$ è un numero naturale, questo è il teorema del binomio. Altrimenti sia $B(x)$ la somma della serie su $(-1, 1)$, che esiste per il @lem:ps-binomial-radius.

Passo 1: $(1 + x) B'(x) = \alpha B(x)$. Per il @thm:power-series-differentiable, $B'(x) = \sum_{n \ge 0} (n + 1) \binom{\alpha}{n+1} x^n$, e $x B'(x) = \sum_{n \ge 0} n \binom{\alpha}{n} x^n$. Sommiamo le due serie. Il coefficiente di $x^n$ è
$$ (n + 1) \binom{\alpha}{n+1} + n \binom{\alpha}{n} = (\alpha - n) \binom{\alpha}{n} + n \binom{\alpha}{n} = \alpha \binom{\alpha}{n} , $$
poiché $(n + 1)\binom{\alpha}{n+1} = (\alpha - n)\binom{\alpha}{n}$ per definizione.

Passo 2: $B(x)^q = (1 + x)^p$. Sia $u(x) = B(x)^q (1 + x)^{-p}$ su $(-1, 1)$. La potenza $(1 + x)^{-p}$ con esponente intero ha derivata $-p(1 + x)^{-p-1}$, per il @thm:derivative-rules e la regola del quoziente quando $-p < 0$. Per la regola del prodotto, la regola della catena (@thm:chain-rule) e il passo 1,
$$ u'(x) = B(x)^{q-1} (1 + x)^{-p-1} \bigl( q (1 + x) B'(x) - p B(x) \bigr) = B(x)^{q-1} (1 + x)^{-p-1} (q\alpha - p) B(x) = 0 , $$
poiché $q\alpha = p$. Per la @prop:zero-derivative-constant, $u$ è costante su $(-1, 1)$, e $u(0) = B(0)^q = 1$. Quindi $B(x)^q = (1 + x)^p$.

Passo 3: $B(x) > 0$. Poiché $(1 + x)^p > 0$, il passo 2 dà $B(x) \ne 0$ su $(-1, 1)$. La funzione $B$ è continua per il @thm:ps-uniform, e $B(0) = 1 > 0$. Se $B(x) < 0$ in qualche $x$, il @thm:intermediate-value darebbe uno zero di $B$ tra 0 e $x$. Quindi $B(x) > 0$, e $B(x)$ è la radice $q$-esima positiva di $(1 + x)^p$.
:::

Il teorema vale per ogni $\alpha$ reale, con $(1 + x)^\alpha$ la potenza reale del Capitolo 16, e lì va bene la stessa dimostrazione con $u(x) = B(x)(1 + x)^{-\alpha}$. La @fig:ps-binomial disegna le somme parziali per $\alpha = \frac12$.

::: figure fig:ps-binomial {fig=n1-binomial-series width=1}
La serie binomiale per $\sqrt{1 + x}$. Le somme parziali di grado 1, 2, 5 e 10 approssimano $\sqrt{1 + x}$ su $(-1, 1)$, lentamente vicino a $x = -1$, dove il grafico ha una tangente verticale. Per $x > 1$ si allontanano dalla funzione, che lì è liscia.
:::

::: example ex:ps-sqrt2 (La radice quadrata di 2)
Per $x = 1$ la serie per $\sqrt 2$ converge lentamente. Un punto di partenza migliore è $2 = \frac{49}{25} \cdot \frac{50}{49}$, che dà
$$ \sqrt 2 = \frac75 \sqrt{1 + \tfrac{1}{49}} = \frac75 \Bigl(1 + \frac{1}{2 \cdot 49} - \frac{1}{8 \cdot 49^2} + \frac{1}{16 \cdot 49^3} - \cdots\Bigr) . $$
Da $n = 1$ in poi, i termini si alternano di segno e decrescono in valore assoluto, poiché il rapporto tra due termini è $\frac{|1/2 - n|}{n + 1} \cdot \frac{1}{49} < 1$. Quindi per il @thm:alternating-series-test l'errore dopo il termine di grado $n$ è al massimo il valore assoluto del termine successivo, moltiplicato per $\frac75$.

| $n$ | $\frac75 S_n$ | errore | stima |
| --- | --- | --- | --- |
| 1 | $1.414285714\dots$ | $7.2 \times 10^{-5}$ | $7.3 \times 10^{-5}$ |
| 2 | $1.414212827\dots$ | $7.3 \times 10^{-7}$ | $7.4 \times 10^{-7}$ |
| 3 | $1.414213571\dots$ | $9.4 \times 10^{-9}$ | $9.5 \times 10^{-9}$ |
| 4 | $1.414213562\dots$ | $1.3 \times 10^{-10}$ | $1.4 \times 10^{-10}$ |

Ogni termine fa guadagnare circa due cifre, perché ogni termine ha un fattore $\frac{1}{49}$ in più.
:::

Fuori da $[-1, 1]$ la serie diverge per il @lem:ps-binomial-radius, a meno che $\alpha$ non sia un numero naturale, benché $(1 + x)^\alpha$ sia liscia per ogni $x > -1$. Per calcolare la radice di un numero grande, prima porta il numero vicino a 1, come nell'@ex:ps-sqrt2.

::: pitfall pit:ps-binomial-coefficient
Se $\alpha$ non è un numero naturale, $\binom{\alpha}{n}$ non è un numero di sottoinsiemi e può essere negativo. Calcolalo con la regola $\binom{\alpha}{n+1} = \binom{\alpha}{n} \frac{\alpha - n}{n + 1}$, non con i fattoriali.
:::

::: check chk:ps-binomial
1. Scrivi i primi quattro termini della serie binomiale per $(1 + x)^{1/3}$.
2. Usa la serie per $(1 + x)^{-1/2}$ per dare i primi tre termini di una serie di potenze per $1/\sqrt{1 - x^2}$.
3. Perché la serie per $\sqrt{1 + x}$ non dà $\sqrt{10}$ per $x = 9$? Come puoi riscrivere $\sqrt{10}$ in modo che la serie lo dia?
:::
