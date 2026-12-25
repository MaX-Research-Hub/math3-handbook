---
title: Riepilogo
source: content/F1-proofs/06-relations/summary.md
source_hash: "bdd0c02e"
translator: agent
reviewed_by: ""
---

- Una relazione da $A$ a $B$ è un sottoinsieme $R$ di $A \times B$, e $a \mathrel{R} b$ significa $(a, b) \in R$ (@def:relation). Una relazione su un insieme finito è una tabella di zeri e uni oppure un grafo orientato. Il grafico di una funzione è una relazione con esattamente una coppia per ogni elemento del dominio. Ogni relazione ha un'inversa $R^{-1}$.
- Una relazione su $A$ può essere riflessiva, simmetrica, antisimmetrica e transitiva (@def:reflexive, @def:rel-symmetric, @def:antisymmetric, @def:transitive). Dimostra ogni proprietà con elementi arbitrari, e smentiscila con un controesempio.
- Una relazione di equivalenza è riflessiva, simmetrica e transitiva (@def:equivalence-relation). Le sue classi $[a]$ sono non vuote, e due classi sono uguali o disgiunte; $[a] = [b]$ esattamente quando $a \sim b$ (@prop:class-equal-or-disjoint). La congruenza modulo $n$ è l'esempio principale.
- Una partizione di $A$ è un insieme di sottoinsiemi non vuoti e a due a due disgiunti la cui unione è $A$ (@def:partition). Relazioni di equivalenza e partizioni sono la stessa informazione (@thm:equivalence-partition).
- L'insieme quoziente $A/{\sim}$ è l'insieme delle classi (@def:quotient-set). Una regola su di esso è ben definita quando rappresentanti equivalenti danno lo stesso valore, e allora è una funzione (@prop:well-defined-quotient-map). L'addizione e la moltiplicazione su $\mathbb{Z}_n$ sono ben definite, e gli interi sono le classi di coppie di numeri naturali (@def:int-pair, @prop:int-from-pairs).
- Un ordine parziale è riflessivo, antisimmetrico e transitivo (@def:partial-order), e un ordine totale è un ordine parziale in cui due elementi qualsiasi sono confrontabili (@def:total-order). Un diagramma di Hasse rappresenta un ordine parziale finito mediante le sue coppie di copertura.
- Un elemento massimo sta sopra tutto; un elemento massimale non ha nulla sopra di sé. Un maggiorante di $S$ sta sopra ogni elemento di $S$, e l'estremo superiore $\sup S$ è il minimo dei maggioranti (@def:least-upper-bound). Quando esiste è unico (@prop:lub-unique), e in $\mathbb{Q}$ può non esistere.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $a \mathrel{R} b$ | $a$ è in relazione con $b$ tramite la relazione $R$ | @sec:relations-as-pairs |
| $R^{-1}$ | la relazione inversa di $R$ | @sec:relations-as-pairs |
| $\Delta_A$ | la diagonale di $A$, la relazione di uguaglianza | @sec:relations-as-pairs |
| $a \sim b$ | $a$ è equivalente a $b$ | @sec:equivalence-classes |
| $a \equiv b \pmod{n}$ | $a$ è congruo a $b$ modulo $n$ | @sec:equivalence-classes |
| $[a]$ | la classe di equivalenza di $a$ | @sec:equivalence-classes |
| $A/{\sim}$ | l'insieme quoziente di $A$ rispetto a $\sim$ | @sec:quotient-sets |
| $\mathbb{Z}_n$ | gli interi modulo $n$ | @sec:quotient-sets |
| $a \preceq b$ | $a$ sta sotto $b$ in un ordine parziale | @sec:orders-hasse |
| $a \prec b$ | $a \preceq b$ e $a \neq b$ | @sec:orders-hasse |
| $\sup S$ | l'estremo superiore di $S$ | @sec:upper-bounds |
| $\inf S$ | l'estremo inferiore di $S$ | @sec:upper-bounds |
