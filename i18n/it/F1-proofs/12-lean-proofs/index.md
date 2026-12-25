---
title: Leggere e scrivere dimostrazioni, con Lean
source: content/F1-proofs/12-lean-proofs/index.md
source_hash: "a4629988"
translator: agent
reviewed_by: ""
---

Hai già letto e scritto molte dimostrazioni: dimostrazioni dirette, dimostrazioni per assurdo e per casi, dimostrazioni per induzione, dimostrazioni su insiemi, funzioni e cardinalità. Questo ultimo capitolo esamina le dimostrazioni in sé. Come si legge una dimostrazione che non hai scritto tu? Come si trasforma una pagina di appunti in una dimostrazione che un amico possa verificare? Quali difetti sono comuni, e come si trovano? E che cosa significa quando un computer dice che una dimostrazione è corretta? La @fig:two-checks mostra la risposta di questo capitolo in una sola immagine.

::: figure fig:two-checks {fig=f1-two-checks width=1.0}
Chi controlla che cosa. Un lettore controlla ogni passo di una dimostrazione con un po' di fiducia, e Lean controlla ogni passo senza alcuna fiducia. Entrambi controllano che la dimostrazione provi l'enunciato. Il passo tratteggiato da ciò che intendi all'enunciato che scrivi non ha altro verificatore che te.
:::

Il capitolo ha due metà. Le prime tre sezioni riguardano le dimostrazioni su carta. Presentano un metodo per leggere una dimostrazione, e le parti e le parole di una buona dimostrazione scritta. Poi elencano cinque difetti che incontrerai più volte, nel lavoro degli altri e nel tuo. Le ultime tre sezioni riguardano Lean. Nei capitoli precedenti ogni sezione faceva una dimostrazione in Lean, con poche tattiche alla volta. Qui le tattiche sono raccolte in una sola tabella, con il passo di una dimostrazione su carta che ciascuna esegue. Poi vediamo come trovare un lemma in Mathlib, e che cosa Lean controlla e che cosa non controlla.

Le due metà si incontrano in un'idea. Una dimostrazione è un elenco di passi, ciascuno dei quali segue da quanto viene prima per una regola. Un lettore controlla i passi con cura e con un po' di fiducia. Lean li controlla senza alcuna fiducia. Nessuno dei due controlla che l'enunciato dica ciò che intendevi: quella parte resta il tuo compito.

La maggior parte degli esercizi di questo capitolo sono esercizi su Lean. Impari di più se esegui Lean, ma i primi si possono fare su carta. Fai gli esercizi con un amico: una persona scrive, l'altra legge come scettico, e poi vi scambiate i ruoli.

## Obiettivi

Dopo questo capitolo saprai:

- leggere una dimostrazione con i quattro passi: trovare l'obiettivo, trovare il piano, controllare ogni passo, provare su un esempio;
- scrivere una dimostrazione in un buon ordine, con le parole usuali, una notazione chiara e il giusto livello di dettaglio;
- riconoscere i cinque difetti comuni in una dimostrazione: il viceversa, un caso mancante, quantificatori nell'ordine sbagliato, una divisione per zero e il ragionamento circolare;
- trasformare una breve dimostrazione su carta in una dimostrazione Lean con le tattiche `intro`, `apply`, `exact`, `rw`, `simp`, `induction`, `rcases`, `use`, `constructor`, `omega` e `decide`;
- trovare un lemma in Mathlib per nome, con `exact?` e `apply?`, e con la documentazione;
- dire che cosa garantisce una dimostrazione Lean, e controllare che un enunciato Lean dica ciò che deve dire.

## Prerequisiti

Questo capitolo usa tutto il libro, ma niente di nuovo. Ti servono la logica dei Capitoli 1 e 2, i metodi di dimostrazione del Capitolo 3 e l'induzione del Capitolo 7. Gli esempi usano insiemi (Capitolo 4), funzioni (@prop:comp-surjective), divisibilità (@prop:divides-rules) e i numeri naturali del Capitolo 11. Per le sezioni su Lean, devi aver letto almeno una sezione su Lean di un capitolo precedente, come la @sec:proofs-in-lean.
