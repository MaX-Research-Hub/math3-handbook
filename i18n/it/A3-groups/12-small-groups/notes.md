---
title: Note
source: content/A3-groups/12-small-groups/notes.md
source_hash: "9a64a212"
translator: agent
reviewed_by: ""
---

## Storia

[Arthur Cayley]{.idx} iniziò la classificazione dei gruppi piccoli nello stesso articolo del 1854 in cui definì un gruppo [@cayley1854]. Trovò i due gruppi di ordine 4 e mostrò che ce ne sono esattamente due di ordine 6, scrivendone le tabelle di moltiplicazione.

[Otto Hölder]{.idx} determinò nel 1893 tutti i gruppi il cui ordine ha le forme $p^3$, $p q^2$, $p q r$ e $p^4$ per primi $p$, $q$ e $r$ [@holder1893]. I suoi elenchi contengono i cinque gruppi di ordine $p^3$ della @prop:cls-p-cubed e i quattordici gruppi di ordine 16. Il metodo è quello di questo capitolo: i sottogruppi di Sylow e i prodotti semidiretti costruiti a partire da gruppi ciclici.

[Hans Ulrich Besche]{.idx}, [Bettina Eick]{.idx} e [E. A. O'Brien]{.idx} costruirono al calcolatore i gruppi di ogni ordine fino a 2000 [@besche2002]. I loro elenchi costituiscono la libreria dei gruppi piccoli dei sistemi GAP e Magma, e i conteggi corrispondono alla sequenza A000001 dell'On-Line Encyclopedia of Integer Sequences.

## Dove porta questo capitolo

In A4, i gruppi $U(n)$ di questo capitolo sono i gruppi degli elementi invertibili degli anelli $\mathbb{Z}/n$. G2 trova i sottogruppi finiti del gruppo delle rotazioni $\mathrm{SO}(3)$ con i solidi platonici. Oltre ai gruppi ciclici e diedrali, si tratta dei gruppi di rotazione del tetraedro, del cubo e dell'icosaedro, e il primo è $A_4$ della @fig:cls-tetrahedron-a4. La libreria Lean Mathlib definisce i gruppi diedrali come `DihedralGroup` e i gruppi diciclici $\mathrm{Dic}_n$, con $Q_8$ come caso $n = 2$, come `QuaternionGroup`.

## Altri libri

[@dummitfoote2004, Sezione 5.3] dà una tabella dei gruppi di ordine piccolo, con presentazioni. [@rotman1995, Capitolo 4] contiene una sezione sui gruppi di ordine piccolo e classifica i gruppi di ordine 8 e di ordine 12 con i teoremi di Sylow.
