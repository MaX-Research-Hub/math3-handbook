---
title: Note
source: content/F5-computability/04-partial-recursive/notes.md
source_hash: "c37b1aef"
translator: agent
reviewed_by: ""
---

## Storia

Herbrand propose nel 1931, in una lettera a Gödel, di definire le funzioni calcolabili mediante sistemi di equazioni. Gödel rese esatta la proposta nelle sue lezioni a Princeton del 1934, con regole per dedurre i valori di una funzione dalle sue equazioni [@godel1934]. Kleene dimostrò nel 1936 che queste funzioni ricorsive generali sono date dalle regole del Capitolo 3 insieme all'operatore del minimo numero $\mu$. La sua dimostrazione codificò con numeri le deduzioni da un sistema di equazioni, come la @sec:murec-from-machines codifica le esecuzioni di un programma, e diede il primo teorema di forma normale [@kleene1936]. Le funzioni parziali, e con esse la forma della teoria in questo capitolo, arrivarono due anni dopo, quando Kleene permise alla ricerca di procedere all'infinito.

Church propose nel 1936 che le funzioni calcolabili con un metodo effettivo sono esattamente quelle λ-definibili, o equivalentemente quelle ricorsive generali [@church1936a]. Turing, lavorando per conto suo a Cambridge, diede le sue macchine e la sua analisi di una persona che calcola nello stesso anno [@turing1937], e Post descrisse un modello vicino a quello di Turing [@post1936]. Kleene chiamò la tesi *tesi di Church* nel 1943, e nel suo libro del 1952 scrisse anche di *tesi di Turing*, per l'affermazione che le funzioni calcolabili da una macchina di Turing sono quelle calcolabili [@kleene1952]. Il nome composto arrivò dopo.

Le macchine a registri del Capitolo 1 furono definite da Minsky e da Shepherdson e Sturgis, che dimostrarono che calcolano esattamente le funzioni ricorsive parziali [@minsky1961; @shepherdson1963]. Gandy enunciò nel 1980 i suoi principi per i meccanismi, per coprire macchine che lavorano in parallelo [@gandy1980]. La regola 110 fu congetturata da Wolfram come capace di simulare qualsiasi macchina di Turing, e Cook lo dimostrò [@cook2004].

Soare sostenne nel 1996 che la materia dovrebbe chiamarsi calcolabilità anziché ricorsione, poiché il suo oggetto è ciò che può essere calcolato. Egli raccontò la storia della tesi da quel punto di vista [@soare1996]. Questo volume segue il suo uso.

## Dove porta questo capitolo

Il Capitolo 5 aggiunge il λ-calcolo al cerchio della @fig:murec-opening. Il Capitolo 6 scrive esplicitamente il programma universale che la forma normale promette, e dimostra che il problema dell'arresto è indecidibile. Il Capitolo 7 riduce ad esso altri problemi sui programmi, e dimostra il teorema di Rice. Il Capitolo 8 studia gli insiemi dell'@exr:murec-graph, i domini delle funzioni ricorsive parziali, come gli insiemi ricorsivamente enumerabili, e dimostra il teorema della ricorsione di Kleene. Il Capitolo 9 definisce il grafo di ogni funzione ricorsiva parziale mediante una formula aritmetica, seguendo il termine della funzione e usando la forma normale. Dimostra la rappresentabilità che F2 enunciò nella @prop:inc-representability, e deduce il teorema di Gödel dall'indecidibilità del problema dell'arresto. Il Capitolo 14 chiede quanto tempo richieda un calcolo, e sostituisce la tesi di questo capitolo con una tesi sul tempo polinomiale.

## Altri libri

[@cutland1980] dimostra che le sue macchine a registri illimitati calcolano esattamente le funzioni ricorsive parziali, con programmi per composizione, ricorsione e minimizzazione in un verso e una codifica delle esecuzioni nell'altro, come fa questo capitolo. Discute la tesi di Church nel suo Capitolo 3. [@kleene1952] dimostra il teorema di forma normale per i sistemi di equazioni e per le macchine di Turing, ed enuncia le due tesi. Mathlib definisce `Nat.Partrec`, i codici `Nat.Partrec.Code` con gli interpreti `eval` ed `evaln`, e `Computable` per le funzioni totali tra tipi con una codifica [@mathlib2026]. Il file `Mathlib/Computability/TuringMachine/ToPartrec.lean` compila le funzioni ricorsive parziali in macchine di Turing, attraverso un modello proprio, e la @sec:murec-mathlib legge queste definizioni.
