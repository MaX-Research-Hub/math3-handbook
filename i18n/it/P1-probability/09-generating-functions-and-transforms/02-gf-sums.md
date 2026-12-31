---
title: Somme di variabili indipendenti
source: content/P1-probability/09-generating-functions-and-transforms/02-gf-sums.md
source_hash: "13f134bb"
translator: agent
reviewed_by: ""
---

Lancia due dadi equilibrati e siano $X$ e $Y$ i due numeri. La somma $X + Y$ vale 7 per le sei coppie $(1, 6), (2, 5), \ldots, (6, 1)$, quindi $\mathbb{P}(X + Y = 7) = \frac{6}{36}$. Moltiplica ora le fgp dei due dadi:
$$ G(s)^2 = \tfrac{1}{36} (s + s^2 + \cdots + s^6)(s + s^2 + \cdots + s^6) . $$
Quando sviluppiamo il prodotto, ogni coppia $(i, j)$ dà un termine $s^i s^j = s^{i+j}$. Quindi il coefficiente di $s^7$ conta le coppie con somma 7, ed è $\frac{6}{36}$. Ogni coefficiente di $G(s)^2$ è una probabilità della somma. La @fig:gf-sum-of-dice mostra questo conteggio e le leggi che si ottengono per le somme di due e tre dadi.

::: figure fig:gf-sum-of-dice (Somme di dadi come prodotti di fgp) {fig=p1-sum-of-dice-pgf width=1}
Somme di dadi come prodotti di fgp. (a) I 36 prodotti $s^i s^j$ dello sviluppo di $(s + \cdots + s^6)^2$, con l'esponente $i + j$ in ogni cella. Le sei celle con esponente 7 stanno su una diagonale, in colore. (b) I coefficienti di $G(s)^2$, la legge della somma di due dadi. (c) I coefficienti di $G(s)^3$, la legge della somma di tre dadi, con i valori massimi $\frac{27}{216}$ in 10 e 11.
:::

## La regola del prodotto

I dadi sono un esempio di una regola generale. Per variabili indipendenti, la fgp della somma è il prodotto delle fgp.

::: theorem thm:pgf-sum-independent (La fgp di una somma di variabili indipendenti)
Siano $X$ e $Y$ variabili aleatorie indipendenti a valori in $\{0, 1, 2, \ldots\}$. Allora
$$ G_{X+Y}(s) = G_X(s) \, G_Y(s) $$
per ogni $s$ per cui tutte e due le fgp convergono assolutamente, e in particolare per $|s| \le 1$.
:::

::: proof
Siano $p_k = \mathbb{P}(X = k)$ e $r_j = \mathbb{P}(Y = j)$. L'evento $\{X + Y = n\}$ è l'unione disgiunta degli eventi $\{X = k, Y = n - k\}$ per $k = 0, \ldots, n$. Per indipendenza (@def:independent-random-variables),
$$ \mathbb{P}(X + Y = n) = \sum_{k=0}^{n} p_k \, r_{n-k} . $$
Questo è il coefficiente di $s^n$ nel prodotto delle serie $\sum p_k s^k$ e $\sum r_j s^j$. Dove tutte e due le serie convergono assolutamente, la loro serie prodotto converge assolutamente al prodotto delle somme (@prop:ps-product). Quindi $G_X(s) G_Y(s) = \sum_n \mathbb{P}(X + Y = n) s^n = G_{X+Y}(s)$.
:::

::: lean thm:pgf-sum-independent
:::

C'è anche una dimostrazione di una riga. Le variabili $s^X$ e $s^Y$ sono funzioni di variabili indipendenti, quindi sono indipendenti (@prop:jd-functions-independent). Per $|s| \le 1$ sono limitate, e il valore atteso di un prodotto di variabili indipendenti è il prodotto dei valori attesi (@thm:expectation-product-independent). Quindi $\mathbb{E}[s^{X+Y}] = \mathbb{E}[s^X s^Y] = \mathbb{E}[s^X] \, \mathbb{E}[s^Y]$.

La somma $X_1 + \cdots + X_{n-1}$ è una funzione delle prime $n - 1$ variabili, quindi è indipendente da $X_n$ quando $X_1, \ldots, X_n$ sono indipendenti (Capitolo 7). Per induzione su $n$, il teorema si estende a $n$ termini.

::: corollary cor:gf-pgf-sum-many (Molti termini)
Siano $X_1, \ldots, X_n$ indipendenti a valori in $\{0, 1, 2, \ldots\}$ e sia $S = X_1 + \cdots + X_n$. Allora $G_S(s) = G_{X_1}(s) \cdots G_{X_n}(s)$ per $|s| \le 1$. Se tutte le $X_i$ hanno la stessa fgp $G$, allora $G_S = G^n$.
:::

::: lean cor:gf-pgf-sum-many
:::

Con l'unicità delle fgp (@prop:gf-pgf-properties, parte 3), la regola del prodotto identifica la legge di una somma. Questo dà dimostrazioni brevi di fatti che nel Capitolo 5 hanno richiesto più lavoro.

::: example ex:gf-sum-laws (Esempio: somme di leggi classiche)
Siano $X$ e $Y$ indipendenti e sia $q = 1 - p$.

1. Se $X \sim \operatorname{Bin}(m, p)$ e $Y \sim \operatorname{Bin}(n, p)$, allora $G_{X+Y}(s) = (q + ps)^m (q + ps)^n = (q + ps)^{m+n}$. Quindi $X + Y \sim \operatorname{Bin}(m + n, p)$. Con $m = n = 1$ e per induzione, una somma di $n$ variabili indipendenti $\operatorname{Ber}(p)$ è $\operatorname{Bin}(n, p)$.
2. Se $X \sim \operatorname{Poisson}(\lambda)$ e $Y \sim \operatorname{Poisson}(\mu)$, allora $G_{X+Y}(s) = e^{\lambda(s-1)} e^{\mu(s-1)} = e^{(\lambda + \mu)(s-1)}$. Quindi $X + Y \sim \operatorname{Poisson}(\lambda + \mu)$.
3. Siano $T_1, \ldots, T_r$ indipendenti e $\operatorname{Geom}(p)$. La loro somma ha fgp $\big( ps / (1 - qs) \big)^r = p^r s^r (1 - qs)^{-r}$ per $|s| < 1/q$. La serie binomiale (@thm:binomial-series) dà $(1 - x)^{-r} = \sum_{j \ge 0} \binom{r + j - 1}{j} x^j$ per $|x| < 1$. Con $x = qs$ e $n = r + j$, il coefficiente di $s^n$ è $\binom{n-1}{r-1} p^r q^{n-r}$ per $n \ge r$. Quindi la somma è $\operatorname{NegBin}(r, p)$, come la @prop:dl-negative-binomial-sum ha mostrato contando.
:::

::: example ex:gf-three-dice (Esempio: tre dadi)
Trova la probabilità che tre dadi equilibrati diano somma 10. La fgp della somma è
$$ G(s)^3 = \frac{1}{216} (s + \cdots + s^6)^3 = \frac{s^3}{216} \Big( \frac{1 - s^6}{1 - s} \Big)^3 = \frac{s^3}{216} (1 - 3s^6 + 3s^{12} - s^{18}) (1 - s)^{-3} . $$
La serie binomiale dà $(1 - s)^{-3} = \sum_{j \ge 0} \binom{j + 2}{2} s^j$. Serve il coefficiente di $s^{10}$, quindi il coefficiente di $s^7$ dopo il fattore $s^3$. Solo i primi due termini di $1 - 3s^6 + \cdots$ contribuiscono: $\binom{9}{2} - 3 \binom{3}{2} = 36 - 9 = 27$. Quindi $\mathbb{P}(\text{somma} = 10) = \frac{27}{216} = \frac18$. Contando a mano le terne si trova lo stesso 27, con più fatica.
:::

## Somme con un numero casuale di termini

Un insetto depone $N$ uova e ogni uovo si schiude con probabilità $p$, indipendentemente dalle altre uova e da $N$. Il numero $S$ di uova che si schiudono è una somma $X_1 + \cdots + X_N$ di $N$ indicatrici, e $N$ è casuale. Il Capitolo 8 ha trovato la media di una somma di questo tipo (@thm:wald-identity). Le funzioni generatrici danno tutta la sua legge.

::: proposition prop:gf-random-sum (La fgp di una somma aleatoria)
Siano $X_1, X_2, \ldots$ variabili aleatorie a valori in $\{0, 1, 2, \ldots\}$ con una fgp comune $G_X$. Sia $N$ una variabile aleatoria a valori in $\{0, 1, 2, \ldots\}$ con fgp $G_N$, e siano indipendenti $N, X_1, X_2, \ldots$. Sia $S = X_1 + \cdots + X_N$, con $S = 0$ quando $N = 0$. Allora
$$ G_S(s) = G_N\big( G_X(s) \big) , \qquad |s| \le 1 . $$
:::

::: proof
Sia $S_n = X_1 + \cdots + X_n$, con $S_0 = 0$. Sull'evento $\{N = n\}$, $S = S_n$. La variabile $S_n$ è una funzione di $X_1, \ldots, X_n$, quindi è indipendente da $N$. Per l'additività numerabile,
$$ \mathbb{P}(S = k) = \sum_{n \ge 0} \mathbb{P}(N = n, \, S_n = k) = \sum_{n \ge 0} \mathbb{P}(N = n) \, \mathbb{P}(S_n = k) . $$
Moltiplica per $s^k$ e somma su $k$. Per $|s| \le 1$ la serie doppia converge assolutamente, perché la somma dei valori assoluti dei suoi termini è al più $\sum_{n, k} \mathbb{P}(N = n) \mathbb{P}(S_n = k) = 1$. Quindi possiamo sommare prima su $k$:
$$ G_S(s) = \sum_{n \ge 0} \mathbb{P}(N = n) \sum_{k \ge 0} \mathbb{P}(S_n = k) s^k = \sum_{n \ge 0} \mathbb{P}(N = n) \, G_X(s)^n = G_N\big( G_X(s) \big) , $$
per il @cor:gf-pgf-sum-many. L'ultimo passaggio usa $|G_X(s)| \le 1$, quindi la serie per $G_N$ converge in $G_X(s)$.
:::

::: lean prop:gf-random-sum
:::

::: example ex:gf-eggs (Esempio: uova che si schiudono)
Sia $N \sim \operatorname{Poisson}(\lambda)$ e $X_i \sim \operatorname{Ber}(p)$, con $q = 1 - p$. Allora
$$ G_S(s) = G_N(q + ps) = e^{\lambda (q + ps - 1)} = e^{\lambda p (s - 1)} . $$
Questa è la fgp di $\operatorname{Poisson}(\lambda p)$, quindi $S \sim \operatorname{Poisson}(\lambda p)$. Se un insetto depone in media 50 uova e ognuna si schiude con probabilità 0.1, il numero di piccoli è $\operatorname{Poisson}(5)$.
:::

La regola della catena dà di nuovo la media. Per $0 \le s < 1$, $G_S'(s) = G_N'(G_X(s)) \, G_X'(s)$. Per $s \to 1$, $G_X(s) \to 1$ e la @prop:gf-pgf-moments dà $\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$, che è l'identità di Wald per variabili a valori in $\{0, 1, 2, \ldots\}$.

## Una tabella di fgp

La tabella raccoglie le fgp delle leggi del Capitolo 5, con il raggio $R$ della serie e la media $G'(1)$. Come prima, $0 < p < 1$, $q = 1 - p$ e $\lambda > 0$.

| legge | $G_X(s)$ | $R$ | $\mathbb{E}[X] = G'(1)$ |
|---|---|---|---|
| $\operatorname{Ber}(p)$ | $q + ps$ | $\infty$ | $p$ |
| $\operatorname{Bin}(n, p)$ | $(q + ps)^n$ | $\infty$ | $np$ |
| $\operatorname{Geom}(p)$ | $\dfrac{ps}{1 - qs}$ | $1/q$ | $1/p$ |
| $\operatorname{NegBin}(r, p)$ | $\Big( \dfrac{ps}{1 - qs} \Big)^r$ | $1/q$ | $r/p$ |
| $\operatorname{Hyp}(N, K, n)$ | $\sum_{k=0}^{n} \binom{K}{k} \binom{N-K}{n-k} s^k / \binom{N}{n}$ | $\infty$ | $nK/N$ |
| $\operatorname{Poisson}(\lambda)$ | $e^{\lambda(s-1)}$ | $\infty$ | $\lambda$ |

La fgp ipergeometrica è un polinomio senza una formula più breve. Non è un prodotto di $n$ fattori uguali, perché le estrazioni senza reimmissione non sono indipendenti.

::: pitfall pit:gf-independence-needed (La regola del prodotto richiede indipendenza)
Sia $X \sim \operatorname{Ber}(\frac12)$ e $Y = X$. Allora $X + Y = 2X$ assume i valori 0 e 2, e $G_{X+Y}(s) = \frac12 (1 + s^2)$. Il prodotto $G_X(s) G_Y(s) = \frac14 (1 + s)^2$ è la fgp di $\operatorname{Bin}(2, \frac12)$, che è una legge diversa. Prima di moltiplicare fgp, controlla che i termini siano indipendenti.
:::

::: check chk:gf-sums
1. Siano $X \sim \operatorname{Bin}(3, \frac12)$ e $Y \sim \operatorname{Bin}(5, \frac12)$ indipendenti. Qual è la legge di $X + Y$?
2. Siano $X \sim \operatorname{Poisson}(1)$ e $Y \sim \operatorname{Poisson}(2)$ indipendenti. Trova $\mathbb{P}(X + Y = 1)$.
3. Una scatola contiene $N \sim \operatorname{Bin}(10, \frac12)$ lettere, e ogni lettera è conservata con probabilità $\frac13$, indipendentemente. Trova la fgp e la legge del numero di lettere conservate.
:::
