---
title: Insiemi, funzioni e quozienti in Lean
source: content/F4-formal-mathematics/08-sets-functions-quotients/index.md
source_hash: "0185cafc"
translator: agent
reviewed_by: ""
---

F1 costruiva la matematica su insiemi, funzioni e relazioni di equivalenza. Lean la costruisce sui tipi. Questo capitolo mostra come le nozioni di F1 vivono nella teoria dei tipi. Un insieme è un predicato su un tipo, e una biiezione è una struttura con un'inversa. Un insieme finito è una lista senza ordine e senza ripetizioni, e un quoziente è un nuovo tipo con la propria regola di uguaglianza. La @fig:sfq-opening mostra la prima di queste idee.

::: figure fig:sfq-opening {fig=f4-sfq-opening width=1.0}
L'insieme dei numeri pari minori di 8 disegnato in tre modi. A sinistra: una regione del tipo `ℕ`. Al centro: il predicato che manda ogni numero nell'enunciato `Even x`, vero o falso. A destra: il sottotipo `↥s`, i cui termini sono coppie di un numero e una dimostrazione che esso appartiene a `s`.
:::

La Sezione 8.1 definisce gli insiemi come predicati e dimostra di nuovo le identità di F1. La Sezione 8.2 tratta immagini e controimmagini. La Sezione 8.3 tratta le applicazioni iniettive, suriettive e biiettive, e la struttura `Equiv` che contiene un'applicazione insieme alla sua inversa. La Sezione 8.4 tratta gli insiemi finiti, i tipi finiti e il principio dei cassetti. La Sezione 8.5 trasforma un insieme in un tipo. La Sezione 8.6 costruisce i quozienti, gli interi modulo $n$ e i razionali. La Sezione 8.7 spiega i due principi di estensionalità, per le funzioni e per le proposizioni, e mostra che il primo è un teorema in Lean.

## Obiettivi

Dopo questo capitolo sai:

- Leggere e scrivere insiemi in Lean, e dimostrare identità di insiemi con `ext`, `rintro` e `simp`;
- Dimostrare fatti su immagini e controimmagini con il pattern `⟨x, hx, rfl⟩`;
- Dimostrare che un'applicazione è iniettiva o suriettiva, e costruire un'`Equiv` con la sua inversa;
- Spiegare perché una biiezione dà un'`Equiv` solo con l'assioma della scelta;
- Calcolare con `Finset`, dimostrare somme per induzione e usare il principio dei cassetti;
- Usare un insieme come tipo, con la sua coercione al tipo ambiente;
- Costruire un quoziente da un setoide, definire una funzione su di esso con `Quotient.lift` e dimostrare che è ben definita;
- Spiegare l'estensionalità delle funzioni e quella delle proposizioni, e dimostrare la prima da `Quot.sound`.

## Prerequisiti

Ti servono i Capitoli da 1 a 7 di questo libro. In particolare ti servono le strutture e i sottotipi del Capitolo 4 (la @def:cls-subtype), gli assiomi del kernel della Sezione 3.7 (la @def:tac-standard-axioms) e le tattiche del Capitolo 7. Da F1 ti servono gli insiemi (Capitolo 4), le funzioni (Capitolo 5), le relazioni di equivalenza e i quozienti (Capitolo 6), gli insiemi finiti e il conteggio (Capitolo 10).
