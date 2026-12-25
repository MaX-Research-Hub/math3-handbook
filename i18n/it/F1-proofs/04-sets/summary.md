---
title: Riepilogo
source: content/F1-proofs/04-sets/summary.md
source_hash: "1cfa4563"
translator: agent
reviewed_by: ""
---

- Un insieme è una raccolta di oggetti, suoi elementi; $x \in A$ dice che $x$ è un elemento di $A$ (@def:set). Diamo un insieme mediante un elenco dei suoi elementi oppure mediante una proprietà, come $\{x \in A \mid P(x)\}$. L'insieme vuoto $\varnothing$ non ha elementi.
- $A \subseteq B$ quando ogni elemento di $A$ sta in $B$ (@def:subset). Per dimostrarlo, prendi un arbitrario $x \in A$ e dimostra che $x \in B$. Un elemento di $A$ fuori da $B$ lo smentisce. L'insieme vuoto è sottoinsieme di ogni insieme.
- Due insiemi sono uguali quando hanno gli stessi elementi. Quindi $A = B$ esattamente quando $A \subseteq B$ e $B \subseteq A$ (@prop:extensionality), e l'ordine e le ripetizioni non cambiano un insieme.
- L'unione $A \cup B$, l'intersezione $A \cap B$ e la differenza $A \setminus B$ corrispondono a «o», «e» e «e non». Il complementare $A^{c}$ è $U \setminus A$ per un insieme universo $U$. I diagrammi di Venn li rappresentano come regioni.
- Le leggi degli insiemi derivano dalle leggi della logica: leggi commutativa, associativa e distributiva (@prop:distributive-sets) e le leggi di De Morgan (@thm:de-morgan-sets). Le dimostriamo con il metodo degli elementi oppure con una catena di bicondizionali. Un controesempio smentisce una legge falsa.
- L'unione di una famiglia $(A_i)_{i \in I}$ contiene gli elementi di qualche $A_i$, e la sua intersezione quelli di tutti gli $A_i$. Per gli intervalli, $\bigcup_{n \geq 2} (\tfrac1n, 1] = (0, 1]$ e $\bigcap_{n \geq 1} (0, \tfrac1n) = \varnothing$.
- L'insieme delle parti $\mathcal{P}(A)$ è l'insieme dei sottoinsiemi di $A$; un insieme con $n$ elementi ha $2^n$ sottoinsiemi. Il prodotto cartesiano $A \times B$ è l'insieme delle coppie ordinate $(a, b)$, e $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$.
- Non tutte le proprietà determinano un insieme: nessun insieme contiene esattamente gli insiemi $x$ con $x \notin x$ (@thm:russell). Formiamo $\{x \in A \mid P(x)\}$ solo all'interno di un insieme $A$ che abbiamo già, come negli assiomi di Zermelo, oppure assegniamo un tipo a ogni oggetto, come fa Lean.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\in$ | è un elemento di, come in $x \in A$ | @sec:sets-and-elements |
| $\notin$ | non è un elemento di, come in $x \notin A$ | @sec:sets-and-elements |
| $\{x \in A \mid P(x)\}$ | l'insieme degli elementi $x$ di $A$ con la proprietà $P$ | @sec:sets-and-elements |
| $\varnothing$ | l'insieme vuoto, l'insieme senza elementi | @sec:sets-and-elements |
| $\lvert A \rvert$ | il numero di elementi di un insieme finito $A$ | @sec:sets-and-elements |
| $\subseteq$ | è sottoinsieme di, come in $A \subseteq B$ quando ogni elemento di $A$ sta in $B$ | @sec:subsets-and-equality |
| $\subsetneq$ | è sottoinsieme proprio di, come in $A \subsetneq B$ | @sec:subsets-and-equality |
| $A \cup B$ | l'unione di $A$ e $B$ | @sec:set-operations |
| $A \cap B$ | l'intersezione di $A$ e $B$ | @sec:set-operations |
| $A \setminus B$ | la differenza di $A$ e $B$, gli elementi di $A$ che non stanno in $B$ | @sec:set-operations |
| $A^{c}$ | il complementare di $A$ nell'insieme universo | @sec:set-operations |
| $\bigcup_{i} A_i$ | l'unione di una famiglia indicizzata di insiemi | @sec:indexed-families |
| $\bigcap_{i} A_i$ | l'intersezione di una famiglia indicizzata di insiemi | @sec:indexed-families |
| $\mathcal{P}(A)$ | l'insieme delle parti di $A$, l'insieme dei suoi sottoinsiemi | @sec:power-sets-and-products |
| $A \times B$ | il prodotto cartesiano di $A$ e $B$, l'insieme delle coppie ordinate | @sec:power-sets-and-products |
