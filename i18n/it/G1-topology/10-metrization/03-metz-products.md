---
title: Prodotti di spazi metrizabili
source: content/G1-topology/10-metrization/03-metz-products.md
source_hash: "9824e403"
translator: agent
reviewed_by: ""
---

Il prodotto di due spazi metrici ha la metrica $d_1(x_1, y_1) + d_2(x_2, y_2)$, e lo stesso vale per un numero finito di fattori. Per una quantità numerabile di fattori la somma può divergere. Allora prima rendiamo ogni metrica minore o uguale a $1$, e poi diamo ai fattori dei pesi con somma finita.

::: theorem thm:metz-countable-product (Prodotti numerabili)
Siano $(X_n, d_n)$ spazi metrici per $n \ge 0$. Su $X = \prod_n X_n$ poni
$$ D(x, y) = \sum_{n \ge 0} 2^{-n} \min(d_n(x_n, y_n), 1). $$
Allora $D$ è una metrica su $X$ ed è compatibile con la topologia prodotto. Quindi un prodotto numerabile di spazi metrizzabili è metrizzabile.
:::

::: proof
La serie converge, poiché i suoi termini sono al massimo $2^{-n}$, e $D(x, y) \le 2$. La funzione $\min(d_n, 1)$ è una metrica su $X_n$: la disuguaglianza triangolare vale perché $\min(a + b, 1) \le \min(a, 1) + \min(b, 1)$ per $a, b \ge 0$. Una somma di questi termini con pesi positivi è simmetrica e soddisfa la disuguaglianza triangolare, e $D(x, y) = 0$ implica $x_n = y_n$ per ogni $n$. Quindi $D$ è una metrica.

Ogni palla rispetto a $D$ contiene un aperto della base a cui appartiene il suo centro. Sia $r > 0$ e scegli $N$ tale che $2^{1 - N} < r/2$. Sia $y$ tale che $d_n(x_n, y_n) < r/4$ per ogni $n < N$. I termini con $n < N$ hanno somma minore di $(r/4) \sum_n 2^{-n} = r/2$, e i termini con $n \ge N$ hanno somma al massimo $\sum_{n \ge N} 2^{-n} = 2^{1 - N} < r/2$. Quindi $D(x, y) < r$. L'insieme di questi $y$ è un aperto della base che contiene $x$. Ogni insieme aperto rispetto a $D$ è unione di palle centrate nei suoi punti, quindi ogni insieme aperto rispetto a $D$ è aperto nella topologia prodotto.

Ogni aperto della base contiene una palla di $D$ centrata in ognuno dei suoi punti. Sia $x \in \prod_n U_n$, con $U_n$ aperti e $U_n = X_n$ per $n$ fuori da un insieme finito $F$. Per $n \in F$ scegli $0 < \varepsilon_n < 1$ con $B_{d_n}(x_n, \varepsilon_n) \subseteq U_n$, e sia $r$ il minimo tra i numeri $2^{-n} \varepsilon_n$ con $n \in F$. Se $D(x, y) < r$, allora per $n \in F$ vale $2^{-n} \min(d_n(x_n, y_n), 1) < 2^{-n} \varepsilon_n$. Poiché $\varepsilon_n < 1$, questo dà $d_n(x_n, y_n) < \varepsilon_n$, quindi $y_n \in U_n$. Quindi $B_D(x, r) \subseteq \prod_n U_n$.
:::

::: lean thm:metz-countable-product
:::

La @fig:metz-weights mostra i pesi. I punti che coincidono in molte delle prime coordinate sono vicini rispetto a $D$, indipendentemente dalle loro coordinate successive. Questa è la topologia prodotto vista attraverso una metrica: un aperto della base vincola un numero finito di coordinate.

::: figure fig:metz-weights {fig=g1-metz-weights width=0.85}
I termini di $D(x, y)$ per due punti di un prodotto. La barra della coordinata $n$ ha altezza $2^{-n} \min(d_n(x_n, y_n), 1)$, sotto la linea tratteggiata a $2^{-n}$. Le coordinate oltre $N$ aggiungono al massimo $2^{1 - N}$ alla somma.
:::

::: example ex:metz-products (Prodotti metrizzabili)
Gli spazi $\mathbb{R}^{\mathbb{N}}$, $[0, 1]^{\mathbb{N}}$, $\{ 0, 1 \}^{\mathbb{N}}$ e $\mathbb{N}^{\mathbb{N}}$ sono metrizzabili. Su $\{ 0, 1 \}^{\mathbb{N}}$ la metrica è $D(x, y) = \sum_n 2^{-n} |x_n - y_n|$. I punti che differiscono per la prima volta nella coordinata $k$ soddisfano $2^{-k} \le D(x, y) \le 2^{1-k}$.
:::

## Prodotti non numerabili

Ogni proprietà della @prop:metz-necessary è un criterio, e un prodotto non numerabile non supera quello sul primo assioma di numerabilità.

::: proposition prop:metz-uncountable-product (Prodotti non numerabili)
Sia $X = \prod_{i \in I} X_i$ con $I$ non numerabile, e sia ogni $X_i$ uno spazio di Hausdorff con almeno due punti. Allora $X$ non è primo numerabile in nessun punto, quindi $X$ non è metrizzabile.
:::

::: proof
Fissa $x \in X$. Per ogni $i$ scegli $y_i \in X_i$ con $y_i \ne x_i$, e un aperto $U_i \ni x_i$ con $y_i \notin U_i$, che esiste per la proprietà di Hausdorff. Siano $W_1, W_2, \dots$ intorni di $x$. Ogni $W_k$ contiene un aperto della base che contiene $x$ e che vincola le coordinate in un insieme finito $F_k$. L'unione degli insiemi $F_k$ è numerabile, quindi esiste un $j \in I$ fuori da tutti. L'insieme $V = \{ z : z_j \in U_j \}$ è un intorno di $x$. Sia $z$ il punto che coincide con $x$ in ogni coordinata tranne $j$, con $z_j = y_j$. Allora $z$ appartiene all'aperto della base contenuto in ogni $W_k$, ma $z \notin V$. Quindi nessun $W_k$ è contenuto in $V$, e gli insiemi $W_k$ non formano una base di intorni in $x$.
:::

Quindi $\{ 0, 1 \}^{\mathbb{R}}$ e $[0, 1]^{\mathbb{R}}$ sono spazi compatti di Hausdorff non metrizzabili. Insieme al @thm:metz-countable-product, la proposizione risponde alla domanda sui prodotti: un prodotto di spazi metrizzabili non vuoti è metrizzabile se e solo se tutti i fattori, tranne una quantità numerabile, hanno un solo punto.

::: check chk:metz-products
1. In $\{ 0, 1 \}^{\mathbb{N}}$, sia $x = (0, 0, 0, \dots)$ e $y = (0, 1, 0, 0, \dots)$. Calcola $D(x, y)$.
2. Perché nella dimostrazione del @thm:metz-countable-product si sostituisce $d_n$ con $\min(d_n, 1)$?
3. Il prodotto di $\aleph_1$ copie di uno spazio con un solo punto è metrizzabile?
:::
