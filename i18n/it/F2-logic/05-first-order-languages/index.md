---
title: Linguaggi del primo ordine e strutture
source: content/F2-logic/05-first-order-languages/index.md
source_hash: "e75587db"
translator: agent
reviewed_by: ""
---

La logica proposizionale tratta un'affermazione come un blocco unico. La formula $p \to q$ vede due affermazioni e un connettivo, e nulla al loro interno. La matematica ha bisogno di qualcosa di più. L'affermazione «ogni numero ha un numero più grande» parla di tutti i numeri e di un ordine fra essi, e la sua verità dipende dai numeri di cui si parla. È vero per i numeri naturali con il loro ordine abituale, e falso per i quattro numeri $0, 1, 2, 3$ con lo stesso ordine. F1 l'ha scritto come $\forall x \, \exists y \, (x < y)$, con i quantificatori del Capitolo 2 di F1. Questo capitolo trasforma le formule di questo tipo in oggetti, come il Capitolo 1 ha fatto per le formule proposizionali, e dice esattamente quando una formula è vera in un dato insieme di oggetti.

::: figure fig:fol-opening {fig=f2-fol-opening width=0.95}
Un solo enunciato, $\forall x \, \exists y \, (x < y)$, letto in tre strutture. Nei numeri naturali e nei numeri razionali ogni elemento ha un elemento più grande, quindi l'enunciato è vero. Nell'ordine $0 < 1 < 2 < 3$ l'elemento $3$ non ha un elemento più grande, quindi l'enunciato è falso. La stringa resta la stessa, e la sua verità cambia con la struttura.
:::

La @fig:fol-opening mostra l'idea principale del capitolo. Una formula è una stringa di simboli priva di un significato proprio, e una struttura dà un significato ai simboli. Un enunciato che è vero in tutte le strutture è valido, e un enunciato che segue da un insieme di assiomi è vero in ogni struttura in cui gli assiomi sono veri.

Il capitolo ha tre parti. La @sec:fol-terms e la @sec:fol-formulas fissano la sintassi: linguaggi, termini e formule, la loro leggibilità unica, e le occorrenze libere e legate delle variabili. Le sezioni dalla @sec:fol-structures alla @sec:fol-models danno la semantica: strutture, definizione di soddisfazione di Tarski, modelli e conseguenza. La @sec:fol-substitution e la @sec:fol-isomorphism dimostrano tre strumenti che i capitoli successivi usano continuamente: il lemma di sostituzione, l'invarianza della verità per isomorfismo e la forma prenessa.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere termini e formule di un linguaggio del primo ordine, leggerli in un solo modo e trovare le occorrenze libere e legate di ogni variabile;
- descrivere una struttura per un linguaggio, con il suo universo e il significato di ogni simbolo, e dare strutture finite con tabelle e disegni;
- decidere con la definizione di soddisfazione se una formula vale in una struttura rispetto a un'assegnazione, e farlo con un programma per strutture finite;
- scrivere proprietà come «esattamente tre elementi» o «un ordine totale» come enunciati, e decidere se un enunciato è conseguenza di altri;
- sostituire un termine a una variabile senza cattura, e rinominare le variabili legate;
- usare gli isomorfismi per mostrare che due strutture soddisfano gli stessi enunciati, e usare un enunciato per mostrare che due strutture non sono isomorfe;
- portare ogni formula in forma prenessa.

## Prerequisiti

Ti serve il Capitolo 1 di questo libro: le formule come stringhe, le sequenze di costruzione e la leggibilità unica (@def:plf-formula, @thm:plf-unique-readability), l'induzione e la ricorsione sulle formule (@thm:plf-induction-formulas, @thm:plf-recursion-formulas), le assegnazioni di verità (@def:plf-truth-assignment) e la sostituzione (@def:plf-substitution).

Da F1 ti servono i [[predicate|predicati]] e i due quantificatori (@def:predicate, @def:universal-quantifier, @def:existential-quantifier), le leggi di negazione per i quantificatori (@prop:negate-forall, @prop:negate-exists), le [[relation|relazioni]] e le [[function|funzioni]] (@def:relation, @def:function). Ti servono anche il prodotto cartesiano (@def:cartesian-product), le funzioni biiettive (@def:bijective), gli ordini parziali, gli ordini totali e le relazioni di equivalenza (@def:partial-order, @def:total-order, @def:equivalence-relation). I Capitoli 2-4 non servono.
