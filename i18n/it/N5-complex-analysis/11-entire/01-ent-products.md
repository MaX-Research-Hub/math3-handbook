---
title: Prodotti infiniti
source: content/N5-complex-analysis/11-entire/01-ent-products.md
source_hash: "c37bb0d0"
translator: agent
reviewed_by: ""
---

Un prodotto di infiniti numeri è un limite di prodotti finiti, come una serie. C'è una differenza. Un limite $0$ può venire da fattori tutti diversi da $0$, come per $\prod 1/2$. Un prodotto di questo tipo non dice nulla sugli zeri, quindi non lo contiamo come convergente.

## Convergenza

::: definition def:ent-infinite-product (Prodotto infinito)
Siano $p_1, p_2, \dots$ numeri complessi. Il **prodotto infinito** $\prod_{n=1}^{\infty} p_n$ *converge* quando solo un numero finito di $p_n$ è $0$ e quando, per un certo $n_0$ oltre l'ultimo fattore nullo, i prodotti parziali $\prod_{n = n_0}^{N} p_n$ hanno un limite $Q \ne 0$ al crescere di $N$. Il valore del prodotto è allora
$$ \prod_{n=1}^{\infty} p_n = \lim_{N \to \infty} P_N , \qquad P_N = \prod_{n=1}^{N} p_n , $$
cioè $p_1 \cdots p_{n_0 - 1} Q$. Altrimenti il prodotto diverge.
:::

::: lean def:ent-infinite-product
:::

Il valore di un prodotto convergente è $0$ esattamente quando uno dei suoi fattori è $0$. La definizione non dipende dalla scelta di $n_0$. Se il prodotto converge, allora $p_n = P_n/P_{n-1} \to Q/Q = 1$ per $n$ sufficientemente grande. Scriviamo quindi i fattori come $p_n = 1 + a_n$ con $a_n \to 0$.

I due casi più semplici sono telescopici. Il prodotto $\prod_{n \ge 1} (1 + \frac{1}{n})$ ha $P_N = \frac{2}{1} \cdot \frac{3}{2} \cdots \frac{N + 1}{N} = N + 1$, quindi diverge. Il prodotto $\prod_{n \ge 2} (1 - \frac{1}{n^2})$ ha fattori $\frac{(n - 1)(n + 1)}{n \cdot n}$ e
$$ \prod_{n=2}^{N} \Big( 1 - \frac{1}{n^2} \Big) = \frac{1 \cdot 3}{2 \cdot 2} \cdot \frac{2 \cdot 4}{3 \cdot 3} \cdots \frac{(N - 1)(N + 1)}{N \cdot N} = \frac{N + 1}{2N} \to \frac{1}{2} . $$
La differenza sta nella grandezza degli $a_n$: la serie $\sum 1/n$ diverge mentre $\sum 1/n^2$ converge.

La stima seguente confronta un prodotto con la somma dei suoi $|a_n|$. Per un numero finito di numeri $a_1, \dots, a_N$,
$$ \Big| \prod_{n=1}^{N} (1 + a_n) - 1 \Big| \le \prod_{n=1}^{N} (1 + |a_n|) - 1 \le e^{\sum_{n=1}^{N} |a_n|} - 1 . $$ {#eq:ent-product-bound}
La prima disuguaglianza vale per $N = 1$. Se vale per $N$, scrivi $P_{N+1} - 1 = (P_N - 1)(1 + a_{N+1}) + a_{N+1}$ e applica la disuguaglianza triangolare. La seconda disuguaglianza segue da $1 + x \le e^{x}$ per $x \ge 0$.

::: theorem thm:ent-product-convergence (Prodotti assolutamente convergenti)
Supponi che $\sum_n |a_n| < \infty$. Allora il prodotto $\prod_n (1 + a_n)$ converge. Il suo valore è $0$ esattamente quando $a_n = -1$ per qualche $n$.
:::

::: proof
Scegli $n_0$ tale che $\sum_{n \ge n_0} |a_n| \le \frac{1}{2}$. Allora $|a_n| < 1$ per $n \ge n_0$, quindi nessun fattore oltre $n_0$ è $0$. Poni $Q_N = \prod_{n = n_0}^{N} (1 + a_n)$. Per l'@eq:ent-product-bound, $|Q_N - 1| \le e^{1/2} - 1 < 0.65$, quindi $|Q_N| \le 2$ e $|Q_N| \ge 1 - 0.65 = 0.35$. Per $M > N \ge n_0$,
$$ |Q_M - Q_N| = |Q_N| \, \Big| \prod_{n = N + 1}^{M} (1 + a_n) - 1 \Big| \le 2 \big( e^{\sum_{n > N} |a_n|} - 1 \big) . $$
Il secondo membro tende a $0$ al crescere di $N$, quindi i $Q_N$ formano una successione di Cauchy e hanno un limite $Q$. Poiché $|Q_N| \ge 0.35$, anche $|Q| \ge 0.35$ e $Q \ne 0$.
:::

::: lean thm:ent-product-convergence
:::

Per $a_n \ge 0$ vale anche il viceversa. Sviluppa il prodotto: $\prod_{n \le N} (1 + a_n) \ge 1 + \sum_{n \le N} a_n$. Quindi il prodotto dei $1 + a_n$ converge esattamente quando converge $\sum a_n$. Con $a_n$ complessi la serie $\sum a_n$ può convergere mentre il prodotto diverge (@exr:ent-products-converge).

I logaritmi offrono un secondo punto di vista. Se $|a_n| < 1$, il logaritmo principale (@def:cps-principal-log) dà $1 + a_n = e^{\operatorname{Log}(1 + a_n)}$ e $P_N = \exp \sum_{n \le N} \operatorname{Log}(1 + a_n)$. Per la @prop:cps-log-series, $|\operatorname{Log}(1 + a) - a| \le |a|^2$ per $|a| \le \frac{1}{2}$. Quindi, se $\sum a_n$ è assolutamente convergente, la serie dei logaritmi è anch'essa assolutamente convergente.

## Prodotti di funzioni olomorfe

::: theorem thm:ent-product-holomorphic (Prodotti di funzioni olomorfe)
Sia $U$ un insieme aperto e siano $f_n = 1 + g_n$ olomorfe su $U$. Supponi che $\sum_n \sup_K |g_n| < \infty$ per ogni compatto $K \subseteq U$. Allora:

1. I prodotti parziali $F_N = f_1 \cdots f_N$ convergono localmente uniformemente su $U$ a una funzione olomorfa $F$.
2. Un punto $a \in U$ è uno zero di $F$ esattamente quando è uno zero di qualche $f_n$. Il suo ordine come zero di $F$ è la somma degli ordini come zeri dei $f_n$, e solo un numero finito di questi è positivo.
3. Sull'insieme dove $F \ne 0$,
$$ \frac{F'}{F} = \sum_{n=1}^{\infty} \frac{f_n'}{f_n} , $$ {#eq:ent-log-derivative}
e la serie vi converge localmente uniformemente.
:::

::: proof
1. Sia $K$ un compatto e $S = \sum_n \sup_K |g_n|$. Per l'@eq:ent-product-bound, $|F_N| \le e^{S}$ su $K$, e per $M > N$
$$ |F_M - F_N| \le |F_N| \, \Big| \prod_{n = N + 1}^{M} f_n - 1 \Big| \le e^{S} \big( e^{\sum_{n > N} \sup_K |g_n|} - 1 \big) \quad \text{su } K . $$
Quindi $(F_N)$ è uniformemente di Cauchy su $K$. Il limite $F$ è olomorfo per il @thm:cif-weierstrass.

2. Sia $a \in U$ e prendi un disco chiuso $K \subseteq U$ centrato in $a$. Scegli $n_0$ tale che $\sum_{n \ge n_0} \sup_K |g_n| \le \frac{1}{2}$. La dimostrazione del @thm:ent-product-convergence mostra che $Q_N = \prod_{n = n_0}^{N} f_n$ converge uniformemente su $K$ a una funzione $Q$ con $|Q| \ge 0.35$. Nell'interno di $K$ si ha $F = f_1 \cdots f_{n_0 - 1} \, Q$, e $Q$ non ha zeri. Quindi gli zeri di $F$ vicini ad $a$ sono quelli dei primi $n_0 - 1$ fattori e i loro ordini si sommano (@prop:cif-factor).

3. Nell'interno di $K$, a meno degli zeri di $f_1, \dots, f_{n_0 - 1}$,
$$ \frac{F'}{F} = \sum_{n < n_0} \frac{f_n'}{f_n} + \frac{Q'}{Q} , \qquad \frac{Q_N'}{Q_N} = \sum_{n = n_0}^{N} \frac{f_n'}{f_n} . $$
Per il @thm:cif-weierstrass, $Q_N' \to Q'$ localmente uniformemente. Poiché $|Q_N| \ge 0.35$, i quozienti $Q_N'/Q_N$ convergono localmente uniformemente a $Q'/Q$.
:::

::: lean thm:ent-product-holomorphic
:::

La formula @eq:ent-log-derivative è il motivo per cui prodotti e somme sono così vicini: la derivata logaritmica (@def:argp-log-derivative) trasforma un prodotto in una somma. La @sec:ent-sine la usa per il seno.

::: check chk:ent-products
1. Converge $\prod_{n \ge 1} (1 + \frac{1}{n^3})$? Converge $\prod_{n \ge 1} (1 - \frac{1}{n + 1})$?
2. Dimostra che $\prod_{n \ge 1} (1 + \frac{z}{n^2})$ è una funzione intera e trova i suoi zeri.
3. Sia $F = \prod_{n \ge 1} (1 - z^2/n^2)$. Scrivi $F'/F$ come serie.
:::
