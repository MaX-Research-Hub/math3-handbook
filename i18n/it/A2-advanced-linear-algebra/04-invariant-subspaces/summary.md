---
title: Riepilogo
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/summary.md
source_hash: "30b179b1"
translator: agent
reviewed_by: ""
---

- Una somma $V_1 + \dots + V_k$ di sottospazi è diretta quando ogni suo vettore si scompone in un solo modo. Cinque condizioni sono equivalenti: decomposizione unica, lo zero si scompone solo come $0 + \dots + 0$, ogni $V_j$ interseca la somma dei precedenti solo in $0$, le dimensioni si sommano e le basi unite formano una base (@thm:inv-direct-sum-many). Le intersezioni a due a due non bastano.
- La somma diretta esterna di spazi è lo spazio delle liste $(v_1, \dots, v_k)$. Una somma diretta di sottospazi ne è una copia.
- Ogni sottospazio di uno spazio a dimensione finita ha un complemento, e in generale molti (@thm:inv-complement-exists).
- Una proiezione è un operatore tale che $P^2 = P$. Le proiezioni corrispondono alle coppie di sottospazi complementari: $V = \operatorname{im} P \oplus \ker P$, e $I - P$ proietta su $\ker P$ lungo $\operatorname{im} P$ (@thm:inv-projection-correspondence). In $F^n$, $P = M \operatorname{diag}(I, 0) M^{-1}$ con le basi di $U$ e $W$ in $M$. Una proiezione su $\mathbb{R}^n$ è ortogonale esattamente quando $P^{\mathsf T} = P$.
- Un sottospazio $U$ è invariante rispetto a $T$ quando $T$ lo manda in sé stesso. Nuclei, immagini e autospazi sono invarianti, e le rette invarianti sono le rette degli autovettori. Il sottospazio generato da $v, Tv, T^2 v, \dots$ è il più piccolo sottospazio invariante che contiene $v$.
- Un sottospazio invariante dà una matrice a blocchi triangolari superiori $\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$, con $A$ matrice della restrizione $T|_U$ e $D$ matrice dell'operatore quoziente $T/U$. Due complementi invarianti danno una matrice a blocchi diagonali. Il polinomio caratteristico è $\chi_{T|_U} \chi_{T/U}$.
- Un operatore è triangolarizzabile esattamente quando il suo polinomio caratteristico si scompone, quindi sempre su $\mathbb{C}$ (@thm:inv-triangularization). La diagonale contiene gli autovalori. La deflazione calcola la forma triangolare un autovettore alla volta. Un operatore reale ha un sottospazio invariante di dimensione $1$ o $2$.
- Operatori che commutano lasciano invariati a vicenda nuclei, immagini e autospazi. Su $\mathbb{C}$ hanno un autovettore comune e una base triangolare comune, e operatori diagonalizzabili che commutano hanno una base comune di autovettori.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V_1 \oplus \dots \oplus V_k$ | la somma diretta di più spazi, interna o esterna | @sec:inv-direct-sums |
| $T\rvert_U$ | la restrizione di un operatore a un sottospazio invariante | @sec:inv-invariant |
| $T/U$ | l'operatore che $T$ induce sullo spazio quoziente $V/U$ | @sec:inv-block-triangular |
