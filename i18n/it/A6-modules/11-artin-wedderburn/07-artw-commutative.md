---
title: Il caso commutativo
source: content/A6-modules/11-artin-wedderburn/07-artw-commutative.md
source_hash: "7cca6850"
translator: agent
reviewed_by: ""
---

## Prodotti di campi

Per un anello commutativo il teorema di Artin-Wedderburn dice meno, ma è più facile da usare. Gli anelli di matrici scompaiono, e gli anelli a divisione diventano campi.

::: theorem thm:artw-commutative (Anelli semisemplici commutativi)
1. Un anello semisemplice commutativo è un prodotto finito di campi, unico a meno dell'ordine e di isomorfismi.
2. Un anello artiniano commutativo senza elementi nilpotenti diversi da $0$ è un prodotto finito di campi.
3. Sia $k$ un campo e $f \in k[x]$ di grado almeno $1$. Allora $k[x]/(f)$ è semisemplice esattamente quando $f$ non ha fattori quadrati. Se $f = c \, p_1 \cdots p_m$ con $p_i$ irriducibili monici distinti e $c \in k^\times$, allora $k[x]/(f) \cong \prod_{i=1}^{m} k[x]/(p_i)$.
:::

::: proof
1. Per il @thm:artw-artin-wedderburn, $R \cong \prod M_{n_i}(D_i)$. Ogni fattore è commutativo. Se $n_i \geq 2$, allora $E_{12} E_{21} = E_{11}$ e $E_{21} E_{12} = E_{22}$ sono diversi, quindi $n_i = 1$. Allora $D_i$ è un anello a divisione commutativo, cioè un campo. L'unicità fa parte del @thm:artw-artin-wedderburn.

2. Un ideale $I$ con $I^m = 0$ è formato da elementi nilpotenti, quindi $I = 0$. Per il @thm:artw-no-nilpotent l'anello è semisemplice, e si applica il punto 1.

3. Sia $f = c \, p_1 \cdots p_m$ con $p_i$ distinti. Gli ideali $(p_i)$ sono a due a due coprimi, poiché un fattore comune di $p_i$ e $p_j$ sarebbe un elemento invertibile. Per il @thm:rcrt-crt, $k[x]/(f) \cong \prod k[x]/(p_i)$, un prodotto di campi, che è semisemplice per la @prop:ssm-matrix-ring. Se $p^2$ divide $f$ per un certo $p$ di grado almeno $1$, sia $g = f/p$. Allora $g \notin (f)$ e $g^2 = f \cdot (f/p^2) \in (f)$. Quindi la classe di $g$ è un elemento nilpotente non nullo, e l'ideale che genera è nilpotente. Per la seconda parte del @thm:artw-no-nilpotent, $k[x]/(f)$ non è semisemplice.
:::

::: lean thm:artw-commutative
:::

Il punto 3 dà esempi immediati. Su $\mathbb{Q}$, $x^3 - x = x(x - 1)(x + 1)$, quindi $\mathbb{Q}[x]/(x^3 - x) \cong \mathbb{Q}^3$. Su $\mathbb{R}$, $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$, quindi $\mathbb{R}[x]/(x^4 - 1) \cong \mathbb{R} \times \mathbb{R} \times \mathbb{C}$, che è $\mathbb{R}[C_4]$. Su $\mathbb{F}_2$, $x^3 + 1 = (x + 1)(x^2 + x + 1)$, quindi $\mathbb{F}_2[x]/(x^3 + 1) \cong \mathbb{F}_2 \times \mathbb{F}_4$. L'anello $\mathbb{Z}/12$ è artiniano, ma non è un prodotto di campi, poiché $6^2 = 36 \equiv 0$. Lo stesso ragionamento del punto 3 funziona su $\mathbb{Z}$: poiché $2^2$ divide $12$, la classe di $12/2 = 6$ è un elemento nilpotente non nullo.

In caratteristica $p$ il polinomio $x^p - 1 = (x - 1)^p$ ha un fattore quadrato. L'anello $\mathbb{F}_p[C_p] \cong \mathbb{F}_p[x]/((x - 1)^p)$ ha l'elemento nilpotente non nullo $x - 1$, quindi non è semisemplice. Questo è il caso $\operatorname{char} k \mid n$ del @thm:ssm-cyclic-group.

La condizione nel punto 3 è «nessun fattore quadrato», che è più debole di «nessuna radice multipla». Su $\mathbb{Q}$ le due condizioni coincidono, e il criterio con $\gcd(f, f')$ dell'@alg:ssm-test decide entrambe. Su $k = \mathbb{F}_p(t)$ il polinomio $f = x^p - t$ è irriducibile, quindi $k[x]/(f)$ è un campo. Tuttavia $f' = 0$, e $f$ ha una sola radice di molteplicità $p$ su un campo di spezzamento (@ex:sepn-xp-t). Il @pit:ssm-derivative-char-p incontra lo stesso esempio per gli operatori.

Gli idempotenti di un prodotto di campi sono facili da elencare. In $K_1 \times \dots \times K_m$ un elemento $e$ con $e^2 = e$ ha ogni coordinata uguale a $0$ o $1$, quindi ci sono $2^m$ idempotenti. Per $\mathbb{Q}[x]/(x^3 - x)$ i tre idempotenti primitivi sono i polinomi di Lagrange
$$ e_0 = 1 - x^2 , \qquad e_1 = \tfrac{1}{2}(x^2 + x) , \qquad e_{-1} = \tfrac{1}{2}(x^2 - x) , $$
con $e_a(b) = 1$ se $b = a$ e $0$ per le altre radici $b$ di $x^3 - x$. La loro somma è $1$.

::: check chk:artw-commutative
1. Scrivi $\mathbb{Q}[x]/(x^4 - 1)$ e $\mathbb{C}[x]/(x^4 - 1)$ come prodotti di campi.
2. $\mathbb{F}_3[x]/(x^2 + 1)$ è semisemplice? E $\mathbb{F}_2[x]/(x^2 + 1)$?
3. Per quali $n$ l'anello $\mathbb{Z}/n$ è semisemplice?
:::
