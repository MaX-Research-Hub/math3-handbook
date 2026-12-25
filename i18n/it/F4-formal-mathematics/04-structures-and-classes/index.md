---
title: Strutture, classi e istanze
source: content/F4-formal-mathematics/04-structures-and-classes/index.md
source_hash: "a9ebc9d9"
translator: agent
reviewed_by: ""
---

In A1 uno spazio vettoriale è un insieme con due operazioni e otto assiomi. In Mathlib è una struttura: un valore che contiene le operazioni e le dimostrazioni degli assiomi nei suoi campi. Lean trova queste strutture per te. Quando scrivi `u + v` per due vettori di `Fin 3 → ℝ`, Lean cerca l'addizione in una tabella di istanze, e quando un lemma sugli spazi vettoriali richiede `Module ℝ (Fin 3 → ℝ)`, Lean lo costruisce a partire da pezzi più piccoli. La @fig:cls-opening mostra una parte delle classi che Mathlib usa per l'algebra.

::: figure fig:cls-opening {fig=f4-cls-opening width=1.0}
Una parte della gerarchia algebrica di Mathlib. Una freccia piena va da una classe a una classe che la estende, e alcune classi intermedie sono state omesse. Le frecce tratteggiate mostrano che `Module R M` richiede `Semiring R` e `AddCommMonoid M` come argomenti. A destra, gli otto assiomi di uno spazio vettoriale di A1, ciascuno con il lemma di Mathlib che lo enuncia.
:::

Il capitolo inizia con le strutture, i record di Lean, e con i sottotipi, che aggiungono una dimostrazione a un valore. La Sezione 4.3 trasforma una struttura in una classe, e la Sezione 4.4 spiega come Lean trova le istanze delle classi e perché due modi diversi di trovare un'istanza devono dare la stessa risposta. La Sezione 4.5 legge la gerarchia della figura e confronta `Module` con gli assiomi di A1. Le ultime due sezioni trattano due famiglie di classi che incontri in ogni dimostrazione: le coercioni, che spostano un numero da `ℕ` a `ℝ`, e le proposizioni decidibili, che un programma può verificare.

## Obiettivi

Dopo questo capitolo potrai:

- Definire una struttura con dati e dimostrazioni, costruire i suoi valori e usare le sue proiezioni;
- Usare un sottotipo e sapere quando Mathlib incapsula un'applicazione con le sue dimostrazioni;
- Definire una classe e le sue istanze, e scrivere una funzione che prende un argomento di istanza;
- Leggere la risposta di `#synth` e spiegare come Lean trova un'istanza e cos'è un rombo;
- Leggere i campi di `Group` e `Module` e abbinarli agli assiomi di A3 e A1;
- Passare da `ℕ`, `ℤ`, `ℚ` a `ℝ` con le conversioni, e semplificarle con `push_cast` e `norm_cast`;
- Sapere quando una proposizione è decidibile e che cosa le chiedono `decide` e `if`.

## Prerequisiti

Ti servono i Capitoli 2 e 3 di questo libro: i tipi induttivi e i loro costruttori (la @def:typ-inductive-type), e le dimostrazioni con tattiche. Da A1 ti servono gli assiomi di uno spazio vettoriale (la @def:vector-space). I gruppi compaiono come esempio; A3 dà la loro teoria, e qui ti servono solo gli assiomi.
