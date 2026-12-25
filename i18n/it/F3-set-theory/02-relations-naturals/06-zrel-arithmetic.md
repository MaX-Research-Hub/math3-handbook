---
title: Aritmetica e ordine su omega
source: content/F3-set-theory/02-relations-naturals/06-zrel-arithmetic.md
source_hash: "a04bd95b"
translator: agent
reviewed_by: ""
---

Con il teorema di ricorsione definiamo l'addizione e la moltiplicazione su $\omega$ come F1, Capitolo 11, le ha definite su un sistema di Peano. Le regole dell'aritmetica che F1 dedusse dagli assiomi di Peano valgono in $\omega$ con le stesse dimostrazioni. Il fatto nuovo in questa sezione riguarda l'ordine: per i naturali di von Neumann, $m < n$ significa $m \in n$.

## Addizione e moltiplicazione

Fissa $m \in \omega$. Il teorema di ricorsione, con $X = \omega$, $a = m$ e $g = s$, dà una funzione $n \mapsto m + n$ con
$$ m + 0 = m, \qquad m + S(n) = S(m + n) . $$
Un secondo uso, con $a = 0$ e $g(x) = x + m$, dà $n \mapsto m \cdot n$ con
$$ m \cdot 0 = 0, \qquad m \cdot S(n) = m \cdot n + m . $$
Un uso del teorema per ogni $m$ dà una funzione per ogni $m$. Per ottenere l'addizione come un'unica funzione $\omega \times \omega \to \omega$, raccogliamo queste funzioni. L'insieme $\{((m, n), m + n) : m, n \in \omega\}$ si ricava da $(\omega \times \omega) \times \omega$ per separazione, con la formula «esiste un'approssimazione per $m$ il cui valore in $n$ è $k$».

::: example ex:zrel-two-plus-two (2 + 2 = 4 come insiemi)
Poiché $1 = S(0)$ e $2 = S(1)$:
$$ 2 + 2 = 2 + S(1) = S(2 + 1) = S(2 + S(0)) = S(S(2 + 0)) = S(S(2)) = S(3) = 4 . $$
Ogni passo è una delle due regole dell'addizione. Come insiemi, $S(S(2)) = \{0, 1, 2, 3\}$, l'insieme della @fig:zrel-opening.
:::

F1 dimostrò dagli assiomi di Peano che l'addizione e la moltiplicazione sono associative e commutative, che la moltiplicazione è distributiva rispetto all'addizione e che vale la cancellazione (@prop:nat-add-comm, @prop:nq-add-cancel, @prop:nq-mul-rules). Queste dimostrazioni usano solo gli assiomi di Peano e le due ricorsioni, quindi per il @thm:zrel-omega-peano sono dimostrazioni su $\omega$. Non le ripetiamo.

## L'ordine è appartenenza

F1 definì $m \le n$ come «$n = m + k$ per un certo $k$» e $m < n$ come «$m \le n$ e $m \ne n$» (@def:nq-nat-order). Per i naturali di von Neumann c'è una descrizione più breve.

::: proposition prop:zrel-order-membership (Ordine e appartenenza)
Per ogni $m, n \in \omega$:

1. $m < n$ se e solo se $m \in n$;
2. se $m \in n$, allora $m \subsetneq n$.

Quindi ogni naturale è l'insieme dei naturali minori di esso: $n = \{m \in \omega : m < n\}$.
:::

::: proof
Mostriamo prima che $m < S(n)$ se e solo se $m < n$ oppure $m = n$. Se $m < S(n)$, allora $S(n) = m + k$ con $k \ne 0$. Per l'@ex:zrel-zero-or-successor, $k = S(j)$ per un certo $j$, quindi $S(n) = m + S(j) = S(m + j)$ e $n = m + j$, poiché $s$ è iniettiva. Quindi $m \le n$. Viceversa, se $m \le n$, allora $n = m + j$ e $S(n) = m + S(j)$, quindi $m \le S(n)$. Inoltre $m \ne S(n)$, perché da $m = m + S(j)$ seguirebbe $S(j) = 0$ per cancellazione.

Ora dimostriamo il punto 1 per induzione su $n$. Sia $A$ l'insieme degli $n \in \omega$ tali che per ogni $m \in \omega$, $m < n$ vale esattamente quando $m \in n$. Allora $0 \in A$: nessun $m$ soddisfa $m < 0$ e nessun $m$ appartiene a $0 = \emptyset$. Sia $n \in A$ e $m \in \omega$. Allora
$$ m < S(n) \iff m < n \text{ oppure } m = n \iff m \in n \text{ oppure } m = n \iff m \in S(n) . $$
Quindi $S(n) \in A$, e $A = \omega$ per il @thm:zrel-omega-induction.

Per il punto 2, sia $m \in n$. Poiché $n$ è transitivo, $m \subseteq n$. Inoltre $m \ne n$, perché $m \in m$ è falso (@thm:zfc-no-self-member). Quindi $m \subsetneq n$.
:::

::: lean prop:zrel-order-membership
:::

Vale anche il viceversa del punto 2: per i naturali, $m \subsetneq n$ implica $m \in n$. La sua dimostrazione richiede più attenzione, e l'@exr:zrel-subset-member la chiede. Con essa, le tre relazioni $m < n$, $m \in n$ e $m \subsetneq n$ coincidono su $\omega$. Quindi possiamo leggere l'ordine dagli insiemi: $1 \in 3$ perché $3 = \{0, 1, 2\}$, e $\{0\} \subsetneq \{0, 1, 2\}$.

## Omega è ben ordinato

F1 dimostrò che ogni insieme non vuoto di numeri naturali ha un elemento minimo (@thm:well-ordering). Per $\omega$ l'assioma di fondazione dà una dimostrazione breve.

::: proposition prop:zrel-omega-well-ordered (omega è ben ordinato per appartenenza)
Ogni sottoinsieme non vuoto $X$ di $\omega$ ha un elemento minimo: un $m \in X$ con $m \le k$ per ogni $k \in X$.
:::

::: proof
Per l'assioma di fondazione (@def:zfc-foundation), $X$ ha un elemento $m$ con $m \cap X = \emptyset$. Sia $k \in X$. Se $k < m$, allora $k \in m$ per la @prop:zrel-order-membership, quindi $k \in m \cap X$, che è vuoto. Quindi $k < m$ è falso, e $m \le k$, poiché l'ordine di $\omega$ è totale (F1, @prop:nq-nat-order).
:::

::: lean prop:zrel-omega-well-ordered
:::

Quindi $\omega$ con $\in$ è un insieme ben ordinato: un ordine totale in cui ogni sottoinsieme non vuoto ha un elemento minimo. Il Capitolo 3 chiama ordinale un insieme transitivo ben ordinato da $\in$, e allora ogni numero naturale e $\omega$ stesso sono ordinali. Sono i primi ordinali, e $\omega$ è il più piccolo ordinale che non è un numero naturale.

::: check chk:zrel-arithmetic
1. Calcola $2 \cdot 2$ con le due regole della moltiplicazione, passo per passo.
2. Usa la @prop:zrel-order-membership per stabilire se $2 \in 4$ e se $4 \in 2$.
3. Nella dimostrazione della @prop:zrel-omega-well-ordered, quale elemento di $X = \{2, 3, 5\}$ si ottiene dalla fondazione?
:::
