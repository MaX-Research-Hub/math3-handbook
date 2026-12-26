---
title: Note
source: content/A8-representations-of-finite-groups/08-symmetric-group/notes.md
source_hash: "458b74cf"
translator: agent
reviewed_by: ""
---

## Storia

Frobenius calcolò i caratteri dei gruppi simmetrici nel 1900, con un carattere per ogni partizione [@frobenius1900]. Ne diede i valori come coefficienti del prodotto delle somme di potenza per il prodotto delle differenze delle variabili. L'@exr:symr-frobenius-formula scrive questo come una somma con segni dei caratteri $\xi^\alpha$. Young iniziò la sua serie di articoli sull'analisi delle sostituzioni nel 1900 [@young1901]. Lì dispose i numeri $1, \dots, n$ nel diagramma di una partizione e formò somme sulle permutazioni delle righe e somme con segni sulle permutazioni delle colonne. Questa è l'idea dell'@exr:symr-column-sums. James sviluppò le rappresentazioni di $S_n$ a partire dai tabloidi e dai moduli di permutazione $M^\lambda$ nelle sue note del 1978, su un campo qualsiasi [@james1978]. Questo capitolo segue gli stessi oggetti su $\mathbb{C}$, con la formula di Mackey al posto del suo teorema sui sottomoduli.

## Dove porta questo capitolo

Il Capitolo 9 costruisce dentro $M^\lambda$ un modulo con carattere $\chi^\lambda$, trova una base indicizzata dai cammini verso $\lambda$ nel reticolo di Young e dimostra che $\chi^\lambda(1) = f^\lambda$. Conta inoltre le molteplicità $m_{\lambda\mu}$ della @prop:symr-triangular e dà una formula per $f^\lambda$ e una regola per i valori di $\chi^\lambda$. Il Capitolo 10 conta le permutazioni di quadrato $1$ mediante i caratteri $\chi^\lambda$.

In Mathlib [@mathlib2026], il tipo di ciclo di una permutazione è `Equiv.Perm.cycleType`, e `Equiv.Perm.partition` lo rende un `Nat.Partition`. Il teorema `Equiv.Perm.isConj_iff_cycleType_eq` è il @thm:alt-conjugacy, che l'@exr:symr-lean-inverse utilizza. I diagrammi di Young sono `YoungDiagram`, e il coniugato è `YoungDiagram.transpose`. I moduli $M^\lambda$, l'ordine di dominanza sulle partizioni e i caratteri $\chi^\lambda$ non sono ancora in Mathlib.

## Altri libri

[@sagan2001, Capitolo 2] costruisce i sottogruppi di Young, i tabloidi e i moduli $M^\lambda$, e dimostra il lemma sulle righe e le colonne per l'ordine di dominanza. Poi prosegue con i moduli di Specht, la rappresentazione naturale di Young, la regola di ramificazione e la regola di Young. [@james1978] lavora su un campo qualsiasi e studia il caso modulare. [@fultonharris1991, Lezione 4] costruisce le rappresentazioni di $S_n$ a partire dai simmetrizzatori di Young e dimostra la formula di Frobenius.
