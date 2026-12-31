---
title: Note
source: content/G12-lie-groups/07-peter-weyl-theorem/notes.md
source_hash: "87c6c177"
translator: agent
reviewed_by: ""
---

## Storia

Schur diede una nuova base alla teoria dei caratteri dei gruppi finiti nel 1905 [@schur1905]. Il suo lemma è il punto di partenza della Sezione 7.2. Con l'integrale di Hurwitz [@hurwitz1897] le stesse dimostrazioni valgono per i gruppi di Lie compatti. Weyl lo usò per i gruppi semisemplici [@weyl1925]. Nel 1927 Peter e Weyl dimostrarono la completezza delle rappresentazioni di un gruppo continuo compatto [@peterweyl1927]. L'articolo di Tannaka del 1939 riguarda un teorema di dualità per gruppi topologici non commutativi [@tannaka1939]. L'@exr:pewe-tannaka è un teorema di questo tipo.

Diaconis e Shahshahani usarono i caratteri per trovare la velocità di una passeggiata casuale sulle permutazioni: quante trasposizioni casuali servono per mescolare un mazzo di carte [@diaconisshahshahani1981]? Il libro [@diaconis1988] tratta le rappresentazioni di gruppi in probabilità e statistica. Rosenthal estese il metodo a $SO(n)$, con rotazioni di un angolo fisso in piani casuali [@rosenthal1994]. In alcuni casi trova un taglio: la distanza dalla misura di Haar rimane vicina al suo massimo per un lungo periodo, e poi decade in un tempo breve.

## Lavori recenti

La nostra stima chiede una legge invariante per coniugio. Supponi invece che ogni passo sia una rotazione scelta tra un numero finito, con uguale probabilità tra $a_1, \dots, a_k$ e le loro inverse. Allora non esiste mai una densità (@pit:pewe-finite-steps). Ma su $L^2(SU(2))$ possiamo considerare l'operatore $h \mapsto \frac1{2k}\sum_i (R_{a_i}h + R_{a_i^{-1}}h)$. C'è un [gap spettrale]{.idx} se la sua norma sulle funzioni di media $0$ è minore di $1$. Allora le medie di ogni $h \in L^2$ convergono con velocità esponenziale. Bourgain e Gamburd dimostrarono che il gap c'è per elementi che generano un sottogruppo libero e le cui matrici hanno elementi algebrici [@bourgaingamburd2008]. Il loro teorema ha un'ipotesi più debole, una proprietà diofantea non commutativa.

## Altri libri

[@broeckertomdieck1985, Capitolo III] riguarda le funzioni rappresentative, e [@knapp2023, Capitolo IV] e [@duistermaatkolk2000, Capitolo 4] trattano i gruppi di Lie compatti. [@folland2016] è un corso di analisi armonica astratta. Per i gruppi finiti vedi A8. La teoria generale delle rappresentazioni unitarie è l'oggetto di N26.

Mathlib ha gli operatori compatti come `IsCompactOperator`, e l'ortogonalità dei caratteri di un gruppo finito come `FDRep.char_orthonormal` [@mathlib2026].

Il Capitolo 8 studia i tori massimali di un gruppo compatto connesso, e il Capitolo 9 determina i caratteri di tutte le sue rappresentazioni irriducibili.
