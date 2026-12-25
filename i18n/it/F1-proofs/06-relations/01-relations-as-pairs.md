---
title: Le relazioni come insiemi di coppie
source: content/F1-proofs/06-relations/01-relations-as-pairs.md
source_hash: "812af78f"
translator: agent
reviewed_by: ""
---

Prendi i numeri da 1 a 6 e chiediti, per ogni coppia, se il primo divide il secondo. Il numero 2 divide 6, ma 6 non divide 2. Il numero 1 divide ciascuno dei sei numeri. Per registrare tutte le risposte basta elencare le coppie $(a, b)$ per cui la risposta è sì. Questo elenco è la relazione.

## La definizione

::: definition def:relation (Relazione)
Siano $A$ e $B$ insiemi. Una **relazione** da $A$ a $B$ è un sottoinsieme $R$ del prodotto cartesiano $A \times B$. Quando $(a, b) \in R$ scriviamo $a \mathrel{R} b$ e diciamo che $a$ è in relazione con $b$. Una relazione da $A$ ad $A$ è una relazione su $A$.
:::

::: lean def:relation
:::

Quindi una relazione è un insieme di coppie ordinate, niente di più. La definizione non richiede una formula né una regola. Qualsiasi sottoinsieme di $A \times B$ è una relazione, anche l'insieme vuoto e l'intero prodotto. In pratica spesso si dà una relazione mediante una condizione, e allora $R$ è l'insieme delle coppie che soddisfano la condizione.

::: example ex:rel-divides (Divisibilità tra sei numeri)
Sia $A = \{1, 2, 3, 4, 5, 6\}$ e scriviamo $a \mathrel{D} b$ quando $a$ divide $b$. Allora $D$ è l'insieme delle 14 coppie
$$ \begin{gathered} (1,1), (1,2), (1,3), (1,4), (1,5), (1,6), (2,2), (2,4), (2,6), \\ (3,3), (3,6), (4,4), (5,5), (6,6) . \end{gathered} $$
Per esempio $2 \mathrel{D} 4$ è vero e $4 \mathrel{D} 2$ è falso.
:::

::: example ex:rel-everyday (Relazioni che conosci)
1. La relazione $<$ su $\mathbb{R}$ è l'insieme delle coppie $(x, y)$ con $x < y$. Nel piano è il semipiano sopra la retta $y = x$.
2. Sull'insieme delle parti $\mathcal{P}(X)$ di un insieme $X$, l'inclusione è la relazione formata dalle coppie $(S, T)$ con $S \subseteq T$.
3. Sia $P$ l'insieme delle persone di una città e $L$ l'insieme delle sue lingue. «La persona $p$ parla la lingua $\ell$» è una relazione da $P$ a $L$. Una persona può parlare più lingue, oppure nessuna di queste.
4. Su un insieme qualsiasi $A$, l'uguaglianza è la relazione $\{(a, a) : a \in A\}$. La chiamiamo diagonale di $A$ e scriviamo $\Delta_A$.
:::

## Tabelle e grafi orientati

Una relazione su un insieme finito piccolo ha due buone rappresentazioni. In una tabella, la riga $a$ e la colonna $b$ contengono un 1 quando $a \mathrel{R} b$ e uno 0 quando non è così. La @fig:relation-grid mostra la relazione dell'@ex:rel-divides in questa forma.

::: figure fig:relation-grid {fig=f1-relation-grid width=0.42}
La relazione «$a$ divide $b$» su $\{1, \dots, 6\}$ come tabella. Il numero nella riga $a$ e colonna $b$ è 1 quando $a$ divide $b$. La diagonale colorata contiene solo uni, poiché ogni numero divide sé stesso.
:::

In un grafo orientato, ogni elemento è un punto e c'è una freccia da $a$ a $b$ quando $a \mathrel{R} b$. Una coppia $(a, a)$ diventa un cappio in $a$. La @fig:relation-digraph disegna la stessa relazione come grafo orientato.

::: figure fig:relation-digraph {fig=f1-relation-digraph width=0.42}
La relazione «$a$ divide $b$» su $\{1, \dots, 6\}$ come grafo orientato. Le frecce partono da 1 verso tutti gli altri numeri, e ogni numero ha un cappio, poiché divide sé stesso.
:::

Le tre forme contengono la stessa informazione. L'elenco delle coppie è la definizione. La tabella è comoda per un computer e in seguito diventa una matrice. Il grafo è comodo per l'occhio: le proprietà della sezione successiva diventano visibili come disegni di frecce.

## Le funzioni sono relazioni

Per la @def:graph-of-function, una funzione $f \colon A \to B$ ha un grafico $\Gamma_f$, un sottoinsieme di $A \times B$. Quindi il grafico di ogni funzione è una relazione da $A$ a $B$. Quali relazioni provengono da funzioni? Esattamente quelle in cui ogni $a \in A$ è in relazione con esattamente un $b \in B$. Nel grafo orientato, esattamente una freccia parte da ogni elemento di $A$. Le relazioni sono più generali delle funzioni: un elemento può avere molte frecce oppure nessuna.

## La relazione inversa

Ogni relazione si può leggere al contrario.

::: example ex:rel-inverse (Leggere una relazione al contrario)
Data una relazione $R$ da $A$ a $B$, la relazione inversa è
$$ R^{-1} = \{(b, a) \in B \times A : (a, b) \in R\} . $$
Quindi $b \mathrel{R^{-1}} a$ significa $a \mathrel{R} b$. L'inversa di $<$ su $\mathbb{R}$ è $>$. L'inversa di «$a$ divide $b$» è «$b$ è un multiplo di $a$». L'inversa di «$p$ parla $\ell$» è «$\ell$ è parlata da $p$». In un grafo orientato si ottiene $R^{-1}$ invertendo ogni freccia, e in una tabella scambiando righe e colonne.
:::

Ogni relazione ha una relazione inversa, ma una funzione ha una funzione inversa solo quando è biiettiva (@thm:bijective-iff-inverse). La relazione inversa del grafico di una funzione è sempre una relazione, ma di solito non è il grafico di una funzione.

::: check chk:rel-pairs
1. Sia $A = \{1, 2, 3\}$ e scriviamo $a \mathrel{R} b$ quando $a < b$. Scrivi $R$ come insieme di coppie. Quante coppie ha $A \times A$, e quante di esse stanno in $R$?
2. Quante relazioni ci sono su un insieme con 2 elementi?
3. Sia $R = \{(1, 2), (2, 2), (3, 1)\}$ su $\{1, 2, 3\}$. Scrivi $R^{-1}$. $R$ è il grafico di una funzione da $\{1, 2, 3\}$ a sé stesso? E $R^{-1}$?
:::
