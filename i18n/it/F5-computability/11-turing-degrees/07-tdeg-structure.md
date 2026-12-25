---
title: I gradi r.e.
source: content/F5-computability/11-turing-degrees/07-tdeg-structure.md
source_hash: "47708454"
translator: agent
reviewed_by: ""
---

I gradi r.e. si trovano tra $\mathbf{0}$ e $\mathbf{0}'$. Se $A$ e $B$ sono r.e., anche $A \oplus B$ lo è, quindi il join di due gradi r.e. è r.e. Friedberg e Muchnik dimostrarono che l'ordine non è lineare. Il loro metodo, con più cura, porta a risultati molto più forti. Enunciamo tre risultati senza dimostrazione.

::: theorem thm:tdeg-sacks (Teorema di densità di Sacks; enunciato) {lean="none: the book states this result without a proof"}
Per tutti i gradi r.e. $\mathbf{a} < \mathbf{b}$ esiste un grado r.e. $\mathbf{c}$ con $\mathbf{a} < \mathbf{c} < \mathbf{b}$ [@sacks1964].
:::

Quindi non esiste un più piccolo grado r.e. maggiore di $\mathbf{0}$, e tra due qualsiasi gradi r.e. $\mathbf{a} < \mathbf{b}$ ce ne sono infiniti. La dimostrazione usa requisiti che possono essere danneggiati infinite volte. Un anno prima, Sacks dimostrò il *teorema di spezzamento*: ogni grado r.e. $\mathbf{b} > \mathbf{0}$ è il join di due gradi r.e. incomparabili minori di $\mathbf{b}$ [@sacks1963].

::: theorem thm:tdeg-minimal-pair (Coppie minime; enunciato) {lean="none: the book states this result without a proof"}
Esistono gradi r.e. $\mathbf{a}, \mathbf{b} > \mathbf{0}$ tali che $\mathbf{0}$ è l'unico grado minore o uguale a entrambi [@lachlan1966; @yates1966].
:::

Tali $\mathbf{a}$ e $\mathbf{b}$ formano una *coppia minima*. In una coppia minima, un insieme calcolabile da un insieme di grado $\mathbf{a}$ e da un insieme di grado $\mathbf{b}$ è decidibile. Lachlan e Yates trovarono il risultato in modo indipendente. Molte domande sui gradi r.e. restano aperte, e il volume avanzato sulla calcolabilità tratta il metodo del danneggiamento infinito.

::: check chk:tdeg-structure
1. Esiste un grado r.e. $\mathbf{c}$ con $\mathbf{0} < \mathbf{c} < \mathbf{a}$, per $\mathbf{a} = \deg(A)$ con $A$ del @thm:tdeg-friedberg-muchnik?
2. Una coppia minima può contenere $\mathbf{0}'$?
3. $\mathbf{0}'$ è il join di due gradi r.e. incomparabili? I due gradi si trovano strettamente sotto $\mathbf{0}'$?
:::
