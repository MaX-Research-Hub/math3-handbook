---
title: Note
source: content/F5-computability/13-hilberts-tenth-problem/notes.md
source_hash: "76d504cf"
translator: agent
reviewed_by: ""
---

## Storia

Hilbert collocò il problema al decimo posto nel suo elenco del 1900 [@hilbert1902b]. Davis diede la sua forma normale nel 1953 e congetturò che gli insiemi r.e. siano diofantei [@davis1953]. Robinson studiò la crescita esponenziale nel 1952 [@robinson1952] e Putnam trovò il trucco per i valori positivi [@putnam1960]. Davis, Putnam e Robinson dimostrarono nel 1961 che gli insiemi r.e. sono diofantei esponenziali [@davisputnamrobinson1961] e Matiyasevich completò la dimostrazione nel 1970 [@matiyasevich1970]. L'esposizione di Davis del 1973, con le successioni di Pell al posto dei numeri di Fibonacci, è la dimostrazione di questo capitolo [@davis1973]. Jones, Sato, Wada e Wiens scrissero il polinomio per i primi [@jones1976], Jones le equazioni universali [@jones1982] e Jones e Matiyasevich la dimostrazione con le macchine a registri [@jonesmatiyasevich1984].

## Dove porta questo capitolo

Il Capitolo 14 chiede quanto tempo richieda un calcolo. Su $\mathbb{Q}$, a dicembre 2026, non si conosce una risposta pubblicata dopo una revisione tra pari (@sec:mrdp-link-t1), mentre sugli anelli degli interi dei campi di numeri il problema fu risolto nel 2024.

## Altri libri

[@matiyasevich1993] è il libro dello stesso Matiyasevich sul problema, con molti perfezionamenti. [@mathlib2026] contiene `Dioph` con `Dioph.ex_dioph`, le successioni di Pell `Pell.xn` e `Pell.yn` con `Pell.pell_eq`, le loro definizioni diofantee `Dioph.xn_dioph` e `Dioph.pell_dioph`, e il lemma di Matiyasevich `Pell.matiyasevic`. Dimostra che l'elevamento a potenza è diofanteo con `Pell.eq_pow_of_pell` e `Dioph.pow_dioph`. Non contiene il @thm:mrdp-mrdp.
