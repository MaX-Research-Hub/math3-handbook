---
title: "Coerenza e forza delle teorie dei tipi"
source: content/F7-type-theory/13-strength/index.md
source_hash: "4c6d738f"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 dimostrava che il calcolo con tipi semplici non ha nessuna dimostrazione chiusa del falso, e il Capitolo 6 dimostrava lo stesso per il Sistema F. Questo capitolo dimostra la coerenza per due vie, con la normalizzazione e con un modello negli insiemi. Poi misura la forza di Lean rispetto alla teoria degli insiemi con cardinali inaccessibili, e colloca sotto Lean le teorie dei tipi più deboli. La @fig:tstr-opening mostra la scala.

::: figure fig:tstr-opening {fig=f7-tstr-opening width=1.0}
Una scala di teorie per forza di coerenza, dall'aritmetica di Heyting e di Peano sul primo gradino fino a ZFC con $n$ inaccessibili in cima. Ogni gradino dimostra la coerenza dei gradini inferiori, ma non la propria. Le teorie dei tipi stanno accanto alle teorie di pari forza: il sistema T accanto all'aritmetica di Peano, il Sistema F accanto all'aritmetica del secondo ordine, e Lean con $n + 2$ universi sopra ZFC con $n$ inaccessibili.
:::

Il pacchetto Go `examples/F7/tstr` calcola il modello insiemistico finito del calcolo con tipi semplici. Trova inoltre il numerale di un termine chiuso di tipo `Nat` nel kernel del Capitolo 9, oppure l'assioma che lo blocca. Le affermazioni su Lean sono state verificate con Lean 4.36.0 e Mathlib.

## Obiettivi

Dopo questo capitolo sei in grado di:

- spiegare perché una dimostrazione di coerenza richiede una teoria più forte;
- dimostrare la coerenza dalla normalizzazione, e dimostrare la canonicità;
- costruire il modello insiemistico del calcolo con tipi semplici e dimostrarne la correttezza;
- dire che cosa rompono e che cosa conservano gli assiomi di Lean;
- collocare Lean, ZFC con inaccessibili e la teoria dei tipi di Martin-Löf su un'unica scala.

## Prerequisiti

Servono il secondo teorema di incompletezza di Gödel (@thm:inc-second) di F2, i teoremi di normalizzazione dei Capitoli 2, 6 e 9, i tipi W (@def:indt-w-type) e i tre assiomi di Lean (@sec:lkern-axioms).
