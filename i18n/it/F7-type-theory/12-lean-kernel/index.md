---
title: "Il kernel di Lean e i suoi tre assiomi"
source: content/F7-type-theory/12-lean-kernel/index.md
source_hash: "dd8273af"
translator: agent
reviewed_by: ""
---

F4 si fida di Lean attraverso un piccolo kernel e tre assiomi, e il Capitolo 9 costruiva un kernel per il calcolo delle costruzioni induttive. Questo capitolo legge proprio il kernel di Lean 4: le sue espressioni, il suo controllo di uguaglianza definizionale e i suoi quozienti. Poi legge i tre assiomi, dimostra il teorema di Diaconescu e il significato di `#print axioms`, ed elenca le cose di cui una dimostrazione controllata da Lean ci chiede ancora di fidarci. La @fig:lkern-opening mostra il percorso di una dichiarazione attraverso Lean.

::: figure fig:lkern-opening {fig=f7-lkern-opening width=1.0}
Il percorso di una dichiarazione dal testo sorgente all'ambiente. Il parser e l'elaboratore, con le tattiche e le classi di tipi, costruiscono una dichiarazione senza metavariabili, e il kernel, in ombra, la controlla. I verificatori indipendenti ne ricontrollano l'esportazione. Bisogna fidarsi solo della parte in ombra.
:::

Il pacchetto Go `examples/F7/lkern` legge il formato di esportazione di Lean 4, calcola `#print axioms` e controlla un frammento di un'esportazione con il kernel del Capitolo 9. Ogni affermazione su Lean in questo capitolo è stata controllata con Lean 4.36.0, e le affermazioni su Mathlib con la versione che usa math3-lean.

## Obiettivi

Dopo questo capitolo sei in grado di:

- nominare i costruttori di un'espressione del kernel e le specie di costanti di Lean;
- seguire il controllo di uguaglianza definizionale di Lean, con l'espansione pigra per altezza;
- enunciare η per strutture e l'irrilevanza delle dimostrazioni come regole del kernel, e dire che cosa rappresentano i letterali;
- dare le quattro costanti dei quozienti, e seguire l'estensionalità funzionale nel kernel;
- dimostrare il teorema di Diaconescu, e leggere `Classical.em` riga per riga;
- dire che cosa calcola `#print axioms`, e dimostrare che il suo elenco di assiomi è sufficiente;
- leggere il formato di esportazione, e dire di che cosa una dimostrazione controllata da Lean ci chiede ancora di fidarci.

## Prerequisiti

Da F4 servono il kernel e l'elaboratore (@def:tac-proof-kernel, @def:tac-elaboration), gli assiomi standard (@def:tac-standard-axioms) e i quozienti con l'estensionalità funzionale (@def:sfq-quotient-type, @prop:sfq-funext-from-quot). Dal Capitolo 1 servono gli indici di de Bruijn (@def:ulc-de-bruijn), e dal Capitolo 8 i ricursori (@def:indt-recursor). Dal Capitolo 9 servono l'ambiente globale (@def:cic-environment) e il kernel con la sua forma normale debole di testa e la conversione (@alg:cic-kernel, @alg:cic-whnf, @alg:cic-defeq). Dal Capitolo 10 serve l'irrilevanza delle dimostrazioni (@prop:univ-irrelevance), e dal Capitolo 11 il motivo per cui Lean ha dimostrazioni di identità uniche (@prop:idty-lean-uip).
