---
title: Soluzioni
source: content/F1-proofs/04-sets/solutions.md
source_hash: "e208f086"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sets-elements
1. $\{-2, -1, 0, 1, 2\}$, e $\{0, 1, 4\}$: i quadrati dei cinque numeri sono $4, 1, 0, 1, 4$, e un insieme elenca ciascuno di essi una sola volta.
2. Due, uno e due. L'insieme $\{\{1, 2\}\}$ ha un elemento, l'insieme $\{1, 2\}$. L'insieme $\{\varnothing, \{\varnothing\}\}$ ha i due elementi distinti $\varnothing$ e $\{\varnothing\}$.
3. No: gli elementi sono $\{1\}$ e $2$, e il numero 1 non è nessuno dei due. Sì: $\{1\}$ è un elemento.
:::

::: answer chk:sets-subsets
1. Vero, falso, falso, vero, falso. L'insieme $\{2\}$ non è un sottoinsieme di $\{1, \{2\}\}$, perché $2$ non ne è un elemento. L'intervallo $[0, 1]$ contiene 0, e $0 \notin (0, 2)$.
2. Sia $n = 4k$ con $k \in \mathbb{Z}$. Allora $n = 2(2k)$ con $2k \in \mathbb{Z}$, quindi $n$ è pari. L'inclusione è propria: $2$ è pari, ma $4k = 2$ non ha soluzione intera $k$.
3. $\varnothing$, $\{a\}$, $\{b\}$ e $\{a, b\}$.
:::

::: answer chk:sets-operations
1. $A \cup B = \{1, 2, 3, 4, 5, 6, 8, 10\}$, $A \cap B = \{2, 4\}$, $A \setminus B = \{1, 3, 5\}$, $B \setminus A = \{6, 8, 10\}$ e $A^{c} = \{6, 7, 8, 9, 10\}$.
2. $(0, 5) \cap [3, 8) = [3, 5)$ e $(0, 5) \setminus [3, 8) = (0, 3)$.
3. $A \setminus (B \cup C)$ è la regione 1. $(A \cup B) \cap C$ è formato dalle regioni 5, 6 e 7.
:::

::: answer chk:sets-laws
1. $B \cap C$ è formato dalle regioni 6 e 7, quindi il membro di sinistra è formato dalle regioni 1, 4, 5, 6, 7. $A \cup B$ è formato da 1, 2, 4, 5, 6, 7 e $A \cup C$ da 1, 3, 4, 5, 6, 7. Le loro regioni comuni sono 1, 4, 5, 6, 7. I due membri coincidono.
2. Per $x \in U$: $x \in A \setminus B \iff (x \in A \text{ e } x \notin B) \iff (x \in A \text{ e } x \in B^{c}) \iff x \in A \cap B^{c}$.
3. No. Con $A = B = C = \{1\}$, il membro di sinistra è $\{1\} \setminus \varnothing = \{1\}$, e il membro di destra è $\varnothing \setminus \{1\} = \varnothing$.
:::

::: answer chk:sets-families
1. L'unione è $\mathbb{N}$, poiché ogni $n$ appartiene ad $A_n$. $A_3 \cap A_4 = \{3, 4\} \cap \{4, 5\} = \{4\}$.
2. $\bigcup_{n=1}^{\infty} [0, n] = [0, \infty)$, poiché ogni $x \geq 0$ è minore o uguale a un intero $n$. $\bigcap_{n=1}^{\infty} [0, \tfrac1n] = \{0\}$: il numero 0 sta in ogni intervallo, e ogni $x > 0$ esce dall'intervallo quando $\tfrac1n < x$.
3. Gli intervalli $[0, \tfrac1n]$ sono chiusi, quindi contengono tutti 0. Gli intervalli $(0, \tfrac1n)$ escludono 0, e ogni numero positivo ne esce per un qualche $n$.
:::

::: answer chk:sets-power-products
1. $\{a, b\}$, $\{a, c\}$ e $\{b, c\}$. $\mathcal{P}(\{1\})$ ha 2 elementi, quindi $\mathcal{P}(\mathcal{P}(\{1\}))$ ne ha $2^2 = 4$.
2. $\{(0, 0), (0, 1), (1, 0), (1, 1)\}$. $\{0, 1\}^3$ ha $2^3 = 8$ elementi.
3. Sì: $1 \in \{1, 2\}$ e $\{2\} \in \mathcal{P}(\{2\})$.
:::

::: answer chk:sets-russell
1. Sì, il numero nella riga $s_2$ e colonna $s_2$ è 1. Quindi $s_2$ non ha la proprietà $x \notin x$, e $s_2$ non sta in $R$: il numero di $R$ nella riga $s_2$ è 0.
2. $\varnothing \notin \varnothing$ e $\{\varnothing\} \notin \{\varnothing\}$, quindi l'insieme è $\{\varnothing, \{\varnothing\}\} = A$. Non è un elemento di $A$: ha due elementi, mentre $\varnothing$ non ne ha alcuno e $\{\varnothing\}$ ne ha uno.
3. La regola riguarda solo gli uomini, quindi non dice nulla sulla barbiera. Lei può radersi oppure no, e nessun enunciato porta alla propria negazione.
:::

## Esercizi

::: solution exr:sets-list-elements
1. $\{-2, -1, 0, 1, 2\}$.
2. $x^2 = 2x$ significa $x(x - 2) = 0$, quindi l'insieme è $\{0, 2\}$.
3. $\{1, 4, 7, 10\}$.
4. I divisori di 30 sono 1, 2, 3, 5, 6, 10, 15, 30, e quelli dispari formano $\{1, 3, 5, 15\}$.
5. $x + 5 = 2$ dà $x = -3$, che non sta in $\mathbb{N}$. L'insieme è $\varnothing$.
:::

::: solution exr:sets-member-or-subset
1. Vero.
2. Entrambi veri: $\{1\}$ è un elemento di $A$, e il suo unico elemento 1 sta in $A$.
3. Falso: 2 è un elemento dell'elemento $\{2, 3\}$, non di $A$.
4. Falso, poiché $2 \notin A$. (Invece $\{2, 3\} \in A$ è vero.)
5. $\varnothing \in A$ è falso. $\varnothing \subseteq A$ è vero, come per ogni insieme.
6. Vero: gli elementi sono $1$, $\{1\}$ e $\{2, 3\}$.
:::

::: solution exr:sets-operations-compute
Qui $A = \{2, 4, 6, 8, 10, 12\}$, $B = \{1, 2, 3, 4, 6, 12\}$ e $C = \{8, 9, 10, 11, 12\}$. Allora $A \cap B = \{2, 4, 6, 12\}$, $A \cup C = \{2, 4, 6, 8, 9, 10, 11, 12\}$, $B \setminus A = \{1, 3\}$, $C^{c} = \{1, 2, \dots, 7\}$, $(A \cup B)^{c} = \{5, 7, 9, 11\}$ e $A \cap B \cap C = \{12\}$.
:::

::: solution exr:sets-intervals
1. $(2, 4)$.
2. $[-1, 6]$.
3. $[-1, 2]$: i numeri da $-1$ a 2 restano, e 2 resta perché l'intervallo $(2, 6]$ lo esclude.
4. $\{x \in \mathbb{R} \mid x \leq 0\} \cup (1, \infty)$, che scriviamo anche come $(-\infty, 0] \cup (1, \infty)$.
5. $x^2 > 4$ vale quando $x > 2$ oppure $x < -2$, quindi l'insieme è $(-\infty, -2) \cup (2, \infty)$.
:::

::: solution exr:sets-power-set-compute
1. $\varnothing$, $\{a\}$, $\{b\}$, $\{c\}$, $\{a, b\}$, $\{a, c\}$, $\{b, c\}$, $\{a, b, c\}$.
2. $\mathcal{P}(\varnothing) = \{\varnothing\}$ e $\mathcal{P}(\mathcal{P}(\varnothing)) = \mathcal{P}(\{\varnothing\}) = \{\varnothing, \{\varnothing\}\}$.
3. $2^5 = 32$. L'insieme $\mathcal{P}(\{1, 2\})$ ha 4 elementi, quindi il suo insieme delle parti ne ha $2^4 = 16$.
:::

::: solution exr:sets-product-compute
1. $A \times B = \{(1, x), (1, y), (1, z), (2, x), (2, y), (2, z)\}$ e
   $$ B \times A = \{(x, 1), (y, 1), (z, 1), (x, 2), (y, 2), (z, 2)\} . $$
2. $A \times A = \{(1, 1), (1, 2), (2, 1), (2, 2)\}$, e $\lvert A \times B \times A \rvert = 2 \cdot 3 \cdot 2 = 12$.
3. Una coppia presente in entrambi gli insiemi ha la prima componente in $A$ e in $B$. Poiché $A \cap B = \varnothing$, non esiste una tale coppia, e l'intersezione è $\varnothing$.
:::

::: solution exr:sets-union-subset
Supponi $A \subseteq B$. Per il punto 5 della @prop:sets-basic-laws, $B \subseteq A \cup B$. Per l'altra inclusione, sia $x \in A \cup B$. Allora $x \in A$ oppure $x \in B$. Nel primo caso $x \in B$ poiché $A \subseteq B$, e nel secondo caso $x \in B$ subito. Quindi $A \cup B \subseteq B$, e $A \cup B = B$.

Viceversa, supponi $A \cup B = B$, e sia $x \in A$. Allora $x \in A \cup B$, e $A \cup B = B$, quindi $x \in B$. Quindi $A \subseteq B$.
:::

::: solution exr:sets-difference-laws
1. Per ogni $x$: $x \in A \setminus (B \cup C)$ significa $x \in A$ e non ($x \in B$ oppure $x \in C$). Per la legge di De Morgan questo è $x \in A$ e $x \notin B$ e $x \notin C$. Ciò equivale a ($x \in A$ e $x \notin B$) e ($x \in A$ e $x \notin C$), cioè $x \in (A \setminus B) \cap (A \setminus C)$.
2. Allo stesso modo: $x \in A$ e non ($x \in B$ e $x \in C$) significa $x \in A$ e ($x \notin B$ oppure $x \notin C$). Per la legge distributiva questo è ($x \in A$ e $x \notin B$) oppure ($x \in A$ e $x \notin C$), cioè $x \in (A \setminus B) \cup (A \setminus C)$.
3. $x \in A \setminus (A \setminus B)$ significa $x \in A$ e non ($x \in A$ e $x \notin B$), cioè $x \in A$ e ($x \notin A$ oppure $x \in B$). Se $x \in A$, il caso $x \notin A$ è impossibile, quindi ciò dice $x \in A$ e $x \in B$, cioè $x \in A \cap B$.
:::

::: solution exr:sets-false-laws
1. $A = \varnothing$ e $B = \{1\}$: il membro di sinistra è $\{1\}$, il membro di destra $\varnothing$. In generale $(A \setminus B) \cup B = A \cup B$.
2. $A = \{1\}$ e $B = C = \varnothing$: il membro di sinistra è $\{1\}$, il membro di destra $\varnothing$. Il membro di sinistra contiene tutto $A$; il membro di destra solo la parte di $A$ dentro $C$.
3. $A = B = C = \{1\}$: il membro di sinistra è $\{1\}$, il membro di destra $\varnothing$. Il membro di sinistra mantiene la parte di $A$ dentro $B \cap C$, e il membro di destra no.
4. $A = \{1\}$, $B = \varnothing$, $C = \{1\}$: entrambe le unioni sono $\{1\}$, ma $A \neq B$. L'unione non può vedere la parte di $A$ dentro $C$.
:::

::: solution exr:sets-power-set-laws
1. Supponi $A \subseteq B$, e sia $S \in \mathcal{P}(A)$. Allora $S \subseteq A$ e $A \subseteq B$, quindi $S \subseteq B$ per la @prop:sets-subset-basics, e $S \in \mathcal{P}(B)$. Viceversa, supponi $\mathcal{P}(A) \subseteq \mathcal{P}(B)$. Poiché $A \in \mathcal{P}(A)$, anche $A \in \mathcal{P}(B)$, cioè $A \subseteq B$.
2. Sia $S \in \mathcal{P}(A \cap B)$. Poiché $A \cap B \subseteq A$ e $A \cap B \subseteq B$, si ha $S \subseteq A$ e $S \subseteq B$, quindi $S \in \mathcal{P}(A) \cap \mathcal{P}(B)$. Viceversa, sia $S \subseteq A$ e $S \subseteq B$. Ogni $x \in S$ sta allora in $A$ e in $B$, quindi $S \subseteq A \cap B$.
3. Se $S \subseteq A$, allora $S \subseteq A \cup B$, e lo stesso vale per $S \subseteq B$. Per $A = \{1\}$ e $B = \{2\}$, l'insieme $\{1, 2\}$ sta in $\mathcal{P}(A \cup B)$ ma non in $\mathcal{P}(A) \cup \mathcal{P}(B)$.
:::

::: solution exr:sets-product-laws
Gli elementi di ciascun membro sono coppie ordinate. Per una coppia $(x, y)$:
$$ (x, y) \in A \times (B \cup C) \iff x \in A \text{ e } (y \in B \text{ oppure } y \in C) \iff (x \in A \text{ e } y \in B) \text{ oppure } (x \in A \text{ e } y \in C), $$
e l'ultimo enunciato dice $(x, y) \in (A \times B) \cup (A \times C)$. Il passo intermedio è la legge distributiva della «e» rispetto alla «o». La seconda legge ha la stessa dimostrazione con la «e» al posto della «o». In una griglia, $A \times (B \cup C)$ è l'insieme delle righe degli elementi di $B \cup C$, ed è l'unione delle righe di $B$ e delle righe di $C$.
:::

::: solution exr:sets-lean-laws
1. Dopo `ext x` l'obiettivo è `x ∈ A ∩ (B ∪ C) ↔ x ∈ A ∩ B ∪ A ∩ C`. La tattica `simp only [Set.mem_inter_iff, Set.mem_union]` trasforma ogni appartenenza negli enunciati `x ∈ A`, `x ∈ B` e `x ∈ C` uniti da `∧` e `∨`. L'obiettivo è allora una legge logica, e la tattica `tauto` la dimostra. Mathlib ha la legge come `Set.inter_union_distrib_left`.
2. Dopo `ext x`, la tattica `simp only [Set.mem_compl_iff, Set.mem_union, Set.mem_inter_iff]` dà l'obiettivo `¬(x ∈ A ∨ x ∈ B) ↔ x ∉ A ∧ x ∉ B`, che è la legge di De Morgan per gli enunciati, e `tauto` la dimostra. Mathlib ha la legge come `Set.compl_union`.
:::

::: hint exr:sets-symmetric-difference
1. $\{1, 2, 5\}$. Per il punto 2, un elemento sta esattamente in uno tra due insiemi quando sta nell'unione ma non nell'intersezione. Per il punto 3, dimostra che entrambi i membri sono l'insieme degli elementi che stanno in un numero dispari di insiemi tra $A$, $B$, $C$, cioè esattamente in uno o in tutti e tre. Nella @fig:venn-three entrambi i membri sono formati dalle regioni 1, 2, 3 e 7. Per il punto 4, prova con $X = A \mathbin{\triangle} B$, e usa i punti 2 e 3 per dimostrare che ogni soluzione coincide con esso.
:::

::: hint exr:sets-interval-families
1. $(0, 2)$. Ogni $x$ con $0 < x < 2$ soddisfa $\tfrac1n \leq x \leq 2 - \tfrac1n$ per $n$ abbastanza grande, per la proprietà archimedea; 0 e 2 non stanno in alcun intervallo.
2. $\{0\}$, come nell'@ex:sets-intersection-intervals.
3. $\varnothing$: ogni numero reale $x$ non sta in $[n, \infty)$ per un intero $n > x$.
4. $\mathbb{R}$ e $\{1\}$.
:::

::: hint exr:sets-kuratowski
Se $a = b$, l'insieme $\{\{a\}, \{a, b\}\}$ è $\{\{a\}\}$, con un elemento. Quindi i due insiemi hanno lo stesso numero di elementi, e $a = b$ esattamente quando $c = d$. Nel caso $a \neq b$, l'insieme a un elemento $\{a\}$ deve essere uguale all'insieme a un elemento $\{c\}$, e allora $\{a, b\} = \{c, d\}$ dà $b = d$. Per una scelta più semplice prova con $a = \{1\}$, $b = 2$, $c = \{2\}$ e $d = 1$.
:::

::: hint exr:sets-count-union
1. I tre insiemi sono disgiunti, $\lvert A \rvert = \lvert A \setminus B \rvert + \lvert A \cap B \rvert$, e lo stesso vale per $B$.
2. $\lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert$. Controlla quante volte ciascuna delle regioni da 1 a 7 viene contata nel membro di destra.
3. $500 + 333 + 200 - 166 - 100 - 66 + 33 = 734$.
:::

::: hint exr:sets-power-set-induction
I sottoinsiemi che non contengono $a$ sono i sottoinsiemi di $A \setminus \{a\}$. I sottoinsiemi $S$ che contengono $a$ corrispondono ai sottoinsiemi $S \setminus \{a\}$ di $A \setminus \{a\}$, e rimettere $a$ fa tornare indietro. Quindi $\mathcal{P}(A)$ è l'unione di due gruppi disgiunti di $\lvert \mathcal{P}(A \setminus \{a\}) \rvert$ sottoinsiemi ciascuno. Il lemma di Mathlib dice che il numero di elementi di `s.powerset` è `2 ^ s.card`.
:::

::: hint exr:sets-no-universal-set
1. Se $R_A \in A$, allora per $x = R_A$ la definizione dà $R_A \in R_A$ se e solo se $R_A \notin R_A$, come nel @thm:russell.
2. Se un insieme $V$ contenesse ogni insieme, allora $R_V$ sarebbe un insieme, e il punto 1 dà $R_V \notin V$.
3. Il punto 1 dà l'insieme $R_A$. Per $A = \{\varnothing\}$, $R_A = \{\varnothing\}$, e $\{\varnothing\} \notin \{\varnothing\}$.
4. Se $W$ fosse l'insieme di tutti gli insiemi $\{x\}$, allora l'unione degli elementi di $W$ conterrebbe ogni insieme $x$, contro il punto 2.
:::
