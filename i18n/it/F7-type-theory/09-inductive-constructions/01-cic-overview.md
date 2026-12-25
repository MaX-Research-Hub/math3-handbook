---
title: "Dal cubo a Lean"
source: content/F7-type-theory/09-inductive-constructions/01-cic-overview.md
source_hash: "1b1792d7"
translator: agent
reviewed_by: ""
---

Il calcolo delle costruzioni della @def:dept-coc ha due sort, $*$ e $\square$, e i suoi soli tipi sono sort, variabili, applicazioni e tipi Π. I numeri naturali, le liste e l'uguaglianza vi si scrivono con codifiche impredicative, come nel Sistema F, e queste codifiche non hanno un principio di induzione. Il Capitolo 8 ha introdotto i tipi induttivi di Lean come nuove costanti con le loro regole. Il **calcolo delle costruzioni induttive** è il calcolo delle costruzioni con tre aggiunte: una gerarchia di universi sopra `Prop`, un ambiente globale di costanti che contiene definizioni e dichiarazioni induttive, e passi ι e passi δ nella conversione.

Coquand e Huet hanno definito il calcolo delle costruzioni [@coquand1988]. Coquand e Paulin vi hanno aggiunto i tipi induttivi [@coquand1990], e Lean ha lo stesso kernel [@demoura2021]. La @fig:cic-family disegna la famiglia.

::: figure fig:cic-family {fig=f7-cic-family width=1.0}
La famiglia dei calcoli. Il calcolo delle costruzioni è un vertice del λ-cubo. I tipi induttivi e gli universi danno il calcolo delle costruzioni induttive, e Coq e Lean ne sono due versioni.
:::

I due sistemi differiscono in quattro punti. Primo, Coq ha i sort `Prop`, `Set` e `Type i` con $\mathrm{Type}\,i \subseteq \mathrm{Type}\,(i+1)$, quindi un tipo di un universo sta anche in ogni universo più grande; questa è la cumulatività. Lean ha i sort $\mathrm{Sort}\,u$ senza cumulatività: ogni tipo ha un solo sort. Secondo, la ricorsione. In Coq una funzione ricorsiva è un punto fisso `fix` con una analisi per casi, e il kernel verifica una condizione di guardia sulle chiamate ricorsive. In Lean il kernel conosce solo i ricursori (@prop:indt-compile). Terzo, le dimostrazioni. In Lean due dimostrazioni della stessa proposizione sono uguali per definizione, mentre in Coq non lo sono. Quarto, Lean aggiunge al kernel i tipi quoziente, argomento del Capitolo 12.

Questo capitolo segue Lean dove i due differiscono, con la condizione di guardia di Coq nella @sec:cic-recursion. Gli universi e l'irrilevanza delle dimostrazioni sono l'argomento del Capitolo 10. Qui un universo è un numero, come nel kernel del capitolo, e Lean ha anche variabili di universo.
