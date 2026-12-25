---
title: Riepilogo
source: content/A1-linear-algebra/05-dimension/summary.md
source_hash: "262a9a6a"
translator: agent
reviewed_by: ""
---

- I vettori $\mathbf{v}_1, \dots, \mathbf{v}_k$ sono linearmente indipendenti quando solo la combinazione banale dà $\mathbf{0}$ (@def:linearly-independent). Sono linearmente dipendenti esattamente quando uno di essi è una combinazione degli altri. Se si aggiunge un vettore fuori dal sottospazio generato, la lista resta indipendente.
- Le colonne di $A$ sono indipendenti esattamente quando $N(A) = \{\mathbf{0}\}$, cioè quando ogni colonna è una colonna con pivot (@prop:independence-test).
- Il lemma di scambio: $m$ vettori indipendenti nel sottospazio generato da $n$ vettori soddisfano $m \le n$ (@thm:exchange). La dimostrazione trasforma la questione in un sistema omogeneo con più incognite che equazioni.
- Una base è una lista indipendente che genera lo spazio. Ogni vettore è una combinazione dei vettori di una base in un solo modo. Ogni lista finita che genera lo spazio contiene una base, e ogni lista indipendente si estende a una base (@thm:basis-exists).
- Tutte le basi di uno spazio a dimensione finita hanno la stessa lunghezza, la sua dimensione: $\dim \mathbb{R}^n = n$, $\dim \mathcal{P}_n = n + 1$, $\dim \mathbb{R}^{m \times n} = mn$. Un sottospazio ha dimensione minore a meno che non sia tutto lo spazio. In uno spazio di dimensione $n$, $n$ vettori formano una base quando sono indipendenti oppure quando generano lo spazio.
- Le colonne con pivot di $A$ formano una base di $C(A)$, e le soluzioni speciali formano una base di $N(A)$. Quindi $\dim C(A) = \operatorname{rank} A$ e $\dim N(A) = n - \operatorname{rank} A$.
- Il vettore delle coordinate $[\mathbf{x}]_{\mathcal{B}}$ elenca i pesi di $\mathbf{x}$ nella base $\mathcal{B}$. Le coordinate rispettano somme e multipli, quindi uno spazio di dimensione $n$ funziona come $\mathbb{F}^n$. In $\mathbb{R}^n$, $[\mathbf{x}]_{\mathcal{B}} = B^{-1}\mathbf{x}$.
- Una matrice $m \times n$ di rango $r$ ha quattro sottospazi fondamentali. Lo spazio delle righe $C(A^{\mathsf T})$ e lo spazio nullo $N(A)$ stanno in $\mathbb{R}^n$ e hanno dimensioni $r$ e $n - r$. Lo spazio delle colonne $C(A)$ e lo spazio nullo sinistro $N(A^{\mathsf T})$ stanno in $\mathbb{R}^m$ e hanno dimensioni $r$ e $m - r$. Una riduzione di $[\,A \mid I\,]$ fornisce una base di ciascuno. Il rango delle righe è uguale al rango delle colonne (@thm:row-rank-column-rank).
- Per sottospazi $U$ e $W$, $\dim (U + W) + \dim (U \cap W) = \dim U + \dim W$ (@thm:dimension-of-sum). Quindi due piani per $\mathbf{0}$ in $\mathbb{R}^3$ si incontrano sempre almeno in una retta.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\dim V$ | la dimensione di $V$, il numero di vettori in una base | @sec:dimension-of-a-space |
| $[\mathbf{x}]_{\mathcal{B}}$ | il vettore delle coordinate di $\mathbf{x}$ nella base $\mathcal{B}$ | @sec:coordinate-vectors |
| $C(A^{\mathsf T})$ | lo spazio delle righe di $A$, il sottospazio generato dalle sue righe | @sec:four-subspaces |
| $N(A^{\mathsf T})$ | lo spazio nullo sinistro di $A$, i vettori $\mathbf{y}$ con $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$ | @sec:four-subspaces |
