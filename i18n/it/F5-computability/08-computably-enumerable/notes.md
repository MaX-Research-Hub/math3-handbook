---
title: Note
source: content/F5-computability/08-computably-enumerable/notes.md
source_hash: "b6e91b5e"
translator: agent
reviewed_by: ""
---

## Storia

Post rese gli insiemi ricorsivamente enumerabili oggetto di studio nel 1944 [@post1944]. Dimostrò il teorema del complementare, chiese se ogni insieme r.e. indecidibile sia altrettanto difficile di $K$ e costruì insiemi semplici nel tentativo di rispondere. Kleene dimostrò il teorema di ricorsione nel 1938, in un articolo sulle notazioni per gli ordinali [@kleene1938], e il suo libro ne fece uno strumento standard [@kleene1952]. Rice [@rice1956] e Shapiro [@shapiro1956] caratterizzarono le classi r.e. di insiemi e funzioni nel 1956, dopo il teorema di Rice del 1953 [@rice1953]. Hofstadter coniò il termine quine nel 1979 [@hofstadter1979] e Thompson descrisse il suo compilatore nella sua conferenza per il premio Turing, pubblicata nel 1984 [@thompson1984]. Soare sostenne nel 1996 l'uso delle parole *computable* e *computably enumerable* al posto di «ricorsivo» e «ricorsivamente enumerabile» [@soare1996].

## Dove porta questo capitolo

Il Capitolo 9 dimostra i teoremi di incompletezza di F2 a partire dal problema dell'arresto, con gli insiemi ricorsivamente inseparabili e il teorema di Tennenbaum. Il Capitolo 10 classifica insiemi come $\mathrm{Tot}$ e $\mathrm{Fin}$ in base al numero di quantificatori alternati nelle loro definizioni. Il Capitolo 11 confronta gli insiemi r.e. mediante riduzioni con un oracolo e risponde alla domanda di Post con il metodo delle priorità. Il Capitolo 13 mostra che gli insiemi r.e. sono esattamente gli insiemi definiti da equazioni polinomiali.

## Altri libri

[@rogers1967] tratta gli insiemi r.e., gli insiemi di indici e il teorema di ricorsione con algoritmi informali, in modo vicino a questo capitolo. [@cutland1980] dimostra gli stessi risultati per programmi a registri. [@mathlib2026] ha i predicati r.e. come `REPred`, il teorema del complementare come `ComputablePred.computable_iff_re_compl_re` e il teorema di ricorsione come `Nat.Partrec.Code.fixed_point`.
