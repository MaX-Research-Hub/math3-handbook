---
title: Il teorema fondamentale dell'aritmetica
source: content/F1-proofs/09-primes-congruences/03-unique-factorization.md
source_hash: "5330e7ac"
translator: agent
reviewed_by: ""
---

Scomponi 360 in fattori, e scomponi di nuovo ogni fattore, finché restano solo numeri primi. Una persona scrive $360 = 2 \cdot 180$ e continua da lì. Un'altra parte da $360 = 12 \cdot 30$. La @fig:factor-tree-360 mostra entrambi i modi. Gli alberi sembrano diversi, ma in fondo hanno gli stessi primi: tre 2, due 3 e un 5.

::: figure fig:factor-tree-360 {fig=f1-factor-tree-360 width=0.9}
Due alberi di scomposizione di 360. Ogni numero si spezza in due fattori, finché le foglie sono numeri primi, in colore. (a) Si stacca ogni volta il primo più piccolo. (b) Si parte da $360 = 12 \cdot 30$. Entrambi gli alberi terminano con le foglie $2, 2, 2, 3, 3, 5$, quindi $360 = 2^3 \cdot 3^2 \cdot 5$.
:::

## Esistenza e unicità

Una **scomposizione in primi** di $n$ è un modo di scrivere $n = p_1 p_2 \cdots p_k$ con primi $p_1 \leq p_2 \leq \dots \leq p_k$. Ordiniamo i primi in modo che l'ordine dei fattori non conti come differenza.

::: theorem thm:fundamental-theorem-arithmetic (Il teorema fondamentale dell'aritmetica)
Ogni numero naturale $n \geq 2$ ha esattamente una scomposizione in primi. Cioè, $n = p_1 \cdots p_k$ con $p_1 \leq \dots \leq p_k$ primi, e se anche $n = q_1 \cdots q_l$ con $q_1 \leq \dots \leq q_l$ primi, allora $k = l$ e $p_i = q_i$ per ogni $i$.
:::

::: proof
L'esistenza è la @prop:ind-prime-product: $n$ è un prodotto di primi, e li mettiamo in ordine.

Dimostriamo l'unicità per induzione forte su $n$. Sia $n \geq 2$, e supponiamo che ogni $m$ con $2 \leq m < n$ abbia una sola scomposizione in primi. Sia $n = p_1 \cdots p_k = q_1 \cdots q_l$ scomposto in primi in due modi.

Il primo $p_1$ divide $n = q_1 \cdots q_l$, quindi $p_1 = q_j$ per un certo $j$ (per il @cor:pc-euclid-many). Allo stesso modo $q_1 = p_i$ per un certo $i$. Allora $p_1 = q_j \geq q_1$ e $q_1 = p_i \geq p_1$, quindi $p_1 = q_1$.

Se $k = 1$, allora $n = p_1$ è primo, e $q_2 \cdots q_l = n / q_1 = 1$. Un prodotto di uno o più primi è maggiore o uguale a 2, quindi $l = 1$. Allo stesso modo $l = 1$ dà $k = 1$. Siano ora $k, l \geq 2$, e semplifichiamo $p_1 = q_1$:
$$ m = p_2 \cdots p_k = q_2 \cdots q_l . $$
Qui $2 \leq m < n$, quindi per l'ipotesi induttiva le due scomposizioni di $m$ sono uguali: $k - 1 = l - 1$, e $p_i = q_i$ per $i \geq 2$.
:::

::: lean thm:fundamental-theorem-arithmetic
:::

Questo è il **teorema fondamentale dell'aritmetica**. Il Capitolo 7 ha dimostrato l'esistenza per induzione forte, e lo stesso metodo dimostra l'unicità. L'elemento nuovo è il lemma di Euclide, e attraverso di esso l'identità di Bézout. Scriviamo la scomposizione con potenze, come $n = p_1^{a_1} p_2^{a_2} \cdots p_r^{a_r}$ con primi distinti $p_1 < \dots < p_r$ ed esponenti $a_i \geq 1$. Per esempio $360 = 2^3 \cdot 3^2 \cdot 5$ e $1001 = 7 \cdot 11 \cdot 13$.

## Che cosa ci dice la scomposizione

::: example ex:pc-divisors-of-12 (I divisori di 12)
Il numero $12 = 2^2 \cdot 3$ ha come divisori 1, 2, 3, 4, 6 e 12. Scrivi ognuno con i primi di 12: $1 = 2^0 3^0$, $2 = 2^1 3^0$, $4 = 2^2 3^0$, $3 = 2^0 3^1$, $6 = 2^1 3^1$ e $12 = 2^2 3^1$. L'esponente di 2 percorre 0, 1, 2, e quello di 3 percorre 0, 1. Quindi ci sono $3 \cdot 2 = 6$ divisori.
:::

::: proposition prop:pc-divisors (Divisori dalla scomposizione)
Sia $n = p_1^{a_1} \cdots p_r^{a_r}$. Un intero positivo $d$ divide $n$ se e solo se $d = p_1^{b_1} \cdots p_r^{b_r}$ con $0 \leq b_i \leq a_i$ per ogni $i$.
:::

::: proof
Se $d$ ha questa forma, allora $n = d \cdot p_1^{a_1 - b_1} \cdots p_r^{a_r - b_r}$, quindi $d \mid n$. Viceversa, sia $n = de$. Mettiamo insieme le scomposizioni in primi di $d$ e di $e$. Formano una scomposizione in primi di $n$, e per l'unicità è proprio quella di $n$. Quindi ogni primo di $d$ è uno tra $p_1, \dots, p_r$, e compare in $d$ al massimo tante volte quante in $n$.
:::

La proposizione trasforma le domande sui divisori in domande sugli esponenti. Per esempio $360 = 2^3 \cdot 3^2 \cdot 5$ ha $4 \cdot 3 \cdot 2 = 24$ divisori positivi, e $60 = 2^2 \cdot 3 \cdot 5$ ne ha 12, i punti della @fig:divisor-lattice-60. Un divisore comune di $a$ e $b$ ha, per ogni primo, un esponente al massimo uguale al minore dei due esponenti. Quindi il MCD prende l'esponente minore di ogni primo, e il mcm quello maggiore:
$$ 360 = 2^3 \cdot 3^2 \cdot 5, \quad 84 = 2^2 \cdot 3 \cdot 7, \quad \gcd = 2^2 \cdot 3 = 12, \quad \operatorname{lcm} = 2^3 \cdot 3^2 \cdot 5 \cdot 7 = 2520 . $$
Poiché $\min(x, y) + \max(x, y) = x + y$, questo dà una seconda dimostrazione di $\gcd(a, b) \operatorname{lcm}(a, b) = ab$ (@prop:gcd-times-lcm). Per numeri grandi l'algoritmo di Euclide resta il metodo migliore: non richiede nessuna scomposizione, e nessuno conosce un modo veloce per scomporre numeri grandi. La @sec:rsa usa questo fatto.

Il teorema dà anche una dimostrazione breve che $\sqrt{2}$ è irrazionale (@thm:no-rational-square-two). Se $a^2 = 2b^2$ per interi positivi $a$ e $b$, conta i fattori 2 nei due membri. In $a^2$ l'esponente di 2 è il doppio dell'esponente in $a$, quindi è pari. In $2b^2$ è dispari. Per l'unicità i due esponenti sono uguali, il che è una contraddizione.

::: pitfall pit:pc-uniqueness-not-free
Non pensare che l'unicità sia ovvia e che solo l'esistenza abbia bisogno di una dimostrazione. Ecco un sistema numerico in cui non vale. Usa solo i numeri pari $2, 4, 6, \dots$, e chiama un numero pari «E-primo» se non è un prodotto di due numeri pari. Allora 2, 6, 10 e 30 sono E-primi, e
$$ 60 = 2 \cdot 30 = 6 \cdot 10 $$
sono due scomposizioni diverse in E-primi. A non valere più è il lemma di Euclide: l'E-primo 6 divide $2 \cdot 30$, ma né 2 né 30 è 6 volte un numero pari. L'unicità in $\mathbb{N}$ dipende dall'identità di Bézout.
:::

::: check chk:pc-fta
1. Trova le scomposizioni in primi di 1001, 720 e 2024.
2. Quanti divisori positivi ha 720?
3. Trova il MCD e il mcm di $2^3 \cdot 3^2 \cdot 5$ e $2 \cdot 3^4 \cdot 7$.
4. Nella dimostrazione di unicità, perché $k = 1$ vale se e solo se vale $l = 1$?
:::
