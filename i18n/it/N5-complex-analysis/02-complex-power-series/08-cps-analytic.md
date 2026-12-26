---
title: Funzioni analitiche
source: content/N5-complex-analysis/02-complex-power-series/08-cps-analytic.md
source_hash: "958e8534"
translator: agent
reviewed_by: ""
---

N1 ha chiamato una funzione reale [[analytic-function|analitica]] in un punto quando è la somma di una serie di potenze in un intorno del punto (@def:analytic-at). La stessa definizione per una variabile complessa dà la classe di funzioni che il resto di questo volume studia.

::: definition def:cps-analytic (Funzioni analitiche)
Sia $U \subseteq \mathbb{C}$ aperto. Una funzione $f : U \to \mathbb{C}$ è **analitica** in $c \in U$ quando esistono $r > 0$ e numeri complessi $a_n$ tali che
$$ f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n \qquad \text{per } |z - c| < r . $$
È una **funzione analitica di variabile complessa** su $U$ quando è analitica in ogni punto di $U$.
:::

::: lean def:cps-analytic
:::

Per la @prop:cps-coefficients i coefficienti in $c$ sono $a_n = f^{(n)}(c)/n!$, quindi la serie in ogni punto è la serie di Taylor di $f$ in quel punto.

## Spostamento del centro

La dimostrazione del teorema seguente sviluppa ciascuna potenza $(z - c)^n$ attorno al nuovo centro e somma i termini in un ordine diverso.

::: lemma lem:cps-double-series (Serie doppie)
Siano $u_{n,k}$ numeri complessi per $n, k \ge 0$ con $\sum_n \sum_k |u_{n,k}| < \infty$. Allora tutte le somme interne seguenti convergono assolutamente e
$$ \sum_{n=0}^{\infty} \sum_{k=0}^{\infty} u_{n,k} = \sum_{k=0}^{\infty} \sum_{n=0}^{\infty} u_{n,k} . $$
:::

::: proof
Per termini $|u_{n,k}| \ge 0$ ogni somma iterata è uguale all'estremo superiore $S$ delle somme finite $\sum_{(n,k) \in F} |u_{n,k}|$ al variare degli insiemi finiti $F$. Siano $A$ e $B$ il primo e il secondo membro, e sia $\varepsilon > 0$. Scegli un insieme finito $F$ con $\sum_{F} |u_{n,k}| > S - \varepsilon$. Allora $A - \sum_F u_{n,k}$ è la somma iterata dei termini esterni a $F$, quindi il suo modulo è al più $S - \sum_F |u_{n,k}| < \varepsilon$. Lo stesso vale per $B$, dunque $|A - B| < 2\varepsilon$ e $A = B$.
:::

::: lean lem:cps-double-series
:::

::: theorem thm:cps-recentering (Una serie di potenze è analitica nel suo disco)
Sia $f(z) = \sum_{n=0}^{\infty} a_n (z - c)^n$ con raggio $R > 0$ e sia $|b - c| = r < R$. Allora
$$ f(z) = \sum_{k=0}^{\infty} b_k (z - b)^k \quad \text{per } |z - b| < R - r , \qquad b_k = \sum_{n=k}^{\infty} \binom{n}{k} a_n (b - c)^{n-k} = \frac{f^{(k)}(b)}{k!} . $$ {#eq:cps-recentering}
Quindi $f$ è analitica nel suo disco di convergenza.
:::

::: proof
Sia $|z - b| = s < R - r$. La formula binomiale dà
$$ a_n (z - c)^n = a_n \big( (z - b) + (b - c) \big)^n = \sum_{k=0}^{n} \binom{n}{k} a_n (b - c)^{n-k} (z - b)^k . $$
Poni $u_{n,k} = \binom{n}{k} a_n (b - c)^{n-k} (z - b)^k$ per $k \le n$ e $u_{n,k} = 0$ per $k > n$. Allora
$$ \sum_n \sum_k |u_{n,k}| = \sum_n |a_n| (r + s)^n < \infty , $$
poiché $r + s < R$ e la serie converge assolutamente all'interno del suo disco (@thm:cps-cauchy-hadamard). Per il @lem:cps-double-series possiamo sommare prima rispetto a $n$, il che dà $f(z) = \sum_k b_k (z - b)^k$. La serie per $b_k$ converge assolutamente, in quanto parte della serie doppia. La nuova serie ha raggio almeno $R - r$, quindi la @prop:cps-coefficients dà $b_k = f^{(k)}(b)/k!$.
:::

::: lean thm:cps-recentering
:::

Il vero raggio attorno a $b$ può essere maggiore di $R - r$. La @fig:cps-recentering mostra il caso $f(z) = 1/(1 - z)$, con $c = 0$, $R = 1$ e $b = -1/2$. Qui
$$ \frac{1}{1 - z} = \frac{1}{\frac32 - (z + \frac12)} = \sum_{k=0}^{\infty} \left( \frac23 \right)^{k+1} \left( z + \frac12 \right)^k , $$
con raggio $3/2$, mentre il teorema promette solo $1/2$.

::: figure fig:cps-recentering {fig=n5-cps-recentering width=0.65}
Il disco di convergenza $|z| < 1$ di $\sum z^n = 1/(1 - z)$, il disco $|z + \frac12| < \frac12$ che il @thm:cps-recentering promette attorno a $b = -\frac12$, e il vero disco $|z + \frac12| < \frac32$ della serie attorno a $b$. La circonferenza unitaria e la circonferenza grande passano per il polo $1$, e la circonferenza piccola tocca la circonferenza unitaria in $-1$.
:::

## Somme, prodotti e quozienti

::: proposition prop:cps-analytic-operations (Operazioni su funzioni analitiche)
Siano $f$ e $g$ analitiche in $c$. Allora $f + g$ e $f g$ sono analitiche in $c$. Se $g(c) \ne 0$, allora $1/g$ e $f/g$ sono analitiche in $c$.
:::

::: proof
Prendi le serie di $f$ e $g$ su un disco comune $|z - c| < r$. La loro somma è una serie per $f + g$, e il loro prodotto di Cauchy è una serie per $f g$ (@thm:cauchy-product).

Per il quoziente, sia $g(z) = \sum b_n (z - c)^n$ con $b_0 = g(c) \ne 0$, e scrivi $g = b_0 (1 - u)$, $u(z) = -\sum_{n \ge 1} (b_n / b_0) (z - c)^n$. Sia $v(t) = \sum_{n \ge 1} |b_n / b_0| t^n$ e scegli $\rho > 0$ con $v(\rho) < 1$. Per $|z - c| < \rho$ si ha $|u(z)| < 1$, e
$$ \frac{1}{g(z)} = \frac{1}{b_0} \sum_{m=0}^{\infty} u(z)^m . $$
Ogni $u^m$ è una serie di potenze i cui coefficienti hanno modulo al più quelli di $v^m$. Poiché $\sum_m v(|z - c|)^m < \infty$, il @lem:cps-double-series ci permette di raccogliere le potenze di $z - c$, il che dà una serie di potenze per $1/g$. Allora $f/g = f \cdot (1/g)$.
:::

::: lean prop:cps-analytic-operations
:::

Quindi le funzioni razionali sono analitiche dove il denominatore non è $0$, e $e^z$, $\sin z$ e $\cos z$ sono analitiche su $\mathbb{C}$ per il @thm:cps-recentering.

::: example ex:cps-log-analytic (Il logaritmo principale è analitico)
Sia $c$ un punto del piano tagliato $\mathbb{C}^-$. Per $|z - c| < |c|$ poni
$$ F(z) = \operatorname{Log} c + \sum_{n=1}^{\infty} \frac{(-1)^{n-1}}{n c^n} (z - c)^n . $$
Per il @thm:cps-holomorphic e la serie geometrica, $F'(z) = 1/z$. Sia $D$ il disco attorno a $c$ il cui raggio è la distanza da $c$ al taglio $(-\infty, 0]$. È convesso e contenuto in $\mathbb{C}^-$. Su $D$ la funzione $F - \operatorname{Log}$ ha derivata $0$ e si annulla in $c$, quindi $F = \operatorname{Log}$ su $D$ (@thm:hol-zero-derivative). Dunque $\operatorname{Log}$ è analitica sul piano tagliato.
:::

::: corollary cor:cps-analytic-holomorphic (Le funzioni analitiche sono olomorfe)
Una funzione analitica su un insieme aperto $U$ è olomorfa su $U$, e tutte le sue derivate sono analitiche su $U$. In ogni $c \in U$ la sua serie di potenze è la sua serie di Taylor $\sum_n f^{(n)}(c) (z - c)^n / n!$.
:::

::: proof
Per il @thm:cps-holomorphic, $f$ è derivabile in senso complesso in ogni $c \in U$, e $f'$ è la serie derivata in un intorno di $c$, di nuovo una serie di potenze attorno a $c$. L'induzione e la @prop:cps-coefficients completano la dimostrazione.
:::

::: lean cor:cps-analytic-holomorphic
:::

Il Capitolo 4 dimostra il viceversa. Sulla retta reale il viceversa non vale (@pit:cps-real-series).

::: check chk:cps-analytic
1. Sviluppa $1/(1 - z)$ attorno a $b = i$ e trova il raggio della nuova serie.
2. Usa l'@eq:cps-recentering per trovare la serie di $e^z$ attorno a un punto $b$.
3. La funzione $1/(1 + z^2)$ è analitica su $\mathbb{C} \setminus \{i, -i\}$? Perché?
:::
