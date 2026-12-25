---
title: Maggioranti ed estremo superiore
source: content/F1-proofs/06-relations/07-upper-bounds.md
source_hash: "f394f29c"
translator: agent
reviewed_by: ""
---

Quale numero è il più grande elemento dell'intervallo $[0, 1)$? Nessuno: per ogni $x < 1$ il numero $\frac{x + 1}{2}$ è più grande e resta comunque minore di 1. Ma il numero 1 è il migliore dei maggioranti, anche se non appartiene all'insieme. Questa sezione dà un nome a queste idee in un qualsiasi ordine parziale. Il volume di analisi parte da esse: descrive i numeri reali mediante la proprietà che ogni insieme non vuoto limitato superiormente ha un estremo superiore. In questa sezione $(A, \preceq)$ è un insieme parzialmente ordinato.

## Elemento massimo ed elementi massimali

::: definition def:maximal-element (Elemento massimo ed elementi massimali)
Sia $S \subseteq A$.

1. Un elemento $g \in S$ è l'**elemento massimo** di $S$ se $x \preceq g$ per ogni $x \in S$.
2. Un elemento $m \in S$ è un **elemento massimale** di $S$ se nessun $x \in S$ soddisfa $m \prec x$.

L'elemento minimo e gli elementi minimali si definiscono nello stesso modo con l'ordine invertito.
:::

Le due idee suonano simili, ma sono diverse. Un elemento massimo sta sopra tutto in $S$. Un elemento massimale non ha nulla sopra di sé, ma possono esistere elementi non confrontabili con esso.

::: example ex:rel-maximal-not-greatest (Massimale ma non massimo)
Sia $S = \{2, 3, 4, 6\}$, ordinato per divisibilità. Nessun elemento di $S$ è multiplo di 4 o di 6 tranne 4 e 6 stessi, quindi 4 e 6 sono elementi massimali. Nessuno dei due è l'elemento massimo, poiché 4 non divide 6 e 6 non divide 4. Quindi $S$ ha due elementi massimali e nessun elemento massimo. I suoi elementi minimali sono 2 e 3. Aggiungi 12: in $\{2, 3, 4, 6, 12\}$ il numero 12 è l'elemento massimo e l'unico elemento massimale.
:::

::: proposition prop:rel-greatest-unique (Proprietà degli elementi massimi)
Sia $S \subseteq A$.

1. $S$ ha al più un elemento massimo.
2. Un elemento massimo di $S$ è un elemento massimale di $S$, ed è l'unico elemento massimale.
3. Se $\preceq$ è un ordine totale, allora un elemento massimale di $S$ è l'elemento massimo di $S$.
:::

::: proof
1. Siano $g$ e $g'$ elementi massimi. Allora $g \preceq g'$, poiché $g'$ è massimo, e $g' \preceq g$, poiché $g$ è massimo. Per l'antisimmetria $g = g'$.

2. Sia $g$ l'elemento massimo e sia $m$ un elemento massimale di $S$. Allora $m \preceq g$. Poiché $m$ è massimale, $m \prec g$ è impossibile, quindi $m = g$. Inoltre $g$ è esso stesso massimale: se $g \prec x$ con $x \in S$, allora anche $x \preceq g$, quindi $x = g$ per antisimmetria, il che contraddice $g \neq x$.

3. Sia $m$ massimale e sia $x \in S$. L'ordine è totale, quindi $x \preceq m$ oppure $m \preceq x$. Nel secondo caso $m = x$, poiché $m \prec x$ è impossibile. In entrambi i casi $x \preceq m$.
:::

::: lean prop:rel-greatest-unique
:::

## Maggioranti

::: definition def:upper-bound (Maggiorante e minorante)
Sia $S \subseteq A$. Un elemento $u \in A$ è un **maggiorante** di $S$ se $s \preceq u$ per ogni $s \in S$. Un elemento $\ell \in A$ è un **minorante** di $S$ se $\ell \preceq s$ per ogni $s \in S$. L'insieme $S$ è limitato superiormente se ha un maggiorante, e limitato inferiormente se ha un minorante.
:::

Un maggiorante può non appartenere a $S$. L'elemento massimo di $S$, quando esiste, è un maggiorante che appartiene a $S$.

::: example ex:rel-upper-bounds-reals (Maggioranti nei numeri reali)
In $(\mathbb{R}, \leq)$:

1. I maggioranti di $S = [0, 1)$ sono i numeri $u \geq 1$. Ogni $u \geq 1$ è un maggiorante, poiché $s < 1 \leq u$ per $s \in S$. Un numero $u < 1$ non lo è: se $u < 0$ allora $0 \in S$ è più grande, e se $0 \leq u < 1$ allora $\frac{u + 1}{2} \in S$ è più grande di $u$.
2. L'insieme $\mathbb{N}$ non ha maggioranti in $\mathbb{R}$. I suoi minoranti sono i numeri $\ell \leq 0$.
3. Ogni numero reale è un maggiorante dell'insieme vuoto, poiché non esiste alcun $s \in \varnothing$ da verificare.
:::

## L'estremo superiore

L'insieme $[0, 1)$ ha molti maggioranti, e fra questi ce n'è uno più piccolo di tutti, il numero 1. Lo mostra la @fig:upper-bounds.

::: figure fig:upper-bounds {fig=f1-upper-bounds width=0.55}
L'insieme $S = [0, 1)$ sulla retta reale. I suoi maggioranti formano la semiretta colorata da 1 verso destra. Il minore di essi è 1, che non appartiene a $S$.
:::

::: definition def:least-upper-bound (Estremo superiore)
Sia $S \subseteq A$. Un elemento $b \in A$ è un **estremo superiore** di $S$ se

1. $b$ è un maggiorante di $S$, e
2. $b \preceq u$ per ogni maggiorante $u$ di $S$.

In altre parole, $b$ è l'elemento minimo dell'insieme dei maggioranti di $S$. Un **estremo inferiore** si definisce nello stesso modo: un minorante che sta sopra ogni minorante.
:::

L'estremo superiore si scrive $\sup S$, e l'estremo inferiore si scrive $\inf S$. Possiamo usare l'articolo determinativo e un simbolo grazie alla proposizione seguente.

::: proposition prop:lub-unique (L'estremo superiore è unico)
Un insieme $S \subseteq A$ ha al più un estremo superiore.
:::

::: proof
Siano $b$ e $b'$ estremi superiori di $S$. Allora $b'$ è un maggiorante e $b$ è il più piccolo dei maggioranti, quindi $b \preceq b'$. Allo stesso modo $b' \preceq b$. Per antisimmetria $b = b'$.
:::

La dimostrazione è quella del punto 1 della @prop:rel-greatest-unique, applicata all'insieme dei maggioranti. Se $S$ ha un elemento massimo $g$, allora $g$ è l'estremo superiore di $S$: è un maggiorante, e ogni maggiorante $u$ soddisfa $g \preceq u$, poiché $g \in S$.

::: example ex:rel-lub-examples (Estremi superiori in tre ordini)
1. In $(\mathbb{R}, \leq)$, $\sup [0, 1) = 1$, per l'@ex:rel-upper-bounds-reals. L'insieme $\mathbb{N}$ non ha estremo superiore, poiché non ha nessun maggiorante.
2. In $(\mathcal{P}(X), \subseteq)$, l'estremo superiore di due insiemi $S$ e $T$ è $S \cup T$. Contiene entrambi gli insiemi, e ogni insieme che contiene $S$ e $T$ contiene $S \cup T$. L'estremo inferiore è $S \cap T$.
3. Ordiniamo gli interi positivi per divisibilità. I maggioranti di $\{4, 6\}$ sono i multipli comuni di 4 e 6, come 12, 24 e 36. L'estremo superiore è 12, il minimo comune multiplo. L'estremo inferiore è 2, il massimo comun divisore. Nel diagramma di Hasse della @fig:hasse-divisors-12 trovi 12 come l'elemento più basso sopra sia 4 sia 6.
:::

## Un buco nei numeri razionali

In $(\mathbb{Q}, \leq)$ un insieme può essere limitato superiormente e non avere un estremo superiore. Sia
$$ S = \{x \in \mathbb{Q} : x \leq 0 \text{ oppure } x^2 < 2\} . $$
Il numero razionale 2 è un maggiorante di $S$, e lo sono anche 1.5 e 1.42. Ma nessun maggiorante razionale è il più piccolo. Un estremo superiore $b$ avrebbe $b^2 = 2$, e il Capitolo 3 dimostra che nessun numero razionale ha questa proprietà. Il volume di analisi dimostra i dettagli. Comincia proprio da questo buco, e descrive i numeri reali come un campo ordinato in cui ogni insieme non vuoto limitato superiormente ha un estremo superiore.

::: check chk:rel-bounds
1. In $(\mathbb{R}, \leq)$, trova i maggioranti e l'estremo superiore di $\{1 - \frac{1}{n} : n = 1, 2, 3, \dots\}$. L'insieme ha un elemento massimo?
2. Tra i divisori di 12 ordinati per divisibilità, trova l'estremo superiore e l'estremo inferiore di $\{2, 3\}$.
3. Trova un insieme di numeri reali il cui estremo superiore appartiene all'insieme, e uno il cui estremo superiore non vi appartiene.
:::
