---
title: Diagrammi ad albero
source: content/S13-data-and-chance/09-trees-tables/02-tre-tree.md
source_hash: "59dd51b6"
translator: agent
reviewed_by: ""
---

Una tabella ha due lati, quindi è adatta a due fasi. Per tre fasi, o per una seconda fase che dipende dalla prima, un albero è meglio. Mai prende due gettoni da un sacchetto con due gettoni rossi e un gettone blu. Cambia qualcosa se rimette dentro il primo gettone?

## Rami e percorsi

::: definition def:tre-tree (Diagramma ad albero) {lean="none: the school name for the drawing of a staged experiment as a rooted tree whose root-to-leaf paths are the outcomes"}
Un **diagramma ad albero** di un esperimento in fasi parte da un punto. Da questo punto parte un ramo per ciascun risultato della prima fase. Dalla fine di ciascuno di questi rami parte un ramo per ogni risultato della seconda fase che può seguirlo, e così via. Un percorso dal punto di partenza alla fine di un ultimo ramo è un esito dell'esperimento.
:::

Nella @fig:tre-opening, l'albero di una moneta e una ruota ha 2 rami iniziali e 3 rami dopo ciascuno di essi, quindi 6 percorsi. L'albero di due monete ha 4 percorsi. Quando una seconda fase dipende dal risultato della prima, i rami dopo ciascun primo risultato possono essere diversi.

::: definition def:tre-replacement (Con e senza reinserimento) {lean="none: the school names for drawing twice from a finite set with or without returning the first item"}
Prendiamo due oggetti da un sacchetto, uno dopo l'altro. Li prendiamo **con reinserimento** quando rimettiamo il primo oggetto nel sacchetto prima di prendere il secondo, e **senza reinserimento** quando lo teniamo fuori.
:::

La @fig:tre-bag mostra i due alberi per il sacchetto di Mai, con i gettoni $\text{R}_1$, $\text{R}_2$ e B.

::: figure fig:tre-bag {fig=s13-tre-bag width=0.95}
Due gettoni da un sacchetto con $\text{R}_1$, $\text{R}_2$ e B. (a) Con reinserimento, ogni ramo iniziale ha tre rami della seconda fase: 9 percorsi. (b) Senza reinserimento, ogni ramo iniziale ha due rami della seconda fase: 6 percorsi. I pallini segnano i percorsi con due gettoni rossi.
:::

::: example ex:tre-bag (Due gettoni rossi)
Con reinserimento, i 9 percorsi sono equiprobabili e 4 di essi hanno due gettoni rossi, quindi $P(\text{due rosse}) = \tfrac{4}{9}$. Senza reinserimento, i 6 percorsi sono equiprobabili e 2 di essi hanno due gettoni rossi, quindi $P(\text{due rosse}) = \tfrac{2}{6} = \tfrac{1}{3}$. Se il primo gettone rosso resta fuori, un secondo rosso è meno probabile.
:::

Anche una tabella può mostrare le estrazioni senza reinserimento, ma tre delle sue nove celle, come $\text{R}_1 \text{R}_1$, vanno cancellate. L'albero non ha proprio quei rami.

::: example ex:tre-green (Il gettone verde viene preso?)
Un sacchetto ha un gettone rosso, uno blu e uno verde. Leo prende due gettoni senza reinserimento. Trova la probabilità che uno di essi sia verde.

Passo 1. Disegna l'albero. La prima fase ha i rami R, B e V. Dopo ciascuno di essi, due rami vanno ai due gettoni che restano.

Passo 2. Elenca i 6 percorsi: RB, RV, BR, BV, VR e VB. Sono equiprobabili.

Passo 3. Il gettone verde è in RV, BV, VR e VB, quindi in 4 percorsi.

Passo 4. La probabilità è $\tfrac{4}{6} = \tfrac{2}{3}$. Verifica: un solo gettone resta nel sacchetto, ed è quello verde con probabilità $\tfrac{1}{3}$.
:::

::: example ex:tre-not-tree (Un controesempio: rami che non sono fasi)
Per due monete, Leo disegna un punto con tre rami: «0 teste», «1 testa» e «2 teste». Questo non è un diagramma ad albero delle due fasi, perché i suoi rami non sono i risultati della prima moneta e poi della seconda moneta. E i suoi tre estremi non sono equiprobabili. L'albero delle due fasi ha 4 percorsi e 2 di essi danno 1 testa.
:::

::: pitfall pit:tre-gone (Il gettone è stato tolto)
Senza reinserimento, Leo disegna gli stessi tre rami R, B e V dopo ogni ramo iniziale. Allora il suo albero ha 9 percorsi e contiene il percorso VV, due gettoni verdi da un sacchetto con un solo gettone verde. Dopo che un gettone è stato tolto, i rami della seconda fase vanno solo ai gettoni che restano.
:::

::: check chk:tre-tree
1. Disegna un albero per una famiglia con due figli, ciascuno femmina F o maschio M. Trova la probabilità che siano una femmina e un maschio.
2. Un sacchetto ha le lettere A, B, C e D. Si prendono due lettere senza reinserimento. Quanti percorsi ha l'albero?
3. Nella domanda 2, trova la probabilità che la A venga presa.
4. Un sacchetto ha 1 gettone rosso e 3 gettoni bianchi. Trova la probabilità di due gettoni bianchi, con reinserimento e senza reinserimento.
:::
