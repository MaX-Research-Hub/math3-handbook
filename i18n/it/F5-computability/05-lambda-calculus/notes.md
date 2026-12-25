---
title: Note
source: content/F5-computability/05-lambda-calculus/notes.md
source_hash: "f85fe6ab"
translator: agent
reviewed_by: ""
---

## Storia

Church introdusse la notazione λ nel 1932, in un sistema logico [@church1932]. Kleene e Rosser dimostrarono che era incoerente nel 1935 [@kleenerosser1935], e il calcolo puro sopravvisse. Church e Rosser dimostrarono la confluenza nel 1936 [@churchrosser1936], e Church usò le funzioni λ-definibili per dare il primo problema indecidibile [@church1936a]. Kleene dimostrò che sono le funzioni ricorsive generali [@kleene1936a], e Turing che sono le funzioni calcolate dalle sue macchine [@turing1937a]. Schönfinkel eliminò le variabili legate nel 1924 [@schonfinkel1924], e Curry costruì la logica combinatoria a partire dal 1930 [@curry1930]. La dimostrazione tramite riduzione parallela è dovuta a Tait e Martin-Löf, e il triangolo a Takahashi [@takahashi1995].

## Dove porta questo capitolo

Il Capitolo 6 dimostra che il problema dell'arresto è indecidibile, e quindi lo è anche la domanda se un termine abbia una forma normale (@exr:lcalc-undecidable). Il Capitolo 8 dimostra il teorema di ricorsione di Kleene, il teorema del punto fisso di questo capitolo per i programmi. F7 sviluppa di nuovo il calcolo non tipizzato, aggiunge tipi ai termini, dimostra che i termini tipizzati normalizzano, e interpreta i termini tipizzati come dimostrazioni.

## Altri libri

[@barendregt1984] è il riferimento per il calcolo non tipizzato. [@hindley2008] tratta i λ-termini e i combinatori fianco a fianco. Mathlib non ha un λ-calcolo non tipizzato; il suo `Nat.Partrec` è il punto di arrivo del @thm:lcalc-equivalence [@mathlib2026].
