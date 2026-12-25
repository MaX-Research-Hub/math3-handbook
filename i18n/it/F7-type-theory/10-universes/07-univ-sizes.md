---
title: "Collegamento: dimensioni degli universi"
source: content/F7-type-theory/10-universes/07-univ-sizes.md
source_hash: "2f339d17"
translator: agent
reviewed_by: ""
---

Questa sezione si collega a F3, che ha costruito la gerarchia cumulativa degli insiemi e ha guardato gli universi di Lean dal lato degli insiemi. La sezione legge ogni universo come un insieme e si chiede quanto sia grande. I capitoli successivi non dipendono da essa.

## Dimensioni degli universi {#sec:univ-link-f3 link=F3}

F3 ha incontrato gli universi di Lean come i [[universe-level|livelli di universo]] della @def:stl-universe-level: `Type u : Type (u + 1)`, e un tipo che quantifica su `Type u` vive un livello più in alto. Questo capitolo ha aggiunto `Prop` al livello 0, le espressioni di livello con `imax` e la regola che `Prop` è impredicativo. F3 ha definito anche il [[inaccessible-cardinal|cardinale inaccessibile]] (@def:cum-inaccessible): un $\kappa$ più che numerabile, regolare e limite forte. Se $\kappa$ è inaccessibile, lo stadio $V_\kappa$ della gerarchia cumulativa è un modello di ZFC (@thm:cum-inaccessible-model).

Il modello insiemistico di Lean legge un tipo come un insieme, un termine come un elemento e un tipo Π come l'insieme delle funzioni dipendenti. Una proposizione si legge come un insieme con al massimo un elemento, quindi `Prop` si legge come l'insieme $\{\emptyset, \{\emptyset\}\}$ dei due valori di verità. Tutte le dimostrazioni di una proposizione hanno allora lo stesso valore, e questo rende vera l'irrilevanza definizionale delle dimostrazioni (@prop:univ-irrelevance). Un tipo Π in `Prop` è una proposizione, quindi il modello legge anche questo come un valore di verità: come $\{\emptyset\}$ se ogni fattore è non vuoto e come $\emptyset$ altrimenti, come spiega la @sec:tstr-set-model.

`Type u` si legge come $V_{\kappa_u}$, dove $\kappa_0 < \kappa_1 < \kappa_2 < \dots$ sono cardinali inaccessibili. L'universo deve essere chiuso rispetto ai tipi Π sui suoi elementi. Un prodotto di meno di $\kappa$ insiemi, ciascuno con meno di $\kappa$ elementi, ha meno di $\kappa$ elementi quando $\kappa$ è un limite forte regolare, ed è qui che entra in gioco l'inaccessibilità. L'universo `Type u` è un elemento di `Type (u + 1)`, quindi $V_{\kappa_u} \in V_{\kappa_{u+1}}$, e i cardinali devono crescere. Carneiro costruisce un modello di questo genere della teoria dei tipi di Lean in ZFC con cardinali inaccessibili, uno per ogni universo [@carneiro2019]. La @fig:univ-sizes mostra lo schema.

::: figure fig:univ-sizes {fig=f7-univ-sizes width=1.0}
Gli universi di Lean nel modello insiemistico. `Prop` è l'insieme dei due valori di verità. `Type`, `Type 1` e `Type 2` sono gli stadi $V_{\kappa_0} \in V_{\kappa_1} \in V_{\kappa_2}$ della gerarchia cumulativa, con indici cardinali inaccessibili. Ogni universo è un elemento del successivo, e ciascuno è chiuso rispetto ai tipi Π sui suoi elementi.
:::

Mathlib enuncia la piccolezza dentro Lean. Per `α : Type v`, la proposizione `Small.{u} α` afferma che `α` è equivalente a un tipo di `Type u`. Nel modello insiemistico, `Small.{u} α` afferma che l'insieme di `α` ha meno di $\kappa_u$ elementi. Il teorema `not_small_type : ¬Small.{u} (Type (max u v))` afferma che `Type u` non ha una copia in `Type u`, e questo corrisponde a $|V_{\kappa_u}| = \kappa_u$. È la versione per i tipi della regola di ZFC secondo cui la classe di tutti gli insiemi non è un insieme, e la forma Lean del @thm:univ-hurkens dà una dimostrazione dello stesso genere.

Il modello mostra che Lean è coerente se lo è ZFC con questi cardinali inaccessibili. Serve una forza maggiore di quella di ZFC. Gli universi di Lean contengono un modello di ZFC (`ZFSet` in Mathlib). Quindi una dimostrazione in ZFC che Lean è coerente dimostrerebbe in ZFC che ZFC è coerente, contro il secondo teorema di Gödel (@thm:inc-second). Il Capitolo 13 confronta la forza di Lean con quella della teoria degli insiemi.

::: check chk:univ-sizes
1. Nel modello insiemistico, quanti elementi ha l'insieme di `∀ α : Type, Nonempty α → Nonempty α`?
2. Perché `Type 0` non si può leggere come $V_\omega$, l'insieme degli insiemi ereditariamente finiti?
:::
