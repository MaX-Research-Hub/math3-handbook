---
title: "Universi, impredicatività e irrilevanza delle dimostrazioni"
source: content/F7-type-theory/10-universes/index.md
source_hash: "179090b7"
translator: agent
reviewed_by: ""
---

In F4 gli universi di Lean sono apparsi come una pila: `Prop`, poi `Type`, poi `Type 1`, ciascuno termine del successivo. Là si è affermato che una teoria dei tipi con un tipo di tutti i tipi è incoerente, rimandando la dimostrazione a questo volume (@prop:typ-no-type-in-type). Questo capitolo dà la dimostrazione e spiega le regole che Lean usa al posto di un tipo di tutti i tipi (@fig:univ-opening).

::: figure fig:univ-opening {fig=f7-univ-opening width=1.0}
Gli universi di Lean con alcuni dei loro tipi. `Prop` contiene gli enunciati, tra cui `∀ p : Prop, p → p`, che quantifica su `Prop` e vi resta. `Type` contiene `ℕ`, `ℕ → Prop` e `Bool`. `Type 1` contiene `Type` e `∀ α : Type, α → α`, che quantifica su `Type` e così sale di un livello. Ogni universo è un termine dell'universo superiore.
:::

Il pacchetto Go `examples/F7/univ` decide le disuguaglianze tra espressioni di livello ed esegue il test per l'eliminazione grande sulle dichiarazioni induttive. Passa inoltre il termine di Hurkens al verificatore del Capitolo 7 con un tipo di tutti i tipi, dove il termine si riduce senza fine. Lean 4.36.0 verifica gli universi del capitolo e una dimostrazione che un universo con un codice per ogni tipo produce `False`.

## Obiettivi

Dopo questo capitolo sei in grado di:

- distinguere gli universi come tipi dagli universi come codici e dire che cosa aggiunge la cumulatività e che cosa fa `ULift` al suo posto;
- calcolare l'universo in Lean di un tipo Π con `imax` e decidere una disuguaglianza tra espressioni di livello;
- spiegare perché un tipo Π a valori in `Prop` è una proposizione, e che cosa si guadagna e che cosa si perde;
- seguire termine per termine la forma di Hurkens del paradosso di Girard e dire perché il suo termine non ha forma normale;
- enunciare l'irrilevanza definizionale delle dimostrazioni e decidere quali proposizioni induttive si possono eliminare in `Type`;
- leggere un universo come un insieme di grandezza inaccessibile.

## Prerequisiti

Da F4 servono gli universi di Lean (@def:typ-universe), l'irrilevanza delle dimostrazioni (@prop:typ-proof-irrelevance) e i tipi induttivi. Dal Capitolo 5 servono le codifiche di dati e connettivi nel Sistema F (@def:sysf-encoding, @prop:sysf-connectives). Dal Capitolo 7 servono i sistemi di tipi puri (@def:dept-pts), le loro proprietà (@lem:dept-pts-basic, @thm:dept-subject-reduction) e il calcolo delle costruzioni (@def:dept-coc). Dal Capitolo 8 servono le dichiarazioni induttive e i ricursori (@def:indt-declaration, @def:indt-recursor).
