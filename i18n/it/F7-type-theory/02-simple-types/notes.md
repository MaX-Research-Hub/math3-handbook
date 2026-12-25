---
title: Note
source: content/F7-type-theory/02-simple-types/notes.md
source_hash: "1396ccae"
translator: agent
reviewed_by: ""
---

## Storia

Il λ-calcolo del 1932 era pensato come una logica [@church1932], e Kleene e Rosser dimostrarono che è incoerente [@kleenerosser1935]. La risposta di Church del 1940 fu la teoria semplice dei tipi, in cui ogni variabile porta un tipo e una funzione può essere applicata solo a un argomento del suo dominio [@church1940]. I suoi termini sono i termini nello stile di Church della @sec:stlc-rules, con in più le costanti logiche della logica di ordine superiore. Curry aveva dato tipi ai combinatori nel 1934, e vide che i tipi di $K$ e $S$ sono gli assiomi della logica implicazionale [@curry1934]. I suoi tipi vengono assegnati a termini non tipati, nello stile che porta il suo nome nella @sec:stlc-rules. Curry e Feys sviluppano questa teoria della funzionalità nel loro trattato [@curry1958].

Robinson trovò l'algoritmo di unificazione della @sec:stlc-inference nel 1965, per le dimostrazioni per risoluzione in logica del primo ordine [@robinson1965]. Hindley lo applicò ai tipi della logica combinatoria e dimostrò che ogni termine tipabile ha un tipo principale [@hindley1969]. Milner trovò lo stesso algoritmo per il linguaggio ML e aggiunse $\operatorname{let}$ [@milner1978], e Damas e Milner dimostrarono nel 1982 che l'algoritmo W trova i tipi principali [@damasmilner1982].

La dimostrazione della normalizzazione debole nella @sec:stlc-weak si trova in una nota che Turing non pubblicò, e Gandy la pubblicò nel 1980 [@gandy1980turing]. Tait introdusse i termini riducibili della @sec:stlc-tait nel 1967, per il sistema T di Gödel [@tait1967]. Girard estese il metodo al Sistema F nel 1971, con i candidati di riducibilità [@girard1971], e nella sua tesi del 1972. Le sue lezioni con Lafont e Taylor danno la forma con CR1, CR2 e CR3 usata qui [@girard1989]. Schwichtenberg trovò le funzioni definibili sul tipo $N$ nel 1975 [@schwichtenberg1975].

## Dove porta questo capitolo

Il Capitolo 3 legge i tipi di questo capitolo come proposizioni e i termini tipati come dimostrazioni. Il tipo $A \to B$ diventa l'implicazione, il prodotto la congiunzione e la somma la disgiunzione, e un passo β diventa l'eliminazione di una deviazione da una dimostrazione. Il @thm:stlc-strong-normalization dice allora che ogni dimostrazione ha una forma normale, e i termini chiusi in forma normale del @lem:stlc-closed-normal e dell'@exr:stlc-closed-normal diventano le dimostrazioni in forma normale di una proposizione. Il Capitolo 4 dimostra l'eliminazione del taglio per un calcolo dei sequenti, un teorema di normalizzazione per un'altra forma di dimostrazioni. Il Capitolo 5 aggiunge variabili di tipo che possono essere legate, il Sistema F di Girard, in cui il tipo principale $(\alpha \to \alpha) \to \alpha \to \alpha$ di $\overline{2}$ diventa l'unico tipo $\forall \alpha.(\alpha \to \alpha) \to \alpha \to \alpha$ di tutti i numerali. Il Capitolo 6 ne dimostra la normalizzazione forte con la forma di Girard del metodo di Tait. I Capitoli 7 e 8 permettono ai tipi di dipendere dai termini e aggiungono tipi induttivi con i loro ricursori, di cui il sistema T è il caso più semplice. Il Capitolo 12 ritorna al kernel di Lean, che verifica l'uguaglianza definizionale per riduzione, con altre regole oltre a β.

## Altri libri

[@hindley2008, Capitoli 10-12] tratta i tipi semplici negli stili di Church e Curry, per λ-termini e per combinatori, con i tipi principali della @sec:stlc-inference, e [@hindley2008, Appendice A3] contiene dimostrazioni della normalizzazione forte con il metodo di Tait. [@girard1989] è l'esposizione più breve delle dimostrazioni della @sec:stlc-weak e della @sec:stlc-tait: il Capitolo 4 dimostra la normalizzazione debole per gradi, il Capitolo 6 la normalizzazione forte per riducibilità, e il Capitolo 7 tratta il sistema T. Il libro di Barendregt sul calcolo non tipato [@barendregt1984] ha un'appendice sul λ-calcolo tipato.

Lean 4 è descritto da de Moura e Ullrich [@demoura2021]. Il suo elaboratore completa i tipi che l'utente omette, con un'unificazione come quella della @sec:stlc-inference, e il suo kernel verifica il risultato nello stile di Church.
