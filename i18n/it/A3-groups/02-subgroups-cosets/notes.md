---
title: Note
source: content/A3-groups/02-subgroups-cosets/notes.md
source_hash: "64d4ed02"
translator: agent
reviewed_by: ""
---

## Storia

Il teorema di Lagrange è più antico dei gruppi. La storia di Roth [@roth2001] lo fa risalire alla memoria di Lagrange del 1770 e 1771 sulla soluzione delle equazioni. Lagrange studiò una funzione delle radici di un'equazione e le diverse funzioni che le permutazioni delle radici producono. Dimostrò che il loro numero divide $n!$, il che è il caso di un sottogruppo di $S_n$ nell'@exr:cos-lagrange-original. Il piccolo teorema di Fermat e il teorema di Eulero, che il @cor:cos-euler deriva dal teorema di Lagrange, sono casi particolari anteriori. L'enunciato per gruppi astratti arrivò solo dopo la definizione di gruppo.

Cayley rappresentò un gruppo come grafo in una breve nota del 1878 [@cayley1878]. Gli elementi sono punti e ogni generatore dà luogo a un tipo di linea tra di essi. Questi sono i primi grafi di Cayley, e la @sec:cos-cayley-graphs li usa nello stesso modo.

Hamilton pubblicò i quaternioni nel 1844 [@hamilton1844], con le regole per i prodotti degli elementi invertibili $i$, $j$ e $k$. Gli otto elementi $\pm 1$, $\pm i$, $\pm j$, $\pm k$ formano il gruppo dei quaternioni $Q_8$ della @def:cos-quaternion.

## Dove porta questo capitolo

Il Capitolo 3 studia i sottogruppi $N$ tali che $gN = Ng$ per ogni $g$, i sottogruppi normali, e trasforma le classi laterali di un tale sottogruppo in un gruppo, il quoziente $G/N$. Il Capitolo 4 mostra che il numero di punti in un'orbita è l'indice di uno stabilizzatore. Il Capitolo 5 dimostra un viceversa parziale del teorema di Lagrange: per ogni potenza $p^k$ di un primo che divide $|G|$ esiste un sottogruppo di ordine $p^k$. Il Capitolo 6 dimostra che $A_n$ non ha sottogruppi normali diversi da $\{e\}$ e $A_n$ stesso per $n \geq 5$. Il Capitolo 12 usa i sottogruppi e i loro ordini per elencare i gruppi di ordine al più 15. Il Capitolo 9 usa il pacchetto `subgroups` di questo capitolo per trovare serie di composizione.

## Altri libri

[@armstrong1988, Capitolo 5] tratta i sottogruppi e i generatori in un breve capitolo, con le simmetrie dei solidi come esempi. [@dummitfoote2004, Capitolo 2] tratta i sottogruppi, i gruppi ciclici, i sottogruppi generati e il reticolo dei sottogruppi, con molti diagrammi di reticolo, e la sua Sezione 3.2 tratta le classi laterali e il teorema di Lagrange.
