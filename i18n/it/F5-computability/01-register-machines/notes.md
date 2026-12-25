---
title: Note
source: content/F5-computability/01-register-machines/notes.md
source_hash: "b9952162"
translator: agent
reviewed_by: ""
---

## Storia

Hilbert e Ackermann posero il problema della decisione nel loro libro di logica del 1928 [@hilbert1928], e lo chiamarono il problema principale della logica matematica. Una risposta affermativa avrebbe richiesto soltanto un algoritmo. La risposta negativa richiedeva una definizione di tutti gli algoritmi. Nel 1936 Church, con il λ-calcolo e le funzioni ricorsive, e Turing, con le sue macchine, diedero due definizioni e dimostrarono che nessun algoritmo decide la validità [@church1936; @turing1937]. I Capitoli da 2 a 5 riprendono i loro modelli.

Le macchine a registri arrivarono dopo, come modello più vicino ai computer degli anni cinquanta, che avevano pochi registri e salti condizionali. Melzak, Minsky e Lambek descrissero indipendentemente queste macchine intorno al 1961. Minsky le usò nel suo lavoro sui sistemi tag di Post, e dimostrò che una macchina con due contatori può simulare qualsiasi macchina di Turing [@minsky1961]. Il suo libro [@minsky1967] rese ampiamente nota la «macchina programmata» con istruzioni per aggiungere e sottrarre uno. L'«abaco infinito» di Lambek ha posti con contatori e uno schema per ogni programma [@lambek1961]. Shepherdson e Sturgis scrissero l'esposizione sistematica [@shepherdson1963]: definirono la macchina a registri illimitata, ridussero le sue istruzioni a un insieme ridotto, e dimostrarono che essa calcola esattamente le funzioni ricorsive parziali.

Il manuale di Cutland [@cutland1980] costruì un primo corso su calcolabilità basato sulla macchina a registri illimitata, e la notazione di questo capitolo per le funzioni parziali, $f(x) \downarrow$, $f(x) \uparrow$ e $\simeq$, lo segue. L'algoritmo di Euclide è il più antico algoritmo ancora in uso, e Knuth inizia con esso la sua esposizione degli algoritmi [@knuth1968, Sezione 1.1].

## Dove porta questo capitolo

Il Capitolo 2 definisce le macchine di Turing e compila programmi a registri in esse. Il Capitolo 3 definisce le funzioni ricorsive primitive, e il Capitolo 4 aggiunge la ricerca dell'@exr:rgm-search e dimostra che le funzioni ricorsive parziali sono esattamente le funzioni calcolabili della @def:rgm-computable. Il Capitolo 5 calcola con il λ-calcolo. La numerazione della @sec:rgm-counting diventa il programma universale del Capitolo 6, che calcola $\varphi_e(x)$ da $e$ e $x$, e la funzione diagonale $d$ diventa il problema dell'arresto. Gli insiemi decidibili della @def:rgm-decidable incontrano gli insiemi su cui un programma si ferma nel Capitolo 8. Il Capitolo 14 conta i passi che questo capitolo ha ignorato.

## Altri libri

[@cutland1980, Capitoli 1 e 2] tratta la macchina a registri illimitata e le sue funzioni calcolabili al livello di questo capitolo, con unione di programmi e sottoprogrammi. [@minsky1967, Capitoli 11 e 14] tratta macchine programmate con registri e la loro equivalenza con le macchine di Turing. [@shepherdson1963] è la fonte primaria e tuttora leggibile.

Mathlib non ha macchine a registri. Definisce la calcolabilità attraverso `Nat.Partrec`, le funzioni ricorsive parziali su $\mathbb{N}$, con il tipo `Nat.Partrec.Code` dei loro programmi e la valutazione `Nat.Partrec.Code.eval` [@mathlib2026]. `Computable f` e `Partrec f` dicono che una funzione tra tipi con codici è calcolabile, e `ComputablePred p` dice che un predicato è decidibile nel senso della @def:rgm-decidable. Una funzione parziale $A \rightharpoonup B$ è `PFun A B`, con valori nel tipo `Part B` dei valori che possono essere indefiniti. L'accoppiamento è `Nat.pair`, con l'inverso `Nat.unpair` e i lemmi `Nat.unpair_pair` e `Nat.pair_unpair` dell'@exr:rgm-lean, e `Primrec.nat_pair` dice che è ricorsiva primitiva. L'accoppiamento di Mathlib è quello di Szudzik, non l'accoppiamento $\pi$ di F1, il che mostra che qualsiasi biiezione calcolabile serve.
