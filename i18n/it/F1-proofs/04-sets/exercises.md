---
title: Esercizi
source: content/F1-proofs/04-sets/exercises.md
source_hash: "5dc64429"
translator: agent
reviewed_by: ""
---

::: exercise exr:sets-list-elements {level=1}
Elenca gli elementi di ogni insieme.

1. $\{x \in \mathbb{Z} \mid \lvert x \rvert \leq 2\}$.
2. $\{x \in \mathbb{R} \mid x^2 = 2x\}$.
3. $\{3k + 1 \mid k \in \{0, 1, 2, 3\}\}$.
4. $\{n \in \mathbb{N} \mid n \text{ divide } 30 \text{ e } n \text{ è dispari}\}$.
5. $\{x \in \mathbb{N} \mid x + 5 = 2\}$.
:::

::: exercise exr:sets-member-or-subset {level=1}
Sia $A = \{1, \{1\}, \{2, 3\}\}$. Vero o falso?

1. $1 \in A$.
2. $\{1\} \in A$ e $\{1\} \subseteq A$.
3. $2 \in A$.
4. $\{2, 3\} \subseteq A$.
5. $\varnothing \in A$ e $\varnothing \subseteq A$.
6. $\lvert A \rvert = 3$.
:::

::: exercise exr:sets-operations-compute {level=1}
Sia $U = \{1, 2, \dots, 12\}$, $A = \{n \in U \mid n \text{ è pari}\}$, $B = \{n \in U \mid n \text{ divide } 12\}$ e $C = \{n \in U \mid n \geq 8\}$. Trova $A \cap B$, $A \cup C$, $B \setminus A$, $C^{c}$, $(A \cup B)^{c}$ e $A \cap B \cap C$.
:::

::: exercise exr:sets-intervals {level=1}
Scrivi ogni insieme come un intervallo o un'unione di intervalli.

1. $[-1, 4) \cap (2, 6]$.
2. $[-1, 4) \cup (2, 6]$.
3. $[-1, 4) \setminus (2, 6]$.
4. Il complementare di $(0, 1]$ in $\mathbb{R}$.
5. $\{x \in \mathbb{R} \mid x^2 > 4\}$.
:::

::: exercise exr:sets-power-set-compute {level=1}
1. Elenca gli elementi di $\mathcal{P}(\{a, b, c\})$.
2. Elenca gli elementi di $\mathcal{P}(\varnothing)$ e di $\mathcal{P}(\mathcal{P}(\varnothing))$.
3. Quanti elementi hanno $\mathcal{P}(\{1, 2, 3, 4, 5\})$ e $\mathcal{P}(\mathcal{P}(\{1, 2\}))$?
:::

::: exercise exr:sets-product-compute {level=1}
Siano $A = \{1, 2\}$ e $B = \{x, y, z\}$.

1. Elenca gli elementi di $A \times B$ e di $B \times A$.
2. Elenca gli elementi di $A \times A$ e trova $\lvert A \times B \times A \rvert$.
3. Trova $(A \times B) \cap (B \times A)$.
:::

::: exercise exr:sets-union-subset {level=2}
Siano $A$ e $B$ degli insiemi. Dimostra che $A \subseteq B$ se e solo se $A \cup B = B$.
:::

::: exercise exr:sets-difference-laws {level=2}
Siano $A$, $B$ e $C$ degli insiemi. Dimostra ragionando sugli elementi:

1. $A \setminus (B \cup C) = (A \setminus B) \cap (A \setminus C)$;
2. $A \setminus (B \cap C) = (A \setminus B) \cup (A \setminus C)$;
3. $A \setminus (A \setminus B) = A \cap B$.
:::

::: exercise exr:sets-false-laws {level=2}
Ogni formula è falsa per qualche scelta degli insiemi. Trova degli insiemi che lo mostrino e disegna un diagramma di Venn che spieghi l'errore.

1. $(A \setminus B) \cup B = A$.
2. $A \cup (B \cap C) = (A \cup B) \cap C$.
3. $A \setminus (B \setminus C) = (A \setminus B) \setminus C$.
4. Se $A \cup C = B \cup C$, allora $A = B$.
:::

::: exercise exr:sets-power-set-laws {level=2}
Siano $A$ e $B$ degli insiemi.

1. Dimostra che $A \subseteq B$ se e solo se $\mathcal{P}(A) \subseteq \mathcal{P}(B)$.
2. Dimostra che $\mathcal{P}(A \cap B) = \mathcal{P}(A) \cap \mathcal{P}(B)$.
3. Dimostra che $\mathcal{P}(A) \cup \mathcal{P}(B) \subseteq \mathcal{P}(A \cup B)$ e mostra con un esempio che i due insiemi possono essere diversi.
:::

::: exercise exr:sets-product-laws {level=2}
Siano $A$, $B$ e $C$ degli insiemi. Dimostra che $A \times (B \cup C) = (A \times B) \cup (A \times C)$ e che $A \times (B \cap C) = (A \times B) \cap (A \times C)$. Disegna la prima legge con una griglia come nella @fig:product-grid.
:::

::: exercise exr:sets-lean-laws {level=2 lean=true}
In Lean con Mathlib, un insieme `A : Set α` è una proprietà degli oggetti del tipo `α`, e `x ∈ A` è quella proprietà in `x`. Due insiemi sono uguali quando hanno gli stessi elementi: è il lemma `Set.ext`, la regola della @prop:extensionality.

1. Dimostra la prima legge distributiva della @prop:distributive-sets per gli insiemi `A B C : Set α`. Inizia con `ext x` per ridurre l'uguaglianza a una `↔` per un elemento `x`.
2. Dimostra la prima legge di De Morgan del @thm:de-morgan-sets, dove Lean scrive il complementare di `A` come `Aᶜ`.
:::

::: exercise exr:sets-symmetric-difference {level=3}
La differenza simmetrica di due insiemi è $A \mathbin{\triangle} B = (A \setminus B) \cup (B \setminus A)$, l'insieme degli elementi che stanno in esattamente uno tra $A$ e $B$.

1. Calcola $\{1, 2, 3, 4\} \mathbin{\triangle} \{3, 4, 5\}$ e colora $A \mathbin{\triangle} B$ in un diagramma di Venn.
2. Dimostra che $A \mathbin{\triangle} B = (A \cup B) \setminus (A \cap B)$, $A \mathbin{\triangle} \varnothing = A$ e $A \mathbin{\triangle} A = \varnothing$.
3. Dimostra che $(A \mathbin{\triangle} B) \mathbin{\triangle} C = A \mathbin{\triangle} (B \mathbin{\triangle} C)$.
4. Dimostra che $A \mathbin{\triangle} X = B$ ha esattamente una soluzione $X$ per dati insiemi $A$ e $B$.
:::

::: exercise exr:sets-interval-families {level=3}
Trova ogni unione o intersezione e dimostra la risposta con due inclusioni.

1. $\bigcup_{n=1}^{\infty} [\tfrac1n, 2 - \tfrac1n]$.
2. $\bigcap_{n=1}^{\infty} (-\tfrac1n, \tfrac1n)$.
3. $\bigcap_{n=1}^{\infty} [n, \infty)$.
4. $\bigcup_{n=1}^{\infty} [-n, n]$ e $\bigcap_{n=1}^{\infty} (1 - \tfrac1n, 1 + \tfrac1n)$.
:::

::: exercise exr:sets-kuratowski {level=3}
Definisci $(a, b) = \{\{a\}, \{a, b\}\}$ come nella @rem:sets-kuratowski. Dimostra che $\{\{a\}, \{a, b\}\} = \{\{c\}, \{c, d\}\}$ vale esattamente quando $a = c$ e $b = d$. Tratta a parte i casi $a = b$ e $a \neq b$. Poi mostra che la scelta più semplice $\{a, \{b\}\}$ non funziona: trova $a$, $b$, $c$, $d$ tali che $\{a, \{b\}\} = \{c, \{d\}\}$ ma $(a, b) \neq (c, d)$.
:::

::: exercise exr:sets-count-union {level=3}
Per insiemi finiti, $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$.

1. Dimostra questa regola. Scrivi $A \cup B$ come unione degli insiemi disgiunti $A \setminus B$, $A \cap B$ e $B \setminus A$.
2. Trova la regola per $\lvert A \cup B \cup C \rvert$, con le regioni della @fig:venn-three.
3. Quanti interi da 1 a 1000 sono divisibili per 2, per 3 o per 5?
:::

::: exercise exr:sets-power-set-induction {level=3 lean=true}
Dimostra la @prop:sets-power-set-size in un secondo modo. Sia $A$ un insieme con $n + 1$ elementi e fissa un elemento $a \in A$. Dividi i sottoinsiemi di $A$ in quelli che contengono $a$ e quelli che non lo contengono. Mostra che ogni gruppo ha tanti elementi quanti sono quelli di $\mathcal{P}(A \setminus \{a\})$. Concludi che $\lvert \mathcal{P}(A) \rvert = 2 \lvert \mathcal{P}(A \setminus \{a\}) \rvert$. Il Capitolo 7 trasforma questo passo in una dimostrazione per induzione. In Lean con Mathlib il risultato per un insieme finito `s : Finset α` è il lemma `Finset.card_powerset`; trovailo e leggi il suo enunciato.
:::

::: exercise exr:sets-no-universal-set {level=4 source=vanheijenoort1967}
La lettera di Russell a Frege del 1902 [@vanheijenoort1967, pagine 124-125] mostra che la regola di Frege porta a una contraddizione. Usa l'assioma di separazione della @sec:russell-paradox: per ogni insieme $A$ e ogni proprietà $P$, $\{x \in A \mid P(x)\}$ è un insieme.

1. Sia $A$ un insieme e sia $R_A = \{x \in A \mid x \notin x\}$. Dimostra che $R_A \notin A$.
2. Concludi che nessun insieme contiene tutti gli insiemi come elementi.
3. Dimostra che per ogni insieme $A$ esiste un insieme che non è un elemento di $A$, e trovane uno quando $A = \{\varnothing\}$.
4. Spiega perché la raccolta di tutti gli insiemi con un elemento non è un insieme. (Mostra che, con l'unione di un insieme di insiemi, potresti costruire da essa l'insieme di tutti gli insiemi.)
:::

## Parliamone

- Discuti con un compagno perché $\{1, 2\} = \{2, 1\}$ ma $(1, 2) \neq (2, 1)$. Trova tre cose nella vita quotidiana in cui l'ordine conta e tre in cui non conta.
- Spiega a un amico la differenza tra $\in$ e $\subseteq$, con una scatola di scatole. Poi chiedigli se $\varnothing \in \varnothing$ e se $\varnothing \subseteq \varnothing$.
- Discuti perché un diagramma di Venn con tre dischi dimostra una legge su tre insiemi, e perché quattro dischi non bastano per quattro insiemi. Prova a disegnare quattro insiemi con tutte e sedici le regioni.
- Insegna a qualcuno la dimostrazione di $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ con le due inclusioni. Fagli dire a ogni passo quale legge logica o quale definizione si sta usando.
- Un piccolo progetto: cerca le famiglie di insiemi che usa una biblioteca o un negozio, come i libri di ogni scaffale o i prodotti di ogni reparto. Scrivi alcune loro unioni e intersezioni e trovane due disgiunte.
