---
title: Riepilogo
source: content/F7-type-theory/05-system-f/summary.md
source_hash: "fcc98254"
translator: agent
reviewed_by: ""
---

- Il Sistema F aggiunge al λ-calcolo con tipi semplici le variabili di tipo, i tipi $\forall X.A$ e i termini $\Lambda X.M$ e $M\,[A]$ (@def:sysf-types, @def:sysf-typing). Un solo termine serve per ogni tipo (@fig:sysf-opening) e un verificatore segue una regola per ogni forma di termine (@alg:sysf-check).
- La sostituzione, la conservazione del tipo e il teorema di Church e Rosser valgono come nel Capitolo 2 (@prop:sysf-substitution, @thm:sysf-subject-reduction, @thm:sysf-church-rosser). Nello stile di Curry, tipabilità e verifica dei tipi sono indecidibili (@thm:sysf-wells).
- Il Sistema F codifica booleani, numeri, prodotti, somme, liste e il tipo vuoto in base a ciò che fanno (@def:sysf-encoding). I termini chiusi in forma normale delle codifiche sono quelli attesi (@prop:sysf-booleans), l'aritmetica funziona (@prop:sysf-numerals) e il predecessore è definibile in tempo lineare in $n$ (@prop:sysf-predecessor, @fig:sysf-pred).
- Letto come logica, il Sistema F è la logica proposizionale del secondo ordine, e definisce $\wedge$, $\vee$, $\bot$ ed $\exists$ con le loro regole (@prop:sysf-connectives).
- Il quantificatore $\forall X$ percorre tutti i tipi, compreso il tipo che definisce. Questa impredicatività esclude un modello insiemistico (@thm:sysf-reynolds); in Lean è ammessa solo per `Prop`.
- L'interpretazione relazionale dei tipi dà il teorema di astrazione: ogni termine è correlato a sé stesso (@def:sysf-relation, @lem:sysf-relation, @thm:sysf-abstraction, @fig:sysf-relation). I suoi teoremi gratuiti dicono che un termine di $\forall X.X \to X$ è l'identità e che un termine di $\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$ commuta con $\mathrm{map}$ (@thm:sysf-identity, @prop:sysf-map, @fig:sysf-free-theorem), che è il quadrato di una trasformazione naturale.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\forall X.A$ | il tipo dei termini che funzionano per ogni tipo $X$ | @sec:sysf-rules |
| $\Lambda X.M$ | l'astrazione di un termine su una variabile di tipo | @sec:sysf-rules |
| $M\,[A]$ | l'applicazione di un termine a un tipo | @sec:sysf-rules |
| $\operatorname{FTV}(A)$ | le variabili di tipo libere di un tipo, o di un contesto | @sec:sysf-rules |
| $\lvert M \rvert$ | la cancellazione di un termine, cioè il termine senza i suoi tipi | @sec:sysf-rules |
| $\mathrm{Bool}$, $\mathrm{Nat}$, $\mathrm{List}\,A$ | i booleani, i numeri e le liste codificati | @sec:sysf-encodings |
| $A \times B$, $A + B$ | il prodotto e la somma codificati | @sec:sysf-encodings |
| $\bot$ | il tipo vuoto, $\forall X.X$, del Sistema F | @sec:sysf-encodings |
| $\exists Y.A$ | il quantificatore esistenziale codificato | @sec:sysf-logic |
| $R : B \leftrightarrow C$ | una relazione tra termini chiusi di due tipi | @sec:sysf-parametricity |
| $[\![A]\!]\rho$ | l'interpretazione relazionale di un tipo in un ambiente | @sec:sysf-parametricity |
| $\rho_1 A$, $\rho_2 A$ | le due istanze di un tipo rispetto a un ambiente | @sec:sysf-parametricity |
