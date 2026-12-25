---
title: "A che cosa serve il kernel"
source: content/F7-type-theory/12-lean-kernel/01-lkern-role.md
source_hash: "aa15ecf1"
translator: agent
reviewed_by: ""
---

F4 concentra la fiducia di Lean in un unico posto, il [[proof-kernel|kernel]] (@def:tac-proof-kernel), e in tre assiomi (@def:tac-standard-axioms).

## Il criterio di de Bruijn

Un assistente di dimostrazione soddisfa il [[de-bruijn-criterion|criterio di de Bruijn]] quando un piccolo programma, indipendente dal resto del sistema, verifica ogni dimostrazione che il sistema accetta (@rem:tac-de-bruijn). Automath fu il primo a soddisfarlo [@debruijn1970]. Lean lo soddisfa grazie al suo kernel. Le tattiche, l'elaboratore e l'automazione costruiscono un termine, e il kernel verifica quel termine. Quindi un bug in una tattica può far fallire una dimostrazione, ma non può trasformare un enunciato falso in un teorema.

Il criterio parla di dimensioni. Al tag `v4.36.0` di Lean, la cartella `src/kernel` contiene 7556 righe di C++. I sorgenti Lean della stessa versione, nelle librerie `Init`, `Std` e `Lean`, contengono circa 700 000 righe. Quindi il kernel rappresenta circa l'uno per cento del codice, ed è l'unica parte che una dimostrazione deve superare.

## Che cosa può fare l'elaboratore

L'interfaccia tra le due parti è un valore del tipo `Lean.Declaration`, con sette costruttori: `axiomDecl`, `defnDecl`, `thmDecl`, `opaqueDecl`, `quotDecl`, `mutualDefnDecl` e `inductDecl`. La funzione `addDecl` dell'elaboratore consegna una dichiarazione al kernel. Il kernel la verifica e restituisce un nuovo ambiente, oppure un errore che indica la regola violata (@fig:lkern-opening).

Fino a questo punto, l'elaboratore può fare qualsiasi cosa per trovare un termine: risolvere metavariabili per unificazione, cercare istanze, eseguire tattiche e `simp`, ed eseguire codice compilato. Niente di tutto questo deve essere corretto, poiché il kernel rifiuta un termine che non ha il tipo dichiarato.

L'elaboratore non può inserire una dichiarazione nell'ambiente senza passare dal kernel. Due vie violano questa regola. L'opzione `debug.skipKernelTC` disattiva la verifica, e la sua descrizione in Lean avverte che questo potrebbe compromettere la correttezza. Un metaprogramma può anche chiamare le funzioni dell'ambiente che saltano il kernel. La tattica `native_decide` mantiene la regola ma sposta la fiducia: l'elaboratore esegue codice compilato, e il kernel accetta la sua risposta come un nuovo assioma (@sec:lkern-trust).

## Che cosa sa il kernel

Il kernel non ha notazione, non ha argomenti impliciti, non ha classi di tipi, non ha coercioni e non ha tattiche. Conosce le espressioni e l'ambiente della @sec:lkern-expressions e le regole per i tipi induttivi del Capitolo 9. Conosce anche le quattro costanti dei quozienti (@sec:lkern-quotients) e qualche scorciatoia per numeri e stringhe (@sec:lkern-checking). Non sa quali assiomi siano standard: `propext`, `Quot.sound` e `Classical.choice` sono assiomi come gli altri, dichiarati in `Init`.

Quindi il kernel risponde a una sola domanda: ogni dichiarazione è ben tipata nell'ambiente che la precede? Se l'enunciato significa quello che pensi, e quali assiomi usa, sono altre domande. Il comando `#print axioms` risponde alla seconda (@sec:lkern-print-axioms).

::: check chk:lkern-role
1. Una tattica di Mathlib ha un bug e restituisce un termine del tipo sbagliato. Quale parte della @fig:lkern-opening individua l'errore?
2. Perché le dimensioni del kernel contano più di quelle dell'elaboratore?
:::
