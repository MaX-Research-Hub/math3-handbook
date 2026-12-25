---
title: Note
source: content/F5-computability/06-halting-problem/notes.md
source_hash: "21b5944e"
translator: agent
reviewed_by: ""
---

## Storia

Turing costruì la macchina universale nel 1936. Nello stesso articolo dimostrò che nessuna macchina decide se un'altra macchina stampa un numero infinito di cifre, e ne dedusse che il problema della decisione non ha soluzione [@turing1937]. Church aveva raggiunto la stessa risposta pochi mesi prima [@church1936]. Kleene introdusse gli indici delle funzioni ricorsive parziali e il teorema s-m-n nel 1938, in un articolo sulle notazioni per gli ordinali [@kleene1938]. Radó definì le funzioni dell'alacre castoro nel 1962 e dimostrò che crescono più rapidamente di ogni funzione calcolabile [@rado1962]. Il problema di Collatz risale agli anni trenta, e Lagarias fece il punto di ciò che se ne sa [@lagarias1985].

## Dove porta questo capitolo

Il Capitolo 7 riduce $K$ ad altri problemi con il teorema s-m-n e dimostra il teorema di Rice, secondo cui ogni proprietà non banale delle funzioni calcolate da programmi è indecidibile. Il Capitolo 8 studia gli insiemi che un algoritmo elenca con l'esecuzione intrecciata, gli insiemi ricorsivamente enumerabili, e dimostra il teorema di ricorsione con il lemma di riempimento. Il Capitolo 9 deduce il teorema di incompletezza di Gödel dall'indecidibilità di $K$, e il Capitolo 10 colloca $K$ e l'insieme dei programmi totali nella gerarchia aritmetica. Il Capitolo 14 passa dal chiedersi se un programma si ferma a chiedersi quanti passi richiede, questione che la @prop:halt-time-bound lascia aperta.

## Altri libri

[@cutland1980] dimostra il teorema del programma universale, il teorema s-m-n e l'indecidibilità del problema dell'arresto per le macchine a registri illimitati, in una forma vicina a quella di questo libro. [@kleene1952] li presenta per le funzioni ricorsive generali e le macchine di Turinge [@mathlib2026] per i codici di Mathlib.
