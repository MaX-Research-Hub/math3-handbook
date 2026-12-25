---
title: Partizioni
source: content/F1-proofs/06-relations/04-partitions.md
source_hash: "60e0ced9"
translator: agent
reviewed_by: ""
---

Un insegnante divide una classe di studenti in gruppi per un progetto. Ogni studente sta in un gruppo, nessuno studente sta in due gruppi e nessun gruppo è vuoto. Il risultato è una partizione della classe. Questa sezione mostra che partizioni e relazioni di equivalenza sono due modi per descrivere la stessa cosa.

## La definizione

::: definition def:partition (Partizione)
Una **partizione** di un insieme $A$ è un insieme $\mathcal{P}$ di sottoinsiemi di $A$, detti blocchi della partizione, tale che

1. ogni blocco è non vuoto;
2. due blocchi distinti sono disgiunti: se $S, T \in \mathcal{P}$ e $S \neq T$, allora $S \cap T = \varnothing$;
3. l'unione dei blocchi è $A$: ogni $a \in A$ appartiene a un blocco.
:::

Le condizioni 2 e 3 insieme dicono che ogni elemento di $A$ appartiene a esattamente un blocco.

::: example ex:rel-partitions-small (Le partizioni di un insieme di tre elementi)
L'insieme $\{1, 2, 3\}$ ha esattamente cinque partizioni:
$$ \begin{gathered} \{\{1\}, \{2\}, \{3\}\}, \quad \{\{1, 2\}, \{3\}\}, \quad \{\{1, 3\}, \{2\}\}, \\ \{\{2, 3\}, \{1\}\}, \quad \{\{1, 2, 3\}\} . \end{gathered} $$
Per vedere che non ce ne sono altre, contiamo secondo la grandezza del blocco più grande. È 1 in una partizione, 2 in tre partizioni (una per ogni scelta della coppia) e 3 in una partizione. L'insieme $\{\{1, 2\}, \{2, 3\}\}$ non è una partizione, poiché i blocchi hanno in comune l'elemento 2. Né lo è $\{\{1\}, \{2\}\}$, poiché manca 3.
:::

::: example ex:rel-partition-integers (Due partizioni degli interi)
Gli interi pari e gli interi dispari formano una partizione di $\mathbb{Z}$ con due blocchi. Gli insiemi $\{0\}$, $\{1, -1\}$, $\{2, -2\}$, $\{3, -3\}$ e così via formano una partizione di $\mathbb{Z}$ con infiniti blocchi.
:::

## Le relazioni di equivalenza danno partizioni, e viceversa

::: theorem thm:equivalence-partition (Relazioni di equivalenza e partizioni)
Sia $A$ un insieme.

1. Se $\sim$ è una relazione di equivalenza su $A$, allora l'insieme delle sue classi di equivalenza è una partizione di $A$.
2. Se $\mathcal{P}$ è una partizione di $A$, allora la relazione «$a$ e $b$ stanno nello stesso blocco di $\mathcal{P}$» è una relazione di equivalenza su $A$, e le sue classi sono i blocchi di $\mathcal{P}$.
3. Le due costruzioni si annullano a vicenda. Se si parte da $\sim$, si forma la partizione con il punto 1 e poi la relazione con il punto 2, si ottiene di nuovo $\sim$. Se si parte da $\mathcal{P}$, si forma la relazione e poi le sue classi, si ottiene di nuovo $\mathcal{P}$.
:::

::: proof
1. Verifichiamo le tre condizioni della @def:partition per le classi. Ogni classe $[a]$ contiene $a$, per la @prop:class-equal-or-disjoint, quindi è non vuota, e ogni $a \in A$ appartiene a una classe, cioè $[a]$. Se due classi sono diverse, allora sono disgiunte, per il punto 3 della @prop:class-equal-or-disjoint.

2. Scriviamo $a \approx b$ quando $a$ e $b$ stanno nello stesso blocco. Riflessiva: $a$ appartiene a un blocco, e sta nello stesso blocco di sé stesso. Simmetrica: la condizione «stesso blocco» non dipende dall'ordine di $a$ e $b$. Transitiva: siano $a, b$ in un blocco $S$ e $b, c$ in un blocco $T$. Allora $b \in S \cap T$, quindi $S = T$ per la condizione 2, e $a, c$ stanno nello stesso blocco $S$.

Per le classi, sia $a \in A$ e sia $S$ il blocco di $a$. Allora $x \approx a$ significa che $x$ sta nel blocco di $a$, cioè $x \in S$. Quindi la classe di $a$ è $S$. Ogni blocco è non vuoto, quindi ogni blocco contiene qualche $a$ ed è la classe di quell'$a$.

3. Si parte da $\sim$. Nella partizione in classi, $a$ e $b$ stanno nello stesso blocco esattamente quando $[a] = [b]$, cioè quando $a \sim b$, per la @prop:class-equal-or-disjoint. Quindi la relazione del punto 2 è di nuovo $\sim$. Si parte da $\mathcal{P}$. Per il punto 2, le classi della relazione «stesso blocco» sono i blocchi di $\mathcal{P}$, quindi si ottiene di nuovo $\mathcal{P}$.
:::

::: lean thm:equivalence-partition
:::

Dunque dare una relazione di equivalenza su $A$ equivale a dare una partizione di $A$. A volte la relazione è più facile da descrivere, come per le congruenze, e a volte lo è la partizione, come per i gruppi di studenti.

::: example ex:rel-partition-to-relation (Da una partizione alla sua relazione)
La partizione $\{\{1, 2\}, \{3\}\}$ di $\{1, 2, 3\}$ dà la relazione
$$ \{(1, 1), (1, 2), (2, 1), (2, 2), (3, 3)\} . $$
Ogni blocco $S$ dà tutte le coppie di $S \times S$. Nella tabella della relazione i blocchi appaiono come quadrati di uni sulla diagonale, se gli elementi si elencano blocco per blocco.
:::

::: corollary cor:rel-count-equivalences (Cinque relazioni di equivalenza)
Un insieme di tre elementi ha esattamente cinque relazioni di equivalenza.
:::

::: proof
Per il @thm:equivalence-partition, le relazioni di equivalenza su un insieme corrispondono biunivocamente alle sue partizioni. Un insieme di tre elementi ha cinque partizioni, per l'@ex:rel-partitions-small.
:::

Il numero di partizioni di un insieme di $n$ elementi è il numero di Bell $B_n$. I primi valori sono $B_1 = 1$, $B_2 = 2$, $B_3 = 5$, $B_4 = 15$ e $B_5 = 52$. L'@exr:rel-five-equivalences ti chiede di verificare che $B_4 = 15$.

::: check chk:rel-partitions
1. $\{\{1, 4\}, \{2\}, \{3, 5\}\}$ è una partizione di $\{1, 2, 3, 4, 5\}$? E $\{\{1, 4\}, \{2\}, \{3, 4, 5\}\}$?
2. Scrivi la relazione di equivalenza della partizione $\{\{a\}, \{b, c\}\}$ di $\{a, b, c\}$ come insieme di coppie.
3. Quale partizione di $\mathbb{Z}$ corrisponde alla congruenza modulo 2?
:::
