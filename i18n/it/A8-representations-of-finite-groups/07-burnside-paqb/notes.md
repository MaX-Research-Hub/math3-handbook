---
title: Note
source: content/A8-representations-of-finite-groups/07-burnside-paqb/notes.md
source_hash: "28424ff8"
translator: agent
reviewed_by: ""
---

## Storia

Burnside dimostrò il @thm:bpq-burnside nel 1904 mostrando, con i caratteri, che una classe di dimensione potenza di un primo esclude che il gruppo sia semplice [@burnside1904]. La seconda edizione del suo libro, del 1911, includeva la teoria dei caratteri e questa dimostrazione [@burnside1911]. Frobenius dimostrò il @thm:bpq-frobenius-kernel nel 1901 per i gruppi transitivi in cui nessun elemento diverso dall'identità fissa due simboli [@frobenius1901]. Le dimostrazioni del teorema di Burnside senza caratteri arrivarono più di sessant'anni dopo, da Goldschmidt [@goldschmidt1970], Bender [@bender1972] e Matsuyama [@matsuyama1973]. Feit e Thompson dimostrarono nel 1963 che ogni gruppo di ordine dispari è risolubile [@feitthompson1963].

## Dove porta questo capitolo

Il Capitolo 8 costruisce i caratteri dei gruppi simmetrici, i cui valori sono tutti interi. Il fatto che i valori siano interi algebrici ritorna nella teoria dei blocchi, dove i valori dei caratteri vengono ridotti modulo un primo. A15 dimostra di nuovo il teorema di Frobenius con i caratteri e studia ulteriormente i gruppi di Frobenius con gli strumenti della teoria dei gruppi.

In Mathlib [@mathlib2026], un intero algebrico è un elemento con `IsIntegral ℤ`, e `IsIntegral.add` e `IsIntegral.mul` danno il @thm:bpq-ring. `Representation.isIntegral_character` è la @prop:bpq-character-values. Un gruppo risolubile è `IsSolvable`, e il centro di un $p$-gruppo non banale è trattato con `IsPGroup.center_nontrivial`. Il @thm:bpq-degree-divides, il @thm:bpq-class-lemma, il @thm:bpq-burnside e il @thm:bpq-frobenius-kernel non sono ancora in Mathlib.

## Altri libri

[@serre1977, Sezione 6.5] dimostra che i gradi dividono l'ordine e l'indice del centro, mediante le potenze tensoriali dell'@exr:bpq-tate. [@isaacs1976, Capitoli 3 e 7] dimostra il teorema di Burnside e il teorema di Frobenius, con altri risultati sugli interi algebrici. [@jamesliebeck2001, Capitoli 22 e 31] dimostra la divisibilità dei gradi e il teorema di Burnside con molte tabelle svolte.
