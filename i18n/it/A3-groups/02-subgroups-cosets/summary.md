---
title: Riepilogo
source: content/A3-groups/02-subgroups-cosets/summary.md
source_hash: "535edf77"
translator: agent
reviewed_by: ""
---

- Un sottogruppo è un sottoinsieme di un gruppo che è un gruppo rispetto alla stessa operazione (@def:cos-subgroup). Un sottoinsieme non vuoto $H$ è un sottogruppo esattamente quando $ab^{-1} \in H$ per ogni $a$, $b$ in $H$. Un sottoinsieme finito non vuoto chiuso per prodotto è un sottogruppo, e l'intersezione di sottogruppi è un sottogruppo.
- Il sottogruppo $\langle S \rangle$ generato da un insieme $S$ è il più piccolo sottogruppo che contiene $S$; è l'insieme delle parole negli elementi di $S$ e nei loro inversi. Un gruppo è ciclico quando un elemento lo genera. L'ordine di $\langle g \rangle$ è l'ordine di $g$.
- Ogni sottogruppo di $\mathbb{Z}$ è $n\mathbb{Z}$ per un certo $n \geq 0$. Un gruppo ciclico di ordine $n$ ha esattamente un sottogruppo per ogni ordine $d$ che divide $n$, e $\varphi(n)$ generatori.
- Un grafo di Cayley rappresenta un gruppo a partire da un insieme di generatori: un punto per ogni elemento, e una freccia da $g$ a $gs$ per ogni generatore $s$. È connesso esattamente quando l'insieme genera il gruppo. Il gruppo dei quaternioni $Q_8$ ha ordine 8 e non è isomorfo a $D_4$.
- Le classi laterali sinistre $gH$ di un sottogruppo $H$ formano una partizione di $G$, e ciascuna ha $|H|$ elementi. Le classi laterali sinistre e destre possono essere diverse, come per $\langle (1\ 2) \rangle$ in $S_3$. L'indice $[G : H]$ è il numero delle classi laterali sinistre.
- Teorema di Lagrange: $|G| = [G : H] \cdot |H|$ per un gruppo finito $G$ (@thm:cos-lagrange). Quindi l'ordine di ogni elemento divide $|G|$, $g^{|G|} = e$, un gruppo di ordine primo è ciclico, e ne derivano i teoremi di Fermat ed Eulero.
- Il viceversa non vale: $A_4$ ha ordine 12 e nessun sottogruppo di ordine 6 (@prop:cos-a4-no-six). L'indice è moltiplicativo: $[G : K] = [G : H] \cdot [H : K]$.
- I sottogruppi di un gruppo, ordinati per inclusione, formano il reticolo dei sottogruppi, che l'@alg:cos-all-subgroups calcola. Per i sottogruppi finiti, $|HK| = |H| \, |K|/|H \cap K|$, e $HK$ non è necessariamente un sottogruppo.
- Un sottospazio di uno spazio vettoriale è un sottogruppo del suo gruppo additivo, e le sue classi laterali sono le classi laterali $v + W$ di A2.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\langle S \rangle$ | il sottogruppo generato da un insieme $S$ | @sec:cos-cyclic |
| $n\mathbb{Z}$ | i multipli di $n$, un sottogruppo degli interi | @sec:cos-cyclic |
| $Q_8$ | il gruppo dei quaternioni di ordine 8 | @sec:cos-cayley-graphs |
| $gH$ | la classe laterale sinistra di $H$ per $g$ | @sec:cos-cosets |
| $Hg$ | la classe laterale destra di $H$ per $g$ | @sec:cos-cosets |
| $[G : H]$ | l'indice di un sottogruppo $H$ in $G$ | @sec:cos-cosets |
| $A_4$ | le dodici rotazioni di un tetraedro regolare, come permutazioni dei suoi vertici | @sec:cos-converse |
| $HK$ | l'insieme dei prodotti hk di due sottogruppi | @sec:cos-lattice |
