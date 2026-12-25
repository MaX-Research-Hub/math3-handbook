---
title: Note
source: content/F7-type-theory/01-untyped-lambda/notes.md
source_hash: "fca60f9a"
translator: agent
reviewed_by: ""
---

## Storia

Church introdusse la notazione λ nel 1932, come parte di un sistema logico in cui formule e funzioni sono entrambi termini [@church1932]. Kleene e Rosser, suoi studenti, dimostrarono nel 1935 che questo sistema e la logica combinatoria di Curry sono incoerenti [@kleenerosser1935]. La parte del sistema che è sopravvissuta è il calcolo di questo capitolo. Nel 1936 Church e Rosser dimostrarono la sua coerenza nella forma della @prop:ulc-unique-normal-form, con il teorema che ora porta il loro nome [@churchrosser1936]. Nello stesso anno Church usò la λ-definibilità per dare un significato esatto a «calcolabile efficacemente» e dimostrò, in questo senso, che nessun algoritmo decide se un termine ha una forma normale [@church1936a]. L'esposizione del calcolo scritta da Church stesso è il libro del 1941 [@church1941], che tratta la λI-calcolo dell'@exr:ulc-church1941 accanto al calcolo completo.

Curry e Feys scrissero il trattato sulla logica combinatoria e il λ-calcolo [@curry1958]. La loro definizione di sostituzione per casi, con la rinominazione del punto 5, è quella della @def:ulc-substitution, e diedero il teorema di standardizzazione alla base del @thm:ulc-normalization. Tait e Martin-Löf trovarono la dimostrazione della confluenza con la riduzione parallela all'inizio degli anni '70, e Takahashi aggiunse lo sviluppo completo $M^*$ e la proprietà del triangolo, che la riducono alla dimostrazione della @sec:ulc-confluence [@takahashi1995]. De Bruijn introdusse i suoi indici nel 1972, per il verificatore di dimostrazioni Automath [@debruijn1972]. Il libro di Barendregt del 1984 è diventato il testo di riferimento del campo [@barendregt1984]; la convenzione sulle variabili della @sec:ulc-terms è sua.

## Dove porta questo capitolo

Il Capitolo 2 assegna un tipo a ogni termine, esclude $\lambda x.x x$ e dimostra che ogni termine tipato è fortemente normalizzante. Quindi la domanda della @sec:ulc-strategies, quale strategia trova la forma normale, scompare per i termini tipati. Il Capitolo 3 legge i termini tipati come dimostrazioni, e il passo β come l'eliminazione di una deviazione da una dimostrazione. I Capitoli 5 e 6 aggiungono i tipi polimorfi, e i Capitoli da 7 a 10 aggiungono i tipi dipendenti, i tipi induttivi e gli universi, fino alla teoria dei tipi di Lean. Ciascuno di questi calcoli mantiene i termini della @def:ulc-term, la sostituzione della @def:ulc-substitution e la regola β, e le dimostrazioni successive della confluenza seguono lo schema della @sec:ulc-confluence. Il Capitolo 12 torna al kernel di Lean, che memorizza i termini con gli indici di de Bruijn della @sec:ulc-de-bruijn e decide l'uguaglianza definizionale per riduzione alla forma normale debole di testa. Il pacchetto Go `examples/F7/ulc` è la base dei verificatori dei capitoli successivi.

## Altri libri

[@hindley2008, Capitolo 1 e Appendici A1 e A2] tratta termini, sostituzione, α-conversione e le dimostrazioni della confluenza al livello di questo capitolo, e il suo Capitolo 2 tratta la logica combinatoria, il sistema dell'@exr:ulc-takahashi. [@barendregt1984] è il testo di riferimento, con i Capitoli 2 e 3 sulla conversione e la riduzione. La sua Parte III è la teoria della riduzione, con il teorema di Church-Rosser, il teorema di conservazione per la λI-calcolo e la standardizzazione nel Capitolo 11, e le strategie nel Capitolo 13.

Lean 4 è descritto da de Moura e Ullrich [@demoura2021]. Mathlib contiene la teoria delle relazioni della @sec:ulc-confluence [@mathlib2026]. `Relation.ReflTransGen r` è zero o più passi di una relazione `r`, `Relation.ReflGen r` è al massimo un passo, e `Relation.Join r a b` afferma che `a` e `b` hanno un ridotto comune per `r`. Il teorema `Relation.church_rosser` è il @lem:ulc-tiling in una forma più forte, con un'ipotesi più debole. La sua ipotesi è che un passo di `r` e un passo possano sempre essere uniti da al massimo un passo da un lato e da un numero qualsiasi dall'altro. La sua conclusione è che due riduzioni qualsiasi possono essere unite.
