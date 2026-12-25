---
title: Relazioni riflessive, simmetriche, antisimmetriche e transitive
source: content/F1-proofs/06-relations/02-relation-properties.md
source_hash: "5a35f72d"
translator: agent
reviewed_by: ""
---

Quattro proprietà di una relazione su un insieme ritornano di continuo. Ognuna è un enunciato con «per ogni», quindi si dimostra con un elemento arbitrario e si smentisce con un controesempio. In questa sezione $R$ è una relazione su un insieme $A$.

## Le quattro proprietà

::: definition def:reflexive (Relazione riflessiva)
La relazione $R$ è **riflessiva** se $a \mathrel{R} a$ per ogni $a \in A$.
:::

::: lean def:reflexive
:::

::: definition def:rel-symmetric (Relazione simmetrica)
La relazione $R$ è **simmetrica** se per ogni $a, b \in A$, $a \mathrel{R} b$ implica $b \mathrel{R} a$.
:::

::: definition def:antisymmetric (Relazione antisimmetrica)
La relazione $R$ è **antisimmetrica** se per ogni $a, b \in A$, $a \mathrel{R} b$ e $b \mathrel{R} a$ insieme implicano $a = b$.
:::

::: definition def:transitive (Relazione transitiva)
La relazione $R$ è **transitiva** se per ogni $a, b, c \in A$, $a \mathrel{R} b$ e $b \mathrel{R} c$ insieme implicano $a \mathrel{R} c$.
:::

Ogni proprietà ha una rappresentazione nel grafo orientato, e la @fig:relation-properties mostra una relazione con ciascuna proprietà.

- Riflessiva: ogni punto ha un cappio. Nella tabella, la diagonale contiene solo uni.
- Simmetrica: ogni freccia tra due punti ha una freccia di ritorno. La tabella non cambia se la rifletti rispetto alla diagonale.
- Antisimmetrica: nessuna coppia di punti distinti ha frecce in entrambe le direzioni.
- Transitiva: ogni volta che due frecce formano un cammino $a \to b \to c$, esiste anche la scorciatoia $a \to c$.

::: figure fig:relation-properties {fig=f1-relation-properties width=0.95}
Quattro relazioni su $\{1, 2, 3\}$, una con ciascuna proprietà. (a) Un cappio in ogni punto. (b) Ogni freccia ha una freccia di ritorno. (c) Nessun paio di punti ha frecce in entrambe le direzioni, e un cappio è ammesso. (d) Il cammino $1 \to 2 \to 3$ ha la scorciatoia $1 \to 3$.
:::

## Esempi

La tabella elenca le proprietà di alcune relazioni che conosci. In ogni riga, «sì» significa che la proprietà vale per tutti gli elementi.

| Relazione | Insieme | Riflessiva | Simmetrica | Antisimmetrica | Transitiva |
| --- | --- | --- | --- | --- | --- |
| $a = b$ | qualsiasi insieme | sì | sì | sì | sì |
| $a < b$ | $\mathbb{R}$ | no | no | sì | sì |
| $a \leq b$ | $\mathbb{R}$ | sì | no | sì | sì |
| $a$ divide $b$ | interi positivi | sì | no | sì | sì |
| $a$ divide $b$ | $\mathbb{Z}$ | sì | no | no | sì |
| $S \subseteq T$ | $\mathcal{P}(X)$ | sì | no | sì | sì |
| $\lvert a - b \rvert \leq 1$ | $\mathbb{R}$ | sì | sì | no | no |
| $a$ è fratello o sorella di $b$ | persone | no | sì | no | no |

Alcune caselle richiedono una spiegazione. La relazione $<$ è antisimmetrica perché «$a < b$ e $b < a$» non è mai vera, quindi l'implicazione nella @def:antisymmetric vale perché ha un'ipotesi falsa (Capitolo 1). La divisibilità sugli interi non è antisimmetrica, poiché $2$ divide $-2$ e $-2$ divide $2$, ma $2 \neq -2$. Sugli interi positivi questo non può accadere, come mostra l'esempio seguente. La relazione $\lvert a - b \rvert \leq 1$ non è transitiva: $\lvert 0 - 1 \rvert \leq 1$ e $\lvert 1 - 2 \rvert \leq 1$, ma $\lvert 0 - 2 \rvert = 2$.

## Dimostrazioni e controesempi

Le quattro definizioni danno degli schemi di dimostrazione, come le definizioni di funzione iniettiva e suriettiva nel Capitolo 5.

- Per dimostrare che $R$ è transitiva: siano $a, b, c \in A$ con $a \mathrel{R} b$ e $b \mathrel{R} c$, e si deduce $a \mathrel{R} c$.
- Per dimostrare che $R$ non è transitiva: trova tre elementi con $a \mathrel{R} b$ e $b \mathrel{R} c$ ma non $a \mathrel{R} c$.

Le altre tre proprietà funzionano allo stesso modo.

::: example ex:rel-divides-order (Divisibilità sugli interi positivi)
Sia $A$ l'insieme degli interi positivi e scriviamo $a \mathrel{D} b$ quando $a$ divide $b$.

- Riflessiva: $a = a \cdot 1$, quindi $a \mathrel{D} a$.
- Transitiva: siano $a \mathrel{D} b$ e $b \mathrel{D} c$. Allora $b = ak$ e $c = bl$ per certi interi $k$ e $l$. Quindi $c = (ak)l = a(kl)$, e $kl$ è un intero. Perciò $a \mathrel{D} c$.
- Antisimmetrica: siano $a \mathrel{D} b$ e $b \mathrel{D} a$. Allora $b = ak$ e $a = bl$, e $k, l$ sono positivi perché $a$ e $b$ lo sono. Quindi $a = akl$, perciò $kl = 1$, perciò $k = l = 1$ e $a = b$.
- Non simmetrica: $1 \mathrel{D} 2$, ma 2 non divide 1.
:::

La dimostrazione dell'antisimmetria usa il fatto che $a$ e $b$ sono positivi. È il punto in cui la dimostrazione non funziona su $\mathbb{Z}$, dove è possibile $k = l = -1$.

::: pitfall pit:rel-symmetric-transitive (Simmetrica e transitiva non è riflessiva)
Ecco una dimostrazione errata del fatto che una relazione simmetrica e transitiva è riflessiva. «Sia $a \in A$. Prendi $b$ tale che $a \mathrel{R} b$. Per simmetria, $b \mathrel{R} a$. Per transitività, da $a \mathrel{R} b$ e $b \mathrel{R} a$ si ottiene $a \mathrel{R} a$.» L'errore sta nel secondo passo: potrebbe non esistere alcun $b$ tale che $a \mathrel{R} b$. Per esempio, la relazione $\{(1, 1)\}$ su $\{1, 2\}$ è simmetrica e transitiva, ma non è riflessiva, poiché $(2, 2)$ manca. La dimostrazione mostra comunque qualcosa di vero: se ogni $a$ è in relazione con almeno un elemento, allora una relazione simmetrica e transitiva è riflessiva.
:::

::: remark rem:rel-antisymmetric-not-opposite (Antisimmetrica non significa «non simmetrica»)
«Antisimmetrica» non significa «non simmetrica». L'uguaglianza è sia simmetrica sia antisimmetrica. La relazione $\{(1, 2), (2, 1), (1, 3)\}$ su $\{1, 2, 3\}$ non è né l'una né l'altra cosa: ha la coppia $(1, 2)$ e il suo specchio $(2, 1)$, quindi non è antisimmetrica, e ha $(1, 3)$ ma non $(3, 1)$, quindi non è simmetrica.
:::

::: check chk:rel-properties
1. Quali delle quattro proprietà possiede la relazione $\{(1, 1), (1, 2), (2, 1), (2, 2), (3, 3)\}$ su $\{1, 2, 3\}$?
2. Su $\mathbb{Z}$, poni $a \mathrel{R} b$ quando $a + b$ è pari. Dimostra che $R$ è riflessiva, simmetrica e transitiva.
3. La relazione vuota su un insieme non vuoto è riflessiva? Simmetrica? Transitiva?
:::
