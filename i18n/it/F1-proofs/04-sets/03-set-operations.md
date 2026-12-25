---
title: Unione, intersezione e differenza
source: content/F1-proofs/04-sets/03-set-operations.md
source_hash: "ed8eebad"
translator: agent
reviewed_by: ""
---

Da due insiemi possiamo costruire nuovi insiemi. Riprendiamo i divisori di 12 e di 18 dalla @fig:sets-opening:
$$ A = \{1, 2, 3, 4, 6, 12\}, \qquad B = \{1, 2, 3, 6, 9, 18\} . $$
Possiamo raccogliere i numeri che appartengono ad almeno uno dei due insiemi, i numeri che appartengono a entrambi gli insiemi, oppure i numeri che stanno in $A$ ma non in $B$. Ciascuno dei tre nuovi insiemi corrisponde a un connettivo del Capitolo 1: «o», «e» e «e non».

::: definition def:union (Unione)
L'**unione** di due insiemi $A$ e $B$ è l'insieme degli oggetti che stanno in $A$ oppure in $B$:
$$ A \cup B = \{x \mid x \in A \text{ oppure } x \in B\} . $$
:::

::: definition def:intersection (Intersezione)
L'**intersezione** di due insiemi $A$ e $B$ è l'insieme degli oggetti che stanno sia in $A$ sia in $B$:
$$ A \cap B = \{x \mid x \in A \text{ e } x \in B\} . $$
Due insiemi sono **disgiunti** quando non hanno alcun elemento in comune, cioè quando $A \cap B = \varnothing$.
:::

::: definition def:set-difference (Differenza)
La **differenza** di due insiemi $A$ e $B$ è l'insieme degli elementi di $A$ che non stanno in $B$:
$$ A \setminus B = \{x \in A \mid x \notin B\} . $$
:::

Si legge $A \cup B$ come «$A$ unito a $B$», $A \cap B$ come «$A$ intersecato con $B$» e $A \setminus B$ come «$A$ meno $B$». Per i divisori di 12 e di 18,
$$ A \cup B = \{1, 2, 3, 4, 6, 9, 12, 18\}, \quad A \cap B = \{1, 2, 3, 6\}, \quad A \setminus B = \{4, 12\}, \quad B \setminus A = \{9, 18\} . $$
L'insieme $A \setminus B$ non coincide con l'insieme $B \setminus A$, quindi per la differenza l'ordine dei due insiemi conta. Per l'unione e per l'intersezione non conta: $A \cup B = B \cup A$ e $A \cap B = B \cap A$.

::: pitfall pit:sets-inclusive-or
In matematica «o» include sempre il caso «entrambi». Perciò $A \cup B$ contiene gli elementi di $A \cap B$: nell'esempio qui sopra, 6 sta in $A \cup B$ ed è elencato una sola volta. Nel linguaggio quotidiano «tè o caffè?» spesso significa «uno dei due, non entrambi». La matematica usa questo senso esclusivo solo quando lo dice esplicitamente, come in «esattamente uno dei due».
:::

::: example ex:sets-interval-operations (Operazioni tra intervalli)
Siano $I = [0, 2]$ e $J = [1, 3]$. Un numero $x$ appartiene a $I \cup J$ quando $0 \leq x \leq 2$ oppure $1 \leq x \leq 3$, e questo accade esattamente quando $0 \leq x \leq 3$. Quindi $I \cup J = [0, 3]$. Allo stesso modo $I \cap J = [1, 2]$, $I \setminus J = [0, 1)$ e $J \setminus I = (2, 3]$. In $I \setminus J$ l'estremo 1 è escluso, perché $1 \in J$. Gli intervalli $[0, 1)$ e $[1, 2]$ sono disgiunti e la loro unione è $[0, 2]$.
:::

## Diagrammi di Venn e complementare

In molti problemi tutti gli insiemi sono sottoinsiemi di un insieme fisso. In un problema sugli interi quest'insieme è $\mathbb{Z}$, e in un problema sui punti del piano è il piano stesso.

::: definition def:complement (Complementare)
Sia $U$ un insieme, l'**insieme universo** del problema, e sia $A \subseteq U$. Il **complementare** di $A$ è l'insieme degli elementi di $U$ che non stanno in $A$:
$$ A^{c} = U \setminus A = \{x \in U \mid x \notin A\} . $$
:::

::: lean def:complement
:::

Un diagramma di Venn rappresenta $U$ come un rettangolo e gli insiemi come dischi interni. Un punto del disegno rappresenta un elemento possibile, e una regione colorata rappresenta l'insieme che formiamo. La @fig:venn-two mostra le quattro operazioni.

::: figure fig:venn-two {fig=f1-venn-two width=1.0}
Le operazioni tra due insiemi $A$ e $B$ in un insieme universo $U$. (a) L'unione. (b) L'intersezione. (c) La differenza $A \setminus B$: la parte di $A$ esterna a $B$. (d) Il complementare di $A$: la parte di $U$ esterna ad $A$.
:::

Il complementare dipende dall'insieme universo. Con $U = \mathbb{Z}$, il complementare di $\mathbb{N}$ è l'insieme degli interi negativi $\{-1, -2, -3, \dots\}$. Con $U = \mathbb{R}$, il complementare di $\mathbb{N}$ contiene anche $\tfrac12$, $\pi$ e tutti gli altri numeri reali che non sono numeri naturali. Perciò bisogna sempre dire qual è $U$. Valgono due fatti per ogni $A \subseteq U$: $(A^{c})^{c} = A$, poiché «non non in $A$» significa «in $A$», e $A \setminus B = A \cap B^{c}$ quando anche $B \subseteq U$.

## Tre insiemi

Con tre insiemi $A$, $B$ e $C$, ogni elemento di $U$ può trovarsi in otto situazioni possibili: in $A$ oppure no, in $B$ oppure no, in $C$ oppure no, e $2 \cdot 2 \cdot 2 = 8$. Un diagramma di Venn con tre dischi suddivide $U$ in otto regioni, una per ciascuna situazione, come mostra la @fig:venn-three. Ogni insieme che costruiamo a partire da $A$, $B$ e $C$ mediante le operazioni è unione di alcune di queste otto regioni.

::: figure fig:venn-three {fig=f1-venn-three width=0.5}
Tre insiemi in un insieme universo $U$ lo suddividono in otto regioni: 1, 2, 3 appartengono esattamente a un insieme, 4, 5, 6 a esattamente due, 7 a tutti e tre (colorata) e 8 a nessuno.
:::

Per esempio, $A \cap B$ è formato dalle regioni 4 e 7, e $(A \cap B) \setminus C$ è la regione 4. L'insieme $A \cup B \cup C$ è formato dalle regioni da 1 a 7, e il suo complementare è la regione 8. Abbiamo scritto $A \cup B \cup C$ senza parentesi. La sezione seguente mostra che $(A \cup B) \cup C = A \cup (B \cup C)$, quindi le parentesi non servono.

::: check chk:sets-operations
1. Siano $U = \{1, 2, \dots, 10\}$, $A = \{1, 2, 3, 4, 5\}$ e $B = \{2, 4, 6, 8, 10\}$. Trova $A \cup B$, $A \cap B$, $A \setminus B$, $B \setminus A$ e $A^{c}$.
2. Trova $(0, 5) \cap [3, 8)$ e $(0, 5) \setminus [3, 8)$.
3. Quali regioni della @fig:venn-three formano $A \setminus (B \cup C)$? Quali formano $(A \cup B) \cap C$?
:::
