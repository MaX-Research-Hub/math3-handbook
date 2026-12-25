---
title: Termini, tipi e proposizioni
source: content/F4-formal-mathematics/02-terms-and-types/index.md
source_hash: "950a27bc"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 hai usato Lean come strumento: scrivevi una dimostrazione, e l'infoview mostrava cosa restava. In questo capitolo si apre lo strumento. Lean conosce un solo genere di oggetti, il termine, e ogni termine ha un tipo. Un numero è un termine di tipo `ℕ`. Una funzione è un termine di un tipo funzione. Anche un enunciato è un tipo, e una dimostrazione dell'enunciato è un termine di quel tipo. La @fig:typ-opening mette a confronto le due letture.

::: figure fig:typ-opening {fig=f4-typ-opening width=1.0}
Due letture della stessa figura. A sinistra, teoria degli insiemi: il numero 3 è un elemento dell'insieme $\mathbb{N}$. A destra, teoria dei tipi: il termine `3` ha tipo `ℕ`, e il termine `h` ha tipo `2 + 2 = 4`. Un enunciato è un tipo, e una sua dimostrazione è un termine di quel tipo.
:::

Il capitolo costruisce il linguaggio di Lean a partire da questa unica idea. Inizia dai termini e dai loro tipi, e dalle funzioni. Poi vengono i tipi funzione dipendenti, in cui il tipo del risultato dipende dall'argomento, e gli universi, i tipi dei tipi. Con questi, le proposizioni diventano tipi, e ogni regola logica di F1 diventa una regola sui termini. Le ultime tre sezioni introducono nuovi tipi: i tipi induttivi, la ricorsione e l'induzione su di essi, e l'uguaglianza che Lean verifica con il calcolo.

Leggi il capitolo con Lean aperto, come nel Capitolo 1. Scrivi ogni listato, posiziona il cursore su ogni riga e leggi cosa risponde Lean.

## Obiettivi

Dopo questo capitolo saprai:

- Trovare il tipo di un termine con `#check`, e dire perché `(2 : ℕ)` e `(2 : ℝ)` sono termini diversi;
- Scrivere funzioni con `fun`, applicarle e leggere il tipo a frecce `α → β → γ`;
- Leggere un tipo funzione dipendente e riconoscere che `∀` ne è uno;
- Dire cos'è un universo e perché `Prop` e `Type` sono diversi;
- Scrivere una dimostrazione come termine, per ogni connettivo e quantificatore di F1;
- Definire un tipo induttivo, e funzioni su di esso per casi e per ricorsione;
- Leggere il ricursore `Nat.rec` e vedere l'induzione come ricorsione in `Prop`;
- Riconoscere quando `rfl` dimostra un'uguaglianza e quando una dimostrazione richiede induzione.

## Prerequisiti

Ti serve il Capitolo 1 di questo libro: l'editor, l'infoview e i quattro tipi di errore. Da F1 ti servono la logica dei Capitoli 1 e 2, l'induzione del Capitolo 7, il sistema di Peano e il teorema di ricorsione del Capitolo 11 (la @def:peano-system, il @thm:recursion-theorem). La @sec:quantifiers-in-lean e la @sec:numbers-in-lean hanno già mostrato alcune cose di questo capitolo in Lean; qui ne vedi le ragioni.
