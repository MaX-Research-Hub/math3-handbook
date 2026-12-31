---
title: La serie geometrica e le sue parenti
source: content/D1-discrete-mathematics/07-generating-functions/02-series-inverses.md
source_hash: "94a32487"
translator: agent
reviewed_by: ""
---

La maggior parte delle funzioni generatrici di questo capitolo sono frazioni come $\frac{1}{1 - 2x}$ oppure $\frac{x}{1 - x - x^2}$. Questa sezione spiega che cosa significa una frazione di serie formali di potenze e dà le serie delle frazioni più semplici. Vengono tutte da una sola identità.

## La serie geometrica

::: theorem thm:geometric-series-formal (La serie geometrica formale)
Per ogni numero $c$,
$$ (1 - cx) \sum_{n \ge 0} c^n x^n = 1 . $$
In particolare $(1 - x)(1 + x + x^2 + \dots) = 1$.
:::

::: proof
Per l'@eq:gf-convolution con $a_0 = 1$, $a_1 = -c$ e $a_k = 0$ per $k \ge 2$, il coefficiente di $x^n$ nel prodotto è $c^n - c \cdot c^{n-1} = 0$ per $n \ge 1$, e $1$ per $n = 0$.
:::

::: lean thm:geometric-series-formal
:::

Con somme finite questa è la formula scolastica $(1 - c)(1 + c + \dots + c^{n-1}) = 1 - c^n$. Nel mondo formale il termine $c^n x^n$ si sposta a potenze sempre più alte di $x$ e non compare in alcun coefficiente fisso, quindi il secondo membro è esattamente 1.

## Inversi

Una serie $B(x)$ tale che $A(x) B(x) = 1$ è un inverso di $A(x)$. Per il @thm:geometric-series-formal, $\sum c^n x^n$ è un inverso di $1 - cx$. La serie $x$ non ha inverso, perché il termine noto di $x B(x)$ è 0 per ogni $B(x)$.

::: proposition prop:gf-inverse (Quali serie hanno un inverso)
Una serie formale di potenze $A(x) = \sum a_n x^n$ ha un inverso esattamente quando $a_0 \ne 0$. L'inverso è allora unico. I suoi coefficienti sono $b_0 = 1/a_0$ e, per $n \ge 1$,
$$ b_n = -\frac{1}{a_0} \sum_{k=1}^{n} a_k b_{n-k} . $$ {#eq:gf-inverse}
:::

::: proof
Il termine noto di $A(x) B(x)$ è $a_0 b_0$, quindi un inverso richiede $a_0 b_0 = 1$, e $a_0 \ne 0$. Sia $a_0 \ne 0$. L'equazione $A(x) B(x) = 1$ dà $a_0 b_0 = 1$ e $\sum_{k=0}^{n} a_k b_{n-k} = 0$ per $n \ge 1$. La seconda equazione è $a_0 b_n = -\sum_{k=1}^n a_k b_{n-k}$. Quindi le equazioni determinano $b_0, b_1, b_2, \dots$ una dopo l'altra, come nell'@eq:gf-inverse, e la serie formata da questi numeri è un inverso. Se $B$ e $B^*$ sono due inversi, allora $B = B (A B^*) = (B A) B^* = B^*$ per la @prop:convolution-product.
:::

::: lean prop:gf-inverse
:::

Scrivi l'inverso come $\frac{1}{A(x)}$, e $\frac{B(x)}{A(x)}$ per $B(x) \cdot \frac{1}{A(x)}$. Con questa notazione le frazioni di serie formali di potenze seguono le regole delle frazioni di numeri, purché ogni denominatore abbia un termine noto non nullo. Per esempio $\frac{1}{A(x) B(x)} = \frac{1}{A(x)} \cdot \frac{1}{B(x)}$, perché il prodotto del secondo membro con $A(x) B(x)$ è 1. La serie geometrica ora si scrive
$$ \frac{1}{1 - cx} = \sum_{n \ge 0} c^n x^n . $$ {#eq:gf-geometric}

## Due sostituzioni

Sia $A(x) = \sum a_n x^n$. Per un numero $c$, la serie $A(cx) = \sum a_n c^n x^n$ moltiplica il coefficiente di $x^n$ per $c^n$. Per un intero $m \ge 1$, la serie $A(x^m) = \sum a_n x^{mn}$ sposta il coefficiente di $x^n$ in $x^{mn}$ e ha zeri in mezzo. Entrambe le sostituzioni rispettano somme e prodotti: per $x \mapsto cx$ il coefficiente di $x^n$ in $A(cx) B(cx)$ è $\sum_k a_k c^k b_{n-k} c^{n-k} = c^n \sum_k a_k b_{n-k}$, e per $x \mapsto x^m$ gli esponenti dei prodotti dei termini vengono tutti moltiplicati per $m$. Quindi rispettano anche gli inversi. Da $\frac{1}{1 - x} = \sum x^n$ ricaviamo
$$ \frac{1}{1 + x} = \sum_{n \ge 0} (-1)^n x^n , \qquad \frac{1}{1 - x^m} = \sum_{n \ge 0} x^{mn} = 1 + x^m + x^{2m} + \dots . $$

::: pitfall pit:gf-substitute
Non tutte le sostituzioni hanno senso. L'espressione $\sum_{n \ge 0} (1 + x)^n$ non è una serie formale di potenze: il suo termine noto sarebbe $1 + 1 + 1 + \dots$, una somma di infiniti termini. Una serie $B(x)$ si può sostituire al posto di $x$ in $\sum a_n x^n$ solo quando $B$ ha termine noto 0. Allora $B(x)^n$ non ha termini di grado inferiore a $x^n$, e ogni coefficiente di $\sum a_n B(x)^n$ è una somma finita.
:::

## Potenze della serie geometrica

Il prodotto di $k$ serie geometriche conta i modi di scegliere $k$ numeri $e_1, \dots, e_k \ge 0$ con una data somma.

::: proposition prop:gf-negative-powers (Potenze di $1/(1 - x)$)
Per ogni intero $k \ge 1$ e ogni numero $c$,
$$ \frac{1}{(1 - cx)^k} = \sum_{n \ge 0} \binom{n + k - 1}{k - 1} c^n x^n . $$ {#eq:gf-negative-powers}
:::

::: proof
Prendi prima $c = 1$. Per la @prop:convolution-product, il coefficiente di $x^n$ nel prodotto di $k$ copie di $\sum_{e \ge 0} x^e$ è il numero di tuple $(e_1, \dots, e_k)$ di interi $e_i \ge 0$ con $e_1 + \dots + e_k = n$. Per il metodo delle stelle e barre (@thm:stars-and-bars) questo numero è $\binom{n + k - 1}{k - 1}$. Per un $c$ generico, metti $cx$ al posto di $x$.
:::

::: lean prop:gf-negative-powers
:::

Per $k = 2$ la formula diventa $\frac{1}{(1 - x)^2} = \sum (n + 1) x^n$. La derivata dà lo stesso risultato: per la @prop:gf-derivative la derivata di $(1 - x) \cdot \frac{1}{1 - x} = 1$ è $-\frac{1}{1 - x} + (1 - x) \bigl( \frac{1}{1 - x} \bigr)' = 0$, quindi $\bigl( \frac{1}{1 - x} \bigr)' = \frac{1}{(1 - x)^2}$, e la derivata di $\sum x^n$ è $\sum (n + 1) x^n$.

## Una tabella di serie

La serie geometrica, le sostituzioni, la moltiplicazione per $x^m$ e la derivata danno le serie di molte frazioni. Alcune di esse ricompaiono di continuo.

| Successione $a_n$ | Funzione generatrice $\sum a_n x^n$ |
| --- | --- |
| $1$ | $\frac{1}{1 - x}$ |
| $c^n$ | $\frac{1}{1 - cx}$ |
| $1$ se $m$ divide $n$, altrimenti $0$ | $\frac{1}{1 - x^m}$ |
| $n + 1$ | $\frac{1}{(1 - x)^2}$ |
| $n$ | $\frac{x}{(1 - x)^2}$ |
| $\binom{n + k - 1}{k - 1}$ | $\frac{1}{(1 - x)^k}$ |
| $\binom{m}{n}$ | $(1 + x)^m$ |
| $a_0 + a_1 + \dots + a_n$ | $\frac{A(x)}{1 - x}$ |

L'ultima riga vale perché il coefficiente di $x^n$ in $A(x) \cdot \sum x^j$ è $\sum_{k \le n} a_k \cdot 1$. Trasforma le somme in prodotti, come nell'esempio successivo.

::: example ex:gf-sum-integers (La somma $1 + 2 + \dots + n$)
La successione $a_n = n$ ha funzione generatrice $\frac{x}{(1 - x)^2}$. Quindi le somme parziali $s_n = 0 + 1 + \dots + n$ hanno funzione generatrice $\frac{x}{(1 - x)^3}$. Per l'@eq:gf-negative-powers con $k = 3$, il suo coefficiente di $x^n$ è il coefficiente di $x^{n-1}$ in $\frac{1}{(1 - x)^3}$, cioè $\binom{n + 1}{2} = \frac{n(n + 1)}{2}$. La @fig:gf-convolution mostra le stesse somme ancora una volta, con l'indice spostato di uno.
:::

::: check chk:gf-inverses
1. Trova i primi quattro coefficienti dell'inverso di $1 - x - x^2$ usando l'@eq:gf-inverse.
2. Scrivi il coefficiente di $x^n$ in $\frac{1}{(1 + 2x)^2}$.
3. Quali tra $2 + x$, $x + x^2$ e $-1$ hanno un inverso?
:::
